---
name: social-post-audit
description: Use when auditing your own already-published social posts to find what actually worked — compute outlier multiple vs your own median, hold-at-3s, sends/reach, non-follower reach, and follows/reach; separate hook problems from profile problems. Use when asked "what's working on my account", "why did this flop", "read my insights", "audit my content".
domain: content
category: content
author: oyi77
license: Apache-2.0
subdomain: social-media
tags:
- analytics
- audit
- instagram
- tiktok
- short-form
- hooks
version: 1.0.0
triggers:
- "audit my content"
- "what's working on my account"
- "why did this flop"
- "read my insights"
- "post mortem"
---

# Social Post Audit

## Overview

Your own last 30 posts are the only real evidence of what works for your account. Every rule in every content guide is a prior. This skill grades your posts against your own baseline, then tells you which lever to pull — hook, format, or profile.

## When to Use

- User pastes insights, screenshots, or view counts for their own posts
- "Why did this reel flop / why did that one take off?"
- Weekly/monthly content post-mortem before planning the next cycle

## When NOT to Use

- Competitor/other-account research — use `content/viral-research-engine` or `research/social-intelligence`
- No performance data at all (no views, no retention) — ask for it first
- Predicting reach before publishing — text heuristics can't; use `content/short-form-hook-lab` for pre-shoot triage only

## Input

Ask for whichever the user has (screenshots fine):
- Per post: views, reach, interactions, watch time, saves, shares, follows, non-follower share of reach
- Or just the posts + view counts (enough for a first pass)
- Or the retention graph for the best and worst reels — one screenshot worth more than the rest

**Never log into the user's account.** Read pasted/screenshotted numbers only.

## Workflow

### 1. Compute, don't eyeball

Raw views mostly measure follower count. Compute:

| Metric | Formula | Tells you |
|---|---|---|
| Outlier multiple | views / account median views | real hit vs normal day |
| Non-follower reach | % reach from non-followers | whether it travelled |
| Hold at 3s | viewers at 3s / starters | whether the hook worked (its grade) |
| Sends per reach | shares / reach | strongest signal you can earn |
| Follows per reach | new follows / reach | whether the profile converted |

```python
def grade(posts):
    views = sorted(p["views"] for p in posts)
    median = views[len(views)//2] or 1
    for p in posts:
        p["outlier"] = round(p["views"] / median, 1)
        p["send_rate"] = round(p["shares"] / max(p["reach"], 1), 4)
        p["follow_rate"] = round(p["follows"] / max(p["reach"], 1), 4)
    return sorted(posts, key=lambda p: -p["outlier"])
```

Rank by outlier multiple and sends/reach, not views. A 4,000-view reel with 90 sends beats a 60,000-view reel with 11.

### 2. Compare top five vs bottom five

Look for what separates them, in this order:
1. **Hold at 3s** — if it differs, it's the hook; everything downstream is distraction
2. Hook formula id (from `content/short-form-hook-lab`)
3. Format (reel / carousel / single image)
4. Length band (<15s / 15-30s / 30-60s / >60s)
5. Theme
6. Whether the creator replied to comments in the first hour
7. Day/time — **check last**; almost never the cause

State each finding as a claim + evidence + confidence. 30 posts supports a pattern; 6 does not — say so.

### 3. Diagnose the lever (the distinction that saves months)

- **High reach + low follows/reach** = profile problem. Stop rewriting hooks; fix bio/pinned three (`/ig-profile` logic).
- **No reach at all** = hook problem. Hold-at-3s is low; fix the opener.
- **Good hold-at-3s, drop in middle** = pacing/structure problem. Fix the beat sheet.

Do not recommend a fix before naming which of these three you're in.

## Output

```
AUDIT · 31 posts · Jun 12 - Sep 5 · median views 4,100

TOP 5 BY OUTLIER MULTIPLE
 18.2x  #3 Nobody Tells You  74,600 views  62% non-follower  hold@3s 71%  128 sends
  6.4x  #1 Cost Confession   26,300 views  48% non-follower  hold@3s 64%   71 sends

WHAT THE DATA SAYS
1. Hold@3s is the whole story. Top five avg 66%, bottom five 33%.
2. Posts with a cost you paid: mean 8.1x vs 0.9x otherwise (n=5, strongest signal).
3. Reels with high reach + low follows = profile problem, not a hook problem.

STOP: listicles.  DO MORE: cost + a number.  CONFIDENCE: medium (n=31, own data).
```

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "Highest views = best post" | Outlier multiple vs own median is the signal; raw views measure follower count |
| "It's the posting time" | Check time last; the first two seconds decide reach |
| "Views but no follows = failed reel" | It's a profile problem; the hook worked |

## Verification
- [ ] Median computed from the account's own posts, not raw view ranking
- [ ] Top five vs bottom five compared with explicit metrics
- [ ] Lever named (hook / profile / pacing) before recommending a fix
- [ ] Confidence stated against sample size; no pattern claimed from <10 posts
- [ ] No login or scraping performed; only pasted/screenshotted numbers used