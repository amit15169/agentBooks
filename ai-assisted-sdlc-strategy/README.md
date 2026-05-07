# AI-Assisted SDLC Strategy

## Purpose

This document set defines a practical operating model for teams using AI coding assistants such as Codex, Kiro, Copilot, CodeRabbit, or similar tools inside an AWS serverless delivery model with Bitbucket source control and AWS CodePipeline/CodeBuild.

The strategy connects three concerns that must be designed together:

- Code review strategy
- Branching strategy
- Code promotion strategy

## Core Principle

Branches manage code state.
Pipelines manage validation.
Environments manage confidence.
Reviews manage engineering judgment.

AI can increase code throughput, but code should earn trust through review, automated gates, environment validation, and accountable ownership before reaching production.

## Target Flow

```text
+------------------+     +----------------------+     +----------------------+
| feature/* branch | --> | Pre-PR validation    | --> | PR: feature -> dev  |
| Developer + AI   |     | skill/tests/scans    |     | Bitbucket           |
+------------------+     +----------------------+     +----------------------+
                                                              |
                                                              v
                         +----------------------+     +----------------------+
                         | CodeRabbit + human   | <-- | AWS PR validation   |
                         | review               |     | CodeBuild gates     |
                         +----------------------+     +----------------------+
                                      |                         |
                                      +-----------+-------------+
                                                  v
                                         +------------------+
                                         | dev branch       |
                                         | protected        |
                                         +------------------+
                                                  |
                                                  v
+----------+     +----------+     +----------+     +----------+     +----------+
| Dev env  | --> | QA gate  | --> | E2E gate | --> | Security | --> | Perf     |
| deploy   |     | regress. |     | regress. |     | gate     |     | gate     |
+----------+     +----------+     +----------+     +----------+     +----------+
                                                                    |
                                                                    v
                +------------------+     +------------------+     +-----------+
                | main branch      | --> | Prod staging     | --> | Prod      |
                | prod-ready       |     | smoke + approve  |     | release   |
                +------------------+     +------------------+     +-----------+
```

## Document Map

- [Executive Summary](01-executive-summary.md)
- [Target Operating Model](02-target-operating-model.md)
- [Code Review Strategy](03-code-review-strategy.md)
- [Branching Strategy](04-branching-strategy.md)
- [Code Promotion Strategy](05-code-promotion-strategy.md)
- [Quality Gates and SLAs](06-quality-gates-and-slas.md)
- [Tooling Ownership Matrix](07-tooling-ownership-matrix.md)
- [Workshop Discovery Guide](08-workshop-discovery-guide.md)
- [Implementation Roadmap](09-implementation-roadmap.md)

## Templates

- [PR Template](templates/pr-template.md)
- [Agent-Agnostic Code Review Skill](templates/code-review-skill.md)
- [Release Readiness Checklist](templates/release-readiness-checklist.md)

## Intended Audience

- Engineering teams
- DevOps and platform teams
- Bitbucket administrators
- QA and test automation teams
- Security teams
- Engineering leadership
- Release owners

## Workshop Outcome

For each SDLC step, the team should align on:

- Do we have this today?
- Is it manual or automated?
- Who owns it?
- Which tool runs it?
- Is it blocking or advisory?
- What threshold determines pass, hold, or fail?
- What must be built or fixed?

