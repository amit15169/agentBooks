# The Golden Knowledge Framework

**Building the Foundational Intelligence Layer for Agent-Assisted Engineering**

DevX & AI Engineering — Spec-Driven Development Program
Version 1.0 | April 2026 | For Review & Discussion

---

## 1. Intent

> Why are we doing this? What problem does it solve from first principles?

### 1.1 The First Principles Problem

In every mature engineering discipline, there is a codified body of knowledge that practitioners build upon. A mechanical engineer designing a car component does not reinvent the laws of metallurgy — they apply known material science to a specific problem. A civil engineer building a bridge does not debate load distribution from scratch — they apply established structural principles to a specific site. A chip manufacturer perfects the art of delivery to nanometer-level precision because the knowledge is codified, standardised, and repeatable.

Software engineering is different. There is no equivalent codified foundation. Two engineers given identical requirements will produce implementations that are architecturally and structurally different — using different frameworks, different patterns, different error handling strategies, different data models. Both may work. Both may be defensible. But they are fundamentally incompatible, unmergeable, and inconsistently maintainable.

> **The core problem:** In software engineering, "how we build things" is not standardised. It is tribal, contextual, and varies by engineer, team, and time. This is the root cause of inconsistency, rework, and slow delivery.

### 1.2 Why This Matters Now — The Agent Problem

In the traditional human-led development model, tribal knowledge lived in engineers' heads. It was passed down through code reviews, pair programming, and team culture. Slow, imperfect, but functional.

In the agent-assisted model we are building, agents do not have heads. They cannot absorb tribal knowledge through osmosis. They cannot ask "how do we usually do this?" and receive an intuitive answer. They need explicit, structured, machine-readable knowledge — or they will default to generic patterns that are inconsistent with your standards, your domain, and your system.

This is why agents, despite being technically capable, produce inconsistent code today. They know how to build APIs in general. They do not know how *you* build APIs — your conventions, your constraints, your trade-offs, your domain. That gap is not a limitation of agent capability. It is a limitation of available context.

> **The insight:** Agents are powerful but context-starved. The Golden Knowledge Framework is the context. Without it, you are giving agents a sophisticated brain with no memory of who you are, what you do, or how you do it.

### 1.3 What We Are Trying to Achieve

We are building a layered, hierarchical knowledge base that answers one question at every level of abstraction:

> **"How do we build things here — and why?"**

Not in theory. Not in general. Specifically, concretely, with real examples, real code patterns, real architectural decisions, and real rationale. A knowledge base that both humans and agents can read and interpret consistently — producing the same understanding of intent every time.

The goal is not a perfect document written once. It is a living knowledge system that grows as we build, learns from what we create, and becomes increasingly precise over time. Think of it as engineering institutional memory — externalised, structured, and machine-readable.

### 1.4 The Strategic Payoff

| Without Golden Knowledge | With Golden Knowledge | The Difference |
|---|---|---|
| Agents produce generic code that violates your standards | Agents produce code consistent with your patterns | Fewer review cycles, less rework |
| Every engineer interprets requirements differently | Everyone — human and agent — builds the same way | Consistency at scale |
| Tribal knowledge walks out when engineers leave | Knowledge is captured, versioned, and permanent | Institutional resilience |
| New engineers take months to get up to speed | New engineers and agents have an explicit playbook | Faster onboarding |
| Spec review and code review catch inconsistencies late | Inconsistencies prevented at the knowledge layer | Shift quality left |
| Delivery speed plateaus as complexity grows | Delivery accelerates as knowledge compounds | Sustainable velocity |

---

## 2. The Knowledge Framework

### 2.1 The Layered Architecture

Knowledge is not flat — it is hierarchical. Foundational principles inform domain patterns, which inform system design, which inform service implementation. The framework reflects this natural hierarchy.

---

#### L0 — Foundational Engineering Patterns
*How we build things — concrete, opinionated, with real examples*

