---
name: formal-property-verification
description: "Use when code that carries logic — state machines, money, permissions, parsers, protocols — needs correctness claims: six property kinds, tagged exhaustive or bounded or sampled, in a git-tracked ledger keyed by code hash."
domain: development
subdomain: software-development
author: oyi77
license: Apache-2.0
version: 1.0.0
category: development
tags:
  - formal-verification
  - properties
  - invariants
  - state-machine
  - exhaustive
  - bounded
  - sampled
  - ledger
  - spec
  - testing
triggers:
  - "formal verification"
  - "six properties"
  - "invariant check"
  - "property-based testing"
  - "state machine verification"
  - "prove correctness"
  - "verify logic exhaustively"
  - "bounded model check"
---

# Formal Property Verification

## Overview

A test suite checks the cases you wrote. A property check visits the states reachable in a small model, which is a different and a stronger kind of evidence — and the ledger keeps that evidence from silently rotting as the code changes. This skill extracts six property kinds from a well-defined code block, tags each result with the level it actually earns, and records it in a git-tracked ledger so a future change cannot silently invalidate a proof nobody re-read.

**Adapted from:** DeadInternetStudios/100x-engineer-skill (MIT) — six-property taxonomy, level labels, ledger/staleness mechanics. NOT adapted: the `100x` Node CLI, Playwright browser checks, or the `.100x/` state directory.

## When to Use

**Trigger phrases:**
- "verify this exhaustively"
- "what invariants must hold"
- "prove the state machine"
- "bounded model check"
- "formal property"

Use when the logic is expensive to get wrong: money math, permission gates, parsers, protocol state machines, resource allocation, or any transition function where a missed edge case is costly.

## When NOT to Use

- UI layout, copy, or visual polish — nothing to state; write a waiver instead
- Throwaway prototypes where the cost of a bug is near zero
- Code with no state or transitions (purely presentational components)
- You already have property-based tests covering the same range — use `development/agentic-quality-engineering` instead

## The Six Properties

| # | Kind | Question | Example |
|---|------|----------|---------|
| 1 | **State** | What can exist? | "A cart holds 0–99 items; each item is `{ sku, qty }` where `qty ≥ 1`" |
| 2 | **Transitions** | How can it change? | "`addItem(sku, qty)` appends or increments; `removeItem(sku)` decrements or removes" |
| 3 | **Preconditions** | When is a step allowed? | "`checkout()` requires `items.length > 0` and `payment.authorized == true`" |
| 4 | **Postconditions** | What is true after? | "After `checkout()`, `cart.items` is empty and `order.id` is set" |
| 5 | **Invariants** | What always holds? | "`sum(items.map(i => i.qty)) == cart.totalQty`" |
| 6 | **Liveness** | What must eventually happen, and under what fairness assumption? | "Every added item is eventually removable, assuming no concurrent callers" |

Each property must be falsifiable. "Money is handled correctly" is not a property; "refunded never exceeds paid, and paid never exceeds the order total" is.

## Claim Levels

Every check result is tagged with the level it earns, not the word "verified":

| Level | Meaning | What it licenses you to say |
|---|---|---|
| `exhaustive` | The model's reachable states were all visited within declared bounds | Holds for the model and its bounds — the model is a claim about the code, so a pass also depends on the model matching the code |
| `bounded` | The search stopped at a limit and found no violation in what it visited | Nothing was found in the visited subset. Not a proof. Never used to settle liveness |
| `sampled` | Random or chosen cases only | Finds bugs; silent about the rest. Never call it verified |

**Never write "verified" for a `sampled` or `bounded` check. Write the level.**

A liveness property is never decided on a bounded search — a bounded search that found nothing does not prove something eventually happens.

The claim levels `measured / inferred / guess` for reporting run results live in `skill://verification-before-completion`.

## The Ledger

Properties live in `verify/ledger.tsv`, tracked by git, one row per property:

```
id	property	covers	command	level	code_hash	status	synced
inv-total-qty	sum(items.qty) == totalQty	src/cart.ts	python -m pytest tests/cart_inv.py	exhaustive	a1b2c3d	holds	2026-12-03
pre-checkout	checkout() requires items > 0	src/cart.ts	python -m pytest tests/cart_pre.py	exhaustive	a1b2c3d	holds	2026-12-03
live-removable	every item eventually removable	src/cart.ts	python -m pytest tests/cart_live.py	bounded	a1b2c3d	holds	2026-12-03
```

### Staleness

