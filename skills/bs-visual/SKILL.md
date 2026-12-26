---
name: bs-visual
description: Plan images and video for Bluesky with alt text as a finished part of the post. Use for photo posts, screenshots, diagrams, short video, or when alt text keeps being forgotten.
---

# bs-visual

Alt text on Bluesky is not compliance paperwork; it is a community norm, and readers notice its absence the way they notice a missing caption. An image post without alt text is unfinished. This skill treats the image, its alt text and the post text as one piece with three jobs.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/voice.md`
- `shared/brand-memory/visual-guidelines.md`
- `shared/brand-memory/audience.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The image or video, and what it proves or shows
- Who or what is in it, and their consent
- What the post text says that the image cannot
- Any text inside the image that must be transcribed

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Decide the image's job: proof, process, place, or person. If it has no job, post text alone.
2. Write alt text describing what matters for someone who cannot see it: subject, action, relevant detail, and any words in the image. Skip "image of" and decorative detail.
3. Write the post text to add what the image cannot: the number, the lesson, the reply invite. Do not repeat the alt text.
4. Check consent for faces and screenshots of other people. Crop what consent does not cover.
5. For video, plan captions or a text summary in the post; sound-off readers are most readers.
6. Lint with `tools/caption_linter.py`; an image line without alt text fails.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Post text, exact words
- Alt text, written out in full
- Scores with weakest component fixed

## Example

Image: top shelf of cracked mugs. Alt text: "Nine stoneware mugs on a kiln shelf, each with a crack running from rim to foot. The shelf below holds intact mugs." Post text carries the count and the question.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Alt text that says "photo" or repeats the post. It is a description, not a label.
- Text baked into images with no transcription. Screen readers get nothing; so do searchers.
- Screenshots of other people's posts to share their words without quoting. Use the quote button.
- Posting first and promising alt text in a reply. It belongs on the image.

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
