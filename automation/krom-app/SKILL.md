---
name: krom-app
description: Operate the Krom Android app (com.krom.android, Krom bank app)
  over adb — read Riwayat Transaksi (mutasi) and Detail Transaksi as payment
  evidence, navigate transfer/topup menus, and detect logged-out state. Use
  when verifying a bank transfer landed in Krom, checking Krom mutasi, or
  preparing a Krom transfer. Read-only by default; money movement only on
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
- device-control
- fintech
- indonesia
- krom
- mutasi
- payments
- p2p
- uiautomator
version: 1.0.0
category: automation
---

# Krom App (Android, via adb)

## Overview

Playbook for operating the Krom Android app (`com.krom.android`) through
adb: reading Riwayat Transaksi (mutasi) and Detail Transaksi as payment
evidence, navigating transfer/topup menus, and failing closed when logged
out. Verified live 2026-12-11 against Krom 1.4.8 on Android 16 (720×1640);
labels below are verbatim from that build (Indonesian UI) — re-verify after
app updates. Transport (pairing, Tailscale forwarding, dump discipline)
lives in [phone-harness](../phone-harness/SKILL.md); this skill is the
Krom-specific layer, sibling of [mybca-app](../mybca-app/SKILL.md) and
[flip-app](../flip-app/SKILL.md).

## When to Use

**Trigger phrases:**
- "check Krom" / "cek Krom" / "buka Krom"
- "did the transfer land in Krom" / "mutasi Krom masuk?"
- "read Krom mutasi" / "cek mutasi Krom"
- "prepare a Krom transfer"

- Verifying a buyer's payment actually landed (amount, direction, date,
  counterparty) before releasing a P2P order
- Reading mutasi when no statement API covers the account (phone fallback /
  cross-check against a mutasi API)
- Mapping or re-verifying Krom screens after an app update

## When NOT to Use

- Anything a statement/mutasi API already covers — phone is the fallback
  and evidence cross-check, not the primary path
- Executing a transfer/topup without the owner's explicit authorization for
  that exact amount + destination (see Hard Lines)
- Logged-out state: if `LoginActivity` with the **Masuk** button shows,
  stop and queue for the owner's login — there is nothing to read

## Hard Lines

- **Read-only by default.** Navigation + reading only. Never tap a final
  confirm/pay/transfer button, select a recipient to advance a flow, or
  toggle a setting unless the owner authorized that exact action, amount,
  and destination in this session.
- **Never type a PIN, password, or OTP** — even if the owner offers them in
  chat. Login is the owner's hand on the phone. If a PIN/biometric prompt
  appears anywhere, stop and hand it back.
- **Never enter amounts, account numbers, or search text** outside an
  authorized execution.
- **Never log the unmasked balance or account number.** Home shows both in
  plain text (`Tabungan Utama` card, `No. rek`); parse structure, report
  formats, and keep values off logs, files, and chat unless the owner
  explicitly needs them for the task at hand.
- **Structure-only reporting.** Report labels, formats, and statuses; never
  balances, names, amounts, or account numbers beyond what the owner
  explicitly needs.
- **Unknown status/subtitle never counts as success.** Only **Berhasil**
  (detail) and a verified direction (sign + subtitle agreeing) count as
  settled evidence. Incoming-row wording and pending/failed statuses are
  **unobserved** — treat anything else conservatively (manual review).
- **Lock screen = fail closed.** If the phone keyguard is showing, stop and
  queue for the owner; never attempt to bypass it.
- Leave the phone tidy: back out to the launcher/home when done; leave the
  session as found.

## Prerequisites

1. adb connection per [phone-harness](../phone-harness/SKILL.md); device
   shows as `device`, phone unlocked.
2. Krom installed: `adb shell pm list packages | grep krom` →
   `package:com.krom.android`.
3. **Owner already logged in.** Logged-out cold start lands on
   `LoginActivity`: **ID** / **EN** language toggle, **Uang Elektronik** /
   **Scan QRIS** labels, full-width **Masuk** button, no remembered-account
   hint. That screen is the logged-out signal: fail closed and ask the
   owner to log in. Never tap **Masuk** to "see what happens" — it leads
   to credential entry.
