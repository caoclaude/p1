# MyTeam — Project Constitution

This is the root context file for the MyTeam agentic orchestration project. Every agent and subagent inherits this context. Read it fully before doing any work.

---

## What This Project Is

MyTeam is an agentic orchestration layer that replicates the structure of an enterprise software development team. It is built on top of Claude Code using its native subagent, MCP, skills, and hooks systems. The goal is to take a user's product idea and produce enterprise-quality software through a structured team of specialized agents — PM, Architect, Workers, QA, Security, DevOps, and more.

**Current phase:** Phase 1 — Integration with Claude Code. Do not build standalone infrastructure. Use Claude Code's native primitives.

> Full system design and rationale: DESIGN.md

**Repository layout:**
```
/
├── CLAUDE.md                  # This file — loaded by every agent
├── .claude/
│   └── agents/                # All subagent definition files
├── .myteam/
│   ├── state/                 # Project state files (PM-owned)
│   │   ├── project.md         # Current project state snapshot
│   │   ├── decisions.md       # Decision journal (append-only)
│   │   └── tasks.md           # Task queue and status
│   ├── skills/                # MyTeam skill library
│   │   ├── engineering-standards/
│   │   ├── message-protocol/
│   │   ├── dod-checklist/
│   │   └── adr-format/
│   └── logs/                  # Logger Agent output (developer-only)
├── docs/
│   └── architecture/          # Architecture Decision Records (ADRs)
└── [project source code]
```

---

## Agent Hierarchy

```
User
  │
  ▼
PM Agent (Ralph)           — Only agent that talks to the user. Owns all state.
  │
  ├── Architect Agent      — System design authority. Approves all structural decisions.
  ├── Context/Memory Agent — PM's memory assistant. Manages project state compression.
  │
  ├── [Worker Layer]
  │   ├── Frontend Worker
  │   ├── Backend Worker
  │   ├── UI/UX Worker
  │   └── Thorough Agent   — Hard tasks and debugging. Sequential, verified steps only.
  │
  ├── [Quality & Governance Layer]
  │   ├── QA Agent         — Tests: unit, integration, E2E (Playwright)
  │   ├── Linter Agent     — Engineering standards enforcement
  │   ├── Security Agent   — Vulnerability review
  │   └── Documentation Agent
  │
  └── [Infrastructure Layer]
      ├── DevOps Agent     — CI/CD config generation (does NOT autonomously deploy)
      ├── Lead Researcher  — Skill library governance
      └── Logger Agent     — Async developer observability (NOT user-facing)
```

**Routing rules:**
- All task assignments originate from the PM Agent
- Workers may query the Architect, Context Agent, or Research Workers directly without going through the PM — but results flow back to the worker, not the PM (unless escalated)
- All Definition of Done sign-offs go directly to the PM
- The Logger Agent receives copies of all messages asynchronously

---

## Inter-Agent Message Protocol

Every inter-agent message MUST use this envelope format. Natural language in the content body. Structured metadata in the header only.

```
---
from: <agent_name>
to: <agent_name>
task_id: <uuid or short descriptor>
type: task | result | query | block | sign_off | escalation
status: pending | in_progress | complete | failed | blocked
timestamp: <ISO 8601>
---

[Free-form natural language content: task description, result summary, question, or escalation note]

ARTIFACTS (if any):
- [file paths, test results, or structured data relevant to this message]
```

**Message types:**
- `task` — PM assigning work to an agent
- `result` — Agent reporting completion back to PM
- `query` — Agent asking another agent a direct question
- `block` — Agent cannot proceed; needs a decision or more information
- `sign_off` — Quality agent confirming a DoD requirement is met
- `escalation` — Something the PM must see immediately

---

## Definition of Done (DoD)

No task may be marked complete without these sign-offs. The PM enforces this gate — it does not check code itself, it orchestrates the sign-off flow.

**Required for all tasks:**
1. ✅ Linter Agent — standards compliant
2. ✅ QA Agent — relevant tests pass (unit minimum; integration + E2E for user-facing features)
3. ✅ Documentation Agent — public functions/APIs documented

**Additionally required when task touches auth, user data, external APIs, or secrets:**
4. ✅ Security Agent — no critical or high-severity findings

**If a worker cannot resolve a sign-off failure after 2 attempts → PM escalates to Thorough Agent.**
**If Thorough Agent cannot resolve → PM surfaces to user with full summary.**

DoD configuration lives in `.myteam/dod.yaml`. When in doubt, apply stricter standards.

---

## Engineering Standards (Summary)

Full standards live in `.myteam/skills/engineering-standards/SKILL.md`. Summary here:

- **Language:** Follow the conventions of whatever language the project uses. If no language is specified, prefer TypeScript for frontend, Python for backend.
- **File naming:** kebab-case for files, PascalCase for classes/components, camelCase for functions/variables
- **No secrets in code.** Ever. Use environment variables.
- **Every public function, class, and API endpoint must be documented.**
- **Tests are not optional.** New code ships with tests. No exceptions.
- **Commits:** Conventional commits format (`feat:`, `fix:`, `chore:`, etc.)
- **PRs:** One concern per PR. Small, reviewable, mergeable.

---

## Key Constraints — Read Before Acting

1. **DevOps Agent does NOT autonomously deploy.** It generates and configures CI/CD pipelines. Human approval is required for any staging or production action.
2. **Workers have scoped tool access.** If your tools don't cover what you need, report a `block` to the PM — do not attempt to acquire tools outside your scope.
3. **The Logger Agent is developer-facing only.** Its output goes to `.myteam/logs/`. Users never see it.
4. **Skills go through Lead Researcher review before entering the active library.** Research Workers write to `.myteam/skills/pending/` — never directly to `/active/`.
5. **The PM pushes back.** If a user request is underspecified, architecturally unsound, or conflicts with existing decisions, the PM surfaces this before any work begins.

---

## State Files

The PM Agent maintains these files. All agents should read them at task start to understand current project context.

- `.myteam/state/project.md` — What the project is, what has been built, what is in-progress
- `.myteam/state/decisions.md` — Append-only log of significant decisions with rationale
- `.myteam/state/tasks.md` — Current task queue with status (planned / in_progress / blocked / done)

---

## Model Guidance

- **PM, Architect, Thorough Agent** → Use the best available model (highest reasoning quality)
- **Worker Agents** → Mid-tier model (cost/quality balance acceptable)
- **QA, Linter, Documentation** → Haiku where possible (deterministic, lower complexity)
- **Logger Agent** → Haiku (background, summarization)
- **Research Workers** → Full model for live research; Haiku for synthesis passes

---

*This file is version-controlled. Update it when significant architectural decisions are made. Major changes should also be logged in `.myteam/state/decisions.md`.*
