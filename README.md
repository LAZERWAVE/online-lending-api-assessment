# Integration Analyst Technical Assessment

**Scenario:** PT. XYZ is a fintech company expanding its mobile application with an online loan feature.

This repository contains:
1. `docs/architecture-explanation.md` — explanation of the architecture shown in the assessment image.
2. `docs/loan-application-api.md` — API design, integration flow, assumptions, and test scenarios.
3. `openapi/loan-application-api.yaml` — OpenAPI 3.1 specification for the proposed loan application API.

## Design overview

The mobile application communicates with backend services through an API/service layer. The backend integrates with the Core Banking System for banking data and processing. A background service worker handles asynchronous work, while Jenkins and Kibana support delivery and operational observability. OpenAPI 3.1 documents the API contract.

For the feature design, this assessment proposes a **loan application submission and status tracking** API. Submission is asynchronous: the API validates and records the request, returns `202 Accepted`, and the background worker continues the workflow. This avoids making the mobile client wait for potentially slow downstream checks.

## Important assumptions

The supplied diagram is a high-level component diagram, not a detailed deployment or sequence diagram. It does not specify authentication, exact service boundaries, message broker, database, credit-scoring provider, KYC provider, or the Core Banking System's interface contract. These are therefore treated as design recommendations or integration points to confirm with PT. XYZ, not as facts from the diagram.

```
## How to review

Start with the architecture explanation, then review the API design and the OpenAPI YAML. The YAML can be imported into Swagger Editor or another OpenAPI-compatible tool for validation and interactive documentation.