4. Session behavior/timeout is **unobserved**; login persisted across the
   verification pass. Re-check state on every launch.
5. Launch: `adb shell monkey -p com.krom.android -c
   android.intent.category.LAUNCHER 1`, wait, dump, confirm which state
   (Home `DashboardActivity` vs `LoginActivity`).

## Reading Screens (Krom dump behavior)

Follow phone-harness dump discipline (delete `ui.xml` first, timeout, verify
freshness, locate taps from the dump). **The login screen's sparse dump is
misleading**: only 5 text nodes there (canvas branding), but logged-in
screens dump rich — home ~119 nodes / 25 text, history ~68, detail ~47,
Aset/Lainnya ~95 — real labels, amounts, counterparty names. A dump-based
adapter can read Krom mutasi; OCR is not needed. No idle failures, no
debugging/root/accessibility block observed. FLAG_SECURE/screenshot
behavior is **unobserved** — dump is the proven reader; do not assume
screenshots work.

## Navigation Map

Bottom nav: **Home · Aset · Scan · Kartu · Lainnya** (Scan = QRIS camera;
do not open while mapping).

```
launch ─┬─ LoginActivity ─Masuk─► [credential gate — STOP]
        └─ (logged in) Home ─┬─ Transfer ─► recipient list ─Buat Transfer Baru─► bank picker
                             │                └─Riwayat Transaksi─► history ─row─► Detail Transaksi
                             ├─ Riwayat ─► history (same)
                             ├─ Isi Saldo ─► source-bank list
                             ├─ Semua Layanan ─► catalog
                             └─ nav: Aset · Scan (QRIS) · Kartu · Lainnya (profile/Settings)
```

Action classes: **READ-ONLY** (safe for evidence) · **MONEY-MOVING** ·
**ACCOUNT-CHANGING** (settings, applications, consent).

## Evidence Reading (primary use)

### Riwayat Transaksi (mutasi)

Home → **Riwayat**, or Transfer → **Riwayat Transaksi** (top-right). **No
PIN/biometric gate** after login — history and detail are readable
immediately.

- Title **Riwayat Transaksi**, search **Cari**. No filter chips observed;
  search only. Do not type into search outside an authorized task.
- Date-grouped list; group header **`DD Mon YYYY`** (Indonesian month
  abbreviation, format `05 Des 2026`); scrolling loads older groups.
- Row format (verbatim structure):
  - Counterparty **full name** (left) — not truncated in rows observed;
    stronger identity than myBCA's truncated descriptions.
  - Signed amount (right): **`-Rp<dot-thousands>`** outgoing. Whole
    rupiah, dot separators, no decimals observed. Parse exactly.
  - Subtitle **`Uang Keluar`** (outgoing).
  - **Incoming rows are unobserved** — presumably `+Rp…` / **Uang Masuk**,
    but that wording/sign is NOT verified. Direction must come from sign +
    subtitle agreeing, never one alone; unknown combos go to manual review.
- Rows are tappable → Detail Transaksi.

### Detail Transaksi (stronger evidence)

Row tap opens **Detail Transaksi** (READ-ONLY), **Bagikan** (share)
top-right — never tap share while mapping.

- Counterparty name in **UPPERCASE**, **`<Bank> • <account number>`**
  beneath it.
- **Ringkasan Transaksi** label/value pairs: **ID transaksi**
  (alphanumeric id), **Status** | **Berhasil**, **Total** | `Rp…`
  (unsigned, dot-thousands).
- **Detail Transaksi** section: **Kategori** | **Uang Keluar** (further
  fields, if any, below the fold/expandable — **unobserved**).
- Status wordings other than **Berhasil** (pending/failed) are
  **unobserved**; unknown status must never be treated as success.

Evidence from Krom = date group + full counterparty name + signed exact
amount + direction subtitle, corroborated by detail (status **Berhasil**,
transaction ID, bank + account) where the decision needs it.

## Home / Aset / Kartu / Lainnya (structure)

