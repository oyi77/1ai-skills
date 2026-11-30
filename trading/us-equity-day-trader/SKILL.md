---
name: us-equity-day-trader
description: "Use when conducting systematic US-equity day trading — scan thousands of charts for ORB/MOM setups, track breaking news and catalysts on watchlist, time entries with closed-bar confirmation, set stops/targets before entry, replay the rest of the session 10,000× against the stock's own recent bars to get honest odds, size the position from today's risk PASS, then route the exact order through the broker only after explicit user confirmation and platform approval."
domain: trading
subdomain: us-equity-day-trading
tags:
- day-trading
- us-equities
- orb
- opening-range-breakout
- catalyst
- simulation
- position-sizing
- risk-management
- paper-trading
version: '1.0.0'
author: oyi77
license: Apache-2.0
category: trading
status: active
risk_level: high
schema_version: '1.0'
dependencies:
- trading/orchestrator
- trading/executor
- trading/risk-manager
---

# US-Equity Day Trader — Concrete Artifact Chain

This skill implements a complete, auditable day-trading workflow for US equities.  
Every step produces a concrete artifact (JSON file) that feeds the next step.  
No prediction language. No background execution. Paper trading is the default.  
Live execution requires: exact-order risk PASS for today + explicit user "yes" + platform approval.

---

## When to Use

**Trigger phrases:**
- "us-equity-day-trader"
- "day trade US stocks with ORB setups"
- "scan for opening range breakout opportunities"
- "replay trade setup against historical session data"
- "run Monte Carlo simulation on today's trade plan"
- "size position from today's risk parameters"
- "execute trade after risk approval and user confirmation"

**Use when:**
- You need a complete, documented day-trading workflow for US equities
- You want offline, deterministic validation using fixture data
- You require audit trail: scanner → catalyst → entry → exit → replay → sizing → risk → broker
- You need paper-trading default with explicit live opt-in

**Do NOT use when:**
- You need crypto, forex, or futures trading (different session clocks, different data)
- You want a signal-only service without risk/sizing/execution chain
- You expect predictive probability — Time Machine replay gives descriptive odds only

---

## Architecture — 7-Stage Artifact Chain

| Stage | Skill | Input Artifact | Output Artifact | Key Invariant |
|-------|-------|----------------|-----------------|---------------|
| 1. Scan | `trader-scanner` | watchlist + market data | `trader/setups.json` | ORB/MOM logic, closed-bar only, NYSE clock |
| 2. Catalyst | `trader-news` | `trader/setups.json` | `trader/setups.json` (enriched) | SEC > headlines; public disclosure ≠ insider |
| 3. Entry | `trader-entry` | `trader/setups.json` | `trader/plan.json` | stop_rule, target_r, opening_range |
| 4. Exit | `trader-exit` | `trader/plan.json` | `trader/plan.json` (finalized) | 3 TP levels + SL; evidence tier disclosed |
| 5. Replay | `trader-timemachine` | `trader/plan.json` | `trader/timemachine.json` | 10k replays, 59 full sessions, fan-chart |
| 6. Sizing | `trader-budget` | `trader/timemachine.json` | `trader/orders.json` | max loss per order, daily cap, portfolio cap |
| 7. Risk | `trader-risk` | `trader/orders.json` | `trader/risk.json` | PASS/REDUCED/SKIP + fingerprint |
| 8. Broker | `trader-broker` | `trader/risk.json` + user yes | `trader/tickets.json` | paper default; live = fingerprint + fresh quote + user yes |

---

## Shared State Directory

All artifacts live in `trader/` (relative to working dir):

```
trader/
├── setups.json      # Scanner + Catalyst output
├── plan.json        # Entry + Exit output (trade plan)
├── timemachine.json # Replay output (odds, percentiles, fan chart)
├── orders.json      # Sizing output (exact orders with fingerprint)
├── risk.json        # Risk gate output (PASS/REDUCED/SKIP per order)
└── tickets.json     # Broker output (order tickets, status)
```

Each file is overwritten atomically (write temp → rename) so partial writes are never read.

---

## Stage 1: Scanner — `trader-scanner`

**Input:** watchlist (ticker list), 5-minute bars from Yahoo Finance (free, 60-day lookback)  
**Output:** `trader/setups.json` — candidate setups for today's session

**Setup types:**
- ORB (Opening Range Breakout): first 5–30 min range break, volume confirmation
- MOM (Momentum): pre-market gap + early-session continuation

**Invariants:**
- Closed-bar rules only — never act on forming bar
- New York time strictly: 09:30–16:00 ET session, half-days excluded
- Every bar → four ratios (O/C, H/C, L/C, C/C) vs previous close
- Output includes: symbol, setup_type, entry_trigger, entry_price, volume_ratio, opening_range_high/low, timestamp_ET

