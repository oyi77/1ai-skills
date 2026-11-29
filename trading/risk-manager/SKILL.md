---
name: trading-risk-manager
description: Use when monitor portfolio risk, enforce position limits, and trigger
  stop-losses. Use when managing exposure across strategies.
domain: trading
author: oyi77
license: Apache-2.0
subdomain: trading
tags:
- algorithms
- manager
- markets
- risk
- trading
allowed-tools:
- Bash(trading:*)
- MCP(notion:*)
- MCP(slack:*)
- fs
- network
version: 1.0.0
category: trading
---


# Trading Risk Manager

## Overview

Calculate position sizes, validate trades against risk rules, and monitor portfolio exposure. The Risk Manager serves as the security checkpoint in the trading pipeline, ensuring no single trade or portfolio action exceeds predefined risk parameters. It implements position sizing algorithms, correlation checks, drawdown monitoring, and exposure caps to protect capital across all trading activities.

## When to Use

**Trigger phrases:**
- "trading risk manager"
- "Calculating optimal position sizes based on account risk percentage"
- "Validating individual trades against risk parameters before execution"
- "Monitoring total portfolio exposure and diversification"


- Calculating optimal position sizes based on account risk percentage
- Validating individual trades against risk parameters before execution
- Monitoring total portfolio exposure and diversification
- Implementing drawdown controls and circuit breakers
- Checking trade correlations with existing positions
- Generating risk reports for daily review and compliance
- Setting and enforcing risk limits across multiple accounts or strategies

## The Process

The risk pipeline calculates position sizes, validates trades, monitors exposure, enforces drawdown limits, and generates risk reports.


### 1. Calculate Position Size

Use standard risk-based position sizing formula:

```typescript
const accountBalance = 10000;
const riskPercent = 0.02; // 2% risk
const stopLossPips = 50;
const pipValue = 10; // $10 per pip for XAUUSD

const riskAmount = accountBalance * riskPercent;
const lotSize = riskAmount / (stopLossPips * pipValue);

console.log(`Recommended lot size: ${lotSize.toFixed(2)}`);
```

### 2. Validate Trade Against Risk Rules

Comprehensive trade validation before execution:

```typescript
const positions = await broker.getPositions();

// Check exposure cap
const totalExposure = positions.reduce((sum, p) => sum + p.lots, 0);
const maxExposure = 10;

if (totalExposure + newTrade.lots > maxExposure) {
  return { approved: false, reason: "Max exposure exceeded" };
}

// Check correlation
const correlation = await checkCorrelation(newTrade, positions);
if (correlation > 0.7) {
  return { approved: false, reason: "High correlation with existing positions" };
}

// Check drawdown
const drawdown = await calculateDrawdown();
if (drawdown > 0.10) {
  return { approved: false, reason: "Max drawdown exceeded" };
}

return { approved: true };
```

### 3. Monitor Portfolio Exposure

Track and report portfolio exposure metrics:

```typescript
const positions = await broker.getPositions();

const metrics = {
  totalLots: positions.reduce((s, p) => s + p.lots, 0),
  longLots: positions.filter(p => p.side === "buy").reduce((s, p) => s + p.lots, 0),
  shortLots: positions.filter(p => p.side === "sell").reduce((s, p) => s + p.lots, 0),
  maxLongShortExposure: Math.abs(
    positions.filter(p => p.side === "buy").reduce((s, p) => s + p.lots, 0) -
    positions.filter(p => p.side === "sell").reduce((s, p) => s + p.lots, 0)
  )
};

console.table(metrics);
```

### 4. Implement Drawdown Controls

```typescript
const maxDrawdownPercent = 0.10; // 10%
const currentDrawdown = calculateDrawdown();

if (currentDrawdown > maxDrawdownPercent) {
  return { approved: false, reason: "Max drawdown exceeded" };
}

// Halt all new trades if drawdown approaching limit
if (currentDrawdown > maxDrawdownPercent * 0.8) {
  await slack.alert({ channel: "#trading-alerts", text: "Drawdown warning" });
}
```

### 5. Generate Risk Reports

Create daily risk reports for review:

```typescript
const dailyRiskReport = {
  date: new Date().toISOString(),
  accountBalance: 10000,
  equity: 9500,
  margin: 2000,
  freeMargin: 7500,
  marginLevel: 475,
  totalDrawdown: 0.05,
  openPositions: 3,
  totalExposure: 2.5,
  maxDrawdown: 0.08
};

await notion.createPage("Risk Report", dailyRiskReport);
```

### 6. Order-Gate Invariants (loss control)

Absorbed from a reviewed day-trading pack — rules deeper than generic "approved: true" checks:

- **Exits are never blocked by day/exposure limits.** An order that only reduces a position is checked for format, asset type, and short-sale validity; daily loss, trade count, window, position cap, and duplicates become warnings for exits. Getting out must always be possible.
- **Measure risk from a fresh price.** For a market entry, use the higher of the plan's entry and a quote under 15 minutes old; stale prices are flagged, never silently trusted. A plan written at 10:15 cannot understate risk at 10:55 after the price ran up.
- **Batch orders simulate fills in file order.** A batch that is fine per order but breaches a daily limit together is blocked.
- **Verdicts are per exact order, time-stamped.** Fingerprint symbol, side, qty, stop, target, type; any edit invalidates the verdict, and yesterday's PASS never counts. PASS means "allowed to be shown to the user" — not a recommendation, not user consent.
- **Wall-clock discipline.** Market windows compute New York time (DST, weekends, NYSE holidays, early closes) — never the machine's local zone.
- **Count planned loss, not outcome.** Daily loss sums each entry's max loss at the stop, win or lose.
- **Never loosen a limit to make a trade pass.** Reduce size, revisit the plan with a fresh check, wait for the window, or skip — the agent never edits the user's limits.

