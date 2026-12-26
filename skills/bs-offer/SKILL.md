---
name: bs-offer
description: Make a Bluesky offer as an honest invitation: disclosure inside the post, free line kept, landing promise matched. Use for a product, service, event, newsletter or anything with a price or an ask.
---

# bs-offer

Bluesky readers chose their timelines and can leave silently, so an offer here is an invitation among neighbours, not a funnel. Disclosure sits inside the post, the free rhythm stays whole, and the landing page keeps the promise the post made.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/voice.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/products.md`
- `shared/brand-memory/prohibited-claims.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The offer: what, for whom, price or effort honestly
- The free line from products.md, and proof it stays whole
- Disclosure needed: sponsored, affiliate, gifted, own product
- Landing page and what it promises
- Support and refund path, staffed by a person

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Lead with the useful thing, not the sale: the log, the lesson, the result, counted honestly.
2. State the offer plainly inside 300 characters or a short thread: what, for whom, price or effort, where it goes.
3. Put disclosure inside the post itself, in words a screenshot cannot strip. Affiliate, sponsored, gifted, or own product, said plainly.
4. Check the free line: everything followers reliably get stays free and on rhythm. The offer is additional, never a hostage.
5. Follow the link as a stranger. Landing promise must match post promise, price included.
6. Score with `tools/content_scorer.py --type offer`; undisclosed selling fails validation outright.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Offer post or thread, exact words, disclosure inside
- Free line check, stated
- Scores with weakest component fixed

## Example

Post: "The full firing log workbook is out: 40 pages of the sheets behind our Friday posts, priced at {{your price}}. The free template stays free and pinned. Disclosure: this is our own product."

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Teasing for days before naming the thing. Neighbours reward plainness.
- Disclosure in a reply, a bio, or nowhere. Inside the post or it did not happen.
- Moving free content behind the offer and calling it a launch.
- Urgency theatre: countdowns, fake scarcity, guilt. Mute is one tap.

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
