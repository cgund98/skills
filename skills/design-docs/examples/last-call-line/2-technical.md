# Last call's line: technical

Status: example
Previous: [problem](1-problem.md)

## Cause

A closed group shows exactly the calls whose state is `running`, in [CallList.svelte](https://github.com/cgund98/minke/blob/336f14bb47db0161ec70fa436f5805386643f5b0/frontend/src/features/chat/CallList.svelte) [C]. The time shows whenever that list is empty [C]. Both change twice for each call. The fake agent in the end-to-end tests had no way to end a call and go on working, so no test could stop at that moment [C].

## Approach

One function decides which calls have a line in a closed group. It needs to know whether anything follows the group, which only the chat knows, so the chat passes that down. The function has no state and compares times that each call already has.

**Instead of:** Delaying the removal with a timer. It moves the chat all the same, and parallel calls would need a timer each (inferred).

## Changes

| File | Change |
| --- | --- |
| `frontend/src/state/calls.ts` | New: `latestOf` |
| `frontend/src/features/chat/CallList.svelte` | Shows `latestOf` instead of the running calls. Hides the time while the group is last and Claude works |
| `frontend/src/features/chat/MessageView.svelte` | Passes on `isLast`, for the last part of the last message |
| `frontend/src/features/chat/Chat.svelte`, `SampleChat.svelte` | Say which message is the last |
| `backend/internal/adapters/fakeagent/` | New word `look`: ends one call and goes on working. Only for tests |
| `docs/reference/codebase/design-language.md` | The rules B2 and B4 |

```ts
/** The calls that show in a closed group. `isLast`: nothing follows the group. */
export function latestOf(calls: Call[], isLast: boolean): Call[]
```

A call is in the result if one of these is true:

1. It is running (B1).
2. `isLast`, and it is the last call (B2).
3. `isLast`, and it ended after the last call began (B3).
4. `isLast`, and it was cut off, so it has no end time (E3).

## What can go wrong

| What happens | Result | Guard |
| --- | --- | --- |
| A call ends, and its line is drawn again instead of kept | The line stays the same element, so nothing flickers | Lines are keyed by call. A test compares the element before and after |
| Text follows inside the same message | The line goes | `isLast` looks at the parts of the message too, not only at the messages |
| An unfolded, shortened list uses the same calls | The last call stays visible below the first 20 (E4) | The list adds `latestOf` to them |

## Tests

| Covers | Test | Level |
| --- | --- | --- |
| B1, B2, B3, E3 | `calls.test.ts`: "the calls that show in a closed group" | Unit |
| B2 | `MessageView.test.ts`: "the last one keeps its line until something follows it". Fails without the fix | Component |
| E4 | `MessageView.test.ts`: "the last one keeps its line below an open list that is cut" | Component |
| B4 | `MessageView.test.ts`: "the time of a group does not come and go between calls" | Component |
| B2, E1 | `activity.spec.ts`: "the last call keeps its line until something follows it" | End to end |

**Not covered:** E2 and E5 have no test of their own. The real Claude CLI, with many quick or parallel calls, was not tried.

**Not affected:** API, events, database, files on disk, permissions.
