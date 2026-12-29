# {Change}: problem

Status: draft | in review | approved
Next: [technical](2-technical.md)

> About one page. Write it for someone who knows the product and not the code.

## Problem

> For a bug: what someone does, what happens, and what should happen, with a workaround if there is one. For a feature: what they cannot do today, and what it costs them.

{Two to five sentences, with one concrete case.}

**Please check:** {The one point where the reviewer's judgment matters most, or an open question.}

## Rules

> What must be true afterward, one rule per row, each true or false on its own. Write "The same" where today's behavior has to survive the change.

| ID | Rule | Today |
| --- | --- | --- |
| B1 | {What should happen} | {What happens instead} |

## Flow

> If needed: only when there are more than two branches or states. One diagram.

```mermaid
flowchart TD
    start([Something happens]) --> check{Which case?}
    check -->|B1| one[Result]
    check -->|B2| two[Other result]
```

## Every event in every state

> If needed: only when a flow scores 2 in the test under "Does it need a model". Fill in every cell: the next state, "refused", "ignored", or "cannot happen", with the reason. An empty cell is an open question.

| State | {Event 1} | {Event 2} |
| --- | --- | --- |
| {State} | {Result} | {Result} |

## Edge cases

> Consider: missing input, the same thing twice, two at once, stopping halfway, a service that does not answer, data from before the change. List only those that can happen here.

| ID | Case | What happens | Rule |
| --- | --- | --- | --- |
| E1 | {Case} | {Result} | B1 |

## Not included

- {What someone might expect from this change, and why it is left out}

## Questions and decisions

> Questions for the reviewer come first, each with a recommendation. When one is answered, write the answer in its row and give it a D number. Write "None" if there are no rows.

| ID | Question or decision | Recommendation or reason |
| --- | --- | --- |
| Q1 | {Question, with the options} | {Option, and why} |
| D1 | {Decision, and who made it} | {Why} |
