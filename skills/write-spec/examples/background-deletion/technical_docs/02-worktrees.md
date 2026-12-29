# Background deletion: backend, worktrees

Status: example
Overview: [technical design](../4-technical-design.md) · Used by: [sessions](01-backend.md)

## Summary

The [Git adapter](https://github.com/cgund98/minke/blob/9e6583be0338a83661c444297cc296b355ec3fb8/backend/internal/adapters/git/remove.go) removes a worktree in three steps: rename the folder, let Git forget it, delete the files. Each can be repeated. Changes that a paused rebase has set aside now count as a loss when the worktree is missing.

**Please check:** After the rename, everything in the folder goes, whatever happens next (D3).

## Components

### Files

```text
backend/internal/
├── domain/worktree/service.go      changed: CheckRemoval, Remove
├── domain/worktree/worktree.go     changed: AsideFolder, LeftoverError
├── domain/worktree/ports.go        changed: the interface below
└── adapters/git/
    ├── remove.go                   new: move aside, unregister, delete
    └── worktrees.go                changed: the old Remove goes
```

`session.Service` calls `worktree.Service`, which decides what may be touched. That calls the interface `worktree.Git`, which `git.Worktrees` implements.

### `worktree.Git`

- **Responsibility:** Counts losses and removes a worktree. Both work again after being cut off
- **Used by / uses:** `worktree.Service` / the `git` program and the disk
- **State it holds:** None

```go
// CountSetAside counts what CountLosses finds outside of the worktree, which may be gone.
CountSetAside(ctx context.Context, w Worktree) (Losses, error)
// Remove goes on with what was cut off. Without force, it returns a *LossesError.
// When files are left, it returns a *LeftoverError that names their folder.
Remove(ctx context.Context, w Worktree, force bool) error
// LeaveAside finishes a Remove that was cut off, but leaves the files.
LeaveAside(ctx context.Context, w Worktree) error
```

## Stored data

### Files on disk

| Path | Format | Written by | Deleted when | If it is missing or damaged |
| --- | --- | --- | --- | --- |
| `<repository>/.minke/worktrees/..deleting-<session ID>` | The worktree's folder, renamed | `git.Worktrees.Remove` | The last step of the removal, unless the person leaves it | Missing: there is nothing left to delete. Half empty: the rest is deleted |

No branch can have a name that starts with `..`, so no session's folder can have this name.

## Concurrency

The caller has stopped everything in the session, and blocks agents and Git steps. A program outside of the session can still write to the folder:

| Order of events | Correct result | Guard |
| --- | --- | --- |
| The session looks for losses, a program writes a file, and the removal begins | Nothing is deleted | `Remove` counts again right before the rename |
| The folder is renamed, and another folder appears in its old place | The new folder stays | Only the renamed folder is deleted |

File deletion checks its context before each file, so that Minke can close in time.

## Failures

### When a step fails

These are the parts of step 6 in the [session's table](01-backend.md#when-a-step-fails), and share its time limit.

| Step | If it fails, what is left behind | Recovery | Safe to repeat? | The user sees |
| --- | --- | --- | --- | --- |
| 6a. Rename the worktree | The worktree in its place, unharmed | Retry, or ask about losses | Yes. Skipped if Git no longer lists it, or its place is empty | `changes`, `project_missing`, or `worktree` |
| 6b. Let Git forget it, and drop what is set aside | The renamed folder | Retry | Yes. It does only what is left | `worktree` |
| 6c. Delete the renamed folder | Some of its files | Retry | Yes. It goes on after a file that it cannot delete, and reports the first | `worktree`, with the folder |

### Errors

| Error | Means | Shown as |
| --- | --- | --- |
| `*worktree.LossesError` | Something would be lost | `changes` |
| `*worktree.ConditionError` with `project_missing` | The repository is not at its place | `project_missing` |
| `*worktree.LeftoverError` | The worktree is gone, apart from some files | `worktree`, with the folder |
| `*worktree.RefusedError` | Git said no | `worktree`, with Git's reason. Ignored for `keep` |

## Tests

| Covers | Test | Level |
| --- | --- | --- |
| B2, E5 | `TestWhatWasSetAsideIsCountedWithoutTheWorktree` | Unit, real Git |
| B8, E3 | `TestRemoveGoesOnWithWhatWasCutOff` | Unit, real Git |
| B15, E6 | `TestRemove`, `TestRemoveLeavesAnotherFolderInItsPlace` | Unit, one with real Git |
| E7 | `TestRemoveNamesTheFolderThatIsLeft` | Unit, real Git |
| Links and read-only folders | `TestRemoveDeletesReadOnlyFoldersAndFollowsNoLink` | Unit, real Git |

**Not affected:** Creating and restoring worktrees. The database.
