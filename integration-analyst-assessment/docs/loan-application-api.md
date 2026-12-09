# 2. API Specification — Online Loan Application

## 2.1 Scope

This design covers two customer-facing operations:
- Submit a new loan application.
- Retrieve the status and summary of an existing application.

The main endpoint is asynchronous because loan processing may depend on downstream checks and banking integrations. The API accepts and records a valid application, then returns `202 Accepted`. The client retrieves the latest status using the returned application ID.

## 2.2 Assumptions and items to confirm

- The customer is already registered and authenticated in the fintech mobile application.
- `customerId` is obtained from the authenticated identity context, not trusted from the request body.
- The sample loan product is identified by `productCode`.
- The example product is IDR-denominated, so `requestedAmount` is an integer number of rupiah. If other currencies are supported, include an explicit currency field and define precision rules.
- A loan application is not the same as a disbursement instruction. Disbursement occurs only after approval and customer acceptance, through a separately authorized workflow.
- The API is REST over HTTPS and uses JSON.
- A durable background processing mechanism is available behind the service worker. The actual queue/broker is not identified in the diagram.
- Core Banking System connectivity, supported operations, and field mappings must be confirmed with the bank/system owner.
- KYC, credit bureau, and credit scoring checks are potential downstream integrations only if required by the business; they are not shown in the diagram.

## 2.3 Endpoint summary

| Method | Endpoint | Purpose | Success response |
|---|---|---|---|
| POST | `/api/v1/loan-applications` | Submit a loan application | `202 Accepted` |
| GET | `/api/v1/loan-applications/{applicationId}` | Retrieve application status | `200 OK` |

## 2.4 Submit loan application

### Request

`POST /api/v1/loan-applications`

Headers:

```http
Authorization: Bearer <access-token>
Content-Type: application/json
Idempotency-Key: 5f2c7a8e-4a5b-4c6d-9f1a-123456789abc
X-Correlation-ID: 9b2bfa44-8bb1-4f1c-9d52-111111111111
```

Body:

```json
{
  "productCode": "PERSONAL_LOAN",
  "requestedAmount": 5000000,
  "tenorMonths": 12,
  "purpose": "Home appliance purchase"
}
```

Field rules:

| Field | Type | Required | Rule |
|---|---|---:|---|
| `productCode` | string | Yes | Must refer to an active loan product. |
| `requestedAmount` | integer | Yes | Amount in IDR rupiah; must be positive and within the product's configured limits. |
| `tenorMonths` | integer | Yes | Must be one of the tenors supported by the selected product. |
| `purpose` | string | Yes | Non-empty; maximum 200 characters in this proposal. |

The authenticated customer ID is derived from the access token. The client must not be allowed to submit an application on behalf of an arbitrary customer by changing a body field.

### Successful response

HTTP `202 Accepted`

```json
{
  "applicationId": "7f3a9c2e-5b41-4d8a-9c12-6e4f2a8b1d30",
  "status": "SUBMITTED",
  "submittedAt": "2026-12-09T10:15:30Z",
  "message": "Your loan application has been received.",
  "links": {
    "self": "/api/v1/loan-applications/7f3a9c2e-5b41-4d8a-9c12-6e4f2a8b1d30"
  }
}
```

`202 Accepted` means the request has been accepted for processing; it does not mean the loan is approved.

## 2.5 Retrieve application status

### Request

`GET /api/v1/loan-applications/7f3a9c2e-5b41-4d8a-9c12-6e4f2a8b1d30`

Headers:

```http
Authorization: Bearer <access-token>
X-Correlation-ID: 9b2bfa44-8bb1-4f1c-9d52-111111111111
```

### Successful response

HTTP `200 OK`

```json
{
  "applicationId": "7f3a9c2e-5b41-4d8a-9c12-6e4f2a8b1d30",
  "productCode": "PERSONAL_LOAN",
  "requestedAmount": 5000000,
  "currency": "IDR",
  "tenorMonths": 12,
  "status": "UNDER_REVIEW",
  "submittedAt": "2026-12-09T10:15:30Z",
  "lastUpdatedAt": "2026-12-09T10:16:05Z",
  "decision": null
}
```

If a decision has been made, `decision` may contain:

```json
{
  "result": "APPROVED",
  "approvedAmount": 5000000,
  "currency": "IDR",
  "approvedTenorMonths": 12,
  "decidedAt": "2026-12-09T11:00:00Z"
}
```

## 2.6 Application status lifecycle

Proposed statuses:

| Status | Meaning |
|---|---|
| `SUBMITTED` | Request has been accepted and stored. |
| `PROCESSING` | Background processing has started. |
| `UNDER_REVIEW` | Additional review or decision processing is in progress. |
| `APPROVED` | Application has been approved; this is not a disbursement confirmation. |
| `REJECTED` | Application has been declined. |
| `NEED_MORE_INFORMATION` | Customer action or additional information is required. |
| `PROCESSING`| remains visible while a technical issue is being retried or investigated; expose a separate failure status only if the product team needs customers to see it. |

Transitions must be controlled by the backend. The mobile client must not set or modify application status.

## 2.7 Error response format

