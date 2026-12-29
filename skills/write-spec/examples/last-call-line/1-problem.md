# Last call's line: problem

Status: example
Next: [technical](2-technical.md)

## Problem

The chat folds what Claude does with tools into one line, such as "Read 3 files". A call that is running has its own line below. When Claude reads several small files, each line appears and is gone a moment later, so the text jumps twice for every call. The time at the end of the folded line comes and goes too, and in a narrow chat it wraps the line anew.

**Please check:** B3. Calls that ran together also disappear together, so several lines can go at once.

## Rules

| ID | Rule | Today |
| --- | --- | --- |
| B1 | A running call always has its own line | The same |
| B2 | The last call keeps its line after it ends, until another call, text, or a note follows | The line goes when the call ends |
| B3 | Calls that ran at the same time keep their lines together, and lose them together when the next call begins | Each line goes when its call ends |
| B4 | The time of a group shows once Claude has stopped or gone on to something else | It shows whenever no call is running |

## Edge cases

| ID | Case | What happens | Rule |
| --- | --- | --- | --- |
| E1 | Claude is interrupted after the last call | The note "Claude was interrupted." follows, so the line goes | B2 |
| E2 | Nothing ever follows the last call, and the session is opened again | The line is still there | B2 |
| E3 | A crash cuts off several calls, which then have no end time | They count as having run together | B3 |
| E4 | The group is unfolded, and so long that only the first 20 calls show | The last call has its line below those 20 | B2 |
| E5 | An error is open, or a message waits to be sent | Neither counts as following. The line stays | B2 |

## Not included

- A minimum time for each line. A line that is replaced by the next call may still be brief

## Questions and decisions

| ID | Question or decision | Recommendation or reason |
| --- | --- | --- |
| D1 | The line stays for as long as nothing follows, without a time limit. Decided in the PR | A timer would move the chat again, only later (inferred) |