The `code_hash` column is a short hash of the covered files at the time of the last green run. To detect staleness:

```bash
CURRENT=$(git hash-object src/cart.ts | cut -c1-7)
grep "cart.ts" verify/ledger.tsv | awk -v cur="$CURRENT" -F'\t' \
  '$6 != cur { print "STALE:", $1, "expected", $6, "got", cur }'
```

A row is **stale** when the covered code changed after the last green run. Read the diff, decide: no effect / model no longer matches / promise changed / bug introduced. Update the model, re-run the check, update the hash and `synced` date.

A row is **broken** when the last run failed. Do not weaken the property or the model to obtain a green — fix the cause.

## Process

### 1. Find the well-defined part

Look for functions of state: rules that take inputs and return outputs, steps that move an object between states, limits and permissions. If the rules sit inside screen or handler code, extract them into pure functions first — that is the most useful change.

### 2. Write the six properties

One sentence each, using the repository's own names. Every property must be capable of being false.

### 3. Pick the cheapest tool that can fail

| Tool | When it fits | Resulting level |
|---|---|---|
| Exhaustive state enumeration (small state space, ≤ ~100k states) | Small model, few parameters | `exhaustive` |
| Property-based test (`hypothesis`, `fast-check`, `proptest`) | Large input range | `sampled` |
| Bounded model checker (TLA+, Alloy, custom BFS with depth cap) | Multi-step, ordered events | `bounded` |
| Prover (Dafny, Lean, Kani) | Property must hold at every size | `exhaustive` (for the model) |

A hand-written test with forty edge cases is `sampled`, not `exhaustive`.

### 4. Show the check can fail

A check that has never failed proves nothing. Plant a real defect in a copy of the code (swap `floor` for `round`, remove a guard, change `>=` to `>`). Run the property check and confirm it reports `FAIL` with a message naming the defect. Undo the defect. Record the failing output as `verify/red/<id>.txt` — kept in git.

If the check stays green with the defect in place, the check is not exercising the code you thought it covered. Fix the check, not the defect.

### 5. Record and keep true

Add the row to `verify/ledger.tsv` with the level, the run command, and the code hash. Commit. A green run does not move the hash; only a re-run after a code change (with the diff read) moves it forward.

### 6. Check the seams

When two or more blocks are involved, write a system model whose steps call the real functions of several blocks. Check that A's guarantee meets B's precondition at every seam. The system model gets its own ledger row, covering every block it calls.

## Verification Checklist

- [ ] Six properties written for the logic block, or an explicit `none: <reason>` waiver
- [ ] Each property has a tool, a command, and a result
- [ ] Each result tagged `exhaustive`, `bounded`, or `sampled` — never just "verified"
- [ ] `verify/ledger.tsv` updated with the row, command, level, and code hash
- [ ] A planted defect was shown to fail the check; the red output kept in `verify/red/<id>.txt`
- [ ] If two or more blocks: system model written and checked at the seams
- [ ] Assumptions (concurrency, clock, network, untried values) stated in the row notes

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "It's too complex to verify formally." | You are not verifying the whole program. Extract the well-defined part — it is smaller than you think. |
| "The tests already cover this." | Tests cover the cases you wrote. Property checks quantify over every reachable state of the model. Different guarantees. |
| "Bounded search found nothing, so it's fine." | Bounded is not a proof. Say `bounded` and name the depth limit in the row. |
| "I'll add the ledger later." | Without the ledger, staleness is invisible and every proof becomes a claim nobody can check. The ledger is the point. |
| "Sampling is good enough." | Sampling finds bugs. It proves nothing about their absence. Label it `sampled` and stop there. |
| "Liveness can wait." | State what must eventually happen and what fairness it assumes. Even a rough sentence beats silence. |

## Integration

- `skill://plant-defect-proof` — the kept-red-run discipline; step 4 above is its concrete procedure for property checks
- `skill://verification-before-completion` — claim levels (`measured / inferred / guess`) for reporting results
- `skill://tdd-bug-reproduction` — Red-Green-Refactor for defect remediation; the Red step is a specific form of plant
- `skill://agentic-quality-engineering` — mutation testing and flaky-test detection at scale (automated planting + survival scoring)
- `skill://spec-driven-development` — the spec that names the properties is where this procedure should start

## Provenance

Adapted from [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) (MIT License): six-property taxonomy, level labels, and the ledger-with-code-hash staleness mechanic. That project credits [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT, © Lauren Tan) for the principle summaries. No wording is copied verbatim from either source.