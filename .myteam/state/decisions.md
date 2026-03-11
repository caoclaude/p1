# MyTeam Decision Journal

This is an append-only log. Add new decisions at the top. Never delete or modify existing entries.

---

## 2026-03-03 — Phase 2 Live Testing: PM Model Downgrade (Opus → Sonnet)

**Decision:** During live testing of the Phase 2 binary against the Snip URL shortener project, the PM agent was downgraded from `claude-opus-4-6` to `claude-sonnet-4-6` in `.myteam/config.yaml`. Queue `maxConcurrency` was also reduced from 6 to 3.

**Rationale:** Anthropic API Tier 1 limits are 30k input tokens/minute for Opus. Multi-agent sessions with 6 concurrent workers saturated this limit. Sonnet's 80k/min limit is sufficient for concurrent use. This is a user-managed workaround until the API account is upgraded to Tier 2+.

**Post-MVP path:** Add adaptive rate limiting and automatic model fallback in `ProviderRegistry`. See `docs/POST_MVP_BACKLOG.md` items 2.2 and 2.3.

**Decided by:** Developer (2026-03-03), during live testing session

---

## 2026-03-03 — Phase 2 Live Testing: Tool Ordering Fix (createTask + updateTaskStatus upsert)

**Decision:** Added `createTaskTool` to `PmAgent`'s tool set and made `updateTaskStatusTool` an upsert (auto-creates a placeholder if task not found) as a safety net.

**Rationale:** During live testing, Ralph called `updateTaskStatus` on task IDs that had never been created, crashing with "Task not found." Root cause: Ralph's natural behavior is to think of task management as one atomic operation, not two sequential calls. Two fixes were applied: (1) expose a dedicated `createTask` tool so Ralph has an explicit primitive; (2) make `updateTaskStatus` tolerate missing tasks gracefully rather than throwing. The upsert is a safety net, not the intended flow.

**Post-MVP path:** Strengthen Ralph's system prompt with explicit tool ordering instructions ("always call createTask before updateTaskStatus for new tasks"). See `docs/POST_MVP_BACKLOG.md` item 1.2.

**Decided by:** Developer (2026-03-03), during live testing session

---

## 2026-03-03 — Phase 2 Live Testing: maxSteps Fix (1 → 20)

**Decision:** `generateText()` in `PmAgent.handleUserMessage()` was updated from the default `maxSteps: 1` to `maxSteps: 20`.

**Rationale:** With `maxSteps: 1`, Ralph could dispatch one agent but never see the result — the `generateText()` call returned after the first tool call without waiting for subsequent reasoning steps. This caused silent failures where Ralph appeared to finish but had not processed agent results or dispatched follow-on work. Setting `maxSteps: 20` allows the full agentic loop: dispatch → wait → receive result → reason → dispatch next → etc.

**Decided by:** Developer (2026-03-03), during live testing session

---

## 2026-03-03 — Phase 2 Live Testing: /exit Guaranteed Kill

**Decision:** The `/exit` command now calls Ink's `exit()` AND schedules `process.exit(0)` after 500ms as a guaranteed kill.

**Rationale:** Ink's `exit()` requests a clean shutdown but open Node.js handles (EventEmitter subscriptions on `AgentTaskQueue`, in-flight `appendFile` promises) kept the process alive indefinitely. The 500ms forced exit ensures the CLI always terminates. Inflight tasks are abandoned.

**Post-MVP path:** Implement `AgentTaskQueue.drain()` for graceful shutdown. See `docs/POST_MVP_BACKLOG.md` item 1.3.

**Decided by:** Developer (2026-03-03), during live testing session

---

## 2026-03-03 — DoD Enforcement Strategy — LLM-Driven vs Code-Guaranteed

**Decision:** DoD enforcement in MyTeam Phase 2 MVP is LLM-driven, not code-guaranteed. `DodOrchestrator.runSignoffs()` exists as correct infrastructure but is not called automatically from `PmAgent.handleUserMessage()`. The PM's system prompt instructs Ralph to dispatch sign-off agents (linter, qa, docs, and conditionally security) after every implementation task. Enforcement is a behavioral property of the LLM, not a structural guarantee of the code.

