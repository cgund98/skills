# Background deletion: technical design

Status: example
Previous: [architecture](3-architecture.md) · [decisions](decisions.md)

## Summary

The backend gets a job per deletion, and removes worktrees in steps that can be repeated. The UI shows the state of that job and sends the person's choice. One route, one event, and two error types are new.

**Please check:** The changed meaning of `DELETE`, which now answers before the work is done.

## Parts

| Part | What changes | Document |
| --- | --- | --- |
| Backend: sessions | The deletion job, its stages in the database, and what is refused meanwhile | [technical_docs/01-backend.md](technical_docs/01-backend.md) |
| Backend: worktrees | Counting losses, and removing a worktree in three steps | [technical_docs/02-worktrees.md](technical_docs/02-worktrees.md) |
| Frontend | The row, and the page for problems | [technical_docs/03-frontend.md](technical_docs/03-frontend.md) |

Worktrees have a document of their own because they sit behind an interface, `worktree.Git`, and can be built and reviewed first.

## Contracts

The only client is Minke's own UI, which changes with the API. Its types are generated from `openapi/openapi.json`.

### API

#### `DELETE /api/v1/sessions/{sessionId}`

Begins to delete a session, or goes on with it. Anyone with the API's token may call it. Calling it again tries at once.

| Field | In | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| `sessionId` | path | string | Yes | The session |
| `worktree` | query | `remove`, `discard`, `keep` | No, default `remove` | `remove` refuses when something would be lost. `discard` accepts the loss. `keep` leaves the folder |

| Status | When | Body |
| --- | --- | --- |
| 202, was 204 | The deletion is stored, or goes on | None |
| 404 | No such session | `session-not-found` |
| 409 | Something would be lost, or more than was named (B1, B5) | `worktree-has-changes`, with `files` and `commits` in `errors` |
| 409 | A Git step runs, or it is too late for `keep` (B14, D8) | `worktree-in-use` |
| 409 | It was canceled just now | `session-deleting` |
| 503 | Minke is closing | `minke-stopping` |

#### `POST /api/v1/sessions/{sessionId}/deletion/cancel`

Makes it an ordinary session again. The sandbox stays stopped. A second call is refused, because there is no deletion any more.

| Field | In | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| `sessionId` | path | string | Yes | The session |

| Status | When | Body |
| --- | --- | --- |
| 204 | It was canceled | None |
| 404 | No such session | `session-not-found` |
| 409 | It is not being deleted, a step runs, or something may be gone (B7) | `deletion-not-cancelable` |

#### `GET /api/v1/sessions`

Sessions in deletion are now in the list, with a new optional field `deletion`:

| Field | In | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| `state` | body | `working`, `waiting`, `needs_you` | Yes | See the [states](2-behavior.md#states) Deleting, Waiting, and Needs you |
| `canCancel` | body | boolean | Yes | Nothing is deleted, and no step runs |
| `problem.kind` | body | `changes`, `project_missing`, `sandbox`, `worktree`, `files` | With `needs_you` | What is in the way |
| `problem.message` | body | string | With `needs_you` | For people |
| `problem.folder` | body | string | No | What is left, and where |
| `problem.files`, `problem.commits` | body | integer | No | Only for `changes` |

```json
{
  "state": "needs_you",
  "canCancel": true,
  "problem": {
    "kind": "changes",
    "message": "the worktree has changes that would be lost",
    "folder": "/Users/sam/app/.minke/worktrees/fix-login",
    "files": 1
  }
}
```

#### Every other route that changes a session

409 `session-deleting` while it is being deleted (B13). Before, those that looked answered 404.

### Events

#### `minke.deletion.v1.changed`

- **Published by / when:** `session.Service` / each time the shown state changes. At the start, after the stage is stored. After a cancel, without `deletion`
- **Consumed by:** The UI, which puts it into the session that the event's `subject` names
- **Delivery:** At most once, in order for one session. It can be lost. A window that missed events or reconnects reads the list again. An event can also come before the answer to `DELETE`, so the UI does not overwrite one that it has

The `data` of the envelope:

```json
{ "deletion": { "state": "working", "canCancel": false } }
```

No event of this type tells the end. The session leaves `minke.overview.v1.changed`, published after its row is gone, so a window that then reads the list does not find it.

## Failures between parts

| What happens | Each side does | The user sees |
| --- | --- | --- |
| An event is lost, or the connection breaks | The API replays nothing. The UI reads the list again | The true state, a moment later |
| The window closes during `DELETE` | The API gives up if nothing is stored yet, and goes on otherwise | At the next start, an ordinary session or "Deleting" |
| Two windows show the same problem | The API lets the first choice win. Both windows get the event | The state that is true now |

## Tests across parts

| Covers | Test | Level |
| --- | --- | --- |
| B4, B6, B7, E1 | `TestDeletionAsksAboutALateChange` | API |
| B8, B17, E3 | `TestDeletionGoesOnAfterACrash` kills the API, and checks that the branch stays | API |
| B13, B16, E4, E13 | `TestDeletionWithoutItsRepository` | API |
| B12 | `TestDeletionIsToldByEvents` | API |
| B4, B5, B16, E2, E4 | `deletions.spec.ts` | End to end |

**Not covered:** A real VM, and a real Docker that is switched off and on during a deletion. E9, E11, and E14 wait for Q1, Q2, and Q3.

**Not affected:** Who may call the API. The desktop shell.

## Order of work

The real change was one pull request. This is how it could be split (inferred).

1. Remove worktrees in three steps, and count what is set aside. Done when a removal that was cut off finishes, with the API unchanged
2. Replace `deleting` with `deletion_phase` and the conditional updates. Done when the existing deletion tests pass
3. Add the job, the changed `DELETE`, the cancel route, and the event, with the row state in the UI. Done when the API tests pass and the row says "Deleting"
4. Add the page for problems. Done when `deletions.spec.ts` passes