Workload patterns for APIs, ETL pipelines, batch jobs, UIs, microservices. AWS primitives we use (15-20 services). Python patterns and conventions. This is the bedrock that everything else builds on.

---

#### L1 — Platform & Ecosystem Standards
*The tools, services, and constraints we operate within*

AWS serverless ecosystem specifics. Security guardrails. Approved libraries and frameworks. Naming conventions. Logging standards. Error handling patterns. The rules of the road.

---

#### L2 — Company Context & Reference Architecture
*How our existing ecosystem fits together*

Overview of existing systems (25+ years of evolution). Reference architecture showing how systems interact. Integration patterns and protocols. What each system owns and what it does not.

---

#### L3 — Product & Domain Architecture
*TPS — what we are building and how it fits in*

TPS domain decomposition. Services and their responsibilities. How TPS integrates with the existing ecosystem. Domain boundaries and ownership. Data flow and event patterns across domains.

---

#### L4 — Service-Level Implementation Detail
*The specifics of each service within each domain*

Data models, entity relationships, state machines. API contracts. Sequence diagrams. Business rules and edge cases. This layer grows as we build — captured through the spec-driven process.

---

> **Note:** Layer 4 is already being built through your spec-driven development process. Every `requirements.md`, `design.md`, and `tasks.md` is Layer 4 knowledge. The gap is Layers 0–2.

### 2.2 What We Have vs What We Need

| Layer | Current State |
|---|---|
| L0 — Foundational Patterns | **MISSING** — exists only in engineers' heads as tribal knowledge |
| L1 — Platform & Ecosystem Standards | **PARTIAL** — some AWS patterns documented, not consolidated |
| L2 — Company Context & Reference Architecture | **PARTIAL** — scattered across Confluence, diagrams, institutional memory |
| L3 — Product & Domain Architecture | **IN PROGRESS** — being built through L1/L2 SDLC phases |
| L4 — Service-Level Detail | **BUILDING** — every spec adds to this layer in machine-readable format |

### 2.3 Why Start With Layer 0

Layer 0 is the highest leverage investment. Here is why:

- Every service you build (Layer 4) is an implementation of a workload pattern (Layer 0). If L0 is solid, L4 becomes faster and more consistent.
- Your spec review skill and code review skill evaluate against L0 standards. Without L0, those skills use generic best practices instead of your specific patterns.
- Your skill author produces skills based on available knowledge. Better L0 = better skills = faster, more consistent implementation.
- Layer 0 is finite. There are three to five workload patterns you actually build. Each can be captured in a focused, concrete document.
- Layer 0 does not require waiting for six months of production code. It can be bootstrapped from existing knowledge in two to four weeks.

---

## 3. Layer 0 — What It Contains

### 3.1 The Three Primary Workload Patterns

You have identified three workload patterns that cover the majority of what your team builds today. Each needs a dedicated, concrete pattern document.

| Workload Pattern | What It Covers | Why It Matters |
|---|---|---|
| **API Development** | REST API design, endpoint structure, request/response schemas, authentication, error handling, validation, rate limiting, versioning, Lambda + API Gateway patterns | Most common workload. Every payment service exposes APIs. Inconsistency here propagates everywhere. |
| **ETL Pipelines** | Data extraction, transformation rules, loading strategies, error handling, idempotency, retry logic, dead-letter queues, EventBridge + Lambda + DynamoDB patterns | Critical for payment data flows, reconciliation, reporting. Gets complex fast without patterns. |
| **Batch Processing** | Scheduled jobs, large-dataset handling, checkpointing, partial failure recovery, Step Functions patterns, CloudWatch scheduling, cost optimisation | Reconciliation, settlement, reporting. High risk of partial failure in payment context. |

**Future patterns to document as they emerge:**
- UI/Frontend (React + API Gateway)
- Real-time streaming (Kinesis + Lambda)
- Microservice-to-microservice communication (EventBridge, SQS, SNS)
- OLTP read-heavy patterns (DynamoDB + caching)
- OLAP / reporting patterns (S3 + Athena / Redshift)

