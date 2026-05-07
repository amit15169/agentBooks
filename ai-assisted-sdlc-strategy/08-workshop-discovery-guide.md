# Workshop Discovery Guide

## Purpose

Use this guide to run a discovery and alignment session with Engineering, DevOps, Bitbucket/platform, QA, and Security stakeholders.

The meeting should align on:

- Current state
- Pain points
- Target operating model
- Ownership
- Tooling gaps
- Gate thresholds
- Near-term actions

## Suggested Attendees

- Engineering leads and senior developers
- DevOps/platform owners
- Bitbucket administrators
- QA/test automation leads
- Security/platform security owners
- Release owner or engineering manager

## Suggested Agenda

| Time | Topic | Outcome |
|---|---|---|
| 10 min | Why this matters | Shared context on AI-assisted code volume and review pressure |
| 15 min | Walk target model | Common mental model across review, branching, promotion |
| 25 min | Current-state discovery | Identify what exists today and what is broken |
| 25 min | Gate and ownership review | Agree owners, thresholds, blocking/advisory status |
| 15 min | Branching/release branch discussion | Decide whether `feature -> dev -> main` is sufficient |
| 20 min | Gap list and roadmap | Build 30/60/90 day action plan |

## Framing Statement

Use this to open the meeting:

> We are trying to align how code is reviewed, how branches represent code maturity, and how code earns confidence through environments. The goal is not to add process for its own sake. The goal is to stop low-quality or unreviewable AI-generated code early, keep `dev` stable, and make promotion to `main` evidence-based.

## Workshop Process Map

Use this ASCII map as the shared picture during the meeting.

```text
                                  AI-ASSISTED SDLC OPERATING MODEL

+----------------------+----------------------+----------------------+----------------------+
| Engineering          | Bitbucket / Platform | DevOps / AWS         | QA / Security / Perf |
+----------------------+----------------------+----------------------+----------------------+
| Create feature/*     |                      |                      |                      |
| Use Codex/Kiro       |                      |                      |                      |
| Write unit tests     |                      |                      |                      |
| Run code_review_skill|                      |                      |                      |
| Run local Snyk/Sonar |                      |                      |                      |
+----------+-----------+----------------------+----------------------+----------------------+
           |
           v
+----------------------+----------------------+----------------------+----------------------+
| Open PR to dev       | Enforce PR template  |                      |                      |
| Declare AI usage     | Check branch rules   |                      |                      |
| Declare risk/tests   | Route reviewers      |                      |                      |
+----------+-----------+----------+-----------+----------------------+----------------------+
           |                      |
           v                      v
+----------------------+----------------------+----------------------+----------------------+
| CodeRabbit review    | PR hygiene status    | CodeBuild PR checks  | Security input if    |
| Human peer review    | Required checks      | Build/unit/Sonar/    | sensitive paths      |
| CODEOWNER review     | Merge restrictions   | Snyk/secrets/IaC     | are touched          |
+----------+-----------+----------+-----------+----------+-----------+----------------------+
           |                      |                      |
           +----------------------+----------------------+
                                  |
                                  v
                         All PR gates passed?
                                  |
                         no ------+------ yes
                         |               |
                         v               v
                  Fix / hold /       Merge to dev
                  exception              |
                                         v
+----------------------+----------------------+----------------------+----------------------+
| Support fixes        |                      | Deploy Dev artifact  | Integration signals  |
| if gates fail        |                      | Run integration      | reviewed as needed   |
+----------------------+----------------------+----------+-----------+----------------------+
                                                       |
                                                       v
+----------------------+----------------------+----------------------+----------------------+
|                      |                      | Promote same artifact| QA regression        |
|                      |                      | through gates        | E2E regression       |
|                      |                      |                      | Security validation  |
|                      |                      |                      | Perf validation      |
+----------------------+----------------------+----------+-----------+----------+-----------+
                                                       |                      |
                                                       +----------+-----------+
                                                                  |
                                                                  v
                                                        All gates passed?
                                                                  |
                                                        no -------+------ yes
                                                        |                |
                                                        v                v
                                                Hold candidate /     Promote to main
                                                fix / exception          |
                                                                         v
+----------------------+----------------------+----------------------+----------------------+
| Release support      | Protect main         | Prod staging         | Final smoke /        |
|                      |                      | Approval             | go-no-go input       |
|                      |                      | Production deploy    |                      |
+----------------------+----------------------+----------------------+----------------------+
```