- **Home** (`DashboardActivity`): greeting `Halo,\n<NAME>`,
  notification/settings icons (not opened), account card **Tabungan
  Utama** with `Rp` + amount and `No. rek` + account number — **unmasked**;
  never log the values. **Detail** on the card. Quick actions: **Isi
  Saldo** · **Transfer** · **Riwayat**. Service grid: Buat Kantong, Buat
  Deposito, Seluler, E-Wallet, Uang Elektronik, Split Bill, PLN, **Semua
  Layanan**. **Transaksi Terakhir** section + **Lihat semua**.
- **Aset** (nav): title **Aset**, **E-Statement** entry, tabs **Semua** /
  **Kantong** / **Deposito**, **Total Saldo** card (`Rp` + amount,
  `+Rp… *` growth line, `Akumulasi bunga:`), **Daftar Aset** with
  **Urutkan dari** sort, asset cards (Tabungan Utama, Kantong Extra,
  Deposito Berjangka, `Bunga <x>% p.a` labels). READ-ONLY; values unmasked
  — do not log them.
- **Kartu** (nav): title **Kartu Krom**; empty state "Kamu Belum Punya
  Kartu Debit Krom" + **Request Sekarang** (ACCOUNT-CHANGING; never tap
  while mapping).
- **Lainnya** (nav, profile/settings): initials avatar, full name, email,
  `+62-…` phone (values never recorded), **Kuota Transaksi Gratis** card
  (`Berlaku selama periode <Bulan YYYY>`, `<n> dari 100` Gratis transfer &
  top up, `<n> dari 5` Gratis tarik tunai ATM), menu Aset,
  **E-Statement & SPT**, **Perbandingan Bunga**, **Money Journey**;
  **Settings** entry top-right (not opened). Map structure only.
- **Semua Layanan** (Home grid): catalog — **Aset** (Buat Kantong, Buat
  Deposito) · **Top Up & Bayar** (E-Wallet, Uang Elektronik, Seluler, PLN,
  Internet & TV, PDAM, BPJS, Angsuran Kredit, Asuransi, Kartu Kredit, PBB,
  Transfer VA, Voucher Game, Voucher Streaming) · **Lainnya** section
  below. All MONEY-MOVING once used; map structure, tap nothing.

## Transfer Entry (navigation only until execution is authorized)

Home → **Transfer**. No PIN gate to reach the list. Title **Transfer**,
**Riwayat Transaksi** link top-right, search **Cari**, tabs **Semua** /
**Favorit**. Saved-recipient rows: full name + **`<Bank> • <account
number>`** — verify a destination from the dump before any selection;
selecting a row advances the money-moving flow.

**Buat Transfer Baru** (bottom) → **Transfer Baru** bank picker: search,
**Email/No. Handphone**, **Transfer dengan Alias BI-Fast**, bank list
(BCA, Mandiri, BRI, Permata, SeaBank, Bank Neo Commerce, Krom, Jago, BNI,
…scrollable). Account-number entry and everything after are **unobserved**,
including where the PIN fires (expected at confirmation). Execution
screens are unmapped: do not improvise them.

## Isi Saldo (catalog only)

Home → **Isi Saldo**: title **Isi Saldo**, copy "Kamu bisa gunakan berbagai
metode sesuai bank pilihan kamu.", source-bank list (BCA, Mandiri
"Tersedia via Livin'", BRI, SeaBank, Bank Neo Commerce, Jago, Krom,
Permata, CIMB Niaga, …). VA/instruction flow after selecting a bank is
**unobserved**. MONEY-MOVING once used; map structure, tap nothing.

## Traps

