# Executive Summary

## Problem

AI coding assistants make it easier for developers to generate larger volumes of code quickly. This creates pressure on reviewers, QA, DevOps, and release governance because the rate of code creation can exceed the rate at which code can be safely reviewed, tested, and promoted.

The current delivery model uses:

- Bitbucket for source control and pull requests
- AWS CodePipeline and CodeBuild for build, validation, and deployment
- AWS serverless architecture
- Feature branch to dev to main flow
- Non-production gates such as QA, E2E, security, and performance
- Snyk in two modes: centralized Bitbucket/repo scanning and local developer usage through MCP, CLI, or IDE
- Planned AI review support through CodeRabbit and a shared `code_review_skill`

## Recommendation

Keep the branch model simple:

```text
feature/* -> dev -> main
```

Use environments and AWS pipeline stages for confidence-building:

```text
Dev -> QA -> E2E -> Security -> Performance -> Prod Staging -> Production
```

Avoid adding `release/*` branches unless the team has a clear need for release isolation, long QA hardening cycles, multiple concurrent releases, or frequent hotfix isolation.

## Operating Model

Use a layered quality model:

```text
Local developer checks
  -> PR readiness checks
  -> AI-assisted PR review
  -> AWS CI validation
  -> human review
  -> dev integration
  -> QA/E2E/security/perf gates
  -> main
  -> prod-staging
  -> production
```

## Key Decisions Needed

| Decision | Recommended Direction |
|---|---|
| Branching | Use `feature/* -> dev -> main` initially |
| Release branches | Add only if release isolation pain is proven |
| AI review standard | Create and adopt an agent-agnostic `code_review_skill` |
| PR review assistant | Use CodeRabbit on Bitbucket PRs |
| CI engine | Use AWS CodePipeline/CodeBuild |
| PR enforcement | Bitbucket must require AWS validation status before merge |
| Quality gate | Run SonarQube in CodeBuild |
| Security gate | Run Snyk in local developer workflows and CodeBuild |
| Snyk reporting | Continue centralized repo scanning for governance |
| Promotion | Build once, promote the same versioned artifact through gates |

## Desired Outcome

The target state should:

- Reduce noisy AI-generated PRs before human review
- Make PRs smaller and more reviewable
- Protect `dev` and `main`
- Make promotion evidence-based
- Clarify ownership across Engineering, DevOps, Bitbucket, QA, Security, and Release
- Create consistent quality thresholds for proceed, hold, or block decisions

