# Background deletion: behavior

Status: example
Previous: [problem](1-problem.md) · Next: [architecture](3-architecture.md) · [decisions](decisions.md)

## Summary

Minke first looks for work that would be lost. If there is none, or the person accepts the loss, the deletion is accepted and the next session opens. Minke does the rest alone, and keeps the session in the list until it is gone. It asks only when it finds new work, cannot find the repository, or has failed three times.

**Please check:** B5 and B11, which say how far one "yes" from the person reaches. Q3: today it reaches too far when the agent goes on working behind the dialog. Q1: a deletion can wait forever for a Docker that never comes back.

## Business rules

| ID | Rule | Reason | Covers | New? |
| --- | --- | --- | --- | --- |
| B1 | Before a deletion is accepted, Minke looks for losses. If there are any, it changes nothing and says how many | The person is still there to answer | R2 | Existing |
| B2 | A loss is an uncommitted or untracked file, a commit that no branch holds, or a change that was set aside. Ignored files are deleted and do not count | Only the session has them | R2 | Changed: set-aside changes count also when the worktree is missing |
| B3 | A deletion is accepted once it is stored. The person waits for nothing after that | D1 | R1 | New |
| B4 | After everything in the session has stopped, Minke looks for losses again. If there are any, it asks | Programs can write while they are being stopped | R2 | Changed: happens in the background |
| B5 | "Delete anyway" covers exactly the losses that were named. If the count has changed since, Minke names the new one and asks again | The answer may come days later | R2 | Changed: also holds on the deletion page |
| B6 | In an ordinary removal, nothing is deleted before B4 has passed | It keeps a way back | R2, R6 | Existing |
| B7 | A deletion can be canceled while nothing is deleted and no step runs. The sandbox then stays stopped, and waiting messages are held | R6. Nothing should start by surprise | R6 | New |
| B8 | A deletion that was cut off goes on at the next start | D2 | R3 | Existing |
| B9 | A failed step is tried again after 5 and 30 seconds without telling anyone. The third failure asks the person. Minke still tries every 5 minutes | Most failures pass (inferred) | R3, R5 | New |
| B10 | When Docker or the VMs do not answer, the deletion waits. That is not a failure | It passes without the person | R3, R5 | New |
| B11 | A choice can go from "remove" to "delete anyway" to "leave the folder", and never back | Minke must not ask twice about the same thing | R2, R5 | New |
| B12 | A session is in the list, with its name taken, until everything of it is gone | A hidden session cannot say what is wrong | R4 | New |
| B13 | Every other change to a session in deletion is refused | D6 | R7 | Changed: says "being deleted" instead of "not found" |
| B14 | A deletion cannot begin while a Git step runs, such as a push. An agent that works is stopped | Nobody wants half a push | R7 | Existing |
| B15 | A folder at the worktree's place that is not the worktree is left alone | Minke deletes only what it made | R2 | Existing |
| B16 | When the repository is not at its place, Minke asks and tries again every 5 minutes | The drive or folder may come back | R5 | Changed: today the session goes and its worktree stays |
| B17 | The branch, its commits, and the conversation stay | R8 | R8 | Existing |

## Main flow

```mermaid
flowchart TD
    start([Person deletes a session]) --> look{Would something be lost?}
    look -->|Yes, B1| ask1[Dialog names the losses]
    ask1 -->|Cancel| kept([Nothing changed])
    ask1 -->|Delete, B5| accept
    look -->|No| accept[Store the deletion and open the next session, B3]
    accept --> stop[Stop the agent and the sandbox]
    stop --> again{Something new, and not accepted? B4}
    again -->|Yes| ask2[Row says: Not deleted yet]
    again -->|No| remove[Delete the sandbox, worktree, and files]
    remove --> gone([The row disappears, B12])
```

When the person has accepted the losses, or leaves the folder, there is no second look. In an ordinary removal, Minke also counts right before it takes the folder away, in case a program outside of the session wrote there.

## Other flows

### Minke needs the person

The row says "Not deleted yet". Opening it shows a page in place of the chat. The first button is the suggested one.

| Problem | Nothing deleted yet | Something may be gone |
| --- | --- | --- |
| New losses | Keep session, Delete anyway | Leave the folder, Delete anyway |
| The repository is not at its place | Try again, Leave the folder, Keep session | Try again, Leave the folder |
| The sandbox could not be stopped or deleted | Try again, Keep session | Try again |
| The worktree could not be deleted | Try again, Leave the folder, Keep session | Try again, Leave the folder |
| Minke's own files could not be deleted | Try again, Keep session | Try again |

### The person changes their mind

1. The person chooses **Keep session** on the page.
2. If nothing is deleted and no step runs, the session is an ordinary one again (B7).
3. Otherwise Minke refuses, and the deletion goes on.

Closing the dialog while it says "Checking…" gives up the request. If the deletion was stored just before, it goes on.