Use a consistent error object:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "tenorMonths",
        "reason": "The selected tenor is not supported for this product."
      }
    ],
    "correlationId": "9b2bfa44-8bb1-4f1c-9d52-111111111111"
  }
}
```

| HTTP status | Error code example | When to use |
|---:|---|---|
| `400` | `VALIDATION_ERROR` | Invalid JSON or field validation failure. |
| `401` | `UNAUTHENTICATED` | Missing, expired, or invalid access token. |
| `403` | `FORBIDDEN` | Authenticated user is not allowed to access the resource. |
| `404` | `APPLICATION_NOT_FOUND` | Application does not exist or is not visible to the caller. |
| `409` | `IDEMPOTENCY_CONFLICT` | Same idempotency key is reused with a different request body. |
| `422` | `PRODUCT_NOT_ELIGIBLE` | Request is syntactically valid but fails a business eligibility rule that can be evaluated synchronously. |
| `429` | `RATE_LIMITED` | Client exceeded the configured request rate. |
| `500` | `INTERNAL_ERROR` | Unexpected internal error. |
| `502` / `503` | `DOWNSTREAM_UNAVAILABLE` | A required downstream integration is unavailable. |

Do not return raw stack traces, internal hostnames, bank credentials, or sensitive downstream payloads to the mobile client. For an application ID that does not exist or belongs to another customer, return the same `404` response to avoid revealing whether another customer's record exists.

## 2.8 Integration sequence

1. Mobile app sends `POST /loan-applications` with a valid access token and idempotency key.
2. API layer authenticates the customer and validates the request.
3. Loan application service checks product configuration and creates the application record with status `SUBMITTED`.
4. The service records the idempotency key with the application so a client retry cannot create a duplicate.
5. The service schedules a background job and returns `202 Accepted` with the application ID.
6. The service worker processes the job and calls configured downstream services. Depending on the confirmed business design, these may include customer/account validation, risk assessment, and Core Banking System integration.
7. The integration layer maps the internal request to the downstream contract, applies timeouts, handles transient failures safely, and maps downstream responses to internal results.
8. The application service updates the status and timestamps.
9. Mobile app calls the GET endpoint to retrieve the latest status.
10. Logs across API, worker, and downstream integration carry the same correlation ID for Kibana troubleshooting.

## 2.9 Transaction integrity, security, and scalability

### Transaction integrity

- **Prevent duplicate submissions:** Require an idempotency key and enforce its uniqueness in the database. Repeating the same key and payload must return the original application result; reusing the key with a different payload returns `409`.
- **Save accepted work reliably:** Save the application and its background-processing job in the same database transaction (or use an equivalent reliable job-recording mechanism). Return `202` only after the application and work item have been persisted.
- **Prevent concurrent processing:** A worker must claim an application through an atomic status update or database locking so two workers cannot process the same application at the same time.
- **Protect banking operations:** Use a unique transaction reference for each financial operation. If a downstream banking request times out, check its status using that reference before retrying. A timeout does not prove that the bank failed to process the request.
- **Reconcile records:** Reconcile internal application/transaction records against Core Banking records to identify missing, duplicated, or mismatched outcomes. Loan approval and disbursement remain separate business steps.

### Security

- Require HTTPS and approved authentication.
- Derive customer identity from the authenticated context, not from a client-supplied customer ID.
- Check application ownership on every GET request. Return the same `404` response for an unknown application and one that belongs to another customer, to avoid disclosing its existence.
- Validate all input on the server and apply product-specific amount and tenor limits.
- Do not return stack traces, internal hostnames, credentials, or sensitive downstream payloads.
- Mask personal and financial data in logs. Use a correlation ID to trace requests across the API, worker, and banking integration.

### High-traffic handling

- Keep API instances stateless so they can be scaled horizontally when traffic increases.
- Apply rate limits per customer/account to protect the API and downstream systems.
- Keep longer-running checks in background processing so mobile requests are not held open while banking systems respond.
- Use database indexes for frequently queried fields and connection pooling; monitor query performance.
- Control worker concurrency and job backlog so the Core Banking System is not overwhelmed.
- Set downstream timeouts and use a small, bounded retry policy for temporary failures only. Do not blindly retry financial operations.

## 2.10 Test scenarios

| # | Scenario | Expected result |
|---:|---|---|
| 1 | Valid authenticated customer submits valid application | `202`; application created as `SUBMITTED`. |
| 2 | Missing access token | `401`; no application created. |
| 3 | Requested amount is zero or negative | `400`; validation error. |
| 4 | Unsupported product code | `400` or agreed product validation error; no job scheduled. |
| 5 | Unsupported tenor for selected product | `400`; field-level validation error. |
| 6 | Same idempotency key and same payload submitted again | Original application result returned; no duplicate application. |
| 7 | Same idempotency key reused with a different payload | `409`; no second application created. |
| 8 | Customer requests another customer's application ID | `404` or `403` according to the security policy; no data disclosed. |
| 9 | Background worker successfully completes processing | Status progresses to the relevant business outcome. |
| 10 | Downstream banking service times out | Controlled retry or failure state; correlation ID logged; no duplicate financial operation. |
| 11 | Unknown application ID requested | `404 APPLICATION_NOT_FOUND`. |
| 12 | Downstream service unavailable | Application remains traceable; processing is retried or moved to operational handling according to policy. |
| 13 | Two workers attempt to claim the same application | Only one worker successfully claims and processes it. |
| 14 | Banking request times out after being sent | System checks the transaction reference/status before retrying; no duplicate operation is created. |
| 15 | Application is accepted while the worker/job system is unavailable | The API must not acknowledge acceptance unless the application and its work item are durably recorded. |
| 16 | Traffic increases sharply | API remains responsive within agreed limits; rate limiting and worker concurrency protect the database and downstream banking system. |
