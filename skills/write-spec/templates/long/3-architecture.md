# {Feature}: architecture

Status: draft | in review | approved
Previous: [behavior](2-behavior.md) · Next: [technical design](4-technical-design.md) · [decisions](decisions.md)

> Say which parts there are, what each is responsible for, and how they communicate. Leave fields, signatures, and columns to the technical design.

## Summary

{The approach in a short paragraph, including the one idea that the rest depends on.}

**Please check:** {One to three points, with the IDs of open questions.}

## Overview

> Services, processes, stores, and outside systems. Label each arrow with what is sent and how. Mark what is new or changed.

```mermaid
flowchart LR
    ui[UI] -->|HTTP| api[API, changed]
    api -->|SQL| db[(Database, changed)]
    api -->|starts| job[Background job, new]
    job -->|events| ui
```

| Part | Responsibility in this feature | Change |
| --- | --- | --- |
| {Part} | {What it decides or does} | {New, changed, or unchanged} |

## Communication

> One row for each connection that is new or changed. "If it fails" is what the sender does.

| From → to | What | Transport | Waits for an answer? | If it fails |
| --- | --- | --- | --- | --- |
| {A → B} | {Message} | {HTTP, event, queue, or call} | {Yes or no} | {Retry, report, or drop} |

## Key sequences

> One for the main flow, and one for each flow where the order matters. Show where data is committed and where the user gets an answer.

### {Flow}

```mermaid
sequenceDiagram
    participant UI
    participant API
    participant DB
    participant Job
    UI->>API: request
    API->>DB: store the intent
    API-->>UI: accepted
    API->>Job: start
    Job->>DB: store the result
    Job-->>UI: event
```

## Ownership of data

> Each fact has one owner. Name every copy and cache, and say how it can become stale.

| Data | Owner | Copies | How they catch up |
| --- | --- | --- | --- |
| {Data} | {Part} | {None, or where} | {Mechanism} |

## How the behavior is met

> Group rules that the same mechanism covers. A rule with no part that enforces it is a gap.

| Rules and edge cases | Enforced by | How |
| --- | --- | --- |
| B1, E1 | {Part} | {Mechanism} |

## Model

> Only if a flow needs one, by the test in the templates README. `modeling.md` in the skill says how. Someone who does not open the model has to understand this section.

{Which flow, and which lines of the test are true.} The model is [models/{flow}.fizz](models/{flow}.fizz).

**Result:** {Passes or fails, with which guards, and the number of states. Or "Not run", and why.}

**Limits:** {How many items, edits, and crashes it tries.}

**Left out:** {What the model does not contain, so nobody takes it as checked.}

| ID | Guard | Without it | Breaks |
| --- | --- | --- | --- |
| G1 | {What the design does} | {Order of events that goes wrong} | {B1} |

## Alternatives

> Real options only, including "change nothing" or a smaller change if either would partly work.

| Option | Better at | Rejected because |
| --- | --- | --- |
| {Option} | {Advantage} | {Reason, or D1} |

## Risks

| Risk | Sign that it is happening | Response |
| --- | --- | --- |
| {Risk} | {What we would see} | {What we would do} |
