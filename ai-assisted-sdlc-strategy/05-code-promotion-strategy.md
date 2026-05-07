# Code Promotion Strategy

## Goal

Move code from development to production through clear, evidence-based gates while preserving traceability and confidence.

## Promotion Flow

```text
feature/* PR -> dev
  -> Dev environment
  -> QA
  -> E2E
  -> Security
  -> Performance
  -> main
  -> Prod Staging
  -> Production
```

## Build Once, Promote Same Artifact

The preferred model is:

```text
Build once
Version artifact
Promote same artifact through every environment
```

This is especially important for AWS serverless because packaging, Lambda dependencies, CloudFormation/CDK/SAM output, and environment configuration can differ if each stage rebuilds independently.

## Environment Gates

| Gate | Purpose | Primary Owner | Typical Validation |
|---|---|---|---|
| Dev | Validate integrated `dev` branch | DevOps / Engineering | Deploy, smoke, integration tests |
| QA | Validate functional behavior | QA | Regression, exploratory testing, defect validation |
| E2E | Validate cross-system journeys | QA / Engineering | End-to-end automation, API/event flows |
| Security | Validate release risk | Security / Platform | Snyk, SAST, dependency, IaC, secrets, exceptions |
| Performance | Validate SLO impact | Engineering / DevOps / Perf | Load, latency, error rate, cold starts |
| Prod Staging | Validate production-like deployment | DevOps / QA | Deployment smoke, config verification |
| Production | Serve customers | DevOps / Release Owner | Controlled deploy, smoke, monitoring |

## Promotion Criteria

Promotion should require:

- Previous gate passed
- Blocking defects resolved
- Required test suites passed
- Quality/security thresholds satisfied
- Artifact version recorded
- Exceptions documented and approved
- Rollback plan understood

## Main Branch Promotion

`main` should represent production-ready code.

Move to `main` only after:

- Dev integration passed
- QA gate passed
- E2E gate passed
- Security gate passed
- Performance gate passed or exception approved
- Release readiness checklist completed
- Release owner approval captured

## Production Deployment

Production deployment should follow:

```text
main
  -> deploy to prod-staging
  -> smoke tests
  -> manual approval
  -> deploy to prod
  -> post-deploy smoke
  -> monitoring hypercare
```

## Rollback Expectations

Every production release should define:

- Artifact/version to roll back to
- Rollback owner
- Expected rollback time
- Data migration rollback or forward-fix approach
- Monitoring signals that trigger rollback

