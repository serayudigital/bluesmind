---
name: bs-starterpack
description: Build a Bluesky starter pack as borrowed trust: who is in, why, consent, and removal. Use when assembling a follow list for newcomers, or judging a pack you were added to.
---

# bs-starterpack

A starter pack lends your credibility to every account in it, and borrows theirs. Newcomers follow all with one tap, trusting the pack maker's judgement. That trust is the product. This skill builds packs that deserve it: a clear promise, accounts that fit it, consent where it matters, and removal without argument.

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

- The newcomer the pack serves, and the promise in one sentence
- Candidate accounts, and why each fits the promise
- Which accounts were asked, and their answers
- Who maintains the pack, and the review rhythm

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Write the promise first: who this pack is for and what following everyone gives them. If the promise needs the word "miscellaneous", stop.
2. Test each candidate against the promise from their recent posts, read by hand. Inactive, off-topic or bait accounts fail, however friendly.
3. Ask where asking matters: small accounts, personal accounts, anyone who might not want the attention. Record answers in the consent map.
4. Order and describe honestly. No paid placement undisclosed, no including yourself silently at the top.
5. Publish with the removal path stated: anyone can ask out, out they go, no debate, no announcement.
6. Review on a rhythm: dead accounts, drifted topics and changed behaviour come out, and changes are noted.
7. Score the pack brief with `tools/content_scorer.py --type starterpack`.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Pack promise and account list with one-line reasons
- Consent and removal notes
- Scores with weakest component fixed

## Example

Promise: "Twelve working potters who post firing logs and glaze tests weekly." Every account's reason is one line a newcomer could check. Two accounts asked to be left out; they are out, and the pack is better for it.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Padding the pack to a round number with accounts that do not fit the promise.
- Adding people as a growth tactic for yourself. Readers can tell whose pack is an advertisement.
- Arguing with a removal request. Out means out, quickly and kindly.
- Never reviewing. A pack with dead accounts spends trust it no longer holds.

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
