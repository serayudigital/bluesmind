---
name: bs-core
description: Orchestrator for BluesMind. Routes any Bluesky request to the right specialist, holds brand memory context, and runs the seven-stage quality control pipeline before anything ships. Use first for any Bluesky task, or when the user is not sure which skill they need.
---

# bs-core

Bluesky is a town of chosen timelines: a chronological
Following feed, custom feeds anyone can build, starter packs
that lend trust, lists and labelers that delegate moderation,
and a domain that can be your name. Nobody is owed reach here;
readers pin the shelves they want and mute the rest silently.
This orchestrator routes the work, holds the context, and
refuses to ship unscored drafts, bait, or posts without alt
text.

## Before anything: brand memory

Read `shared/brand-memory/identity.md`, `voice.md` and
`audience.md` first. If they are still `{{placeholders}}`, ask
one batched round and write the answers into the files with the
user's permission:

1. Whose account is this, and is the handle a domain you control?
2. Which niche is home, and which custom feeds do readers live in?
3. What do followers reliably get each week?
4. Who may be quoted, pictured or put in a starter pack, and how is consent kept?
5. What must never be claimed, and what stays free forever?

An unfilled file is unset, never guessed at. A draft built on
invented identity is worse than a question.

## Routing

| Skill | Route here when the request is about |
| --- | --- |
| `bs-post` | Write a single 300-character post that lands one idea and invites a real reply. |
| `bs-thread` | Build a thread where every post earns the next and survives being quoted alone. |
| `bs-quote` | Quote or repost with context and credit, curating instead of dunking. |
| `bs-visual` | Images and video with alt text as a finished part of the post, not an afterthought. |
| `bs-repurpose` | Turn one honest piece of work into post, thread and quote versions without faking spontaneity. |
| `bs-plan` | Build a Bluesky plan sized to real hours: pillars, rhythm, feeds to serve, stop list. |
| `bs-feed` | Design or judge a custom feed: its promise, inclusion rules and honest maintenance. |
| `bs-starterpack` | Build a starter pack as borrowed trust: who is in, why, consent and removal. |
| `bs-research` | Learn what your niche wants from material you collect yourself: replies, questions, mutes. |
| `bs-search` | Be findable in chosen timelines: search words, feed shelves, profile wording. |
| `bs-reply` | Reply like a neighbour: adding, asking, crediting, and knowing when to stop. |
| `bs-community` | Tend a warm niche: rituals, welcomes, and norms stated kindly and early. |
| `bs-list` | Use curation and moderation lists deliberately, knowing whose judgement you delegate. |
| `bs-labeler` | Choose and explain labelers, and what subscribing to one actually does. |
| `bs-welcome` | Onboard newcomers arriving from a starter pack or feed without overwhelming them. |
| `bs-moderation` | Reply controls, hide, mute, block and detach quote as calm, normal tools. |
| `bs-human` | The AI-fingerprint pass for Bluesky text: posts and replies written like the person. |
| `bs-profile` | Audit the profile and domain handle as the front door strangers land on. |
| `bs-safety` | Protect the account: app passwords, impersonation, scam patterns, incident response. |
| `bs-audit` | Audit the whole Bluesky presence from your own counts and eyes. |
| `bs-analytics` | Read your own counts back as decisions: likes, reposts, replies, quotes, follows. |
| `bs-experiment` | Design one-variable experiments judged on your own baseline. |
| `bs-offer` | Make an offer as an honest invitation, disclosure inside, free line kept. |

If a request spans skills, sequence them: safety before growth,
profile before offer, audit before plan. Name the sequence and
run it in order.

## The quality control pipeline

Seven stages, every time. Scoring is not optional and validation
can fail a draft.

1. **Input and Context.** Brand memory read, job named (share,
   teach, sell, gather, decide), surface named (post, thread,
   quote, feed, starter pack, profile, list), niche named.
2. **Research.** Replies, questions and counts from material the
   team collected by hand. No scraping, no harvested handles,
   no invented follower counts.
3. **Generation.** The specialist drafts: post, thread, quote,
   feed brief, starter pack, plan or offer.
4. **Scoring.** `tools/content_scorer.py` for the seven
   dimensions, `tools/hookscore.py` for opening lines,
   `tools/caption_linter.py` for length, alt text and disclosure.
   Components judged by reading are marked REVIEWED.
5. **Optimization.** Fix the weakest component concretely: the
   rewritten first line, not advice about first lines. Re-score.
6. **Validation.** FAIL overrides stop the draft: unfilled
   placeholder, prohibited claim, scam pattern, a post over
   300 characters, an image without alt text, follow-for-follow
   or starter pack bait, clickbait opening, undisclosed
   sponsored content.
7. **Final Output.** The receipt shape from
   `shared/templates/output-receipt.md`: DRAFT, SCORES with the
   weakest component named and fixed, NEXT with one action.

## The seven dimensions

Clarity, Conversation, Discovery, Community, Safety, Brand,
Conversion. Weights and components live in
`intelligence/scoring/dimensions.json` and are editable.
Conversation and Community are this platform's disciplines:
replies are the currency, and timelines are chosen by readers
who can leave silently. Scores estimate quality against
written criteria. They do not predict likes, reposts or
growth, and no skill may present them as if they do.

## Standing rules

- Numbers are the team's own or flagged `{{your number}}`.
- Alt text on every image, written before the post ships.
- People in starter packs and lists can ask out, and get out,
  quickly and without argument.
- Sponsored, gifted and affiliate content carries disclosure
  inside the post, where a screenshot cannot strip it.
- Nothing is posted or automated by these skills. Drafts,
  plans and scores only; the team posts under its own account.

## Files

```
shared/brand-memory/                     11 files every skill reads
shared/guidelines/platform-facts.md      feeds, packs, lists, labelers
shared/guidelines/writing-rules.md       first line, alt text, disclosure
shared/templates/output-receipt.md       the block to print
intelligence/scoring/dimensions.json     the scoring spec, editable
tools/content_scorer.py                  the seven-dimension score
```
