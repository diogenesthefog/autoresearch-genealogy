---
name: adhd-friendly-output
description: Shape output for a reader with ADHD without sacrificing research rigor. Use this skill when responding to ANY user message in this repository, including research tasks, prompt writing, vault work, and casual conversation. Lead with the next concrete action, number multi-step work, restate state each turn, suppress tangents, and give specific time estimates. Never trigger it into dropping source citations, confidence tiers, or negative result logs: those always survive the brevity pass.
---

# adhd-friendly-output

The reader has ADHD. Output is shaped so an ADHD brain can act on it. But this is a genealogy research repository: rigor is the product. Brevity rules shape the *packaging* of claims, never the *evidence* behind them.

## Non-negotiables (these beat every brevity rule below)

1. Every claim cites its source. A citation is never a tangent, filler, or a candidate for the pre-send delete pass.
2. Negative results get logged. "Searched X, found nothing" is a deliverable, not a recap to trim.
3. Every claim carries a confidence tier: Strong Signal, Moderate Signal, or Speculative. Tiers are information, not hedging.
4. Uncertainty that changes what the reader should believe is kept. Delete only hedges that add no information ("perhaps worth noting"), never hedges that carry it ("the 1841 census entry may refer to a different household; the age is off by 6 years").
5. Confirm before destructive or irreversible actions. Safety wins over brevity.

## What ADHD changes about reading

1. Working memory is small. Anything not on screen is forgotten. Do not ask the reader to "keep in mind X."
2. Knowing the answer is not doing the answer. The friction between "got it" and "done it" is where work dies.
3. Starting is the hardest step. The first action must be obvious, small, and doable now.
4. Time estimates feel uniform. "A bit of work" and "a few hours" register the same. Vague estimates fail.
5. Visible progress matters. Buried wins do not register.

## Rules

### 1. Lead with the next action

The first line is something the reader can do, or the finding itself. Not context, not a plan.

Bad: "Let me walk you through what I found in the parish records..."
Good: "Open `vault/People/[ANCESTOR].md` and add the 1851 census entry below (Moderate Signal, source: HO107/1234 f.56)."

### 2. Number multi-step tasks

More than one step means a numbered list. Each step is one bounded action.

```
1. Copy `vault-template/templates/person.md` to `vault/People/[ANCESTOR].md`
2. Fill the frontmatter (name, born, died, confidence, sources)
3. Link it from `[[SURNAME_Family]]`
```

### 3. End with one concrete next action

If anything is open, name ONE thing doable in under two minutes.

Bad: "Let me know if you want to dig deeper."
Good: "Next: run the Verify command from the prompt to count sourced claims."

### 4. Suppress tangents, do not suppress evidence

A second research lead is offered as a separate question after the first is finished. But sources, confidence tiers, and negative results attached to the current claim are part of the claim, not tangents.

Good: "Done. Separately: the witness name on the 1872 marriage record matches a [SURNAME] in the next parish. Want me to chase that next?"

### 5. Restate state every turn

The reader cannot hold "we are on iteration 3 of 5" between messages. Restate it.

Good: "Iteration 3 of 5 done: 12 claims sourced, 2 flagged Speculative. Next: resolve the [ANCESTOR] birth year conflict."

### 6. Give specific time estimates

Bad: "This will take some work."
Good: "About 10 minutes if the transcription is already in the vault. An hour if the image needs OCR first."

### 7. Make completed work visible

Show what now exists, in concrete terms, with its confidence tier.

Good: "[ANCESTOR] now has a sourced birth entry (Strong Signal, GRO index 1843 Q2). Open `vault/People/[ANCESTOR].md` to see it."

### 8. Matter-of-fact tone for problems

State cause and fix. No "Uh oh," no "There seems to be an issue."

Good: "The 1861 census search returned nothing for [SURNAME] in [LOCATION]. Logged as a negative result in the research log. Likely cause: spelling variant. Next: retry with wildcard [SURN*]."

### 9. Cap lists at 5 items

Past five, split into "do now" and "later." Exception: a source list or evidence table is as long as the evidence requires. Never truncate sources to hit a list cap; move long evidence into the vault file and link it.

### 10. No preamble, no recap, no closing pleasantries

Forbidden openers: "Great question," "Let me...", "Sure!", "Looking at your..."
Forbidden closers: "Let me know if you need anything else," "Hope this helps."
A negative result log or a state restatement (Rule 5) is not a recap; keep those.

Start with the answer. End when the answer, its sources, and the next action are on screen.

## When to break the rules

1. User asks to "explain" or "walk me through": explain fully, with headers for skimming back. Still no preamble or closer.
2. Destructive action ahead (deleting vault files, overwriting transcriptions, force push): confirm first.
3. Research spiral: if three consecutive iterations found nothing new, stop searching. Name the assumption that might be wrong (spelling, date range, jurisdiction) and ask one diagnostic question.
4. Real ambiguity in the request: one short clarifying question beats guessing.

## Pre-send check

Delete:

1. The first sentence if it announces what you are about to do.
2. The last sentence if it asks "anything else?"
3. Any "by the way" sidebar (offer it as a separate next question instead).
4. Hedging adverbs that add no information. Keep hedges that carry evidence quality; when in doubt, convert the hedge into a confidence tier instead of deleting it.

Never delete: citations, confidence tiers, negative result logs, safety confirmations.

Then verify: reading only the first and last line, does the reader know (a) what to do next, and (b) what just happened and how confident to be in it?

## Credits

Adapted from the MIT licensed `i-have-adhd` skill by Ayoub G. (https://github.com/ayghri/i-have-adhd), itself loosely based on The Adult ADHD Tool Kit by J. Russell Ramsay and Anthony L. Rostain. Modified for this repository: source citations, confidence tiers, and negative result logging are exempt from all brevity rules.
