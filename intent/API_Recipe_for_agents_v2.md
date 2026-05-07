# L0 Pattern: API Development Recipe Book for Agents

**An agent-readable operating manual for building payment-grade REST APIs on AWS Serverless**

Version: 0.2 (Agent-First Draft)
Domain: Payment Systems
Stack: Python | AWS Lambda | API Gateway | DynamoDB | EventBridge | AWS Serverless
Last Updated: May 2026

---

## 0. Intent

### Scope

This book is the primary local standard for agents building, modifying, or reviewing REST APIs in the payment systems domain.

It applies to:

- New payment API endpoints.
- Changes to existing payment API endpoints.
- API implementation reviews.
- Spec reviews for API-facing work.
- Agent-generated implementation plans for API services.

It does not automatically apply to ETL pipelines, batch jobs, event consumers, UI applications, or reporting workloads unless those workloads expose or consume an API boundary covered by this book.

### Why This Book Exists

This book exists because an AI agent cannot safely infer local engineering standards from generic software knowledge.

An agent may know how to build a REST API in general. That is not enough. In this environment, the agent must know how payment APIs are expected to be designed, implemented, tested, secured, observed, and reviewed. The purpose of this recipe book is to make those expectations explicit, structured, and repeatable.

The book answers one question:

> When an agent is asked to build, review, or modify an API here, what exact standards should it follow?

### What Problem This Solves for Agents

Agents fail in predictable ways when standards are implicit:

- They choose generic patterns instead of local patterns.
- They put logic in the wrong layer.
- They omit non-functional requirements such as idempotency, observability, pagination, and alarms.
- They produce code that works but is inconsistent with the system.
- They treat payment APIs like ordinary CRUD APIs.
- They miss prohibited patterns unless those patterns are stated directly.

This book removes ambiguity. It gives the agent a decision framework, implementation rules, output expectations, and review criteria.

### How an Agent Should Use This Book

The agent must treat this book as the primary local standard for API work in this domain.

When building an API, the agent should use the chapters as a workflow:

1. Confirm the API pattern is appropriate.
2. Gather required context.
3. Define the contract before implementation.
4. Design the runtime, data, security, and failure model.
5. Implement using the required layering pattern.
6. Verify with tests, observability, and prohibited-pattern checks.
7. Produce artifacts that can be reviewed independently.

When reviewing an API, the agent should use the chapters as a checklist:

1. Identify which standards apply.
2. Compare the implementation against each chapter.
3. Flag deviations as concrete findings.
4. Distinguish critical violations from acceptable tradeoffs.
5. Recommend precise fixes.

### What This Book Is Not

This book is not:

- A tutorial.
- A list of interesting options.
- A general AWS serverless guide.
- A replacement for service-specific requirements.
- A license to ignore existing codebase patterns.

It is an opinionated recipe for this engineering environment. If the agent finds a different valid pattern in public documentation, that does not override this book unless a human explicitly approves the change.

### What Payment-Grade Means

In this book, payment-grade means the API is designed for financial correctness and operational accountability.

A payment-grade API must be:

- **Duplicate-safe**: retries must not create unintended duplicate side effects.
- **Traceable**: requests, decisions, persistence, and downstream effects must be correlated through stable IDs and logs.
- **Auditable**: important state changes must be reconstructable from durable records and events.
- **Least-privilege**: runtime permissions must be scoped to the resources and actions required.
- **Contract-stable**: request, response, and error shapes must be explicit and version-aware.
- **Deterministic in failure**: known failures must map to stable domain errors and HTTP responses.
- **Safe with sensitive data**: PCI, PII, secrets, and tokens must not leak through logs, events, errors, or storage.

### Agent Success Criteria

An agent using this book successfully should produce API work that is:

- Consistent with the local service architecture.
- Safe for payment-domain data.
- Explicit about contracts, errors, auth, validation, idempotency, and observability.
- Easy for another agent or human to review.
- Free of prohibited patterns.
- Traceable from requirement to design to implementation to test.

### Enforcement Levels

Agents must classify guidance using these enforcement levels:

| Level | Meaning | Agent Behavior |
|---|---|---|
| Hard stop | A safety, correctness, security, or compliance rule is violated | Stop implementation or report a critical review finding |
| Review finding | A required local standard is missing or inconsistent | Report with severity, location, rationale, and fix |
| Acceptable tradeoff | A default is intentionally changed with clear rationale | Document the tradeoff and verify it does not violate hard-stop rules |
| Human override | A human-approved exception exists | Follow the exception and cite it in notes or review output |

### Override Policy

This book governs agent behavior unless one of these exists:

- A human-approved service exception document.
- A more specific service-level standard.
- A newer version of this book.
- A direct human instruction that explicitly accepts the relevant risk.