## When NOT to Use

- Task is about portfolio management, not trading (use portfolio skills)
- Task is about financial analysis (use analysis skills)
- You need to analyze trade results (use analytics skills)
- Task is about risk management (use risk skills)
- You don't have trading capital
- Task requires financial advice (consult advisors)


## Red Flags

- **Position size exceeds risk parameters**: Risk manager failed or parameters incorrect; reject trade and investigate why parameters allowed excessive sizing
- **Portfolio drawdown approaching or exceeding limit**: Strategy may be underperforming in current market regime; consider pausing trading or adjusting parameters
- **Correlation check detects high correlation (>0.7)**: Portfolio lacks diversification; reject additional similar trades or reduce existing positions
- **Total exposure exceeds maximum set for account**: Position limits not being enforced; implement strict exposure caps across all incoming trades
- **Margin level drops below maintenance requirements**: Leverage too high; issue margin call or automatically reduce exposure
- **Risk calculations return zero or NaN**: Data quality issue or calculation error; verify inputs and implementation
- **Multiple position types from same strategy**: Strategy concentration risk; implement strategy-level exposure limits

## Risk Techniques

Advanced measures beyond fixed percentage sizing. Use these when the account grows beyond single-strategy exposure or when regulators/stakeholders ask "how much can we lose?"

### Value-at-Risk (VaR)

Portfolio loss threshold that is not expected to be exceeded with a given confidence over a horizon.

```typescript
// Historical VaR (95%, 1-day) — no distribution assumption
function historicalVaR(returns: number[], confidence = 0.95): number {
  const sorted = [...returns].sort((a, b) => a - b);
  const idx = Math.floor((1 - confidence) * sorted.length);
  return -sorted[idx];   // positive = loss at that quantile
}

// Parametric VaR (95%, 1-day) — assumes normality, use only for liquid, symmetric returns
function parametricVaR(returns: number[], confidence = 0.95, z = 1.645): number {
  const mean = returns.reduce((a, b) => a + b, 0) / returns.length;
  const variance = returns.reduce((a, b) => a + (b - mean) ** 2, 0) / returns.length;
  const sigma = Math.sqrt(variance);
  return -(mean - z * sigma);
}
```

Caveat: VaR tells you the threshold, **not** the loss beyond it. Always pair with CVaR.

### Conditional VaR (CVaR / Expected Shortfall)

Average loss in the tail beyond the VaR cutoff — the expected loss when the VaR is breached:

```typescript
function cvar(returns: number[], confidence = 0.95): number {
  const sorted = [...returns].sort((a, b) => a - b);
  const cutoff = sorted[Math.floor((1 - confidence) * sorted.length)];
  const tail = sorted.filter(r => r <= cutoff);
  return -(tail.reduce((a, b) => a + b, 0) / tail.length);
}
```

### Tail-Risk Rules

- Size positions to **CVaR, not VaR** — VaR hides the crash.
- Cap loss per tail event, not per average day: if your 95% VaR is 2%, plan cash for a 95% CVaR that may be 4–6%.
- **Fat tails**: crypto and micro-caps regularly breach parametric VaR; use historical VaR with a full cycle of data (including 2020, 2022, 2024 drawdowns) or stressed VaR.
- **Liquidity risk** compounds tail risk: a large position that cannot be sold at fair value turns a paper drawdown into a real one. Check daily volume before sizing >5% of book.

### Position Sizing by Risk Budget

```typescript
// Allocate risk budget, not capital: each strategy gets a slice of total allowed risk
function sizeByRiskBudget(account: number, strategyRisk: number, strategyVaR95: number): number {
  const budget = account * strategyRisk;            // e.g. 2% of equity
  return budget / strategyVaR95;                    // capital sized so VaR hits the budget
}
```

Budget is set first; position follows. Reverse the order and the account sizes itself.

## Verification


### Position Sizing Verification
- [ ] Lot size calculated correctly using risk formula
- [ ] Position size respects account balance and risk percentage
- [ ] Pip value correctly applied for different currency pairs
- [ ] Results match manual calculations for spot check

### Trade Validation Verification
- [ ] All risk checks applied consistently to incoming trades
- [ ] Trade approvals match expected risk profile
- [ ] Rejected trades logged with proper reasons
- [ ] Risk parameters configurable without code changes

### Exposure Monitoring Verification
- [ ] Total exposure tracked across all positions
- [ ] Long/short exposure tracked separately
- [ ] Net exposure calculated correctly
- [ ] Exposure limits enforced with appropriate alerts

### Drawdown Control Verification
- [ ] Drawdown calculated using correct formula (equity vs balance)
- [ ] Drawdown checks implemented before new trades
- [ ] Halt conditions properly trigger at set thresholds
- [ ] Drawdown metrics logged to Notion for audit

### Integration Verification
- [ ] Slack notifications sent on risk events
- [ ] Notion risk reports created on schedule
- [ ] Trade validation database records updated
- [ ] Risk reports include all required metrics for review

## Process

1. Analyze the task requirements
2. Apply domain expertise
3. Verify output quality

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "I will cut losses later" | Later never comes. Set stop-losses before entering any trade. |
| "This time is different" | It never is. Follow your strategy, not your emotions. |
| "I do not need to journal" | Journaling reveals patterns in your behavior. Track every trade. |