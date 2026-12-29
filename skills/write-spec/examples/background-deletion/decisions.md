# Background deletion: decisions

## Open questions

| ID | Question | Options | Recommendation | Blocks |
| --- | --- | --- | --- | --- |
| Q1 | What happens to a deletion when Docker was uninstalled and will not come back? Today it waits, and tries every 5 minutes, without an end | A: Keep waiting. The session stays in the list for good. B: Offer "Forget the container", which deletes everything else and may leave a container behind if Docker returns | B, offered on the page while it waits. The person knows whether Docker is coming back | [Behavior](2-behavior.md#edge-cases), E9 |
| Q2 | When the person leaves the folder after it was moved aside, what is it called? Today it stays `..deleting-<session ID>` | A: Keep that name, and say it on the page. B: Move it back to its old name if that is free | A. Some of its files may be gone, and the old name would hide that | [Behavior](2-behavior.md#edge-cases), E11 |
| Q3 | What does "Delete anyway" cover when the agent has written another file since the dialog opened? Today everything goes, because Minke does not count again ([deletion.go](https://github.com/cgund98/minke/blob/9e6583be0338a83661c444297cc296b355ec3fb8/backend/internal/domain/session/deletion.go), `Delete` and `deleteEverything`) [C]. That breaks B5 | A: Store the accepted count with the choice. The deletion then begins in stage `stopping`, and the job asks again if the count has changed. It needs a new column. B: Count again when the person chooses. That is less work, but misses what the agent writes until it is stopped | A. The [model](3-architecture.md#model) passes with it | [Architecture](3-architecture.md#model), G5 |

## Decisions

"Decided by" names where the decision can be read, because these documents were written afterward.

| ID | Decision | Reason | Decided by | Date | From |
| --- | --- | --- | --- | --- | --- |
| D1 | `DELETE` answers `202` once Git has looked and the deletion is stored | The look needs the person, the rest does not | PR | 2026-12-25 | None |
| D2 | Store only the stage and the choice. Repeat all steps after a failure or restart | Every step can be repeated, so recovery needs no code of its own | Code | 2026-12-25 | None |
| D3 | Rename the worktree before deleting it | A folder that is half gone is never taken for a real one | PR | 2026-12-25 | None |
| D4 | Two stages, `stopping` and `removing`, in place of one flag | `removing` is stored before anything goes, so canceling is safe before it | Code | 2026-12-25 | None |
| D5 | Do not store the problem | The next start finds it again, or finds it solved | Code | 2026-12-25 | None |
| D6 | Refuse all other changes with an error of their own, `session-deleting` | The session is still in the list, so "not found" would be wrong (inferred) | PR | 2026-12-25 | None |
| D7 | Change the first migration instead of adding one | Nothing is released. Old databases need a fresh start | PR | 2026-12-25 | None |
| D8 | "Leave the folder" is refused while a step runs | Minke cannot promise to leave a folder that it may be deleting | PR | 2026-12-25 | None |
