---
name: bs-feed
description: Design or judge a Bluesky custom feed: its promise, inclusion rules, and honest maintenance. Use when building a feed for a niche, choosing feeds to serve, or wondering why a feed feels wrong.
---

# bs-feed

Custom feeds are Bluesky's shelves: anyone can build one, readers pin the ones that keep their promise. A feed is a promise about what will and will not appear. This skill writes that promise precisely, then the rules that keep it, then the maintenance that keeps it honest.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/content-pillars.md`
- `shared/brand-memory/competitors.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The niche and the reader the feed serves
- What belongs, stated as testable rules
- What must never appear, and why
- Who maintains it, and how often

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Write the promise in one sentence a reader could repeat: who it is for, what appears, what never does.
2. Turn the promise into inclusion rules a stranger could apply: keywords, accounts, post shapes, language, alt text required or not.
3. Decide the failure modes: spam, dunking, off-topic drift, one loud account flooding. Each gets a rule or a named human decision.
4. Plan maintenance: review rhythm, how accounts ask in or out, how rule changes are announced in the feed itself.
5. Judge existing feeds the same way before serving or pinning them: promise, rules, maintenance, owner.
6. Score the feed brief with `tools/content_scorer.py --type feed`.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Feed promise, one sentence
- Inclusion and exclusion rules, testable
- Maintenance plan, and scores

## Example

Promise: "Working potters sharing firing logs, glaze tests and studio process. No sales posts, no dunking, alt text required." Rules follow from the sentence; anything the sentence cannot decide is a maintenance decision, named as such.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- A feed named for a niche but filled by keyword accidents. Rules before launch.
- Quietly changing what a pinned feed contains. Announce changes where readers will see them.
- Building a feed to promote your own posts. Readers unpin shelves that are advertisements.
- No removal path. Accounts and readers both need one.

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
