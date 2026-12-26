---
name: bs-human
description: The AI-fingerprint pass for Bluesky text: posts, threads and replies written like the person behind the account. Use when a draft sounds like a press release, or before anything important ships.
---

# bs-human

Bluesky readers are fluent in AI slop and mute it on sight. The fix is not slang sprinkled on top; it is specifics only this account knows, sentences the person would say, and the removal of every phrase in `shared/knowledge/slop.json`. This skill does that pass honestly, and refuses to polish scam or bait drafts.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/voice.md`
- `shared/brand-memory/identity.md`
- `shared/brand-memory/audience.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The draft, exactly as written
- One specific detail only this account would include
- Words from voice.md the account never says

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Run `tools/detector.py` and `tools/humanizer.py` to find slop phrases, uniform sentence lengths and announcement grammar.
2. Replace abstractions with the account's specifics: counted numbers, named shelves, real places in the work.
3. Read it aloud in the person's voice. Any sentence they would never say gets rewritten or cut.
4. Vary rhythm the way the person does: short posts, plain words, the occasional fragment.
5. Refuse drafts that are scam, bait or undisclosed selling. Humanising those is complicity, not editing.
6. Re-score. Human is a component of Brand, not a substitute for the other six dimensions.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Rewritten draft, exact words
- What was cut and why, in one line each
- Scores with weakest component fixed

## Example

Before: "Thrilled to announce our exciting new firing log template, designed to elevate your studio practice." After: "The firing log sheet is free now. It is the one behind every Friday post, shelf column and all."

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Adding typos or slang to fake humanity. Specifics are the humanity.
- Polishing a scam or bait draft into believability. Refuse it.
- Removing the person's real quirks in the name of polish.
- Treating detector output as truth. It flags patterns; the person decides.

## What this skill does not do

- It does not post, schedule or automate anything. It produces
  drafts and scores; the team posts under its own account.
- It does not scrape Bluesky or read a private account.
  Research works from what the user collects by hand.
- It does not predict likes, reposts or growth, and it does not
  promise a result. Scores estimate quality against written
  criteria.

## Files

```
shared/brand-memory/                     the files listed above
shared/guidelines/platform-facts.md      feeds, packs, lists, labelers
shared/guidelines/writing-rules.md       first line, alt text, disclosure
shared/templates/output-receipt.md       the block to print
intelligence/scoring/dimensions.json     the scoring spec, editable
tools/content_scorer.py                  the seven-dimension score
```
