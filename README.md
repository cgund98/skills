# skills

Skills for Claude Code and Codex, and the reviewer agents that two of them use.

## Skills

| Skill | What it does |
| --- | --- |
| [write-spec](skills/write-spec/SKILL.md) | Drafts a spec as a set of design documents, one step at a time, for review before any code is written |
| [review-spec](skills/review-spec/SKILL.md) | Tries to break a spec's business model and architecture, with several reviewers |
| [review-code](skills/review-code/SKILL.md) | Checks an implementation against its ticket or spec, with several reviewers, and checks again after feedback |
| [write-human](skills/write-human/SKILL.md) | Removes the signs of AI writing from prose |

`review-spec` and `review-code` hand the work to the agents in [agents/](agents/), so install that folder too.

## Install

Clone the repository somewhere permanent. The commands below create symlinks to it, and replace existing links with the same names.

```bash
git clone https://github.com/cgund98/skills.git
cd skills
```

### Claude Code

Run this from the repository root:

```bash
mkdir -p ~/.claude/skills ~/.claude/agents
for skill in "$PWD"/skills/*; do ln -sfn "$skill" ~/.claude/skills/; done
ln -sfn "$PWD/agents" ~/.claude/agents/personal-skills
```

Start a skill with a slash, for example `/review-code`. Claude also picks one up when your request matches its description.

### Codex

Run this from the repository root:

```bash
mkdir -p ~/.agents/skills
for skill in "$PWD"/skills/*; do ln -sfn "$skill" ~/.agents/skills/; done
ln -sfn "$PWD/agents" ~/.agents/agents
```

Start a skill with a dollar sign, for example `$review-code`, or choose one from `/skills`.

Codex defines its own agents in TOML, so it does not register the Markdown files in `agents/`. The review skills tell it to start a general agent that reads the matching file instead. The last command puts those files where the skills look for them.

### Update

Run `git pull` in the clone. If it adds a new skill, run the install commands again.

## Attribution

Most of the agents come from [Han](https://github.com/testdouble/han) by Test Double. See [ATTRIBUTION.md](ATTRIBUTION.md).
