# {Feature}: {part}

Status: draft | in review | approved
Overview: [technical design](../4-technical-design.md)

> Only what concerns this part. Contracts with other parts are in the overview; link them and do not repeat them. Show interfaces, types, and schemas in the project's own language. Leave out function bodies, unless an algorithm is itself the decision.

## Summary

{What changes in this part, in two or three sentences.}

**Please check:** {One or two points, with the IDs of open questions.}

## Components

### Files

> Only files that are added, changed, or removed.

```text
path/to/
├── controller.ext    changed: {what}
├── service.ext       changed: {what}
└── repository.ext    new: {what}
```

### Dependencies

> Arrows point from the caller to what it needs. Mark interfaces, and name what implements them.

```mermaid
flowchart TD
    controller[Controller] --> service[Service]
    service --> repository[[Repository interface]]
    sql[SQL repository] -.implements.-> repository
```

### {Component}

- **Responsibility:** {One sentence}
- **Used by / uses:** {Callers} / {Dependencies}
- **State it holds:** {None, or what, and what guards it}

```text
{Public interface: signatures, with the errors each can return}
```

## Stored data

### Database

> Give the actual migration. For each new column, say who writes it and when.

```sql
-- {migration file}
```

- **Existing rows:** {Default or backfill}
- **While old and new code both run:** {Safe, or the order to deploy in}
- **Undo:** {Down migration, or why there is none}

### Where each state lives

> For each state in the behavior document: is it stored, or worked out from something else? A state that is only in memory is gone after a restart.

| State | Stored as | After a restart |
| --- | --- | --- |
| {State} | {Column and value, or how it is derived} | {How it is known again} |

### Files on disk

| Path | Format | Written by | Deleted when | If it is missing or damaged |
| --- | --- | --- | --- | --- |
| {path} | {format} | {Component} | {Event} | {Result} |

## Concurrency

> What runs at the same time, who starts it, and who stops it.

| Work | Started by | Stopped by | Limit | After a restart |
| --- | --- | --- | --- | --- |
| {Job, thread, or worker} | {Component} | {Event or shutdown} | {How many, and for how long} | {Continues, starts over, or is lost} |

### Races

> Write out the order of events that goes wrong, such as "A reads, B deletes, A writes". Include each one that the model found and this part guards against, with the ID of the guard.

| Order of events | Correct result | Guard |
| --- | --- | --- |
| {A …, B …, A …} | {Result} | {Constraint, conditional update, or lock} |

## Failures

### Transactions

> What commits together, and what cannot. Work outside the database, such as files and network calls, is never rolled back by it.

| Transaction | Contains | Left outside, and why |
| --- | --- | --- |
| {Name} | {Writes} | {Work} |

### When a step fails

> One row per step of each flow with more than one step. Assume that the process can also die right after any step.

| Step | Time limit | If it fails, what is left behind | Recovery | Safe to repeat? | The user sees |
| --- | --- | --- | --- | --- | --- |
| 1. {Step} | {Limit} | {What remains} | {Undo, retry, or continue at next start} | {Yes or no, and why} | {Message or state} |

### Errors

| Error | Raised by | Becomes | Retried? |
| --- | --- | --- | --- |
| {Error} | {Component} | {API error or state} | {No, or how often} |

## Tests

> Cover every rule, edge case, guard, race, and failed step that this part is responsible for. Name what stays untested.

| Covers | Test | Level |
| --- | --- | --- |
| B1, E1 | {What it does and expects} | {Unit, API, or end to end} |

**Not covered:** {What, and why}

**Not affected:** {Which of these sections you left out because nothing changes: stored data, files on disk, concurrency, transactions}
