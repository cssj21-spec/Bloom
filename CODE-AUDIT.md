# Bloom code audit

_Static review of this repo on 2026-12-14. Files read: `app.js`, `sw.js`, `manifest.json`, `index.html`, `README.md`, `icon-192.png`, `icon-512.png`. No application code was changed. Nothing here was executed on an Android device. The README already says the source was syntax-checked and not tested on a device. Where a behavior follows from the source but was not run, it is marked **Confirmed by reading**. Where a limit depends on the browser, phone, or host, it is marked **Unverified**._

`app.js` is minified. `render()` and almost every click handler share line 12. Line numbers below are the real file lines.

Related: [HALO-INTEGRATION.md](HALO-INTEGRATION.md), [DEVELOPMENT-ROADMAP.md](DEVELOPMENT-ROADMAP.md).

## Counts

| Severity | Count |
|---|---|
| Critical | 0 |
| High | 5 |
| Medium | 12 |
| Low | 9 |

No issue below is a remote code-execution bug in the current page. The high items are exposure of health logs, or a service worker that can pin a broken `app.js` on an installed PWA.

---

## High

### H1. Logs are plaintext in localStorage until a PIN is turned on

- **File:** `app.js`, `save()` line 5
- **Confirmed by reading.** `save()` writes `JSON.stringify(data)` when `cryptoKey` is null.
- **Risk:** Anyone who can open the browser profile, or any other page on the same origin, can read cycle logs, notes, temperature, and sleep. On a GitHub Pages user or project site, every repo under `cssj21-spec.github.io` shares that origin. Whether this repo is published there is **Unverified** (the GitHub repo has no homepage URL).
- **Fix:** Keep PIN optional if the owner wants a zero-friction first run, but treat plaintext as the dangerous default. Prompt for a PIN before the first save, and document the shared-origin risk before publishing on `github.io`. A device-bound key (non-exportable, not a short PIN) is the stronger fix and needs a migration story.

### H2. The PIN is numeric and only six digits long

- **File:** `app.js`, `setPin` handler inside `render()` line 12; `derive()` line 5
- **Confirmed by reading.** The check is `/^\d{6,}$/`. The placeholder says "6+ digits". `derive()` uses PBKDF2-SHA256, 600,000 iterations, AES-256-GCM, non-extractable key. The README already says a short PIN can be guessed if the ciphertext is copied.
- **Risk:** Six digits is one million guesses. The iteration count slows each guess. It does not make a minimum-length numeric PIN a strong secret for health data stolen from localStorage or a backup of the phone. There is no maximum length in the regex, but the UI steers people to a short numeric PIN (`inputmode="numeric"`).
- **Fix:** Allow a long passphrase (letters and digits), raise the minimum, and say on screen that six digits is weak. Keep the 600,000 iterations. Do not invent a second cipher.

### H3. JSON, CSV, and calendar exports are the decrypted logs

- **File:** `app.js`, backup / CSV / ICS handlers inside `render()` line 12; `download()` line 13
- **Confirmed by reading.** Backup is `JSON.stringify(data)`. CSV walks `data.logs`. ICS writes the next predicted period and ovulation dates. The PIN is not applied. The README states that JSON and CSV exports are unencrypted.
- **Risk:** Files in Downloads, email, or Drive are readable by anyone who gets the file. The names are `bloom-backup.json`, `bloom-report.csv`, and `bloom-reminders.ics`.
- **Fix:** Keep the warning next to the buttons. Add an encrypted backup that uses the same AES-GCM key, and leave the current plaintext files as an explicit "I understand" action. Wearable data must not be added to the plaintext CSV until the owner answers that question in [HALO-INTEGRATION.md](HALO-INTEGRATION.md).

### H4. Nothing locks the app except the Lock button

