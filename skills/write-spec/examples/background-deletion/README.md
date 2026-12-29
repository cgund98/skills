# Example: delete sessions in the background

The [templates](../../templates/README.md) filled in for a real change to Minke, a desktop workbench around agent CLIs: [cgund98/minke#25](https://github.com/cgund98/minke/pull/25).

1. [Problem](1-problem.md)
2. [Behavior](2-behavior.md)
3. [Architecture](3-architecture.md)
4. [Technical design](4-technical-design.md): what the parts share
   - [Backend, sessions](technical_docs/01-backend.md)
   - [Backend, worktrees](technical_docs/02-worktrees.md)
   - [Frontend](technical_docs/03-frontend.md)
5. [Decisions](decisions.md)
6. [Model](models/deletion.fizz), explained in the [architecture](3-architecture.md#model)

**These documents were written after the change was built.** They read as if they came first, so "today" is the code before the change. The behavior, contracts, and failure handling were read in the code. Some reasons were not written down anywhere; those are marked "inferred". Q1 and Q2 in the decisions are gaps found while writing this, and are open in the change as it was merged. Q3 was found by the model, which was written later still, and confirmed by reading the merged code. Nobody has reproduced it in the application.

Links to code before the change point to its parent commit, and links to code after it to the merge commit.
