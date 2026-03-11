# MyTeam Task Queue

**Last updated:** 2026-03-03

---

## Active Tasks

## [TASK-011] Build and end-to-end smoke test — compile TypeScript, run full test suite, verify binary
**Status:** planned
**Assigned to:** TBD
**DoD sign-offs:** N/A (build verification task, not implementation)
**Description:** Compile the TypeScript source to JavaScript, run the full Vitest test suite, verify the `myteam` binary boots successfully and renders the Ink UI without errors. Confirm all 301 tests pass against the compiled output.
**Success criteria:** `npm run build` exits 0. `npm test` exits 0 with 301 passing. `npx myteam --help` (or equivalent dry-run) confirms the binary is callable. No TypeScript errors, no test regressions.
**Blockers:** None. All implementation tasks complete.
**Notes:** Unblocked 2026-03-03 following MVP requirements review sign-off.

---

## [TASK-004] Implement foundational modules — src/types/, src/config/, src/state/, src/queue/
**Status:** done
**Assigned to:** Backend Worker
**DoD sign-offs:** linter: ✅ | qa: ✅ | docs: ✅
**Description:** Implement the four foundational modules that all other modules depend on.
**Success criteria:** All files exist, tsc passes, ≥80% coverage, all public API documented.
**Blockers:** None
**Notes:** Completed and DoD-cleared 2026-03-02. Linter failed on first pass (TODO comment in agent.ts, ESLint v9 config incompatibility) — fixed on attempt 1, cleared on re-run. QA: 76 tests, 0 failures, coverage: config 97% / state 90% / queue 100%. Docs: all public API documented including non-obvious appendDecision() prepend behaviour. eslint.config.js added (ESLint v9 flat config). .eslintrc.json left in place (harmless).

---

## [TASK-005] Implement src/providers/ — ProviderRegistry and Vercel AI SDK integration
**Status:** done
**Assigned to:** Backend Worker
**DoD sign-offs:** linter: ✅ | qa: ✅ | docs: ✅ | security: ✅
**Description:** Implement ProviderRegistry: reads AppConfig, injects provider credentials from environment variables, returns LanguageModel instances via Vercel AI SDK. Anthropic and OpenAI fully implemented; Google and Ollama stubbed.
**Success criteria:** ProviderRegistry instantiates cleanly from config, getModel() returns correctly typed LanguageModel for Anthropic and OpenAI, credentials from env vars only.
**Blockers:** None
**Notes:** Completed and DoD-cleared 2026-03-02. Linter failed attempt 1 (line 178 printWidth, 3 JSDoc tags) — fixed on attempt 1, cleared on re-run. QA: 16 tests, 100% coverage. Docs: all @param, @returns, @throws present including security-sensitive credential behaviour. Security: zero critical/high/medium/low findings — credentials flow from process.env → SDK factory, never cached or logged, stubs throw immediately, test keys are fake.

---

## [TASK-006] Implement src/tools/ — shared AI SDK tool definitions
**Status:** done
**Assigned to:** Backend Worker
**DoD sign-offs:** linter: ✅ | qa: ✅ | docs: ✅
**Description:** Implement the shared tool objects passed to generateText(): filesystem tools, executeCommandTool, and state-tools delegating to StateWriter.
**Success criteria:** All tools valid AI SDK objects, projectRoot scope enforced, destructive commands rejected, ≥80% coverage, all exports documented.
**Blockers:** None
**Notes:** Completed and DoD-cleared 2026-03-02. Linter: pass (path escape prevention and destructive command rejection both verified). QA: 29 new tests (filesystem 13, shell 9, state-tools 7), 121 total passing, 100% line coverage on src/tools/. Docs: all factory functions, tool descriptions, and path security contract documented. Clean sweep — zero failures across all three sign-offs.

---

