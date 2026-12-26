---
name: bs-thread
description: Build a Bluesky thread where every post earns the next and each post survives being quoted alone. Use for a story, a log, a lesson or an argument that genuinely needs more than 300 characters.
---

# bs-thread

Threads on Bluesky are read out of order: a middle post gets quoted into a stranger's feed with no context. So each post carries its own weight, the first post promises exactly what the thread pays, and no post exists only to say "continued below".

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

- The whole story or argument, in rough order
- The counted numbers or material each post stands on
- Where images sit, with alt text for each
- The reply the final post invites

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Write the first post as a complete promise: what happened, what the reader gets, why it matters. If the thread stopped there, it would still be a decent post.
2. Split the material into beats, one per post, each inside 300 characters and understandable quoted alone. Name the subject again when a stranger would need it.
3. Cut any post that only transitions. "Anyway" is not a beat.
4. Place images where they prove something, alt text written for each before scoring.
5. End with the payoff the first post promised, then one reply invite. Not a summary of the summary.
6. Run `tools/beats.py` on the sequence and `tools/content_scorer.py --type thread`. Fix the weakest post, not the average.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Numbered posts, each with character count
- Alt text under each image post
- Scores, weakest post named and rewritten

## Example

Post 1: "Our kiln cracked 9 of 40 mugs this week. All 9 sat on the top shelf. This is the firing log that showed it, and the fix we are testing." Post 2 names the shelf data. Post 3 the fix. Post 4 asks other potters what their logs track.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- "Thread:" as a first post with nothing in it. The promise is the first post.
- Numbering like 1/17. If it needs 17 posts, it is a blog post; link it with context instead.
- Burying the payoff to force reading to the end. Chronological readers just leave.
- Repeating the first post as the last post. Pay the promise, then invite replies.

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
