---
name: phone-harness
description: Use when an agent needs to control a real phone — iPhone via Mac iPhone
  Mirroring or Android via adb (open apps, tap, type, swipe, OCR the screen). Android
  path runs on this Linux workstation (adb), targets phonefarm devices. iOS path needs
  macOS + iPhone Mirroring. Use for phonefarm device debugging, OTP/2FA flows, or
  one-off device QA when adapters don't cover the flow.
domain: automation
author: oyi77
license: MIT
subdomain: device-automation
tags:
- adb
- android
- automation
- device-control
- ocr
- phonefarm
- phone
- tailscale
- uiautomator
- wireless-debugging
version: 1.1.0
category: automation
---

# Phone Harness

## Overview

Controls a real phone from the agent — iPhone via Mac iPhone Mirroring or Android via adb (open apps, tap, type, swipe, OCR the screen). Targets phonefarm devices for debugging, OTP/2FA flows, and one-off device QA.
## When to Use

**Trigger phrases:**
- "control my phone"
- "tap on the phone"
- "read the phone screen"
- "install/use phone-harness"

- One-off phone actions adapters don't cover: OTP/2FA prompts, Settings toggles,
  account switches, uninstalls, first-run dialogs
- Debugging a phonefarm device state (what app is foreground, what's on screen)
- Wiring a new farm workflow before promoting it into a phonefarm adapter
- Verifying an adapter change against a real device by hand

## When NOT to Use

- Anything doable via web/API — leave the phone alone (phonefarm adapters first)
- Recurring production farm workflows → implement in `1ai-phonefarm` adapters
  (`adapters/<platform>/mobile_adapter.py`), not ad-hoc harness scripts
- Tasks needing multi-touch (pinch), camera, or Face ID — unsupported
- iOS flows on this box — no macOS here; Linux workstation = Android-only

## Workflow

1. Install once (Android focus for this workstation):
   ```bash
   git clone https://github.com/ShawnPana/phone-harness ~/.phone-harness
   cd ~/.phone-harness && pip install -e .
   # or: read install.md in the repo and follow it
   phone-harness --doctor   # verify adb + device chain
   ```
2. Set Android default (this box has no macOS/iPhone Mirroring):
   ```bash
   phone-harness config set platform android
   ```
3. Drive the device (helpers pre-imported):
   ```python
# task: dismiss a first-run dialog on the farm device
# step: OCR, tap the right label, verify
open_app("chrome"); wait_stable()
tap_ui("Got it")          # label from accessibility tree — exact, no misreads
   ```
4. Verify after every action — adb reports nothing about outcomes; a tap on
   empty space "succeeds". Use `wait_for_app(...)`, `wait_for_text(...)`, or
   one `ocr()` check. Batch only steps already watched working.
5. Keep the phone awake for long tasks: `phone-harness android awake --bg`,
   then `phone-harness android rest` at the end.

Key helpers: `ocr()`, `ui()`, `find_nodes()`, `tap_ui()`, `tap_text()`,
`screenshot()`, `open_app()`, `back()`, `current_app()`, `list_apps()`,
`swipe()`, `scroll()`, `type_text()`, `press()`.

## Remote Android over Tailscale (wireless debugging)

When the phone is not on USB or the same LAN but is on the owner's Tailscale
network, adb still works: wireless-debugging adbd listens on the phone's
tailnet address, and adb is plain TCP. adb itself has **no proxy support**,
so if the workstation reaches the tailnet only through an HTTP CONNECT tunnel
proxy, put a small TCP forwarder in front:

```
adb ──► 127.0.0.1:<port> ──► forwarder ──CONNECT──► tunnel proxy ──► phone tailnet IP:<port>
```

Pairing flow (owner drives the phone; agent never guesses codes):

1. Owner: Settings → Developer options → **Wireless debugging** ON →
   **Pair device with pairing code**. Owner reads out the pairing code and
   pairing port, plus the connect port on the main wireless-debugging screen.
   The IP shown on the phone may be its Wi-Fi or tailnet address — use the
   tailnet address with the same ports when connecting remotely.
2. Start one forwarder per port (pairing port and connect port differ),
   then pair and connect through localhost:
   ```bash
   echo <pairing-code> | adb pair 127.0.0.1:<pairing-port>
   adb connect 127.0.0.1:<connect-port>
   adb devices   # must show "device", not offline/unauthorized
   ```
3. The pairing code is short-lived and single-purpose: use it once, never
   store it in files, memory, or logs. Pairing persists — reconnecting later
   needs only the current connect port while wireless debugging stays on.
   Ports change when wireless debugging restarts; a dead connect port usually
   means it toggled off or the port rotated — ask the owner for the current
   port instead of re-pairing blindly.
4. Pairing grants full adb access (shell, screen read, taps). Owner can
   revoke anytime: wireless debugging OFF or "Revoke authorizations".
   First connection to a new tailnet address may need the owner's network
   approval — expect a wait, don't retry-hammer.

Minimal forwarder (one per target port): listen on 127.0.0.1, for each
connection open a socket to the tunnel proxy, send
`CONNECT <phone-ip>:<port> HTTP/1.1`, check for `200`, then relay bytes both
ways (thread per direction; forward any bytes already read past the CONNECT
response headers). Tolerate a slow CONNECT — approval can take a while.

## Screen-Reading Discipline (uiautomator)

- **Verify dump freshness.** `uiautomator dump` fails on animated/React/
  WebView screens (`ERROR: could not get idle state.`) and a failed dump
  leaves the previous `ui.xml` in place — parsing it acts on a stale tree.
  Always: delete `ui.xml` first, run dump under `timeout`, check exit status
  and that a fresh file was written, only then parse.
- **Locate taps from the dump, never fixed coordinates.** Nav bars shift when
  banners appear/disappear, tiles rotate, sheets remember scroll. Find the
  target node's bounds in the fresh tree and tap its center.
- **Verify after every tap** that the screen actually changed (fresh dump or
  screenshot) before issuing the next action; slow transitions mean a tap
  aimed at the old screen can land on the new one.
- WebView/SDK screens may dump as a single scene node or nothing — fall back
  to screenshot/OCR there, never blind-tap by position in sensitive apps.
- **Leave the device tidy**: back out to the app's home screen (or the state
  you found it in) when done; restore awake settings (`android rest`).