## [TASK-007] Implement src/context/ — session windows, summarizer, TaskBrief builder
**Status:** done
**Assigned to:** Backend Worker
**DoD sign-offs:** linter: ✅ | qa: ✅ | docs: ✅
**Description:** Implement the four context management classes from ADR-0001 Decision 4.
**Success criteria:** PmSession triggers at turn 40, AgentWindow at turn 20, Summarizer uses generateText(), TaskBriefBuilder constructs valid TaskBrief. ≥80% coverage, all public API documented.
**Blockers:** None
**Notes:** Completed and DoD-cleared 2026-03-02. Clean sweep — all three sign-offs passed first attempt. QA: 68 new tests, 257 total passing, 100% coverage across all four context files. Linter: zero violations, all dependency boundaries respected, SUMMARY_PREFIX intra-module reuse confirmed allowed. Docs: all 11 exported items documented including overflow trigger behaviour, synchronous vs async distinction, and maxDecisions default value.

---

## [TASK-008] Implement src/agents/base/ — agentic loop runner and TaskResult extraction
**Status:** done
**Assigned to:** Backend Worker
**DoD sign-offs:** linter: ✅ | qa: ✅ | docs: ✅
**Description:** Implement the base agentic loop runner used by all non-PM agents: runAgent(options) drives generateText() Phase 1 (tool-calling loop, up to 20 steps via AgentWindow), then generateObject() Phase 2 (TaskResult extraction via taskResultSchema Zod schema). The taskResultSchema Zod schema lives here; TaskResult type is re-exported from src/types/agent.ts via z.infer<>. Implement AgentRunOptions and AgentContext types.
**Success criteria:** runAgent() correctly loops through tool calls until model stops or maxSteps reached. Phase 2 generateObject() call uses full Phase 1 message history + extraction prompt. taskResultSchema passes Zod validation for all valid TaskResult shapes. Unit tests mock LanguageModel responses and verify loop termination, tool execution, and result extraction. JSDoc on all exports.
**Blockers:** None.
**Notes:** Completed and DoD-cleared 2026-03-02. Linter failed attempt 1 (5 line-length violations: runner.ts lines 74/95/96/97, index.ts line 10) — fixed on attempt 1, cleared on re-run. QA: 29 new tests for runner.ts, 218 total passing, 100% line coverage on runner.ts (PM-mandated). Docs: all public exports documented including two-phase behavior, timeout-via-Promise.race guarantee, "never throws" contract, and TaskResult re-export rationale. src/types/agent.ts updated to re-export TaskResult from runner.ts (Zod schema is single source of truth).

---

## [TASK-009] Implement src/agents/pm/ and all non-PM agent modules
**Status:** done
**Assigned to:** Backend Worker
**DoD sign-offs:** linter: ✅ | qa: ✅ | docs: ✅
**Description:** Implement all agent modules per ADR-0002 Section 3 and ADR-0003 prompt conventions: PM agent (PmAgent class, DodOrchestrator, prompts.ts), and all non-PM agents (architect, backend-worker, frontend-worker, qa, linter, security, documentation, thorough, logger). Each non-PM agent exports run(brief, deps): Promise<TaskResult>. Each prompts.ts follows the ADR-0003 template exactly: 7 mandatory sections, PROMPT_VERSION export, buildSystemPrompt() factory function.
**Success criteria:** All agent modules compile cleanly. Each prompts.ts has PROMPT_VERSION, buildSystemPrompt(), and all 7 mandatory sections (9 for PM). DodOrchestrator fires linter + qa + docs in parallel via AgentTaskQueue. LoggerAgent subscribes to queue lifecycle events. PM unit tests verify dispatch routing and DoD gate enforcement. JSDoc on all public exports.
**Blockers:** None.
**Notes:** Completed and DoD-cleared 2026-03-02. 45 new files, 54 new tests (272 total passing). Linter failed attempt 1 (6 agent files missing JSDoc on AgentDeps/run(); Logger prompts.ts missing 3 mandatory sections + wrong Input Format header) — all fixed on attempt 1, cleared on re-run. QA: pass first attempt — DodOrchestrator 100% coverage (PM-mandated), pm-agent.ts 82.1% (exceeds 80% floor), all 7 DoD scenarios covered. Docs: pass after JSDoc fix. AgentRegistry uses dynamic imports. PM uses generateText() directly (not base runner). Logger subscribes to queue events, not TaskBriefs.

