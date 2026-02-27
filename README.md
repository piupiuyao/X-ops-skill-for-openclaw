# x-ops-v2 — X/Twitter Growth Skill for OpenClaw

> A founder-focused X growth system built on real data: 0 → 244 followers in 93 days.

---

## What is this?

`x-ops-v2` is an X/Twitter growth skill that runs on **OpenClaw** (AI browser agent). It automates three things:

- 🔴 **Monitor** — Daily trending topic analysis + competitor tracking
- 🟡 **Comment** — Browse your feed, find high-value posts, generate quality comment drafts
- 🟢 **Post** — Generate tweet drafts based on trending topics and your content library

The browser handles execution. You only review and approve.

---

## Requirements

| Dependency | Notes |
|------------|-------|
| **OpenClaw** | Chrome Relay (browser control) must be enabled |
| **X/Twitter account** | Must be logged in via browser |
| Local folder (optional) | `~/Desktop/test/content-library/` for saving drafts and stats |

---

## Installation

### Option 1: Import SKILL.md directly (recommended)

1. Download `SKILL.md` from this repo
2. Open OpenClaw → Settings → Skills
3. Click **Import Skill** → select the file
4. Done — use the trigger words below to activate

### Option 2: Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/x-ops-v2.git
```

Then import `SKILL.md` into OpenClaw as above.

---

## Usage

### Run the full daily workflow

```
Run X ops
```

Executes in order: Monitor → Comment suggestions → Post drafts → Awaits your approval.

---

### Run a single module

| Say this | Does this |
|----------|-----------|
| `Run trend monitor` | Grabs today's trending topics only |
| `Find comment opportunities` | Browses feed + generates comment drafts |
| `Write a tweet` | Generates post drafts only |

---

### Approval flow

After each run, the skill outputs a list of drafts and waits for you:

- Reply `1,3,5` — execute items 1, 3, and 5
- Reply `A` or `B` — choose between draft versions
- Reply `edit + feedback` — revise a draft
- Reply `skip` — cancel

---

## Module Details

### 🔴 Monitor

- Navigates to `x.com/explore` and scrapes Today's News
- Supplements with Google News (last 24h, AI/startup focus)
- Scores each topic: relevance, time window, recommended action (QT / comment / inspired post / skip)
- Outputs a structured report with recommended next steps

### 🟡 Comment

- Browses both For You and Following tabs
- Filters posts by your account stage (criteria below)
- Generates 2 comment variants per post (value-add, data, contrarian, or question)
- Posts automatically after approval, with 60s intervals

**Cold start criteria (< 500 followers):**
- Post views: 5K–50K
- Comment count: < 30
- Posted: within last 2 hours
- Author followers: 10K–100K

### 🟢 Post

- Generates tweets based on trending topics or your content library
- Supports multiple formats: QT, User Story, Data Drop, Build in Public, Contrarian, Thread
- Auto-checks hook type, character count, and banned phrases
- Recommends posting frequency and best times based on your account stage

---

## Local File Structure (optional)

```
~/Desktop/test/content-library/
├── 1-topics/
│   ├── 00-inbox.md
│   ├── 01-in-progress/
│   ├── 02-ready-to-post/
│   └── 03-published/
├── 2-resources/
│   ├── customer-pain-points.md
│   ├── competitor-content.md
│   └── swipe-file.md
└── 3-analytics/
    └── content-tracker.md
```

> You can skip this — the skill works entirely in memory if you prefer.

---

## Trigger Words

```
X ops / post tweet / comment / trending / trend monitor
tweet / X post / X comment / grow twitter
```

---

## Data Behind This

All targeting criteria, comment strategies, and posting cadence are based on **@MeredithCheng22's real account data**: 0 → 244 followers in 93 days, achieved primarily through strategic commenting and build-in-public content during cold start.

---

## License

MIT — use it, fork it, improve it. PRs welcome.

---

*Built for OpenClaw · [your handle]*
