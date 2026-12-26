---
name: bs-welcome
description: Onboard Bluesky newcomers arriving from a starter pack or feed without overwhelming them. Use after a pack launch, a viral post, or when new followers arrive faster than norms can absorb.
---

# bs-welcome

Starter pack follows arrive as borrowed trust: dozens of strangers who tapped once. The first week decides whether they become neighbours or silent unfollows. This skill designs that week: a pinned front door, an easy first reply, and honesty about what following means.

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

- Where newcomers are arriving from, and what they were promised
- Current pinned post and profile wording
- The easiest first reply a newcomer could give
- Rhythm they will actually experience

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Check the promise they arrived on against your recent posts. If the pack promised firing logs and you post announcements, fix the posts or the promise.
2. Make the pinned post the front door: who this is, what followers get, the best thread, the ritual to join.
3. Post a welcome that invites one easy reply: a question newcomers can answer from their own experience.
4. Hold rhythm steady through the influx. A welcome-week content flood teaches muting.
5. Welcome by name where you can, point to one good thread, never to a rulebook first.
6. Count what happens: replies from newcomers, unfollows, mutes you caused. Report honestly in the audit.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Pinned front-door post, exact words
- Welcome post with its easy reply
- Scores with weakest component fixed

## Example

After a starter pack adds 200 followers, the pinned post is rewritten to promise weekly firing logs, and Friday's ritual thread welcomes newcomers by name with one question about their kilns.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Posting more because the audience grew. Rhythm is the promise; keep it.
- Treating pack followers as captured. They can leave silently, and will.
- Welcoming with rules instead of an invitation.
- Ignoring the promise mismatch. Borrowed trust is repaid in the promised posts.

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
