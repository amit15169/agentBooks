# Target Operating Model

## Mental Model

```text
Local / Pre-PR
  Prevent noisy AI-generated code from entering review

PR to dev
  Prove the change is reviewable, buildable, tested, and safe enough to integrate

dev branch
  Validate integrated system behavior

QA / E2E / Security / Perf
  Increase release confidence using the same promoted artifact

main
  Represent production-ready code

prod-staging / prod
  Release through controlled deployment, smoke tests, approval, and monitoring
```

## End-To-End Process

```text
PHASE 1: LOCAL / PRE-PR

  Engineering
      |
      v
  feature/* branch
      |
      +--> write/update unit tests
      +--> run code_review_skill
      +--> run local Sonar/SonarLint
      +--> run local Snyk MCP/CLI/IDE
      |
      v
  Ready to open PR?
      |-- no --> fix locally
      |
      v
     yes


PHASE 2: PR TO DEV

  Bitbucket PR: feature/* -> dev
      |
      +--> PR hygiene gate
      |       Owner: Bitbucket Team / DevOps
      |
      +--> CodeRabbit review
      |       Owner: Engineering
      |
      +--> AWS CodeBuild PR validation
      |       Owner: DevOps
      |       Runs: build, unit tests, package/synth, SonarQube, Snyk, secrets, IaC
      |
      +--> Human review
              Owner: Engineering / CODEOWNER / Security where required
      |
      v
  All required checks and approvals passed?
      |-- no --> hold PR / fix / request exception
      |
      v
     yes
      |
      v
  Merge to protected dev branch


PHASE 3: CODE PROMOTION

  dev branch
      |
      v
  AWS CodePipeline deploys same artifact through gates
      |
      +--> Dev environment: deploy + smoke + integration
      +--> QA gate: functional regression
      +--> E2E gate: end-to-end regression
      +--> Security gate: release security validation
      +--> Performance gate: SLO/load validation
      |
      v
  All promotion gates passed?
      |-- no --> hold candidate / fix / approve exception
      |
      v
     yes
      |
      v
  Promote to main
      |
      v
  Prod staging -> final smoke -> approval -> production -> hypercare
```

| # | Phase | Step | What Happens | Primary Owner | Tooling | Rationale |
|---:|---|---|---|---|---|---|
| 1 | Feature development | Create `feature/*` branch | Developer works in an isolated branch and may use AI assistants | Engineering | Bitbucket, IDE, Codex, Kiro | Keeps AI-assisted work isolated from shared branches |
| 2 | Feature development | Write/update unit tests | Developer adds tests for new or changed logic | Engineering | Local test framework | Keeps correctness close to the code change |
| 3 | Pre-PR | Run `code_review_skill` | AI-assisted self-review checks readiness, risk, tests, architecture, security | Engineering | Agent-agnostic skill | Reduces low-quality AI output before PR |
| 4 | Pre-PR | Run local quality checks | Developer runs fast maintainability checks | Engineering | SonarLint/local Sonar | Catches obvious code quality issues early |
| 5 | Pre-PR | Run local Snyk checks | Developer checks security/dependency/SAST findings locally | Engineering | Snyk MCP, CLI, IDE extension | Shifts security feedback left |
| 6 | PR creation | Open PR to `dev` | Developer creates Bitbucket PR with risk, AI usage, test evidence | Engineering | Bitbucket PR template | Creates formal review and audit point |
| 7 | PR readiness | Validate PR hygiene | Check size, description, test evidence, dependency changes, risk level | DevOps / Bitbucket Team | Bitbucket automation, CodeBuild, custom check | Prevents unreviewable PRs from entering the queue |
| 8 | PR review | AI PR review | CodeRabbit summarizes changes, risks, and review suggestions | Engineering | CodeRabbit | Helps humans focus review attention |
| 9 | PR validation | Run CI | Build, package, tests, scans, quality gates | DevOps | AWS CodeBuild | Makes validation repeatable outside developer laptops |
| 10 | Human review | Peer/domain review | Review correctness, maintainability, domain fit, and risk | Engineering | Bitbucket | Keeps accountability human |
| 11 | Protected merge | Merge to `dev` | Merge only after required checks and approvals pass | Engineering / Bitbucket Team | Bitbucket branch restrictions | Protects integration branch |
| 12 | Dev validation | Deploy to Dev | `dev` deploys to Dev environment | DevOps | AWS CodePipeline | Validates integrated branch as a system |
| 13 | QA gate | Functional regression | QA validates business regression scope | QA | QA automation/manual tests | Detects functional regressions |
| 14 | E2E gate | End-to-end validation | Validate critical journeys across systems | QA / Engineering | E2E automation | Confirms cross-service behavior |
| 15 | Security gate | Release security validation | Scan release candidate and review exceptions | Security / Platform | Snyk, SAST, IaC, secrets | Prevents unapproved risk promotion |
| 16 | Perf gate | Performance validation | Validate latency, error rate, throughput, cold starts | Engineering / DevOps / Perf | Load tools, CloudWatch, X-Ray | Confirms no material SLO regression |
| 17 | Main promotion | Promote to `main` | Release-ready code moves to production branch | Release Owner / Engineering Lead | Bitbucket PR or controlled promotion | Makes `main` production-ready |
| 18 | Prod-staging | Deploy to prod-staging | Same artifact deploys to production-like staging | DevOps | AWS CodePipeline | Final release validation before prod |
| 19 | Production | Deploy to prod | Approved release is deployed and monitored | DevOps / Release Owner | AWS CodePipeline, CloudWatch | Controlled production release |

## Build Once, Promote Same Artifact

The pipeline should create a versioned artifact once and promote that same artifact through QA, E2E, security, performance, prod-staging, and production.

This avoids the risk of validating one build and deploying another.

## Blocking vs Advisory

Blocking gates stop promotion or merge. Advisory gates create visibility but do not stop progress.

Recommended blocking gates:

- PR hygiene for required metadata and size limits
- Build
- Unit tests
- SonarQube quality gate
- Snyk high/critical threshold
- Secret scanning
- Required human approvals
- Critical regression tests
- Production smoke tests

Recommended advisory signals:

- Centralized Snyk portfolio reports
- Trend dashboards
- Non-critical code smells below agreed threshold
- Technical debt backlog items

