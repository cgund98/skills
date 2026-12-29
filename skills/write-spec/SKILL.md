---
name: write-spec
description: Write a spec, as design documents that an architect reviews before any code is written, covering the problem, business rules, edge cases, architecture, and technical details. Use this when the user asks for a spec, design doc, technical design, RFC, or requirements, wants to plan or think through a feature or a non-trivial bugfix before building it, or returns with feedback or approval on such documents. Picks a short or long version, and stops for review at each step. To find holes in a spec that exists, use review-spec.
---

# Write spec

Write documents that let an architect understand and steer the work before it is built. They are for a person to review, so the reader's time is the thing to save. A short document with the right question in it is better than a complete one.

Do not write or change product code while using this skill, also not when the design is approved. Building it is a separate request.

## Files

| File | Read it |
| --- | --- |
| [templates/README.md](templates/README.md) | First, every time. It has the test for short or long, the size and splitting rules, and the conventions for IDs, evidence, and diagrams |
| `templates/short/`, `templates/long/` | Each template right before you write that document |
| [modeling.md](modeling.md) | Only when the test under "Does it need a model" in the templates README says to model a flow |
| `examples/last-call-line/` | Before your first short document, to see the level of detail |
| `examples/background-deletion/` | Only for the long version: the one document that matches what you are about to write |

## 1. Find out where things stand

Look for documents of this feature that exist already. If there are some, read their `Status` lines and the open questions, and go on from there with [After a review](#4-after-a-review).

Otherwise read the request, the project's instructions (`AGENTS.md`, `CLAUDE.md`), its documentation, and the code that is involved. Follow the real path through the code, from what the person does to what is stored. Most wrong designs start from a wrong idea of today's behavior. That includes the request: if something in it turns out to be only partly true, say so in the problem document and in your message.

Ask the user before drafting only if you cannot tell what the problem is. Everything else becomes an open question in the document, with a recommendation, where they can answer it in context.

**Where the documents go:** where the project says that specs go. If it says nothing, `docs/design/{feature}/`. Name the folder after the feature, in a few words with dashes. If Git ignores that place, tell the user, because the documents will not show up in a pull request.

## 2. Pick the version

Apply the list under "Which version" in the templates README. Tell the user which one you picked and which line of the list decided it, in one sentence, and go on. If a flow needs a model, say which one. For the short version, say that no line applies, and name the closest one if it was a near miss. They can object at the first review. If they asked for a version, use that one.

The choice is not final. When a short design turns out to need the long version, stop and say what you found.

## 3. Draft, then stop

Write one step, then end your turn. The next document builds on this one, so a mistake found now costs one document and not four.

| Version | Step | Write | Go on when |
| --- | --- | --- | --- |
| Short | 1 | `1-problem.md`. If it has no open questions, also `2-technical.md` | The user approves |
| | 2 | `2-technical.md`, if it is not written yet | The user approves |
| Long | 1 | `1-problem.md` and `decisions.md` | The user approves |
| | 2 | `2-behavior.md` | The user approves |
| | 3 | `3-architecture.md`. If a flow needs a model, build and run it first, as [modeling.md](modeling.md) says | The user approves |
| | 4 | `4-technical-design.md`, with the contracts between the parts | The user approves |
| | 5 | The documents in `technical_docs/`, together. Skip this if there is only one part | The user approves |

While you write:

- **Separate what you know from what you assume.** Tag facts with their evidence. Open the file before you tag something `[C]`.
- **Do not decide for the user in silence.** A choice that they might make differently is an open question, or a decision marked "Agent" that they can object to. Choices without consequences need neither. Write each one down in one place, and refer to its ID elsewhere.
- **Ask each question when it matters.** You will find questions about later documents early. Record them with what they block, so that nothing is lost, and ask now only those that block the next document or could change the scope.
- **Look for what is missing.** Go through the edge cases that the template lists, and fill in every cell of a state table. An empty cell is a question that you found early.
- **Remove what is left of the template:** quoted guidance, `{placeholders}`, and sections that do not apply.
- **Write plainly.** If the `write-human` skill is available, follow it. Where the two differ, such as on bold labels, the templates win.

Before you stop, check that:

1. Every ID that is used is defined, and every link leads somewhere.
2. Every rule and edge case from earlier documents is covered, or named as not covered.
3. The documents do not contradict each other. If you learned something that changes an earlier one, change that one too and say so.
4. If a flow needs a model, the "Model" section says what was run and what was left out.
5. Each document is within the size in the templates README. If not, cut, and then split.
6. "Please check" names the points where you are least sure, or where a mistake costs most.

Set `Status: in review`. Only the user approves a document. `decisions.md` has no status, because it is never finished before the design is.

### What to say when you stop

Keep it short, because the document has the rest:

- The version and the reason, the first time
- The open questions that have to be answered now, each with your recommendation, so that they can be answered in the reply
- What the model changed in the design, if there is one, or that it was not run
- What you found that the user would not expect, such as another bug, a workaround, or documentation that is wrong. Leave out what is only a detail of the design

End by asking for approval or changes, and name what comes next. If questions are open, say that approving accepts your recommendations.

### List the files, every turn

End every message to the user with the spec's files, also when you only answered a question or changed nothing. Put the list right before the closing question, or last if there is none:

```markdown
- [docs/design/refunds/2-behavior.md](docs/design/refunds/2-behavior.md): in review, changed
- [docs/design/refunds/decisions.md](docs/design/refunds/decisions.md): Q3 is open
```

Some programs open Markdown links, and others only recognize a path in the text. This form works in both:

- One file per bullet, with the path as both the text and the target of the link. No backticks around it, and no short name in its place.
- Paths start at the working directory of the session, not at the spec's folder. Use the absolute path for a file outside of it. In the target, write a space as `%20`.
- Link files, not folders, and only files that exist.
- After the link, say in a few words why to open it: its status, and whether it changed in this turn.

List what you wrote or changed in this turn first, then what waits for review or has an open question. Leave out approved documents that did not change, unless your answer is about them. If nothing is left, list the document that comes closest to what was asked. If no file exists yet, leave out the list.

## 4. After a review

Work out what the reply is:

| The user | Do |
| --- | --- |
| Approves | Set `Status: approved`. Record the recommendation for each question that was asked and not answered as a decision, with "recommendation accepted". Then write the next step |
| Answers questions | Record each answer as a decision, with who made it, and update what depends on it. If they also said to go on, treat it as approval. If not, ask |
| Wants changes | Make them, say what else changed because of them, and stop again |
| Changes something in an approved document | Set that document, and later ones that depend on it, back to `in review`. Say which ones |

An answer to one question does not approve the document, unless it was the only thing open and the user says to go on.

When the last document is approved, say that the design is complete, name the first step of the work, and stop.
