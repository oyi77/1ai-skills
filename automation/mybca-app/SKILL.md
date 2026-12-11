---
name: mybca-app
description: Operate the myBCA Android app (com.bca.mybca.omni.android, BCA bank
  app) over adb — read mutasi (Account Transactions) and Activity history as
  payment evidence, navigate transfer/payment menus, and detect session expiry.
  Use when verifying a bank transfer landed in BCA, checking BCA mutasi, or
  preparing a BCA transfer. Read-only by default; money movement only on
  explicit owner authorization.
domain: automation
author: oyi77
license: MIT
subdomain: device-automation
tags:
- adb
- android
- automation
- bank
- bca
- device-control
- fintech
- indonesia
- mutasi
- payments
- p2p
- uiautomator
version: 1.0.0
category: automation
---

# myBCA App (Android, via adb)

## Overview

Playbook for operating the myBCA Android app
(`com.bca.mybca.omni.android`) through adb: reading mutasi and Activity
history as payment evidence, navigating transfer/payment menus, and failing
closed on session expiry. Verified live 2026-12-11 against myBCA 2.24.0 on
Android 16 (720×1640); labels below are verbatim from that build (English UI)
— re-verify after app updates. Transport (pairing, Tailscale forwarding,
dump discipline) lives in [phone-harness](../phone-harness/SKILL.md); this
skill is the myBCA-specific layer, sibling of
[flip-app](../flip-app/SKILL.md).

## When to Use

**Trigger phrases:**
- "check BCA" / "cek myBCA" / "buka myBCA"
- "did the transfer land in BCA" / "mutasi BCA masuk?"
- "read BCA mutasi" / "cek mutasi BCA"
- "prepare a BCA transfer"

- Verifying a buyer's payment actually landed (amount, direction, date,
  counterparty) before releasing a P2P order
- Reading mutasi when no statement API covers the account (phone fallback /
  cross-check against a mutasi API)
- Mapping or re-verifying myBCA screens after an app update

## When NOT to Use

- Anything a statement/mutasi API already covers — phone is the fallback
  and evidence cross-check, not the primary path
- Executing a transfer/payment without the owner's explicit authorization
  for that exact amount + destination (see Hard Lines)
- Logged-out state: if the session-expired dialog or landing screen shows,
  stop and queue for the owner's re-login — there is nothing to read

## Hard Lines

- **Read-only by default.** Navigation + reading only. Never tap a final
  confirm/pay/transfer button, select a beneficiary to advance a flow, or
  toggle a setting unless the owner authorized that exact action, amount,
  and destination in this session.
- **Never type a PIN, password, or OTP** — even if the owner offers them in
  chat. Login is the owner's hand on the phone. If a PIN/biometric prompt
  appears anywhere, stop and hand it back.
- **Never enter amounts, account numbers, or search text** outside an
  authorized execution.
- **Structure-only reporting.** Report labels, formats, and statuses; never
  balances, names, amounts, or account numbers beyond what the owner
  explicitly needs for the task at hand.
- **PEND rows are not settled evidence.** A mutasi row dated "PEND" is
  not-yet-posted; it does not prove funds settled. Wait for the posted row.
- **Truncated names never prove sender identity alone.** Mutasi description
  names are cut with "…"; a truncated match is a lead, not proof. Corroborate
  with exact amount + direction + date, and Activity detail where available.
- **Lock screen = fail closed.** If the phone keyguard is showing, stop and
  queue for the owner; never attempt to bypass it.
- Leave the phone tidy: back out to the launcher/home when done. Do not tap
  **Log Out** — the session is the owner's to end.

## Prerequisites

1. adb connection per [phone-harness](../phone-harness/SKILL.md); device
   shows as `device`, phone unlocked.
2. myBCA installed: `adb shell pm list packages | grep mybca` →
   `package:com.bca.mybca.omni.android`.