### 3.2 What Each Pattern Document Contains

Every L0 pattern document follows the same structure. It is not a tutorial. It is a recipe — specific, opinionated, with real examples.

| Section | Content |
|---|---|
| **When to use this pattern** | Criteria for choosing this workload pattern. What signals tell you this is the right approach. |
| **Reference architecture** | Diagram showing AWS services involved, data flow, integration points. Opinionated — not generic. |
| **Directory and file structure** | Exact folder layout, file naming conventions. No ambiguity about where things go. |
| **Data model conventions** | How to design DynamoDB tables, GSIs, sort keys for this pattern. Access-pattern-first design. |
| **API / Interface contract** | How to define OpenAPI specs, request/response schemas, error codes. With a real example. |
| **Error handling patterns** | Exactly how errors are structured, logged, returned, and retried. With code examples. |
| **Logging conventions** | What to log, what not to log, log levels, log structure (JSON), PII masking rules. |
| **Security conventions** | Authentication, authorisation, secrets management, input validation. Non-negotiable. |
| **Testing patterns** | Unit test structure, integration test approach, what must be tested vs. what is optional. |
| **Prohibited patterns** | What you must never do in this workload. With rationale. Agents must be explicitly told what not to do. |
| **Real example** | A complete, working implementation of a simple version of this pattern from your codebase. |

### 3.3 Prohibited Patterns — The Most Valuable Section

The prohibited patterns section is the hardest to write and the most valuable. It contains your "war stories" — patterns that looked reasonable but caused production incidents, rework, or maintenance nightmares.

**Examples of what prohibited patterns look like:**

```
# API — Prohibited Patterns

❌ NEVER: Returning raw DynamoDB errors to the API caller
   Why: Leaks internal implementation details. Breaks API contract. Security risk.
   Instead: Wrap all DynamoDB errors in domain-specific error types before returning.

❌ NEVER: Accepting unbounded input arrays without size limits
   Why: Memory exhaustion. Lambda timeout. Cost explosion.
   Instead: Always enforce MAX_BATCH_SIZE = 100 (or domain-appropriate limit) with 422 response.

❌ NEVER: Storing card numbers or CVVs anywhere — logs, DynamoDB, S3, anywhere
   Why: PCI-DSS violation. Immediate security incident.
   Instead: Tokenise at point of entry. Never touch raw card data after tokenisation.
```

---

## 4. How to Bootstrap Layer 0

### 4.1 The Two Paths

**Path A: Wait and Derive (8–12 months)**
- Wait until you have built enough services to derive patterns from real code
- Extract and document patterns from what you have built
- ✓ Knowledge grounded in reality
- ✓ Lower risk of documenting wrong patterns
- ✗ Agents operate blind for 8–12 months
- ✗ Inconsistency baked into first wave of services
- ✗ Slower delivery during most critical phase

**Path B: Bootstrap Now (6–8 weeks)**
- Bootstrap knowledge from what your team already knows
- Use agents to help structure and document it
- Refine as you build
- ✓ Agents have context from day one
- ✓ Faster delivery starting immediately
- ✓ Team alignment before inconsistency spreads
- ✓ Validates patterns against real builds
- ✗ Initial version will be imperfect — needs iteration

> **Recommendation: Path B — Bootstrap Now.** Imperfect knowledge now beats perfect knowledge a year from now. Mark all L0 documents as v0.1 drafts and refine as you build. The cost of waiting is inconsistency that compounds across every service you build in the next 12 months.

### 4.2 The Bootstrap Process

Layer 0 can be bootstrapped in six to eight weeks using a structured extraction process. The knowledge already exists — it is in your team's heads, your existing code, your past architectural decisions.

