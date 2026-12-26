---
name: bs-audit
description: Audit the whole Bluesky presence from your own counts and eyes: profile, rhythm, feeds, starter packs, safety and dead weight. Use monthly, before a plan, or when growth feels hollow.
---

# bs-audit

An audit compares the account to its own promises: the bio's rhythm, the starter pack's promise, the feed's rules, the free line. Counts are yours, dated, and small samples are named small. The output is decisions, not a report card.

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

- Post counts by type for the period, counted by you
- Profile, pinned post and bio as they stand
- Feeds and starter packs you run or sit in
- Safety and moderation log for the period

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Run `tools/analytics.py` on your counts: which surfaces earn replies, which earn silence, whether scores predicted anything for you.
2. Check promises against reality: bio rhythm, pack contents, feed rules, free line. Each gap is a fix or a promise rewrite.
3. Read your last twenty posts as a stranger. Mark announcement grammar, missing alt text, bait you would mute in others.
4. Review dead weight: rituals nobody joins, lists nobody maintains, labelers never reviewed. Retire or revive, deliberately.
5. End with three decisions maximum, owned and dated. An audit with twenty actions changes nothing.
6. Score the audit brief itself for honesty: sample sizes stated, no invented benchmarks.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Findings with counted evidence
- Three decisions, owned and dated
- Scores with weakest component fixed

## Example

Example finding: "Threads earn replies; link posts earn silence (14 posts counted). Decision: link posts become thread-final posts for a month, then recount."

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Auditing against a bigger account's numbers. Your baseline is the only honest one.
- Counting likes and ignoring replies, mutes and unfollows.
- Findings without decisions, or decisions without owners.
- Hiding small samples inside confident language.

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
