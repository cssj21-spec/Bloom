# HALO Ring → Bloom integration research and plan

_Status: research draft on the `halo-integration` branch. Third-party research written 2026-12-13. Bloom code claims fact-checked against this repo on 2026-12-14. No application code is changed by these notes. This file contains **no personal health data**; every example value is fake._

Related docs on this branch: [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md) (one Android bridge for any Health Connect source), [CODE-AUDIT.md](CODE-AUDIT.md), [DEVELOPMENT-ROADMAP.md](DEVELOPMENT-ROADMAP.md).

**Legend**

| Tag | Meaning |
|---|---|
| ✅ CONFIRMED | Read on the cited page during this research. |
| ⚠️ ASSUMPTION / UNVERIFIED | Inference, a search snippet only, a community report, or something that needs a test on the owner's real ring and phone. |
| ❌ NOT FOUND | Looked for it and found no public evidence. Treat as "does not exist" until shown otherwise. |

---

## Owner's device

**Planned purchase: Halo Ring 4 (tryhaloring.com), not yet owned.** The owner intends to buy this ring regardless of integration compatibility. It is candidate **B** in section 2. She does not own the ring, and she is not using a companion app for it.

| Item | Status |
|---|---|
| Which product | ✅ CONFIRMED, owner-reported on 2026-12-14: the Halo Ring 4 sold at tryhaloring.com. |
| Owned now | No. |
| Companion app | None yet. The seller's app page names **qRing, Luck Ring, or Smart Ring** (section 2). Which of those this unit pairs with is unknown until after delivery. |
| Gadgetbridge on this exact unit | ⚠️ UNVERIFIED until a pairing test after delivery. |
| Colmi rings | Technical reference only. Gadgetbridge's supported Colmi models (R02, R03, R06, R07, R09, R10, R12) document the protocol family in section 4.4. They are not a recommendation to buy a different ring. |
| Return window | ✅ The product page offers a 30-night risk-free trial, and the [refund policy](https://tryhaloring.com/policies/refund-policy) gives 30 days after delivery to start a return. That policy says to contact the seller before shipping a return. This plan does not ask the seller about the API, Health Connect, or export. |

**After delivery** (nothing to ask the seller):

1. Note which companion app the ring pairs with.
2. In that app's settings, check for a Health Connect toggle and which data types it lists.
3. Try pairing the ring with Gadgetbridge. Compatibility of this unit stays ⚠️ UNVERIFIED until that test.
4. If neither the vendor app's Health Connect path nor Gadgetbridge works, return the ring within the 30-night trial.

The integration path below is written for product B (that vendor app, plus Gadgetbridge if the pairing test succeeds), then the shared Health Connect bridge in [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md). Buying the ring does not depend on those tests.

---

## 1. Summary

1. **"HALO Ring" is not one product.** At least three unrelated products use the name (section 2). The owner plans to buy candidate **B**, the Halo Ring 4 from tryhaloring.com, and does not own it yet (see "Owner's device"). The companion app is still unknown until delivery. Section 2.3 is how to tell the products and apps apart. It is not a prompt to pick a different ring.
2. **There is no public developer API, SDK, or webhook for an individual owner.** One vendor (HALO LTDA, Brazil) announces an "open API for partners" for companies and clinics, but no public docs were found (section 3).
3. **The one reliable, free, local bridge is Android Health Connect.** ✅ HALO LTDA's app can share data with Health Connect (data types not published). ✅ Gadgetbridge (open source) can read the QRing/Colmi family of rings directly over Bluetooth, with no vendor app, no account and no cloud, and can then write to Health Connect or auto-export its database. ⚠️ Whether a US "Halo Ring 3/4" is Gadgetbridge-compatible is **unverified** (it is sold as QRing-compatible, which is a good sign).
4. **A browser (and Bloom's PWA) cannot read Health Connect.** ✅ Health Connect has no web API; an Android app must read it. So Bloom needs a bridge: a tiny offline companion app, a manual file import, or Web Bluetooth.
5. **Recommended path for the planned Halo Ring 4:** (a) add a versioned **import format + encrypted local store** to Bloom, plus **manual file import** and **Web Share Target** (works with no new app); (b) after delivery, use the vendor app the ring actually pairs with (qRing, Luck Ring, or Smart Ring) and try Gadgetbridge (compatibility of this unit is ⚠️ UNVERIFIED); (c) build one **"Bloom Bridge"** Android companion with no INTERNET permission that reads Health Connect from any source and hands an encrypted summary file to Bloom ([HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md)). **Fallbacks:** Gadgetbridge file export → manual import; experimental Web Bluetooth "Sync now" only if the protocol test shows a Colmi-family radio. The purchase does not depend on these tests. A failed test is a reason to use the 30-night return, not to shop for another ring.
6. **Readiness/recovery scores are vendor-proprietary and are not part of Health Connect.** Bloom should compute its own labeled-as-estimate recovery indicator from sleep, resting heart rate and HRV.

---

## 2. Product identification

### 2.1 Candidates

| # | Product | Maker / seller | Companion Android app | Evidence |
|---|---|---|---|---|
| A | **HALO Ring / HALO Band** (Brazilian brand, ring models "Halo Ring 3" / "3S") | HALO LTDA, Brasília, Brazil; site halodevice.co / halodevice.com.br | **"HALO Device"**, package `com.halodevices.app` | ✅ [Google Play listing](https://play.google.com/store/apps/details?id=com.halodevices.app), ✅ [About](https://halodevice.co/pages/about), ✅ [Tech specs](https://halodevice.co/pages/tech-specs) |
| B | **Halo Ring 3 / Halo Ring 4** (US-marketed, "$0 subscription", 12 finishes, titanium, Austin TX address) | "HALO Ring" / "HALO Ring International", tryhaloring.com / haloring.world | ✅ Vendor page says compatible apps are **"qRing, Luck Ring or Smart Ring"**. QRing is `com.app.cq.ring` by Yawell Intelligent | ✅ [tryhaloring.com/pages/halo-app](https://tryhaloring.com/pages/halo-app), ✅ [product page](https://tryhaloring.com/products/halo-ring), ✅ [Halo 4 vs 3](https://tryhaloring.com/pages/halo-ring-4-vs-halo-ring-3-updated), ✅ [QRing on Play](https://play.google.com/store/apps/details?id=com.app.cq.ring) |
| C | **"Halo Ring"** app by Yeyro Labs (`com.haloring.app`), tied to piring.co.in; listing last updated Nov 2023, 1K+ downloads | Yeyro Labs (India) | "Halo Ring" | ✅ [Google Play](https://play.google.com/store/apps/details?hl=en_US&id=com.haloring.app) (separate product; probably not what the owner has) |
| D | **halosmartring.co.uk "Halo Smart Ring"** | UK reseller | QRing (per search snippet) | ⚠️ Only a search snippet; page returned HTTP 500 when fetched |
| – | Amazon Halo (band, not ring), Halo Rise etc. | Amazon | n/a | ⚠️ Not researched; mentioned only because search results mix them in. Not a ring. |

### 2.2 What each candidate reportedly measures

* **A (HALO Device app):** ✅ readiness, sleep quality/duration, activity/exercise, heart rate, HRV, blood oxygen, stress, body temperature, sports records ([Play listing](https://play.google.com/store/apps/details?id=com.halodevices.app)). ✅ Ring hardware: Bluetooth 5.2 BLE, Realtek RTL8762 ESF chip, "Vcare VC30F-S" heart-rate sensor, ST motion sensor, skin temperature listed ([tech specs](https://halodevice.co/pages/tech-specs)). ✅ The app got menstrual-cycle tracking ([App Store listing](https://apps.apple.com/us/app/halo-device/id6761717203)).
* **B (Halo Ring 3/4):** ✅ sleep, heart rate, HRV, SpO2, stress, activity, "overnight temperature" for cycle tracking ([product page](https://tryhaloring.com/products/halo-ring)). The same page also advertises "EDA"; ⚠️ treat that as marketing until proven.
* **QRing app family (relevant to B):** ✅ steps, sleep, heart rate, SpO2, stress listed ([AppBrain summary](https://www.appbrain.com/app/qring/com.app.cq.ring)); the Play listing says data is "not encrypted" in transit ([Play](https://play.google.com/store/apps/details?id=com.app.cq.ring)).

### 2.3 How to tell the products apart

The planned purchase is already candidate B (Owner's device). This checklist is for after delivery, to see which companion app that unit pairs with. It is not a reason to switch products.

1. **Which app is on the phone?** Settings → Apps. `HALO Device` (HALO LTDA) = candidate **A**. `QRing` (Yawell) or "Luck Ring"/"Smart Ring" = candidate **B**. `Halo Ring` (Yeyro Labs) = **C**.
2. **Where was it bought / what is on the box or order email?** halodevice.co or .com.br = A. tryhaloring.com / haloring.world / Amazon "HALO Ring 4" = B.
3. **Shape (B only):** concave outer surface = Halo Ring 3, flat outer surface = Halo Ring 4 ([vendor page](https://tryhaloring.com/pages/halo-ring-4-vs-halo-ring-3-updated)).
4. **In the app:** Profile/Settings → app version, and any "Health Connect" or "Google Fit" toggle. Photo of the About screen + ring name shown in Bluetooth scan (e.g. `R02_xxxx`-style names are typical of the Colmi/QRing family — ⚠️ unverified for HALO-branded units).
5. **Optional, no-code Bluetooth check:** use a free BLE scanner (e.g. nRF Connect) and note the advertised device name and the service UUIDs. A `6E40FFF0-B5A3-F393-E0A9-E50E24DCCA9E` service would indicate the Colmi/QRing protocol family (see section 4.4).

---

## 3. Developer documentation, SDK, API, webhooks

| Item | Candidate A (HALO LTDA) | Candidate B (QRing family) |
|---|---|---|
| Public API for individual users | ❌ NOT FOUND. ✅ The About page says an "open API for partners" launched Oct 2026 as part of a multi-user platform for companies/clinics/hospitals/sports clubs ([About](https://halodevice.co/pages/about), [For business](https://www.halodevice.com.br/pages/para-empresas)); access is via "Quero ser parceiro" (become a partner). ⚠️ Assume it needs a business agreement and may not be free. | ❌ NOT FOUND for the app/cloud. |
| Public SDK / docs | ❌ NOT FOUND | ❌ No public vendor docs found. A reverse-engineering write-up mentions the manufacturer shipping an Android SDK that exposes only part of the ring's data ([case study](https://www.hiimmanshu.in/item/ring-reverse-engineering/)); ⚠️ it does not name the vendor. |
| Webhooks | ❌ NOT FOUND | ❌ NOT FOUND |
| Cloud account / servers | ✅ Account required; health data is synced to HALO's servers (hosted on Railway, US-Virginia) "for history, backup and account recovery" ([privacy policy](https://halodevice.co/pages/privacy-policy)). | ✅ Play "Data safety" says health data collected, no sharing with third parties, data not encrypted in transit ([Play](https://play.google.com/store/apps/details?id=com.app.cq.ring)). |
| Subscription | ✅ "No subscription" ([download page FAQ](https://halodevice.co/pages/download-app)) | ✅ Vendor page: "$0 subscriptions" ([page](https://tryhaloring.com/pages/halo-app)) |

---

## 4. Capability matrix

### 4.1 Integration surfaces

| Surface | A: HALO Device app | B: QRing-family ring (incl. Halo Ring 3/4 ⚠️) | Gadgetbridge (open-source app) |
|---|---|---|---|
| **Android Health Connect — app writes to it** | ✅ **Yes (optional, opt-in).** Play "What's new": "You can now share health and activity data from HALO with compatible apps through Health Connect. Choose what to share in Settings." ([Play](https://play.google.com/store/apps/details?id=com.halodevices.app)); policy: app can write to and read from Health Connect, consent is separate and optional ([policy](https://halodevice.co/pages/privacy-policy)). ⚠️ **Which record types is NOT published** — must be checked in the app/Health Connect permission screen. | ⚠️ UNVERIFIED. Reddit posts mention a Google Fit link in older QRing versions ([r/SmartRings](https://www.reddit.com/r/SmartRings/comments/1d085el/qring_app_colmi_r02_google_fit_now_possible/)); Google Fit is not a reliable target. No evidence found of Health Connect in current QRing. | ✅ Yes. Health Connect export of: steps, distance, active calories, heart rate, SpO2, HRV, body/skin temperature, resting HR, respiratory rate, sleep sessions, exercise, etc. "as long as your gadget records them"; on-device only ([Gadgetbridge HC docs](https://gadgetbridge.org/basics/integrations/health-connect/)) |
| **Health Connect read direction (Bloom side)** | ✅ Any Android app with permissions can read what HC holds ([read data](https://developer.android.com/health-and-fitness/health-connect/read-data)). Not web accessible (see 4.2). | same | same |
| **Samsung Health** | ⚠️ No evidence the HALO app writes to Samsung Health directly. ✅ Samsung Health ↔ Health Connect syncs both ways ([Samsung](https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect)), so HC is the right hub. A general article reports only Galaxy Ring writes to Samsung Health natively; third-party rings reach it via Health Connect ([Smart Ring HQ](https://smartringhq.com/blog/smart-ring-samsung-health-integration-uk-2026/)). | same | same |
| **Bluetooth LE** | ✅ BLE 5.2 ([specs](https://halodevice.co/pages/tech-specs)). ❌ No documented GATT profile found. ⚠️ Chipset (Realtek RTL8762) differs from Colmi — protocol unknown. | ⚠️ Likely the Yawell/Colmi protocol. ✅ Community-documented for Colmi R02/R03/R06/R10: Nordic-UART-style service `6E40FFF0-…` (write `6E400002`, notify `6E400003`), 16-byte packets with checksum ([colmi_r02_client](https://github.com/tahnok/colmi_r02_client/), [docs](https://tahnok.github.io/colmi_r02_client/)); no pairing keys needed. | ✅ Implements it for Colmi R02/R03/R06/R07/R09/R10/R12 ([Gadgetbridge Yawell page](https://gadgetbridge.org/gadgets/rings/yawell/)) |
| **CSV/JSON export from vendor app** | ❌ NOT FOUND in listing/privacy policy. Policy mentions rights to access/portability in general terms; ⚠️ unverified whether the app has an export button. | ❌ NOT FOUND. Reddit thread asks if data can be extracted from QRing ([thread](https://www.reddit.com/r/SmartRings/comments/1iyik59/qring_for_android/)); ⚠️ no confirmed answer read. | ✅ Auto-export of full ZIP or activity SQLite DB on a schedule ([auto export](https://gadgetbridge.org/internals/automations/auto-export/)); intent API for triggering sync/export ([intents](https://gadgetbridge.org/internals/automations/intents/)). A feature request for plain JSON sleep export is open ([issue #6975](https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/6975)), i.e. not available yet. |
| **Cloud REST API** | ❌ individual / ✅ announced for partners (see section 3) | ❌ | n/a (no cloud) |

### 4.2 Why Bloom itself cannot read Health Connect

✅ Health Connect and Samsung Health are on-device stores with no web endpoint; an Android app must read them ([Life Dashboard explainer](https://owen282000.com/life-dashboard/health-data-api/), [Open Wearables](https://openwearables.io/blog/how-to-access-google-health-connect-data-in-your-backend), [Terra](https://docs.tryterra.co/help-center/help-topics/data-api-sdk/mobile-sdk-setup-permissions-and-crashes/mobile-only-sources-need-sdk-not-web-or-rest)). (Third-party explainers, consistent with Android's own docs, which describe only native client APIs.)

### 4.3 Health Connect limits that affect the design (all ✅ [Android docs](https://developer.android.com/health-and-fitness/health-connect/read-data))

* Background reads need the extra permission `READ_HEALTH_DATA_IN_BACKGROUND` and a feature check; WorkManager periodic jobs are the documented pattern.
* By default an app can read only the **30 days before** the first permission grant unless it also requests `PERMISSION_READ_HEALTH_DATA_HISTORY`.
* Prefer aggregate queries (fewer rate-limit problems).
* Health Connect is part of Android 14+; on Android 13 and lower it is a separate Play Store app ([Gadgetbridge note](https://gadgetbridge.org/basics/integrations/health-connect/)). ⚠️ The owner's Android/One UI version is unknown.

### 4.4 Bluetooth details (community only)

* ✅ Colmi-family protocol is reverse-engineered and open: real-time HR/SpO2, step logs, HR logs, set time/HR-log interval are checked off in tahnok's client; ✅ sleep, SpO2 logs and stress are listed as **not done** there (README status may be stale) ([README](https://raw.githubusercontent.com/tahnok/colmi_r02_client/main/README.md)).
* ✅ Gadgetbridge nevertheless lists support for steps, heart rate, sleep (deep/light/REM/awake), SpO2, stress, HRV (newer firmware), temperature (**R05 and R09 only**), battery, manual HR measurement ([Gadgetbridge](https://gadgetbridge.org/gadgets/rings/yawell/)).
* ✅ Gadgetbridge warns that some Colmi-named rings with different hardware/app are unsupported; a Nov 2026 issue reports an R02 shown as unsupported ([issue #7440](https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/7440)). So even QRing-family compatibility is **per-unit**.
* ⚠️ A search snippet suggests a second "big data" GATT service (`DE5BF728-…`) carries larger history replies; not verified.
* ⚠️ Rings generally accept one BLE connection at a time; using Gadgetbridge or Web Bluetooth probably means disconnecting the vendor app (not verified).

---

## 5. Per-metric retrieval table

"Path" columns: **HC** = Health Connect (record type from [Android data types](https://developer.android.com/health-and-fitness/health-connect/data-types)); **GB** = Gadgetbridge direct BLE; **Vendor app** = readable only inside the vendor app.

| Metric | Health Connect record type (✅ exists) | A: HALO Device → HC | B: ring via Gadgetbridge | Direct BLE (Web Bluetooth / custom) | Notes |
|---|---|---|---|---|---|
| **Sleep** | `SleepSessionRecord` (interval + stages) | ⚠️ App lists sleep; HC type not published | ✅ GB reads sleep stages (Colmi family); ✅ GB exports sleep session to HC | ⚠️ Possible only via reverse-engineered parser; not in tahnok client status | Store per night, attribute to wake-up date. |
| **Heart rate** | `HeartRateRecord` (series), `RestingHeartRateRecord` | ⚠️ unverified which | ✅ GB (periodic HR log) → ✅ HC | ✅ documented for Colmi (HR log, real-time) | Store daily resting/avg/min/max, not raw series. |
| **HRV** | `HeartRateVariabilityRmssdRecord` (RMSSD, ms) | ⚠️ unverified | ✅ GB "HRV measurements (needs a recent firmware)" → ✅ HC | ⚠️ unverified | HC defines RMSSD; vendor may use SDNN — ⚠️ check units/definition. |
| **Blood oxygen (SpO2)** | `OxygenSaturationRecord` | ⚠️ unverified | ✅ GB SpO2 → ✅ HC | ✅ real-time SpO2 documented; SpO2 logs ⚠️ | Spot readings, not clinical. |
| **Skin temperature** | `SkinTemperatureRecord` (series of **deltas** vs baseline) and `BasalBodyTemperatureRecord` (absolute) | ⚠️ unverified; HALO says temperature tracked | ✅ GB "Temperature measurements (R05 and R09 only)" → ✅ HC skin/body temp | ⚠️ unverified | **Not equivalent to Bloom's manual basal temperature.** Keep separate (section 7). |
| **Activity / steps** | `StepsRecord`, distance, calories | ⚠️ "activity" listed; types unverified | ✅ GB steps → ✅ HC | ✅ documented (step logs) | Daily totals are enough. |
| **Recovery / readiness** | ❌ **No Health Connect record type** (list above has none) | ❌ HALO "Readiness" 0–100 is proprietary, shown only in app ([Play](https://play.google.com/store/apps/details?id=com.halodevices.app)); general article: proprietary scores don't transfer via HC ([Smart Ring HQ](https://smartringhq.com/blog/smart-ring-samsung-health-integration-uk-2026/)) | ❌ not in GB lists | ❌ | **Bloom computes its own** from sleep/RHR/HRV vs personal baseline (section 7.4). |

---

## 6. Sync architecture options

Constraints from Bloom as read in this repo (`README.md`, `app.js`, `sw.js`, `manifest.json` on `main`, fact-checked 2026-12-14): static site, no server, **single localStorage key `bloom-v1`**, whole state object stored as one JSON string. With a PIN, `save()` encrypts that JSON with **AES-256-GCM**. The key is PBKDF2-SHA256, 600,000 iterations, non-extractable, and held only in the `cryptoKey` variable while unlocked (`lock()` sets it to null). Each save uses a new random 12-byte IV. The stored envelope is `{"encrypted":true,"salt":"<b64>","iv":"<b64>","cipher":"<b64>"}` (16-byte salt, generated again whenever the PIN is set or changed). With no PIN, `bloom-v1` is the plaintext state JSON. There is no background sync or push. `sw.js` calls `respondWith` only for **same-origin GET** (cache name `bloom-v2`, cache-first). `manifest.json` has no `share_target`. The README's install instructions use any static HTTPS host and give GitHub Pages as an example. This GitHub repo has no homepage URL set, so a live Pages deployment is not established by the repo. Details and line references are in [CODE-AUDIT.md](CODE-AUDIT.md).

**Fact-check corrections (Bloom code only; third-party research above is unchanged):** an earlier draft said the encrypted envelope matched a wearable sketch that omitted `salt`, said the service worker "handles GET" without the same-origin check, said there was no background processing (the service worker does cache same-origin GETs; there is no background sync or push), and said the app is installed as a PWA from GitHub Pages. Those points are corrected in this paragraph and in section 7.2. Section 8 no longer says the repo is "public by design"; the README makes publicity a choice, and this GitHub repository is in fact public. The `btoa(String.fromCharCode(...))` pattern, the 600,000 PBKDF2 iterations, manual lock, unencrypted exports, and `esc()` / CSV formula guard are accurate and are audited in [CODE-AUDIT.md](CODE-AUDIT.md).

### 6.1 Options compared

| # | Option | Automatic? | Free / local? | Effort | Pros | Cons / risks |
|---|---|---|---|---|---|---|
| **1** | **Manual import** of a JSON/CSV file via file picker | No (user taps) | ✅ fully local | **Low** (Bloom-side only) | Works with *any* source (Gadgetbridge export, a converter, hand-built file). Zero new apps for Bloom. Lets us finalize the data model first. | Manual. File sits unencrypted in Downloads unless the producer encrypts it. |
| **2** | **Web Share Target** (Bloom registers as a share target; a companion/automation "shares" the file to Bloom) | Semi (1 tap, or 0 if the automation app can fire the share) | ✅ | **Low–Med** | No native code in Bloom. Stays a PWA. ✅ Chrome Android 76+ supports file share targets for installed PWAs ([Chrome docs](https://developer.chrome.com/docs/capabilities/web-apis/web-share-target)). | Needs manifest change + **service worker POST handler** (current sw.js only intercepts GET; on a static host a POST would 404) → carefully tested change to files that affect existing offline behavior. Import still needs Bloom unlocked. |
| **3** | **"Bloom Bridge" native companion** (Kotlin, reads Health Connect on a WorkManager schedule, writes an encrypted daily-summary file, hands it to Bloom via option 1/2) | ✅ Mostly (reads daily in background; Bloom ingests next time it is opened and unlocked) | ✅ Can ship **without the INTERNET permission**, which makes "no network" verifiable | **Med–High** (Android Studio, Health Connect permissions + rationale screen, sideload or Play) | Uses the official, supported Health Connect API incl. background read ([docs](https://developer.android.com/health-and-fitness/health-connect/read-data)). Works with ring A, or any ring/app that writes HC (incl. Gadgetbridge). Source is small and auditable. | A second thing to build, install and maintain. ⚠️ Sideloaded-app policy for Health Connect permissions is unverified (Play distribution requires a data-use declaration; sideload may differ). Can't write into Bloom's localStorage directly — hand-off needed (see 6.3). |
| **4** | **Capacitor wrapper** of Bloom + a Health Connect plugin | Yes, same as 3 | ✅ | **High** | One app; direct JS↔native bridge. | Capacitor's WebView has its **own origin and storage**, separate from the installed PWA/Chrome → logs must be migrated via backup/restore and then two copies exist. Community HC plugins are small/alpha ([ubie-oss](https://github.com/ubie-oss/capacitor-health-connect/), [sprintwerk — "Alpha"](https://github.com/sprintwerk/capacitor-android-health-connect)); ⚠️ coverage of HRV/SpO2/skin temp/sleep stages unverified. Changes Bloom's "static site on GitHub Pages" model; more to keep in sync with ChatGPT's UI work. |
| **5** | **TWA** (Trusted Web Activity) wrapper | n/a | ✅ | Med | ✅ Shares storage with Chrome ([third-party explainer](https://pwatoapp.com/blog/shared-storage-and-cookies-in-android-twas)) so no data migration. | ✅ Chrome docs: the host app **cannot** access the page's localStorage or cookies; coordination only via URLs/intents ([Chrome docs](https://developer.chrome.com/docs/android/trusted-web-activity/overview)). It adds little over the existing PWA for this purpose — only useful as a Health Connect host if combined with option 3's intent hand-off. Not recommended on its own. |
| **6** | **Web Bluetooth** directly from Bloom to the ring | No (page must be open; connect needs a user tap) | ✅ | **Med–High**, plus per-ring reverse engineering | ✅ Chrome for Android supports Web Bluetooth over HTTPS with a user gesture ([Chrome docs](https://developer.chrome.com/docs/capabilities/bluetooth)). No extra app. | Not automatic/background. Protocol known only for the Colmi family (⚠️ if the ring is one). Sleep/HRV/temperature parsing is not in the simple client; must port from Gadgetbridge source. Ring may refuse a second connection while the vendor app is connected. Needs the service UUID in `optionalServices`. Good as an **experimental "Sync now"**, poor as the main path. |
| **7** | **Automation apps** (Tasker, MacroDroid) + Gadgetbridge intents/auto-export | Yes (file/trigger based) | Tasker is paid ⚠️ (price unverified); MacroDroid has a limited free tier ⚠️ unverified | Low–Med | No custom app; Gadgetbridge supports scheduled DB export + intents ([auto export](https://gadgetbridge.org/internals/automations/auto-export/), [intents](https://gadgetbridge.org/internals/automations/intents/)). | Output is a SQLite DB/ZIP, not Bloom's format → needs a converter anyway. Automation tools can't write into Bloom either; they can only fire a share/open. Fragile. Not free-first. |
| **8** | **Google/vendor cloud API** | – | ❌ cloud, partner/business only | – | – | Violates "local, subscription-free". Rejected. |

### 6.2 Recommendation

The planned ring is product B. The owner is buying it whether or not Gadgetbridge or Health Connect works. Do not treat another ring as the alternative.

1. **Phase 0 — after delivery (no code, no questions to the seller).** Follow the checklist under "Owner's device": which companion app pairs, whether that app has a Health Connect toggle and which types it lists, then a Gadgetbridge pairing test. Gadgetbridge compatibility of this Halo Ring 4 stays ⚠️ UNVERIFIED until that test. Colmi model names stay a protocol reference (section 4.4), not a different purchase.
2. **Phase 1 — Bloom data layer + manual import (options 1 + 2) on the `halo-integration` branch.** Define the import file schema (section 7), add a separate encrypted store, a "Import wearable data" button in Settings, and Share Target. This is useful on day one and de-risks everything else because any source can feed it. Fix the `btoa` spread and the second-key PIN path first ([CODE-AUDIT.md](CODE-AUDIT.md)).
3. **Phase 2 — get this ring's data into Health Connect.**
   * Use whichever companion app the ring actually pairs with (the seller page names qRing, Luck Ring, or Smart Ring). If that app writes Health Connect, record the listed data types. Whether today's QRing build writes Health Connect is still ⚠️ UNVERIFIED (section 4.1).
   * Try **Gadgetbridge** (pair the ring without the vendor app, enable Health Connect export and "Sync after device sync"). If it pairs, sleep/HR/HRV/SpO2/steps (and temperature on hardware Gadgetbridge supports) can reach Health Connect locally. If it does not pair, keep using the vendor app and import whatever that app can already export or share. Product A (HALO Device) is a different ring and is not the plan.
4. **Phase 3 — "Bloom Bridge" companion (option 3)**: one app that reads Health Connect, not a HALO-only client. It reads once or twice a day via WorkManager, aggregates to the daily schema, encrypts, and writes/shares the file to Bloom. No network permission. Record types, source packages, duplicates, Samsung, and other wearables are in [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md).
5. **Fallback chain:** Bridge → Gadgetbridge ZIP/DB auto-export + a one-off converter → manual file import → manual entry in Bloom's existing Sleep/Temp fields. If none of the ring paths work, the owner can return this ring within the 30-night trial (see the checklist). That is a return, not a switch to another model.
6. **Optional experiment:** Web Bluetooth "Sync now" only if the pairing test shows a Colmi-family protocol (steps/HR first). Not assumed for this unit.

### 6.3 Hand-off design (how data gets into an encrypted, offline PWA)

Only Bloom, with the PIN-derived key unlocked, can write the encrypted store. So the companion must produce a **self-protecting file**:

* Bloom (Settings → "Wearable sync") generates a random 256-bit **sync key** with `crypto.getRandomValues`, stores it inside Bloom's encrypted data, and shows it once as text/QR for the owner to paste into the Bridge app. (Alternative: ECDH P-256 key pair so the Bridge only ever holds a public key — more complex; recommended later.)
* The Bridge writes `bloom-wearable-YYYY-MM-DD.bloomsync` = JSON `{v:1, iv, cipher}` (AES-GCM) of the import schema below. Plaintext health data never lands in Downloads.
* Bloom imports via file picker / share target, **decrypts with the sync key, validates strictly** (same style as Bloom's existing restore validator), and upserts into the wearable store. Then the owner deletes the file (Bloom can say so).
* ⚠️ Future (unverified) improvement: the Bridge could expose a `http://localhost` endpoint for Bloom to fetch, but Chrome's local-network-access rules and prompts for HTTPS pages are unverified; not recommended for v1.

---

## 7. Local data model (proposal)

### 7.1 Principles

* **Do not touch `data.logs`.** Bloom's existing fields (`temp` basal temp in °F, `sleep` hours, `tags`, etc.) stay manual and authoritative. Wearable data is **separate** and only *displayed beside* them or used for analysis.
* **Daily summaries, not raw series.** Bloom serializes its entire state as one string and base64-encodes the ciphertext with `btoa(String.fromCharCode(...bytes))`. ⚠️ That spread pattern can throw once the byte array is large (limit is engine-dependent, order of ~100k elements), and localStorage is typically ~5 MB per origin (⚠️ browser-dependent). A year of per-day summaries (~0.3 KB/day ≈ 110 KB) would stress this if stored inside the main blob. **So use a second key.**
* **Same protection as the rest of Bloom:** if a PIN is enabled the wearable store is encrypted with the **same derived AES-GCM key** (fresh random 12-byte IV per save, same salt stored in `bloom-v1`); if no PIN, it is stored plain exactly like Bloom stores its data today. PIN set/change/remove must re-save both keys.
* **Idempotent, de-duplicated import**: one record per date; re-importing replaces that date's metrics from the same source.

### 7.2 Storage layout

```
localStorage["bloom-v1"]            existing, unchanged
    no PIN:   JSON app state {logs, cycle, duration, mode, reminders, theme, activeStart}
    with PIN: {"encrypted":true,"salt":"<b64>","iv":"<b64>","cipher":"<b64>"}
              // salt: 16 random bytes, new salt whenever the PIN is set or changed
              // iv: 12 random bytes per save
              // cipher: AES-256-GCM of JSON.stringify(data)
              // key: PBKDF2-SHA256, 600,000 iterations, non-extractable, memory only

localStorage["bloom-wearable-v1"]   NEW. Not an identical copy of the bloom-v1 object.
    no PIN:   the JSON in section 7.3, stored as plaintext JSON the same way bloom-v1 is
    with PIN: {"encrypted":true,"iv":"<b64>","cipher":"<b64>"}
              // same derived key as bloom-v1
              // salt is read from bloom-v1's envelope; it is not repeated here
```

`bloom-v1`'s encrypted object includes `salt`. The wearable object should not be described as the same envelope. (A later move to IndexedDB for raw series is possible; not needed for v1. ⚠️ Chunked base64 helper recommended so large payloads cannot hit the spread limit in `b64` on line 5 of `app.js`.)

### 7.3 Decrypted JSON schema (v1) — **fake example data only**

```json
{
  "v": 1,
  "device": { "label": "HALO ring (example)", "family": "unknown", "firstSeen": "2026-12-01" },
  "syncKeyId": "k1",
  "days": {
    "2026-12-10": {
      "source": { "path": "healthconnect", "app": "com.example.source", "importedAt": "2026-12-11T07:05:00-05:00" },
      "sleep":   { "start": "2026-12-09T23:12:00-05:00", "end": "2026-12-10T06:48:00-05:00",
                   "totalMin": 441, "stagesMin": { "awake": 22, "light": 250, "deep": 71, "rem": 98 } },
      "hr":      { "restingBpm": 61, "avgBpm": 72, "minBpm": 52, "maxBpm": 131 },
      "hrv":     { "nightAvgMs": 48, "metric": "rmssd", "samples": 5 },
      "spo2":    { "avgPct": 96.8, "minPct": 93.0, "samples": 12 },
      "skinTemp":{ "nightAvgC": 33.9, "deltaFromBaselineC": 0.3, "kind": "skin-delta" },
      "activity":{ "steps": 7342, "activeKcal": 310, "distanceM": 5120 },
      "vendorScores": { "readiness": 72 }
    }
  },
  "derived": {
    "2026-12-10": { "recoveryEstimate": 68, "method": "bloom-v1", "baselineDays": 28 }
  }
}
```

Field rules: ISO-8601 dates in the **user's local time zone**; sleep is keyed by **wake-up date**; all fields optional (a ring will miss metrics); units fixed (°C, ms, %, bpm, minutes, metres); `metric` records whether HRV is RMSSD or SDNN so values from different sources are not mixed silently; `vendorScores` is optional, display-only, never used in Bloom's calculations.

### 7.4 Temperature and recovery handling

* **Skin temperature ≠ basal body temperature.** Health Connect treats them as different record types ([data types](https://developer.android.com/health-and-fitness/health-connect/data-types)): skin temperature is a series of deltas from a baseline, BBT is an absolute reading. Keep `skinTemp` separate from Bloom's manual °F `temp`. ⚠️ Whether an overnight skin-temperature *shift* helps Bloom's cycle analysis is an assumption for ChatGPT/the owner to evaluate; it must be presented as a trend, not a diagnosis or contraception aid (consistent with Bloom's existing disclaimers).
* **Recovery (Bloom estimate):** compare last night's sleep duration, resting HR (lower than baseline = better) and HRV (higher = better) against the owner's own rolling 28-day median/MAD, combine into a 0–100 index, label "Bloom estimate — not medical advice", and store method + baseline window so changes in the formula are traceable.

### 7.5 Interface contract for ChatGPT's cycle-analysis work

Expose read-only helpers (e.g. `wearable.get(date)`, `wearable.range(from,to)`) returning the structure above; never write to `data.logs` from import code; keep all code in a separate file (e.g. `wearable.js`) so main-branch app.js changes stay minimal and merge cleanly.

---

## 8. Privacy and security notes

**Repository hygiene (public repo + public GitHub Pages)**

* This GitHub repo is public. The README says the code is public if the repository is public, and that logs are not uploaded. Therefore **never commit**: exports, backups (`bloom-backup.json`, `bloom-report.csv`), Gadgetbridge ZIP/SQLite files, Health Connect dumps, `.bloomsync` files, sync keys, PINs, Play/keystore files, `local.properties`, API keys, screenshots of health data.
* Add to `.gitignore` on the branch: `*.bloomsync`, `bloom-backup*.json`, `bloom-report*.csv`, `*.sqlite`, `Gadgetbridge*`, `*.keystore`, `*.jks`, `local.properties`, `.env*`, `fixtures-private/`.
* Tests and docs use **synthetic fixtures only**, clearly named `example-*.json` with obviously fake values. Consider a pre-commit/CI grep that rejects files containing real-looking timestamps with the owner's time zone, or any `.bloomsync`.
* GitHub Pages serves everything in the published branch publicly: keep any private tooling out of the Pages source.

**Runtime**

* No analytics, no external scripts, no network calls added (Bloom's current stance). The Bridge app should declare **no INTERNET permission** so Android itself enforces this.
* The sync key lives only inside Bloom's encrypted state and the Bridge's private app storage (Android Keystore-backed if possible). Rotating the key = generate a new one in Bloom and re-paste.
* Request the **minimum Health Connect read permissions** (sleep, heart rate, resting HR, HRV, SpO2, skin temperature, steps) and nothing else; Health Connect shows and lets the user revoke each one ([Android help](https://support.google.com/android/answer/12201230?hl=en)).
* Strict validation of imported files (types, ranges, date format, max size) to avoid corrupting `bloom-v1`; sanitize any text before rendering (Bloom's `esc()` helper exists); CSV export must keep Bloom's formula-injection guard.
* Bloom has no auto-lock and its exports are unencrypted (✅ README). Wearable data raises the sensitivity of a stolen/unlocked phone; consider an auto-lock timer on the branch (coordinate with ChatGPT).
* Short numeric PINs are weak against offline guessing (✅ README acknowledges this); a longer passphrase is advisable once more sensitive data is stored.
* Vendor-side exposure that already exists regardless of Bloom: ✅ HALO LTDA stores health data on its servers ([policy](https://halodevice.co/pages/privacy-policy)); QRing's Play listing says data isn't encrypted in transit ([Play](https://play.google.com/store/apps/details?id=com.app.cq.ring)). Using Gadgetbridge instead removes the vendor cloud for ring B (✅ no account required to pair per [Gadgetbridge](https://gadgetbridge.org/gadgets/rings/yawell/)).
* Origin note: GitHub Pages user sites share one origin (`cssj21-spec.github.io`) across repos, so other projects on the same account could read Bloom's localStorage. ⚠️ Consider a custom domain or keeping unrelated apps off that origin. (Reasoned from the browser same-origin policy; not tested.)
* Changing the hosting URL creates a new origin and Bloom data does not follow (✅ README): the import design must never assume a fixed origin. A live GitHub Pages URL is not configured on this repo (`homepage` is empty); treat "hosted on `cssj21-spec.github.io`" as ⚠️ until the owner says where it is published.

---

## 9. What changes in Bloom (proposed, on `halo-integration` only)

| Area | Change | Risk to existing behavior |
|---|---|---|
| New `wearable.js` | Schema validation, upsert, encrypt/decrypt via the existing key, derived recovery estimate | None to existing code if kept separate |
| `app.js` | Small hooks: load/save second key; PIN set/remove re-saves both; "Import wearable data" in Settings; read-only display widgets (UI is ChatGPT's area) | Low–Med; touches `save()`/`persist()` paths — needs regression test of PIN enable/disable/unlock/restore |
| `app.js` | Replace `btoa(String.fromCharCode(...))` with a chunked helper (also protects the existing blob as logs grow) | Low; must stay byte-compatible with existing stored data |
| `manifest.json` + `sw.js` | `share_target` with file accept; SW handler for the share POST; bump the cache name (today `const CACHE='bloom-v2'` in `sw.js`) | Med; SW bugs can break offline loading — test carefully. `sw.js` currently calls `respondWith` only for same-origin GET, and that handler is cache-first, so an `app.js`-only change does not reach installed PWAs until `sw.js` itself changes ([CODE-AUDIT.md](CODE-AUDIT.md)). |
| Backup/restore | Include wearable store in encrypted backup option; keep current JSON backup unchanged | Low |

Nothing here should be merged to `main` without the owner's approval.

---

## 10. Open questions for the owner

The ring choice is settled: Halo Ring 4 from tryhaloring.com, not yet owned, and the purchase does not wait on compatibility. Still open:

1. **After delivery:** which of qRing, Luck Ring, or Smart Ring does this unit pair with? A screenshot of that app's About screen (no health data) is enough.
2. **After delivery:** does that app have a Health Connect toggle, and which data types does it list? Gadgetbridge pairing result for this unit?
3. **Android/One UI version** and whether Health Connect is built in (Settings → Health Connect on Android 14+) or a Play Store app.
4. Is it acceptable to **pair the ring with Gadgetbridge instead of** (or in addition to) the vendor app, accepting the vendor app may lose sync while Gadgetbridge is connected? Does the owner already use Gadgetbridge or install apps from F-Droid?
5. Comfortable **installing a small self-built APK (sideloading)** for the Bridge, or must it be Play-Store-only?
6. **Automation level:** is "open Bloom and tap Import" acceptable, or must it be fully hands-free?
7. Which metrics matter most (sleep, resting HR, HRV, skin-temp trend, SpO2, steps)? How far back should history import go (Health Connect defaults to 30 days before the first permission grant)?
8. Should wearable data be included in Bloom's backups/CSV export, given those exports are unencrypted today?
9. Where will Bloom be hosted? This repo does not set a homepage. If it is a GitHub Pages site on `cssj21-spec.github.io`, other repos on that host share the origin and can read `localStorage`. Are there other apps on that origin?
10. Should Bloom **show** wearable data only, or also feed it into cycle predictions (a decision for ChatGPT's analysis work; skin-temperature trend as an input is still an ⚠️ assumption)?

---

## 11. Next steps

The ring is a planned Halo Ring 4 purchase. Nothing in this list asks the seller about integration. Colmi models are not a substitute purchase.

| Step | Who | Notes |
|---|---|---|
| Buy the Halo Ring 4 if the owner still wants it | Owner | Independent of the tests below. |
| After delivery: note which companion app the ring pairs with | Owner | qRing, Luck Ring, or Smart Ring are the names on the seller's app page. |
| After delivery: check that app's settings for a Health Connect toggle and the data types it lists | Owner | Do not ask the seller. The permission screen is the source. |
| After delivery: try pairing with Gadgetbridge | Owner | Result stays ⚠️ UNVERIFIED until this test. Enable Health Connect export only if the ring pairs. |
| If neither path works, return within the 30-night trial | Owner | The seller's refund policy says to contact them before shipping a return. That is the return process only. |
| Decide Q4–Q6 in section 10 (Gadgetbridge as the daily app, sideload, automation level) | Owner | Sets Bridge scope. |
| Finalize schema v1 + fake fixtures; implement `wearable.js` + import UI on `halo-integration` | Bloom Bot, UI with ChatGPT | Keep `main` untouched until the owner approves. |
| Chunked base64 + second-key encryption, with tests for PIN on/off/change and backup/restore | Bloom Bot | [CODE-AUDIT.md](CODE-AUDIT.md) and section 9. |
| Share Target POST handling in `sw.js` on a throwaway branch or test host | Bloom Bot | Verify before changing the service worker people already have installed. |
| Build "Bloom Bridge" (Kotlin, no INTERNET permission) for any Health Connect source | Bloom Bot | [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md). Types the ring actually writes are confirmed only by the post-delivery check. |

---

## 12. Source list

* HALO Device app (Play): https://play.google.com/store/apps/details?id=com.halodevices.app
* HALO LTDA About / Tech specs / Download FAQ / Privacy policy / For business: https://halodevice.co/pages/about · https://halodevice.co/pages/tech-specs · https://halodevice.co/pages/download-app · https://halodevice.co/pages/privacy-policy · https://www.halodevice.com.br/pages/para-empresas
* HALO Device (App Store): https://apps.apple.com/us/app/halo-device/id6761717203
* Halo Ring 4 / app compatibility: https://tryhaloring.com/products/halo-ring · https://tryhaloring.com/pages/halo-app · https://haloring.world/pages/halo-app · https://tryhaloring.com/pages/halo-ring-4-vs-halo-ring-3-updated
* Halo Ring (Yeyro Labs): https://play.google.com/store/apps/details?hl=en_US&id=com.haloring.app
* QRing: https://play.google.com/store/apps/details?id=com.app.cq.ring · https://www.appbrain.com/app/qring/com.app.cq.ring
* Gadgetbridge: https://gadgetbridge.org/gadgets/rings/yawell/ · https://gadgetbridge.org/basics/integrations/health-connect/ · https://gadgetbridge.org/internals/automations/auto-export/ · https://gadgetbridge.org/internals/automations/intents/ · https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/7440 · https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/6975
* Colmi protocol client: https://github.com/tahnok/colmi_r02_client/ · https://tahnok.github.io/colmi_r02_client/
* Android Health Connect: https://developer.android.com/health-and-fitness/health-connect/data-types · https://developer.android.com/health-and-fitness/health-connect/read-data · https://support.google.com/android/answer/12201230?hl=en
* Samsung Health ↔ Health Connect: https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect · https://smartringhq.com/blog/smart-ring-samsung-health-integration-uk-2026/
* No web API for Health Connect: https://owen282000.com/life-dashboard/health-data-api/ · https://openwearables.io/blog/how-to-access-google-health-connect-data-in-your-backend
* Web Bluetooth: https://developer.chrome.com/docs/capabilities/bluetooth · Web Share Target: https://developer.chrome.com/docs/capabilities/web-apis/web-share-target · TWA: https://developer.chrome.com/docs/android/trusted-web-activity/overview
* Capacitor HC plugins: https://github.com/ubie-oss/capacitor-health-connect/ · https://github.com/sprintwerk/capacitor-android-health-connect
* Bloom source read in this repo: `README.md`, `app.js`, `index.html`, `manifest.json`, `sw.js` (fact-checked 2026-12-14). Public URL: https://github.com/cssj21-spec/Bloom
* Halo Ring 4 trial and refund policy (planned purchase, not yet owned): https://tryhaloring.com/products/halo-ring · https://tryhaloring.com/policies/refund-policy
* Universal Health Connect bridge: [HEALTH-CONNECT-INTEGRATION.md](HEALTH-CONNECT-INTEGRATION.md)