## Anti-Rationalization Table

| Rationalization | Reality |
|-----------------|---------|
| "The tap returned success" | adb always reports success; verify screen state changed |
| "I'll tap Connect/Continue myself" | Connection/unlock is the user's job; STOP and ask |
| "I'll type the PIN" | Never type a PIN; ask the user to unlock |
| "Screenshot pixel coords are fine for tap()" | iOS only: convert via `image_point()`; Android is 1:1 |
| "One big batch is faster" | Unverified batches fail silently; batch only proven steps |
| "uiautomator dump is stuck" | Known hang on React/WebView screens; use timeout + OCR fallback |
| "The dump file exists, so it's current" | Failed dumps leave the old ui.xml; delete first, verify freshness |
| "Coordinates from last session still work" | Banners/tiles/scroll shift layout; locate taps from a fresh dump |
| "I'll store the pairing code for next time" | Pairing codes are short-lived; pairing persists, codes never get stored |
| "Connect failed, re-pair from scratch" | Port probably rotated/wireless debugging toggled; ask owner for current connect port first |

## Verification

- [ ] `phone-harness --doctor` passes
- [ ] `adb devices` shows target device
- [ ] Named what should change before acting; verified it changed after
- [ ] Every dump was fresh (old ui.xml deleted, dump success checked)
- [ ] Tap targets located from the fresh tree, not remembered coordinates
- [ ] No settings/messages/purchases without explicit user approval
- [ ] Device left tidy (home screen / original state, awake settings restored)

## Code Example

```bash
PHONE_HARNESS_PLATFORM=android phone-harness <<'PY'
# task: confirm TikTok is foregrounded on the farm device
# step: launch, wait, read current app
open_app("com.zhiliaoapp.musically")
wait_stable()
print(current_app())
PY
```

## Ecosystem Notes (1ai-phonefarm)

- Farm adapters already own `screencap`/`uiautomator`/`input` plumbing
  (`adapters/*/mobile_adapter.py`, `backend/services/screen_assertions.py`) —
  prefer them for production flows.
- phonefarm `adapters/tiktok/ocr.py` (tesseract-based) predates this skill for
  OCR; phone-harness OCR uses the accessibility tree on Android — cheaper and
  exact where a tree exists, tesseract where custom rendering wins.
- Skill is generic-purpose; register farm-specific flows in the phonefarm repo,
  not here.