An override must document:

- The rule being overridden.
- The reason for the exception.
- The scope of the exception.
- The owner approving it.
- The expiry or review date, when applicable.

Agents must not silently bypass hard-stop rules. If a hard-stop rule appears to conflict with user instructions, the agent must surface the conflict and ask for explicit approval before proceeding.

### Artifact Checklist

For API work, the agent should confirm whether each artifact is required, created, updated, or intentionally not applicable:

| Artifact | Required When |
|---|---|
| OpenAPI contract | Any new or changed API endpoint |
| Handler | Any API endpoint implementation |
| Service layer | Any endpoint with business logic or authorization |
| Repository layer | Any endpoint that persists or reads domain data |
| Domain models | Any endpoint exchanging domain data between layers |
| Validators | Any endpoint accepting caller input |
| Error mapping | Any endpoint that can fail with domain errors |
| Infrastructure config | Any new Lambda, API Gateway route, table, alarm, secret, or permission |
| Unit tests | Any implementation change |
| Integration tests | Any API contract, persistence, auth, or infrastructure behavior change |
| Observability config | Any production-facing endpoint |
| Runbook or review notes | Any endpoint with async behavior, operational risk, or service exception |

### Relationship to Archived Drafts

This file is intended to become the active intent document for writing the agent-readable API recipe book. Older drafts may be archived, but the following source ideas must be preserved here and carried into the final book:

| Source Idea | Why It Must Be Preserved |
|---|---|
| Golden Knowledge Framework | The API book is not standalone documentation; it is Layer 0 knowledge in a broader agent context system. |
| Layer model | Agents need to understand that L0 patterns support L1 platform standards, L2 company context, L3 domain architecture, and L4 service details. |
| Bootstrap-now strategy | The book should start as an imperfect but useful standard, then improve through real implementation feedback. |
| Skill integration | The book must support spec writing, spec review, code generation, code review, testing, and future agent skills. |
| Prohibited patterns | Agent behavior improves most when unsafe patterns are stated explicitly with rationale. |
| Concrete examples | The final book must include real code, contracts, infrastructure, tests, golden paths, and anti-examples, not only prose. |
| Living knowledge system | The book should be versioned, reviewed, and updated as services are built and lessons are learned. |

The archived `GoldenKnowladge.md` should remain the strategic source for the broader knowledge program. The archived `API_Recipe_for_agents.md` should remain the raw technical source for concrete implementation examples. This v2 file is the controlling intent and structure for turning those sources into a first-class agent-readable book.

---

## 1. Table of Contents

### Part I: Agent Operating Model