---

## Stage 2: Catalyst — `trader-news`

**Input:** `trader/setups.json`  
**Output:** enriched `trader/setups.json` with `catalyst` field per symbol

**Source priority (strict):**
1. SEC EDGAR filings (8-K, 424B, S-3, etc.) — primary, verifiable
2. Nasdaq Trader symbol directory — official listing data
3. House Clerk / Senate disclosures — political trade data
4. News headlines — **context only, never a catalyst alone**

**Rule:** A catalyst is a verifiable public disclosure (SEC filing, official announcement).  
A headline without a source filing is `catalyst: null` with `note: "headline only — not a catalyst"`.

---

## Stage 3: Entry — `trader-entry`

**Input:** enriched `trader/setups.json`  
**Output:** `trader/plan.json` — one trade plan per qualifying setup

**Plan fields:**
```json
{
  "symbol": "TSLA",
  "date": "2025-01-15",
  "setup_type": "ORB",
  "entry": 364.18,
  "entry_time": "09:45",
  "entry_bar": 3,
  "stop": 358.32,
  "stop_rule": "ORB-low - 0.10",
  "target": 370.04,
  "target_r": 1.0,
  "opening_range": { "high": 366.50, "low": 362.00, "bars": 5 }
}
```

**Rules:**
- Entry only on closed bar that breaks opening range
- Stop = opening range low − buffer (ORB) or VWAP − buffer (MOM)
- Target = entry + R-multiple × (entry − stop)
- Evidence tier (T1/T2/T3) disclosed in plan
- Gate verdict (FULL/REDUCED/SKIP) stated

---

## Stage 4: Exit — `trader-exit`

**Input:** `trader/plan.json` (draft)  
**Output:** finalized `trader/plan.json` with all three TP levels and SL

**Three profit targets:**
- TP1: 0.5R (scale out 50%)
- TP2: 1.0R (scale out 30%)
- TP3: 2.0R (runner 20%)

**Stop loss:** single hard stop at plan.stop  
**Evidence tier + Gate verdict** must appear in final plan.

---

## Stage 5: Replay — `trader-timemachine`

**Input:** `trader/plan.json`, Yahoo 5m bars (60-day)  
**Output:** `trader/timemachine.json`

**Method (descriptive, not predictive):**
1. Pool: all FULL sessions before plan date (59 sessions typical)
2. One replay: start at entry price, step through remaining bars of a random historical session
3. Apply stop/targets/TP1-3 mechanically — no discretion
4. 10,000 replays → odds, percentiles (P5/P50/P95), 24-bin P&L histogram, 160 sample paths

**Output includes:**
```json
{
  "plan": {...},
  "mc": {
    "p_win": 0.42,
    "p5": -2.1,
    "p50": 0.3,
    "p95": 4.8,
    "histogram": [[bin_center, count], ...],
    "sample_paths": [[bar_pnl, ...], ...]  // 160 paths
  },
  "history": {
    "orb_hits": 42,
    "sessions_tested": 231,
    "win_rate": 0.42
  }
}
```

**Limitation banner (always included):**
> ⚠️ Descriptive replay of recent history only. No fees, slippage, news shocks, regime change, or partial fills modeled. Odds describe what *would have happened* in the last ~59 sessions — not what *will happen*.

---

## Stage 6: Sizing — `trader-budget`

**Input:** `trader/timemachine.json`, account equity, risk config  
**Output:** `trader/orders.json` — exact orders with fingerprint

**Risk config (user-settable, conservative defaults):**
```json
{
  "max_loss_per_trade_usd": 100,
  "max_daily_loss_usd": 500,
  "max_portfolio_exposure_usd": 10000,
  "max_concurrent_positions": 3
}
```

**Sizing formula:**
```
shares = floor(max_loss_per_trade / (entry - stop))
```
Capped by daily loss, portfolio exposure, position count.

**Order fingerprint:** `SYMBOL|SIDE|SHARES|ENTRY_BAND` (e.g., `TSLA|BUY|8|364.18±0.05`) — verified by risk gate.

---

## Stage 7: Risk Gate — `trader-risk`

**Input:** `trader/orders.json`, today's market data  
**Output:** `trader/risk.json` — PASS/REDUCED/SKIP per order

**Checks per order:**
1. Format valid (symbol, side, shares > 0, entry band)
2. Asset type allowed (US equity only)
3. Short-sale validity (locate check placeholder)
4. Daily loss limit (cumulative today)
5. Trade count limit
6. Session window (09:30–15:55 ET for new entries)
7. Position size cap
8. Duplicate order check
9. **Price freshness:** entry quote < 5 min old (stale = REDUCED)

