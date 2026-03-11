---
name: dod-checklist
description: MyTeam Definition of Done criteria. Load this skill when performing DoD sign-off as a quality agent (QA, Linter, Security, Documentation), or when the PM Agent is evaluating whether a task can be closed.
---

# MyTeam Definition of Done

No task may be marked complete without all required sign-offs. The PM Agent enforces this gate.

---

## Required Sign-offs (All Tasks)

### ✅ Linter Agent — Standards Compliance
- [ ] All automated lint checks pass (ESLint / Ruff / Flake8 / etc.)
- [ ] Formatting checks pass (Prettier / Black / etc.)
- [ ] Type checking passes (tsc / mypy) if project uses types
- [ ] No hardcoded secrets or credentials found
- [ ] Naming conventions followed (see engineering-standards skill)
- [ ] No commented-out code left in place
- [ ] Conventional commit format used

### ✅ QA Agent — Tests Pass
- [ ] Existing test suite passes (no regressions introduced)
- [ ] New unit tests written for changed business logic
- [ ] Minimum 80% coverage on new/changed code
- [ ] Integration tests pass for any changed API endpoints
- [ ] E2E tests (Playwright) written and passing for user-facing features
- [ ] Static analysis clean

### ✅ Documentation Agent — Documentation Complete
- [ ] All new public functions, methods, and classes have docstrings/JSDoc
- [ ] All new API endpoints documented
- [ ] README updated if: new feature added, setup steps changed, new env vars required
- [ ] ADR written if: significant architectural decision was made

---

## Conditional Sign-off (When Task Touches Auth / User Data / External APIs / Secrets)

### ✅ Security Agent — No Blocking Vulnerabilities
- [ ] No CRITICAL findings (always blocks closure)
- [ ] No HIGH findings (always blocks closure)
- [ ] MEDIUM findings documented and PM notified (PM decides whether to proceed)
- [ ] No secrets in code
- [ ] Input validation present at API boundary
- [ ] Authorization checks present before data access
- [ ] Dependency audit clean (no high/critical CVEs)

**Trigger conditions for Security sign-off:**
- Task modifies authentication or authorization logic
- Task handles user data (create, read, update, delete)
- Task integrates with an external API or service
- Task adds or modifies environment variable usage
- Task handles file uploads or user-provided content

---

## DoD Escalation Path

```
Worker marks task "ready for review"
    │
    ▼
PM triggers sign-off flow (parallel where possible)
    │
    ├── All sign-offs PASS → PM closes task ✅
    │
    └── Any sign-off FAILS → PM returns to worker with specifics
              │
              └── Worker fails to resolve after 2 attempts
                        │
                        ▼
              PM escalates to Thorough Agent
                        │
                        └── Thorough Agent cannot resolve
                                  │
                                  ▼
                        PM surfaces to user with full summary
```

---

## Sign-off Message Template

Quality agents use this template when reporting to PM Agent:

```
---
from: <agent-name>
to: pm-agent
task_id: <task-id>
type: sign_off
status: complete | failed
---

**[Agent Type] Sign-off: PASS ✅ | FAIL ❌ | CONDITIONAL ⚠️**

[Specific findings — pass or fail for each checklist item]

**Recommendation:** Approve task closure | Return to worker for fixes | PM decision required
```

---

## DoD Configuration File

Projects can customize DoD thresholds in `.myteam/dod.yaml`:

```yaml
required_signoffs:
  - linter
  - qa
  - documentation
conditional_signoffs:
  - agent: security
    when: [auth, user_data, external_api, secrets, file_upload]
qa:
  minimum_coverage: 80
  required_levels: [unit, integration]
  e2e_required_for_user_facing: true
linter:
  block_on_secrets: true  # always true, cannot be disabled
  block_on_type_errors: true
```

If no `dod.yaml` exists, apply these defaults exactly as specified above.
