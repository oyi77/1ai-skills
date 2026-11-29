---
name: social-intelligence
description: Use when cross-platform social media intelligence gathering — research trends, sentiment, competitive intel, and user insights from Twitter, Reddit, YouTube, XiaoHongShu across 35+ platforms. Use when researching social proof, market sentiment, viral content patterns, or competitive positioning.
domain: research
author: oyi77
license: Apache-2.0
subdomain: research
tags:
- social-media
- research
- sentiment-analysis
- competitive-intelligence
- trend-monitoring
- agent-reach
version: 1.1.0
category: research
triggers:
- "social intelligence"
- "cross-platform social"
- "competitive intel"
- "trend monitoring"
- "sentiment analysis"
---

# Social Intelligence

## Overview

Cross-platform social intelligence via agent-assisted scraping. Produces evidence-backed briefs: trending topics, sentiment patterns, competitor tactics, audience language.

**Data layer:** Pull from public social platforms by native browser or an approved scraping API. Public data only. Cite source URLs for every claim.

## When to Use

**Trigger phrases:**
- "social intelligence"
- "cross-platform social"
- "trend monitoring"
- "what's trending across platforms"
- "competitive social analysis"
- "audience sentiment on X"

**Use cases:**
- Pre-launch market research (pain points, objections, existing solutions)
- Viral content pattern discovery across TikTok, Reels, Shorts
- Competitor messaging teardown (hooks, offers, CTAs)
- Audience language extraction for copywriting

## When NOT to Use
- Platform-specific queries (use native tools)
- Historical data >6 months old (use archived datasets)
- Regulated/protected content (no private data)
- Single-platform niche queries (too much noise, focus scope)

## Workflow

### 1. Define scope
Clarify: **topic**, **platforms** (2-3 max), **date window** (last 30 days typical), **output goal** (swipe file / brief / hypothesis).

### 2. Gather sources
Use `scrapecreators-api` endpoints:
| Platform | Endpoint |
|---|---|
| TikTok | `/v3/tiktok/profile/videos`, `/v1/tiktok/hashtags/popular` |
| Instagram | `/v1/instagram/user/reels`, `/v2/instagram/reels/search` |
| YouTube | `/v1/youtube/channel/shorts`, `/v1/youtube/search/hashtag` |
| Reddit | `/v1/reddit/subreddit`, `/v1/reddit/search` |
| X/Twitter | `/v1/twitter/search/top`, `/v1/twitter/user/tweets` |

For non-registered skill, scrape at human speed: 10-15 posts per platform.

### 3. Normalize metrics
Record: **views/plays**, **engagement** (likes+shares+comments), **source URL**, **hook/caption**. Compute per-account median for lift.

### 4. Cluster patterns
Group by: **hook formula**, **topic**, **format**, **tone**. Flag unclassified hooks (add to taxonomy).

### 5. Cite exactly
Every claim gets a `[source](url)` link. Never paraphrase audience language; quote it.

## Output Format

```markdown
# Social Intelligence Brief: {topic}

## Summary
- Platforms: TikTok, Instagram, Reddit
- Sample: 45 posts across 6 accounts
- Confidence: Medium (multiple sources)

## Top Patterns
| Pattern | Evidence | Example |
|---|---|---|
| "Steal this 4-line follow-up" hook | appears 4x in top performers | [source](url) |

## Sentiment Snapshot
- Positive: 34% (use case sharing)
- Neutral: 41% (observation)  
- Negative: 25% (bug reports, complaints)

## Audience Language (verbatim)
- "What I wish I knew before..."
- "The one thing that changed everything..."

## Next Steps
1. Test pattern as own hook
2. Mine negative posts for pain points
```

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "One viral post proves a pattern" | Need 3+ examples in top third to claim pattern |
| "Sentiment = opinions" | Sentiment drives behavior; track it |
| "I can summarize the hook from memory" | Quote verbatim or lose authenticity |

## Process
1. Research — Identify trend vectors, competitor signals, platform-specific behaviors
2. Extract — Pull posts, comments, transcripts; preserve raw data
3. Analyze — Cluster patterns, score lift vs baseline, sentiment tag
4. Report — Produce brief with citations, confidence labels, next-test recommendations

## Verification
- [ ] All sources cited with live URLs
- [ ] Per-platform baseline computed (median views)
- [ ] At least 3 patterns with ≥3 examples each
- [ ] Confidence label justified by source count