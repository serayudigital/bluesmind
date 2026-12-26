---
name: bs-profile
description: Audit a Bluesky profile and domain handle as the front door strangers land on. Use when followers arrive but do not stay, before an offer, or when setting up a domain handle.
---

# bs-profile

A stranger lands on your profile from a quote, a feed or a starter pack and decides in seconds. Avatar, display name, handle, bio and pinned post either tell one story or leak trust. A domain handle adds verifiable identity. This skill audits the door and fixes it in order.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/voice.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/positioning.md`
- `shared/brand-memory/visual-guidelines.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- Current avatar, banner, display name, handle and bio
- Whether a domain handle is possible, and which domain
- Pinned post, and what it promises
- The link in bio, and where it lands

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Check the rubric in `shared/knowledge/profile_rubric.json` item by item, at small size, as a stranger.
2. Rewrite the bio plainly: who, what followers get, how often, in searchable niche words.
3. Decide the domain handle honestly: it proves control of the domain, so use a domain the account truly controls, and keep DNS or the verification file maintained.
4. Make the pinned post the front door: best thread, ritual invitation, or starter pack, matching the bio's promise.
5. Follow the bio link as a stranger. If the landing page breaks the promise, fix the page or the promise.
6. Score with `tools/content_scorer.py --type profile`.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Profile wording, exact words
- Domain handle decision with maintenance note
- Scores with weakest component fixed

## Example

Bio before: "Pottery enthusiast | DM for collabs". After: "Working potter. Firing logs and glaze tests every Friday. Free log template pinned." Handle moves to the studio domain, verified and maintained.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- A domain handle on a domain you might lose. Losing it loses the name.
- Bio as a list of identities with no promise. Readers follow promises.
- Pinned post from a year ago promising a rhythm you no longer keep.
- Avatar that only reads at full size. It lives at thumbnail size.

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
