---
name: bs-quote
description: Quote or repost with context and credit, curating for your niche instead of dunking. Use when sharing someone else's post, adding your experience to theirs, or deciding between quote, repost and reply.
---

# bs-quote

A quote post borrows someone's words and puts your name on the frame. Done well it is curation: your readers get a good post plus the context only you can add. Done badly it is a dunk with an audience. The quoted author can detach the quote, and that right shapes how this skill writes.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/voice.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/competitors.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The post being quoted, and its author
- What you genuinely add: experience, data, disagreement, thanks
- Whether the author would welcome the attention
- Disclosure, if anything commercial rides along

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Choose the shape honestly: reply if it is a conversation, repost if it needs no comment, quote only if your addition is the point.
2. Write the addition first, in your voice, inside 300 characters. Credit the author by name when they are not obvious from the quote card.
3. Check the dunk test: if the author read your quote, would they feel curated or used? If used, reply privately or skip.
4. Remember detach: write so the quote still reads fairly if the original is detached later.
5. Score with `tools/content_scorer.py --type quote`.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- The quote text, exact words
- Why quote beat reply and repost here, in one line
- Scores with weakest component fixed

## Example

Quoting a glaze chemist's test tiles: "These are the tiles behind our shelf fix. We fired the same clay one shelf lower and the crawling stopped. Full log in the thread below, credit to the original tests." Addition, credit, no dunk.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Quote-dunking a small account for your larger audience. That is the fastest mute in a niche.
- Adding "this" or an emoji and calling it curation. Repost instead.
- Quoting to disagree without stating your own position plainly.
- Screenshots of posts instead of quoting, to deny the author control. Quote properly or do not share.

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