| Week | Activity |
|---|---|
| **Week 1** | **Knowledge Extraction Sessions.** Run three focused sessions (one per workload pattern) with your tech leads and architects. Use structured questions to extract what they know. Record everything. Do not organise yet — just capture. |
| **Week 2** | **Pattern Drafting.** Use agents to help structure the raw knowledge into the L0 pattern document template. Aim for 80% complete — do not gold-plate. Mark sections where knowledge is uncertain. |
| **Week 3** | **Real Example Integration.** Take one real implementation from your codebase for each pattern. Add it to the document as the reference example. Annotate it: "This is good because..., This we would change because..." |
| **Week 4** | **Prohibited Patterns & Edge Cases.** Gather your "war stories" — things that went wrong, things you never do again. These become the prohibited patterns section. This is high-value knowledge that is hardest to extract. |
| **Week 5–6** | **Review & Validation.** Run the draft L0 documents through your team. Have engineers try to use them to build something small. Identify gaps. Refine. Repeat. |
| **Week 7–8** | **Agent Integration.** Feed L0 documents into your skill author. Run your spec review and code review skills against real work. Measure whether agent output improves. Calibrate. |

### 4.3 Extraction Questions

Use these questions in your knowledge extraction sessions to pull out the tribal knowledge:

#### For the API Pattern:
- Show me the best API you have ever built here. Why is it the best?
- What is the first thing you do when starting a new API endpoint?
- What mistakes do junior engineers make most often when building APIs here?
- What would you never do in an API? What pattern would you immediately reject in a code review?
- How do you handle authentication? Show me the exact pattern.
- What does a correct error response look like? Show me a real example.
- How do you validate input? Where does validation happen?
- What is your approach to API versioning?

#### For the ETL Pattern:
- How do you ensure idempotency in a data pipeline? Show me how you actually do it.
- What happens when an ETL job fails halfway through? Walk me through the recovery.
- How do you handle schema changes in source data?
- What is your dead-letter queue strategy?
- Show me a real ETL pipeline you are proud of. What makes it good?
- How do you handle large volumes — say, 10 million records?

#### For the Batch Processing Pattern:
- How do you handle a batch job that processes 10 million records?
- What is your checkpointing strategy?
- How do you handle partial failures without reprocessing everything?
- What is your approach to cost optimisation for batch workloads?
- How do you schedule and monitor batch jobs?
- What is your alerting strategy when a batch job fails?

---

## 5. Integration with the Skill Framework

The Golden Knowledge Framework is not a standalone document. It is the foundation upon which every skill in your AI-DLC pipeline operates.

| Skill | How It Uses Golden Knowledge |
|---|---|
| **Spec Writer Skill** | Uses L0 patterns to guide spec creation. When writing a spec for a new API, the skill references the L0 API pattern to ensure the spec covers all required areas — error handling, auth, validation, logging. |
| **Spec Review Skill** | Evaluates specs against L0 patterns. Flags gaps where the spec deviates from or omits required L0 elements. CSE injection points in the skill are populated from L1 standards. |
| **Code Review Skill** | Validates implementation against L0 patterns and L1 standards. The prohibited patterns list in the code review skill is derived from L0 prohibited patterns sections. |
| **Skill Author** | Uses L0 and L1 as context when generating new skills. Better foundational knowledge = more precise, domain-aware skills. |
| **Future Skills** | Any new skill (test generation, incident triage, refactoring) starts from L0/L1 context, not generic best practices. |

> **The connection:** The Golden Knowledge Framework is the context layer that makes every skill smarter. Without it, skills operate on generic patterns. With it, skills operate on *your* patterns — producing consistent, domain-aware, company-aligned outputs.

### 5.1 How Knowledge Flows Through the Pipeline

