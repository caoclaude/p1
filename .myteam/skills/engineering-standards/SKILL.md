---
name: engineering-standards
description: MyTeam engineering standards and coding conventions. Load this skill when writing, reviewing, or linting any code in a MyTeam-orchestrated project. Covers naming conventions, file structure, testing requirements, commit format, documentation standards, and security defaults.
---

# MyTeam Engineering Standards

These standards apply to all code produced by MyTeam agents. No exceptions without explicit PM approval and a decision log entry.

---

## Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Files (JS/TS) | kebab-case | `user-profile.ts`, `auth-service.ts` |
| Files (Python) | snake_case | `user_profile.py`, `auth_service.py` |
| Classes | PascalCase | `UserProfile`, `AuthService` |
| Functions/methods | camelCase (JS/TS) / snake_case (Python) | `getUserById` / `get_user_by_id` |
| Variables | camelCase (JS/TS) / snake_case (Python) | `currentUser` / `current_user` |
| Constants | SCREAMING_SNAKE_CASE | `MAX_RETRY_COUNT`, `API_BASE_URL` |
| React components | PascalCase | `UserCard`, `NavigationMenu` |
| CSS classes | kebab-case | `user-card`, `nav-menu` |
| Database tables | snake_case, plural | `user_profiles`, `auth_tokens` |
| Database columns | snake_case | `created_at`, `user_id` |

---

## File Structure Principles

- One class or component per file (with exceptions for small, tightly related helpers)
- Group by feature, not by type. Prefer `features/auth/` over `controllers/`, `models/`, `views/` at the top level
- Test files co-located with source or in a parallel `tests/` directory — be consistent across the project
- No deeply nested directories (max 4 levels)

---

## Testing Requirements

- **New code ships with tests. No exceptions.**
- Minimum 80% coverage on new code
- Unit tests: cover business logic, edge cases, and error paths
- Integration tests: cover API endpoints through the full request/response cycle
- E2E tests (Playwright): required for all user-facing features
- Tests must be deterministic — no random data without seeded generators, no time-dependent assertions without mocked clocks

**Test naming:** Descriptive and behavioral.
```
✅ it('returns 401 when the auth token has expired')
❌ it('handles token error')
```

---

## Documentation Requirements

- **Every public function, class, method, and API endpoint must have a docstring or JSDoc.**
- The docstring must include: what it does, parameters, return value, and exceptions/errors
- README must be updated when features are added, setup steps change, or new environment variables are required
- Architecture Decision Records (ADRs) required for significant structural decisions

See the `adr-format` skill for ADR format.

---

## Commit Format (Conventional Commits)

```
<type>(<optional scope>): <description>

[optional body]

[optional footer: BREAKING CHANGE, Closes #issue]
```

Types: `feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `perf`, `ci`, `build`

Examples:
```
feat(auth): add JWT refresh token rotation
fix(api): return 404 instead of 500 for missing user
chore: update dependencies to latest patch versions
test(payment): add integration tests for failed payment paths
```

- Present tense, imperative mood: "add" not "added" or "adds"
- Max 72 characters in the description line
- One concern per commit

---

## Security Defaults

These are not optional. Apply them by default to every piece of code.

- **Secrets:** Environment variables only. Never in code, never in comments, never in logs.
- **Input validation:** Validate and sanitize at the API boundary before business logic or database
- **Parameterized queries:** Always. Never interpolate user input into SQL.
- **Minimum data exposure:** API responses contain only what the client needs. No internal IDs or implementation details.
- **Error responses:** Generic messages to clients. Full details to server logs only.
- **Auth checks:** Perform before any data access. Both authentication (is this a real user?) and authorization (can this user do this?).
- **HTTPS:** Always in production. No HTTP-only endpoints.

---

## Code Quality Rules

- **No commented-out code.** If it's not needed, delete it. Git has history.
- **No TODO comments in shipped code.** TODOs become tasks in the PM's queue.
- **No magic numbers.** Name your constants.
- **Functions do one thing.** If you can't describe a function's purpose in one sentence without "and", split it.
- **Error handling is explicit.** No silent catches. If you catch an error, either handle it meaningfully or rethrow it.
- **No dead code.** Unused functions, imports, and variables are removed.

---

## Dependency Management

- New dependencies require PM Agent approval before installation
- Prefer established, well-maintained packages over obscure ones
- Pin exact versions in production dependencies; allow ranges in dev dependencies
- Run `npm audit` / `pip-audit` before any release — no high/critical vulnerabilities ship
