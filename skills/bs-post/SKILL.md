---
name: bs-post
description: Write a single Bluesky post inside 300 characters that lands one idea and invites a real reply. Use for a standalone post, an announcement that must not read like one, or when a draft is bloated and needs the discipline of the limit.
---

# bs-post

A Bluesky post is read in a chronological river, between neighbours, by people who chose this feed and can mute without a word. 300 characters is enough for one true thing said plainly. This skill writes that one thing, then checks it can be replied to by a real person in seconds.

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

- The one idea, in a sentence you would say out loud
- The niche or custom feed this post belongs in
- Any counted number or material behind it, with consent
- Whether an image or link rides along, and its alt text

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Name the job: share, teach, sell, gather or decide. A post with two jobs gets split or cut.
2. Draft the first line as the idea itself, using a family from `shared/knowledge/hooks.json`. No warm-up, no greeting before the thing.
3. Count characters. Over 300 means the idea is two ideas; keep the stronger and save the other.
4. Add the reply invite: one question or opening a niche reader can answer from experience.
5. If an image rides along, write alt text now, describing what matters. If a link rides along, say the one reason to open it.
6. Score with `tools/content_scorer.py --type post` and lint with `tools/caption_linter.py`. Fix the weakest component, re-score.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- The post, exact words, character count stated
- Alt text written out, if an image is attached
- Scores with the weakest component named and fixed

## Example

Draft: "Fired 40 mugs this week. 31 survived. The 9 that cracked all sat on the top shelf, so the log now tracks shelf position. Potters: do you rotate shelves mid-firing, or accept the loss?" One idea, a counted number, a reply a potter can give from experience.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Announcing instead of saying: "Excited to share some news" spends the first line on nothing.
- Hashtag walls. One or two a feed actually uses, or none.
- A question nobody can answer, asked only to farm replies. Readers smell it and mute.
- Posting the same text to every feed-shaped hole. Name the shelf or do not post.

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
