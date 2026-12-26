---
name: bs-reply
description: Reply on Bluesky like a neighbour: adding, asking, crediting, and knowing when to stop. Use for reply habits, difficult replies, or turning replies into followings.
---

# bs-reply

Followings on Bluesky form in replies more than in posts. A good reply adds one thing, credits the original, and leaves the thread better than it found it. This skill writes replies with that discipline, including the reply that decides not to send.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/voice.md`
- `shared/brand-memory/audience.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The post being replied to, and its author
- What you genuinely add
- Your relationship to the author: neighbour, stranger, customer
- Whether reply controls or the author's signals limit replying

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Read the whole thread before replying. Half of bad replies answer a post that was already answered.
2. Add one thing: experience, a counted number, a better question, a credit. If you add nothing, like and move on.
3. Match the author's register. A joke thread gets a joke; a grief post gets care or silence.
4. Respect reply controls and detach signals as boundaries, not obstacles to route around with quote posts.
5. Know the stopping rule: two exchanges is a conversation, five is a takeover. Take it to your own post and link back kindly.
6. For difficult replies, draft, wait, then score the draft for generosity before sending.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- The reply, exact words
- Why reply beat quote or silence here
- Scores with weakest component fixed

## Example

Replying to a glaze failure post: "Same crawling on our top shelf at cone 6. Dropping one shelf fixed it; log is pinned on my profile if useful." Experience, help, no hijack.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Replying to every big account hoping for spillover. Readers read replies; desperation shows.
- Correcting strangers uninvited on their own posts. Add or ask; do not lecture.
- Quote-posting to circumvent reply controls. The boundary was the message.
- Winning the thread. The audience remembers who was gracious, not who was right.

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
