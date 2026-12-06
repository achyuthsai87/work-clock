# Security notes

Work Clock is a static site: no server, no accounts, no third-party scripts. Data lives in the
browser's `localStorage` on your phone, plus your own Google Sheet if sync is on.

## What the app does to protect you
- **Strict Content-Security-Policy**: only `app.js` from this site may run; injected inline scripts and
  `onerror=` handlers are blocked. Network access is limited to this site and `script.google.com`.
- **All data is validated** (storage, imported backups, sheet replies): bad IDs, impossible times and
  oversized values are dropped, so crafted data can't inject HTML or script.
- **New data is held to the same rules**: payments, notes, per-shift rates, and the pay-rate/payday/break
  settings are range-checked everywhere they enter (storage, backups, the sheet, the sync queue). Notes are plain
  text only: no control characters or `<>`, and a leading `= + - @` is stripped so a sheet can't read a note as a formula.
- **The pay statement and everything on screen** is built with text nodes, never raw HTML from your data.
- **Backups never include** the sync URL or secret, and **importing a backup never changes** sync/lock settings.
- **Sync URL must be a real `script.google.com/.../exec` URL**; secret must be 16+ characters.
- **Anti-framing**: the app refuses to run inside another site's frame (clickjacking).
- **Service worker** only caches successful same-origin files and never touches cross-origin traffic.
- **Location (optional)**: read only at the moment you tap Clock in / Clock out, only for jobs set to "At a place", and
  never in the background. Stored as rounded text, validated on every path (storage, sheet, backup), written to the sheet as plain
  text, and never shown on the owner statement.
- **Profile photo**: resized on your phone, must be a JPEG data URL under a size cap, shown only as an image (never as HTML), and
  never sent to the sheet or included in backups.
- **Several sheets**: each backup sheet has its own URL and secret, validated the same way as the main one; a secret is only ever
  sent to its own URL, in the request body (never in a link), and backups never include any of them.
- **Undo**: deleted items are held in memory for a few seconds only; nothing extra is written anywhere.
- **Optional app lock** (Settings → Privacy & security): Face ID / device passcode, covers the app in the
  app switcher. It stops casual snooping on an unlocked phone; it is not a substitute for your phone passcode.
- **Apps Script backend**: refuses the placeholder/weak secret, constant-time secret check, delays wrong guesses,
  validates every field (shifts, payments, settings), caps request sizes, writes plain text only (no spreadsheet formulas, notes
  stripped of leading `= + - @`), never overwrites data with out-of-range values, leaks no errors.

## What YOU should do (the biggest remaining risk is your GitHub account)
Anyone who can push to this repo can change the code your phone runs. Protect it:
1. Turn on **two-factor authentication** (a passkey or authenticator app) for your GitHub account.
2. Keep the repo's **Settings → Branches → protect `main`** (optional) and review any access tokens/apps at
   Settings → Applications.
3. Keep your Apps Script **SECRET** long and random, and never paste it into the repo or share screenshots of it.
4. Lock your phone with a passcode / Face ID. Anyone who can unlock the phone can open any app on it.

## Checked on 2026-12-06 (v.69)
- Re-tested with hostile text (script tags, event handlers, quotes) in your name, job names, notes, payment notes, month tags, plan fields and expenses across every screen: nothing runs, and invalid month tags and plan fields are dropped on load.
- New in this stretch and covered: payment month tags (`payFor`) are format-checked and only kept for payments that exist; planned-shift `skip`/`until`/start-date fields are format-checked; the analytics bar pop-up and new Home/Analytics cards write numbers with `textContent`.
- The safety copy of your data (IndexedDB, same app origin) holds exactly what `localStorage` holds, so it has the same protection; no other site can read it.
- Content-Security-Policy unchanged: no inline scripts, no `eval`, only your own origin plus Google Apps Script for sync. No third-party code or libraries, so nothing to patch. No secrets in the repo.

## Limits (honest)
- A web app can't read other apps or "hack" your phone: iOS sandboxes it. Risks are to *this app's data*.
- `localStorage` isn't encrypted; protection relies on the phone's own encryption and passcode.
- The Sheets URL isn't secret; the SECRET is what protects it. Rotate the secret if you ever suspect a leak.
- Report issues by opening a private GitHub security advisory on this repo.
