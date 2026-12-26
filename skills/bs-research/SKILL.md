---
name: bs-research
description: Learn what your Bluesky niche wants from material you collect yourself: replies, questions, mutes and feed behaviour, counted by hand. Use before planning, launching, or copying a neighbour's format.
---

# bs-research

Bluesky research done honestly is small and close: your own replies, the questions newcomers ask, the posts your feeds reward, counted by hand and dated. No scraping, no harvested handles, no invented benchmarks. This skill turns that material into decisions.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/competitors.md`
- `shared/brand-memory/content-pillars.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- Replies and questions you collected, with dates
- Your own post counts, by type
- Feeds and starter packs you observed, and what recurred
- The decision this research must inform

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. State the decision first. Research without a decision is scrolling with notes.
2. Sort collected replies by the need underneath: learn, belong, buy, vent, show off. Count each pile; the counts are yours and dated.
3. Read neighbour accounts by hand for shape, not numbers: what they post, what earns replies, what you would never copy.
4. Name what would change your mind, then look for it specifically in the material.
5. Write findings as decisions with evidence attached: do more of this, stop that, test the other.
6. Flag small samples as small. Three replies is a hint, not a finding.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Findings as decisions, each with its counted evidence
- Sample sizes stated plainly
- Scores for the research brief

## Example

Example finding: "Of 41 replies collected in two weeks, 26 asked for the firing log template. Decision: pin the template post; stop teasing it." Counted, dated, actionable.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Scraping feeds or harvesting follower lists. Hand-collected or it does not happen.
- Treating one loud account as the niche. Count piles, not volume.
- Copying a neighbour's format without their audience, hours or history.
- Research that ends in observations instead of decisions.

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
