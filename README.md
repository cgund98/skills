# skills

Skills and agents for Claude Code.

## Skills

| Skill | What it does |
| --- | --- |
| [write-spec](skills/write-spec/SKILL.md) | Drafts a spec as a set of design documents, one step at a time, for review before any code is written |
| [review-spec](skills/review-spec/SKILL.md) | Tries to break a spec's business model and architecture, with several reviewers |
| [review-code](skills/review-code/SKILL.md) | Checks an implementation against its ticket or spec, with several reviewers, and checks again after feedback |
| [write-human](skills/write-human/SKILL.md) | Removes the signs of AI writing from prose |

The review skills start the agents in [agents/](agents/), so install both folders.

## Attribution

These agents are unmodified copies from [Han](https://github.com/testdouble/han) by Test Double, at commit [`46e5499`](https://github.com/testdouble/han/tree/46e5499d0769048d8380b8890863be2d1f297c4a/han-core/agents):

`adversarial-security-analyst`, `adversarial-validator`, `behavioral-analyst`, `concurrency-analyst`, `data-engineer`, `devops-engineer`, `software-architect`, `structural-analyst`, `system-architect`, `test-engineer`

`review-spec` and `review-code` adapt Han's independent check of findings, its limits on what counts as a finding, and its test for work that is not needed yet.

Han is copyright 2026 Test Double, Inc. and used under the MIT license, which is in [licenses/han-MIT.txt](licenses/han-MIT.txt).