| Trap | Reality |
|---|---|
| Login screen's 5-node dump read as "app is dump-blind" | Logged-in screens dump rich; only the login branding is canvas. Judge dumpability after login, not before |
| `LoginActivity` / **Masuk** treated as a step to tap through | It is the credential gate; fail closed, owner logs in |
| Unmasked balance/account on Home copied into logs or reports | Values are plain text in the dump; parse structure, never record them |
| Incoming row assumed `+Rp…` / **Uang Masuk** | Wording/sign unobserved; require sign + subtitle agreement, unknown combos → manual review |
| Unknown detail status treated as success | Only **Berhasil** is verified; pending/failed wordings unobserved |
| Amount parsed from detail **Total** as signed | Detail Total is unsigned `Rp…`; direction lives in the row sign + subtitle / **Kategori** |
| Recipient row tapped "just to see" | Selection advances a money-moving flow; authorization required |
| **Bagikan** on Detail Transaksi tapped while mapping | Share sheet leaks transaction detail; steer clear |
| **Request Sekarang** / Buat Kantong / Buat Deposito tapped | ACCOUNT-CHANGING applications; map structure only |
| **Scan** nav / **Scan QRIS** opened while mapping | Camera payment surface; MONEY-MOVING once used |
| Session assumed permanent | Timeout unobserved; re-check Home vs `LoginActivity` on every launch |

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "The tap returned success" | adb always reports success; verify the screen changed |
| "Logged out, I'll just log in — owner shared the PIN" | Never type a PIN/password/OTP, even if offered; owner logs in by hand |
| "Login dump is sparse, so OCR is required" | Logged-in screens are dump-rich; the login screen is the exception |
| "Sign is negative/positive, direction proven" | Require sign + subtitle agreement; incoming wording is unobserved |
| "Status isn't Berhasil but amount matches, close enough" | Unknown status never counts as settled evidence |
| "Selecting a saved recipient is just navigation" | Selection advances a money-moving flow; authorization required |
| "Balance is right there, I'll report it" | Unmasked ≠ reportable; structure-only reporting |
| "I'll screenshot instead of dumping" | FLAG_SECURE unobserved; dump is the proven reader |

## Verification

- [ ] `adb devices` shows the phone as `device`, unlocked; Krom state
      confirmed by dump (Home `DashboardActivity` vs `LoginActivity`)
- [ ] Every dump fresh (deleted `ui.xml` first, dump success verified)
- [ ] Every tap located from that fresh dump; screen change verified after
- [ ] Evidence claims cite date group + full name + signed exact amount +
      direction subtitle; detail **Status | Berhasil** + ID transaksi cited
      where available; unknown status/subtitle never counted
- [ ] No PIN/password/OTP typed; no confirm/pay/recipient selection
      without exact authorization; **Bagikan** / **Request Sekarang**
      untouched
- [ ] Report contains structure/formats only — no balance, account number,
      names, or amounts beyond the owner's explicit need
- [ ] Phone left tidy (launcher/home), session left as found

## Code Example

```bash
# Read mutasi as evidence (structure only in report)
ADB="adb -s <device>"   # USB serial or forwarded localhost port (phone-harness)
$ADB shell monkey -p com.krom.android -c android.intent.category.LAUNCHER 1
sleep 4
# dump_fresh: rm ui.xml, timeout 20 uiautomator dump, verify exit + fresh file
dump_fresh && grep -c "Masuk" ui.xml   # LoginActivity = logged out, STOP
# locate "Riwayat" from the tree, tap its center, dump_fresh, confirm
# "Riwayat Transaksi"; parse date groups "DD Mon YYYY", rows: full name,
# signed "-Rp<dot-thousands>", subtitle "Uang Keluar" — sign + subtitle
# must agree; incoming wording unobserved, unknown combos = manual review
```

## Related

- [phone-harness](../phone-harness/SKILL.md) — transport: pairing, Tailscale
  forwarding, dump discipline, verified taps, lock-screen handling
- [mybca-app](../mybca-app/SKILL.md) — sibling bank skill; same evidence
  discipline, myBCA-specific labels (PEND rows, truncated names)
- [flip-app](../flip-app/SKILL.md) — sibling app skill; Flip-specific labels
- Unobserved / TODO: incoming-row wording/sign, pending/failed status
  wordings, PIN location inside transfer flow, session timeout duration,
  FLAG_SECURE/screenshot behavior, Isi Saldo VA flow, Settings surface,
  history search/filter window bounds
