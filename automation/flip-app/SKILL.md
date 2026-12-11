---
name: flip-app
description: Operate the Flip Android app (id.flip, Indonesian money-transfer app)
  over adb — read transaction history and detail screens as payment evidence, navigate
  transfer/top-up flows, and map screens safely. Use when verifying a Flip disbursement,
  checking Flip transaction status, reading Flip mutasi/history, or preparing a Flip
  transfer. Read-only by default; money movement only on explicit owner authorization.
domain: automation
author: oyi77
license: MIT
subdomain: device-automation
tags:
- adb
- android
- automation
- device-control
- flip
- fintech
- indonesia
- payments
- p2p
- uiautomator
version: 1.0.0
category: automation
---

# Flip App (Android, via adb)

## Overview

Playbook for operating the Flip Android app (`id.flip`) through adb: reading
transaction evidence (history list + detail screens), navigating the transfer
and top-up flows, and avoiding the app's automation traps. Verified live
2026-12-11 against Flip 4.31.0 on Android 16 (720×1640); labels below are
verbatim from that build — re-verify after app updates. Transport (pairing,
Tailscale forwarding, dump discipline) lives in
[phone-harness](../phone-harness/SKILL.md); this skill is the Flip-specific layer.

## When to Use

**Trigger phrases:**
- "check Flip" / "cek Flip" / "buka Flip"
- "did the Flip transfer go through" / "transfer Flip berhasil?"
- "read Flip history" / "riwayat transaksi Flip"
- "prepare a Flip transfer/top-up"

- Verifying a disbursement actually landed (recipient, bank, account, amount,
  status) before marking a P2P order paid
- Reading transaction status when no API/session path exists (phone fallback)
- Mapping or re-verifying Flip screens after an app update

## When NOT to Use

- Anything an API/session integration already covers — phone is the fallback
  and evidence cross-check, not the primary path
- Executing a transfer/top-up without the owner's explicit authorization for
  that exact amount + destination (see Hard Lines)
- Features that are WebView/SDK surfaces with no readable text (Bantuan,
  Pinjaman, Dana Tunai, Sedekah, Pay with CC, Play & Earn, A+ Rewards) —
  nothing reliable to automate there; see `screen-map.md`

## Hard Lines

- **Read-only by default.** Navigation + reading only. Never tap Bayar, Kirim,
  Konfirmasi, Ajukan, "Transfer Lagi ke Tujuan Ini", "Pakai" (voucher), or any
  final/confirm button unless the owner authorized that exact action, amount,
  and destination in this session.
- **Never type a PIN, password, or OTP.** Flip has two PINs (PIN Masuk,
  PIN Transaksi). If a PIN screen appears, stop and hand the phone to the
  owner. Cold start and browsing need no PIN (session persists).
- **Never enter amounts, account numbers, or recipient data** outside an
  authorized execution. Selecting a saved recipient starts a money-moving
  flow — treat it as such.
- **Structure-only reporting.** Report labels, formats, and statuses; never
  balances, recipient names, amounts, account numbers, or transaction IDs
  beyond what the owner explicitly needs for the task at hand.
- **Unknown status is never success.** Only the exact DONE markers below count
  as completed. Anything else is "not proven done" — escalate, don't guess.
- Leave the phone tidy: back out to the Beranda (home) tab when done.

## Prerequisites

1. adb connection to the phone per [phone-harness](../phone-harness/SKILL.md)
   (USB, wireless debugging, or Tailscale forwarder). `adb devices` must show
   the device as `device`, not `offline`/`unauthorized`.
2. Flip installed and already logged in by the owner:
   `adb shell pm list packages | grep id.flip` → `package:id.flip`.
   (Package is `id.flip`, not `com.flip.id`.)
3. Phone has working DNS/internet. If Flip shows the banner
   **"Tidak terhubung ke Flip"** + **"Muat Ulang"**, the home content is
   cached and tabs won't load — this is a phone network problem (broken
   Private DNS / VPN DNS), not an app problem. IP connectivity can work while
   all hostname resolution fails. Report it; fixing phone network settings is
   the owner's call.