## Current-State Discovery Table

| Step | Do We Have It Today? | Manual Or Automated? | Current Owner | Desired Owner | Blocking Or Advisory? | Pain Point | Gap / Action |
|---|---|---|---|---|---|---|---|
| PR template with AI usage/risk/tests |  |  |  |  |  |  |  |
| `code_review_skill` |  |  |  |  |  |  |  |
| Local Sonar/SonarLint |  |  |  |  |  |  |  |
| Local Snyk MCP/CLI/IDE |  |  |  |  |  |  |  |
| CodeRabbit on PRs |  |  |  |  |  |  |  |
| AWS PR validation |  |  |  |  |  |  |  |
| AWS status back to Bitbucket |  |  |  |  |  |  |  |
| Required checks before merge to `dev` |  |  |  |  |  |  |  |
| Unit tests in CI |  |  |  |  |  |  |  |
| SonarQube CI gate |  |  |  |  |  |  |  |
| Snyk CI gate |  |  |  |  |  |  |  |
| Secret scanning |  |  |  |  |  |  |  |
| IaC scanning |  |  |  |  |  |  |  |
| Dev environment deployment |  |  |  |  |  |  |  |
| Integration tests |  |  |  |  |  |  |  |
| QA regression |  |  |  |  |  |  |  |
| E2E regression |  |  |  |  |  |  |  |
| Security release validation |  |  |  |  |  |  |  |
| Performance validation |  |  |  |  |  |  |  |
| Main promotion approval |  |  |  |  |  |  |  |
| Prod-staging smoke |  |  |  |  |  |  |  |
| Production hypercare |  |  |  |  |  |  |  |

## Questions For Engineering

- Where does AI-generated code create the most review pain today?
- Are PRs too large?
- Which modules require stricter review?
- What should trigger architect review?
- Can developers reliably run local unit tests, Snyk, and Sonar checks?
- What does ready for review mean?
- Are tests meaningful, or are AI-generated tests often shallow?

## Questions For DevOps

- Which AWS CodePipeline/CodeBuild pipelines exist today?
- Do pipelines run on feature branch push, PR creation, merge to `dev`, or merge to `main`?
- Can AWS publish build status back to Bitbucket PRs?
- Can Bitbucket block merge based on AWS status?
- Are we building once and promoting the same artifact?
- Where do pipeline failures occur most often?

## Questions For Bitbucket / Platform

- Are `dev` and `main` protected?
- Are direct pushes blocked?
- Are required approvals enforced?
- Are required build statuses enforced?
- Can PR templates be enforced?
- Can PR size/readiness checks be automated?
- Can CODEOWNER/default reviewer rules be enforced?

## Questions For QA

- What is the entry criterion for QA?
- What is the exit criterion from QA?
- Which regression tests are automated?
- Which regression tests are manual?
- Are QA, E2E, security, and perf gates blocking?
- How often does QA receive unstable builds?
- Does QA test the same artifact that goes to production?

## Questions For Security

- How is Snyk Mode 1 reporting used today?
- Who receives centralized Snyk reports?
- Are high/critical findings aging without ownership?
- Is Snyk in CI blocking or advisory today?
- What findings require mandatory security approval?
- How are exceptions documented and expired?

## Decision Log

| Decision | Options | Recommendation | Owner | Due Date |
|---|---|---|---|---|
| Branch model | `feature/dev/main` vs add `release/*` | Start with `feature/dev/main` |  |  |
| CI enforcement | Advisory vs required | Required before merge to `dev` |  |  |
| Snyk CI gate | Advisory vs blocking | Blocking for new high/critical |  |  |
| PR size threshold | 300/500/1000 lines | 500 normal threshold |  |  |
| Changed-code coverage | 70/80/90% | Start at 80% |  |  |
| CodeRabbit role | Advisory vs blocking | Advisory initially |  |  |

