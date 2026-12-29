# {Feature}: behavior

Status: draft | in review | approved
Previous: [problem](1-problem.md) · Next: [architecture](3-architecture.md) · [decisions](decisions.md)

> Write this for someone who knows the business and not the code. No classes, tables, or endpoints.

## Summary

{The new behavior in a short paragraph.}

**Please check:** {One to three points, with the IDs of open questions.}

## Business rules

> One rule per row, each true or false on its own. Include rules that exist today and still apply. If a flow needs a model, start each rule that must survive any order of events with "No matter what order things happen in". The model checks those.

| ID | Rule | Reason | Covers | New? |
| --- | --- | --- | --- | --- |
| B1 | {Rule} | {Why, or D1} | R1 | {New, changed, or existing} |

## Main flow

> Start to finish when nothing goes wrong, with every decision along the way. Put rule IDs on the branches.

```mermaid
flowchart TD
    start([Someone asks for something]) --> check{Is it allowed?}
    check -->|Yes, B1| act[Do it]
    check -->|No, B2| refuse[Refuse and say why]
    act --> done([Done])
```

## Other flows

> One subsection for each flow with a different start or outcome: canceling, retrying, something that happens on a schedule.

### {Flow}

{Diagram or numbered steps.}

## States

> One set of diagrams and tables for each thing that has a lifecycle. Leave out if nothing does.

### {Thing}

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Pending: someone asks
    Pending --> Active: canceled
    Pending --> [*]: finished
```

| State | Meaning | What the user sees | Leaves it when |
| --- | --- | --- | --- |
| {State} | {Meaning} | {What is shown} | {Event} |

**Point of no return:** {The step after which this cannot be canceled or undone, and what the user is told before it. Or "none".}

#### Every event in every state

> Fill in every cell: the next state, "refused" with the reason, "ignored", or "cannot happen" with the reason. An empty cell is an open question.

| State | {Event 1} | {Event 2} | {Event 3} |
| --- | --- | --- | --- |
| {State} | {Result} | {Result} | {Result} |

## Edge cases

> Go through each kind: missing or invalid input, the same request twice, two people at once, stopping halfway, something changed since the user last looked, an outside service that does not answer, no permission, data from before this feature.

| ID | Case | What happens | What the user sees | Rule |
| --- | --- | --- | --- | --- |
| E1 | {Case} | {Result} | {Message or screen} | B1 or Q1 |

## Requirements without a rule

> Every requirement should be covered by a rule above. List those that are not, and why. Otherwise write "None".

{None}