---

## [TASK-010] Implement src/repl/, src/ui/, and src/cli.ts — REPL session, Ink UI, entry point
**Status:** done
**Assigned to:** Frontend Worker
**DoD sign-offs:** linter: ✅ | qa: ✅ | docs: ✅
**Description:** Implement the top layer: ReplSession (wires PM to UI via ReplSessionInterface), Ink UI components and hooks, App.tsx root component, and cli.ts entry point with the 11-step boot sequence from ADR-0002 Section 5. Implement graceful SIGINT/SIGTERM handling.
**Success criteria:** myteam binary boots, renders UI, accepts user input, routes to PM. AgentStatusPanel updates in-place when agents start/complete via useAgentQueue hook. Integration test covers 11-step boot sequence with mocked deps. All Ink components have smoke tests.
**Blockers:** None (TASK-009 done).
**Notes:** Completed and DoD-cleared 2026-03-02. 20 new files, 29 new tests (301 total passing). Linter: pass first attempt. QA: pass first attempt — all 8 ReplSession scenarios, all 5 hook scenarios, 5 component smoke tests, 11-step boot integration test all green. Docs: failed first attempt (JSDoc missing useEffect cleanup note in useAgentQueue, SIGINT/SIGTERM note in App.tsx) — PM applied two-line JSDoc additions directly and cleared on re-run. vitest.config.ts updated to include .tsx smoke tests. cli.ts exports boot() for testability. Ink components follow ADR-0002 Rule 12 dependency boundaries strictly.

---

## [TASK-003] Architecture Decision Record — Agent Prompt Structure Conventions
**Status:** done
**Assigned to:** Architect Agent
**DoD sign-offs:** linter: N/A | qa: N/A | docs: N/A
**Description:** Produce ADR-0003 defining the structural conventions that all agent system prompts must follow.
**Success criteria:** ADR written to `docs/architecture/ADR-0003-agent-prompt-structure-conventions.md`. Every mandatory prompt section defined. PM reviews and approves.
**Blockers:** None
**Notes:** Completed 2026-03-02. ADR written to `/Users/cameron/code teams/docs/architecture/ADR-0003-agent-prompt-structure-conventions.md`. PM approved 2026-03-02.

---

## [TASK-002] Architecture Decision Record — Project Directory Structure and Module Boundaries
**Status:** done
**Assigned to:** Architect Agent
**DoD sign-offs:** linter: N/A | qa: N/A | docs: N/A
**Description:** Produce ADR-0002 defining the full source tree layout and module boundaries for the MyTeam Phase 2 TypeScript CLI.
**Success criteria:** ADR written to `docs/architecture/ADR-0002-project-structure-and-module-boundaries.md`. All top-level modules defined with single-sentence responsibility statements. PM reviews and approves.
**Blockers:** None
**Notes:** Completed 2026-03-02. PM approved 2026-03-02.

---

## [TASK-001] Architecture Decision Record — Core Infrastructure
**Status:** done
**Assigned to:** Architect Agent
**DoD sign-offs:** linter: N/A | qa: N/A | docs: N/A
**Description:** Produce an Architecture Decision Record (ADR) covering the four core infrastructure unknowns identified in the PDD before any implementation work begins.
**Success criteria:** ADR written to `docs/architecture/ADR-0001-core-infrastructure.md` covering all four decisions. PM reviews and approves.
**Blockers:** None
**Notes:** Completed 2026-03-02. PM approved 2026-03-02.

---

## Completed Tasks

_None yet._

---

## Task Format Reference

```
## [TASK-ID] Task Title
**Status:** planned | in_progress | blocked | done
**Assigned to:** <agent>
**DoD sign-offs:** linter: ⬜ | qa: ⬜ | docs: ⬜ | security: ⬜ (if applicable)
**Description:** What needs to be done
**Success criteria:** What done looks like
**Blockers:** (if any)
**Notes:** (updates, partial results, attempts)
```
