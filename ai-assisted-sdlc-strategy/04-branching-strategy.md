# Branching Strategy

## Recommendation

Use a simple branch model initially:

```text
feature/* -> dev -> main
```

Keep QA, E2E, security, performance, prod-staging, and production as environments and pipeline stages, not long-lived branches.

## Branch Responsibilities

| Branch | Purpose | Protection |
|---|---|---|
| `feature/*` | Isolated developer work | Developers may push directly |
| `dev` | Integration branch for reviewed and validated changes | Protected; PR required |
| `main` | Production-ready branch | Highly protected; PR/promotion required |

## Why Avoid Environment Branches

Environment branches such as `qa`, `e2e`, `security`, `perf`, or `staging` often create drift and confusion.

Preferred model:

```text
Code maturity = branch
Validation maturity = pipeline stage/environment
```

## Protection Rules

For `dev`:

- No direct pushes
- PR required
- Required build status from AWS validation
- Required human approval
- CODEOWNER approval for sensitive paths
- No unresolved required comments
- No failed required checks

For `main`:

- No direct pushes
- Release-ready promotion only
- Required evidence from QA, E2E, security, and performance gates
- Required release owner approval
- Required production rollback plan
- Required deployment validation

## When To Add `release/*`

Do not add release branches by default.

Add `release/*` only if one or more of these are true:

- QA cycles are long while new development must continue into `dev`
- Multiple releases need to be stabilized in parallel
- Production hotfixes need isolation from ongoing development
- Release candidate hardening takes multiple days or weeks
- Compliance requires a stable release candidate branch

If adopted:

```text
feature/* -> dev -> release/* -> main
```

Rules for `release/*`:

- Only release-blocking fixes should enter
- All fixes must merge back to `dev`
- Promotion evidence should be attached to the release branch or release record

## Hotfix Strategy

Preferred simple model:

```text
hotfix/* -> main -> production
             |
             v
            dev
```

Hotfixes should:

- Be narrowly scoped
- Require senior approval
- Run required tests and scans
- Be merged back into `dev` immediately after production release

