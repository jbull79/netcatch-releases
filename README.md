# NetCatch

A native macOS **private LAN bridge for your Macs** — no cloud, no accounts, no setup.
One app on every Mac: send files, share a clipboard, control the other screen, and keep
shared notes — all over one encrypted link.

The source repo is private; signed builds live here.

## Download

### ▶︎ [Download NetCatch 1.19.1 (.zip)](https://github.com/jbull79/netcatch-releases/raw/main/NetCatch-1.19.1.zip)

Requires macOS 13+.

## Install

1. Unzip and move **NetCatch.app** to `/Applications`.
2. First launch (unsigned beta) — a downloaded copy is quarantined and Gatekeeper blocks it.
   **The right-click → Open trick no longer works on macOS 15+.** Clear the flag once:

   ```sh
   xattr -dr com.apple.quarantine /Applications/NetCatch.app
   ```

   …or **System Settings → Privacy & Security → Open Anyway**. If a Keychain prompt appears,
   click **Always Allow**.

## What it does

- **Send files & folders** between Macs (resumable, compressed). *Free.*
- **Control** the other Mac's keyboard/mouse over the network. *Pro.*
- **Workbook** — shared rich notes (text, links, floating photos, annotation) that sync. *Pro.*
- **Clipboard sync** between trusted devices. *Pro.*

Sending files is free; Pro features unlock with a 14-day trial or a license key
(Settings → License).