- **File:** `app.js`, `lock()` line 11; Lock button inside `render()` line 12
- **Confirmed by reading.** There is no `visibilitychange`, `pagehide`, or timer. `lock()` drops `cryptoKey` and replaces `data` with an empty state. Until then the decrypted object and the key stay in memory. The README says manual lock, no automatic timeout.
- **Risk:** A phone left unlocked, or handed over with Bloom open, shows the logs. The ciphertext in localStorage is safe only while the tab stays locked.
- **Fix:** Add an idle timeout and lock on `visibilitychange` to hidden. Coordinate the copy with ChatGPT so the Settings screen explains it. Clearing the key on hide is the important part. Wiping the JS object is best-effort. Browsers do not offer a reliable memory wipe.

### H5. Installed copies keep the cached `app.js` until `sw.js` changes

- **File:** `sw.js` line 1. Registration is `app.js` line 14.
- **Confirmed by reading.** Cache name is `bloom-v2`. `install` caches `./`, `index.html`, `app.js`, `manifest.json`, and the two icons, then `skipWaiting()`. `activate` deletes other caches whose names start with `bloom-`. The fetch handler is cache-first: `caches.match`, then network, and only for same-origin GET.
- **Risk:** Browsers check for a service-worker update by comparing `sw.js`. If only `app.js` changes, install does not run again, and the page keeps the cached script. A fix for H2, H4, or the encoder in M1 would not reach an installed PWA. How long GitHub Pages caches `sw.js` is **Unverified**.
- **Fix:** Use a network-first strategy for `app.js` and `index.html`, or inject a version into `sw.js` on every release so the worker script always changes when the app does. Do this in its own change and test offline load before and after. `skipWaiting()` plus `clients.claim()` already takes control immediately. That part is fine once the cache actually updates.

---

## Medium

### M1. `btoa(String.fromCharCode(...bytes))` throws once the ciphertext is large

- **File:** `app.js`, `b64` in line 5, called from `save()` for salt, IV, and ciphertext
- **Confirmed by reading.** `const b64=a=>btoa(String.fromCharCode(...new Uint8Array(a)))`. Spreading a typed array into `fromCharCode` is limited by the engine's argument count. The byte count that throws is **Unverified** (engine-dependent; often on the order of 10^5 arguments). Salt (16 bytes) and IV (12 bytes) are safe. The ciphertext grows with the whole JSON state.
- **Risk:** A long history, or wearable samples stored in the same blob, makes `save()` throw. `persist()` then alerts "Device storage may be full or disabled," which is the wrong reason. `setPin` reports the same failure as "Encryption requires HTTPS or localhost." New logs are not written. Existing localStorage is left as it was.
- **Fix:** Encode in chunks (for example 0x8000 bytes) and keep the same base64 alphabet so current ciphertexts still decode with `un64`. Do this before adding a second store. See [HALO-INTEGRATION.md](HALO-INTEGRATION.md) section 7.

### M2. The service worker does not handle POST

- **File:** `sw.js` line 1
- **Confirmed by reading.** `respondWith` runs only when `e.request.method==='GET'` and the URL is same-origin. Other methods fall through to the network.
- **Risk:** A Web Share Target needs a POST. On a static host that POST is not handled by the app. This does not break today's UI. It blocks the import design in [HALO-INTEGRATION.md](HALO-INTEGRATION.md). What status code GitHub Pages returns for that POST is **Unverified**.
- **Fix:** When share target is added, handle that POST inside the worker (or a client claim) and cache-bust as in H5. Test on a throwaway host before replacing the worker people already installed.

### M3. Overlapping `save()` calls can write an older snapshot

- **File:** `app.js`, `save()` and `persist()` line 5
- **Confirmed by reading.** `save()` is async and has no lock. Handlers `await persist()`, but nothing disables the buttons, and two handlers can pass the `await` on `crypto.subtle.encrypt` at the same time. Each call stringifies `data` when it starts and writes whenever it finishes.
- **Risk:** The slower call can overwrite a newer edit. The race was not executed in a browser (**Unverified** as a live repro, real in the control flow).
- **Fix:** Chain saves on one promise, or ignore stale completions with a generation counter.

