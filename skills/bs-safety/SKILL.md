---
name: bs-safety
description: Protect a Bluesky account and its people: app passwords, impersonation, scam patterns and incident response. Use when setting up, after a scare, or before growth makes the account worth impersonating.
---

# bs-safety

A growing Bluesky account becomes worth impersonating, and the scams are specific: fake support asking for app passwords, lookalike handles, giveaway bait. Safety here is habits decided early: unique app passwords per tool, a domain handle readers can verify, and a money safety line followers can check.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/voice.md`
- `shared/brand-memory/prohibited-claims.md`
- `shared/brand-memory/audience.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- Who has account access, and through which tools
- Current handle and domain status
- Scam or impersonation attempts seen, with dates
- The money safety line from brand memory

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Inventory access: every tool gets its own app password, named for the tool, revoked when the tool goes. The main password is typed nowhere else.
2. Make the real account findable: domain handle where possible, pinned post stating the only handle and the money safety line.
3. Name the scam patterns to followers before they meet them: fake support, app password requests, giveaway bait, lookalike handles with one letter changed.
4. Write the incident steps now: revoke app passwords, change password, pin a warning, report impersonators, tell followers what you will never ask.
5. Check screenshots and photos for what they leak: locations, documents, other people's handles without consent.
6. Review quarterly, and after every team change.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Access inventory with app password names
- Pinned safety post, exact words
- Scores with weakest component fixed

## Example

Pinned post: "This is our only account, on our studio domain. We never ask for your password or app password, and we never run giveaways by DM. Anything else is impersonation; please report it."

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- One app password shared by every tool. Revoking it breaks everything, so nobody revokes it.
- Warning followers only after a scam lands. Name patterns early, in the pinned post.
- Arguing with impersonators in public instead of reporting and warning once, clearly.
- Safety habits that live in one person's head. Write them where the team can run them.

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
