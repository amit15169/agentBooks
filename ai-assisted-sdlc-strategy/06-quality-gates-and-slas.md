# Quality Gates And SLAs

## Purpose

This document defines suggested gates, thresholds, ownership, and expected turnaround times. The team should tune these values during discovery and after collecting baseline data.

## Gate Table

| # | Phase | Gate | Owner | Tooling | Threshold | SLA / Target | Decision |
|---:|---|---|---|---|---|---|---|
| 1 | Pre-PR | Local unit tests | Engineering | Local test runner | Affected tests 100% pass | Before PR | Proceed/fix |
| 2 | Pre-PR | Local AI self-review | Engineering | `code_review_skill` | No unresolved must-fix findings | Before PR | Proceed/fix |
| 3 | Pre-PR | Local quality check | Engineering | SonarLint/local Sonar | No new blocker/critical issues | Before PR | Proceed/fix |
| 4 | Pre-PR | Local Snyk check | Engineering | Snyk MCP, CLI, IDE | No new unapproved high/critical findings | Before PR | Proceed/fix |
| 5 | PR | PR hygiene | DevOps / Bitbucket Team | Bitbucket automation, CodeBuild, custom check | Required fields complete; size under threshold; test evidence present | <5 min | Pass/hold |
| 6 | PR | PR size | Engineering Lead | PR automation | <=500 changed lines normal; >500 requires justification; >1000 exceptional | <5 min | Pass/hold/split |
| 7 | PR | CodeRabbit review | Engineering | CodeRabbit | Must-fix comments resolved or acknowledged | <10-20 min typical | Proceed/fix |
| 8 | PR | Build/package | DevOps | AWS CodeBuild | Build and serverless package/synth pass | <10-15 min target | Pass/block |
| 9 | PR | Unit tests in CI | Engineering / DevOps | AWS CodeBuild | 100% pass; no critical skipped tests | <10-20 min target | Pass/block |
| 10 | PR | Coverage on changed code | Engineering | Test framework, SonarQube | Suggested >=80% on new/changed code | During CI | Pass/exception/block |
| 11 | PR | Sonar quality gate | Engineering / DevOps | SonarQube in CodeBuild | 0 new blocker/critical; 0 new major unless approved; duplication on new code <=3% | <10-15 min | Pass/block |
| 12 | PR | Snyk CI gate | Security / DevOps | Snyk in CodeBuild | 0 new unapproved critical/high; medium requires ticket/exception | <10-20 min | Pass/block |
| 13 | PR | Secret scanning | Security / DevOps | Secret scanner | 0 secrets | <5 min | Pass/block |
| 14 | PR | IaC security | Platform / Security | Snyk IaC, Checkov, or equivalent | 0 unapproved critical findings | <10 min | Pass/block |
| 15 | PR | Contract checks | Engineering / QA | Contract tests/schema validation | No breaking public/event contract without versioning and approval | <10-20 min | Pass/block |
| 16 | PR | Human review | Engineering | Bitbucket | Required approvals by risk level | 1 business day target | Approve/changes |
| 17 | PR | CODEOWNER review | Domain owner / Security / Platform | Bitbucket | Required owner approval for sensitive paths | 1-2 business days | Approve/hold |
| 18 | Dev | Deploy to Dev | DevOps | AWS CodePipeline | Deployment success and smoke pass | <30 min target | Promote/hold |
| 19 | Dev | Integration tests | Engineering / QA | CodeBuild/test automation | Critical integration suite 100% pass | <30-60 min | Promote/hold |
| 20 | QA | Functional regression | QA | QA automation/manual suite | Critical regression 100% pass; no open Sev1/Sev2 | Same day to 1 day | Promote/hold |
| 21 | E2E | E2E regression | QA / Engineering | E2E automation | Release-blocking journeys 100% pass; flaky tests triaged | Same day target | Promote/hold |
| 22 | Security | Release security validation | Security / Platform | Snyk reports, SAST, IaC, secrets | 0 unapproved critical/high; exceptions documented with expiry | Same day to 2 days | Promote/hold |
| 23 | Performance | Performance validation | Engineering / DevOps / Perf | Load tools, CloudWatch, X-Ray | No agreed SLO regression; p95/p99 within threshold; error rate within threshold | Same day to 2 days | Promote/hold |
| 24 | Main | Release readiness | Release Owner | Checklist, Bitbucket, AWS evidence | All gates passed; rollback plan; release notes | Same day | Promote/hold |
| 25 | Prod Staging | Staging deploy and smoke | DevOps / QA | AWS CodePipeline | Deploy success; smoke 100%; no critical alarms | <30 min | Go/hold |
| 26 | Production | Manual approval | Release Owner / DevOps | AWS approval/change record | All evidence green; monitoring and rollback ready | Release window | Go/no-go |
| 27 | Production | Prod deploy and smoke | DevOps | AWS CodePipeline | Deploy success; post-deploy smoke 100% | Release window | Complete/rollback |
| 28 | Production | Hypercare monitoring | DevOps / Engineering | CloudWatch, X-Ray, alerts | No Sev1/Sev2; latency/error within SLO | 30-60 min | Close/rollback/hotfix |

## Unit Test Strategy

Unit tests should run in two places:

- Locally before PR for fast feedback
- In AWS CodeBuild on PR to `dev` as a required gate

Unit test threshold:

- 100% pass
- No critical skipped tests
- New or changed business logic should have tests unless explicitly justified
- Changed-code coverage target should start at >=80%, then be tuned by baseline

## Regression Test Strategy

Regression tests should run after integration and during environment gates:

- Dev: integration regression
- QA: functional regression
- E2E: end-to-end regression
- Prod-staging: smoke/regression subset
- Production: post-deploy smoke

Regression threshold:

- Critical regression suite must pass 100%
- No open Sev1 or Sev2 defects before promotion
- Known flaky tests must be triaged, owned, and visible

## Snyk Strategy

| Mode | Where | Owner | Purpose | Gate Type |
|---|---|---|---|---|
| Mode 1: centralized repo scan | Bitbucket repositories, scheduled/automatic reporting | Bitbucket Team / Platform / Security | Portfolio visibility, compliance reporting, aging vulnerability tracking | Advisory/governance |
| Mode 2: developer local scan | Local development | Engineering | Early SAST/dependency feedback | Preventive |
| CI Snyk gate | PR validation and release gates | DevOps / Security | Prevent new high/critical issues from entering protected branches or release candidates | Blocking |

Mode 1 should not replace CI gating. It is useful for visibility, while CI gating protects the branch.

## Exception Handling

Exceptions should require:

- Named owner
- Risk description
- Expiry date
- Remediation ticket
- Approval from the appropriate domain owner

Suggested exception policy:

- Critical security issues: no exception except explicit executive/security approval
- High security issues: exception requires Security approval and expiry
- Quality gate failure: exception requires Engineering Lead approval
- Performance regression: exception requires Product/Engineering/Release approval

