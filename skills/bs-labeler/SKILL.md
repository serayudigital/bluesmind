---
name: bs-labeler
description: Choose and explain Bluesky labelers, and what subscribing to one actually does. Use when setting up moderation, advising readers, or considering running a labeler for a niche.
---

# bs-labeler

Labelers are Bluesky's composable moderation: services that tag posts and accounts, while readers choose which labelers to trust and how each label behaves. Subscribing is a choice with consequences in both directions. This skill makes the choice informed and explainable.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/voice.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- What you want labelled, and why
- Labelers under consideration, and who runs them
- How each label would behave for your readers
- Whether you might run one, and your maintenance hours

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Name the problem first: spam, impersonation, graphic content, niche-specific tagging. A labeler without a problem is decoration.
2. For each candidate labeler, read who runs it, what its labels mean, and its appeal process. Unknown operator, unknown judgement.
3. Decide label behaviour deliberately: warn, hide, or ignore, per label. Defaults are someone else's values.
4. Explain your choices to readers in a pinned post when they affect what readers see from you.
5. If running one: criteria, evidence, appeals and maintenance hours written before launch, same discipline as a moderation list.
6. Review quarterly. Labelers change hands and standards; your subscription is a standing decision.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Labeler choices with reasons, per label
- Reader-facing explanation, ready to pin
- Scores with weakest component fixed

## Example

An account subscribes to an impersonation labeler set to warn, explains it in the pinned post, and reviews it quarterly. Readers know why a lookalike account carries a label in their feed.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Subscribing to every labeler mentioned. Each is delegated judgement; choose few and known.
- Labels set to hide by default without reading what they catch. False positives become invisible people.
- Running a labeler as a growth stunt with no appeals process.
- Never reviewing. Operators and standards drift.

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
