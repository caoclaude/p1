# MyTeam — Agentic Software Development Orchestration System
### Design Document v0.1 (Working Draft)

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Strategic Approach](#2-strategic-approach)
3. [System Architecture](#3-system-architecture)
4. [Agent Roster & Responsibilities](#4-agent-roster--responsibilities)
5. [Inter-Agent Communication Protocol](#5-inter-agent-communication-protocol)
6. [Definition of Done Mechanism](#6-definition-of-done-mechanism)
7. [Skill Library & Governance](#7-skill-library--governance)
8. [Context & Memory Management](#8-context--memory-management)
9. [CI/CD Integration Strategy](#9-cicd-integration-strategy)
10. [Toolchain & Integrations](#10-toolchain--integrations)
11. [Logger & Developer Observability](#11-logger--developer-observability)
12. [Open Questions & Future Decisions](#12-open-questions--future-decisions)
13. [Phased Roadmap](#13-phased-roadmap)

---

## 1. Project Overview

**Working Name:** MyTeam

**One-line summary:** An agentic orchestration layer that replicates the structure and standards of a full enterprise software development team, integrated with Claude Code as the execution environment.

**Core problem being solved:** Current AI coding tools are capable at the individual task level but have no concept of team structure, project governance, engineering standards enforcement, or the staged verification that makes enterprise software reliable. A single AI coding assistant is like a talented contractor with no PM, no QA, no code review, and no standards — MyTeam provides all of that.

**Goal:** Given a user's product idea or feature request, MyTeam should be able to plan, design, build, test, document, and prepare for deployment at enterprise quality standards — with a structured agent team that mirrors how real software organizations work.

---

## 2. Strategic Approach

### Phase 1 — Integration with Claude Code (Current Focus)
Build MyTeam as an agentic workflow layered on top of Claude Code. Leverage Claude Code's existing tool-use, MCP integration, file system access, and subagent capabilities. Focus all engineering effort on the orchestration logic, agent prompting, and communication protocol rather than infrastructure.

**Rationale:** The hardest and most valuable problems are in the orchestration layer. Building a custom CLI before validating that the agent team behaves correctly is solving the wrong problems first. Claude Code provides a stable, capable shell to prototype against.

### Phase 2 — Standalone Application (Future)
Once orchestration is validated on real projects and the system's infrastructure needs are well understood, extract MyTeam into a standalone application with its own CLI, model routing, and native integrations.

**Trigger for Phase 2:** The system is running real multi-session projects end-to-end with consistent quality, and Claude Code's constraints (context management, model routing, custom memory) are demonstrably limiting.

---

## 3. System Architecture

```
User
  │
  ▼
┌─────────────────────────────────┐
│        PM Agent (Lead)          │  ◄── State management, user interface,
│  - Project state                │       product design doc, task routing,
│  - Definition of Done gating    │       definition of done enforcement
│  - Task dispatch                │
└──────────┬──────────────────────┘
           │ dispatches tasks via message protocol
    ┌──────┴───────────────────────────────────────┐
    │                                              │
    ▼                                              ▼
┌───────────────────┐                  ┌───────────────────┐
│  Architect Agent  │                  │  Context/Memory   │
│  - System design  │                  │  Agent            │
│  - File structure │                  │  - Project state  │
│  - API contracts  │                  │    compression    │
│  - Tech decisions │                  │  - Working memory │
└───────────────────┘                  │  - Decision log   │
                                       └───────────────────┘
    ┌─────────────────────────────────────────────────────┐
    │                  Worker Layer                        │
    │                                                     │
    │  ┌─────────────┐  ┌─────────────┐  ┌────────────┐  │
    │  │ Frontend    │  │ Backend     │  │ UI/UX      │  │
    │  │ Worker      │  │ Worker      │  │ Worker     │  │
    │  └─────────────┘  └─────────────┘  └────────────┘  │
    │                                                     │
    │  ┌─────────────┐  ┌─────────────────────────────┐  │
    │  │ Thorough    │  │  Research Workers (spawned   │  │
    │  │ Agent       │  │  on demand, report to Lead   │  │
    │  │ (hard tasks)│  │  Researcher)                 │  │
    │  └─────────────┘  └─────────────────────────────┘  │
    └─────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────┐
    │               Quality & Governance Layer             │
    │                                                     │
    │  QA Agent │ Linter Agent │ Security Agent │ Docs    │
    │           │              │                │ Agent   │
    └─────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────┐
    │              Infrastructure Layer                    │
    │                                                     │
    │  DevOps Agent │ Lead Researcher │ Logger Agent      │
    │               │ (Skill Library) │ (async, dev-side) │
    └─────────────────────────────────────────────────────┘
```

---

## 4. Agent Roster & Responsibilities

### 4.1 PM Agent (Project Manager)
**Role:** The top of the hierarchy. Owns project state and all task routing. The PM is the only agent that talks directly to the user. It is designed to be demanding — it does not rubber-stamp user requests or accept low-quality outputs from workers.

**Responsibilities:**
- Conduct a project planning conversation with the user before any code is written, producing a Product Design Document (PDD)
- Maintain canonical project state: planned, in-progress, blocked, done
- Dispatch tasks to the appropriate agents via the message protocol
- Enforce the Definition of Done gate (see Section 6) — no task closes without full sign-off
- Push back on user requests that are underspecified, architecturally unsound, or conflict with existing decisions
- Surface blockers, risks, and trade-offs to the user proactively
- Coordinate with the Architect Agent on all structural decisions before workers are engaged

**Disposition:** Strict, standards-driven, not a yes-machine. Models behavior after a senior engineering manager who cares deeply about product quality and won't let scope creep or shortcuts slide.

---

### 4.2 Architect Agent
**Role:** The system design authority. Sits between the PM and the worker layer. No significant implementation work begins until the Architect has produced or approved a design.

**Responsibilities:**
- Define overall system architecture for new features and projects
- Establish file structure, module boundaries, and naming conventions
- Define API contracts between components before implementation begins
- Make and document technology decisions (framework choices, data models, etc.)
- Review Worker proposals that have architectural implications
- Prevent workers from painting themselves into corners through ad-hoc structural choices

**Output artifact:** Architecture Decision Records (ADRs) stored in the project repository under `/docs/architecture/`

---

### 4.3 Context/Memory Agent
**Role:** The PM's memory assistant. Prevents the context window collapse that kills long-running multi-agent sessions.

**Responsibilities:**
- Maintain a continuously updated compressed summary of: project state, decisions made and their rationale, files touched and why, agent working notes
- Inject relevant context into agent prompts at task start so they have what they need without consuming full conversation history
- Log all significant decisions to a persistent decision journal
- Flag when an agent appears to be working with stale or contradictory context

**Technology starting point:** Evaluate oneContext MCP integration. The interface this agent exposes should be backend-agnostic so the memory store can be swapped (oneContext, Mem0, vector store, etc.) without changing orchestration logic.

**Key interface operations:**
- `store(key, content, tags)` — write a memory
- `retrieve(query, top_k)` — semantic retrieval
- `summarize_session()` — produce a compressed project state snapshot
- `get_decision_log()` — return the structured decision history

---

### 4.4 Worker Agents (Frontend, Backend, UI/UX)
**Role:** The implementation layer. Workers receive well-scoped tasks from the PM (with Architect-approved designs) and produce code.

**Responsibilities:**
- Implement assigned tasks within their domain of specialization
- Follow Architect-defined structure and Linter-defined standards
- Write or update unit tests for their own work
- Request Research Workers when they encounter unknowns
- Report completion back to PM with a summary of what was done and any open concerns
- Workers can be reassigned or terminated by the PM if performance is poor

**Specializations (extensible):**
- Frontend Worker — React/Vue/etc., component architecture, state management
- Backend Worker — APIs, business logic, database interaction
- UI/UX Worker — Design systems, accessibility, visual consistency

---

### 4.5 Thorough Agent
**Role:** A specialized senior worker for hard tasks and debugging. Characterized by doing one thing at a time and verifying after each step.

**Responsibilities:**
- Receive tasks flagged by the PM as high-complexity or debugging scenarios
- Work strictly sequentially: plan one step, execute it, verify it, then proceed
- Produce a step-by-step audit trail of every action taken and its outcome
- Never skip verification to move faster

**Activation trigger:** PM assigns to Thorough Agent when a task has failed 2+ times, involves a critical system component, or is flagged by the user as high-stakes.

---

### 4.6 QA Agent
**Role:** Independent quality verification. Does not write the code it tests.

**Responsibilities:**
- Write and maintain test suites across all levels: unit, integration, end-to-end (Playwright)
- Run regression suites before any task is marked done
- Perform static analysis passes
- Report failures back to the PM with enough detail for the worker to act on
- Participate in Definition of Done sign-off

**Test stack:**
- Unit: language-appropriate (Jest, pytest, etc.)
- Integration: API-level verification
- E2E: Playwright
- Static analysis: language linters, type checkers

---

### 4.7 Linter Agent
**Role:** Standards enforcement. Enforces engineering standards consistently and without negotiation.

**Responsibilities:**
- Read and enforce a project-level lint configuration file and/or an engineering standards/guidelines folder
- Run on every task completion as part of the DoD gate
- Report violations with file, line, and description — not just a pass/fail
- Propose fixes where possible, flag for worker review otherwise
- Update standards documentation when the PM or Architect makes a standards decision

---

### 4.8 Security Agent
**Role:** Security review on all code changes.

**Responsibilities:**
- Review new code for common vulnerability classes (injection, authentication gaps, insecure dependencies, secrets in code, etc.)
- Run dependency audits on package updates
- Participate in Definition of Done sign-off for any task touching auth, data handling, or external interfaces
- Escalate high-severity findings to PM, blocking task closure until resolved

---

### 4.9 Documentation Agent
**Role:** Ensures the codebase and project are always documented.

**Responsibilities:**
- Generate or update inline documentation (docstrings, JSDoc, etc.) for new functions and modules
- Maintain the project README and any user-facing docs
- Update Architecture Decision Records when the Architect makes decisions
- Participate in Definition of Done sign-off — no undocumented public APIs or functions

---

### 4.10 DevOps Agent
**Role:** CI/CD pipeline authorship and infrastructure configuration. Does not have autonomous deployment authority.

**Responsibilities:**
- Generate and maintain CI/CD pipeline configurations (GitHub Actions, Jenkins, etc.)
- Author Dockerfiles, infrastructure-as-code, and environment configs
- Propose pipeline changes when the codebase changes in relevant ways (new services, changed dependencies)
- Trigger pipeline runs via API (with human approval gate for staging/production)
- Set up MCP servers and cloud resource configurations when instructed (e.g., AWS setup)

**Philosophy:** Generate and configure, not autonomously run. LLMs are excellent at writing pipeline configs; they are not yet reliable enough for autonomous production deployments. Human approval gates are required for any staging/production action. This constraint is revisited as the system matures.

---

### 4.11 Lead Researcher & Skill Library
**Role:** Governs the system's accumulated knowledge. Prevents the skill library from becoming stale, contradictory, or bloated.

**Research Worker model:**
- Research Workers are spawned on demand by the PM, workers, or the Lead Researcher
- They investigate a specific question, summarize findings, and produce a skill artifact
- All new skills go through the Lead Researcher before entering the library
- Tools: Firecrawl (web scraping), cloud LLMs for live research, local LLMs for offline analysis

**Lead Researcher responsibilities:**
- Review incoming skills for accuracy, conflicts, and overlap with existing skills
- Maintain a skill registry manifest: what each skill does, when last validated, which library/API version it targets
- Run staleness checks triggered by dependency updates or on a defined schedule
- Deprecate or update skills that no longer reflect current best practices
- Ensure Research Workers produce skills in a consistent, reusable format

**Skill artifact format (draft):**
```
skill_name: string
version: semver
created: date
last_validated: date
targets: [library@version, ...]
summary: string (1-2 sentence description)
content: markdown body with instructions/patterns
conflicts_with: [skill_name, ...]
tags: [...]
```

---

### 4.12 Logger Agent
**Role:** Asynchronous developer-facing observability. Not user-facing.

**Responsibilities:**
- Run asynchronously — never blocks the critical path
- Capture and store structured logs of every agent's output, task assignments, and status changes
- Analyze logs for anomalies: agent drift from instructions, unexpected output formats, tasks stalling, repeated failures
- Produce a post-run "after notes" report for the developer (not the user) with observations and prompt tuning recommendations
- Surface: which agents produced unexpected output, where tasks stalled, which prompts appear to be causing drift

**Output:** A developer-readable log file and per-session diagnostic report written to a `/.myteam/logs/` directory. The user never sees this; the developer (you) uses it to tune agent prompts over time.

---

## 5. Inter-Agent Communication Protocol

### Design Philosophy
Natural language for task content; lightweight structured envelope for routing and state. This avoids the brittleness of pure JSON schemas while preserving the observability needed to track multi-agent workflows.

### Message Envelope
Every inter-agent message is wrapped in a minimal metadata envelope. The content inside is free-form natural language.

```
MESSAGE ENVELOPE
─────────────────────────────
from:        <agent_id>
to:          <agent_id>
task_id:     <uuid>
message_type: [task | result | query | block | sign_off | escalation]
status:      [pending | in_progress | complete | failed | blocked]
timestamp:   ISO 8601
─────────────────────────────
CONTENT (natural language):

[Free-form task description, result summary, question, or escalation note]

─────────────────────────────
ARTIFACTS (optional):
[List of file paths, test results, or structured data relevant to this message]
─────────────────────────────
```

### Message Types
- **task** — PM assigning work to an agent
- **result** — Agent reporting completion back to PM
- **query** — Agent asking another agent (or PM) a question
- **block** — Agent reporting it cannot proceed without more information or a decision
- **sign_off** — Quality/governance agent confirming DoD requirement met
- **escalation** — Agent flagging something the PM needs to see immediately

### Routing Rules
- All task dispatches originate from the PM
- Workers may send queries directly to Research Workers, the Architect, or the Context Agent without going through the PM — but results from those queries flow back to the worker, not to the PM unless the worker escalates
- All sign-offs for DoD go directly to the PM
- The Logger Agent receives copies of all messages asynchronously (pub/sub model)

### On JSON vs. Natural Language
LLMs reason better in natural language than in rigid JSON structures. The envelope metadata (routing fields) is the only structured component — it is minimal by design. The content body is always natural language, which means agents can express nuance, caveats, and partial results without being constrained by schema. Structured data (test results, file lists) goes in the ARTIFACTS section, not the content body.

---

## 6. Definition of Done Mechanism

The Definition of Done (DoD) is a mandatory sign-off gate that the PM enforces before any task can be marked complete. The PM does not check the code itself — it orchestrates the sign-off flow and refuses to close the task until all required sign-offs are received.

### DoD Sign-off Flow

```
Worker marks task "ready for review"
         │
         ▼
PM triggers sign-off flow in parallel:
  ├─ Linter Agent  →  "standards compliant" sign-off or violation list
  ├─ QA Agent      →  "tests pass" sign-off or failure report
  ├─ Docs Agent    →  "documentation complete" sign-off or missing items
  └─ Security Agent (conditional — see below)
         │
         ▼
All sign-offs received?
  YES ──► PM closes task, updates project state, notifies user
  NO  ──► PM returns failed sign-offs to worker with specifics, task stays open
```

### Conditional Sign-offs
Security Agent sign-off is required for any task that touches:
- Authentication or authorization logic
- User data handling or storage
- External API integrations
- Environment variables or secrets

For all other tasks, Security runs a lightweight background pass but does not block closure unless it flags something.

### Sign-off Escalation
If a worker cannot resolve a QA or Linter failure after two attempts, the PM escalates the task to the Thorough Agent. If the Thorough Agent also cannot resolve it, the PM surfaces it to the user with a full summary of what was tried and what failed.

### DoD Configuration
A project-level `/.myteam/dod.yaml` file defines which sign-offs are required and at what threshold. This allows teams (or solo developers) to configure stricter or more lenient gates per project type.

```yaml
# Example dod.yaml
required_signoffs:
  - linter
  - qa
  - documentation
conditional_signoffs:
  - agent: security
    when: [auth, user_data, external_api, secrets]
qa:
  minimum_coverage: 80
  required_levels: [unit, integration]
  e2e_required: true  # for user-facing features
```

---

## 7. Skill Library & Governance

### Structure
The skill library is a version-controlled repository of reusable knowledge artifacts. It lives in `/.myteam/skills/` and is managed by the Lead Researcher.

```
/.myteam/skills/
  registry.yaml          # Master manifest of all skills
  /active/               # Current, validated skills
  /deprecated/           # Old skills kept for reference
  /pending/              # Skills awaiting Lead Researcher review
```

### Lifecycle of a Skill
1. PM or Worker identifies a knowledge gap and spawns a Research Worker
2. Research Worker investigates (Firecrawl, cloud LLM research) and produces a skill artifact in `/pending/`
3. Lead Researcher reviews: checks for accuracy, conflicts with existing skills, appropriate version pinning
4. Lead Researcher approves → skill moves to `/active/` and registry is updated; or requests revisions
5. Lead Researcher runs periodic staleness checks (triggered by dependency updates or schedule)
6. Stale skills are updated or moved to `/deprecated/` with a note on what replaced them

### Conflict Resolution
If a new skill conflicts with an existing one, the Lead Researcher must either update the existing skill or explicitly deprecate it — it cannot approve a conflicting skill without resolving the conflict. The registry tracks `conflicts_with` relationships.

---

## 8. Context & Memory Management

### Problem
Multi-agent systems burn context windows fast. Without active memory management, agents lose track of earlier decisions, repeat work, or contradict prior outputs as sessions extend.

### Solution: Context/Memory Agent
A dedicated agent that maintains the project's working memory and injects relevant context into agent prompts at task start.

### Memory Layers

**Layer 1 — Session Working Memory**
Short-lived. The current session's active task state, recent agent outputs, pending sign-offs. Lost at session end but summarized before close.

**Layer 2 — Project State (Persistent)**
The canonical, always-current summary of: what the project is, what has been built, what decisions have been made and why, what is currently in-progress. Persisted to disk and loaded at the start of every session.

**Layer 3 — Decision Journal (Persistent)**
An append-only log of significant decisions: architectural choices, technology selections, scope decisions, standards changes. Each entry includes the decision, the rationale, and who made it (PM, Architect, or user).

**Layer 4 — Skill Library Reference**
The Lead Researcher's skill registry. The Context Agent knows what skills exist and surfaces relevant ones to agents at task start.

### Technology
Starting point: oneContext MCP integration (evaluate integration quality and feature set). The Context Agent's interface is backend-agnostic — the backing store can be swapped to Mem0, a vector database, or a custom solution without changing orchestration logic. Evaluate and decide before Phase 1 implementation begins.

---

## 9. CI/CD Integration Strategy

### Philosophy: Generate and Configure, Not Autonomously Run

LLMs are excellent at authoring CI/CD configurations — they have seen enormous amounts of real pipeline configs in training and can produce production-quality output. They are not yet reliable enough for autonomous production deployments. The DevOps Agent operates within this boundary.

### What the DevOps Agent Does

**Generates and maintains:**
- CI/CD pipeline configs (GitHub Actions workflows, Jenkinsfiles, etc.)
- Dockerfiles and docker-compose configurations
- Infrastructure-as-code (Terraform, CloudFormation) for standard patterns
- Environment configuration files and secret management setup (not the secrets themselves)
- Cloud resource setup via MCP (AWS, GCP, Azure) when instructed by the PM

**Can trigger autonomously (low risk):**
- Pipeline runs in development/feature environments
- Test suite execution
- Build jobs
- Linting and static analysis pipeline stages

**Requires human approval gate:**
- Any deployment to staging
- Any deployment to production
- Any infrastructure changes that modify or delete existing resources
- Any secret rotation or credential changes

### Progressive Automation
This constraint is explicitly designed to relax over time. As the system matures and trust in DevOps Agent outputs is established through track record, the human approval gate can be narrowed to production-only, then to production deployments above a certain risk threshold. This decision is tracked in the project's ADRs.

### Supported Pipeline Systems (Phase 1 Target)
- GitHub Actions (primary)
- Jenkins (secondary, common in enterprise environments)

---

## 10. Toolchain & Integrations

| Tool/Integration | Purpose | Layer |
|---|---|---|
| Claude Code | Execution environment, tool-use, file system | Foundation |
| Git worktrees | Parallel agent branches without conflicts | Source control |
| MCP servers | External service integrations (cloud, APIs) | Integration |
| LSP servers | Language intelligence (completions, diagnostics) | Development |
| Tmux | Multi-agent session visibility for developer | Observability |
| Playwright | End-to-end testing | QA |
| Firecrawl | Web scraping for Research Workers | Research |
| oneContext (TBD) | Context/memory persistence | Memory |
| Local LLMs | Offline tasks, cost reduction | Model routing |
| Cloud LLMs | Online research, high-complexity reasoning | Model routing |
| IDEs / CLI | User-facing interface (via Claude Code) | Interface |

### Model Routing Strategy (Phase 1 Draft)
- PM, Architect, Thorough Agent → best available cloud model (highest reasoning quality)
- Worker Agents → capable mid-tier model (cost/quality balance)
- Research Workers → cloud model for live research, local model for synthesis and summarization
- Logger, Linter, Documentation → local model where possible (deterministic, low-complexity tasks)

Exact model assignments are a Phase 1 configuration decision, not hardcoded.

---

## 11. Logger & Developer Observability

### Design
Asynchronous — the Logger never blocks any agent's critical path. It subscribes to the inter-agent message bus (pub/sub) and processes messages in the background.

### What Gets Logged
Every inter-agent message (full envelope + content), every task state change, every sign-off event, every DoD gate pass or failure, every agent error or unexpected output.

### Log Storage
`/.myteam/logs/`
- `session_<timestamp>.log` — raw chronological log of all messages
- `session_<timestamp>_diagnostic.md` — post-session developer report

### Post-Session Diagnostic Report
After each session, the Logger produces a structured developer-facing report containing:
- Session summary: tasks completed, failed, escalated
- Agent performance observations: which agents drifted from instructions, produced unexpected formats, or stalled
- Prompt tuning notes: specific observations with suggested prompt adjustments
- DoD failure analysis: which sign-off gates are failing most and why
- Timing analysis: where time was spent, where bottlenecks occurred

This report is for the developer only. It is the primary mechanism for iteratively improving agent prompts and orchestration logic.

---

## 12. Open Questions & Future Decisions

These are items that need more information or real-world testing before they can be finalized.

| # | Question | Status | Notes |
|---|---|---|---|
| 1 | oneContext vs. alternative memory backend | Open | Evaluate oneContext MCP integration quality before committing |
| 2 | Exact model routing assignments | Open | Decide in Phase 1 implementation based on cost/quality testing |
| 3 | Worker agent specialization depth | Open | Start with Frontend/Backend/UI/UX; add more as project complexity demands |
| 4 | Skill library file format finalization | Open | Draft in Section 7; finalize during Phase 1 |
| 5 | DoD configuration defaults | Open | Draft in Section 6; tune based on real project runs |
| 6 | Autonomous DevOps trigger scope | Open | Review and expand after first 3 successful project runs |
| 7 | Lead Researcher staleness check schedule | Open | Define trigger: dependency update event vs. time-based vs. both |
| 8 | Project name | Deferred | Focus on implementation first |

---

## 13. Phased Roadmap

### Phase 1 — Core Orchestration (Claude Code Integration)

**Goal:** PM + Architect + 2 Workers (Frontend, Backend) + QA + Logger running a real project end-to-end.

**Milestones:**
1. Define and implement the inter-agent message protocol
2. Build the PM Agent with project state management and DoD gate
3. Build the Architect Agent with ADR output
4. Build Frontend and Backend Worker Agents
5. Build the QA Agent with Playwright and unit test support
6. Build the Logger Agent (async, developer-facing)
7. Run a real project from planning through a working prototype
8. Iterate on agent prompts based on Logger diagnostic reports

**Not in Phase 1:** Lead Researcher / Skill Library, Security Agent, DevOps Agent, Context/Memory Agent (basic context injection only), full DoD sign-off flow

### Phase 2 — Full Team

**Goal:** All agents operational. Skill library live. Full DoD gate. DevOps generating real pipeline configs.

**Milestones:**
1. Add Security Agent and full DoD sign-off flow
2. Add Documentation Agent
3. Add DevOps Agent with GitHub Actions output
4. Add Context/Memory Agent with chosen backend
5. Add Lead Researcher and Skill Library infrastructure
6. Add Thorough Agent
7. Run 3 full projects with complete team; analyze Logger reports
8. Tune all agent prompts based on real-world performance

### Phase 3 — Standalone Application

**Goal:** Extract MyTeam from Claude Code dependency into a standalone application.

**Trigger:** Phase 2 is running reliably, and specific Claude Code limitations are constraining the system (custom model routing, context management, memory persistence, or CLI experience).

**Milestones (TBD based on Phase 2 learnings):**
1. Define infrastructure requirements based on what Claude Code was providing
2. Build custom CLI or IDE integration
3. Implement native model routing (local + cloud)
4. Migrate memory/skill persistence to native storage
5. Port orchestration layer to standalone runtime

---

*Document status: Working draft. Update after each significant design decision. Major changes should be logged in the Decision Journal once the Context/Memory Agent is operational.*

*Last updated: 2026-03-01*