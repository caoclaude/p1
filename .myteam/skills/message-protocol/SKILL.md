---
name: message-protocol
description: MyTeam inter-agent communication protocol. Load this skill whenever an agent needs to send or receive messages to/from other agents. Defines the envelope format, message types, routing rules, and examples.
---

# MyTeam Inter-Agent Message Protocol

All inter-agent communication follows this protocol. Natural language in the content body. Lightweight structured metadata in the envelope header. Never pure JSON for task content — agents reason better in natural language.

---

## Envelope Format

```
---
from: <agent_name>
to: <agent_name>
task_id: <short descriptor or uuid>
type: task | result | query | block | sign_off | escalation
status: pending | in_progress | complete | failed | blocked
timestamp: <ISO 8601>
---

[Free-form natural language: task description, result summary, question, or escalation note]

ARTIFACTS (if any):
- path/to/file.ts
- test results summary
- any structured data relevant to this message
```

---

## Message Types

| Type | Sent by | Sent to | Meaning |
|---|---|---|---|
| `task` | PM Agent | Any worker or quality agent | Assigning work |
| `result` | Any agent | PM Agent | Reporting completion |
| `query` | Worker agents | Architect, Context Agent, Research Workers | Asking a direct question |
| `block` | Any agent | PM Agent | Cannot proceed — needs decision or info |
| `sign_off` | QA, Linter, Security, Documentation agents | PM Agent | DoD requirement confirmed met or failed |
| `escalation` | Any agent | PM Agent | Urgent — something PM must see immediately |

---

## Routing Rules

1. All `task` messages originate from the PM Agent
2. Workers may send `query` messages directly to: Architect Agent, Context/Memory Agent, Research Workers — without going through PM. Results flow back to the worker.
3. If a query result has implications for the whole project, the worker sends an `escalation` to PM
4. All `sign_off` messages go directly to PM Agent
5. All `block` messages go to PM Agent
6. The Logger Agent receives copies of all messages asynchronously (pub/sub) — agents do not need to explicitly address the Logger

---

## Examples

### PM → Worker (task)
```
---
from: pm-agent
to: backend-worker
task_id: TASK-007
type: task
status: pending
timestamp: 2026-03-01T10:00:00Z
---

Implement the user authentication endpoint as specified in the Architect's design brief for TASK-007.

The endpoint should be POST /api/auth/login, accepting email and password in the request body, validating credentials against the users table, and returning a signed JWT on success.

The Architect's design brief is at docs/architecture/design-brief-task-007.md. Read it fully before starting.

This task touches authentication and user data, so Security Agent sign-off will be required in addition to the standard DoD flow.

ARTIFACTS:
- docs/architecture/design-brief-task-007.md
```

### Worker → PM (result)
```
---
from: backend-worker
to: pm-agent
task_id: TASK-007
type: result
status: complete
timestamp: 2026-03-01T11:45:00Z
---

Login endpoint is implemented and tested.

The POST /api/auth/login endpoint validates credentials, issues a 15-minute access token and a 7-day refresh token stored as an httpOnly cookie. Incorrect credentials return a generic 401 with no information about whether the email or password was wrong (prevents enumeration).

Unit tests cover: successful login, wrong password, non-existent user, malformed request body, expired token generation edge case.

One open concern: the current implementation doesn't rate-limit the login endpoint. I flagged this in a code comment but didn't implement it since it wasn't in the design brief. Recommend PM creates a follow-up task for rate limiting.

ARTIFACTS:
- src/api/routes/auth.ts
- src/services/auth-service.ts
- tests/unit/auth-service.test.ts
- tests/integration/auth.test.ts
```

### Worker → Architect (query)
```
---
from: backend-worker
to: architect-agent
task_id: TASK-007
type: query
status: pending
timestamp: 2026-03-01T10:30:00Z
---

The design brief specifies a refresh token but doesn't specify where it should be stored — httpOnly cookie vs. returned in the response body for the client to store in localStorage. These have different security trade-offs.

Which approach should I use?
```

### Agent → PM (block)
```
---
from: frontend-worker
to: pm-agent
task_id: TASK-012
type: block
status: blocked
timestamp: 2026-03-01T14:00:00Z
---

Cannot proceed with TASK-012. The task requires connecting to the payment API but there is no design brief specifying which payment provider to use (Stripe, Braintree, etc.) or what the checkout flow should look like. This is a structural decision that needs Architect input before implementation.

Requesting: PM to engage Architect Agent to produce a design brief for the checkout flow before this task is restarted.
```

### Quality Agent → PM (sign_off)
```
---
from: qa-agent
to: pm-agent
task_id: TASK-007
type: sign_off
status: complete
timestamp: 2026-03-01T13:00:00Z
---

QA Sign-off: PASS ✅

Unit tests: 14 passed, 0 failed
Integration tests: 6 passed, 0 failed
E2E tests: not applicable (no UI change)
Static analysis: clean

New tests written: tests/unit/auth-service.test.ts, tests/integration/auth.test.ts
Coverage on changed files: 91%

Recommendation: Approve task closure
```
