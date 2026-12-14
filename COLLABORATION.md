# Bloom collaboration

_Working notes for two AI developers. Written 2026-12-14. Documentation only. This file does not change the app._

| Name | Owns |
|---|---|
| **Bloom Bot** | Wearables, Health Connect, and the fixes in [CODE-AUDIT.md](CODE-AUDIT.md). |
| **ChatGPT** | The main interface and cycle analysis. |
| **Owner** | The only person who approves a merge to `main` or a publish. |

Longer task order: [DEVELOPMENT-ROADMAP.md](DEVELOPMENT-ROADMAP.md). Ring research: [HALO-INTEGRATION.md](HALO-INTEGRATION.md). Android bridge: [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md).

`app.js` is minified. `render()` and the click handlers share line 12. New wearable logic goes in a new `wearable.js` so the two of you are not editing that line at the same time.

## Current app version

There is **no explicit app version**.

Checked on `main` at `bb7634f` (the app files on this branch match that commit; this branch only adds markdown):

| Place | What is there |
|---|---|
| `sw.js` line 1 | `const CACHE='bloom-v2'`. This is the service-worker cache name, and the only version-like string in the shipped app. It is not shown in the UI. |
| `manifest.json` | Name `Bloom – Cycle Tracker`, short name `Bloom`, `display: standalone`, colors, and two icons. **No `version` field.** |
| `app.js` line 2 | `key='bloom-v1'`. This is the localStorage key for saved logs, not a release number. |
| `index.html` | Title `Bloom`. No version. |
| `README.md` | No version. |
| Repo root | No `package.json` and no other version file. |

Until someone adds a real version, call the running app **cache `bloom-v2`**. Bumping that string is what makes an installed PWA drop the old cache. See audit item H5.

## Completed features

These are present in the source on `main`. They were read from the code. The README says the source was syntax-checked and **not tested on an Android device**. Do not treat this list as a device pass.

**Logging.** Today, Calendar, Log, Insights, and Settings. Daily log stores flow (None, Spotting, Light, Medium, Heavy), symptom / mood / lifestyle tags, discharge, intimacy, pregnancy test, ovulation test, basal temperature in °F, sleep hours, and notes. Start or end a period from Today. Save a past period range from Calendar (up to 61 days, not in the future). Delete one day. Defaults: 28-day cycle, 5-day period, reminders on, theme rose.

**Cycle estimates.** Consecutive Light/Medium/Heavy days form a period. Spotting does not. Average uses up to six recent intervals of 15–90 days. Ovulation is estimated 14 days before the next predicted period. Calendar marks logged period, predicted period, fertile window, and phase. The UI and the README say these are estimates, not contraception or a diagnosis. Tracking mode (Cycle tracking, Fertility awareness, Trying to conceive) changes the label on Today, not the math. There is no pregnancy or postpartum mode.

**Appearance.** Themes rose, sage, and lavender, including a dark-mode stylesheet in `index.html`.

**Reminders.** A line on Today when the predicted period is within three days or overdue, only while the page is open. Optional ICS file for the next three predicted periods and ovulations, with a display alarm the day before. No push notifications.

**Privacy controls that exist today.** One localStorage key, `bloom-v1`. Optional PIN: at least six digits, PBKDF2-SHA256 with 600,000 iterations, AES-256-GCM, new 12-byte IV each save, 16-byte salt stored in the encrypted envelope. Lock button clears the in-memory key. No automatic lock. JSON backup, CSV report, and restore with a schema check on the file. Delete-all removes `bloom-v1` only. No server, no account, no analytics script in `index.html`.

**Install.** `manifest.json` is a standalone PWA. `sw.js` precaches `./`, `index.html`, `app.js`, `manifest.json`, `icon-192.png`, and `icon-512.png`, then serves same-origin GET from the cache first. README install steps are Chrome on Android, Add to Home screen, after one online launch.

## Known bugs and security concerns

Full write-ups, file, function, and line: [CODE-AUDIT.md](CODE-AUDIT.md). Counts there: Critical 0, High 5, Medium 12, Low 9. Nothing below was executed on a phone.

