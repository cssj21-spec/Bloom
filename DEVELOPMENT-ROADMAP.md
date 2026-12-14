# Bloom development roadmap

_Shared plan for two collaborators. Written 2026-12-14. No application code is changed by this file. Dates below are document dates, not a schedule._

| Name | Owns |
|---|---|
| **Bloom Bot** | Wearables, the Health Connect bridge, import/encryption, and the fixes in [CODE-AUDIT.md](CODE-AUDIT.md). |
| **ChatGPT** | The main interface and cycle analysis. |
| **Owner** | Approves anything that merges to `main`. Answers the open questions. Buys and, after delivery, checks the Halo Ring 4. |

Read [HALO-INTEGRATION.md](HALO-INTEGRATION.md) for the ring and the Bloom storage facts. Read [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md) for the Android bridge. Read [CODE-AUDIT.md](CODE-AUDIT.md) before editing `app.js` or `sw.js`.

`app.js` is one minified file. `render()` and the click handlers are a single line (line 12). Two people editing that line will conflict. New wearable logic goes in a new `wearable.js`. ChatGPT's layout work should not reflow `app.js` "while passing through."

## Branch and approval rules

- `main` changes only with the owner's approval. Do not merge this branch, or any later branch, on an agent's own judgment.
- Integration research stays on `halo-integration`. Implementation of the app gets its own branch cut from `main` (or from `halo-integration` only if the owner says to stack it). Do not commit app code onto `main` to "just land the docs."
- Never force-push `main`. Never deploy or edit the live GitHub Pages site from these notes. This repo has no homepage URL set. There is nothing here that authorizes a production publish.
- One concern per commit: a service-worker change is not mixed with a color change.

## What must never be committed

No personal health information, real tracking history, screenshots of logs, passwords, PINs, sync keys, API keys, OAuth tokens, keystores, `local.properties`, Play credentials, `bloom-backup.json`, `bloom-report.csv`, Gadgetbridge ZIP or SQLite files, Health Connect dumps, or `.bloomsync` files.

Examples in git use obvious fake values (`example-*.json` only). A test that needs a ciphertext uses a throwaway PIN and synthetic days, never a real export and never a PIN anyone uses.

If a file might be a real backup, do not open it into the chat and do not `git add` it.

## How the work fits together

```text
Owner approves merge to main
        ^
        |
Audit fixes (Bloom Bot) -----> wearable.js schema + manual import (Bloom Bot)
        |                              |                    |
        |                              v                    v
        |                     ChatGPT: import UI     ChatGPT: cycle analysis
        |                     and read-only panels   (only if the owner wants
        |                              |              wearables in predictions)
        |                              v
        +---------------------- share-target POST (Bloom Bot)
                                       |
Owner, after the ring arrives:        v
which app, Health Connect toggle,   Bloom Bridge (Bloom Bot)
Gadgetbridge yes/no ---------------- reads any Health Connect source
```

The ring purchase does not wait on this diagram. The owner intends to buy the Halo Ring 4 from tryhaloring.com whether or not it integrates. Colmi model names are a protocol reference in the Halo doc, not a different ring to buy.

Manual import and the bridge are useful for other Health Connect apps even if this ring's pairing test fails.

## Phases

### 0. Notes on `halo-integration`

- **Owner:** Bloom Bot
- **Depends on:** nothing
- **Done when:** `HALO-INTEGRATION.md`, `CODE-AUDIT.md`, `HEALTH-CONNECT-INTEGRATION.md`, and this file are on the branch for review.
- **Not included:** app code, a merge to `main`, a Pages deploy.

### 1. Audit fixes that protect data already stored

- **Owner:** Bloom Bot
- **Depends on:** owner agreement for anything that changes PIN rules, lock behavior, or export format (audit items H2, H3, H4, and the "encrypt with no PIN" choice under H1).
- **Do first, without waiting on that agreement:** chunked base64 that still decodes today's ciphertexts (M1), validate on boot and unlock (M5, M6), and do not swap the in-memory key until `persist()` succeeds (M12).
- **Ship the service-worker update strategy (H5) in the same release** as those `app.js` fixes. Otherwise installed PWAs keep the old script.
- **ChatGPT:** no interface redesign in this phase. Copy changes on the PIN screen are in scope only where the new rule has to be explained.

### 2. Wearable store and manual import