3. **Owner already logged in.** Sessions expire; on cold start an expired
   session shows the dialog **"Your session is already expired. Please
   login again."** with an **OK** button → logged-out landing screen
   (greeting, masked remembered account, **Change Account**, quick actions
   Flazz / NFC Pay / Scan QRIS / Order & Dine, full-width **Login** button,
   desc `landing_login_button`). That wording is the reliable logged-out
   signal: fail closed and ask the owner to re-login. Never tap Login to
   "see what happens" — it leads to the PIN gate.
4. Launch: `adb shell monkey -p com.bca.mybca.omni.android -c
   android.intent.category.LAUNCHER 1`, wait, dump, confirm which state
   (home vs session-expired dialog vs landing).

## Reading Screens (myBCA dump behavior)

Follow phone-harness dump discipline (delete `ui.xml` first, timeout, verify
freshness, locate taps from the dump). myBCA dumps cleanly: real text nodes
plus content-descriptions on every screen reached, no blank tree, no idle
failure, no debugging/root/accessibility block observed (logged-out or
logged-in). Stable anchors: `login_landing_screen`, `landing_login_button`,
`home_screen`, `home_top_content`, `CloveTabItem_Account Transactions`
(tab descs), `myaccount_tab_*`, and **Setting** / **Log Out** / **Back**
descs. FLAG_SECURE/screenshot behavior is **unobserved** — dump is the
proven reader; do not assume screenshots work.

## Navigation Map

Bottom nav: **Home · Activity · For You · My Account** (center QRIS-style
button between Activity and For You).

```
launch ─┬─ session-expired dialog ─OK─► landing ─Login─► [PIN gate — STOP]
        └─ (logged in) Home ─┬─ Account Transactions card ─► mutasi
                             ├─ Main Menu grid: Transfer · Payment & Top Up ·
                             │    Investment · Lifestyle · e-Statements/Flazz ·
                             │    Cardless · Bank Products · Protection · All Menus
                             ├─ NFC Pay / QRIS Tap (payment surfaces)
                             ├─ Setting icon ─► Settings
                             └─ Log Out (never tap)
Activity (nav) ─► Transaction | Others tabs ─► row tap ─► detail sheet
My Account (nav) ─► Saving | Investment | Credit tabs ─► account cards
```

Action classes: **READ-ONLY** (safe for evidence) · **MONEY-MOVING** ·
**ACCOUNT-CHANGING** (settings, applications, consent).

## Evidence Reading (primary use)

### Mutasi — Account Information / Account Transactions

Home → **Account Transactions**. **No PIN/biometric gate** after login —
mutasi is readable immediately.

- Header: **"Account Information"**, **"Account No."** + number,
  **"Active Balance"** masked (`IDR ••••••••`), account type
  **"TAHAPAN - IDR"**, timestamp `"DD Mon YYYY HH:MM:SS UTC+7"`.
- Tabs: **Account Transactions** · **Card** · **Pocket**.
- **Search** field (placeholder "Search") with two icon buttons; the first
  opens the period selector. Do not type into Search outside an authorized
  task.
- Month grouping header (e.g. "December"); rows newest first; scrolling
  loads older rows in place.
- Row format (verbatim structure):
  - Left date column: stacked **day / month-abbr / year** for posted rows;
    **"PEND"** instead of the date for today's not-yet-posted rows.
  - Description line, truncated with **"…"**. Shapes observed:
    `DDMM/FTSCY/WS<digits> <amount> <COUNTERPARTY NAME>`,
    `TRANSFER   DR <code> <NAME>`, `TARIKAN ATM DD/MM <…>`.
  - Type line carrying direction: **`TRSF E-BANKING CR`** /
    **`TRSF E-BANKING DB`** / **`BI-FAST CR`** / **`TARIKAN ATM`**
    (CR = credit/in, DB = debit/out).
  - Amount line: **`IDR <comma-thousands>.<2 decimals>`**
    (format `IDR 1,000,000.00`); **no +/- sign** — direction comes only
    from the type line. Parse the amount exactly; `.00` decimals are normal.
