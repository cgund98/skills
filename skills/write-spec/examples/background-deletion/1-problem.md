# Background deletion: problem

Status: example
Next: [behavior](2-behavior.md) · [decisions](decisions.md)

## Summary

Deleting a session makes the person wait while its agent and sandbox stop, and hides the session before its files are gone. If something then fails, only the log says so. Afterward, the person can go on at once, sees the session until it is really gone, and is asked when Minke cannot decide.

**Please check:** R2 and R6, which decide when the work may start deleting. The scope leaves out undoing a finished deletion.

## Problem

Someone finishes a task and deletes its session. The dialog stays open, without a sign of progress, while Minke looks through the worktree, stops the agent and the container, and looks again. Adding or deleting any other session waits too.

Then the session disappears, but the work is not over. Suppose Docker stops answering at that moment. The container and the worktree stay on the disk, and nobody is told. The person tries to use the name for a new session and is told that another session has it, one that they cannot see.

## Current state

```mermaid
sequenceDiagram
    actor Person
    participant UI
    participant API
    participant Git
    participant Sandbox
    Person->>UI: Delete session
    UI->>API: DELETE
    API->>Git: would something be lost?
    API->>Sandbox: stop, up to 30 seconds
    API->>Git: look again
    API->>API: mark as deleting
    API-->>UI: done, the session leaves the list
    API->>Sandbox: delete, in the background
    API->>Git: remove the worktree, in the background
```

| Part | What it does today | Where |
| --- | --- | --- |
| Request | For an ordinary removal, stops the agent and sandbox and checks for changes twice before it answers [C] | `Delete` in [session.go](https://github.com/cgund98/minke/blob/268b16fc591c8c60d5267886b399afa6e56dd3df/backend/internal/domain/session/session.go) |
| Lock | Holds the lock that adding and deleting any session need, until it answers [C] | The same |
| Background work | Tries once, for up to 10 minutes. A failure is logged, and the next start of Minke tries again [C] | `finishDeleting`, the same file |
| List | Leaves out sessions that are being deleted, but their names stay taken [C] | `Sessions` and `checkNameFree`, the same file |
| Worktree | Git removes the folder in its place. If it cannot delete one file, it still forgets the worktree [C] | `Remove` in [worktrees.go](https://github.com/cgund98/minke/blob/268b16fc591c8c60d5267886b399afa6e56dd3df/backend/internal/adapters/git/worktrees.go) |
| Late changes | If a file appears after the last check, the folder stays, the session goes, and only the log says so [C] | `deleteEverything` in session.go |

**What gets in the way:**

- One stored flag says "deleting". It cannot tell whether anything is gone yet, so there is no safe way back.
- A half-deleted folder in its usual place looks like a worktree whose files a person deleted.
- Changes that a paused rebase has set aside are in the repository. When the worktree is missing, they are dropped without a question [C].

## Terms

| Term | Meaning |
| --- | --- |
| Session | An agent's work in a project: a conversation, a sandbox, and usually a worktree with a branch |
| Sandbox | Where the agent's programs run: a container, a VM, or this computer |
| Worktree | The session's own copy of the project's files, made by Git |
| Loss | Work that exists only in this session. See B2 |
| Set aside | Uncommitted changes that Minke stored in the repository while a rebase is paused |
| Leave the folder | Delete the session but not its worktree. The API calls it `keep` |

## Requirements

| ID | Requirement | Source |
| --- | --- | --- |
| R1 | The person can go on as soon as Minke knows whether something would be lost | PR |
| R2 | No work is lost that the person was not told about | PR |
| R3 | A deletion that a crash or a quit cut off is finished without the person | PR, exists in part |
| R4 | Until a session is gone, the person can see that it is being deleted | PR |
| R5 | When Minke cannot go on, it says why and offers a way out | PR |
| R6 | The person can change their mind while nothing is deleted | PR |
| R7 | Nothing else can change a session that is being deleted | PR |
| R8 | The branch, its commits, and the conversation stay | Existing |

## Constraints

- Work after shutdown begins has 5 seconds. The desktop shell kills the API after 10 (backend/AGENTS.md).
- No database transaction may be held across Git, Docker, or network calls (backend/AGENTS.md).
- Events can be lost, so no event may be the only record of a change (docs/concepts/architecture.md).
- Minke may delete only what it made (docs/reference/projects/worktrees.md).

## Scope

**In:**

- Deleting one session, from the click until nothing is left
- Its row in the navbar, and a page for what went wrong
- Canceling, trying again, and going on after a restart

**Out:**

- Bringing back a session that is gone. The branch stays, so its commits can still be reached
- Deleting several sessions at once (inferred)
- Deleting conversations. They belong to the agent's CLI

## Assumptions

| Assumption | If it is wrong |
| --- | --- |
| Looking for losses is short enough to wait for | The dialog needs more than "Checking…", or the look moves to the background too |
| Minke has not been released, so old databases can be thrown away [D: docs/reference/api/storage.md] | The schema change needs a migration that converts rows |
