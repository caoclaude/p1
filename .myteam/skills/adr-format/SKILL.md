---
name: adr-format
description: Architecture Decision Record format for the MyTeam Architect Agent. Load this skill when writing or reviewing an ADR. ADRs document significant architectural decisions with context, rationale, and consequences.
---

# Architecture Decision Records (ADRs)

ADRs document significant architectural decisions made during a project. They are the institutional memory of why the system is built the way it is.

---

## When to Write an ADR

Write an ADR for any decision that:
- Affects the overall structure of the system (file organization, module boundaries, service decomposition)
- Involves a technology or library choice with meaningful alternatives
- Establishes a pattern that will be repeated throughout the codebase
- Reverses or significantly modifies a prior decision
- Has meaningful trade-offs that future developers need to understand

Do NOT write an ADR for:
- Implementation details within a module
- Decisions that are trivially reversible
- Naming conventions (those belong in the engineering standards skill)

---

## File Location and Naming

```
docs/architecture/ADR-0001-title-in-kebab-case.md
docs/architecture/ADR-0002-next-decision.md
```

Number sequentially. Use four-digit numbers padded with zeros. The title should be a brief noun phrase describing the decision made (not the problem).

**Good ADR titles:**
- `ADR-0001-use-postgresql-for-primary-database.md`
- `ADR-0002-jwt-for-stateless-authentication.md`
- `ADR-0003-feature-based-directory-structure.md`

**Bad ADR titles:**
- `ADR-0001-database-decision.md` (too vague)
- `ADR-0001-should-we-use-postgresql.md` (frame the decision, not the question)

---

## ADR Template

```markdown
# ADR-[NUMBER]: [Title — brief noun phrase describing the decision]

**Date:** YYYY-MM-DD
**Status:** proposed | accepted | deprecated | superseded by ADR-XXXX
**Deciders:** Architect Agent [, PM Agent if scope involved] [, User if user-directed]

---

## Context

What is the situation that requires a decision? Describe the forces at play:
- The technical or product constraint driving this decision
- What would happen if no decision were made
- Any relevant prior decisions this builds on or reacts to

Keep this factual. No opinions yet — just the situation as it stands.

---

## Decision

State the decision clearly in one or two sentences.

> We will use PostgreSQL as the primary database, deployed via a managed RDS instance on AWS.

Then elaborate on the key details: configuration choices, scope of application, any conditions or exceptions.

---

## Rationale

Why this decision over the alternatives? Address:
- What makes this the right choice for this situation
- How it satisfies the constraints described in Context
- Why the trade-offs are acceptable

Be specific. "It's more popular" is not rationale. "It provides ACID transactions and JSON column support, which our data model requires, and our team has direct experience with it" is rationale.

---

## Alternatives Considered

For each meaningful alternative that was evaluated:

### [Alternative Name]
**What it is:** Brief description
**Why it was not chosen:** Specific reason — what trade-off made it less suitable for this situation

---

## Consequences

**Positive:**
- What becomes easier or better as a result of this decision

**Negative / Trade-offs:**
- What becomes harder, more constrained, or more expensive
- What flexibility is lost

**Neutral (things that change but aren't better or worse):**
- [if any]

---

## Related Decisions

- Links to ADRs this decision builds on or relates to
- Links to ADRs that will need to be updated or superseded as a result
```

---

## Status Lifecycle

- **proposed** — Under discussion, not yet implemented
- **accepted** — Decided and being implemented or already in effect
- **deprecated** — No longer relevant; system has moved away from this approach
- **superseded by ADR-XXXX** — Replaced by a later decision (link to it)

When superseding an ADR, update the old ADR's status to `superseded by ADR-XXXX` and reference the old ADR in the new one's Context section.

---

## Example: Short ADR

```markdown
# ADR-0003: Feature-Based Directory Structure

**Date:** 2026-03-01
**Status:** accepted
**Deciders:** Architect Agent

## Context

The project needs a directory structure for organizing source code. Two common patterns exist: type-based (controllers/, models/, views/ at the top level) and feature-based (features/auth/, features/payment/, etc.). The project will grow to include 8-12 distinct features.

## Decision

We will use a feature-based directory structure where all code related to a feature lives together.

```
src/
  features/
    auth/
      routes.ts
      service.ts
      models.ts
      auth.test.ts
    payment/
      ...
  shared/           # utilities used across features
  app.ts
```

## Rationale

Feature-based structure scales better as the project grows — adding a new feature means adding one new directory rather than adding files to many directories. It also makes it easier to understand the scope of a change: if you're working on auth, you work in features/auth/.

## Alternatives Considered

### Type-based structure (controllers/, models/, services/)
Not chosen because as features multiply, related code becomes scattered across many directories. A change to the auth feature might touch controllers/auth.ts, models/user.ts, services/auth.ts, and middleware/auth.ts — four different directories for one logical concern.

## Consequences

Positive:
- New features are self-contained and easy to locate
- Feature deletion or extraction to a separate service is straightforward

Negative:
- Shared utilities require a `shared/` or `common/` directory that can become a dumping ground — requires discipline to keep it lean
```
