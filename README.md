<p align="center">
  <img src="assets/bluesmind.png" alt="BluesMind - Bluesky intelligence &amp; agent skills" width="100%">
</p>

# BluesMind

**Bluesky intelligence & agent skills.**

A Bluesky toolkit that scores what it produces. Not a generator
that hands you a post - a set of skills that hand you a draft,
the scores that say where it is weak, and the one thing to fix
next. Built for a town of chosen timelines: 300-character posts,
custom feeds anyone can build, starter packs that lend trust,
lists and labelers that delegate moderation, and a domain that
can be your name.

Built by [Serayu Digital](https://serayudigital.com/).

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/serayudigital)

---

## What makes it different

3 things, and they are the reason this exists rather than another
prompt collection.

### Brand Memory

11 files in `shared/brand-memory/` hold whose account this is,
whether the handle is a domain you control, which niche is home,
who may be quoted, pictured or put in a starter pack, what stays
free, what may never be claimed, and what your best and worst
posts looked like.

Every skill reads them. The result is that no skill ever asks
"whose account is this?" twice, and a post, a thread and a
starter pack sound like the same people. Consent and the removal
path live in one place, so neither is improvised.

### The Intelligence Layer

Work is scored on **7 independent dimensions** - Clarity,
Conversation, Discovery, Community, Safety, Brand, Conversion -
each broken into weighted components. Conversation and Community
are this platform's disciplines: replies are the currency, and
timelines are chosen by readers who can leave silently. A post
over 300 characters, an image without alt text, follow-for-follow
or starter pack bait, a scam pattern, or undisclosed sponsored
content fails validation outright; it is not averaged away.

Every score comes with the weakest component named, a concrete
fix for it, and a revised version of that one component. Not a
total number and a shrug.

The criteria live in `intelligence/scoring/dimensions.json` and
you can edit them. The score is only as good as the criteria
behind it.

Around that sit 5 more specs, one per layer -
`intelligence/hooks/`, `intelligence/retention/`,
`intelligence/seo/`, `intelligence/trends/` and
`intelligence/performance/`. Each one holds the reasoning for a
decision a skill has to make: what the first line must carry,
why readers keep an account in their feeds, how an account is
found when timelines are chosen, which signals a team can
observe by hand, and how to read counts without inventing
benchmarks.

### It reads your own numbers back

3 tools take the tables you fill in by hand and give them back as
a decision. `analytics.py` reads your history - surface, type,
likes, reposts, replies, quotes, follows - and answers which
surfaces earn conversation, and whether higher draft scores
actually paid off **for you**. `swipe.py` ranks collected posts
by replies plus quotes per 100 likes, with raw counts beside
every winner and small samples named as small.
`trend_analyzer.py` ranks topics, feeds and formats you observed
against interest, growth, competition, pillar fit and decay.

None has a benchmark in it, because there is no published
benchmark for a healthy account in your niche. They compare your
rows to each other and tell you when the sample is too small to
conclude anything.

### The Quality Control Pipeline

7 stages, every time: Input & Context, Research, Generation,
Scoring, Optimization, Validation, Final Output.

The stages with a tool behind them use the tool. The scoring
stage is not optional and the validation stage can fail a draft -
including a post over 300 characters, an image without alt text,
starter pack bait, or undisclosed sponsored content.

---

## Install

```bash
/plugin marketplace add serayudigital/bluesmind
/plugin install bluesmind@serayu-mind
```

Or clone and point Claude Code at it:

```bash
git clone https://github.com/serayudigital/bluesmind
```

Then set up your brand memory - ten minutes, and it is the
difference between drafts you post and drafts you rewrite:

```
shared/brand-memory/identity.md
shared/brand-memory/voice.md
shared/brand-memory/audience.md
shared/brand-memory/positioning.md
shared/brand-memory/products.md
shared/brand-memory/competitors.md
shared/brand-memory/content-pillars.md
shared/brand-memory/visual-guidelines.md
shared/brand-memory/prohibited-claims.md
shared/brand-memory/examples/best-content.md
shared/brand-memory/examples/rejected-content.md
```

Every field is a `{{placeholder}}` until you fill it. An unfilled
file is treated as unset rather than guessed at.

---

## The skills

24 skills: one orchestrator, 23 specialists.

### The orchestrator

| Skill | What it does |
| --- | --- |
| `bs-core` | Routes any request to the right specialist, holds the shared context, runs the QC pipeline |

### Content

| Skill | What it does |
| --- | --- |
| `bs-post` | Write a single 300-character post that lands one idea and invites a real reply. |
| `bs-thread` | Build a thread where every post earns the next and survives being quoted alone. |
| `bs-quote` | Quote or repost with context and credit, curating instead of dunking. |
| `bs-visual` | Images and video with alt text as a finished part of the post, not an afterthought. |
| `bs-repurpose` | Turn one honest piece of work into post, thread and quote versions without faking spontaneity. |

### Strategy and research

| Skill | What it does |
| --- | --- |
| `bs-plan` | Build a Bluesky plan sized to real hours: pillars, rhythm, feeds to serve, stop list. |
| `bs-feed` | Design or judge a custom feed: its promise, inclusion rules and honest maintenance. |
| `bs-starterpack` | Build a starter pack as borrowed trust: who is in, why, consent and removal. |
| `bs-research` | Learn what your niche wants from material you collect yourself, counted by hand. |
| `bs-search` | Be findable in chosen timelines: search words, feed shelves, profile wording. |