- Rows are **not tappable** — no per-row detail, no reference number in the
  list. Evidence from mutasi = date (posted, not PEND) + type/direction +
  exact amount + description name (truncated — corroborate, never sole
  proof of identity).

### Period selector (older months)

Mutasi → first icon beside Search: title **"Savings & Current Accounts"**,
account + type, **"Select Period"**, month rows **"<MONTH> <YEAR>"** each
with a **SHOW** action, **"Select Another Period"**. Month-by-month only —
there is no free date range on this surface. Opening the selector is
read-only; SHOW changes only the view.

### Activity tab + detail sheet (stronger evidence, app-initiated only)

Bottom nav → **Activity**. No PIN gate. Tabs **Transaction** / **Others**;
month grouping; rows: counterparty name, `IDR <amount>`, type text (e.g.
"Transfer to BCA Account"), status **"Successful"**, stacked date column.

Row tap opens a detail sheet (READ-ONLY): title **"Transfer Successful"**,
timestamp `"DD Mon YYYY HH:MM:SS"`, amount, label/value pairs —
**Beneficiary Name**, **Beneficiary Account**, **Transaction Type**,
**Transfer Currency** ("IDR - Indonesian Rupiah"), **Source of Fund**
(masked account), **Source Currency**, **Transfer Amount**, **Remarks**,
**Reference No.** (alphanumeric). Actions **View Details** / **Done**.

Activity covers only transactions initiated in-app, not all mutasi — but
where it exists it is the stronger proof: explicit status, second-precision
timestamp, beneficiary name + account, reference number.

## Home / My Account / Settings (structure)

- **Home**: Setting + Log Out icons (descs), greeting "HELLO, \<name\>",
  "BCA ID", "Account: \<number\>", masked Active Balance, Account
  Transactions card, Main Menu grid (+ Edit), NFC Pay / QRIS Tap entries.
  Balance is masked by default; unmasking is **unobserved** (may be
  PIN-gated) — do not attempt it outside an authorized task.
- **My Account**: tabs **Saving · Investment · Credit**
  (`myaccount_tab_*`); **"View All Balances"** unmask affordance (not
  tapped; gating unobserved); Savings Account card ("TAHAPAN - IDR",
  number, masked balance, **"View Account Transactions & Info"** → mutasi);
  BCA Syariah portfolio connect entry (ACCOUNT-CHANGING).
- **Settings** (Home → Setting): Search; **Account** section — Personal
  Information · Debit Card · Credit Card · Proxy Address · Digital
  Approval · Manage OneKlik · Change Paylater Status · myBCA Keyboard
  (toggle) · Smartwatch Connection (toggle); **Personalization** — BCA ID
  Personalization. Map structure only; never toggle.
- **All Menus**: catalog with Search; **Transfer** section mirroring the
  Transfer menu; **Lifestyle** (Order & Dine, …). Scrollable.

## Transfer Menu (navigation only until execution is authorized)

Home → **Transfer**. No PIN gate to reach the menu. Entries with subtitles:
**BCA Account** · **Other Banks** · **Forex to Other Banks** ·
**Proxy Address** · **Virtual Account** · **Sakuku** ·
**Import Beneficiary List** · **Underlying Documents**.

**Other Banks** first screen ("Transfer to Other Banks"): search
**"Search Transfer Beneficiary"**, **"Transfer to new beneficiary"** entry,
saved-beneficiary rows = name / bank name / account number. Verify a
destination from the dump before any selection; selecting a row advances
the money-moving flow. Where the PIN fires inside the flow (expected at
confirmation) is **unobserved** — the flow was not advanced. Execution
screens are unmapped: do not improvise them.

## Payment & Top Up (catalog only)

Home → **Payment & Top Up**: Search; **Favorite** grid (e-Wallet · PLN ·
Mobile Data · Software Voucher · Education · Donasi & Zakat · Roaming),
**Telecommunication** (Mobile Data · Phone Credit · Telkom/Indihome ·
Post Paid · eSIM · Roaming), **Bills** (PLN · Water · BPJS · Internet &
Cable TV, …). All MONEY-MOVING once used; map structure, tap nothing.

