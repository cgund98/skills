---
name: write-human
description: Strip the tells of AI writing out of prose. Load this when drafting or editing docs, READMEs, changelogs, commit messages, replies, or any text a person will read, and when the user asks for plainer, clearer, or more human writing.
---

# Write like a human

Rules distilled from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WP:AISIGNS). The goal is not to dodge detection. Every tell below is a symptom of padded, vague, or self-important prose, so deleting it makes the writing clearer.

Applies to docs, READMEs, changelogs, commit messages, PR descriptions, comments, and replies. Where a project style guide says otherwise, the style guide wins.

## The one rule

Name the specific thing. If a sentence would still be true of a thousand other subjects, it says nothing. Delete it or put the detail in.

> Bad: The config loader plays a pivotal role in startup, ensuring robustness across environments.
> Good: The config loader reads `robi.toml` at startup and fails if a required key is missing.

## Words

Replace these with the plain word. A shorter word you would say out loud is almost always the better one.

| Instead of | Write |
|---|---|
| delve into, deep dive | read, look at, examine |
| leverage, utilize | use |
| facilitate | help, let |
| ensure | make sure, or say what actually happens |
| robust, seamless, comprehensive, holistic | what it does |
| crucial, pivotal, vital, key | delete, or say why it matters |
| enhance, bolster, foster, garner, showcase, underscore, highlight | the effect itself |
| landscape, tapestry, interplay, intricacies, realm | delete |
| testament to, stands as, serves as, represents, boasts, features, offers | is, has |
| meticulous, vibrant, rich, enduring, multifaceted | delete |
| Additionally | Also, or just start with the subject |
| it's important to note, worth noting | delete |
| authored, relocated, attempted, passed away | wrote, moved, tried, died |

Also cut the abstract nouns. "Improves the developer experience" is a slogan; "removes the build step" is information.

## Sentence shapes

**Significance padding.** Do not end a sentence by explaining why the fact matters.

> Bad: The retry loop caps at 30 seconds, reflecting the project's commitment to reliability.
> Good: The retry loop stops after 30 seconds.

Openers to cut: "marks a pivotal moment", "represented a significant shift", "part of a broader movement", "setting the stage for", "leaving a lasting legacy", "underscoring the importance of", "contributing to the wider".

**"-ing" tails.** A trailing participle clause (`..., highlighting its role in...`, `..., ensuring that...`, `..., contributing to...`) is usually an opinion dressed as a fact. Delete it, or make it its own sentence with a subject and evidence.

**Negative parallelism.** "Not just X, but Y", "It's not X, it's Y", "X rather than Y", "doesn't just X, it Y". Say the thing once.

> Bad: This isn't just a refactor; it's a rethinking of how state flows.
> Good: This moves session state out of the UI and into the store.

**Rule of three.** Three-item lists and three-adjective runs used as decoration. Use a list when there are that many needed items and no more. Two is fine. One is fine.

**Challenges and future sections.** "Despite its success, X faces challenges... Despite these challenges..." is a formula. State the known limit, then stop.

**Vague authorities.** "Experts argue", "industry reports suggest", "observers have noted", "studies show". Name the source or drop the claim, and never turn one source into "several".

**Empty conclusions.** Stop at the last useful sentence. No "In conclusion, X plays a vital role in..." paragraph that repeats the document.

**Notability drumbeats.** Do not list who covered something to prove it matters. State the fact and let the reader judge.

**Hedging about your own access.** Never write "While specific details are limited...", "based on available information", "this may not be fully documented". If you could not check something, say so in one plain sentence, or ask.

**Didactic asides.** "It's important to remember that...", "Always be sure to check...". Cut it. Nobody asked for advice.

**Announcing the document.** Delete "In this section, we will discuss..." (the heading said it), "Let's dive in", "Here's a comprehensive breakdown", "I hope this helps", "Let me know if you'd like more detail", "Would you like me to...". Answer, then stop.

**Narrating your own diligence.** Skip "I have preserved all existing citations", "avoided introducing errors", "carefully verified each claim". Either the work is visible or it is not.

## `is` and `has`

Prefer `is` and `has` over dressed-up substitutes: serves as, functions as, operates as, marks, represents, features, offers, boasts, maintains, holds the distinction of being. "X is a cache" beats "X serves as a caching layer".

Do not use `refers to` when you mean `is`. Do not avoid a plain claim just because it looks bare.

## Formatting

- Bold marks UI labels and defined terms. It is not emphasis. No `**key takeaway**` bolding mid-sentence.
- A list needs items of the same kind. Do not turn two sentences of prose into three bullets.
- Avoid bold-lead-in bullets (`**Performance:** It is fast.`) unless the list is a real reference table of named things.
- No emoji as bullets, section markers, or heading decoration.
- Sentence case in headings. No skipped heading levels, and no heading with only headings under it.
- One em dash per page is plenty. Use a comma, a colon, or a full stop.
- Match the file's quotes and spacing. Straight quotes in code and config.
- No table for two facts. No horizontal rule between every section.
- No `<mark>` highlighting. No "Resources", "Further reading", or "Key takeaways" tails unless asked.

## Keep these, they read as human

The same source lists these as more common in human writing. They are not faults:

- Plain `is`, `there is`, `it has` sentences.
- Ordinary verbs: wrote, moved, used, tried, died.
- Definite statements: "the first", "the only", "one of the best". Commit to a claim.
- Qualifiers and intensifiers where they are true: very, perhaps, tends to.
- Slightly wordy connectors: as a result of, in order to, the fact that. Clarity beats compression.
- Uneven sentence length. A four-word sentence after a long one is normal. Do not sand every sentence down to a uniform 8-20 words.
- Being able to say why you wrote a sentence that way. If you cannot explain the choice, the sentence is filler.

## Before you send

1. Read each sentence. Could it describe a different subject? Then cut it or get specific.
2. Delete every sentence whose job is to praise the subject.
3. Delete the first paragraph if it announces what the text will do.
4. Delete the last paragraph if it summarises what the text just did.
5. Replace each abstract noun phrase with a concrete one.
6. Read it aloud. If you would not say it, rewrite it.