### Engagement

| Skill | What it does |
| --- | --- |
| `bs-reply` | Reply like a neighbour: adding, asking, crediting, and knowing when to stop. |
| `bs-community` | Tend a warm niche: rituals, welcomes, and norms stated kindly and early. |
| `bs-list` | Use curation and moderation lists deliberately, knowing whose judgement you delegate. |
| `bs-labeler` | Choose and explain labelers, and what subscribing to one actually does. |
| `bs-welcome` | Onboard newcomers arriving from a starter pack or feed without overwhelming them. |
| `bs-moderation` | Reply controls, hide, mute, block and detach quote as calm, normal tools. |

### Brand and optimization

| Skill | What it does |
| --- | --- |
| `bs-human` | The AI-fingerprint pass: posts and replies written like the person behind the account. |
| `bs-profile` | Audit the profile and domain handle as the front door strangers land on. |
| `bs-safety` | Protect the account: app passwords, impersonation, scam patterns, incident response. |
| `bs-audit` | Audit the whole Bluesky presence from your own counts and eyes. |
| `bs-analytics` | Read your own counts back as decisions: likes, reposts, replies, quotes, follows. |
| `bs-experiment` | Design one-variable experiments judged on your own baseline. |
| `bs-offer` | Make an offer as an honest invitation, disclosure inside, free line kept. |

---

## The tools

All local, all Python, no network, no API key. They run on your
machine and the data never leaves it. 9 Python tools:

```bash
# the seven-dimension score
python3 tools/content_scorer.py draft.txt --type post --keywords "kiln,friday"

# opening lines, ranked for the first line
python3 tools/hookscore.py openers.txt --keywords "kiln friday"

# the draft checks: 300 characters, alt text, bait, disclosure
python3 tools/caption_linter.py draft.txt --keywords "kiln friday"
python3 tools/caption_linter.py offer.txt --ad

# the AI-fingerprint pass
python3 tools/humanizer.py draft.txt
python3 tools/detector.py draft.txt

# thread sequence and ritual shape checks
python3 tools/beats.py thread.txt

# collected posts, ranked by conversation per 100 likes
python3 tools/swipe.py captured.tsv

# your own history, read back
python3 tools/analytics.py history.tsv

# topics and feeds you observed, ranked with decay
python3 tools/trend_analyzer.py observed.tsv
```

`content_scorer.py` exits non-zero when a draft trips a FAIL
override - an unfilled placeholder, a prohibited claim, a scam
pattern, a post over 300 characters, an image without alt text,
follow or starter pack bait, a clickbait opening, or sponsored
content without disclosure. That makes it usable as a gate, not
just a report.

---

## Tests

```bash
python tests/test_tools.py
```

Tests over the 9 tools and the pack itself: every tool runs,
every skill's frontmatter parses, every `tools/` path a skill
names exists, every `intelligence/` layer has a spec, and the
FAIL overrides actually fail. No dependencies beyond the
standard library.

---

## What this will not do

Being straight about the edges matters more than the feature list.

- **It does not predict performance.** Every score estimates
  quality against written criteria. The tools are checklists with
  weights: they are good at killing bait and posts without alt
  text, and they cannot tell you which of two good threads wins.
  Nothing that reads text can, because that is decided by
  readers and the feeds they chose.
- **It does not fabricate.** No invented follower, like or sales
  counts under your name. Not even as a placeholder that looks
  plausible. If a number is needed and you did not supply it, the
  draft ships with `{{your number}}` in it and a flag.
- **It does not scrape Bluesky.** No scraping, no harvested
  handles, no access to private accounts. The research skills
  work from replies, counts and notes you collect yourself, with
  consent where needed.
- **It does not post or automate.** It produces drafts, plans
  and scores. You post under your own account, through the
  official app.
- **It does not bait.** No follow-for-follow, no starter pack
  padding, no engagement farming, no dunk quotes. Growth here
  means neighbours who stay and reply.
- **It does not promise a result.** It measures, and it tells you
  what it measured.

---

## Repository layout

```
serayudigital/bluesmind/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── assets/                      images used by this README
├── skills/                      23 specialists + bs-core as the orchestrator
│   ├── bs-core/                 the orchestrator
│   ├── bs-post/    bs-thread/   bs-quote/    bs-visual/
│   ├── bs-feed/    bs-starterpack/ bs-list/  bs-labeler/
│   ├── bs-reply/   bs-community/ bs-welcome/ bs-safety/
│   └── ...                      one folder per skill, each with SKILL.md
├── shared/
│   ├── brand-memory/            11 files every skill reads
│   ├── guidelines/              platform facts and writing rules
│   ├── knowledge/               openings, profile rubric, slop lexicon
│   ├── templates/               brief, opening bank, output receipt
│   └── state/                   runtime output, not versioned
├── intelligence/
│   ├── scoring/                 the seven dimensions, editable
│   ├── hooks/  retention/  seo/
│   └── trends/  performance/    one spec per layer
├── tools/                       9 local Python tools
└── tests/                       standard library only
```

---

## License

MIT. See [LICENSE](LICENSE).

---

Developed by Serayu Digital

Smarter Agents. Better Social Media.
