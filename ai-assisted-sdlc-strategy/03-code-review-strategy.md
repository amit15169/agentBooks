# Code Review Strategy

## Goal

Tighten the review cycle for AI-assisted development by stopping noisy, oversized, risky, or under-tested changes before they consume human reviewer time.

## Review Layers

```text
Developer self-review
  -> agent-agnostic code_review_skill
  -> local quality/security checks
  -> PR readiness gate
  -> CodeRabbit PR review
  -> AWS CI gates
  -> human review
  -> CODEOWNER/security/architect review where needed
```

## Review Principles

- AI can generate code, but humans own the design, correctness, security, and maintainability.
- Human reviewers should spend time on judgment, not basic hygiene.
- No AI-assisted PR should enter human review until it is small enough, described clearly, tested, and scanned.
- Large AI-generated changes should be split or explicitly approved before review.
- Tool output should inform decisions, but human accountability remains required.

## Risk-Based Review

| Risk Level | Examples | Review Requirement |
|---|---|---|
| Low | Copy changes, small helper, small unit test, non-critical UI adjustment | 1 peer approval and passing gates |
| Medium | Business logic, API behavior, non-critical Lambda change, moderate refactor | Peer approval plus domain owner if needed |
| High | IAM, auth, data model, shared library, event contract, API Gateway contract, infrastructure-as-code | Senior reviewer or architect approval |
| Critical | Security-sensitive flow, customer data exposure, compliance logic, production deployment logic | Architect plus security approval and rollback plan |

## AI-Specific Review Focus

Reviewers and AI review tools should look for:

- Over-generated code
- Unnecessary abstractions
- Duplicated existing logic
- Hallucinated APIs, flags, configs, or assumptions
- Missing domain rules
- Weak or decorative tests
- Silent behavior changes
- Missing validation and error handling
- New dependencies without justification
- Security gaps around input, output, auth, secrets, or data handling
- Serverless-specific issues such as IAM over-permission, unsafe retries, event contract drift, or cold-start impact

## PR Readiness Gate

A PR should be considered not ready if:

- The description is missing or vague
- AI usage is not declared
- Risk level is not declared
- Test evidence is missing
- The PR is too large
- Behavior change and mechanical refactor are mixed without explanation
- New dependency lacks justification
- Sensitive files changed without CODEOWNER routing
- Required local checks were not run or failures are unexplained

## Human Review Expectations

Human reviewers should focus on:

- Correctness
- Business/domain fit
- Architecture alignment
- Test quality
- Maintainability
- Operational risk
- Security and privacy implications
- Observability and supportability

## CODEOWNER Review Triggers

Require specialist review for:

- IAM roles and policies
- Lambda authorizers or auth logic
- API Gateway public contract changes
- DynamoDB schema or access pattern changes
- EventBridge, SQS, SNS, or stream schema changes
- Shared libraries and platform modules
- Infrastructure-as-code
- Security-sensitive code
- Deployment pipeline changes
- Customer data handling

## Role Of CodeRabbit

CodeRabbit should be used as a first-pass PR reviewer to:

- Summarize the diff
- Identify test gaps
- Point out suspicious complexity
- Highlight risky files
- Suggest review focus areas

CodeRabbit should not be the final approver of record.

## Role Of `code_review_skill`

The `code_review_skill` should run before PR creation and optionally during review. It should produce:

- Risk classification
- Review readiness status
- Must-fix findings
- Should-fix findings
- Test gaps
- Architecture/security escalation needs
- Suggested PR split if needed

