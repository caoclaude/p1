# MyTeam Project State

**Last updated:** 2026-03-03
**Updated by:** PM Agent (Ralph)

---

## Current Project: MyTeam Phase 2 — Standalone CLI

**Status:** Build and smoke test phase. All implementation tasks (TASK-001 through TASK-010) complete and DoD-cleared. MVP requirements review passed 2026-03-03. Cleared to build and ship.

---

## Product Design Document

### Problem Statement

Software engineers working alone or in small teams lack access to structured, enterprise-grade software development practices. Code reviews, architecture reviews, QA, security audits, and documentation are often skipped not because engineers don't value them — but because executing them is expensive and time-consuming. MyTeam Phase 2 brings a full simulated engineering team into every developer's terminal, orchestrated by AI, available on any project.

### Target User

Software engineers — individual contributors through enterprise teams — who want structured, high-quality software development assistance beyond what a single AI chat session provides. Initially distributed as an open-source CLI tool; intended for broad distribution.

### What Phase 2 Is

A standalone interactive terminal application (`myteam` CLI binary) built in Node.js/TypeScript. Users install it once and run it in any project directory. It launches a persistent REPL session with Ralph (the PM Agent), who orchestrates a team of specialized AI agents to plan, build, review, and document software.

Phase 2 is independent of Claude Code. It does not require Claude Code to be installed. It is its own application.

### Core MVP Features

**1. Interactive REPL Session**
- `myteam` command launches a persistent terminal session
- Conversation-driven interface: user talks to Ralph, Ralph orchestrates the team
- Session persists until the user exits
- Clear, readable terminal output — agent activity is visible but not overwhelming

**2. Project Planning Flow**
- Ralph conducts a structured intake conversation with the user
- Produces a Product Design Document written to `.myteam/state/project.md`
- User approves PDD before any code is written
- Architect Agent reviews structural implications before implementation begins

**3. Agent Orchestration**
- Full agent hierarchy from Phase 1 design: PM, Architect, Workers (Frontend, Backend), QA, Linter, Security, Documentation
- Inter-agent message protocol from Phase 1 CLAUDE.md
- Definition of Done enforcement: no task closes without required sign-offs
- Task state tracked in `.myteam/state/tasks.md`

**4. Multi-Provider AI Support**
- Supported providers at MVP: Anthropic (Claude), OpenAI (GPT), Google (Gemini), local models via Ollama
- Each agent can be configured to use a specific provider and model
- Provider credentials supplied via environment variables or a local config file (never committed to repo)
- Partial implementation acceptable: all four providers stubbed, at least Anthropic and OpenAI fully functional at MVP ship

**5. Project State Management**
- State stored in `.myteam/` directory inside the user's project repo (same pattern as Phase 1)
- Three core state files: `project.md`, `decisions.md`, `tasks.md`
- State files are human-readable markdown — users can read and understand them without tooling

**6. New Project Initialization**
- MVP scope: user starts from scratch, describes a new project
- Ralph conducts intake, writes PDD, dispatches to Architect, then to workers
- "Add feature to existing codebase" is explicitly post-MVP

### Out of Scope for MVP

- Building features into existing codebases (post-MVP)
- Web UI or GUI of any kind
- Cloud-hosted state (state is always local, in the project repo)
- Autonomous deployment to staging or production (DevOps Agent generates configs only)
- Plugin or extension system
- Team collaboration features (multi-user, shared sessions)
- Fine-tuned or custom models

### Technical Constraints

- **Language/Runtime:** Node.js with TypeScript (strict mode)
- **Distribution:** npm package (`npx myteam` or global install via `npm install -g myteam`)
- **State:** `.myteam/` directory in project root, markdown files, committed to repo
- **Secrets:** Provider API keys via environment variables only — never written to disk in the project directory
- **Testing:** Unit tests required for all core modules; integration tests for the REPL loop and agent dispatch
- **Minimum Node version:** 20 LTS

### Definition of Success (MVP)

1. A developer can install `myteam`, run it in an empty directory, describe a project, and receive a working codebase produced by the agent team
2. All four providers are configurable; Anthropic and OpenAI work end-to-end
3. The DoD enforcement loop runs without PM intervention — sign-offs are collected, failures are returned to workers, escalation path works
4. State files in `.myteam/` accurately reflect project history at all times
5. The application does not crash or produce corrupted state on unexpected input

### Architecture Unknowns (For Architect Agent)

The following questions must be resolved by the Architect before implementation begins:

1. How are long-running agent tasks managed in a single Node.js process? (async model, worker threads, or subprocess per agent?)
2. What is the terminal rendering strategy? (raw readline, a TUI library like Ink or Blessed, or something else?)
3. How is the multi-provider abstraction structured? (single SDK wrapper, adapter pattern, LangChain-style abstraction, or custom?)
4. How is agent context managed across a long session? (context window limits, summarization strategy, handoff format?)

---

## Team Status

| Agent | Status |
|---|---|
| PM Agent | Active |
| Architect Agent | Ready |
| Frontend Worker | Ready |
| Backend Worker | Ready |
| QA Agent | Ready |
| Linter Agent | Ready |
| Security Agent | Ready |
| Documentation Agent | Ready |
| DevOps Agent | Ready |
| Lead Researcher | Ready |
| Thorough Agent | On standby |

---

## Notes

PDD approved 2026-03-02. All implementation tasks completed and DoD-cleared 2026-03-02.

MVP requirements review conducted 2026-03-03. Findings:
- Interactive REPL, provider support, state infrastructure, binary entry point, first-run initialization, crash resistance: fully met.
- Project planning flow and DoD enforcement: LLM-driven, not code-enforced. Accepted as intentional design per decision logged 2026-03-03.
- 301 tests passing. All core modules at or above 80% line coverage. Ink UI components covered by smoke tests.

Build cleared 2026-03-03. Next phase: compile TypeScript, run full test suite, smoke test the binary end-to-end.