### M4. Two open tabs do not see each other's writes

- **File:** `app.js` (no `storage` listener anywhere)
- **Confirmed by reading.**
- **Risk:** The tab that saves last replaces the other tab's logs.
- **Fix:** Listen for `storage` on `bloom-v1`. If the other tab wrote, reload from storage or lock and ask to reload. Same rule later for `bloom-wearable-v1`.

### M5. Load and unlock do not validate the object, and some of it is inserted into HTML unescaped

- **File:** `app.js` line 14 (boot); `unlock` handler line 11; `render()` line 12
- **Confirmed by reading.** Boot does `data={...fresh(),...r}` for any non-encrypted JSON. Unlock does `data=JSON.parse(dec.decode(...))` with no schema check. Restore does validate dates, `logs`, `cycle`, and `duration`, then spreads the rest. These `render()` insertions are not passed through `esc()`:
  - `value="${data.cycle}"` and `value="${data.duration}"` on the settings inputs
  - `` `${s.cycle}` `` and `` `${s.duration}` `` on Today and Insights (`stats()` returns `data.cycle` unchanged when there is no usable history)
  - period rows `` `${r[0]} – ${r.at(-1)}` ``, which are raw `data.logs` keys
- Notes, mode, theme option labels, temperature, and sleep do go through `esc()` or a fixed allow-list. Chip labels are constants.
- **Risk:** A crafted `bloom-v1` value can break out of those attributes or text nodes. The restore file path rejects bad dates and non-integer cycle lengths. The plaintext load path and the decrypt path do not. Another page on the same origin can write `localStorage` (see H1). That hosting case is **Unverified**.
- **Fix:** Run one validator on boot, unlock, and restore. Reject or ignore unexpected types. Pass any remaining interpolated value through `esc()`. Add a Content-Security-Policy when the host can send headers (M9).

### M6. `forecast()` can loop forever if `cycle` is below 1

- **File:** `app.js`, `forecast()` line 4
- **Confirmed by reading.** `while(next<today())next=add(next,s.cycle)`. `add(..., 0)` returns the same day. A negative cycle walks backward. Both stay `< today()`. `stats()` only substitutes a computed average when an interval of 15–90 days exists. Otherwise `cycle` is `data.cycle` as stored. The settings form's `min="15"` and the restore check block this. Boot and unlock do not.
- **Risk:** Opening Today, Calendar, or any page that calls `forecast()` hangs the tab. Not reachable from the normal form. Reachable from edited storage.
- **Fix:** The same validator as M5. Also stop the loop if `cycle < 1` or after a small number of steps.

### M7. PBKDF2 runs on the main thread

- **File:** `app.js`, `derive()` line 5
- **Confirmed by reading.** 600,000 iterations inside the click handler. No worker.
- **Risk:** Unlock and PIN change freeze the UI. How many seconds that is on a low-end Android phone is **Unverified**.
- **Fix:** Keep the iteration count. Move `derive()` to a module worker if a profile shows multi-second stalls. Do not lower the iterations to make the UI feel faster.

### M8. `download()` revokes the blob URL after one second

- **File:** `app.js`, `download()` line 13
- **Confirmed by reading.** `setTimeout(()=>URL.revokeObjectURL(u),1000)` runs after `a.click()`.
- **Risk:** If the browser has not finished reading the blob, the backup, CSV, or ICS file can be empty or fail. Whether Android Chrome loses the file is **Unverified**.
- **Fix:** Revoke on a longer delay, or when the document becomes visible again. Confirm with one real export on the owner's phone before relying on it for wearable files.

### M9. No framing or script policy in the page

- **File:** `index.html` (5 lines). The head has charset, viewport, `theme-color`, manifest, and title. No Content-Security-Policy meta. The only script is same-origin `app.js` at the end of the body.
- **Confirmed by reading.** `frame-ancestors` is ignored in a meta tag. It has to be a response header. This repo cannot set that header. Whether the live host sends one is **Unverified**.
- **Risk:** Another site can iframe Bloom. With no PIN, the logs are visible in that frame (clickjacking plus simple display). With a PIN, the frame shows the lock screen until someone unlocks it there.
- **Fix:** Host Bloom on its own origin and send `Content-Security-Policy: frame-ancestors 'none'` plus a script policy that allows only `'self'`. A meta policy can still set `script-src 'self'` as a partial help.

