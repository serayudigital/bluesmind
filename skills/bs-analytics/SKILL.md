---
name: bs-analytics
description: Read your own Bluesky counts back as decisions: likes, reposts, replies, quotes and follows per post, surface and type. Use weekly or monthly, or before changing rhythm.
---

# bs-analytics

Bluesky gives no benchmark for a healthy niche account, and this skill invents none. It compares your rows to each other: which types earn replies, which earn quotes with context, whether higher draft scores actually paid off for you.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/content-pillars.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- A table you filled by hand: date, surface, type, likes, reposts, replies, quotes, follows
- Draft scores beside posts, if you kept receipts
- The decision the reading must inform

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Fill the table by hand from your own posts. No scraping, no harvested numbers, dates on every row.
2. Run `tools/analytics.py` for per-surface and per-type rates, and `tools/swipe.py` to rank collected posts with costs beside winners.
3. Read replies and quotes as the headline, likes as weather. A post with few likes and real replies is doing niche work.
4. Check score-versus-outcome on your own history. If scores do not track outcomes, fix the criteria in dimensions.json, not the posts.
5. Name small samples as small and refuse conclusions they cannot carry.
6. End in one decision: more of this, less of that, test the other, with a recount date.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Rates per surface and type, sample sizes stated
- Score-versus-outcome reading
- One decision with a recount date

## Example

Example reading: "Quote curation earns replies at twice the rate of link posts across 30 counted posts. Decision: Friday quote becomes twice-weekly; link posts fold into threads."

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Treating likes as the score. Replies are where followings form.
- Comparing your counts to a neighbour's. Different niche, hours, history.
- Concluding from three posts. Count more or say less.
- Numbers without dates. Old rows describe an account that may no longer exist.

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
