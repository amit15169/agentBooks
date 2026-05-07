# L0 Pattern: API Development Recipe Book

**The opinionated, concrete guide to building payment-grade REST APIs on AWS Serverless**

Version: 0.2 (Draft — Bootstrap from team knowledge)
Domain: Payment Systems
Stack: Python | AWS Lambda | API Gateway | DynamoDB | AWS Serverless
Last Updated: May 2026

---

> **How to use this book:** This is not a tutorial. It is a recipe. Every section tells you exactly how we build APIs here — the pattern, the code, and why. When you build a new API endpoint, open this book. Follow the recipe. Do not invent a new way.

---

## Table of Contents

1. [When to Use This Pattern](#1-when-to-use-this-pattern)
2. [Reference Architecture](#2-reference-architecture)
3. [Lambda & API Gateway Infrastructure Config](#3-lambda--api-gateway-infrastructure-config)
4. [Directory & File Structure](#4-directory--file-structure)
5. [Naming Conventions](#5-naming-conventions)
6. [API Contract Design](#6-api-contract-design)
7. [Request & Response Standards](#7-request--response-standards)
8. [Pagination — API Layer](#8-pagination--api-layer)
9. [Authentication & Authorisation](#9-authentication--authorisation)
10. [Input Validation](#10-input-validation)
11. [Business Logic Layer](#11-business-logic-layer)
12. [Idempotency Pattern](#12-idempotency-pattern)
13. [Data Access Layer — DynamoDB Patterns](#13-data-access-layer--dynamodb-patterns)
14. [Domain Event Publishing](#14-domain-event-publishing)
15. [Async Boundary Pattern](#15-async-boundary-pattern)
16. [Error Handling](#16-error-handling)
17. [Logging Standards](#17-logging-standards)
18. [Secrets Management](#18-secrets-management)
19. [Testing Patterns](#19-testing-patterns)
20. [Observability & Alerting](#20-observability--alerting)
21. [Prohibited Patterns](#21-prohibited-patterns)
22. [Complete Reference Example](#22-complete-reference-example)

---

## 1. When to Use This Pattern

Use the API pattern when:

- You are exposing a business capability to internal or external consumers via HTTP
- The operation is synchronous — the caller expects a response immediately
- The payload is small to medium (< 6MB)
- The operation completes within 29 seconds (API Gateway timeout limit)

Do NOT use the API pattern when:

- The operation takes longer than 29 seconds → use the Async Boundary Pattern (Section 15)
- You are processing large datasets → use the ETL or Batch pattern
- You are handling events triggered by other services → use EventBridge consumer pattern

---

## 2. Reference Architecture

```
Client / Consumer
        │
        │ HTTPS
        ▼
┌───────────────────┐
│   API Gateway     │  ← Request routing, throttling, auth (JWT validation)
│  (REST API)       │
└────────┬──────────┘
         │ Lambda Proxy Integration
         ▼
┌───────────────────┐
│  Lambda Handler   │  ← Thin handler — parse, validate, delegate, respond
│  (Python 3.12)    │
└────────┬──────────┘
         │
    ┌────┴────────┐
    ▼             ▼
┌────────┐   ┌──────────────┐
│Service │   │  Repository  │  ← All DynamoDB access goes through repository
│ Layer  │   │   Layer      │
└────────┘   └──────┬───────┘
                    │
                    ▼
             ┌────────────┐
             │  DynamoDB  │
             └────────────┘

Supporting Services (injected as dependencies):
- AWS Secrets Manager (credentials)
- CloudWatch (logs, metrics)
- X-Ray (tracing)
- EventBridge (outbound domain events, if needed)
```

**Key principle:** API Gateway handles auth and throttling. Lambda handles business logic. DynamoDB handles persistence. Each layer has one job.

---

## 3. Lambda & API Gateway Infrastructure Config

### Standard Lambda Configuration

Every Lambda function in a payment API must be configured consistently. Do not leave these at defaults.

```python
# infrastructure/cdk/lambda_stack.py

from aws_cdk import (
    aws_lambda as lambda_,
    aws_iam as iam,
    Duration,
    Stack,
)

def create_payment_lambda(self, scope: Stack, env: str) -> lambda_.Function:
    return lambda_.Function(
        scope, "CreatePaymentFunction",
        function_name=f"payments-create-payment-{env}",
        runtime=lambda_.Runtime.PYTHON_3_12,
        handler="handlers.create_payment.handler",
        code=lambda_.Code.from_asset("src"),

        # Memory: 256MB for standard endpoints, 512MB for data-heavy list/query endpoints
        memory_size=256,

        # Timeout: always 29s — API Gateway hard limit. Never set lower unless you have a reason.
        timeout=Duration.seconds(29),

        # Tracing: always active for payment APIs
        tracing=lambda_.Tracing.ACTIVE,

        # Environment variables: names only — values come from Secrets Manager at runtime
        environment={
            "SERVICE_NAME": "payments",
            "ENVIRONMENT": env,
            "PAYMENTS_TABLE_NAME": f"payments-{env}",
            "IDEMPOTENCY_TABLE_NAME": f"payments-idempotency-{env}",
            "PROCESSOR_SECRET_NAME": f"payments/processor-credentials/{env}",
            "EVENTS_BUS_NAME": f"tps-domain-events-{env}",
            "LOG_LEVEL": "INFO",
        },

        # Reserved concurrency: set explicitly on payment-critical functions.
        # Prevents a noisy neighbour Lambda from consuming all concurrency.
        reserved_concurrent_executions=50,  # Tune per function — do not leave as None

        # Layers: shared utilities (logger, response builder, etc.)
        layers=[shared_utils_layer],
    )
```

### Standard API Gateway Configuration

```python
# infrastructure/cdk/api_stack.py

from aws_cdk import aws_apigateway as apigw

api = apigw.RestApi(
    self, "PaymentsApi",
    rest_api_name=f"payments-api-{env}",
    description="TPS Payments API",

    # Default throttling — applied to all methods unless overridden at method level
    default_method_options=apigw.MethodOptions(
        throttling_rate_limit=100,        # Requests per second
        throttling_burst_limit=200,
    ),

    # Deploy options
    deploy_options=apigw.StageOptions(
        stage_name=env,
        throttling_rate_limit=500,
        throttling_burst_limit=1000,
        logging_level=apigw.MethodLoggingLevel.INFO,
        data_trace_enabled=False,         # Never enable in prod — logs full request/response
        metrics_enabled=True,
        tracing_enabled=True,
    ),
)

# JWT Authoriser (Cognito or custom)
authorizer = apigw.CognitoUserPoolsAuthorizer(
    self, "PaymentsAuthoriser",
    cognito_user_pools=[user_pool],
    authorizer_name="payments-jwt-authoriser",
    results_cache_ttl=Duration.seconds(300),  # Cache auth result for 5 minutes
)
```

### Lambda IAM Role — Least Privilege

```python
# Grant only what the function needs. Never use AdministratorAccess or broad wildcards.

# DynamoDB access — table-specific, not account-wide
payments_table.grant_read_write_data(lambda_fn)
idempotency_table.grant_read_write_data(lambda_fn)

# Secrets Manager — specific secret only
lambda_fn.add_to_role_policy(iam.PolicyStatement(
    actions=["secretsmanager:GetSecretValue"],
    resources=[f"arn:aws:secretsmanager:{region}:{account}:secret:payments/processor-credentials/{env}-*"],
))

# EventBridge — specific bus only
lambda_fn.add_to_role_policy(iam.PolicyStatement(
    actions=["events:PutEvents"],
    resources=[f"arn:aws:events:{region}:{account}:event-bus/tps-domain-events-{env}"],
))
```

### Rules
- Always set `memory_size` explicitly — do not rely on the 128MB default
- Always set `timeout` to 29 seconds for API-facing Lambdas
- Always set `reserved_concurrent_executions` on payment-critical functions
- Always enable `tracing=ACTIVE`
- Never set `data_trace_enabled=True` in production — it logs full request/response bodies
- Never use wildcard IAM permissions — grant per-resource, per-action

---

## 4. Directory & File Structure

```
service-name/
├── src/
│   ├── handlers/
│   │   ├── __init__.py
│   │   ├── create_payment.py       # One handler per endpoint
│   │   ├── get_payment.py
│   │   └── list_payments.py
│   ├── services/
│   │   ├── __init__.py
│   │   └── payment_service.py      # Business logic — no AWS SDK calls here
│   ├── repositories/
│   │   ├── __init__.py
│   │   └── payment_repository.py   # All DynamoDB access here
│   ├── models/
│   │   ├── __init__.py
│   │   ├── payment.py              # Domain models (dataclasses)
│   │   └── errors.py              # Domain error types
│   ├── validators/
│   │   ├── __init__.py
│   │   └── payment_validator.py    # Input validation logic
│   └── utils/
│       ├── __init__.py
│       ├── response.py            # Standard HTTP response builder
│       ├── logger.py              # Structured logger setup
│       ├── idempotency.py         # Idempotency key handling
│       ├── events.py              # Domain event publisher
│       └── pagination.py          # Cursor encode/decode helpers
├── tests/
│   ├── unit/
│   │   ├── handlers/
│   │   ├── services/
│   │   └── validators/
│   └── integration/
│       └── test_payment_api.py
├── infrastructure/
│   └── cdk/
│       ├── api_stack.py
│       └── lambda_stack.py
├── openapi/
│   └── payment-api.yaml           # OpenAPI 3.0 spec
├── requirements.txt
├── requirements-dev.txt
└── template.yaml                  # SAM / CDK entry point
```

**Rules:**
- One handler file per API endpoint. Never put multiple endpoints in one handler file.
- Business logic lives in `services/`. Handlers are thin.
- All DynamoDB access goes through `repositories/`. Never call DynamoDB directly from handlers or services.
- Domain models are dataclasses in `models/`. Never pass raw dicts between layers.

---

## 5. Naming Conventions

### Files and Modules
```
handlers/create_payment.py      ✓   (verb_noun pattern)
handlers/payment_create.py      ✗   (noun first — avoid)
handlers/payments.py            ✗   (too generic — avoid)
```

### Functions
```python
# Handlers — always named "handler"
def handler(event: dict, context: LambdaContext) -> dict: ...

# Services — verb_noun
def create_payment(request: CreatePaymentRequest) -> Payment: ...
def get_payment_by_id(payment_id: str) -> Payment | None: ...
def list_payments_by_merchant(merchant_id: str) -> list[Payment]: ...

# Repositories — verb_noun, no business language
def put_item(payment: Payment) -> None: ...
def get_item(payment_id: str) -> Payment | None: ...
def query_by_merchant(merchant_id: str) -> list[Payment]: ...
```

### DynamoDB Table and Key Names
```
Table name:     {service}-{env}                     payments-prod
Partition key:  PK (always PK — not payment_id)
Sort key:       SK (always SK — not created_at)
GSI name:       {attribute}-index                   merchant-index
GSI partition:  {Attribute}PK                       MerchantPK
GSI sort:       {Attribute}SK                       MerchantSK
```

### Environment Variables
```
PAYMENTS_TABLE_NAME             ✓
TABLE                           ✗   (too generic)
paymentsTableName               ✗   (camelCase — avoid)
```

---

## 6. API Contract Design

### OpenAPI Spec First

Always write the OpenAPI spec before writing any code. The spec is the contract. Code is the implementation.

```yaml
# openapi/payment-api.yaml

openapi: 3.0.3
info:
  title: Payment API
  version: "1.0"
  description: Payment processing API for TPS platform

servers:
  - url: https://api.{env}.tps.example.com/v1
    variables:
      env:
        enum: [dev, staging, prod]
        default: dev

paths:
  /payments:
    post:
      operationId: createPayment
      summary: Create a new payment
      tags: [Payments]
      security:
        - BearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreatePaymentRequest'
            example:
              idempotency_key: "order-12345-attempt-1"
              merchant_id: "mer_abc123"
              amount: 9999
              currency: "AUD"
              payment_method:
                type: "card"
                token: "tok_xyz789"
      responses:
        '201':
          description: Payment created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/PaymentResponse'
        '400':
          $ref: '#/components/responses/ValidationError'
        '401':
          $ref: '#/components/responses/Unauthorised'
        '409':
          $ref: '#/components/responses/Conflict'
        '422':
          $ref: '#/components/responses/UnprocessableEntity'
        '500':
          $ref: '#/components/responses/InternalError'

components:
  schemas:
    CreatePaymentRequest:
      type: object
      required: [idempotency_key, merchant_id, amount, currency, payment_method]
      properties:
        idempotency_key:
          type: string
          maxLength: 100
          description: Caller-provided unique key for idempotent retry safety
        merchant_id:
          type: string
          pattern: '^mer_[a-z0-9]{6,}$'
        amount:
          type: integer
          minimum: 1
          maximum: 9999999
          description: Amount in minor units (cents)
        currency:
          type: string
          enum: [AUD, USD, GBP, EUR]
        payment_method:
          $ref: '#/components/schemas/PaymentMethod'

    PaymentResponse:
      type: object
      properties:
        payment_id:
          type: string
        status:
          type: string
          enum: [pending, authorised, declined, failed]
        amount:
          type: integer
        currency:
          type: string
        created_at:
          type: string
          format: date-time

    ErrorResponse:
      type: object
      required: [error_code, message, request_id]
      properties:
        error_code:
          type: string
        message:
          type: string
        request_id:
          type: string
        details:
          type: array
          items:
            type: object
            properties:
              field:
                type: string
              message:
                type: string

  responses:
    ValidationError:
      description: Request body is malformed or missing required fields
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ErrorResponse'
          example:
            error_code: VALIDATION_ERROR
            message: Request validation failed
            request_id: req_abc123
            details:
              - field: amount
                message: Must be a positive integer

  securitySchemes:
    BearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

---

## 7. Request & Response Standards

### Request Rules
- All request bodies are JSON (`Content-Type: application/json`)
- All amounts are in minor units (cents), never decimals
- All timestamps are ISO 8601 UTC (`2026-04-15T10:30:00Z`)
- All IDs follow the `{prefix}_{alphanumeric}` pattern (`pay_abc123`, `mer_xyz789`)
- All requests requiring write operations MUST include an `idempotency_key`

### Response Rules
- Always return `Content-Type: application/json`
- Always include `request_id` in every response (success and error)
- Success responses use 2xx status codes
- Error responses always include `error_code`, `message`, and `request_id`
- Never include internal stack traces, table names, or AWS ARNs in responses

### Standard HTTP Status Codes We Use

| Status | When to Use |
|---|---|
| 200 OK | GET, successful retrieval |
| 201 Created | POST, resource successfully created |
| 202 Accepted | POST, async operation accepted — use Async Boundary Pattern (Section 15) |
| 204 No Content | DELETE, successful with no body |
| 400 Bad Request | Malformed JSON, missing required fields |
| 401 Unauthorised | Missing or invalid auth token |
| 403 Forbidden | Valid token but insufficient permissions |
| 404 Not Found | Resource does not exist |
| 409 Conflict | Duplicate resource (different idempotency key, same business key) |
| 422 Unprocessable Entity | Valid JSON but failed business validation (e.g., card declined) |
| 429 Too Many Requests | Rate limit exceeded |
| 500 Internal Server Error | Unexpected server error |
| 503 Service Unavailable | Downstream dependency unavailable |

---

## 8. Pagination — API Layer

### The Rule

All list endpoints are paginated. There are no exceptions. An unpaginated list endpoint will eventually return too many records, time out, and cause a production incident.

### Standard Pagination Contract

Callers send a `limit` and optional `cursor`. The response includes a `next_cursor` when more results exist. When `next_cursor` is absent (or null), the caller has reached the last page.

**Request:**
```
GET /payments?limit=20&cursor=eyJQSyI6Ik1FUiNtZXJfYWJjMTIzIn0=
```

**Response:**
```json
{
  "items": ["..."],
  "pagination": {
    "count": 20,
    "next_cursor": "eyJQSyI6Ik1FUiNtZXJfYWJjMTIzIn0=",
    "has_more": true
  },
  "request_id": "req_abc123"
}
```

When on the last page:
```json
{
  "items": ["..."],
  "pagination": {
    "count": 7,
    "next_cursor": null,
    "has_more": false
  },
  "request_id": "req_abc123"
}
```

### Cursor Implementation

The cursor is a base64-encoded JSON object wrapping the DynamoDB `LastEvaluatedKey`. Callers never see or construct raw DynamoDB keys.

```python
# utils/pagination.py

import base64
import json

def encode_cursor(last_evaluated_key: dict) -> str:
    """Encode a DynamoDB LastEvaluatedKey into an opaque cursor string."""
    json_str = json.dumps(last_evaluated_key, default=str)
    return base64.urlsafe_b64encode(json_str.encode()).decode()

def decode_cursor(cursor: str) -> dict:
    """Decode a cursor string back into a DynamoDB ExclusiveStartKey."""
    try:
        json_str = base64.urlsafe_b64decode(cursor.encode()).decode()
        return json.loads(json_str)
    except Exception:
        raise ValidationError("cursor", "Invalid or malformed pagination cursor")

def parse_limit(raw: str | None, default: int = 20, maximum: int = 100) -> int:
    """Parse and clamp the limit query parameter."""
    if raw is None:
        return default
    try:
        value = int(raw)
    except (ValueError, TypeError):
        raise ValidationError("limit", "limit must be an integer")
    if value < 1:
        raise ValidationError("limit", "limit must be at least 1")
    return min(value, maximum)  # Never trust the caller's limit — always cap it
```

### In the Handler

```python
# handlers/list_payments.py

from utils.pagination import encode_cursor, decode_cursor, parse_limit

def handler(event: dict, context: LambdaContext) -> dict:
    logger = get_logger(context)
    params = event.get("queryStringParameters") or {}

    try:
        limit = parse_limit(params.get("limit"), default=20, maximum=100)
        cursor = params.get("cursor")
        exclusive_start_key = decode_cursor(cursor) if cursor else None
    except ValidationError as e:
        return build_error_response(400, "VALIDATION_ERROR", e.message, context)

    caller_merchant_id = event["requestContext"]["authorizer"]["claims"]["custom:merchant_id"]

    try:
        service = _build_service()
        payments, next_key = service.list_payments_by_merchant(
            merchant_id=caller_merchant_id,
            limit=limit,
            exclusive_start_key=exclusive_start_key,
        )
        next_cursor = encode_cursor(next_key) if next_key else None

        return build_success_response(200, {
            "items": [p.to_dict() for p in payments],
            "pagination": {
                "count": len(payments),
                "next_cursor": next_cursor,
                "has_more": next_cursor is not None,
            },
        }, context)

    except TpsBaseError as e:
        logger.warning("domain_error", error_code=e.error_code, message=e.message)
        return build_domain_error_response(e, context)

    except Exception as e:
        logger.error("unexpected_error", error=str(e), exc_info=True)
        return build_error_response(500, "INTERNAL_ERROR", "An unexpected error occurred", context)
```

### Rules
- Default `limit` is 20. Maximum `limit` is 100. Never allow unlimited queries.
- Never expose raw DynamoDB `LastEvaluatedKey` to callers — always encode as an opaque cursor.
- Never accept a raw DynamoDB key from callers — always decode through `decode_cursor`.
- Always include `has_more` and `next_cursor` in the response — do not make callers infer from item count.
- Document the pagination contract in the OpenAPI spec on every list endpoint.

---

## 9. Authentication & Authorisation

### Authentication (Who are you?)

Authentication is handled at the API Gateway level using JWT validation. Lambda handlers receive a pre-validated identity in the event. **Never re-validate the JWT inside Lambda.**

```python
# handlers/create_payment.py

def handler(event: dict, context: LambdaContext) -> dict:
    # Identity is injected by API Gateway authoriser — do not re-validate
    caller_identity = event["requestContext"]["authorizer"]["claims"]
    merchant_id = caller_identity["custom:merchant_id"]
    caller_role = caller_identity["custom:role"]
    ...
```

### Authorisation (What can you do?)

Authorisation is handled in the service layer, not the handler.

```python
# services/payment_service.py

def create_payment(
    request: CreatePaymentRequest,
    caller_merchant_id: str,
    caller_role: str
) -> Payment:

    # Authorisation check — merchant can only create payments for themselves
    if request.merchant_id != caller_merchant_id:
        raise ForbiddenError(
            f"Merchant {caller_merchant_id} cannot create payments for {request.merchant_id}"
        )
    ...
```

**Rules:**
- API Gateway validates the JWT. Lambda trusts it.
- Service layer enforces business-level permissions.
- Never put authorisation logic in the handler.
- Always log authorisation failures with caller identity and attempted resource.

---

## 10. Input Validation

### Two Levels of Validation

**Level 1 — Schema Validation (in handler):** Does the request match the expected shape? Are required fields present? Are types correct?

**Level 2 — Business Validation (in service):** Does the request make business sense? Is the merchant active? Is the amount within allowed limits?

```python
# validators/payment_validator.py

from dataclasses import dataclass

@dataclass
class ValidationError:
    field: str
    message: str

def validate_create_payment_request(body: dict) -> list[ValidationError]:
    errors = []

    required_fields = ["idempotency_key", "merchant_id", "amount", "currency", "payment_method"]
    for field in required_fields:
        if field not in body:
            errors.append(ValidationError(field=field, message=f"{field} is required"))

    if errors:
        return errors  # Return early — no point validating further if required fields missing

    if not isinstance(body["amount"], int) or body["amount"] <= 0:
        errors.append(ValidationError(field="amount", message="Must be a positive integer in minor units"))

    if body["amount"] > 9_999_999:
        errors.append(ValidationError(field="amount", message="Exceeds maximum allowed amount"))

    if body["currency"] not in ["AUD", "USD", "GBP", "EUR"]:
        errors.append(ValidationError(field="currency", message=f"Unsupported currency: {body['currency']}"))

    if not re.match(r'^mer_[a-z0-9]{6,}$', body["merchant_id"]):
        errors.append(ValidationError(field="merchant_id", message="Invalid merchant_id format"))

    if len(body["idempotency_key"]) > 100:
        errors.append(ValidationError(field="idempotency_key", message="Must be 100 characters or fewer"))

    return errors
```

```python
# handlers/create_payment.py

def handler(event: dict, context: LambdaContext) -> dict:
    logger = get_logger(context)

    try:
        body = json.loads(event.get("body") or "{}")
    except json.JSONDecodeError:
        return build_error_response(400, "INVALID_JSON", "Request body is not valid JSON", context)

    validation_errors = validate_create_payment_request(body)
    if validation_errors:
        return build_validation_error_response(validation_errors, context)

    ...
```

---

## 11. Business Logic Layer

### The Service Layer Contract

The service layer contains all business logic. It has no knowledge of HTTP, Lambda events, or DynamoDB. It takes domain models in and returns domain models out.

```python
# services/payment_service.py

from models.payment import Payment, CreatePaymentRequest, PaymentStatus
from models.errors import DuplicatePaymentError, ForbiddenError, ProcessorError
from repositories.payment_repository import PaymentRepository
from utils.idempotency import IdempotencyHandler

class PaymentService:

    def __init__(
        self,
        payment_repository: PaymentRepository,
        idempotency_handler: IdempotencyHandler,
    ):
        # Dependencies are injected — never instantiate inside the service
        self._repo = payment_repository
        self._idempotency = idempotency_handler

    def create_payment(
        self,
        request: CreatePaymentRequest,
        caller_merchant_id: str,
    ) -> Payment:

        # 1. Authorisation
        if request.merchant_id != caller_merchant_id:
            raise ForbiddenError(f"Cannot create payment for merchant {request.merchant_id}")

        # 2. Idempotency check
        existing = self._idempotency.get(request.idempotency_key)
        if existing:
            return existing

        # 3. Business validation
        if request.amount > 1_000_000 and request.requires_additional_verification is False:
            raise BusinessValidationError("Payments over $10,000 require additional verification")

        # 4. Create domain object
        payment = Payment(
            payment_id=generate_payment_id(),
            merchant_id=request.merchant_id,
            amount=request.amount,
            currency=request.currency,
            status=PaymentStatus.PENDING,
            idempotency_key=request.idempotency_key,
            created_at=datetime.utcnow(),
        )

        # 5. Persist
        self._repo.create(payment)

        # 6. Record idempotency key
        self._idempotency.record(request.idempotency_key, payment)

        return payment
```

**Rules:**
- Services are classes. Dependencies are injected via constructor.
- Services never import boto3 directly.
- Services never build HTTP responses.
- Services raise domain errors — not HTTP errors.

---

## 12. Idempotency Pattern

### Why Idempotency is Non-Negotiable

Payment APIs are called over unreliable networks. Callers retry on timeout. Without idempotency, a network timeout on the response causes the caller to retry, creating a duplicate payment. This is a payment correctness issue, not a nice-to-have.

**Rule: Every write endpoint (POST, PUT, PATCH, DELETE) must implement idempotency.**

### How It Works

1. Caller provides an `idempotency_key` (a unique string they generate — e.g., `order-12345-attempt-1`)
2. Before processing, check if this key has been seen before
3. If seen: return the exact same response as the first time — do not process again
4. If not seen: process, persist the result, store the key with the result
5. The key expires after 24 hours (configurable per domain)

### Idempotency Table Design

```
Table: payments-idempotency-{env}

PK: IDEM#{idempotency_key}
SK: METADATA

Attributes:
- idempotency_key    (string)
- resource_id        (string)  — e.g., payment_id of the created resource
- response_body      (string)  — JSON-serialised response to replay
- created_at         (string)  — ISO 8601
- ttl                (number)  — Unix epoch — DynamoDB TTL for auto-expiry
```

### IdempotencyHandler Implementation

```python
# utils/idempotency.py

import boto3
import json
import os
from datetime import datetime, timedelta
from models.payment import Payment

IDEMPOTENCY_TTL_HOURS = 24

class IdempotencyHandler:

    def __init__(self, table_name: str | None = None):
        self._dynamodb = boto3.resource("dynamodb")
        self._table = self._dynamodb.Table(
            table_name or os.environ["IDEMPOTENCY_TABLE_NAME"]
        )

    def get(self, idempotency_key: str) -> Payment | None:
        """Return the previously stored result for this key, or None if not seen before."""
        response = self._table.get_item(
            Key={
                "PK": f"IDEM#{idempotency_key}",
                "SK": "METADATA",
            }
        )
        item = response.get("Item")
        if not item:
            return None
        return Payment(**json.loads(item["response_body"]))

    def record(self, idempotency_key: str, payment: Payment) -> None:
        """Store the result so future duplicate requests get the same response."""
        ttl = int((datetime.utcnow() + timedelta(hours=IDEMPOTENCY_TTL_HOURS)).timestamp())
        self._table.put_item(
            Item={
                "PK": f"IDEM#{idempotency_key}",
                "SK": "METADATA",
                "idempotency_key": idempotency_key,
                "resource_id": payment.payment_id,
                "response_body": json.dumps(payment.to_dict(), default=str),
                "created_at": datetime.utcnow().isoformat(),
                "ttl": ttl,
            },
            ConditionExpression="attribute_not_exists(PK)",  # First write wins
        )
```

### Rules
- Check idempotency key **before** any processing or side effects
- Record idempotency key **after** successful persistence — not before
- Return the **exact same response** on a duplicate — not a new resource
- Use a **separate DynamoDB table** for idempotency records
- Set a **TTL** on idempotency records — 24 hours is standard for payment APIs
- Idempotency keys are **caller-generated** — the API does not generate them
- Never use the idempotency key as the payment ID — they serve different purposes

---

## 13. Data Access Layer — DynamoDB Patterns

### Access Pattern First — Always

Before writing any DynamoDB code, define your access patterns. The table design follows from the access patterns — not the other way around.

```
Access Patterns for Payments Table:
1. Get payment by payment_id                → PK: PAY#{payment_id}  SK: METADATA
2. List payments by merchant                → GSI: MerchantPK=MER#{merchant_id}  SK=created_at
3. Get payment by idempotency_key           → GSI: IdempotencyPK=IDEM#{key}
```

### Table Design

```python
# infrastructure/cdk/dynamodb_stack.py

from aws_cdk import (
    aws_dynamodb as dynamodb,
    RemovalPolicy,
)

table = dynamodb.Table(
    self, "PaymentsTable",
    table_name=f"payments-{env}",
    partition_key=dynamodb.Attribute(name="PK", type=dynamodb.AttributeType.STRING),
    sort_key=dynamodb.Attribute(name="SK", type=dynamodb.AttributeType.STRING),
    billing_mode=dynamodb.BillingMode.PAY_PER_REQUEST,
    point_in_time_recovery=True,         # Always — for payments
    encryption=dynamodb.TableEncryption.AWS_MANAGED,
    removal_policy=RemovalPolicy.RETAIN, # Never destroy payment data
)

table.add_global_secondary_index(
    index_name="merchant-index",
    partition_key=dynamodb.Attribute(name="MerchantPK", type=dynamodb.AttributeType.STRING),
    sort_key=dynamodb.Attribute(name="MerchantSK", type=dynamodb.AttributeType.STRING),
)
```

### Repository Pattern

```python
# repositories/payment_repository.py

import boto3
from boto3.dynamodb.conditions import Key
from models.payment import Payment
import os

class PaymentRepository:

    def __init__(self, table_name: str | None = None):
        self._dynamodb = boto3.resource("dynamodb")
        self._table = self._dynamodb.Table(
            table_name or os.environ["PAYMENTS_TABLE_NAME"]
        )

    def create(self, payment: Payment) -> None:
        item = self._to_dynamo_item(payment)
        try:
            self._table.put_item(
                Item=item,
                ConditionExpression="attribute_not_exists(PK)",  # Prevent overwrites
            )
        except self._dynamodb.meta.client.exceptions.ConditionalCheckFailedException:
            raise DuplicatePaymentError(f"Payment {payment.payment_id} already exists")

    def get_by_id(self, payment_id: str) -> Payment | None:
        response = self._table.get_item(
            Key={
                "PK": f"PAY#{payment_id}",
                "SK": "METADATA",
            }
        )
        item = response.get("Item")
        return self._from_dynamo_item(item) if item else None

    def list_by_merchant(
        self,
        merchant_id: str,
        limit: int = 20,
        last_evaluated_key: dict | None = None,
    ) -> tuple[list[Payment], dict | None]:
        kwargs = {
            "IndexName": "merchant-index",
            "KeyConditionExpression": Key("MerchantPK").eq(f"MER#{merchant_id}"),
            "ScanIndexForward": False,  # Most recent first
            "Limit": min(limit, 100),   # Hard cap at 100
        }
        if last_evaluated_key:
            kwargs["ExclusiveStartKey"] = last_evaluated_key

        response = self._table.query(**kwargs)
        payments = [self._from_dynamo_item(item) for item in response.get("Items", [])]
        next_key = response.get("LastEvaluatedKey")
        return payments, next_key

    def _to_dynamo_item(self, payment: Payment) -> dict:
        return {
            "PK": f"PAY#{payment.payment_id}",
            "SK": "METADATA",
            "MerchantPK": f"MER#{payment.merchant_id}",
            "MerchantSK": payment.created_at.isoformat(),
            "payment_id": payment.payment_id,
            "merchant_id": payment.merchant_id,
            "amount": payment.amount,
            "currency": payment.currency,
            "status": payment.status.value,
            "idempotency_key": payment.idempotency_key,
            "created_at": payment.created_at.isoformat(),
        }

    def _from_dynamo_item(self, item: dict) -> Payment:
        return Payment(
            payment_id=item["payment_id"],
            merchant_id=item["merchant_id"],
            amount=int(item["amount"]),
            currency=item["currency"],
            status=PaymentStatus(item["status"]),
            idempotency_key=item["idempotency_key"],
            created_at=datetime.fromisoformat(item["created_at"]),
        )
```

---

## 14. Domain Event Publishing

### When to Publish Events

Publish a domain event when a significant state change occurs that other parts of the system may need to react to. In a payment context: `PaymentCreated`, `PaymentAuthorised`, `PaymentDeclined`, `PaymentRefunded`.

**Rule: Publish events after a successful persist — never before.**

### Event Envelope Structure

All domain events share a standard envelope. Do not invent per-event envelope shapes.

```json
{
  "event_id": "evt_abc123",
  "event_type": "payment.created",
  "event_version": "1.0",
  "occurred_at": "2026-05-01T10:30:00Z",
  "source": "payments-service",
  "payload": {
    "payment_id": "pay_xyz789",
    "merchant_id": "mer_abc123",
    "amount": 9999,
    "currency": "AUD",
    "status": "pending"
  }
}
```

### Event Naming Convention

```
{domain}.{past_tense_verb}

payment.created          ✓
payment.authorised       ✓
payment.declined         ✓
payment.refund_initiated ✓
PaymentCreated           ✗  (PascalCase — avoid)
create_payment           ✗  (present tense — avoid)
```

### EventPublisher Implementation

```python
# utils/events.py

import boto3
import json
import os
import uuid
from datetime import datetime

class EventPublisher:

    def __init__(self, bus_name: str | None = None):
        self._client = boto3.client("events")
        self._bus_name = bus_name or os.environ["EVENTS_BUS_NAME"]
        self._source = os.environ.get("SERVICE_NAME", "unknown-service")

    def publish(self, event_type: str, payload: dict, event_version: str = "1.0") -> None:
        """Publish a domain event to EventBridge. Best-effort — does not throw on failure."""
        envelope = {
            "event_id": f"evt_{uuid.uuid4().hex[:12]}",
            "event_type": event_type,
            "event_version": event_version,
            "occurred_at": datetime.utcnow().isoformat() + "Z",
            "source": self._source,
            "payload": payload,
        }
        try:
            self._client.put_events(
                Entries=[{
                    "Source": self._source,
                    "DetailType": event_type,
                    "Detail": json.dumps(envelope, default=str),
                    "EventBusName": self._bus_name,
                }]
            )
        except Exception as e:
            # Log but do not raise — payment is already persisted.
            # Implement outbox pattern if guaranteed delivery is required.
            import logging
            logging.error(f"Failed to publish event {event_type}: {e}")
```

### In the Service Layer

```python
# services/payment_service.py

class PaymentService:

    def __init__(
        self,
        payment_repository: PaymentRepository,
        idempotency_handler: IdempotencyHandler,
        event_publisher: EventPublisher,
    ):
        self._repo = payment_repository
        self._idempotency = idempotency_handler
        self._events = event_publisher

    def create_payment(self, request: CreatePaymentRequest, caller_merchant_id: str) -> Payment:

        # ... idempotency check, business validation, create payment object ...

        # 1. Persist first
        self._repo.create(payment)

        # 2. Record idempotency
        self._idempotency.record(request.idempotency_key, payment)

        # 3. Publish event LAST — after all persistence is complete
        self._events.publish(
            event_type="payment.created",
            payload={
                "payment_id": payment.payment_id,
                "merchant_id": payment.merchant_id,
                "amount": payment.amount,
                "currency": payment.currency,
                "status": payment.status.value,
            }
        )

        return payment
```

### Rules
- Always publish **after** successful persistence — never before
- Event publishing is **best-effort** by default — do not fail the API call if EventBridge is unavailable
- If guaranteed delivery is required, implement the **outbox pattern** — store the event in DynamoDB atomically with the business record
- Never publish sensitive data in events — no card numbers, tokens, or CVVs in payloads
- Always include `payment_id` and `merchant_id` in payment events
- Event consumers must be idempotent — events may be delivered more than once

---

## 15. Async Boundary Pattern

### When to Use

Use this pattern when an operation cannot complete within the 29-second API Gateway timeout, or when the operation is fire-and-forget. Examples: bulk payment file processing, end-of-day reconciliation trigger, settlement batch initiation.

### The Contract: 202 Accepted + Status Polling

The caller submits work and immediately receives a `job_id` and `status_url`. They poll the status URL to track progress.

**Submit (POST /reconciliations) — Response 202 Accepted:**
```json
{
  "job_id": "job_xyz789",
  "status": "accepted",
  "status_url": "https://api.prod.tps.example.com/v1/reconciliations/job_xyz789",
  "estimated_duration_seconds": 120,
  "request_id": "req_abc123"
}
```

**Poll status (GET /reconciliations/{job_id}):**
```json
{
  "job_id": "job_xyz789",
  "status": "processing",
  "progress_percent": 45,
  "started_at": "2026-05-01T10:30:00Z",
  "request_id": "req_abc123"
}
```

```json
{
  "job_id": "job_xyz789",
  "status": "completed",
  "result_url": "https://api.prod.tps.example.com/v1/reconciliations/job_xyz789/result",
  "started_at": "2026-05-01T10:30:00Z",
  "completed_at": "2026-05-01T10:32:15Z",
  "request_id": "req_abc123"
}
```

### Architecture

```
POST /reconciliations
        │
        ▼
┌──────────────────┐
│  Lambda Handler  │  ← Validates, creates job record in DynamoDB, starts Step Function
└────────┬─────────┘
         │ StartExecution
         ▼
┌──────────────────┐
│  Step Functions  │  ← Runs the long operation, updates job status in DynamoDB
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│    DynamoDB      │  ← Job status table
└──────────────────┘

GET /reconciliations/{job_id}
        │
        ▼
┌──────────────────┐
│  Lambda Handler  │  ← Reads job status from DynamoDB
└──────────────────┘
```

### Submit Handler Pattern

```python
# handlers/start_reconciliation.py

import boto3
import json
import os
import uuid
from datetime import datetime
from aws_lambda_context import LambdaContext

sfn_client = boto3.client("stepfunctions")

def handler(event: dict, context: LambdaContext) -> dict:
    logger = get_logger(context)

    try:
        body = json.loads(event.get("body") or "{}")
    except json.JSONDecodeError:
        return build_error_response(400, "INVALID_JSON", "Request body is not valid JSON", context)

    # Idempotency check first
    idempotency = IdempotencyHandler()
    existing_job = idempotency.get(body.get("idempotency_key", ""))
    if existing_job:
        return build_success_response(202, existing_job.to_dict(), context)

    # Create job record
    job_id = f"job_{uuid.uuid4().hex[:12]}"
    job = {
        "job_id": job_id,
        "status": "accepted",
        "merchant_id": body["merchant_id"],
        "created_at": datetime.utcnow().isoformat(),
        "status_url": f"https://api.{os.environ['ENVIRONMENT']}.tps.example.com/v1/reconciliations/{job_id}",
    }
    _save_job(job)

    # Start Step Functions — returns immediately
    sfn_client.start_execution(
        stateMachineArn=os.environ["RECONCILIATION_STATE_MACHINE_ARN"],
        name=job_id,
        input=json.dumps({"job_id": job_id, **body}),
    )

    logger.info("async_job_started", job_id=job_id, merchant_id=body["merchant_id"])

    return build_success_response(202, {
        "job_id": job_id,
        "status": "accepted",
        "status_url": job["status_url"],
        "estimated_duration_seconds": 120,
    }, context)
```

### Job Status Values

| Status | Meaning |
|---|---|
| `accepted` | Job received and queued |
| `processing` | Step Function is running |
| `completed` | Finished successfully |
| `failed` | Finished with an error |
| `cancelled` | Cancelled by caller (if supported) |

### Rules
- Always return `202 Accepted` — never `200 OK` — for async operations
- Always include a `status_url` in the 202 response
- Always implement idempotency on the submit endpoint
- Store job state in DynamoDB — never in Lambda memory alone
- The status endpoint must be a stable GET — no side effects, safe to call repeatedly

---

## 16. Error Handling

### Domain Error Types

```python
# models/errors.py

class TpsBaseError(Exception):
    """Base error for all TPS domain errors."""
    def __init__(self, message: str, error_code: str):
        self.message = message
        self.error_code = error_code
        super().__init__(message)

class ValidationError(TpsBaseError):
    def __init__(self, message: str):
        super().__init__(message, "VALIDATION_ERROR")

class NotFoundError(TpsBaseError):
    def __init__(self, resource: str, resource_id: str):
        super().__init__(f"{resource} {resource_id} not found", "NOT_FOUND")

class DuplicatePaymentError(TpsBaseError):
    def __init__(self, message: str):
        super().__init__(message, "DUPLICATE_PAYMENT")

class ForbiddenError(TpsBaseError):
    def __init__(self, message: str):
        super().__init__(message, "FORBIDDEN")

class ProcessorError(TpsBaseError):
    def __init__(self, message: str):
        super().__init__(message, "PROCESSOR_ERROR")

class BusinessValidationError(TpsBaseError):
    def __init__(self, message: str):
        super().__init__(message, "BUSINESS_VALIDATION_ERROR")
```

### Standard Error Response Builder

```python
# utils/response.py

import json
from aws_lambda_context import LambdaContext

ERROR_STATUS_MAP = {
    "VALIDATION_ERROR": 400,
    "NOT_FOUND": 404,
    "FORBIDDEN": 403,
    "DUPLICATE_PAYMENT": 409,
    "BUSINESS_VALIDATION_ERROR": 422,
    "PROCESSOR_ERROR": 503,
}

def build_success_response(status_code: int, body: dict, context: LambdaContext) -> dict:
    return {
        "statusCode": status_code,
        "headers": {
            "Content-Type": "application/json",
            "X-Request-Id": context.aws_request_id,
        },
        "body": json.dumps({**body, "request_id": context.aws_request_id}),
    }

def build_error_response(
    status_code: int,
    error_code: str,
    message: str,
    context: LambdaContext,
    details: list[dict] | None = None,
) -> dict:
    body = {
        "error_code": error_code,
        "message": message,
        "request_id": context.aws_request_id,
    }
    if details:
        body["details"] = details
    return {
        "statusCode": status_code,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps(body),
    }

def build_domain_error_response(error: TpsBaseError, context: LambdaContext) -> dict:
    status_code = ERROR_STATUS_MAP.get(error.error_code, 500)
    return build_error_response(status_code, error.error_code, error.message, context)
```

### Handler Error Handling Pattern

```python
def handler(event: dict, context: LambdaContext) -> dict:
    logger = get_logger(context)

    try:
        # ... business logic ...
        return build_success_response(201, payment_to_dict(payment), context)

    except TpsBaseError as e:
        logger.warning("domain_error", error_code=e.error_code, message=e.message)
        return build_domain_error_response(e, context)

    except Exception as e:
        logger.error("unexpected_error", error=str(e), exc_info=True)
        return build_error_response(500, "INTERNAL_ERROR", "An unexpected error occurred", context)
```

**Rules:**
- Never let an exception propagate out of a Lambda handler unhandled
- Domain errors (known failures) are logged as WARNING
- Unexpected errors are logged as ERROR
- Never include stack traces or internal details in error responses to callers

---

## 17. Logging Standards

### Structured JSON Logging — Always

Every log line is a JSON object. No plain text logs. No f-string logs.

```python
# utils/logger.py

import json
import os
from aws_lambda_context import LambdaContext

class StructuredLogger:

    def __init__(self, context: LambdaContext):
        self._base = {
            "service": os.environ.get("SERVICE_NAME", "unknown"),
            "environment": os.environ.get("ENVIRONMENT", "unknown"),
            "function_name": context.function_name,
            "request_id": context.aws_request_id,
        }

    def info(self, event: str, **kwargs):
        self._log("INFO", event, **kwargs)

    def warning(self, event: str, **kwargs):
        self._log("WARNING", event, **kwargs)

    def error(self, event: str, **kwargs):
        self._log("ERROR", event, **kwargs)

    def _log(self, level: str, event: str, **kwargs):
        log_entry = {**self._base, "level": level, "event": event, **kwargs}
        print(json.dumps(log_entry, default=str))  # CloudWatch captures stdout

def get_logger(context: LambdaContext) -> StructuredLogger:
    return StructuredLogger(context)
```

### What to Log

```python
# Log: every inbound request (NO body — may contain sensitive data)
logger.info("request_received",
    http_method=event["httpMethod"],
    path=event["path"],
    merchant_id=caller_identity.get("custom:merchant_id"),
)

# Log: key business events
logger.info("payment_created",
    payment_id=payment.payment_id,
    merchant_id=payment.merchant_id,
    amount=payment.amount,
    currency=payment.currency,
    # NEVER log: card numbers, CVVs, tokens, full account numbers
)

# Log: every outbound response (status only — not body)
logger.info("response_sent",
    status_code=response["statusCode"],
    duration_ms=int((time.time() - start_time) * 1000),
)
```

### PII Masking Rules

| Data Type | Log Rule |
|---|---|
| Card number | NEVER log — not even masked |
| CVV | NEVER log |
| Payment token | Log last 4 chars only: `tok_****xyz` |
| Account number | Log last 4 digits only: `****1234` |
| Customer email | Log domain only: `****@example.com` |
| Customer name | NEVER log |
| Amount | Always safe to log |
| Payment ID | Always safe to log |
| Merchant ID | Always safe to log |

---

## 18. Secrets Management

### Approved Patterns

```python
# utils/secrets.py

import boto3
import json
import os

_cache: dict = {}

def get_secret(secret_name: str) -> dict:
    """Retrieve secret from Secrets Manager with in-memory caching."""
    if secret_name in _cache:
        return _cache[secret_name]

    client = boto3.client("secretsmanager")
    response = client.get_secret_value(SecretId=secret_name)
    secret = json.loads(response["SecretString"])
    _cache[secret_name] = secret
    return secret

def get_processor_credentials() -> dict:
    secret_name = os.environ["PROCESSOR_SECRET_NAME"]
    return get_secret(secret_name)
```

### What Goes Where

| Credential Type | Storage |
|---|---|
| Database passwords | AWS Secrets Manager |
| API keys for external services | AWS Secrets Manager |
| Encryption keys | AWS KMS |
| Feature flags | AWS Systems Manager Parameter Store |
| Non-sensitive config (table names, region) | Environment variables in Lambda |
| Certificates | AWS Certificate Manager |

### Rules
- Never hardcode credentials anywhere — not in code, not in comments, not in tests
- Never log secrets or API keys
- Pass the secret NAME via environment variable — retrieve the value at runtime
- Always cache secrets in memory for the Lambda lifetime — do not call Secrets Manager on every invocation

---

## 19. Testing Patterns

### Test Structure

```
tests/
├── unit/
│   ├── handlers/
│   │   └── test_create_payment.py
│   ├── services/
│   │   └── test_payment_service.py
│   └── validators/
│       └── test_payment_validator.py
└── integration/
    └── test_payment_api.py
```

### Unit Test Pattern

```python
# tests/unit/services/test_payment_service.py

import pytest
from unittest.mock import MagicMock
from services.payment_service import PaymentService
from models.payment import CreatePaymentRequest
from models.errors import ForbiddenError

class TestCreatePayment:

    @pytest.fixture
    def service(self):
        mock_repo = MagicMock()
        mock_idempotency = MagicMock()
        mock_idempotency.get.return_value = None
        mock_events = MagicMock()
        return PaymentService(
            payment_repository=mock_repo,
            idempotency_handler=mock_idempotency,
            event_publisher=mock_events,
        )

    def test_creates_payment_successfully(self, service):
        request = CreatePaymentRequest(
            idempotency_key="test-key-001",
            merchant_id="mer_abc123",
            amount=9999,
            currency="AUD",
            payment_method={"type": "card", "token": "tok_xyz"},
        )
        payment = service.create_payment(request, caller_merchant_id="mer_abc123")

        assert payment.merchant_id == "mer_abc123"
        assert payment.amount == 9999
        service._repo.create.assert_called_once()
        service._events.publish.assert_called_once()

    def test_rejects_payment_for_different_merchant(self, service):
        request = CreatePaymentRequest(
            idempotency_key="test-key-002",
            merchant_id="mer_other",
            amount=9999,
            currency="AUD",
            payment_method={"type": "card", "token": "tok_xyz"},
        )
        with pytest.raises(ForbiddenError):
            service.create_payment(request, caller_merchant_id="mer_abc123")

    def test_returns_existing_payment_for_duplicate_idempotency_key(self, service):
        existing_payment = MagicMock()
        service._idempotency.get.return_value = existing_payment

        request = CreatePaymentRequest(
            idempotency_key="duplicate-key",
            merchant_id="mer_abc123",
            amount=9999,
            currency="AUD",
            payment_method={"type": "card", "token": "tok_xyz"},
        )
        result = service.create_payment(request, caller_merchant_id="mer_abc123")

        assert result == existing_payment
        service._repo.create.assert_not_called()    # Must not create a second time
        service._events.publish.assert_not_called() # Must not re-publish event
```

### What Must Be Tested

| Category | What to Test |
|---|---|
| Happy path | Successful creation/retrieval |
| Authorisation | Forbidden access to another merchant's resource |
| Idempotency | Duplicate key returns same result, no duplicate create, no re-publish |
| Validation | Each required field missing; each field out of range |
| Not found | Resource does not exist |
| Boundary conditions | Amount = 0, amount = MAX, empty strings, null values |
| Pagination | Empty result set, single page, multi-page, invalid cursor |
| Error propagation | Repository throws error → correct HTTP response |
| Event publishing | Event published with correct payload after successful create |
| Async jobs | Job created, Step Function started, status polling returns correct state |

### What NOT to Test in Unit Tests
- DynamoDB connection (integration test)
- JWT validation (API Gateway handles it)
- EventBridge delivery (mock the publisher)

---

## 20. Observability & Alerting

### CloudWatch Metrics

```python
# utils/metrics.py

import boto3
import os

cloudwatch = boto3.client("cloudwatch")

def record_metric(metric_name: str, value: float, unit: str = "Count"):
    cloudwatch.put_metric_data(
        Namespace=f"TPS/{os.environ['SERVICE_NAME']}",
        MetricData=[{
            "MetricName": metric_name,
            "Value": value,
            "Unit": unit,
            "Dimensions": [
                {"Name": "Environment", "Value": os.environ["ENVIRONMENT"]},
            ]
        }]
    )

# Usage
record_metric("PaymentCreated", 1)
record_metric("PaymentDeclined", 1)
record_metric("ProcessorLatencyMs", latency_ms, unit="Milliseconds")
```

### Required Alarms

Every payment API Lambda must have these CloudWatch alarms:

```python
# 1. Error rate alarm
cloudwatch.Alarm(self, "HighErrorRate",
    metric=lambda_fn.metric_errors(period=Duration.minutes(5)),
    threshold=5,
    evaluation_periods=2,
)

# 2. Throttle alarm
cloudwatch.Alarm(self, "LambdaThrottles",
    metric=lambda_fn.metric_throttles(period=Duration.minutes(5)),
    threshold=1,
    evaluation_periods=1,
)

# 3. Duration alarm (warn before timeout)
cloudwatch.Alarm(self, "HighDuration",
    metric=lambda_fn.metric_duration(statistic="p99"),
    threshold=20_000,  # 20 seconds — warn at 20s if timeout is 29s
    evaluation_periods=3,
)
```

### X-Ray Tracing

Enable on every payment API Lambda. See Section 3 — set `tracing=lambda_.Tracing.ACTIVE` in the CDK stack.

---

## 21. Prohibited Patterns

These are non-negotiable. An automatic Critical finding in code review.

### Data & Security

```python
# NEVER: Log card data, CVVs, or raw tokens
logger.info("payment_received", card_number=body["card_number"])  # PROHIBITED

# NEVER: Store raw card numbers anywhere
item["card_number"] = request.card_number  # PROHIBITED — tokenise first

# NEVER: Return internal error details to callers
return {"error": str(exception), "traceback": traceback.format_exc()}  # PROHIBITED

# NEVER: Hardcode credentials
PROCESSOR_API_KEY = "sk_live_abc123xyz"  # PROHIBITED
```

### DynamoDB

```python
# NEVER: Use Scan on production tables
response = table.scan()  # PROHIBITED

# NEVER: Unbounded queries without Limit
response = table.query(KeyConditionExpression=...)  # PROHIBITED — add Limit always

# NEVER: Put item without conditional expression for creates
table.put_item(Item=item)  # PROHIBITED for creates — use ConditionExpression

# NEVER: Design table schema before access patterns
# Always: access patterns first → table design second
```

### Lambda & Architecture

```python
# NEVER: Put business logic in the handler
def handler(event, context):
    # 200 lines of business logic
    # PROHIBITED — delegate to service layer

# NEVER: Call DynamoDB directly from handler or service
def create_payment(request):
    dynamodb = boto3.resource("dynamodb")  # PROHIBITED in service layer

# NEVER: Chain Lambdas synchronously — use Step Functions
# NEVER: Use mutable global state in Lambda
payment_cache = {}  # PROHIBITED
# NEVER: Leave reserved_concurrent_executions unset on payment-critical Lambdas
```

### Pagination & Events

```python
# NEVER: Return unbounded list results
return {"payments": all_payments}  # PROHIBITED if list can grow

# NEVER: Expose raw DynamoDB LastEvaluatedKey to callers
return {"next_key": last_evaluated_key}  # PROHIBITED — encode as opaque cursor

# NEVER: Publish domain events before persisting to DynamoDB
self._events.publish(...)  # PROHIBITED before self._repo.create(payment)

# NEVER: Include sensitive data in event payloads
payload={"card_number": payment.card_number}  # PROHIBITED
```

### Async Pattern

```python
# NEVER: Return 200 OK for an async operation
return build_success_response(200, {"job_id": job_id}, context)  # PROHIBITED — use 202

# NEVER: Start a long-running operation inside a synchronous Lambda without Step Functions
```

### Spec & Requirements

```
NEVER: "Error handling to be defined later"
NEVER: "Similar to the X endpoint" without explicit spec
NEVER: "Use standard validation" without defining what standard means
NEVER: Amounts as decimals (use minor units — cents — always)
NEVER: Timestamps as Unix epoch strings (use ISO 8601)
NEVER: List endpoints without a defined pagination contract
```

---

## 22. Complete Reference Example

A complete, working implementation of a payment creation endpoint following all patterns above.

### Endpoint: `POST /payments`

```python
# handlers/create_payment.py

import json
import time
from aws_lambda_context import LambdaContext

from models.payment import CreatePaymentRequest
from models.errors import TpsBaseError
from services.payment_service import PaymentService
from repositories.payment_repository import PaymentRepository
from utils.idempotency import IdempotencyHandler
from utils.events import EventPublisher
from utils.logger import get_logger
from utils.response import build_success_response, build_error_response, build_domain_error_response
from validators.payment_validator import validate_create_payment_request


def handler(event: dict, context: LambdaContext) -> dict:
    start_time = time.time()
    logger = get_logger(context)

    caller = event["requestContext"]["authorizer"]["claims"]
    caller_merchant_id = caller["custom:merchant_id"]

    logger.info("request_received",
        method=event["httpMethod"],
        path=event["path"],
        caller_merchant_id=caller_merchant_id,
    )

    try:
        body = json.loads(event.get("body") or "{}")
    except json.JSONDecodeError:
        return build_error_response(400, "INVALID_JSON", "Request body is not valid JSON", context)

    validation_errors = validate_create_payment_request(body)
    if validation_errors:
        return build_error_response(
            400, "VALIDATION_ERROR", "Request validation failed", context,
            details=[{"field": e.field, "message": e.message} for e in validation_errors]
        )

    request = CreatePaymentRequest(
        idempotency_key=body["idempotency_key"],
        merchant_id=body["merchant_id"],
        amount=body["amount"],
        currency=body["currency"],
        payment_method=body["payment_method"],
    )

    try:
        service = _build_service()
        payment = service.create_payment(request, caller_merchant_id=caller_merchant_id)

        logger.info("payment_created",
            payment_id=payment.payment_id,
            merchant_id=payment.merchant_id,
            amount=payment.amount,
            currency=payment.currency,
            duration_ms=int((time.time() - start_time) * 1000),
        )

        return build_success_response(201, payment.to_dict(), context)

    except TpsBaseError as e:
        logger.warning("domain_error",
            error_code=e.error_code,
            message=e.message,
            duration_ms=int((time.time() - start_time) * 1000),
        )
        return build_domain_error_response(e, context)

    except Exception as e:
        logger.error("unexpected_error",
            error=str(e),
            exc_info=True,
            duration_ms=int((time.time() - start_time) * 1000),
        )
        return build_error_response(500, "INTERNAL_ERROR", "An unexpected error occurred", context)


def _build_service() -> PaymentService:
    """Build service with all dependencies. Called once per invocation."""
    import os
    repo = PaymentRepository(table_name=os.environ["PAYMENTS_TABLE_NAME"])
    idempotency = IdempotencyHandler(table_name=os.environ["IDEMPOTENCY_TABLE_NAME"])
    events = EventPublisher(bus_name=os.environ["EVENTS_BUS_NAME"])
    return PaymentService(
        payment_repository=repo,
        idempotency_handler=idempotency,
        event_publisher=events,
    )
```

---

## Appendix: Quick Reference Card

```
✓ One handler file per endpoint
✓ Business logic in service layer — not handler
✓ All DynamoDB access through repository
✓ Domain models (dataclasses) between layers — not raw dicts
✓ Idempotency key required on all write operations
✓ Idempotency check BEFORE processing, record AFTER persist
✓ Amounts in minor units (cents) — never decimals
✓ Timestamps in ISO 8601 UTC
✓ IDs in {prefix}_{alphanumeric} format
✓ Structured JSON logs — every line
✓ PII never logged — card data never logged ever
✓ Secrets from Secrets Manager — never hardcoded
✓ Error responses include error_code, message, request_id
✓ Domain errors caught and mapped to HTTP codes
✓ Access patterns defined before DynamoDB schema
✓ Conditional expressions on creates (prevent overwrites)
✓ Hard Limit on all DynamoDB queries
✓ All list endpoints paginated — no exceptions
✓ Cursors are opaque base64 — never expose raw DynamoDB keys
✓ Domain events published AFTER successful persist
✓ Async operations return 202 Accepted with status_url
✓ Lambda memory, timeout, and concurrency set explicitly
✓ IAM roles follow least-privilege — per-resource, per-action
✓ Unit tests cover happy path, auth, idempotency, pagination, boundaries

✗ No Scan operations
✗ No unbounded queries
✗ No direct DynamoDB calls from handler or service
✗ No business logic in handler
✗ No raw credentials in code or env vars
✗ No internal error details in responses
✗ No card data logged anywhere
✗ No mutable global state
✗ No synchronous Lambda chaining
✗ No unpaginated list endpoints
✗ No raw DynamoDB keys exposed to callers
✗ No events published before persist
✗ No sensitive data in event payloads
✗ No 200 OK for async operations
✗ No placeholder requirements ("TBD", "as discussed")
```

---

*Version 0.2 — 5 sections added: Lambda & API Gateway Config (§3), Pagination (§8), Idempotency (§12), Domain Event Publishing (§14), Async Boundary Pattern (§15). All section numbers updated.*
*Next review: after first two sprints of spec-driven implementation.*