- **Owner:** Bloom Bot for `wearable.js`, encryption, and validation. ChatGPT for the Settings control and any read-only display, after the function names below exist.
- **Depends on:** phase 1's encoder and validator. Does not depend on the ring having arrived.
- **Contract:** daily summaries in `localStorage['bloom-wearable-v1']`, separate from `data.logs`. Schema in HALO section 7. Fake fixture only.
- **Read-only helpers for ChatGPT:** `wearable.get(date)` and `wearable.range(from, to)`. They return the decrypted day object or an empty result. They do not write `data.logs`.
- **PIN:** set, change, and remove must re-save both keys with the same derived key. Salt stays the one inside `bloom-v1`.
- **Import:** file picker first. Share Target is phase 4, because it changes `sw.js`.

### 3. Cycle analysis and the panels that show it

- **Owner:** ChatGPT
- **Depends on:** phase 2 helpers, and on open question 10 (show wearables only, or also feed predictions).
- **May proceed in parallel with phase 2** on paper: layout and copy, against the schema, without editing `save()`.
- **Rules for the analysis:**
  - Manual `temp` (basal, °F) and manual `sleep` (hours) stay the owner's entries. Do not overwrite them from a file.
  - Skin temperature from a ring is a different field. Health Connect skin temperature is a delta from a baseline, not a basal temperature. Show it as a trend. Do not present it as ovulation confirmation, contraception, or a diagnosis. Bloom's existing disclaimers stay.
  - Recovery or readiness numbers that come from a vendor are display-only. If Bloom shows a score, it is computed in Bloom from sleep, resting heart rate, and HRV, labeled as an estimate, and stored with the method name and the baseline window.
  - Missing days stay missing. Do not fill gaps with another source's cycle predictions.
- **Bloom Bot** reviews only the data access: no writes to `data.logs`, no new network calls, `esc()` on anything new that is interpolated into HTML.

### 4. Share Target

- **Owner:** Bloom Bot for `manifest.json` and `sw.js`. ChatGPT for the "shared file received" state, if the page needs one.
- **Depends on:** phase 2 import function, and a test host that is not someone's daily PWA.
- **Why it is separate:** `sw.js` is cache-first and GET-only today (audit H5, M2). A bad worker breaks offline launch.

### 5. After the ring is delivered

- **Owner:** the owner. Bloom Bot does not contact the seller.
- **Depends on:** the ring in hand. Does not block phases 1–3.
- **Checklist:** (1) note which companion app pairs, (2) look in that app for a Health Connect toggle and the data types it lists, (3) try Gadgetbridge, (4) if neither path works, return the ring within the seller's 30-night trial. The refund policy says to contact the seller before shipping a return. That contact is the return, not an API question.
- Gadgetbridge compatibility of this Halo Ring 4 stays unverified until step 3.

### 6. Bloom Bridge

- **Owner:** Bloom Bot
- **Depends on:** the phase 2 file schema, and [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md). Knowing this ring's real data types (phase 5) decides what the first screenshots should show. The app can still be built against Health Connect's public record types before that, using synthetic records.
- **Shape:** one Android app, read-only, no `INTERNET` permission. It reads standard Health Connect types from any writer (the Halo companion app, Gadgetbridge, Oura, Samsung Health, Google Health / Fitbit, Garmin, or anything else that writes those types). It writes an encrypted daily file and hands it to Bloom. It does not write menstrual data into Bloom's logs.

### 7. Merge

- **Owner:** the owner
- **Depends on:** the phase that is actually ready, reviewed, and free of real health data in the diff.
- Docs on `halo-integration` can be merged when the owner wants them. App phases merge one at a time after that approval. Agents do not merge.

## Open questions

These block a product choice, not the documentation.

1. Passphrase instead of a 6-digit PIN, and an auto-lock timer? (Audit H2, H4.)
2. Encrypted backup as the default, with plaintext export kept behind a second confirmation? (Audit H3.)
3. Where is Bloom hosted, and are other sites on that origin? (Audit H1, M5, M9.)
4. After delivery: which app paired, did Health Connect list any types, did Gadgetbridge pair?
5. Sideload the Bridge, or Play Store only?
6. Is "open Bloom and import" enough, or does the sync have to be hands-free?
7. Which metrics should the panels prefer: sleep, resting heart rate, HRV, skin-temperature trend, SpO2, steps?
8. Include wearable rows in the plaintext CSV at all?
9. Show wearable data beside the manual log, or also let it affect predictions? Default until the owner answers: show only, do not change predictions.
10. Android version, so the bridge knows whether Health Connect is the system app (Android 14 and later) or the separate store app (Android 13 and earlier) and whether history read is available.

## Definition of done for a phase that touches the app

- The diff has no backups, no real logs, and no secrets.
- Existing PIN unlock still opens an old `bloom-v1` blob (chunked base64 must stay compatible).
- PIN off, PIN on, wrong PIN, restore, and wipe still match the README's promises.
- Offline reload still opens the app after the service worker change.
- New text that comes from storage goes through `esc()`.
- The owner has said that phase may merge.