**Rationale:** The MVP requirements review identified this as the most significant gap between the PDD's "DoD enforcement loop runs without PM intervention" language and the actual implementation. Two resolution paths were considered:

- Option A (code-guaranteed): Wire `runSignoffs()` into `handleUserMessage()` automatically after any implementation agent dispatch. This would require the PM to classify task roles as "implementation" vs "sign-off" in code, adding complexity and coupling to `PmAgent`.
- Option B (LLM-driven): Accept the current design. The system prompt enforcement is real and will work with a capable LLM. DoD compliance is a first-class instruction in the PM's prompt, not an afterthought.

Option B was chosen for the following reasons: (1) The PM Agent is configured to use the best available model — users will be prompted to select the highest-quality model for this role; (2) LLM reliability and instruction-following will continue to improve; (3) The Phase 2 system is inherently LLM-dependent at every layer — adding a narrow code gate for DoD while leaving intake, PDD approval, and Architect routing as prompt-driven is architecturally inconsistent; (4) Post-MVP hardening can wire `runSignoffs()` directly once the behavioral patterns are better understood from real usage.

This is an intentional design decision. It is not a known deficiency or a deferred bug — it is the correct trade-off for an MVP that ships on a known timeline.

**Post-MVP path:** When sufficient session data exists to validate Ralph's DoD dispatch behavior, `runSignoffs()` should be called automatically in `PmAgent.handleUserMessage()` after implementation task results are returned. At that point, the system prompt instructions for DoD become a belt-and-suspenders confirmation rather than the primary enforcement mechanism.

**Decided by:** Developer (2026-03-03), logged by PM Agent

---

## 2026-03-02 — Agent Prompt Structure Conventions (ADR-0003)

**Decision:** Structural conventions for all agent system prompts. Full details in `docs/architecture/ADR-0003-agent-prompt-structure-conventions.md`.

Summary of key decisions:
- 7 mandatory sections in every non-PM agent prompt, fixed order: Role Definition, Responsibilities (with "NOT responsible for" list), Constraints and Guardrails, Input Format (TaskBrief reading), Tool Usage Instructions, Output Format Instructions, Escalation and Block Conditions
- PM prompt has 9 distinct sections: adds Persona/Communication Style, Agent Dispatch Protocol, DoD Enforcement, State Management Protocol, User Pushback Protocol; omits TaskBrief/TaskResult/Escalation sections
- Output format: two-phase model — Phase 1 `generateText()` for unconstrained reasoning and tool calling; Phase 2 `generateObject()` with Zod schema for `TaskResult` extraction. No JSON-in-text parsing ever
- `taskResultSchema` Zod schema in `src/agents/base/runner.ts` is the single source of truth for `TaskResult`; `src/types/agent.ts` re-exports via `z.infer<>` (one intentional exception to layer dependency rules)
- `prompts.ts` export contract: `PROMPT_VERSION` (semver string const) + `buildSystemPrompt(config?)` function — nothing else public
- PM `buildSystemPrompt` requires `PmPromptConfig` (agent roster, current date); all other agents take no arguments
- Prompt versioning: semver-lite, manually incremented — MAJOR for structural/behavior changes, MINOR for new constraints, PATCH for wording fixes; version comment block required at top of every file
- Tool scope per agent defined in a table; enforced at call site in each agent's `run()` function
- System prompt budget target: 2,000 tokens; Linter Agent DoD must check token count and `PROMPT_VERSION` increment whenever `prompts.ts` appears in `filesModified`
- Minimal valid `prompts.ts` template provided in ADR for workers to copy

**Decided by:** Architect Agent

---

## 2026-03-02 — Phase 2 Project Structure and Module Boundaries (ADR-0002)

