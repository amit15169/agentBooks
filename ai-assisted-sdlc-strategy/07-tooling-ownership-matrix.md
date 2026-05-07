# Tooling Ownership Matrix

## Ownership Principles

- The team that owns a gate owns the decision criteria.
- The platform team may operate tooling, but Engineering still owns code correctness.
- Advisory reporting is not the same as blocking enforcement.
- Every blocking gate needs a clear owner, escalation path, and exception process.

## Tooling Matrix

| Capability | Tooling | Primary Owner | Supporting Teams | Blocking or Advisory | Notes |
|---|---|---|---|---|---|
| Source control | Bitbucket | Bitbucket Team / Platform | Engineering | Blocking for protected branches | Hosts PRs, branch restrictions, approvals |
| Branch protection | Bitbucket branch restrictions | Bitbucket Team | Engineering Leads | Blocking | Required for `dev` and `main` |
| PR template | Bitbucket | Engineering / Bitbucket Team | QA, Security | Blocking if automated | Captures AI usage, risk, tests, rollback |
| CODEOWNER/default reviewers | Bitbucket | Engineering Leads / Platform | Security, QA | Blocking for sensitive paths | Routes review to domain owners |
| AI local review | `code_review_skill` | Engineering | Architecture | Preventive | Agent-agnostic guidance for Codex, Kiro, and others |
| AI PR review | CodeRabbit | Engineering | Bitbucket Team | Advisory or blocking by policy | Should assist, not replace human approval |
| CI orchestration | AWS CodePipeline | DevOps | Engineering, QA, Security | Blocking | Orchestrates validation and deployment |
| Build/test execution | AWS CodeBuild | DevOps | Engineering | Blocking | Runs build, tests, scans, package validation |
| Unit tests | Test framework in CodeBuild | Engineering | DevOps | Blocking | Engineering owns test quality |
| Integration tests | Test automation in Dev pipeline | Engineering / QA | DevOps | Blocking for promotion | Validates merged system behavior |
| Functional regression | QA automation/manual suite | QA | Engineering | Blocking for release promotion | Validates business behavior |
| E2E regression | E2E automation | QA / Engineering | DevOps | Blocking for release promotion | Validates full journeys |
| Code quality | SonarQube | Engineering / DevOps | Platform | Blocking in PR CI | Enforce maintainability and coverage thresholds |
| Local quality | SonarLint/local Sonar | Engineering | Platform | Preventive | Fast feedback before PR |
| Security local checks | Snyk MCP/CLI/IDE | Engineering | Security | Preventive | Developer shift-left SAST/dependency feedback |
| Security CI gate | Snyk in CodeBuild | Security / DevOps | Engineering | Blocking | Prevents new unapproved high/critical issues |
| Central repo security reporting | Snyk automatic Bitbucket scanning | Bitbucket Team / Platform / Security | Engineering | Advisory/governance | Provides portfolio view and trend reporting |
| Secret scanning | Secret scanning tool | Security / DevOps | Engineering | Blocking | Must block any committed secret |
| IaC scanning | Snyk IaC, Checkov, or equivalent | Platform / Security | DevOps | Blocking for critical findings | Serverless/IAM/CloudFormation/CDK/SAM risk |
| Deployment | AWS CodePipeline | DevOps | Release Owner | Blocking | Promotes artifacts through environments |
| Monitoring | CloudWatch, X-Ray, alarms | DevOps / Engineering | Security, QA | Blocking during hypercare if critical | Confirms production health |
| Release approval | AWS manual approval/change record | Release Owner | DevOps, QA, Security | Blocking | Final go/no-go decision |

## Ownership Questions For Discovery

For each tool or gate:

- Who owns configuration?
- Who owns thresholds?
- Who receives failures?
- Who can approve exceptions?
- Who fixes failures?
- Is evidence available in Bitbucket, AWS, Snyk, QA tools, or dashboards?
- Is the gate currently blocking or advisory?