### M10. Period edits can disagree with `activeStart`, and ending a period erases Spotting

- **File:** `app.js`, start/end handler and calendar range handler and delete-log handler, all in `render()` line 12
- **Confirmed by reading.**
  - End period copies `activeStart` through today and sets flow to Medium when the existing flow is not Light, Medium, or Heavy. Spotting is replaced.
  - "Save period dates" does not update `activeStart`.
  - Delete log removes `data.logs[selected]` and does not clear `activeStart` when that day was the start.
- **Risk:** A later "End period" can paint Medium across a range the owner did not mean, or can refuse to end because the start date no longer matches the logs.
- **Fix:** When deleting or overwriting a range, clear `activeStart` if it falls inside the edit. When filling an open period, leave Spotting as Spotting unless the owner confirms the overwrite.

### M11. The CSV formula guard is narrower than the usual spreadsheet set

- **File:** `app.js`, CSV handler in `render()` line 12
- **Confirmed by reading.** `replace(/^[=+@-]/,"'$&")` runs inside quotes, and quotes are doubled. Tab, carriage return, and a leading space before `=` are not handled. Tags are a fixed list, so the open field is notes and the other free-text selects.
- **Risk:** A note that starts with a tab and `=` can still be a formula in some spreadsheet apps. Not executed against Excel or Sheets here (**Unverified**).
- **Fix:** Strip leading whitespace, tab, and CR, then prefix `=` `+` `-` `@`. Keep this guard if wearable columns are added to the CSV.

### M12. PIN set and PIN remove change the in-memory key before the write succeeds

- **File:** `app.js`, `setPin` and `removePin` in `render()` line 12
- **Confirmed by reading.** `setPin` assigns a new salt and `cryptoKey`, then `await persist()`. On failure, `persist()` returns false and the new key is already in memory. `removePin` sets `cryptoKey=null` before `persist()`.
- **Risk:** A failed write leaves the session and localStorage on different keys. The next successful save can encrypt with a PIN that was never stored, or write plaintext after a failed "remove" that the owner thinks did not happen. Reload before that next save still has the old blob.
- **Fix:** Derive the new key in locals. Commit salt and `cryptoKey` only after `persist()` returns true. On failure, put the previous key back.

---

## Low

### L1. No `.gitignore`

- **Confirmed by reading** the repo root.
- **Risk:** A later `bloom-backup.json`, `.bloomsync`, or keystore can be committed. Nothing sensitive is in the tree today.
- **Fix:** Add the ignore list from [HALO-INTEGRATION.md](HALO-INTEGRATION.md) section 8 when implementation starts. Do not add real exports in order to test the ignore rule.

### L2. No tests, and no Android run is recorded

- **File:** `README.md` line 14. No test directory in the repo.
- **Confirmed by reading.**
- **Risk:** The minified `render()` line is easy to break without noticing. PIN on, PIN off, unlock, restore, and offline load are the regression set named in the Halo plan.
- **Fix:** Small local checks for `b64`/`un64`, the restore validator, `forecast()` guards, and CSV quoting. A device pass is still required for the service worker and for M8.

### L3. Cycle length and period length can be fractional

- **File:** `app.js`, preferences handler in `render()` line 12
- **Confirmed by reading.** The number inputs have min and max and no `step="1"`. `checkValidity()` allows `28.5`. Restore requires an integer. The form does not.
- **Risk:** A fractional cycle shifts `add()` by a fraction of a day and can move the ISO date across midnight. Easy to avoid.
- **Fix:** `step="1"` and `Number.isInteger` before assign, same bounds as restore (cycle 15–90, duration 1–20).