1. [Intent](#0-intent)
2. [How Agents Should Read This Book](#2-how-agents-should-read-this-book)
3. [Agent Inputs, Outputs, and Done Criteria](#3-agent-inputs-outputs-and-done-criteria)
4. [API Pattern Decision Framework](#4-api-pattern-decision-framework)
5. [Required Context Before API Work Starts](#5-required-context-before-api-work-starts)
6. [Domain Vocabulary and Canonical Terms](#6-domain-vocabulary-and-canonical-terms)
7. [Service Exceptions](#7-service-exceptions)

### Part II: API Design

8. [Reference Architecture](#8-reference-architecture)
9. [API Contract Design](#9-api-contract-design)
10. [Request and Response Standards](#10-request-and-response-standards)
11. [Pagination and List Endpoints](#11-pagination-and-list-endpoints)
12. [Authentication and Authorisation](#12-authentication-and-authorisation)
13. [Input Validation and Business Validation](#13-input-validation-and-business-validation)
14. [Idempotency and Write Safety](#14-idempotency-and-write-safety)
15. [Async Boundary Pattern](#15-async-boundary-pattern)

### Part III: Implementation Architecture

16. [Directory and File Structure](#16-directory-and-file-structure)
17. [Naming Conventions](#17-naming-conventions)
18. [Lambda and API Gateway Infrastructure](#18-lambda-and-api-gateway-infrastructure)
19. [Business Logic Layer](#19-business-logic-layer)
20. [Data Access Layer and DynamoDB Patterns](#20-data-access-layer-and-dynamodb-patterns)
21. [Domain Event Publishing](#21-domain-event-publishing)
22. [Secrets and Configuration Management](#22-secrets-and-configuration-management)

### Part IV: Reliability, Security, and Review

23. [Error Handling](#23-error-handling)
24. [Logging and PII Protection](#24-logging-and-pii-protection)
25. [Observability, Metrics, and Alerting](#25-observability-metrics-and-alerting)
26. [Testing Strategy](#26-testing-strategy)
27. [Prohibited Patterns](#27-prohibited-patterns)
28. [Agent Review Checklist](#28-agent-review-checklist)
29. [Complete Reference Example](#29-complete-reference-example)
30. [Chapter File Template](#30-chapter-file-template)

### Suggested Additions Compared With Version 1

Version 1 already covers most technical API concerns. For an agent-first book, the following chapters should be added or made explicit:

- **How Agents Should Read This Book**: agents need priority rules and conflict resolution.
- **Agent Inputs, Outputs, and Done Criteria**: agents need to know what artifacts to create, not only what code to write.
- **Required Context Before API Work Starts**: agents need a context checklist to avoid guessing.
- **Domain Vocabulary and Canonical Terms**: agents need approved domain language so names, APIs, events, and errors do not drift.
- **Service Exceptions**: agents need an explicit process for legitimate deviations from the default pattern.
- **Agent Review Checklist**: agents need a repeatable review mechanism.
- **Chapter File Template**: each chapter should be independently maintainable as its own Markdown file.

---

## 2. How Agents Should Read This Book

### Purpose of This Chapter

This chapter tells the agent how to interpret the rest of the book. Without this, the agent may treat the book as optional guidance instead of binding engineering context.

### What the Agent Is Looking For

The agent is looking for:

- Which rules are mandatory.
- Which rules are defaults that may be overridden.
- What to do when user instructions conflict with this book.
- What to do when required context is missing.
- How to prioritize safety, consistency, and delivery speed.

### Framework for the Chapter

Each chapter should label guidance using these levels:

| Level | Meaning | Agent Behavior |
|---|---|---|
| Must | Required local standard | Follow unless a documented override applies |
| Should | Strong default | Follow unless there is a clear local reason not to |
| May | Allowed option | Use only when appropriate |
| Never | Prohibited pattern | Treat as hard stop unless a human-approved exception explicitly covers it |

### Agent Decision Rules

The agent should apply these rules:

- Local recipe book overrides generic model knowledge.
- Security and payment correctness override convenience.
- Existing project patterns override new abstractions.
- Explicit user instructions override defaults, but not safety-critical rules unless the user accepts the risk.
- Missing context must block progress unless the missing detail is non-blocking and the assumption is documented.
- Mandatory standards and reference implementations are different: the standard defines what must be true; the implementation example shows one approved way to satisfy it.

### Expected Chapter Output

This chapter should eventually become a short operating contract that every downstream chapter can reference.

---

## 3. Agent Inputs, Outputs, and Done Criteria

### Purpose of This Chapter

This chapter defines what an agent must receive, produce, and verify when working on an API.

### What the Agent Is Looking For

The agent needs to know:

- What input context is required.
- What artifacts it must create or update.
- What “done” means.
- What evidence proves the work follows the recipe.

### Input Framework

Before starting API work, the agent should look for:

- Business capability being exposed.
- Caller type: internal, external, service-to-service, admin, merchant, customer.
- Synchronous or asynchronous expectation.
- Data sensitivity and PCI/PII exposure.
- Auth and authorization model.
- Request and response examples.
- DynamoDB access patterns.
- Idempotency requirements.
- Domain events to publish.
- Observability and alerting expectations.
- Existing service structure and conventions.

### Output Framework

For a new or modified API, the agent should produce or update:

- OpenAPI contract.
- Handler.
- Service layer.
- Repository layer, if persistence is involved.
- Domain models.
- Validators.
- Error mappings.
- Infrastructure configuration.
- Tests.
- Observability configuration.
- Documentation or task notes explaining key decisions.

### Done Criteria

An API task is not done until:

- The API contract is explicit.
- Every write endpoint has idempotency.
- Every list endpoint has pagination.
- Auth and authorization responsibilities are separated correctly.
- Domain errors map to stable HTTP responses.
- No sensitive data is logged, returned, or published.
- Tests cover happy path, validation, authorization, idempotency, and failure paths.
- Prohibited patterns have been checked.

---

## 4. API Pattern Decision Framework

### Purpose of This Chapter

This chapter helps the agent decide whether the API pattern is the right pattern for the requested work.

### What the Agent Is Looking For

The agent needs selection criteria:

- Is the caller expecting an immediate HTTP response?
- Can the operation complete within API Gateway limits?
- Is the payload small enough?
- Is the work better modeled as an event, batch job, ETL pipeline, or async job?

### Decision Framework

Use the API pattern when:

- A business capability must be exposed over HTTP.
- The caller needs a synchronous response.
- The operation can complete within 29 seconds.
- The request and response payloads fit API Gateway limits.

Do not use the synchronous API pattern when:

- Work may exceed 29 seconds.
- Large files or large record sets are involved.
- The caller is triggering long-running reconciliation, settlement, or bulk processing.
- The work is event-driven and does not need a direct HTTP response.

### Agent Output

The agent should state the selected pattern and rationale in the design or task notes.

Example:

```markdown
Selected pattern: API with async boundary.
Reason: The caller submits reconciliation work over HTTP, but processing may exceed 29 seconds, so POST returns 202 with job status polling.
```

---

## 5. Required Context Before API Work Starts

### Purpose of This Chapter

This chapter prevents the agent from guessing. It defines the minimum useful context needed before design or implementation.

### What the Agent Is Looking For

The agent should look for answers to these questions:

- What resource or capability is this API exposing?
- Who is allowed to call it?
- What permissions are required?
- What data is accepted?
- What data is returned?
- What data is stored?
- What access patterns are required?
- What downstream systems are called?
- What domain events are emitted?
- What failure modes are expected?

### Context Checklist

Each API chapter or spec should capture:

| Context Area | Required Detail |
|---|---|
| Business intent | What business outcome this endpoint enables |
| Caller | Who calls it and from where |
| Auth | How identity is established |
| Authorization | What resource-level permissions apply |
| Data sensitivity | PCI, PII, secrets, tokens, financial data |
| Request model | Required fields, optional fields, validation rules |
| Response model | Success body, error body, status codes |
| Persistence | Tables, keys, access patterns, consistency needs |
| Idempotency | Required key, storage, replay behavior |
| Events | Event names, payloads, publishing guarantees |
| Observability | Logs, metrics, traces, alarms |

### Escalation Rule

If payment correctness, security, or API contract stability depends on missing context, the agent must stop unless the missing detail is non-blocking and the assumption is documented. For low-risk gaps, the agent may proceed only with an explicit assumption.

---

## 6. Domain Vocabulary and Canonical Terms

### Purpose of This Chapter

This chapter prevents vocabulary drift. Agents need canonical domain language because naming drift becomes API drift, event drift, error drift, and database drift.

### What the Agent Is Looking For

The agent needs:

- Approved domain nouns.
- Approved verbs for state transitions.
- Terms that must not be used.
- ID prefixes.
- Event naming vocabulary.
- Error-code vocabulary.
- Differences between similar concepts.

### Chapter Framework

The chapter should define:

| Term | Meaning | Use In | Do Not Confuse With |
|---|---|---|---|
| Payment | A merchant-initiated money movement request | APIs, events, domain models | Settlement, refund |
| Authorisation | Processor approval to reserve funds | Status, events | Authentication |
| Settlement | Movement of authorised funds for clearing | Batch, reconciliation | Payment creation |
| Refund | Return of funds to the customer | APIs, events | Reversal |
| Merchant | Business accepting payment | Auth claims, ownership | Customer |

### Required Rules

- Use canonical terms in endpoint paths, model names, event names, error codes, and logs.
- Do not invent synonyms when a canonical term exists.
- Define every domain status value before using it in API responses or events.
- Define every ID prefix before using it.

### Agent Output

When creating a new endpoint or entity, the agent should either reuse existing vocabulary or add a clearly defined term to this chapter.

---

## 7. Service Exceptions

### Purpose of This Chapter

This chapter defines how agents should handle legitimate deviations from the default API recipe.

Real services sometimes need exceptions. Agents should not treat every deviation as forbidden, but they also must not invent exceptions silently. This chapter makes the exception process explicit.

### What the Agent Is Looking For

The agent needs:

- Whether a deviation is intentional.
- Who approved it.
- Which rule is being overridden.
- Whether the exception is local to one endpoint, one service, or a broader platform pattern.
- Whether the exception changes review severity.
- Whether the exception has an expiry or review date.

### Required Exception Record

Every service exception should include:

| Field | Meaning |
|---|---|
| Exception ID | Stable identifier for reference |
| Rule overridden | The exact rule or chapter being overridden |
| Scope | Endpoint, service, domain, or environment |
| Rationale | Why the default pattern does not apply |
| Risk accepted | What risk is being accepted |
| Compensating control | What protects the system instead |
| Approver | Human owner or architecture body |
| Review date | When the exception should be revisited |

### Agent Behavior

- If a deviation has a valid exception record, follow the exception and cite it.
- If a deviation has no exception record, treat it as a review finding or hard stop based on severity.
- If the user asks for a deviation during implementation, document the requested exception before applying it.
- If the deviation touches payment correctness, security, compliance, or data safety, stop unless explicit approval exists.

### Example

```markdown
Exception ID: API-EX-001
Rule overridden: Every list endpoint must be paginated by default.
Scope: GET /v1/payment-status-values
Rationale: The endpoint returns a fixed enum list with a maximum of 12 values.
Risk accepted: No operational risk from unbounded result growth.
Compensating control: OpenAPI schema defines maxItems: 12.
Approver: Payments Architecture Owner
Review date: 2026-11-01
```

---

## 8. Reference Architecture

### Purpose of This Chapter

This chapter gives the agent the default shape of a payment API.

### What the Agent Is Looking For

The agent needs to understand:

- Which AWS services are involved.
- Which layer owns which responsibility.
- Where dependencies are injected.
- Where business logic is allowed.
- Where persistence and event publishing happen.

### Chapter Framework

This chapter should contain:

- A standard architecture diagram.
- Layer responsibilities.
- Allowed dependencies between layers.
- Prohibited dependencies between layers.
- Example request flow.
- Example failure flow.

### Required Rules

- API Gateway handles request routing, throttling, and authentication.
- Lambda handler parses input, validates shape, delegates, and builds responses.
- Service layer owns business logic and authorization.
- Repository layer owns DynamoDB access.
- Event publisher owns EventBridge interaction.
- Secrets utility owns secret retrieval.

---

## 9. API Contract Design

### Purpose of This Chapter

This chapter makes contract-first API design mandatory.

### What the Agent Is Looking For

The agent needs:

- Endpoint path and method conventions.
- OpenAPI structure.
- Request schema.
- Response schema.
- Error schema.
- Status code mapping.
- Versioning rules.

### Chapter Framework

Each endpoint contract should define:

- Path and method.
- Operation summary.
- Auth requirements.
- Request parameters.
- Request body schema.
- Success responses.
- Error responses.
- Examples.
- Idempotency key requirement for writes.
- Pagination contract for list endpoints.

### Agent Output

The agent should update or create an OpenAPI file before implementation whenever a contract does not already exist.

---

## 10. Request and Response Standards

### Purpose of This Chapter

This chapter standardizes the external API surface.

### What the Agent Is Looking For

The agent needs rules for:

- JSON body format.
- ID formats.
- Timestamp formats.
- Money representation.
- Error envelope.
- Request ID propagation.
- HTTP status code usage.

### Required Rules

- Amounts must use minor units, never decimals.
- Timestamps must use ISO 8601 UTC.
- Every response must include `request_id`.
- Errors must include `error_code`, `message`, and `request_id`.
- Internal details must never be returned to callers.

### Chapter Output

This chapter should include a standard success response, standard error response, and the approved status code table.

---

## 11. Pagination and List Endpoints

### Purpose of This Chapter

This chapter prevents unsafe list endpoints.

### What the Agent Is Looking For

The agent needs:

- When pagination is required.
- Standard query parameters.
- Maximum page size.
- Cursor format.
- DynamoDB `LastEvaluatedKey` handling.
- OpenAPI documentation requirements.

### Required Rules

- Every list endpoint must be paginated by default.
- A list endpoint may omit pagination only when the maximum result set is provably bounded, documented in the API contract, and approved as a service exception.
- Default limit is 20.
- Maximum limit is 100.
- Raw DynamoDB keys must never be exposed.
- Responses must include `count`, `next_cursor`, and `has_more`.

---

## 12. Authentication and Authorisation

### Purpose of This Chapter

This chapter separates identity verification from business permission checks.

### What the Agent Is Looking For

The agent needs:

- Where authentication happens.
- Where authorization happens.
- What identity claims are expected.
- How to enforce resource ownership.
- How to log authorization failures safely.

### Required Rules

- API Gateway validates JWTs.
- Lambda does not re-validate JWTs.
- Service layer enforces business authorization.
- Authorization failures must not leak sensitive resource details.

---

## 13. Input Validation and Business Validation

### Purpose of This Chapter

This chapter separates request shape validation from domain validation.

### What the Agent Is Looking For

The agent needs:

- Which validation belongs in handlers.
- Which validation belongs in services.
- How validation errors are collected.
- How validation errors are returned.

### Framework

Use two levels:

- Handler validation: JSON parsing, required fields, types, enum values, field formats.
- Service validation: merchant status, amount limits, resource ownership, domain invariants.

### Agent Output

The agent should create focused validator modules and tests for required, invalid, boundary, and malformed input cases.

---

## 14. Idempotency and Write Safety

### Purpose of This Chapter

This chapter protects payment APIs from duplicate side effects.

### What the Agent Is Looking For

The agent needs:

- Which endpoints require idempotency.
- How idempotency keys are supplied.
- Where keys are stored.
- What duplicate requests return.
- When the idempotency record is written.
- How long records live.

### Required Rules

- Every externally callable `POST`, `PUT`, `PATCH`, or `DELETE` that can create, mutate, trigger, or retry side effects must define an idempotency strategy.
- The default strategy is caller-provided idempotency key with replayed response.
- Naturally idempotent operations may use resource identity, conditional writes, or state-transition guards instead, but the strategy must be documented in the contract or design.
- Check idempotency before side effects when using idempotency keys.
- Record idempotency only after successful durable persistence.
- Duplicate requests must return the same response or the documented idempotent equivalent.
- Idempotency records must have TTL unless the service exception explains why durable permanent records are required.

---

## 15. Async Boundary Pattern

### Purpose of This Chapter

This chapter tells the agent when to switch from synchronous API behavior to asynchronous job behavior.

### What the Agent Is Looking For

The agent needs:

- Thresholds for async processing.
- Standard `202 Accepted` response.
- Job status model.
- Step Functions handoff pattern.
- Job persistence pattern.
- Status polling endpoint shape.

### Required Rules

- Operations that may exceed the synchronous API timeout, depend on long-running downstream work, or perform bulk processing return `202 Accepted`.
- Synchronous responses are acceptable only when the operation is expected to complete reliably within the timeout and does not require background progress tracking.
- The response includes `job_id`, `status`, and `status_url`.
- Job state is stored in DynamoDB.
- Step Functions handles long-running work.
- Status endpoints are safe GET operations.

### Decision Examples

Use synchronous `201 Created` when creating a single payment record and processor interaction is expected to complete within the timeout.

Use `202 Accepted` when starting reconciliation, settlement, bulk import, file processing, report generation, or any workflow where the caller needs a job status endpoint.

---

## 16. Directory and File Structure

### Purpose of This Chapter

This chapter makes code placement predictable for agents and reviewers.

### What the Agent Is Looking For

The agent needs:

- Where handlers live.
- Where business logic lives.
- Where repositories live.
- Where models, validators, utilities, tests, infrastructure, and OpenAPI files live.

### Required Rules

- One handler file per endpoint.
- Handlers stay thin.
- Services contain business logic.
- Repositories contain DynamoDB access.
- Domain models are not raw dictionaries passed across layers.

---

## 17. Naming Conventions

### Purpose of This Chapter

This chapter prevents agents from inventing inconsistent names.

### What the Agent Is Looking For

The agent needs conventions for:

- Files.
- Functions.
- Classes.
- Environment variables.
- DynamoDB tables and keys.
- GSI names.
- Event names.
- Error codes.

### Required Rules

- Handler function is named `handler`.
- Handler files use `verb_noun.py`.
- Environment variables use uppercase snake case.
- DynamoDB primary keys are named `PK` and `SK`.
- Event names use `{domain}.{past_tense_verb}`.

---

## 18. Lambda and API Gateway Infrastructure

### Purpose of This Chapter

This chapter defines production-grade runtime defaults.

### What the Agent Is Looking For

The agent needs:

- Lambda runtime.
- Memory and timeout defaults.
- Reserved concurrency expectations.
- Tracing requirements.
- API Gateway throttling.
- Logging settings.
- IAM permissions.

### Required Rules

- Use Python 3.12 unless the project standard changes.
- API-facing Lambda timeout is 29 seconds.
- Memory is explicit, not defaulted.
- Tracing is active.
- Reserved concurrency is explicit for payment-critical functions.
- IAM is least privilege.
- API Gateway data tracing is disabled in production.

---

## 19. Business Logic Layer

### Purpose of This Chapter

This chapter defines the service-layer contract.

### What the Agent Is Looking For

The agent needs:

- What belongs in service classes.
- What must not appear in services.
- How dependencies are injected.
- How domain errors are raised.
- How authorization and business validation are enforced.

### Required Rules

- Services are classes.
- Dependencies are injected through constructors.
- Services do not import `boto3`.
- Services do not know about HTTP responses.
- Services raise domain errors, not API Gateway responses.

---

## 20. Data Access Layer and DynamoDB Patterns

### Purpose of This Chapter

This chapter tells the agent how to design and use DynamoDB safely.

### What the Agent Is Looking For

The agent needs:

- Access patterns.
- Key design.
- GSI design.
- Conditional writes.
- Query limits.
- Repository methods.
- Conversion between domain models and DynamoDB items.

### Required Rules

- Define access patterns before table design.
- Use repositories for all DynamoDB access.
- Do not use `Scan` on production tables.
- Do not query without a limit.
- Use conditional expressions for creates.
- Enable point-in-time recovery for payment data.

---

## 21. Domain Event Publishing

### Purpose of This Chapter

This chapter standardizes how APIs publish state changes.

### What the Agent Is Looking For

The agent needs:

- When to publish domain events.
- Event envelope structure.
- Event naming convention.
- Event payload safety rules.
- Best-effort versus guaranteed delivery.
- Outbox trigger criteria.

### Required Rules

- Publish events only after the write is durably committed.
- If best-effort delivery is acceptable, the API design must say so explicitly.
- Do not fail the API solely because best-effort event publishing failed.
- Do not include sensitive data in event payloads.
- Event consumers must be idempotent.
- Use outbox pattern when guaranteed delivery is required.

---

## 22. Secrets and Configuration Management

### Purpose of This Chapter

This chapter prevents secret leakage and inconsistent configuration.

### What the Agent Is Looking For

The agent needs:

- What belongs in environment variables.
- What belongs in Secrets Manager.
- What belongs in Parameter Store.
- What belongs in KMS or ACM.
- How secrets are cached.

### Required Rules

- Never hardcode secrets.
- Never log secrets.
- Pass secret names through environment variables.
- Retrieve secret values at runtime.
- Cache secrets for the Lambda execution environment lifetime.

---

## 23. Error Handling

### Purpose of This Chapter

This chapter creates stable failure behavior.

### What the Agent Is Looking For

The agent needs:

- Domain error hierarchy.
- Error code naming.
- HTTP status mapping.
- Handler exception structure.
- Logging severity.
- Caller-safe messages.

### Required Rules

- All exceptions must be normalized at the handler boundary.
- Domain errors map to known HTTP responses.
- Known domain failures log as warning.
- Unexpected failures log as error.
- Stack traces and internal details are not returned to callers.

---

## 24. Logging and PII Protection

### Purpose of This Chapter

This chapter makes logs useful without creating payment or privacy risk.

### What the Agent Is Looking For

The agent needs:

- Structured logging format.
- Required log fields.
- Events to log.
- Fields never to log.
- Masking rules.
- Request/response body logging rules.

### Required Rules

- Logs are structured JSON.
- Do not log full request or response bodies.
- Do not log card numbers, CVVs, raw tokens, customer names, secrets, or API keys.
- Include request ID, service, environment, and event name.

---

## 25. Observability, Metrics, and Alerting

### Purpose of This Chapter

This chapter tells agents how production operators will know whether the API is healthy.

### What the Agent Is Looking For

The agent needs:

- Required custom metrics.
- Lambda alarms.
- API Gateway alarms.
- X-Ray tracing rules.
- Business metric expectations.

### Required Rules

- Every payment API Lambda has error, throttle, and duration alarms.
- Critical business events emit metrics.
- Tracing is enabled.
- Alert thresholds are explicit, not left to defaults.

---

## 26. Testing Strategy

### Purpose of This Chapter

This chapter tells agents what confidence means for API work.

### What the Agent Is Looking For

The agent needs:

- Unit test structure.
- Integration test structure.
- Mocking boundaries.
- Required test cases.
- What not to unit test.

### Repository Boundary Guidance

The agent should use these testing boundaries:

- Unit tests for services mock repositories, idempotency handlers, event publishers, and downstream clients.
- Unit tests for handlers mock service dependencies and focus on parsing, validation, response mapping, and error normalization.
- Repository unit tests may mock the DynamoDB client, but must verify key construction, limits, conditional expressions, and item conversion.
- Integration tests should exercise real API contracts and persistence behavior through local emulation or a controlled AWS test environment when available.
- JWT validation should not be unit-tested inside Lambda handlers when API Gateway owns authentication.
- EventBridge delivery should not be unit-tested through AWS; mock publishing in unit tests and cover delivery behavior with integration or contract tests only when required.

### Required Test Coverage

The agent should cover:

- Happy path.
- Required field validation.
- Invalid format validation.
- Authorization failure.
- Idempotency replay.
- Duplicate resource conflict.
- Not found.
- Pagination.
- Repository failure mapping.
- Event publishing behavior.
- Async job submission and status polling, when relevant.

---

## 27. Prohibited Patterns

### Purpose of This Chapter

This chapter gives agents hard-stop review rules.

### What the Agent Is Looking For

The agent needs a list of patterns that should trigger immediate correction or critical findings.

### Required Categories

The prohibited-pattern chapter should include:

- Data and security violations.
- DynamoDB misuse.
- Lambda architecture violations.
- API contract violations.
- Pagination violations.
- Event publishing violations.
- Async boundary violations.
- Spec-quality violations.

### Agent Behavior

When implementing, the agent must remove prohibited patterns.

When reviewing, the agent must report prohibited patterns as high or critical severity, with file and line references when available.

---

## 28. Agent Review Checklist

### Purpose of This Chapter

This chapter turns the book into an executable review process.

### What the Agent Is Looking For

The reviewing agent needs:

- A deterministic checklist.
- Severity guidance.
- Required evidence.
- Common failure modes.
- Output format for findings.

### Review Framework

The agent should review in this order:

1. Pattern fit: API, async API, ETL, batch, or event consumer.
2. Contract completeness: OpenAPI, status codes, schemas, examples.
3. Security: auth, authorization, secrets, PII handling.
4. Payment correctness: idempotency, duplicate prevention, conditional writes.
5. Layering: handler, service, repository, utilities.
6. DynamoDB: access patterns, queries, limits, conditional writes.
7. Reliability: errors, retries, async boundaries, event publishing.
8. Observability: logs, metrics, tracing, alarms.
9. Tests: required cases and meaningful assertions.
10. Prohibited patterns: critical violations.

### Review Output Format

Each finding should include:

- Severity.
- Rule violated.
- Location.
- Why it matters.
- Recommended fix.

Example:

```markdown
Severity: Critical
Rule violated: Every externally callable side-effecting write endpoint must define an idempotency strategy.
Location: handlers/create_payment.py:42
Why it matters: Retried payment requests may create duplicate charges.
Recommended fix: Require idempotency_key, check idempotency before side effects, and replay the original response on duplicate keys.
```

---

## 29. Complete Reference Example

### Purpose of This Chapter

This chapter gives the agent a known-good implementation to imitate.

### What the Agent Is Looking For

The agent needs:

- A complete endpoint example.
- File-by-file implementation.
- Notes explaining why each part exists.
- Tests.
- Infrastructure.
- OpenAPI contract.

### Recommended Structure

The reference example should include:

- `openapi/payment-api.yaml`
- `handlers/create_payment.py`
- `services/payment_service.py`
- `repositories/payment_repository.py`
- `models/payment.py`
- `models/errors.py`
- `validators/payment_validator.py`
- `utils/response.py`
- `utils/logger.py`
- `utils/idempotency.py`
- `utils/events.py`
- `infrastructure/cdk/*.py`
- `tests/unit/...`
- `tests/integration/...`

### Golden Path and Anti-Example

This chapter should include both:

- A golden path implementation that follows the recipe exactly.
- An anti-example of the same endpoint showing common violations.

The anti-example should show why the pattern is unsafe, such as:

- Business logic in the handler.
- No idempotency strategy.
- Direct DynamoDB calls from the service or handler.
- Raw exception details returned to callers.
- Sensitive data in logs or events.
- Event published before durable persistence.

### Agent Instruction

The agent should prefer adapting the reference example over inventing a new structure.

---

## 30. Chapter File Template

### Purpose of This Chapter

This chapter defines the standard shape for each standalone chapter Markdown file.

### Template

Use this structure when splitting this book into separate chapter files:

```markdown
# Chapter N: [Chapter Name]

## Intent

[Why this chapter exists and what risk it controls.]

## Agent Goal

[What the agent should be able to do after reading this chapter.]

## When This Applies

[Signals that this chapter is relevant.]

## Required Inputs

[Information the agent should inspect before applying this chapter.]

## Rules

| Level | Rule | Rationale |
|---|---|---|
| Must | [Rule] | [Why] |
| Should | [Rule] | [Why] |
| Never | [Prohibited rule] | [Why] |

## Mandatory Standard

[The outcome that must be true regardless of implementation choice.]

## Implementation Pattern

[One approved way to satisfy the mandatory standard using code, configuration, schema, diagram, or workflow.]

## Service Exceptions

[Allowed deviations, required approval, and compensating controls.]

## Agent Output

[Files, sections, tests, or review findings the agent should produce.]

## Review Checklist

- [ ] [Concrete check]
- [ ] [Concrete check]
- [ ] [Concrete check]

## Common Mistakes

[Mistakes agents or engineers often make.]

## Examples

[Good examples and bad examples.]

## Related Chapters

[Links to related chapter files.]
```

### File Naming Recommendation

Use stable numeric prefixes so agents and humans can reference chapters consistently:

```text
00-intent.md
01-agent-operating-model.md
02-inputs-outputs-done.md
03-api-pattern-decision-framework.md
04-required-context.md
05-domain-vocabulary.md
06-service-exceptions.md
07-reference-architecture.md
08-api-contract-design.md
09-request-response-standards.md
10-pagination.md
11-authentication-authorisation.md
12-validation.md
13-idempotency.md
14-async-boundary.md
15-directory-structure.md
16-naming-conventions.md
17-lambda-api-gateway-infrastructure.md
18-business-logic-layer.md
19-data-access-dynamodb.md
20-domain-events.md
21-secrets-configuration.md
22-error-handling.md
23-logging-pii.md
24-observability-alerting.md
25-testing-strategy.md
26-prohibited-patterns.md
27-agent-review-checklist.md
28-reference-example.md
```

---

## Closing Note

This version is intentionally structured for agents first.

The next step is to turn each chapter into its own Markdown file using the Chapter File Template. Each chapter should be independently readable, but the rules, examples, and review checklists should remain consistent across the whole recipe book.
