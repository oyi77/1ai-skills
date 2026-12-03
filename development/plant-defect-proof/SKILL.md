---
name: plant-defect-proof
description: "Use when a test, check, or verification command is green and about to be trusted: plant a real defect in a scratch copy, confirm the check reports FAIL, and keep that failing output as evidence beside the green pass."
domain: development
subdomain: software-development
author: oyi77
license: Apache-2.0
version: 1.0.0
category: development
tags:
  - verification
  - testing
  - planted-bug
  - red-run
  - negative-control
  - proof-of-failure
  - mutation
  - check-effectiveness
triggers:
  - "prove the check can fail"
  - "plant a bug"
  - "show it fails"
  - "negative control"
  - "red-run evidence"
  - "check effectiveness"
  - "mutation proof"
  - "keep the failing run"
---

# Plant-Defect Proof

## Overview

A green check that has never reported FAIL proves nothing. It may be testing the wrong thing, testing a subset that excludes the bug, or silently passing on every input. The plant-defect-proof discipline closes that gap: before trusting any check, plant a real defect in a copy of the code, confirm the check reports FAIL with a message naming the defect, then **keep the failing output as evidence** in the repository next to the green pass.

The red-run file is the proof the check works. The green-run file is the proof the code works. Both are required.

## When to Use

**Trigger phrases:**
- "prove the check can fail"
- "plant a bug to test the test"
- "negative control"
- "keep the red run"

Use when:
- A new test, linter rule, or verification script is about to be trusted for the first time
- A CI check is being introduced or modified
- A formal property has been extracted and a check written for it (see `skill://formal-property-verification`)
- A check has been passing for a long time and nobody remembers what it actually catches

## When NOT to Use

- The check is a well-known standard tool (e.g. `pytest`, `tsc`, `eslint`) with documented behavior — the ecosystem has already proven it fails on bad code
- You are running an existing suite unchanged and the red-green cycle for the specific bug was already demonstrated in this session
- The check is a pure compile or type check — if the code doesn't compile, the failure is self-evident

## The Rule

> A check that has never failed on a defect you planted is not a check. It is a ritual.

## Process

### 1. Identify the defect to plant

Choose a defect that the check is supposed to catch. It must be:
- A real logic error (not a syntax error the compiler catches anyway)
- Specifically the kind of bug the check exists to find
- Small enough to undo cleanly (one-line edit, one removed guard)

Examples:

| Check | Defect to plant |
|---|---|
| Money rounding invariant | Change `Math.floor(total / n)` to `Math.round(total / n)` |
| Auth guard precondition | Remove `if (!user.admin) throw` |
| Parser edge case | Remove the `if (input === '') return` guard |
| Timeout enforcement | Change `setTimeout(fn, 5000)` to `setTimeout(fn, 50000)` |
| Null check postcondition | Remove `?? defaultValue` from a field access |

### 2. Plant it in a copy — never in the project

For file-level checks, use a throwaway copy:

```bash
# Copy the project to a scratch directory (no .git, no state dir)
mkdir -p /tmp/plant-test
git archive HEAD | tar -x -C /tmp/plant-test
# Apply the defect
# ... edit the file in /tmp/plant-test ...
# Run the check against the copy
cd /tmp/plant-test && <check-command> | tee .verify/red/<check-id>.txt
```

For single-file checks, copy just the file:

```bash
cp src/cart.ts /tmp/cart.ts.plant
# edit /tmp/cart.ts.plant to introduce the defect
# run the check on the copy, tee output to red file
```

**Never plant the defect in the actual project files.** The copy exists so a mistake in the undo step cannot corrupt the codebase.

### 3. Confirm the check reports FAIL

Run the check against the planted copy. The output must:
- Report a failure (non-zero exit code or explicit FAIL/ERROR line)
- Name the defect or the violated property — not just "1 test failed"
- Point at the specific assertion or guard that caught it

