---
name: bs-search
description: Be findable on Bluesky's chosen timelines: search words, feed shelves, starter packs and profile wording. Use when good posts are not being found, or before launching something readers must discover.
---

# bs-search

There is no single algorithm to please on Bluesky, so discovery is plural: search words in posts, custom feeds with promises, starter packs with trust, and a profile that says the searchable thing plainly. This skill works all four shelves honestly.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/content-pillars.md`
- `shared/brand-memory/positioning.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The words a reader would search for your topic
- Feeds whose promise your posts genuinely fit
- Starter packs in the niche, and their makers
- Current profile wording

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. List search words from reader language, collected from replies, not from keyword tools. Plain words beat clever ones.
2. Use those words naturally in first lines and profile bio. Stuffing reads as spam in a chronological feed.
3. Map the feeds you belong on and check your recent posts against each feed's promise. Fix the posts, not the feed.
4. Earn starter pack places by fitting promises and being askable. Never pay or bait your way in undisclosed.
5. Make the profile searchable: niche words in display name or bio, domain handle if you have one, pinned post as front door.
6. Score the discovery draft with `tools/content_scorer.py --type profile`.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Search word list from reader language
- Feed fit map with gaps named
- Profile wording, and scores

## Example

A pottery account stops calling it "thermal journey content" and writes "firing log" and "glaze test", the words potters search and feeds are built around. Same work, findable name.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Hashtag stuffing as a discovery strategy. Feeds are built on promises, not tag walls.
- Keyword-baiting a feed you do not belong in. Owners notice; readers mute.
- A clever bio nobody can search. Plain words, then personality.
- Chasing Discover as if it were the only timeline. Your readers chose shelves; serve those.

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