### Minke stops and starts again

Quitting does not ask because of a deletion. The next start continues from the last stored stage (B8). A problem that needed the person is found again, or turns out to be solved.

## States

### Deletion of a session

```mermaid
stateDiagram-v2
    [*] --> Ordinary
    Ordinary --> Deleting: accepted
    Deleting --> Waiting: Docker or VMs do not answer
    Waiting --> Deleting: they answer, or 5 minutes
    Deleting --> NeedsYou: new loss, no repository, or third failure
    NeedsYou --> Deleting: person decides, or 5 minutes
    Waiting --> Ordinary: canceled
    NeedsYou --> Ordinary: canceled
    Deleting --> Ordinary: canceled between two tries
    Deleting --> [*]: everything is gone
```

| State | Meaning | What the user sees | Leaves it when |
| --- | --- | --- | --- |
| Ordinary | Not being deleted | The session as always | A deletion is accepted |
| Deleting | A step runs, or a first or second failure is about to be tried again | "Deleting", with a pulsing dot | It finishes, or cannot go on |
| Waiting | Docker or the VMs do not answer | "Deletion waits for Docker" | They answer, 5 minutes pass, or the person tries again |
| Needs you | Only the person can decide, or three tries have failed | "Not deleted yet", with an amber dot | The person decides. Except for new losses, also after 5 minutes |

Beside its state, a deletion is in one of two stages:

| Stage | Meaning | Can be canceled |
| --- | --- | --- |
| Stopping | Nothing is deleted | Yes, while no step runs |
| Removing | Something may be gone | No |

**Point of no return:** the moment between the second look and deleting the sandbox. For "delete anyway" and "leave the folder" it is when the deletion is accepted, because the person has already answered. The dialog names the losses before that.

#### Every event in every state

"Paused" is Deleting between two tries.

| State | Delete | Delete anyway | Leave the folder | Keep session | Any other change | Minke restarts |
| --- | --- | --- | --- | --- | --- | --- |
| Ordinary | Deleting, or refused with the losses (B1), or refused during a Git step (B14) | Deleting, in stage Removing, or refused (B14) | The same | Refused: not being deleted | Allowed | Ordinary |
| Deleting, a step runs | Accepted, changes nothing | Accepted, changes nothing. If there is a problem, the person is asked | Refused: the folder may be going now. Accepted if chosen before | Refused (B7) | Refused (B13) | Goes on (B8) |
| Paused, or Waiting | Tries now | Tries now, in stage Removing | Tries now, and leaves the folder | Ordinary in stage Stopping, otherwise refused | Refused (B13) | Goes on |
| Needs you: new losses | Tries now, and looks again | Tries now if the count is the same, otherwise refused with the new count (B5) | Tries now, and leaves the folder | The same as above | Refused (B13) | Looks again |
| Needs you: anything else | Tries now, with the earlier choice (B11) | Tries now | Tries now, and leaves the folder | The same as above | Refused (B13) | Tries again |

## Edge cases

| ID | Case | What happens | What the user sees | Rule |
| --- | --- | --- | --- | --- |
| E1 | A program writes a file while it is being stopped | Nothing is deleted | "1 file is not committed, and would be lost." | B4 |
| E2 | Another file appears before the person chooses "Delete anyway" | Refused, nothing is deleted | The page shows the new count | B5 |
| E3 | Minke is killed while it deletes files | The next start deletes the rest | "Deleting" until it is gone | B8 |
| E4 | The project's folder was moved | The deletion stops. The sandbox is deleted by then, so it cannot be canceled | "The repository is not at its place" | B16 |
| E5 | The worktree is gone, but a paused rebase has set changes aside | They count as a loss | The number of files | B2 |
| E6 | Something else is now at the worktree's place | It stays, and the session is deleted | Nothing | B15 |
| E7 | A file cannot be deleted | Two silent tries, then the person is asked | What is left, where, and the system's message | B9 |
| E8 | Docker was reset, and no longer has the container | Minke gives the container up and goes on | Nothing | B10 |
| E9 | Docker was uninstalled | The deletion waits, without an end | "Deletion waits for Docker" | Q1 |
| E10 | Two windows act at once, one to cancel and one to go on | The first one wins, and the other is refused or begins anew | The state that is true now | B7 |
| E11 | The person leaves the folder after it was moved aside | What is left stays under its temporary name | Nothing about the name | Q2 |
| E12 | An archived session is deleted | It has no row unless it needs the person | "Not deleted yet", if at all | B12 |
| E13 | The person types a message to a session in deletion from another window | Refused | "Session is being deleted" | B13 |
| E14 | The agent writes another file while the dialog is open, and the person chooses "Delete anyway" | The new file is deleted too, against B5 | Nothing | Q3 |

## Requirements without a rule

None. R4 is met by B12 and the texts of each state.
