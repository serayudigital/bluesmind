---
name: bs-community
description: Tend a warm Bluesky niche: rituals, welcomes, and norms stated kindly and early. Use when a niche is forming around your account, feed or starter pack, or when growth is making it colder.
---

# bs-community

Bluesky niches stay warm on purpose: named rituals, newcomers welcomed by name, norms stated before they are needed. Growth without tending turns a neighbourhood into a feed. This skill designs the tending.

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

- The niche and its current size, counted honestly
- Rituals or recurring moments that already exist
- Friction you have seen, and how it was handled
- Hours available for tending each week

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Name the rituals: a weekly question, a log-sharing day, a newcomer welcome. Rituals give strangers a first reply that is easy to give.
2. Write the norms where newcomers land: pinned post, feed description, starter pack note. Kind, specific, early.
3. Welcome by name and point to one good first thread, not a rulebook.
4. Credit generously and publicly: quote curation, starter pack updates, thanking labelers and feed makers.
5. Handle friction at the smallest scale that works: reply, hide, mute, block, moderation list. Escalate calmly, document quietly.
6. Review warmth monthly with counted signals: newcomer replies, ritual participation, mutes you caused.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Ritual calendar with owners
- Norms text, ready to pin
- Scores with weakest component fixed

## Example

A potters' niche runs "Firing Log Friday": anyone posts their week's log, the account replies to every one, newcomers get welcomed into the thread by name. Small, predictable, warm.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Growth tactics that spend warmth: bait questions, dunk quotes, pack padding.
- Norms only stated after a violation, as punishment. State them as welcome.
- Letting one loud account set the temperature. Tend or the loudest wins.
- Rituals nobody owns. A ritual without an owner is a suggestion.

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
