# {Feature}: problem

Status: draft | in review | approved
Next: [behavior](2-behavior.md) · [decisions](decisions.md)

## Summary

{Two or three sentences: who has the problem, what happens to them, and what will be different.}

**Please check:** {The one to three points where the reviewer's judgment matters most, with the IDs of open questions.}

## Problem

> Describe one concrete case from start to finish. Do not mention the solution.

{What someone tries to do, what happens instead, and what it costs them.}

## Current state

> Only what bears on this problem. Tag the facts and link the code. Leave out the diagram if the table says it all.

{How the application handles this today.}

```mermaid
sequenceDiagram
    actor User
    participant UI
    participant API
    User->>UI: does something
    UI->>API: request
    API-->>UI: response
```

| Part | What it does today | Where |
| --- | --- | --- |
| {Part} | {Behavior} [C] | {path/to/file} |

**What gets in the way:** {The existing behavior or limits that cause the problem or restrict the solution.}

## Terms

> Words with a specific meaning here. Use the names the code already uses, and point out where the code and the business differ.

| Term | Meaning |
| --- | --- |
| {Term} | {Meaning} |

## Requirements

> State results that someone can observe, without saying how they are achieved. "Source" is a person, a ticket, or "assumed".

| ID | Requirement | Source |
| --- | --- | --- |
| R1 | {What must be true} | {Source} |

## Constraints

> Limits the solution has to respect: performance, compatibility, security, deadlines, existing data.

- {Constraint, and where it comes from}

## Scope

**In:**

- {Item}

**Out:**

- {Item, and why or until when}

## Assumptions

> What this document takes as true without proof. If being wrong would change the scope, make it an open question instead.

| Assumption | If it is wrong |
| --- | --- |
| {Assumption} | {Consequence} |
