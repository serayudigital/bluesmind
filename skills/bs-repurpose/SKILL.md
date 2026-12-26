---
name: bs-repurpose
description: Turn one honest piece of work into Bluesky post, thread and quote versions without faking spontaneity. Use when a blog post, video, newsletter or talk needs a Bluesky life of its own.
---

# bs-repurpose

Repurposing fails when the Bluesky version is an advertisement for the original. It works when each surface gets the version native to it: the post stands alone, the thread tells the story, the link is offered with context to readers who want depth.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/voice.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/content-pillars.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The original piece, and its one strongest idea
- Counted numbers or moments inside it that stand alone
- The link, and what the landing page promises
- What must not be repeated verbatim, and why

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Extract the one idea a niche reader can reply to without opening anything. That is the post.
2. Extract the sequence: what happened, what it cost, what changed. That is the thread, each post quoted-alone safe.
3. Write the link post last: link plus the one reason to open it, for readers who want the full piece. Never the only version.
4. Check each version against voice.md. Repurposed does not mean pasted; the first line is rewritten for a chronological feed.
5. Score each version separately. A strong thread does not rescue a weak post.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Post version, thread version, link version, each scored
- What changed per surface, in one line each
- Scores with weakest component fixed

## Example

A firing-log blog post becomes: a post with the 9-of-40 count and a question, a four-post thread telling the shelf story, and a link post offering the free template. Three native pieces, one honest source.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- "New blog post, link in bio" energy. Bluesky readers reward the idea, not the announcement.
- Copying the newsletter opening as the first post. It was written for an inbox, not a river.
- Posting all versions within the hour. Space them; your followers see every one.
- Hiding that something is old. A good old piece, honestly framed, beats fake newness.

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
