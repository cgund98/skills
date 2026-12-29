# Background deletion: backend, sessions

Status: example
Overview: [technical design](../4-technical-design.md)

## Summary

`session.Service` gets a job per deletion, in [a file of its own](https://github.com/cgund98/minke/blob/9e6583be0338a83661c444297cc296b355ec3fb8/backend/internal/domain/session/deletion.go). The `deleting` column becomes `deletion_phase` with two stages.

**Please check:** The order of steps under [When a step fails](#when-a-step-fails), and the [races](#races).

## Components

### Files

```text
backend/
├── api/v1/                                changed: the contracts in the overview
└── internal/
    ├── domain/
    │   ├── session/deletion.go            new: the job, Delete, CancelDeletion
    │   ├── session/events.go              new: the event
    │   ├── session/session.go             changed: Repair, list, refusals
    │   ├── session/repository.go          changed: three conditional updates
    │   ├── agent/supervisor_service.go    changed: EndSession, ForgetSession
    │   ├── chat/service.go                changed: refuses during a deletion
    │   └── attachment/service.go          changed: the same
    ├── adapters/sqlite/                   changed: migration, repositories
    ├── presentation/httpapi/              changed: routes, event, errors
    └── bootstrap/app.go                   changed: resumes deletions last
```

### Dependencies

```mermaid
flowchart TD
    controller[sessions.Controller] --> service[session.Service]
    service --> repository[[session.Repository]]
    service --> worktrees[[session.Worktrees]]
    service --> sandboxes[[session.Sandboxes]]
    service --> agents[[session.Agents]]
    service --> bus[events.Bus]
    sql[sqlite SessionRepository] -.implements.-> repository
    wt[worktree.Service] -.implements.-> worktrees
    engine[sandbox.Service] -.implements.-> sandboxes
    runner[agent.SupervisorService] -.implements.-> agents
```

### `session.Service`

- **Responsibility:** Accepts, repeats, cancels, and resumes deletions, and runs their jobs
- **Used by / uses:** The sessions controller, `bootstrap`, and every service that asks `CheckExists` / the interfaces above
- **State it holds:** `deletions`, by session, guarded by `mu`, which is never held during I/O

```go
// Delete returns once the deletion is stored. For a session in deletion, it tries again now.
// Errors: ErrNotFound, *worktree.LossesError, worktree.ErrInUse, ErrDeleting, sandbox.ErrClosing.
func (s *Service) Delete(ctx context.Context, id string, removal worktree.Removal) error

// CancelDeletion makes it an ordinary session again.
// Errors: ErrNotFound, ErrNotCancelable.
func (s *Service) CancelDeletion(ctx context.Context, id string) error

// Repair keeps the sessions in deletion from working, until ResumeDeletions.
func (s *Service) Repair(ctx context.Context) error
func (s *Service) ResumeDeletions()
```

### The job: `session.deletion`

- **Responsibility:** Tries until the session is gone, the deletion is canceled, or Minke closes
- **Used by / uses:** `session.Service` only / the same interfaces
- **State it holds:** `acting`, a lock held during each try. `ended`, guarded by `acting`. `shown`, guarded by the service's `mu`

## Stored data

### Database

```sql
-- 0001_initial.sql, table sessions. Replaces the column `deleting`.
deletion_phase TEXT NOT NULL DEFAULT ''
  CHECK (deletion_phase IN ('', 'stopping', 'removing')),
```

Two stages replace the single flag (D4). `Delete` and the job write it. `worktree_removal` exists, and holds the choice: `remove`, `discard`, or `keep`.

Each update of the repository needs the stage that it expects. Otherwise it changes nothing and returns false:

```sql
-- StartDeletion
UPDATE sessions SET deletion_phase = ?, worktree_removal = ? WHERE id = ? AND deletion_phase = '';
-- StartRemoving
UPDATE sessions SET deletion_phase = 'removing', worktree_removal = ? WHERE id = ? AND deletion_phase <> '';
-- CancelDeletion
UPDATE sessions SET deletion_phase = '', worktree_removal = '' WHERE id = ? AND deletion_phase = 'stopping';
```

- **Existing rows:** Not converted. A database from before needs a fresh start (D7)
- **While old and new code both run:** Cannot happen. One API at a time can use a database
- **Undo:** None. Going back also needs a fresh start

### Where each state lives

| State | Stored as | After a restart |
| --- | --- | --- |
| Ordinary | `deletion_phase = ''` | Read |
| Stage Stopping | `deletion_phase = 'stopping'` | Read. The job stops everything and looks again |
| Stage Removing | `deletion_phase = 'removing'` | Read. The job goes through the deleting steps |
| Deleting, Waiting, Needs you | In memory only, as `working`, `waiting`, `needs_you` | Starts as `working`. The first try finds the rest (D5) |
| Number of failures | In memory only | Starts at 0, so there are two silent tries again |

## Concurrency

| Work | Started by | Stopped by | Limit | After a restart |
| --- | --- | --- | --- | --- |
| One job per deletion | `Delete`, or `ResumeDeletions` | The end of the deletion, a cancel, or `Close` | One per session. No limit on the total | Starts over from the stored stage |
| One watcher for sandboxes | `ResumeDeletions` | `Close` | One | Starts again |

`Close` cancels the jobs' context and waits for them. File deletion checks that context before each file.

The request's context counts only until the stage is stored. After that, a closed window changes nothing.

### Races

| Order of events | Correct result | Guard |
| --- | --- | --- |
| Two windows send the first `DELETE` | One deletion begins. The other request is refused, or joins it | `Turns.Block`, then `StartDeletion` with `deletion_phase = ''` in its condition |
| The job begins a try, and the person cancels | One of them wins | G1 and G2. `acting`: a cancel only tries to take the lock. Then `CancelDeletion` with `'stopping'` in its condition |
| The page shows 1 file, a program writes another, and the person chooses "Delete anyway" | Refused, with the new count | G3. `askAgain` counts, and compares with what was shown |
| The dialog shows 1 file, the agent writes another, and the person chooses "Delete anyway" | Refused, or asked again | None yet. G5, if Q3 is decided that way |
| A step deletes the folder, and the person chooses "Leave the folder" | Refused | `refuseToKeep`, when `acting` is taken |
| `Close` runs, and a `DELETE` arrives | No job begins after the wait | Both take `changing`, and `Delete` checks the service's context |
| The list is read, then the session is deleted, then its state is looked up | It is not listed as an ordinary session | `Sessions` reads that session again |
| A deletion is stored, and an attachment is still being copied | The copy is dropped, the others stay | `CheckExists` after the copy |
| A restart finds a deletion, and a waiting message starts the agent | The agent does not start | `Repair` blocks the turns before the agent runner starts |

## Failures

### Transactions

| Transaction | Contains | Left outside, and why |
| --- | --- | --- |
| Change of stage | One `UPDATE` | Stopping and deleting. No transaction may span Git or Docker |
| Delete the sandbox's row | One `DELETE`, by the engine, once the container or VM is gone | The session's row, which goes last |
| Delete the session's row | One `DELETE` | Nothing is left by then |

`sandboxes.session_id` is `ON DELETE RESTRICT`. The session's row cannot go while its sandbox has one, so no container is left that no row explains.

### When a step fails

Nothing is undone. The job goes on from what is left. Steps 1 to 3 run only in stage `stopping`.

| Step | Time limit | If it fails, what is left behind | Recovery | Safe to repeat? | The user sees |
| --- | --- | --- | --- | --- | --- |
| 1. Hold messages, stop the agent and sandbox | 30 s | Something may still run | Retry | Yes. What is stopped stays stopped | `sandbox`, or waiting |
| 2. Look for losses | 2 min | A stopped session | Retry, or ask | Yes. It only reads | `changes` or `worktree` |
| 3. Store `removing` | The same 2 min | A stopped session | Retry | Yes | `files` |
| 4. End the agent for good | 10 min for steps 4 to 7 | An agent without a sandbox | Retry | Yes | `sandbox` |
| 5. Delete the sandbox | | Part of the sandbox. Its row stays | Retry, or wait for the runtime | Yes. It deletes what it finds | `sandbox`, or waiting |
| 6. [Remove the worktree](02-worktrees.md#when-a-step-fails) | | The worktree, in its place or renamed | Retry, or ask about losses | Yes | `changes`, `project_missing`, or `worktree` |
| 7. Delete attachments and agent settings, then the row | | The session's row | Retry | Yes | `files` |

After each failure:

| Failure | Shown | Next try |
| --- | --- | --- |
| The runtime does not answer | `waiting` | When it answers, or after 5 minutes |
| New losses | `needs_you` | Only when the person decides |
| The repository is not at its place | `needs_you` | After 5 minutes |
| Any other, first and second time in the same step | `working` | After 5 and 30 seconds |
| Any other, from the third time on | `needs_you` | After 5 minutes |

### Errors

Those of the worktree, and how they are shown, are in [its document](02-worktrees.md#errors).

| Error | Raised by | Becomes | Retried? |
| --- | --- | --- | --- |
| `sandbox.ErrOtherInstance` | Sandbox engine | Nothing. The job goes on, and deleting gives the sandbox up | Not needed |
| `sandbox.ErrUnavailable` | Sandbox engine | `waiting` | When it answers, or every 5 minutes |
| `ErrDeleting` | Every service that changes a session | 409 `session-deleting` | No |

## Tests

| Covers | Test | Level |
| --- | --- | --- |
| B1 | `TestDeleteIsRefusedWhenSomethingWouldBeLost` | Unit |
| B3, B12, B13, D8 | `TestDeleteAnswersBeforeTheWork`, `TestNothingElseCanBeDoneDuringADeletion` | Unit |
| B4, B5, B6, E1, E2 | `TestChangesWhileStopping` | Unit |
| B7, E10 | `TestCancelDeletion`, `TestCancelAgainstGoingOn` | Unit |
| B8, E3 | `TestEveryStepCanBeRepeated` fails and cuts off steps in turn | Unit |
| B9, B11, E7 | `TestTriesGetRarer` | Unit, with a fake clock |
| B10, E8 | `TestDeletionWaitsForTheRuntime`, `TestDeleteWhatAnotherRuntimeHas` | Unit |
| B14 | `TestNothingTouchesTheWorktreeDuringAGitStep` | Unit |

**Not affected:** The sandbox engine's own steps.
