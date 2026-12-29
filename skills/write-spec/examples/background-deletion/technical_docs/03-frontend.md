# Background deletion: frontend

Status: example
Overview: [technical design](../4-technical-design.md)

## Summary

A session keeps its place in the workspace until the API's list no longer has it. While it has a `deletion`, its row says how far that is, and a page stands in for its chat. The UI holds no rules: the API decides what is possible, and the UI turns that into words and buttons.

**Please check:** The words and buttons for each problem, which are in the [behavior](../2-behavior.md#minke-needs-the-person).

## Components

### Files

```text
frontend/src/
├── state/
│   ├── deletion.ts                 new: status, words, and buttons
│   ├── live-session.svelte.ts      changed: remove, goOnDeleting, keep
│   ├── live-workspace.svelte.ts    changed: reads the event
│   └── workspace.svelte.ts         changed: what each list contains
├── features/chat/
│   ├── DeletionPage.svelte         new: stands in for the chat
│   └── SessionBar.svelte           changed: the dialog says "Checking…"
├── features/navbar/                changed: row and search
└── app/Workbench.svelte            changed: chooses page or chat
```

### `LiveSession`

- **Responsibility:** Sends the person's choice, and keeps what the API said last
- **Used by / uses:** The dialog, `DeletionPage`, and `LiveWorkspace` / the API client
- **State it holds:** `info.deletion`, from the list, the event, or the answer to `DELETE`

```ts
/** Begins to delete. False: refused, given up, or more would be lost than was named. */
remove(signal?: AbortSignal): Promise<boolean>
/** Tries again, or says what is to become of the worktree now. */
goOnDeleting(worktree: 'remove' | 'discard' | 'keep'): Promise<void>
/** Cancels the deletion, if that is still possible. */
keep(): Promise<boolean>
```

`remove` always asks with `remove` first. It sends `discard` by itself only when the losses in the answer are exactly those that the dialog has named (B5). For a worktree that Minke may not touch or cannot reach, it sends `keep`.

### `deletion.ts`

- **Responsibility:** Turns a `deletion` into a row's status, and into a title, text, and buttons
- **Used by / uses:** `LiveWorkspace`, `DeletionPage` / nothing
- **State it holds:** None

### Which list has a session in deletion

| List | Has it |
| --- | --- |
| Navbar | Yes, never hidden behind "older". An archived one only when it needs the person (E12) |
| Search | Only when it needs the person |
| Recent sessions, and the next one to open | No |

## Concurrency

| Order of events | Correct result | Guard |
| --- | --- | --- |
| The event comes before the answer to `DELETE` | The event's state stays | `remove` sets `working` only when there is no `deletion` yet |
| The person closes the dialog while it says "Checking…" | The request is aborted, and nothing is said | The dialog's `AbortSignal` |
| "Delete anyway" is refused because the count has changed | The page shows the new count, and no error | The event brings the count. `goOnDeleting` ignores that one error |
| The person clicks twice | One request | The buttons are disabled until the answer |

## Failures

| What fails | The user sees |
| --- | --- |
| `DELETE` from the dialog | The dialog with the new losses, or the error in the chat |
| A button on the page | The error below the buttons |

## Tests

| Covers | Test | Level |
| --- | --- | --- |
| B5 | `live-workspace.test.ts`: "deletes nothing that the person was not told of" | Unit |
| B12, E12 | The same: "a session that is being deleted is listed, but not gone to" | Unit |
| Event before the answer | The same: "an event that is faster than the answer to the deletion is not lost" | Unit |
| Closed dialog | The same: "a deletion that was given up says nothing" | Unit |
| Words of each state | `deletion.test.ts` | Unit |

**Not affected:** The desktop shell. Nothing is stored in the browser.