**Decision:** Full source tree layout and module boundary rules for the Phase 2 CLI. Full details in `docs/architecture/ADR-0002-project-structure-and-module-boundaries.md`.

Summary of key decisions:
- Layer-based directory structure (not feature-based): `types/`, `config/`, `state/`, `queue/`, `providers/`, `context/`, `tools/`, `agents/`, `repl/`, `ui/`, `cli.ts`
- `src/types/` is the innermost layer — no imports from within `src/`; all other modules may import from it
- Strict dependency direction enforced via 13 explicit rules and `eslint-plugin-import`: UI imports only from `types/` and `queue/`; agents do not import other agents or UI; `cli.ts` is the sole composition root
- `AgentRegistry` is a dependency-injected interface — PM agent does not directly import concrete agent modules; wiring happens in `cli.ts`
- `src/repl/session.ts` is the wiring layer between PM and UI; PM has no knowledge of the REPL or UI
- All non-PM agents follow identical structure: `run(brief, deps): Promise<TaskResult>`, `prompts.ts`, `index.ts`
- Adding a new agent requires one new directory + registration in `cli.ts` only — no changes to other modules
- Test framework: Vitest (native ESM + TypeScript, Jest-compatible API). Tests in separate `tests/` tree.
- Coverage floor: 80% line coverage on all core modules; UI components require smoke tests only

**Decided by:** Architect Agent

---

## 2026-03-02 — Phase 2 Core Infrastructure (ADR-0001)

**Decision:** Four foundational architecture decisions for MyTeam Phase 2 CLI. Full details in `docs/architecture/ADR-0001-core-infrastructure.md`.

1. **Async model:** Single-threaded async/await with `Promise.all` and a custom in-process `AgentTaskQueue` for concurrency limiting, task lifecycle tracking, and retry. No worker threads or child processes — agent tasks are I/O-bound.

2. **Terminal rendering:** Ink v5 (React-based TUI library). Enables in-place terminal updates for agent status indicators. `readline` rejected for lacking update capability; Blessed rejected as unmaintained.

3. **Multi-provider abstraction:** Vercel AI SDK (`ai` package) as the unified transport layer, wrapped by a custom `ProviderRegistry` class that handles agent-to-model routing via `.myteam/config.yaml`. LangChain rejected for imposing conflicting orchestration abstractions. Direct SDK usage rejected for requiring per-provider branches in agent code.

4. **Context management:** Four-layer strategy: (a) PM session bounded at 40 turns with summarization on overflow; (b) structured `TaskBrief` / `TaskResult` handoffs between PM and agents — no raw history propagation; (c) `.myteam/state/` markdown files as durable cross-session state; (d) intra-agent windows bounded at 20 turns. Vector store / semantic retrieval deferred to post-MVP.

**Decided by:** Architect Agent

---

## 2026-03-01 — Initial Architecture

**Decision:** Build MyTeam as an integration with Claude Code (Phase 1) rather than a standalone application.

**Rationale:** The hardest problems are in the orchestration logic, not infrastructure. Claude Code provides a working shell, tool-use, MCP integration, and file system access. Validating orchestration on real projects before building standalone infrastructure is more efficient and produces a better-understood system.

**Decided by:** Developer + Claude (design session)

---

## 2026-03-01 — CI/CD Strategy

**Decision:** DevOps Agent generates and configures pipelines; does not autonomously deploy to staging or production. Human approval gates required for staging/production actions.

**Rationale:** LLMs are excellent at writing pipeline configs but not yet reliable enough for autonomous production deployments. This constraint is designed to relax as the system matures and trust is established.

**Decided by:** Developer + Claude (design session)

---

## 2026-03-01 — Inter-Agent Communication

**Decision:** Hybrid communication protocol — natural language content body with lightweight structured envelope for routing. No pure JSON task descriptions.

**Rationale:** LLMs reason better in natural language. Rigid JSON schemas make agent communication brittle. The envelope handles routing/observability; the content body handles intent.

**Decided by:** Developer + Claude (design session)

---