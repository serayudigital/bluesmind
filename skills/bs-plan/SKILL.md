---
name: bs-plan
description: Build a Bluesky plan sized to real hours: pillars, rhythm, feeds to serve, starter packs to maintain, and a stop list. Use when posting is random, exhausting, or all announcement and no conversation.
---

# bs-plan

A plan that assumes daily genius collapses by Thursday. This skill sizes the rhythm to the hours that exist, names the feeds and niches being served, and protects reply time, because on Bluesky replies are where followings actually form.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/voice.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/content-pillars.md`
- `shared/brand-memory/products.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- Real hours per week, honestly
- The pillars and the niche or feeds served
- Current rhythm and where it hurts
- Offers or launches on the horizon, with dates

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Audit the last stretch by hand or with `bs-analytics`: which posts earned replies, which earned silence.
2. Set the rhythm the hours can hold: posts, threads, quote curation and reply time as separate budget lines.
3. Map pillars to surfaces: which pillar is a post, which is a weekly thread, which is curation.
4. Name the feeds served and what each feed's readers expect. A plan without shelves is a diary.
5. Write the stop list: formats, topics or habits being retired, and what replaces them.
6. Score the plan draft with `tools/content_scorer.py --type generic` for clarity and restraint.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Weekly rhythm with hours attached
- Pillar-to-surface map
- Stop list, and scores

## Example

Example shape: three posts and one thread a week, twenty minutes of replies after each, one quote curation on Fridays, starter pack reviewed monthly. Sized to two hours, not to ambition.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Planning reach instead of rhythm. Reach is an outcome; rhythm is a decision.
- No reply budget. Posting into a river you never swim in reads as broadcast.
- Copying a bigger account's cadence with a tenth of their hours.
- A plan with no stop list just adds weight.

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