If the check stays green with the defect in, **the check is broken**. Fix the check, not the defect. Common causes:
- The check tests the wrong function or file
- The check's assertions are too weak (e.g. `assert result is not None` when it should be `assert result == expected`)
- The check is never reached because a precondition silently filters the input
- The check is mocked away in the test environment

### 4. Keep the red output

Save the failing output to `verify/red/<check-id>.txt` (or `.verify/red/<check-id>.txt` in the project). The file is tracked by git. It is the evidence that the check can fail.

```
# verify/red/inv-total-qty.txt
# Planted defect: Math.floor → Math.round in splitTotal
# Command: python -m pytest tests/test_cart_inv.py -k total_qty
FAIL tests/test_cart_inv.py::test_total_qty_invariant
AssertionError: sum of item quantities (3) != totalQty (4)
  cart.items = [{sku: A, qty: 1}, {sku: B, qty: 2}]
  cart.totalQty = 4
  Expected: 3
```

### 5. Undo the defect, confirm green

Restore the original code (or delete the copy). Run the check again. Confirm it reports PASS. Save or note the green output.

### 6. Record the pair

The check is proven when both pieces of evidence exist:

| File | Proves |
|---|---|
| `verify/red/<check-id>.txt` | The check catches the defect — it can fail |
| Green run output (test log, CI artifact, or inline note) | The code satisfies the property — it passes when correct |

Commit both. A future reader can see that the check was demonstrated to work, not just that it was written.

### 7. Re-prove on modification

When the check or the covered code changes significantly, plant a new defect and confirm the check still catches it. A check that passed its plant-defect proof six months ago may have rotted.

## Integration with Other Skills

| Scenario | This skill + |
|---|---|
| New formal property extracted | `skill://formal-property-verification` — plant a defect in the property's model |
| Bug fix with regression test | `skill://tdd-bug-reproduction` — the Red step IS the plant; keep the red output |
| Pre-completion gate | `skill://verification-before-completion` — the green claim requires a proven check |
| Mutation testing at scale | `skill://agentic-quality-engineering` — automate planting many defects and score survival |

## Verification

- [ ] A defect was planted in a **copy** (never in the project files)
- [ ] The check reported FAIL with a message naming the defect
- [ ] The failing output is saved to `verify/red/<check-id>.txt` and committed
- [ ] The defect was undone and the check confirmed green
- [ ] The green output is recorded (CI log, inline, or saved file)
- [ ] Both the red file and the green evidence are in the repository

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "It's obviously a good test, I can see it." | Reading the test is not running it against a defect. Plant one. |
| "Planting a bug is a waste of time." | Five minutes now prevents silent false confidence for months. |
| "The test suite already has coverage." | Coverage means the line was executed. It does not mean the assertion would catch a bug on that line. |
| "I'll remember it's fragile." | You won't. The red file is the durable record. |
| "It's just a simple check." | Simple checks are the ones most likely to be vacuous. Prove it. |
| "The CI will catch it if it's wrong." | CI runs the same check you just wrote. If the check is broken, CI is broken too. |

## Related Skills

- `skill://formal-property-verification` — six-property taxonomy; this skill provides the "show it can fail" step
- `skill://verification-before-completion` — the green claim requires a proven check
- `skill://tdd-bug-reproduction` — Red-Green-Refactor; the Red step is a specific form of plant
- `skill://agentic-quality-engineering` — mutation testing at scale (automated planting + survival scoring)
- `skill://old-coder` — see `references/gauntlet.md` for the negative-control pattern applied to grep and lint checks

## Provenance

The "show the check can fail" mechanic and the kept-red-run-as-evidence pattern are adapted from [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) (MIT License) — specifically the must-not-break red-file discipline and the `verify mutate` concept. That project credits [pstack](https://github.com/cursor/plugins/tree/main/pstack) (MIT, © Lauren Tan) for related principle summaries. This skill contains no wording from either source verbatim.