4. Launch: `adb shell monkey -p id.flip -c android.intent.category.LAUNCHER 1`,
   wait ~4 s, dump, confirm home (bottom nav labels below).

## Reading Screens (Flip-specific dump behavior)

Follow phone-harness dump discipline (delete `ui.xml` first, timeout, verify
freshness, locate taps from the dump). Flip adds three failure modes:

1. **Idle failure**: animated screens (Beranda, Flip Deals, cashback pages,
   some sheets) intermittently fail with `ERROR: could not get idle state.`
   A failed dump leaves the previous `ui.xml` in place — parsing it means
   acting on a **stale tree**. Always delete first and check dump success.
2. **WebView scenes**: Bantuan, Pinjaman, Dana Tunai, Sedekah, Pay with CC
   dump as a single `WEBVIEW_SCENE` node. Some WebViews expose text after
   loading, most never do. Screenshot/OCR is the only fallback; none of these
   are evidence surfaces.
3. **Slow transitions**: feature/WebView screens can take >5 s. A tap issued
   against the previous screen's coordinates can land on the new screen.
   Verify the screen changed after every tap before the next one.

Coordinates are never stable: bottom-nav Y shifts when banners appear or
disappear (observed: "Transaksi" label center y=1445 with the offline banner,
y=1557 without), home tiles rotate between sessions, and sheets remember
scroll position. Locate every tap target from a fresh dump.

## Navigation Map

Bottom nav: **Beranda** · **Flip Deals** · **Transfer** (raised center
button) · **Transaksi** · **Bantuan**.

```
Beranda ─┬─ avatar → Akun → Kelola Akun
         ├─ inbox icon → Notifikasi
         ├─ balance card → Super Flip by Aladin → Riwayat Transaksi Saldo
         ├─ Koin Flip → coin sheet → Riwayat Transaksi Koin
         ├─ Top Up button → Top Up Saldo → (Transfer Bank/VA | Indomaret) → amount → …
         ├─ QRIS button → QR scanner
         ├─ product grid / Semua Produk sheet → feature screens (screen-map.md)
         ├─ Promo card → Promo | Misi tabs
         └─ Paket Aktif card → Langganan (subscription voucher quotas)
Flip Deals (nav) → deals landing → merchant/voucher pages (WebView, see Traps)
Transfer (nav) → sheet "Mau transfer ke mana?" → Rekening Bank | E-Wallet | Banyak Tujuan
Transaksi (nav) → Riwayat Transaksi → filters / transaction detail
Bantuan (nav) → Pusat Bantuan (WebView, unreadable)
```

Action classes: **READ-ONLY** (safe for evidence) · **MONEY-MOVING** ·
**ACCOUNT-CHANGING** (settings, applications, consent). Full catalog of the
secondary features (Semua Produk, Flip Globe, Pulsa & Bills, Flip Emas, Akun,
etc.) is in [screen-map.md](screen-map.md).

## Evidence Reading (primary use)

### Transaksi list

Tap **Transaksi**. Screen: title **"Riwayat Transaksi"**, **"Download"**
button, search **"Cari nama atau bank tujuan"**, filter buttons
**"Jenis Transaksi"** and **"Metode Pembayaran"**, section
**"Transaksi Sebelumnya"**, date-grouped rows.

- Row: recipient name + **"Rp…"** amount (dot thousands separators, no
  decimals), subtitle, status word right-aligned.
- Row content-desc format: `"<name>, <subtitle>, Rp…, <status>"` — a cheap
  pre-filter without opening the detail.
- Subtitles encode the funding path: **"Dari Saldo"**, **"Saldo ke \<Bank\>"**
  (saldo-funded), **"\<Bank\> ke \<Bank\>"**, **"via \<Bank\>"** (top-up).
- Statuses observed in list: **"Berhasil"** (success), **"Dibatalkan"**
  (cancelled). Pending/failed list wording is **unobserved** — treat any
  other status as not-done.
