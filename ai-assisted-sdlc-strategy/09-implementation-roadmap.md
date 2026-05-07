# Implementation Roadmap

## Guiding Approach

Start with the controls that reduce review noise and protect `dev`, then mature release promotion and observability.

Do not attempt to perfect every gate at once. Make the minimum reliable path visible, enforceable, and owned.

## First 30 Days

| Work Item | Owner | Outcome |
|---|---|---|
| Align on target operating model | Engineering Lead / Principal Architect | Shared model for review, branching, promotion |
| Create PR template | Engineering / Bitbucket Team | AI usage, risk, tests, dependency changes, rollback captured |
| Create `code_review_skill` | Engineering / Architecture | Agent-agnostic local review behavior |
| Confirm `dev` and `main` protections | Bitbucket Team | No direct push; PR required |
| Baseline current AWS CI pipelines | DevOps | Know what runs where and when |
| Baseline Snyk modes | Security / Platform | Clarify report mode vs local mode vs CI gate |
| Pilot CodeRabbit | Engineering / Bitbucket Team | First-pass PR review on selected repo |
| Define initial thresholds | Engineering, QA, Security, DevOps | Draft pass/hold/block rules |

## Next 60 Days

| Work Item | Owner | Outcome |
|---|---|---|
| Wire AWS status to Bitbucket PRs | DevOps / Bitbucket Team | PRs can be blocked by CodeBuild status |
| Add required PR validation pipeline | DevOps | Build, unit tests, package validation |
| Add SonarQube in CodeBuild | DevOps / Engineering | Quality gate enforced on PR |
| Add Snyk in CodeBuild | DevOps / Security | High/critical findings blocked |
| Add secret and IaC scanning | Security / Platform | Prevent secrets and critical IaC risk |
| Add PR hygiene automation | DevOps / Bitbucket Team | Size, template, test evidence, dependency justification |
| Define CODEOWNER-sensitive paths | Engineering Leads / Platform / Security | Specialist review routing |
| Document exception process | Engineering / Security / QA | Clear path for approved risk |

## Next 90 Days

| Work Item | Owner | Outcome |
|---|---|---|
| Build promotion dashboard | DevOps / QA | Visibility across Dev, QA, E2E, Security, Perf, Prod |
| Enforce build-once/promote-same-artifact | DevOps | Same artifact through all gates |
| Automate regression evidence | QA / DevOps | Gate results visible and repeatable |
| Formalize release readiness checklist | Release Owner | Consistent go/no-go before `main` |
| Tune thresholds based on data | All teams | Reduce noise without lowering quality |
| Decide on `release/*` branches | Engineering Leadership | Add only if isolation need is proven |
| Track metrics | Engineering / DevOps / QA | PR size, review time, gate failures, escaped defects |

## Success Metrics

- Average PR size decreases
- Review cycle time decreases or stabilizes
- Fewer PRs are returned for basic hygiene
- `dev` branch failure rate decreases
- Unit test and regression pass rates improve
- Fewer high/critical vulnerabilities reach shared branches
- Fewer release-blocking defects discovered late
- Promotion evidence is visible and trusted
- Teams agree who owns each gate

## Risks

| Risk | Mitigation |
|---|---|
| Too many gates slow delivery | Start with critical gates and tune thresholds |
| CI status not visible in Bitbucket | Prioritize AWS-to-Bitbucket status integration |
| CodeRabbit produces noisy comments | Pilot first and tune configuration |
| Snyk reports are treated as someone else's problem | Assign ownership and exception expiry |
| Regression suites are flaky | Track flaky tests separately and assign owners |
| Release branch debate distracts from gate maturity | Defer release branches unless specific pain is proven |