**Verdicts:**
- PASS: all checks clean → order eligible for broker
- REDUCED: warnings only (exits never blocked) → shares reduced
- SKIP: hard block → order not routed

**Exits are never blocked by risk limits.** Only new entries are gated.

---

## Stage 8: Broker — `trader-broker`

**Input:** `trader/risk.json` (PASS orders only) + explicit user confirmation  
**Output:** `trader/tickets.json`

**Execution conditions (ALL must hold):**
1. Risk gate returned PASS for exact fingerprint today
2. User typed explicit "yes" for this specific order in chat
3. Platform approval card clicked "Allow" (Claude's own approval mechanism)
4. Paper mode = true (default) OR live flag explicitly set

**Paper default:** `"paper": true` in every order. Live requires:
- `paper: false` in order
- Fresh quote (< 5 min)
- Matching fingerprint in today's risk PASS
- User "yes" + platform "Allow"

**No background execution.** No daemon. No scheduled loop. Every order is user-initiated in the current session.

---

## Run the Chain (CLI)

```bash
# 0. Prereqs: Python 3.10+, stdlib only (no pip install)
# 1. Scanner + Catalyst
python3 trader-scanner/scan.py --watchlist watchlist.txt --write
python3 trader-news/catalyst.py --write

# 2. Entry + Exit → plan
python3 trader-entry/entry.py --write
python3 trader-exit/exit.py --write

# 3. Replay (Time Machine)
python3 trader-timemachine/timemachine.py --write

# 4. Sizing
python3 trader-budget/size.py --write

# 5. Risk gate
python3 trader-risk/check.py

# 6. Broker tickets (paper by default)
python3 trader-broker/ticket.py show

# 7. Alerts (stops, targets, flat-close)
python3 trader-alerts/alerts.py add --from-plan
python3 trader-alerts/alerts.py check

# 8. Analyst fundamentals (optional)
python3 trader-analyst/facts.py TSLA

# 9. Political disclosures (optional)
python3 trader-pelosi/ptr.py index --member pelosi
```

**Tests (offline, fixtures):**
```bash
python3 -m unittest discover -s tests -v
# 315 tests pass on TSLA 5-minute bar fixtures
```

---

## Safety & Disclaimer

- **Paper trading default.** Live execution is a deliberate user choice — not a config default.
- **No prediction language.** "Matched rule" / "historical odds" — never "buy signal" / "will profit" / "edge".
- **Descriptive replay only.** Time Machine uses 59 sessions ±2 bars, no fees/slippage/news/regime. Use for sizing discipline, not probability forecasting.
- **Exact-order fingerprint + user yes + platform approval** required for any live order.
- **Educational tooling, not financial advice.** PASS = rule check passed, not recommendation.
- **Source priority:** SEC filing > official announcement > headline. Public disclosure ≠ insider information.

---

## Integration with 1ai-Skills

This skill **wraps and coordinates** the upstream day-trader tools (MIT, Jakeschincariol/day-trader-skill) without copying their source code. Attribution in CHANGELOG only if source code is actually copied.

**Handoffs with existing 1ai trading skills:**
- `trading/orchestrator` — calls this skill's pipeline stages; enforces human approval checkpoint
- `trading/executor` — receives PASS orders; enforces paper default + fingerprint + fresh quote
- `trading/risk-manager` — shares risk config schema; this skill's `trader-risk/check.py` is the implementation
- `trading/researcher` — provides watchlist / fundamental context
- `trading/strategist` — consumes `trader/setups.json` for higher-level portfolio decisions

---

## Verification Checklist

- [ ] `trader/` directory created atomically (temp → rename)
- [ ] All 7 artifact files produced in order with correct schemas
- [ ] Scanner: closed-bar only, NYSE clock, ORB/MOM logic verified on fixtures
- [ ] Catalyst: SEC filing priority enforced, headlines labeled "context only"
- [ ] Entry: stop_rule, target_r, opening_range present in plan
- [ ] Exit: 3 TP levels + SL + evidence tier + gate verdict in plan
- [ ] Replay: 10k runs, 59 sessions, limitation banner in output
- [ ] Sizing: fingerprint generated, caps respected
- [ ] Risk: PASS/REDUCED/SKIP per order, exits never blocked, price freshness
- [ ] Broker: paper default, live requires 4 conditions, no background execution
- [ ] Offline tests: `python3 -m unittest discover -s tests -v` → 315 pass
- [ ] Schema validation: `lint-skills.py --skill trading/us-equity-day-trader` passes