- Filters: Jenis Transaksi sheet ("Filter dari Jenis Transaksi", "Atur
  Ulang", "Terapkan Filter") offers Saldo Transfer, Bayar QRIS, Transfer
  Bank, Flip Globe, E-Wallet, Kartu Kredit, Pulsa, …; Metode Pembayaran
  sheet ("Filter dari Metode") offers Transfer Bank, Virtual Account, QRIS,
  E-Wallet, Saldo, Koin. Opening a filter sheet is read-only; applying one
  changes only the view.

### Bank-transfer detail (Berhasil) — the disbursement evidence screen

Tap a transfer row. Verbatim layout:

- Title **"Status Transaksi"**
- Reference node **"ID Transaksi #ST…"** (alphanumeric after `#ST`)
- Status sentence **"Transaksi berhasil diproses"** + timestamp
  `"<d> <Bulan> <yyyy> <HH:MM> WIB"` — this sentence is the DONE marker
- Standalone amount node **"Rp… "** (dot separators, trailing space)
- Label/value pairs (label left, value right, same row):
  **"Penerima"** | recipient name · **"Bank Penerima"** | bank ·
  **"Nomor Rekening"** | account number · **"Pengirim"** | sender ·
  **"Transfer melalui"** | "PT Fliptech Lentera"
- Buttons: **"Unduh"** / **"Bagikan"** (read-only) ·
  **"Transfer Lagi ke Tujuan Ini"** (MONEY-MOVING — never tap) ·
  **"Edit & Cetak Bukti Bayar"** (opens a sheet with "Jumlah Transfer",
  "Biaya Admin" original vs discounted, optional extra admin fee input —
  view only, never type)

This screen carries name + bank + account + exact amount + reference: enough
to verify an intent (beneficiary name, destination account, exact amount)
before marking anything paid. Require all of: DONE sentence present, amount
exactly equal, recipient name matches, account matches. Any mismatch or
missing field = no observation, escalate.

### QRIS detail (Berhasil)

Title **"Transaksi Berhasil"**; reference **"ID Transaksi #QT-…"** (digits);
**"Transaksi berhasil diproses"** + timestamp with seconds; big "Rp…"
amount; pairs **"Jumlah Pembayaran"** | Rp value, **"Nama Tujuan"** |
recipient, **"Lokasi Tujuan"**, **"Sumber Dana"** | "Saldo"; buttons
"Unduh" / "Bagikan" / "Detail Transaksi" / "Butuh bantuan?".

### Cancelled detail (Dibatalkan) — different layout

Title "Status Transaksi"; progress stepper **Buat → Cek → Teruskan →
Terkirim**; status chip **"Dibatalkan"**; reference format **"ID#<digits>"**
(no space — different from the Berhasil `#ST…` format); recipient + amount;
message "Transaksi dibatalin atas permintaanmu. Kalo kamu udah transfer ke
Flip, silakan ajuin refund, ya."; buttons **"Ajukan Refund"**
(ACCOUNT-CHANGING — never tap), "Detail Transaksi", "Butuh bantuan?".

"Detail Transaksi" bottom sheet: "ID#…", recipient, account number,
"Jumlah Transfer", "Biaya Admin", "Metode Transfer" (e.g. "Transfer Bank
BCA"), **"Kode Unik"** Rp value, "Total Transfer". This is the
bank-transfer-funded (non-saldo) shape: sender transfers amount + unique code
to Flip, the code returns as Koin Flip. The stepper layout is the likely
pending shape too — pending wording itself is **unobserved**; never map it
to DONE.

### Balance / saldo history

Beranda balance card ("Super Flip by Aladin ›") → **"Nomor Rekening
Aladin"**, "Ringkasan Bagi Hasil", "Riwayat Bagi Hasil", button
**"Cek Riwayat Transaksi Saldo"**. READ-ONLY; this is the saldo evidence
surface. "Koin Flip" info opens a sheet (1 Koin = Rp1, fee/pulsa use only,
expires in 6 months) with "Cek Riwayat Transaksi Koin".

## Transfer Flow (navigation only until execution is authorized)

Center nav **Transfer** opens a bottom sheet **"Mau transfer ke mana?"**:

1. **Rekening Bank** — "Transfer ke 100+ bank Indonesia"
2. **E-Wallet** — "Top up ke 5 e-wallet di Indonesia"
3. **Banyak Tujuan** — "Ke banyak bank & e-wallet dalam 1 transfer"
   (title "Banyak Tujuan Sekaligus"; add destinations after the first)

### Rekening Bank recipient screen

- "Halo, \<first name\>" / "Mau kirim ke mana? Flip bikin hemat"
- Search **"Cari nama, bank atau nomor rekening"**
- **"Tujuan Favorit"** then **"Tujuan Tersimpan"** sections (header collapses
  to "Transfer ke Rekening Bank" on scroll, search stays sticky)
- Recipient row: name, subtitle **"<Bank> • <account number>"**, star
  (filled = favorite). Row content-desc: `"<NAME>, <Bank> • <account>"` — the
  dump exposes the exact destination, so verify name + bank + account from
  the tree **before** any selection. Selecting a row starts the
  money-moving flow.
- Floating **"+ Tujuan Baru"** → bank picker sheet **"Pilih Bank Tujuan"**,
  search "Cari bank", **"Bank Terpopuler"** (BCA, BNI, BRI / BRI VA, BSI,
  Mandiri / Mandiri VA, Seabank/Bank BKE), **"Semua Bank"** alphabetical
  (100+). Row content-desc: `"Rekening <bank_code>"` (e.g. `Rekening bca`,
  `Rekening kesejahteraan_ekonomi` for Seabank/Bank BKE). Account-number
  entry + name-check screen after bank pick: **unobserved**.

### E-Wallet recipient screen

Mirrors bank screen: search "Cari nama, e-wallet atau nomor HP",
**"E-Wallet Tersimpan"** rows (name + "<Provider> • <phone number>"),
"+ Tujuan Baru" → **"Pilih E-Wallet Tujuan"**: ShopeePay, DANA, GoPay /
Gojek Driver, iSaku (badge "Sedang gangguan" = disrupted), LinkAja, OVO.

### Execution screens — UNOBSERVED, do not improvise

Amount entry → confirmation (fee/admin lines, voucher application,
source-of-funds Saldo vs bank transfer + kode unik) → PIN → processing →
success have **not been mapped yet** (pending an owner-authorized small real
transfer; owner enters the PIN). Until mapped: navigate no further than
recipient selection, and only with authorization. When authorized, record
exact labels and update this skill — never guess confirmation-screen layout.

Cost note: subscription vouchers (**Langganan** screen via Paket Aktif card:
"Transfer Bank: <n>/<quota>", "Top Up E-Wallet: <n>/<quota>") determine
whether a transfer is free; check quota before quoting disbursement cost.

## Top Up Flow

Beranda **Top Up** button → title **"Top Up Saldo"**:

- **Top Up Online**: card **"Transfer Bank / Virtual Account"** ("+9 Bank
  Lainnya")
- **Top Up Tunai**: card **"Indomaret"** (cash at store — not executable
  remotely)

Both lead to the amount screen: account card ("Super Flip by Aladin",
balance, name), amount field **"Rp 0"**, quick chips **50rb · 100rb · 200rb
· 300rb · 500rb · 1jt**, in-app numeric keypad (key content-descs are
`undefined-<key>`, e.g. `undefined-1`, `undefined-delete`), CTA
**"Top Up Saldo"**. Method/bank selection, VA number / payment instruction,
and success screens: **unobserved** (pending authorized real topup). Note:
online topup completes only when the owner pays the VA from their bank app —
generating a VA is not the same as funds landing; verify via Transaksi /
saldo history afterwards.

## Traps

| Trap | Reality |
|---|---|
| Dump succeeded, tree looks fine | Idle-failed dumps leave the previous `ui.xml`; without delete-first + freshness check you parse a stale screen |
| "Tidak terhubung ke Flip" banner | Phone DNS/network is broken; home is cached, tabs won't load. Not fixable from adb — owner's network settings |
| Flip Deals voucher WebView | Back key, in-page Back, and edge-swipe are all no-ops there. Escape = force-stop + relaunch (cold start needs no PIN): `adb shell am force-stop id.flip` |
| Fixed tap coordinates | Nav Y shifts with banners, home tiles rotate, sheets remember scroll. Locate from a fresh dump every time |
| Promo tiles (Cashback / TikTok Shop / Flip Voucher) | Route to Flip Deals affiliate WebViews; dump idle-fails, screenshot/OCR only |
| "Ajukan" / loan banners / Pinjaman / Dana Tunai | Partner WebViews (Adapundi/Easycash) with login + consent. ACCOUNT-CHANGING — never enter data, never consent |
| Play & Earn / A+ Rewards | Third-party SDK/mini-program activities, no text nodes, tracking-consent prompts. Never consent |
| Reference format is uniform | Berhasil bank transfer `#ST…`, QRIS `#QT-…`, Dibatalkan `ID#<digits>` — parse per layout, not one regex |
| Status "Berhasil" in list = proven | List row is a pre-filter; proof is the detail screen's DONE sentence + exact amount + name + account |
| Two PINs are interchangeable | PIN Masuk ≠ PIN Transaksi (Akun → Kelola Akun). Which gates execution is unobserved; owner enters either |

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "The tap returned success" | adb always reports success; verify the screen changed |
| "It's just selecting a saved recipient" | Selection starts a money-moving flow; verify destination from the dump first, authorization required |
| "Status looks successful enough" | Only "Transaksi berhasil diproses" (detail) / "Berhasil" (list) count; unknown wording is not DONE |
| "I'll type the PIN, owner told me" | Never type a PIN/password/OTP, even if offered; owner enters it on the phone |
| "Amount is close / fee explains the difference" | Evidence matching is exact-amount; a difference is a mismatch to escalate, not to explain away |
| "WebView has no text, I'll tap by position" | Blind taps in money apps land on confirm buttons; screenshot/OCR or stop |
| "I'll report the balance/amounts I saw" | Structure-only reporting; values stay on the phone unless the owner needs them for the task |

## Verification

- [ ] `adb devices` shows the phone as `device`; Flip foreground confirmed by dump
- [ ] Every dump was fresh (deleted `ui.xml` first, dump exit checked)
- [ ] Every tap target was located from that fresh dump, screen change verified after
- [ ] Evidence claims cite the detail screen (DONE sentence + amount + name + account), not just a list row
- [ ] No PIN/password/OTP typed; no confirm/pay/apply tapped without exact authorization
- [ ] Report contains structure/formats only, no personal values
- [ ] Phone left on Beranda tab

## Code Example

```bash
# Read the Transaksi list as evidence pre-filter (structure only in report)
ADB="adb -s <device>"   # USB serial or forwarded localhost port (phone-harness)
$ADB shell monkey -p id.flip -c android.intent.category.LAUNCHER 1
sleep 4
# dump_fresh: rm ui.xml, timeout 20 uiautomator dump, verify exit + fresh file
dump_fresh && grep -o 'text="Transaksi"[^>]*bounds="[^"]*"' ui.xml  # locate nav from tree
# tap center of that bounds, wait, dump_fresh again, confirm "Riwayat Transaksi"
# rows: content-desc "<name>, <subtitle>, Rp…, <status>" — open detail to prove DONE
```

## Related

- [phone-harness](../phone-harness/SKILL.md) — transport: pairing, Tailscale
  forwarding, dump discipline, verified taps
- [screen-map.md](screen-map.md) — full secondary-feature catalog (Semua
  Produk, Flip Globe, Pulsa & Bills, Flip Emas, Akun, …) with action classes
- Unobserved / TODO: transfer + topup execution screens, pending status
  wording, new-recipient account entry, Skor Kredit tile (rotated off home
  during mapping)
