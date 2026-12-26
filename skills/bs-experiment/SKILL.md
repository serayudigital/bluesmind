---
name: bs-experiment
description: Design one-variable Bluesky experiments judged on your own baseline: first line, post shape, ritual, hour, quote style. Use when a change is being argued from taste instead of evidence.
---

# bs-experiment

An experiment changes one variable, states the expected signal in advance, and is judged on counts you collect yourself. Anything else is a mood with a spreadsheet. This skill designs experiments small enough to finish and honest enough to learn from.

## Before you write

Read the brand memory this skill depends on. An unfilled file is
full of `{{placeholders}}` and is treated as unset, never
guessed at.

- `shared/brand-memory/identity.md`
- `shared/brand-memory/audience.md`
- `shared/brand-memory/content-pillars.md`
- `shared/guidelines/writing-rules.md`
- `shared/guidelines/platform-facts.md`

If identity, voice or audience is still placeholder, stop and ask
the one batched round from `bs-core` instead of writing around
the gap.

## Inputs

- The change being argued about
- Your baseline counts for the affected type
- Hours available to run and count it
- What result would settle the argument

If a required input is missing, ask for it in one batched
question. Do not invent a number, a client, a result or a
credential to fill the hole; ship `{{your number}}` and flag
it instead.

## Workflow

1. State the hypothesis in one sentence: changing X will move Y, counted this way, over this many posts.
2. Change one variable. First line family, or hour, or shape. Two changes teach nothing.
3. Set the sample size before starting, from your baseline variance, and write down what small means here.
4. Run it inside normal rhythm. Experiments that need heroic effort measure heroism.
5. Judge on replies and quotes first, likes second, and report the result either way, including no difference.
6. Fold the result into brand memory examples, best or rejected, with counts attached.

## Output

Return the BluesMind shape from
`shared/templates/output-receipt.md`: DRAFT, SCORES with the
weakest component named and fixed, NEXT with the single next
action. For this skill the draft contains:

- Experiment design: variable, signal, sample, dates
- Result reading, including null results
- Scores with weakest component fixed

## Example

Hypothesis: "Question first lines earn more replies than observation first lines on firing log posts, counted over twelve posts." Twelve posts later, the counts decide, and either answer improves the hook bank.

The example shows shape, not numbers to copy. Any figure in a
real draft is the user's own or it is flagged.

## Traps

- Changing three things and crediting the favourite.
- Stopping early when the first results flatter the hypothesis.
- Experiments on bait or undisclosed selling. Some variables are not tested; they are refused.
- Reporting only wins. Null results are findings.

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
