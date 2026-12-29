# Model check

A small model of one flow, run by [FizzBee](https://github.com/fizzbee-io/fizzbee), which tries every order of events within the limits you set. It finds the edge cases that come from order: a late answer, a crash between two steps, two people at once.

Read this only when the test under "Does it need a model" in the [templates README](templates/README.md#does-it-need-a-model) says to model. The model is part of the architecture step, because the parts and the owners of the data are known by then, and the contracts are not fixed yet.

It checks the design and not the code, and only what is in the model. Call it a model check. Do not call it a proof or verification.

## Before you start

Look for the tool with `command -v fizz`. If it is missing, ask the user whether to install it, and ask early: in the message that hands over the behavior document, so that the question costs no extra round. These are the commands on macOS, and the [releases page](https://github.com/fizzbee-io/fizzbee/releases) has the other downloads:

```bash
brew tap fizzbee-io/fizzbee
```

```bash
brew install fizzbee
```

An approval of the document that does not mention the tool is not a yes to installing it. Without the tool, go through [How to do it](#how-to-do-it) by hand: list the orders of events that could break each rule, and the guard against each. Write "Not run" in the "Model" section, and say so in your message.

Read the [language reference and gotchas](https://github.com/fizzbee-io/fizzbee/tree/main/examples/references) before writing your first model. [deletion.fizz](examples/background-deletion/models/deletion.fizz) is a complete one to start from.

## What goes in

Model one flow from start to end, and not the whole feature.

| Part | Include | Leave out |
| --- | --- | --- |
| Person | What changes data, and leaving, retrying, and quitting | Clicks that change nothing |
| Client | Drafts, last confirmed values, timers, and what the page claims, such as "Saved" | Layout, components |
| Network | Requests and answers under way: in any order, lost, refused, or applied with the answer lost | Real timing |
| Server | Stored data, as the API shows it | Database internals, unless a hop between services matters |
| Others | A second window, computer, or job | |

Also record **what the person meant**, such as the text they typed last or the losses they agreed to. The real application has no such record. Comparing it with what is stored is how the model notices that something was lost in silence.

Keep it small: two or three items, two or three values, and a limit on how often each thing happens.

## How to do it

1. **Take the rules** from the behavior document that must hold in any order. Each becomes an `always` assertion with its ID in a comment.
2. **Model the design as it is written,** including what can fail. Everything between two waits is one `atomic action`. Give each guard a constant that turns it on or off.
3. **Run it.** For each broken rule, write down the order of events, add a guard, and run it again. The next cause often hides behind the first.
4. **Check that it can succeed.** Add an `exists` assertion for each outcome that matters. Without them, a model in which nothing happens passes too.
5. **Turn off one guard at a time.** If nothing breaks, the guard may not be needed, or the model lacks the reason for it. Find out which.

Fix the design, not the model. If the only fix is to allow what a rule forbids, the rule may be wrong. When that rule is in an approved document, set the document back to `in review` and ask.

## What to write down

Fill in "Model" in `3-architecture.md`. The reviewer reads that section and not the model, so it has to make sense alone.

- **Guards** get IDs, `G1` and on. Races and tests in the technical design refer to them.
- **Report only what changes the design** or needs a decision. A model can report dozens of problems, and most repeat each other or cannot happen.
- **Check each problem against the documents, and the code if it exists.** A trace can come from a mistake in the model.
- **A problem that you cannot settle** is an open question.

Each broken order also becomes a test in the technical design. A model that passes says nothing about the code.

## Where the model goes

In `models/` beside the design documents, named after the flow. It shares their fate: if the documents are committed, so is the model. If they are not, it is not either. A repository's own instructions about models win over this.

When the design changes later, change the model and run it again.

## Traps

- FizzBee writes files next to the model and into `out/`. Run it on a copy in a temporary directory, so that only the `.fizz` file ends up beside the documents.
- To change a constant for a run, edit it in a copy. `--preinit-hook` does not change constants that are used inside a function.
- `require` turns an action off when its condition is false. It does not check anything.
- A failed run stops at the first broken rule. Others can be broken too.
- The exit code is 0 even when a rule is broken (v0.6.2). Look for `PASSED` or `FAILED` in the output.
- Put a time limit on each run, because the number of states grows quickly. If it does not finish, lower the limits, and write down which ones you used.
- `max_actions` cuts off long runs in silence. Limit each action with a counter, so that the model ends by itself.
- `fizz install-skills` writes to `~/.claude/skills`. Do not run it unless the user asks.
