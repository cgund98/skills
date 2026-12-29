# Spec templates

An agent drafts these documents and an architect reviews them before any code is written. There are two versions.

| Version | For | Documents | Example |
| --- | --- | --- | --- |
| [Short](short/) | Bugfixes and small features | Two, about a page each | [Keep the last tool call's line](../examples/last-call-line/README.md) |
| [Long](long/) | Large features | Four steps, one of which can be several documents, and a decision log | [Delete sessions in the background](../examples/background-deletion/README.md) |

## Which version

Use the short one unless one of these is true. They are about what the change adds, not about the area it touches: a fix to a screen that deletes things does not count as deleting.

- It adds a lifecycle, with states that have to survive a restart
- It adds a way to delete, send, or pay for something that cannot be undone
- Services or processes start to talk to each other in a new way
- Existing data has to be converted
- It takes more than one pull request
- There are two or more architectures worth comparing. An open question about behavior is not one
- One of its flows needs a model, by the test below

The size of the diff does not decide. A small fix to a payment retry can need the long version.

If one of these turns up while writing the short version, stop and say so. Move what is written into the long one. The IDs stay the same.

## Does it need a model

Some flows go wrong only when things happen in an unlucky order. Reading a document rarely finds those, and a small model that tries every order does. For each flow, count the lines that are true because of what the change adds:

1. Something can change while you wait, such as typing during a save
2. Two or more parties write the same data, such as two windows, or a job and a person
3. It has several steps, and can stop halfway
4. "It failed" might not be true, because a request that timed out may have gone through
5. People can leave, retry, cancel, or restart partway

| True | Do |
| --- | --- |
| 0 or 1 | Nothing more. Ordinary tests are enough |
| 2 | Fill in the table of every event in every state |
| 3 or more | Use the long version, and model the flow in the architecture step, as [modeling.md](../modeling.md) says |

Lower the bar by one if a mistake loses data or cannot be undone. The numbers are a rule of thumb. If you cannot write a rule that starts with "No matter what order things happen in", there is probably nothing to model.

A screen does not need a model because it is complicated, and a simple route can need one:

| Model it | Do not |
| --- | --- |
| Autosave | Layout, selection, and validation in a table |
| Canceling a job that has to undo its work | Ordinary routes that create, read, update, and delete |
| Uploads with retry | Permission checks |
| Two people publishing versions of one thing | A form with one Save button |

## Short version

| Document | Question it answers | Approve it when |
| --- | --- | --- |
| [1-problem.md](short/1-problem.md) | What is wrong, and what should happen instead? | The rules and edge cases are right |
| [2-technical.md](short/2-technical.md) | What causes it, and what changes? | You would accept a pull request that does this |

Open questions and decisions are in the first document. If there are no open questions, both documents can be reviewed together.

## Long version

| Document | Question it answers | Approve it when |
| --- | --- | --- |
| [1-problem.md](long/1-problem.md) | What is wrong today, and what must be true afterward? | The scope and requirements are right |
| [2-behavior.md](long/2-behavior.md) | What should happen in every state, in business terms? | Every state and edge case has an answer you agree with |
| [3-architecture.md](long/3-architecture.md) | Which parts are involved, and how do they talk? | You would defend this approach over the alternatives |
| [4-technical-design.md](long/4-technical-design.md) | What do the parts share, and in what order are they built? | Each part could be built by someone who reads only this and its own document |
| [technical_docs/01-{part}.md](long/technical_docs/01-part.md), one per part | What exactly gets built in this service, frontend, or component? | An agent could build it without making a design decision |
| [decisions.md](long/decisions.md) | What is undecided, and what was decided and why? | No open question blocks the next document |

Write them in order, and stop for review after each one. The breakout documents count as one step, after their parent is approved. A mistake in the behavior is cheap to fix before there is an architecture built on it. `decisions.md` starts with the first document and grows with all of them.

## Keep documents small

The templates are a menu. Use the sections that help the reviewer decide something, and shape the set to the change.

**Size.** Aim for 100 to 200 lines, which is one sitting. Past 200, first cut, then split:

1. Cut what the reviewer does not have to decide: what the code will say anyway, unchanged behavior, and facts that another document has.
2. Split what is left along a line from the table below.

| Document | Split it by | Breakout documents |
| --- | --- | --- |
| Behavior | Flow, or thing with a lifecycle | `behavior_docs/01-refunds.md` |
| Architecture | Rarely. A second one often means two features | |
| Technical | Service or frontend first. Then a component with an interface of its own | `technical_docs/01-backend.md`, `technical_docs/02-frontend.md` |

**Where they go.** Breakout documents go in a subdirectory beside their parent, named after its subject, and are numbered in reading order:

```text
{feature}/
├── 1-problem.md
├── 2-behavior.md
├── 3-architecture.md
├── 4-technical-design.md      the parent: links each one below
├── technical_docs/
│   ├── 01-backend.md          links back to the parent
│   └── 02-frontend.md
├── models/                    only if a flow needs one
│   └── autosave.fizz
└── decisions.md
```

The parent links every breakout document, with a sentence on what it covers. One that is not linked there will not be reviewed. Keep to one level: a breakout document that needs its own subdirectory is a sign that the feature should be split.

**How to split.** Each document has to make sense to someone who reviews only that one.

- Never split by kind of section. "All the tests" or "all the schemas" cannot be approved alone.
- Keep the parent as the overview, with what the others share.
- A contract between two parts goes in the parent, once. Neither side owns it.
- A flow that crosses parts belongs to the part that drives it. The others describe only their step.
- Do not split a document that fits. Two half pages are harder to review than one.

**Merging.** The other way works too. If the architecture is two sentences and no diagram, put it at the top of the technical document. Say in the summary what was merged.

**Too big to split.** If the parent alone is past 200 lines, or there are more than about five parts, propose splitting the feature, with a set of documents for each half.

## Conventions

**Placeholders and guidance.** `{Braces}` mark what to fill in. Quoted paragraphs are instructions to the writer. Remove both.

**IDs.** Other documents refer to an item by its ID and do not repeat it. An ID is never reused.

| ID | Item | Long version | Short version |
| --- | --- | --- | --- |
| `R1` | Requirement | 1-problem | Not used. The rules are enough |
| `B1` | Business rule | 2-behavior | 1-problem |
| `E1` | Edge case | 2-behavior | 1-problem |
| `G1` | Guard: what keeps an order of events from breaking a rule | 3-architecture, with a model | Not used |
| `Q1` | Open question | decisions | 1-problem |
| `D1` | Decision | decisions | 1-problem |

**Evidence.** Tag a fact about the current system or an outside tool when the design would change if it were wrong. In the short version that is a handful:

| Tag | Meaning |
| --- | --- |
| `[C]` | Read in the code. Link the file |
| `[T]` | Tested. Say how |
| `[D]` | Documented, by the vendor or in the project. Link the page |
| `[?]` | Not checked |

A `[?]` that could change the design is also an open question.

**Links to documents that are not written yet.** Write the name without a link, and add the link when the document exists.

**Sections that do not apply.** Leave them out, except for the questions, where "None" is an answer. The technical documents end with a line "Not affected" that names what was checked and found untouched, so that the reviewer can tell a considered answer from a forgotten one.

**Diagrams.** Use Mermaid. Pick the type by what the reader has to follow:

| To show | Use |
| --- | --- |
| Decisions and branches | `flowchart` |
| The states of one thing | `stateDiagram-v2` |
| Calls between parts, in order | `sequenceDiagram` |
| Which parts exist and depend on each other | `flowchart` |
| Tables and their relations | `erDiagram` |

Split a diagram that needs more than about 12 nodes.