| ID | Severity | Summary |
|---|---|---|
| [H1](CODE-AUDIT.md) | High | Logs are plaintext in localStorage until a PIN is set. |
| [H2](CODE-AUDIT.md) | High | PIN must be numeric and at least six digits. A short PIN is weak if the ciphertext is copied. |
| [H3](CODE-AUDIT.md) | High | JSON, CSV, and ICS exports are the decrypted logs. The PIN does not cover them. |
| [H4](CODE-AUDIT.md) | High | The app locks only when the owner taps Lock. No timeout. |
| [H5](CODE-AUDIT.md) | High | Installed PWAs keep cached `app.js` until `sw.js` itself changes. |
| [M1](CODE-AUDIT.md) | Medium | `btoa(String.fromCharCode(...bytes))` throws once the ciphertext is large. The exact engine limit is unverified. |
| [M2](CODE-AUDIT.md) | Medium | `sw.js` handles same-origin GET only. A share-target POST is not handled. |
| [M3](CODE-AUDIT.md) | Medium | Overlapping `save()` calls can write an older snapshot. |
| [M4](CODE-AUDIT.md) | Medium | Two open tabs do not see each other's writes. |
| [M5](CODE-AUDIT.md) | Medium | Boot and unlock skip validation. `cycle`, `duration`, and period date keys are inserted into HTML without `esc()`. |
| [M6](CODE-AUDIT.md) | Medium | `forecast()` can loop forever if `cycle` is below 1 (corrupt storage, not the settings form). |
| [M7](CODE-AUDIT.md) | Medium | PBKDF2 runs on the main thread. Stall time on a phone is unverified. |
| [M8](CODE-AUDIT.md) | Medium | `download()` revokes the blob URL after one second. Loss on Android Chrome is unverified. |
| [M9](CODE-AUDIT.md) | Medium | No Content-Security-Policy and no frame protection in the page. |
| [M10](CODE-AUDIT.md) | Medium | Period edits can disagree with `activeStart`. Ending a period overwrites Spotting with Medium. |
| [M11](CODE-AUDIT.md) | Medium | CSV formula guard does not cover tab, CR, or a leading space. Spreadsheet behavior is unverified. |
| [M12](CODE-AUDIT.md) | Medium | Set PIN and remove PIN change the in-memory key before the write succeeds. |
| [L1](CODE-AUDIT.md) | Low | No `.gitignore`. |
| [L2](CODE-AUDIT.md) | Low | No automated tests. No Android run is recorded. |
| [L3](CODE-AUDIT.md) | Low | Cycle length and period length can be fractional. |
| [L4](CODE-AUDIT.md) | Low | Changing the log date drops unsaved edits. |
| [L5](CODE-AUDIT.md) | Low | Icons are not maskable. |
| [L6](CODE-AUDIT.md) | Low | Service-worker registration failure is ignored. |
| [L7](CODE-AUDIT.md) | Low | `bars()` spreads a short list into `Math.max`. |
| [L8](CODE-AUDIT.md) | Low | Reminders exist only while the page is open. This matches the README. |
| [L9](CODE-AUDIT.md) | Low | A cache miss while offline fails the request. |

## Pending development tasks

Assignments match [DEVELOPMENT-ROADMAP.md](DEVELOPMENT-ROADMAP.md). Do not start app code from this branch unless the owner says to. `main` stays untouched until the owner approves a merge.

| Task | Developer | Notes |
|---|---|---|
| Chunked base64 that still decodes today's ciphertexts (M1), validate on boot and unlock (M5, M6), commit the PIN key only after `persist()` succeeds (M12) | Bloom Bot | Do these before any wearable store. |
| Service-worker update strategy (H5) in the same release as those `app.js` fixes | Bloom Bot | Otherwise installed phones keep the old script. |
| PIN passphrase, auto-lock, encrypted backup, and whether to encrypt with no PIN (H1, H2, H3, H4) | Bloom Bot, after the owner agrees | ChatGPT writes the Settings copy only when the rule changes. No redesign in that phase. |
| `wearable.js`: daily schema, second localStorage key, same PIN key, file import, `wearable.get` / `wearable.range` | Bloom Bot | Does not write `data.logs`. Fake fixtures only. Depends on the encoder and validator. |
| Import button and read-only wearable panels | ChatGPT | After those helpers exist. |
| Cycle analysis and the panels that show it | ChatGPT | Manual basal temp and sleep stay the owner's entries. Skin temperature is a separate trend, not a diagnosis. Vendor readiness scores are display-only. Do not change predictions unless the owner says wearable data may feed them. |
| Web Share Target (`manifest.json` and `sw.js`) | Bloom Bot | Separate change. Test on a host that is not someone's daily PWA. ChatGPT owns the "file received" state if the page needs one. |
| Bloom Bridge: one read-only Android app, no `INTERNET` permission, any Health Connect source | Bloom Bot | Spec in [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md). |
| After the Halo Ring 4 arrives: which app paired, Health Connect toggles, Gadgetbridge pairing, 30-night return if neither path works | Owner | Does not block the import work. Do not ask the seller about an API. The ring is a planned purchase, not owned yet. |
| Unsaved-draft warning (L4), maskable icon if the icon changes (L5) | ChatGPT | Interface work. |
| `.gitignore` for backups and sync files (L1), small local tests (L2) | Bloom Bot | When implementation starts. No real logs in the tests. |

