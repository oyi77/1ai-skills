---
name: influencer-outreach
description: Use when running influencer and creator campaigns end-to-end — discovery, vetting, outreach, negotiation, brief, tracking — across Instagram, TikTok, YouTube, LinkedIn, and other public platforms. Use when relevant to launch, UGC, affiliate, or sponsorship work.
domain: marketing
category: marketing
author: oyi77
license: Apache-2.0
subdomain: marketing
tags:
- influencer
- marketing
- outreach
- creator
- partnership
- growth
version: 2.0.0
triggers:
- "influencer outreach"
- "find creators"
- "creator campaign"
- "UGC campaign"
- "sponsorship outreach"
---

# Influencer Outreach Skill

## Overview

Develop and manage influencer/creator partnerships. Discovery, vetting, outreach, negotiation, tracking. For **campaign execution** (delivery, whitelisting, paid amplification) pair with `marketing/paid-ads` and `content/multi-platform-distribution`.

## When to Use

**Trigger phrases:**
- "influencer outreach"
- "find creators"
- "creator campaign"
- "UGC campaign"
- "sponsorship outreach"

**Use cases:**
- Building prospect lists for a niche
- Planning UGC, affiliate, seeding, or sponsored content
- Managing creator communication
- Vetting audience fit and engagement quality

**When NOT to use:**
- Finding one-off collaborators for a single post (use personal DMs instead)
- B2B account-based selling (use cold email / sales skills)
- Platform analytics alone without outreach intent

## Core Workflows

### 1. Discovery
Build candidate list from public profile/search endpoints (e.g. `scrapecreators-api`: `/v1/instagram/profile`, TikTok search users, YouTube channel details). Variables: niche keywords, region, platform, size band, content fit.

### 2. Vet & Score
Score each creator 1-5 on:
- **Niche fit** — content clearly matches category
- **Audience fit** — country/language match when public data supports it
- **Reach** — followers + recent views (not the only signal)
- **Engagement quality** — comments look real and on-topic
- **Brand safety** — controversy, mismatch, off-brand history
- **Contactability** — public business contact/profile links only

### 3. Outreach
- Personalized first message: reference specific content, why this creator, what you offer
- No spray-and-pray DMs; no purchased lists; no private contact scraping (see Guardrails)
- Offer clarity: deliverable, usage rights, exclusivity, timeline, fee
- One example of past partnership or media kit if available

### 4. Negotiation & Brief
- Fee vs product-only vs affiliate; set usage rights + exclusivity windows explicitly
- Written brief: hook/messaging, mandatory mentions, do-nots, disclosure requirements (e.g. `#ad`), posting window, revision limits
- Give creative latitude; over-scripting kills authenticity

### 5. Track & Report
Log: creator, platform, date, cost, deliverable, live URL, metrics when shared (reach, views, engagement, clicks). Metrics visibility varies; label "self-reported" when applicable.

## Quality Guardrails
- Label sample size and confidence where based on self-reported metrics
- Separate one loud comment from a repeated theme
- Don't equate follower count with fit
- Don't present non-public data as fact

## Process
1. Discover — build candidate list from public sources (social profiles, search, link-in-bio)
2. Vet — score 1-5 on niche fit, audience fit, reach, engagement, brand safety, contactability
3. Outreach — personalized message referencing real content; clear offer terms
4. Negotiate — fee/product-only/affiliate, usage rights, exclusivity, timeline, disclosure
5. Track — log creator, cost, deliverable, live URL, metrics; report per-campaign

## Verification
- [ ] Fit/engagement score justified with public evidence or labeled "self-reported"
- [ ] Outreach message references real content (no fabricated familiarity)
- [ ] Terms (usage, exclusivity, timeline, fee) explicit in writing
- [ ] Disclosure requirements per FTC/platform rules stated
- [ ] Tracking log updated with live content and results

## Common Pitfalls
- Treating high followers as proxy for results
- Pitching before vetting audience match
- Forgetting creative approval/brand-safety step before posting
- No tracking of cost-per-engagement across creators

## Related Skills
- `research/social-intelligence` — audience/sentiment research before outreach
- `marketing/paid-ads` — for amplification/paid usage rights
- `content/multi-platform-distribution` — if you also distribute your channel content