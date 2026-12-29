# Background deletion: architecture

Status: example
Previous: [behavior](2-behavior.md) · Next: [technical design](4-technical-design.md) · [decisions](decisions.md)

## Summary

The API looks for losses, stores that the session is being deleted, and answers. One job per session does the rest. Every step of the job can be repeated, so the job never has to know which step comes next: after a failure or a restart, it goes through the steps again, and what is done already costs nothing. Only the point of no return is stored.

**Please check:** The job starts over instead of recording each step (D2). The worktree is renamed before it is deleted (D3). Q3: the [model](#model) found an order in which a file is lost without a word.

## Overview

```mermaid
flowchart LR
    ui[UI, changed] -->|DELETE, cancel| api[API routes, changed]
    api --> service[Session service, changed]
    service -->|stage and choice| db[(SQLite, changed)]
    service -->|starts| job[Deletion job, new]
    job -->|stop, delete| sandbox[Sandbox engine]
    job -->|end, forget| agents[Agent runner, changed]
    job -->|count, remove| git[Worktrees and Git, changed]
    job -->|state| bus[Event bus]
    bus -->|server-sent events| ui
```

| Part | Responsibility in this feature | Change |
| --- | --- | --- |
| UI | Shows the state, and asks the person | Changed: a row state and a page |
| Session service | Accepts, repeats, cancels, and refuses. Owns the jobs | Changed |
| Deletion job | Goes through the steps, and decides when to try again or ask | New |
| Agent runner | Holds waiting messages, ends the agent, and takes the session off the overview | Changed: ending and forgetting are now two calls |
| Sandbox engine | Stops and deletes the sandbox, and says when its runtime answers again | Unchanged, apart from sharing how changes are watched |
| Worktrees and Git | Counts losses, and removes the worktree in steps that can be repeated | Changed |
| SQLite | Remembers the stage and the person's choice | Changed |
| Event bus | Tells each window | One new event |

## Communication

| From → to | What | Transport | Waits for an answer? | If it fails |
| --- | --- | --- | --- | --- |
| UI → API | Delete, or go on with it | `DELETE /api/v1/sessions/{sessionId}` | Yes, for the look and the stored stage | The dialog or the page says why |
| UI → API | Keep the session | `POST /api/v1/sessions/{sessionId}/deletion/cancel` | Yes | The page says why |
| API → UI | The state of a deletion | Event `minke.deletion.v1.changed` | No | It may be lost. The window reads the list after a gap |
| API → UI | The session is gone | Event `minke.overview.v1.changed`, which exists | No | The same |
| Sandbox engine → job | A sandbox has changed, so its runtime may answer again | Call in the process | No | The job tries again after 5 minutes |

## Key sequences

### Ordinary removal

```mermaid
sequenceDiagram
    participant UI
    participant Service
    participant DB
    participant Job
    participant Sandbox
    participant Git
    UI->>Service: DELETE, worktree=remove
    Service->>Git: count losses
    Service->>DB: stage = stopping
    Service->>Job: start
    Service-->>UI: 202, the next session opens
    Job->>Sandbox: stop
    Job->>Git: count losses again
    Job->>DB: stage = removing
    Note over Job,DB: From here on there is no way back
    Job->>Sandbox: delete
    Job->>Git: move aside, forget, delete the files
    Job->>DB: delete the session
    Job-->>UI: event: the session left the overview
```

### A file appears while the session is being stopped

```mermaid
sequenceDiagram
    participant UI
    participant Service
    participant DB
    participant Job
    participant Git
    Job->>Git: count losses again
    Git-->>Job: 1 file
    Job-->>UI: event: needs_you, can be canceled
    UI->>Service: DELETE, worktree=discard
    Service->>Git: count once more
    alt the same count
        Service->>DB: stage = removing, choice = discard
        Service->>Job: try now
        Service-->>UI: 202
    else another count
        Service-->>UI: 409, and an event with the new count
    end
```

### Restart

```mermaid
sequenceDiagram
    participant Start
    participant Service
    participant DB
    participant Job
    Start->>Service: repair
    Service->>DB: which sessions are being deleted?
    Service->>Service: block their agents and Git steps
    Start->>Start: start the agent runner and the rest
    Start->>Service: resume deletions
    Service->>Job: start one for each
```

The jobs start last, because they take things away from all other parts.

## Ownership of data

| Data | Owner | Copies | How they catch up |
| --- | --- | --- | --- |
| Stage, and what becomes of the worktree | SQLite | None. The job reads it at each try | Not needed |
| State, problem, and whether it can be canceled | Session service, in memory | Each window | Events. After a gap, the window reads the list again |
| Losses | Git | The count in the problem that is shown | Counted again before anything is given up (B5) |
| Whether the worktree is half removed | The disk: the folder has its temporary name | None | Not needed |

The problem is not stored. The next start finds the same one again, or finds it solved.

## How the behavior is met

| Rules and edge cases | Enforced by | How |
| --- | --- | --- |
| B1, B2, E5 | Worktrees and Git | Counts files, commits, and what is set aside, before the request is accepted |
| B3, B12 | Session service | Answers after the stage is stored. The row in the database goes last |
| B4, B6, E1 | Deletion job | Stops, counts, and only then stores `removing` |
| B5, B11, E2 | Session service | Compares the counts. Orders the three choices, and stores only a later one |
| B7, E10 | Session service and SQLite | Cancels only while no try runs, with an update that needs the stage `stopping` |
| B8, E3 | Session service | Resumes at the start. Every step can be repeated |
| B9, B10, B16, E4, E7, E8 | Deletion job | Sorts each failure: wait, try soon, or ask |
| B13, B14, E13 | Session service, and `Turns` for agents and Git steps | Every service that changes a session asks first whether it is being deleted |
| B15, E6 | Worktrees and Git | Reads what is at the place before it touches it |
| B17 | Worktrees and Git | Never deletes the branch. The conversation is not among the files that go |
| E12 | UI | Lists an archived session in deletion only when it needs the person |
| E9, E11, E14 | Nothing | Q1, Q2, and Q3 |

## Model

One deletion, from the click until the worktree is gone. Four lines of the test are true: files can change while Minke waits, a person and a job write the same stage, the job can stop halfway, and the person can cancel. The model is [models/deletion.fizz](models/deletion.fizz).

**Result:** It fails for the design as it was built, which has G1 to G4. With G5, which is Q3, it passes, with 254 states.

**Limits:** Two files written, at any moment, and one restart.

**Left out:** "Leave the folder", Docker that does not answer, failed steps, and two windows. A file that replaces another is not noticed, because only counts are compared. Counting and renaming the folder is one step in the model, and two in reality.

| ID | Guard | Without it | Breaks |
| --- | --- | --- | --- |
| G1 | A cancel or a choice is refused while a step runs | The job begins, the person cancels, and the job deletes the sandbox of an ordinary session | B7 |
| G2 | A cancel needs the stage `stopping` | The sandbox is deleted, Minke restarts, and the person cancels. The session has no sandbox | B7 |
| G3 | "Delete anyway" on the page counts again | Nothing, once there is G5. It stays because the person gets the new count at once | |
| G4 | The job counts after everything has stopped | Nothing breaks, because the removal counts again. It stays because the question comes while the person can still cancel | |
| G5 | Not decided, Q3: the accepted count is stored, and the job compares with it each time | The dialog names 1 file, the agent writes another, and the person chooses "Delete anyway". Both files go | B5 |

## Alternatives

| Option | Better at | Rejected because |
| --- | --- | --- |
| Keep today's flow, and only add progress to the dialog | Far less code | The person still waits, and a late failure still has no place to appear (inferred) |
| Store each finished step | Skips steps after a restart | A crash can fall between a step and its record, so every step has to be repeatable anyway (inferred) |
| Let Git delete the folder in its place | No temporary name | When Git fails to delete one file, it forgets the worktree all the same. What is left cannot be told from the person's files |
| Hide the session at once | The list is tidy sooner | A problem would have no place to appear, and a taken name no explanation (inferred) |

## Risks

| Risk | Sign that it is happening | Response |
| --- | --- | --- |
| A step is not really repeatable | A deletion that fails the same way at each start | A test that fails and cuts off each step in turn |
| The count misses work that exists only in the session | Someone reports lost changes | Add it to what counts as a loss. Changes set aside were such a case |
| Someone loses a file that the dialog did not name | Someone reports lost changes | Q3 |
| A deletion waits forever | "Deletion waits for Docker" that never goes away | Q1 |
