---
name: bs-moderation
description: Use Bluesky reply controls, hide, mute, block and detach quote as calm, normal tools. Use when a thread heats up, a quote goes wrong, or moderation habits need deciding before they are needed.
---

# bs-moderation

Bluesky hands authors real tools: reply controls before posting, hide reply in your thread, mute and block for your own peace, detach quote when your words are framed badly. Using them early and calmly is not drama; it is housekeeping. This skill decides the habits in advance.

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

- The situation, or the habits being decided
- Who the post is for, and who replies should serve
- Escalation you have seen before, counted honestly
- Who on the team may moderate, and how it is logged

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. Choose reply controls at posting time for sensitive topics: everyone, followers, people you follow, or nobody. Deciding early beats hiding later.
2. Hide replies that break norms in your thread; the author keeps their post, your readers keep their thread.
3. Mute for peace, block for safety, and neither as punishment theatre. No announcement posts about blocking.
4. Detach your post from quote frames that misrepresent it, without a public fight about detaching.
5. Log moderation decisions privately with dates and reasons, so patterns and mistakes are visible to the team.
6. Review monthly: which tools were used, which situations repeat, which norm needs stating earlier.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Moderation habits, written as team rules
- Draft replies for heated moments, scored for generosity
- Scores with weakest component fixed

## Example

A pricing post ships with replies limited to followers, one abusive reply is hidden without comment, and the log notes both. Readers see a calm thread; the team sees a pattern to plan around.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Announcing blocks and mutes. Housekeeping done loudly becomes content, and bad content.
- Quote-posting to circumvent someone else's reply controls.
- Moderating only when angry. Habits decided calmly hold under pressure.
- No log. Unlogged moderation cannot be reviewed, appealed or learned from.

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