### L4. Changing the log date drops unsaved edits

- **File:** `app.js`, `go()` and the log-date `onchange` in `render()` line 12
- **Confirmed by reading.** `go('Log')` replaces `draft` with `structuredClone(data.logs[selected]||{})`.
- **Risk:** Tags, notes, and temperature typed for one day disappear when the date input changes.
- **Fix:** Confirm before leaving a dirty draft, or write the draft into a temporary object keyed by date. This is interface work for ChatGPT.

### L5. Icons are not maskable

- **File:** `manifest.json` line 1. `icon-192.png` is 192×192 RGB. `icon-512.png` is 512×512 RGB. No alpha channel.
- **Confirmed by reading** the manifest and the PNG headers.
- **Risk:** Android may crop the installed icon. No functional loss.
- **Fix:** Add a maskable purpose icon with padding, if ChatGPT changes the icon anyway.

### L6. Service-worker registration failure is ignored

- **File:** `app.js` line 14, `.catch(()=>{})`
- **Confirmed by reading.**
- **Risk:** Offline install fails and the UI does not say why.
- **Fix:** One line in Settings or a console-free status when registration fails. Do not block the app.

### L7. `bars()` spreads its values into `Math.max`

- **File:** `app.js`, `bars()` line 10
- **Confirmed by reading.** `Math.max(1,...items.map(x=>x[1]))`. Callers pass at most six cycle lengths or the fixed symptom list.
- **Risk:** Same class of limit as M1, not reachable with today's lists.
- **Fix:** A loop, whenever M1 is fixed, so the pattern is gone.

### L8. Reminders only exist while the page is open

- **File:** `app.js`, Today branch of `render()` line 12. `README.md` says no background push.
- **Confirmed by reading.** The sentence renders when `data.reminders` is set and the predicted start is within three days or overdue. There is no Notification API call.
- **Risk:** None beyond what the README already tells the owner. Listed so it is not "fixed" with a push server.
- **Fix:** None required. ICS export remains the out-of-app reminder, with the limitations in the README (calendar apps may ignore alarms, and dates are health-related).

### L9. A cache miss while offline fails the request

- **File:** `sw.js` line 1
- **Confirmed by reading.** `caches.match(...).then(r=>r||fetch(e.request))` has no `.catch`.
- **Risk:** A navigation or asset that was not in the precache list fails offline with the browser's network error. The precache list matches the files that exist today, so a normal second load is covered. A future file that is not added to `addAll` is not.
- **Fix:** When H5 is redone, add the new files to the precache list in the same commit.

---

## Checked and not a defect

These are easy to "fix" by accident. They match the code and the README.

- PBKDF2-SHA256 with 600,000 iterations and AES-256-GCM, random 12-byte IV per save, 16-byte salt stored in the `bloom-v1` envelope next to the ciphertext. The salt is not a secret. The key is not written to localStorage.
- `diff()` parses `YYYY-MM-DD` as UTC dates, so day counts do not drift with DST. `date()` parses at local noon before `setDate`, which is the right companion for `add()`.
- `esc()` encodes `& < > " '` and is used for notes and for the values that go through `options()`.
- Restore checks that `logs` is a non-array object, cycle and duration are in range, and each log key matches `^\d{4}-\d{2}-\d{2}$`. The hole is that boot and unlock skip this check (M5), not that the check itself is missing.
- The service worker does not cache other origins.
- Wipe removes only `bloom-v1`. It does not call `localStorage.clear()`, so it will not delete another app's keys on a shared origin.
- Predictions are labeled as estimates in the UI and the README, including that they are not contraception or a diagnosis.

## Suggested order

Do M1, M5, M6, and M12 before any wearable store is written. They are the ways new code can fail to save or can trust a bad blob. H5 should land in the same release as those fixes, or the installed PWA will keep the old `app.js`. H2, H3, and H4 need the owner to agree the new PIN and lock behavior. H1's "encrypt even with no PIN" choice is a product decision, not a silent default change.