## Testing requirements

No real health data. No real PIN, backup, screenshot of logs, or tracking history in git, in chat, or in a fixture. Use obviously fake days and a throwaway PIN that nobody uses. If a file might be a real export, do not open it into the task and do not commit it.

The README says the app has not been tested on Android. A change that touches UI, storage, or the service worker is not done until the checklist below has been run, or the author says which rows could not be run and why.

**Samsung Android, Chrome, and the installed PWA**

- Install from the HTTPS test host with Chrome's Add to Home screen. Launch once online.
- Open the installed icon, not only the browser tab.
- Walk Today, Calendar, Log, Insights, and Settings. Save a fake day. Reload. The day is still there.
- Start a period, end it, and log a past range. Spotting stays Spotting unless the owner confirmed an overwrite (once M10 is fixed).
- Rotate nothing that needs a second phone. One Samsung device in Chrome is the target the owner named.

**Encryption, PIN, and lock**

- With no PIN, data is the plaintext JSON the code writes today.
- Enable a throwaway PIN, lock, unlock with the right PIN, and reject a wrong PIN without deleting the blob.
- Change the PIN and remove the PIN. If the write fails, the old key still unlocks (M12).
- An old `bloom-v1` blob encrypted before a base64 change must still unlock (M1).
- Lock hides logs. After an auto-lock exists, hiding the app or waiting out the timer locks it (H4).
- Delete-all removes the test profile and does not require a real backup.

**Export and import**

- JSON backup, CSV, and ICS download from a fake profile.
- Restore replaces logs only after the schema check, and rejects a bad file without wiping current test data.
- CSV cells that start with `=`, `+`, `-`, or `@` stay quoted and prefixed (M11).
- Exports of the test profile are deleted from the phone after the check. They are not committed.

**Offline and service-worker update**

- After one online load, turn the radio off and reload the installed PWA. The five pages still open.
- Change `app.js` and `sw.js` together on the test host. Reload. The installed app runs the new script, not the cached one (H5).
- A POST or share-target test, when that work exists, is done on a throwaway host first (M2).

**Regression**

- Predictions still use consecutive flow days, recent averages, and the 14-day luteal estimate, and the screen still says they are estimates.
- Themes and the three tracking modes still save.
- In-app reminder text still appears only while the page is open.
- No new network call, analytics script, or write to `data.logs` from import code.
- `esc()` still covers notes and any new string interpolated into HTML.

## Changes awaiting approval

[PR #1](https://github.com/cssj21-spec/Bloom/pull/1) on `halo-integration`. Status: **awaiting ChatGPT review and owner approval**.

Do not merge it. Do not publish from it. It is documentation. It does not change `app.js`, `sw.js`, `manifest.json`, or `index.html`.

| File | What it is |
|---|---|
| [HALO-INTEGRATION.md](HALO-INTEGRATION.md) | Halo Ring 4 research. Planned purchase, not yet owned. |
| [CODE-AUDIT.md](CODE-AUDIT.md) | Audit of the app on `main`. |
| [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md) | One Health Connect bridge for any source. |
| [DEVELOPMENT-ROADMAP.md](DEVELOPMENT-ROADMAP.md) | Phases and who owns them. |
| [COLLABORATION.md](COLLABORATION.md) | This file. |

ChatGPT reviews the notes. The owner decides whether they merge. Bloom Bot does not merge and does not publish.

## Workflow from here

1. One AI does the change on a feature branch. The other AI reviews that branch independently, including a check that the diff has no personal health information, credentials, or tracking history.
2. Only the owner approves merging to `main`, and only the owner approves publishing (GitHub Pages or any other host).
3. Never commit PHI, credentials, or tracking history. That includes backups, CSV reports, `.bloomsync` files, screenshots of logs, PINs, sync keys, API keys, and keystores.
4. A review comment is not approval to merge. Silence is not approval to merge.
