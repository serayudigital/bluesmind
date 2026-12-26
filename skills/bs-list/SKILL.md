---
name: bs-list
description: Use Bluesky curation and moderation lists deliberately, knowing whose judgement you delegate. Use when building a reading list, subscribing to a moderation list, or publishing one others will rely on.
---

# bs-list

Lists are delegated judgement. A curation list decides what you read; a moderation list decides who is muted or blocked for everyone subscribed. Publishing one makes you responsible for other people's timelines. This skill treats that responsibility plainly.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/competitors.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The list's purpose, in one sentence
- Curation or moderation, and why
- Inclusion criteria a stranger could apply
- Who maintains it, and the appeal path

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. State the purpose and kind. A moderation list disguised as curation is a betrayal of subscribers.
2. Write inclusion criteria that are about behaviour or topic, testable from posts, never about identity or disagreement alone.
3. For moderation lists: document evidence per account privately, review on a rhythm, and publish how mistakes are appealed and fixed.
4. Before subscribing to someone else's list, read its criteria and recent changes. You are delegating; know to whom.
5. Announce changes to subscribers where they will see them. Silent additions to a moderation list spend trust.
6. Score the list brief with `tools/content_scorer.py --type list`.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- List purpose, kind and criteria
- Maintenance and appeal path
- Scores with weakest component fixed

## Example

A moderation list for spam accounts impersonating potters states its criteria, keeps dated evidence, and removes two accounts on appeal with a public note. Subscribers know whose judgement they borrowed.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Subscribing to a moderation list you have never read. Delegation without knowledge is abdication.
- Adding accounts for disagreeing with you. Criteria are behaviour, not loyalty.
- No appeal path. Every list makes mistakes; the path is the difference between moderation and a blacklist.
- Publishing a list you will not maintain. Stale moderation lists harm the innocent.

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