```
Golden Knowledge (L0-L2)
        │
        ▼
┌───────────────────┐
│   Skill Author    │  ← Uses L0/L1 to generate domain-aware skills
└────────┬──────────┘
         │
    ┌────┴────┐
    ▼         ▼
┌────────┐  ┌────────────┐
│  Spec  │  │    Spec    │  ← Both reference L0 patterns
│ Writer │  │  Reviewer  │     and L1 standards
└────┬───┘  └─────┬──────┘
     │             │
     └──────┬──────┘
            ▼
     Implementation (Kiro)
            │
            ▼
┌───────────────────┐
│   Code Reviewer   │  ← Validates against L0 prohibited patterns
└───────────────────┘     and L1 standards
            │
            ▼
      Production Code
  (Consistent, Safe, Traceable)
```

---

## 6. Next Steps

1. **Validate this framework** with the strategy team and tech leads. Confirm the layer model resonates and the workload patterns are correct.

2. **Schedule three knowledge extraction sessions** — one per workload pattern. Bring tech leads, senior engineers, and architects. Use the extraction questions from Section 4.3.

3. **Build the L0 API Pattern document first** (highest frequency workload). Use the pattern document structure from Section 3.2. Target 80% complete in week 2.

4. **Inject the L0 API Pattern into the Spec Review Skill and Code Review Skill** as the first CSE standards document. Validate that skill outputs improve against a real spec or code submission.

5. **Repeat for ETL and Batch patterns.** Then begin documenting L1 Platform Standards.

6. **Establish a versioning and review cadence** for L0/L1 documents. As you build more services, update patterns to reflect real-world learnings. Treat this as a living document — version it like code.

7. **Begin L2 Company Context documentation** — a lightweight reference architecture showing existing systems and their relationships. Does not need to be exhaustive — just enough for agents to understand the ecosystem they are building within.

---

## Appendix A: L0 Document Template

Use this template for each workload pattern document.

```markdown
# L0 Pattern: [API / ETL / Batch]

Version: 0.1 (Draft)
Last Updated: [date]
Owner: [team]

---

## When to Use This Pattern
[Criteria and signals for choosing this pattern]

## Reference Architecture
[Mermaid diagram or link to architecture diagram]

## Directory & File Structure
[Exact folder layout with naming conventions]

## Data Model Conventions
[DynamoDB design, access patterns, GSI strategy]

## Interface Contract
[OpenAPI spec example or structure]

## Error Handling
[Error types, structure, logging, retry logic]
[Code example]

## Logging Conventions
[What to log, log levels, JSON structure, PII rules]
[Code example]

## Security Conventions
[Auth pattern, secrets management, input validation]
[Code example]

## Testing Patterns
[Unit test structure, integration test approach]
[Code example]

## Prohibited Patterns
[List of never-do patterns with rationale]

## Real Example
[Link to or inline example from actual codebase]

## Version History
| Version | Date | Changes |
|---|---|---|
| 0.1 | [date] | Initial draft — bootstrapped from team knowledge |
```

---

## Appendix B: Knowledge Maturity Model

Use this to assess the maturity of your golden knowledge at any point in time.

| Level | Description | Signal |
|---|---|---|
| **Level 1 — Tribal** | Knowledge exists only in engineers' heads | Inconsistent code across services; long onboarding times |
| **Level 2 — Documented** | Knowledge captured in documents (Confluence, wikis) | Humans can find and read it; agents cannot use it reliably |
| **Level 3 — Structured** | Knowledge in machine-readable format (markdown, YAML) | Agents can read and apply it; some inconsistency remains |
| **Level 4 — Validated** | Knowledge tested against real implementations | Patterns proven to work; gaps identified and closed |
| **Level 5 — Compounding** | Knowledge grows automatically as you build | Every new service refines the knowledge; consistency is the default |

**Current state:** Level 1–2. **Target in 6 months:** Level 3–4.

---

> **Closing thought:** The teams that win in the agent-assisted engineering era will not be those with the most sophisticated agents — they will be the ones who have given their agents the most precise, structured, domain-specific context to work from. This framework is how you build that advantage.