## Traps

| Trap | Reality |
|---|---|
| Session-expired dialog read as an error to dismiss-and-continue | It means logged out; OK leads to the landing screen, not account data. Fail closed, queue for owner re-login |
| Landing screen greeting/masked account read as logged-in | The landing screen remembers the account while logged out; only Home (bottom nav present) proves a live session |
| PEND row counted as settled funds | PEND = not yet posted; evidence requires the posted row |
| Amount sign inferred from description | Amount line has no sign; direction is only in the type line (CR/DB). `TRANSFER DR …` descriptions exist — read the type line, not vibes |
| Truncated counterparty name matched loosely | Names cut with "…" collide; require exact amount + direction + date, corroborate identity elsewhere |
| Mutasi row tapped for detail | Rows are not tappable; detail exists only in Activity (app-initiated transfers) |
| Balance needed for a decision | Masked by default (`IDR ••••••••`); unmasking unobserved and possibly PIN-gated — ask the owner, don't probe |
| Period selector treated as date-range search | Month-by-month SHOW only; plan evidence reads around month boundaries |
| Quick actions on landing (Scan QRIS / NFC Pay / Flazz) | Payment surfaces reachable pre-login; MONEY-MOVING once used — never tap while mapping |
| Change Account / Log Out tapped while navigating | Both end or switch the owner's session; locate taps from the dump and steer clear |

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "The tap returned success" | adb always reports success; verify the screen changed |
| "Session expired, I'll just log in — owner shared the PIN" | Never type a PIN/password/OTP, even if offered; owner logs in by hand |
| "PEND row, amount matches, close enough" | Not-yet-posted is not settled; wait for the posted row |
| "Name matches (truncated), sender proven" | Truncation collides; corroborate with amount + direction + date |
| "Selecting a saved beneficiary is just navigation" | Selection advances a money-moving flow; authorization required |
| "I'll unmask the balance to check" | Unmasking is unobserved/possibly PIN-gated; masked is the default for a reason |
| "I'll report the balances/amounts I saw" | Structure-only reporting; values stay on the phone unless the owner needs them |

## Verification

- [ ] `adb devices` shows the phone as `device`, unlocked; myBCA state
      confirmed by dump (Home vs session-expired vs landing)
- [ ] Every dump fresh (deleted `ui.xml` first, dump success verified)
- [ ] Every tap located from that fresh dump; screen change verified after
- [ ] Evidence claims cite posted (non-PEND) rows: date + type/direction +
      exact amount; Activity detail cited where available
- [ ] No PIN/password/OTP typed; no confirm/pay/beneficiary selection
      without exact authorization; Log Out / Change Account untouched
- [ ] Report contains structure/formats only, no personal values
- [ ] Phone left tidy (launcher/home), session left as found

## Code Example

```bash
# Read mutasi as evidence (structure only in report)
ADB="adb -s <device>"   # USB serial or forwarded localhost port (phone-harness)
$ADB shell monkey -p com.bca.mybca.omni.android -c android.intent.category.LAUNCHER 1
sleep 4
# dump_fresh: rm ui.xml, timeout 20 uiautomator dump, verify exit + fresh file
dump_fresh && grep -c "Your session is already expired" ui.xml  # >0 = logged out, STOP
# locate "Account Transactions" from the tree, tap its center, dump_fresh,
# confirm "Account Information"; parse rows: date|PEND, description…,
# type line (… CR/DB), "IDR <comma-thousands>.00" — PEND rows are not settled
```

## Related

- [phone-harness](../phone-harness/SKILL.md) — transport: pairing, Tailscale
  forwarding, dump discipline, verified taps, lock-screen handling
- [flip-app](../flip-app/SKILL.md) — sibling app skill; same evidence
  discipline, Flip-specific labels
- Unobserved / TODO: PIN location inside transfer flow, balance unmasking
  (gating), session timeout duration, FLAG_SECURE/screenshot behavior,
  Card/Pocket tabs, For You tab, e-Statements surface
