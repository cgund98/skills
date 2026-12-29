# {Feature}: technical design

Status: draft | in review | approved
Previous: [architecture](3-architecture.md) · [decisions](decisions.md)

> This document holds what the parts share. Each part, such as a service or the frontend, has a document of its own in `technical_docs/`, made from [technical_docs/01-part.md](technical_docs/01-part.md). If only one part changes and it all fits in about 200 lines, put its sections here in place of "Parts", and write no other document.

## Summary

{What is built, in a short paragraph.}

**Please check:** {One to three points, with the IDs of open questions.}

## Parts

> One row per document. Someone who knows only that part should be able to review it with this page beside it.

| Part | What changes | Document | Reviewer |
| --- | --- | --- | --- |
| {Backend} | {One sentence} | [technical_docs/01-{part}.md](technical_docs/01-part.md) | {Name or team} |

## Contracts

> Give the full shape and one realistic example of each. Say whether existing clients or consumers keep working.

### API

#### `{METHOD} {/path}`

{What it does, who may call it, and what happens when it is called twice.}

| Field | In | Type | Required | Meaning |
| --- | --- | --- | --- | --- |
| {field} | {path, query, or body} | {type} | {Yes or no} | {Meaning} |

| Status | When | Body |
| --- | --- | --- |
| {2xx} | {Case} | {Type} |
| {4xx} | {Case, with rule ID} | {Error code} |

```json
{}
```

### Events

#### `{event.name}`

- **Published by / when:** {Component} / {After which change, and before or after the commit}
- **Consumed by:** {Component, and what it does}
- **Delivery:** {Can it be lost, repeated, or arrive out of order? What does the consumer do then?}

```json
{}
```

## Failures between parts

> What one part does when another is down, slow, or on an older version. Failures inside a part go in its document.

| What happens | Each side does | The user sees |
| --- | --- | --- |
| {Part A cannot reach part B} | {A: … B: …} | {Message or state} |

## Tests across parts

> Tests inside a part go in its document.

| Covers | Test | Level |
| --- | --- | --- |
| B1, E1 | {What it does and expects} | {API or end to end} |

**Not covered:** {What, and why}

**Not affected:** {What you checked and found untouched}

## Order of work

> Each step can be reviewed and merged on its own, and leaves the application working. Name the part, and say which parts have to be deployed first.

1. {Step, and how to tell it is done}
