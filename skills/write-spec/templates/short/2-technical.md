# {Change}: technical

Status: draft | in review | approved
Previous: [problem](1-problem.md)

> About one page. If two services or the frontend and backend change, group "Changes" by part. If that no longer fits, give each part a file such as `technical_docs/01-backend.md`, link it, and keep the contract between them here. Leave out function bodies, unless an algorithm is itself the fix.

## Cause

> For a bug: the line or condition that is wrong, with evidence, and why it was not noticed. For a feature: how the code handles this today.

{Cause} [C]

## Approach

{Two to four sentences: what changes, and why here and not somewhere else.}

**Instead of:** {The most likely alternative, and why not. Leave out if there was none.}

## Changes

> Only files that change. Say what each one does differently.

| File | Change |
| --- | --- |
| {path/to/file} | {Change} |

```text
{New or changed signatures and types}
```

## Sequence

> If needed: only when the order of calls between parts matters.

```mermaid
sequenceDiagram
    participant A
    participant B
    A->>B: request
    B-->>A: response
```

## Contracts and data

> If needed: changes to an API, event, table, or file on disk. Show the new shape, and say what happens to existing clients and rows.

{Before and after}

## What can go wrong

> Races, failures halfway, and other features that use the same code. Leave out what cannot happen.

| What happens | Result | Guard |
| --- | --- | --- |
| {Order of events, failure, or affected feature} | {Correct result} | {What makes sure of it} |

## Tests

> For a bug, at least one test has to fail without the fix. Mark it.

| Covers | Test | Level |
| --- | --- | --- |
| B1, E1 | {What it does and expects} | {Unit, API, or end to end} |

**Not covered:** {What, and why}

**Not affected:** {Which of these you checked and found untouched: API, events, database, files on disk, concurrency, permissions, documentation}
