# HALO Ring 4 — research update (2026-12-14)

_Follow-up to [HALO-INTEGRATION.md](HALO-INTEGRATION.md). Research only: no Bloom code changed, nothing pushed, no personal data. Tags: ✅ CONFIRMED (source read), ⚠️ ASSUMPTION / UNVERIFIED, ❌ NOT FOUND._

**Context:** the owner plans to buy the **Halo Ring 4 from tryhaloring.com** ($64 page price, "no subscription", 5-day battery, marketed sensors: SpO2, skin temp, EDA, HRV, sleep stages, cycle tracking — [product page](https://tryhaloring.com/products/halo-ring)) whether or not it integrates. She does not want to contact the seller.

---

## 1. Headline findings (read this first)

1. **The Halo Ring 4 is most likely NOT a Colmi/Yawell (QRing) ring.** The vendor page lists three compatible apps ("qRing, Luck Ring or Smart Ring"), but real Halo Ring 4 buyers report that the **box QR code sends them to the LuckRing app** (Android `com.kewo.coolring`, developer "kewowatch" = Shenzhen Coolwear/Kewo). A Halo-branded rep reply on the same thread also says to use "the LuckRing app provided by the QR code included with your Halo Ring, as other smart-ring apps such as QRing or SRing may not be compatible" (⚠️ a Reddit account claiming to speak for the vendor). Sources: [r/HaloRing "Tracking BBT"](https://www.reddit.com/r/HaloRing/comments/1wuc94x/tracking_bbt/) (search-result text), [r/HaloRing "Which App Do You Use?"](https://www.reddit.com/r/HaloRing/comments/1txvmth/which_app_do_you_use/) ("older halo ring … Da Rings; newer one … Luck Ring"), [vendor app page](https://tryhaloring.com/pages/halo-app).
2. **The LuckRing family speaks a different Bluetooth protocol from Colmi/QRing**, so **Gadgetbridge's Colmi driver will not read it.** Gadgetbridge's ring list contains only Amazfit, Ultrahuman and Yawell/Colmi ([Gadgetbridge rings](https://gadgetbridge.org/gadgets/rings/)); the only public reverse-engineering of LuckRing/TK18 found is for an **iOS** app, PulseLoop ([docs page](https://raw.githubusercontent.com/saksham2001/PulseLoopiOS/main/docs/hardware/luckring.md), [PR #90](https://github.com/saksham2001/PulseLoopiOS/pull/90)), which states the K6 protocol "shares nothing with the other ring families".
3. **LuckRing has no Health Connect.** A Google Play review (Aug 2026) says Health Connect support is missing, so no sync to Fit or Samsung Health ([Play, German listing](https://play.google.com/store/apps/details?hl=de&id=com.kewo.coolring)). No changelog or listing mentions Health Connect or Samsung Health. ⚠️ Absence of evidence, but consistent.
4. **The ring she receives could be any of several hardware families.** Vendor pages list qRing/LuckRing/"Smart Ring"; the Halo Ring 3 and earlier units reportedly used Da Rings (MoYoung); one buyer got a ring whose instruction sheet said "LuckRing" with no company name in the box ([r/SmartRings "Halo Ring Scam"](https://www.reddit.com/r/SmartRings/comments/1r1l6kl/halo_ring_scam/)). **The only reliable identifier is the app named by the QR code in the box (checklist, section 8).**
5. **Several advertised sensors are unconfirmed.** Reddit buyers report **no temperature reading** on Halo Ring 4 in LuckRing (one commenter: "doesn't track it unless you have the fertility one"). **No ring protocol document read mentions EDA at all**, so treat "EDA" as marketing until a reading appears in the app.
6. **Purchase-risk flag (owner is free to proceed):** multiple independent reports say tryhaloring / "Halo Ring" has had non-delivery, support silence and refunds reduced by a restocking fee (section 7). This is separate from integration and does not require contacting the seller; it affects *how* she pays.
7. **Recommended path changes** — see section 9. In short: Gadgetbridge and vendor-app Health Connect are now **unlikely** for this ring; the realistic automatic path is **reading the ring directly over Bluetooth** (Web Bluetooth from Bloom, or a small Android reader), with manual entry as the guaranteed fallback.

---

## 2. Which companion app does the Halo Ring 4 use? (question 1)

| Claim | Status | Source |
|---|---|---|
| Vendor says the Halo ring works with "qRing, Luck Ring or Smart Ring" | ✅ | [tryhaloring.com/pages/halo-app](https://tryhaloring.com/pages/halo-app) |
| Halo Ring 4 owners are pointed to **LuckRing** by the QR code in the box | ✅ (user reports, Reddit) | [Tracking BBT](https://www.reddit.com/r/HaloRing/comments/1wuc94x/tracking_bbt/) |
| QRing (Yawell) does not bind/show temperature on that unit; SRing would not bind | ✅ one user report | same thread |
| Older Halo ring used **Da Rings** (MoYoung) | ✅ one user report | [Which App Do You Use?](https://www.reddit.com/r/HaloRing/comments/1txvmth/which_app_do_you_use/) |
| Halo Ring 4 = a "TK18" ring made by Coolwear/XingFei | ⚠️ **ASSUMPTION** (nothing links the Halo name to TK18 directly; only the shared LuckRing app) | see section 3 |
| Ring 3 vs 4 shape: concave vs flat | ✅ vendor | [Halo 4 vs 3](https://tryhaloring.com/pages/halo-ring-4-vs-halo-ring-3-updated) |

**Android app candidates**

| App | Package | Developer | Notes |
|---|---|---|---|
| **LuckRing** | `com.kewo.coolring` | kewowatch / Shenzhen Coolwear (柯沃) Technology | ✅ Play: ~100K+ downloads, 2.7★, "Data isn't encrypted", "may share app info & device IDs with third parties", "Data can't be deleted"; reviews report disconnects and lost sleep/step data after updates ([Play](https://play.google.com/store/apps/details?hl=en&id=com.kewo.coolring)). ✅ Privacy policy collects name, email, gender, height, weight, age on registration ([policy](https://luckring.coolwear.fit/app/LuckRing/privacyPolicy-en.html)) and a backend exists at `luckring.coolwear.fit` (per PulseLoop doc). |
| **QRing** | `com.app.cq.ring` | Yawell Intelligent | ✅ Colmi-family app, 500K+ installs ([Play](https://play.google.com/store/apps/details?id=com.app.cq.ring)). |
| **Da Rings** | `com.moyoung.ring` | MO YOUNG LIMITED (魔样科技) | ✅ ([Play](https://play.google.com/store/apps/details?hl=en_US&id=com.moyoung.ring)); App Store listing mentions Apple Health sync ([App Store](https://apps.apple.com/us/app/da-rings/id6443980625)); no Android Health Connect mention found. |
| SRing / "Smart Ring" | `com.tenqus.sring` (SRing) | "minghao ruan" | ✅ exists ([Play](https://play.google.com/store/apps/details?hl=en_US&id=com.tenqus.sring)); not researched further. |

---

## 3. OEM / hardware identification (question 1, continued)

* ❌ **No FCC filing under a "Halo"/tryhaloring name was found**, and **no teardown of the Halo Ring 4** was found. A search for a Halo Ring FCC ID returned only scam-report pages. The product pages show a US address (Austin, TX) but no manufacturer. (FCC database could be searched directly by the owner or a later check by grantee name; ⚠️ not done here.)
* ✅ **LuckRing app maker**: Shenzhen Coolwear Technology Co., Ltd., FCC ID **2BKWA-L01** "Smart Ring" (granted Sep 2024, BLE 2402–2480 MHz) — [fccid.io/2BKWA-L01](https://fccid.io/2BKWA-L01). Exhibits (internal/external photos, user manual) are listed on that page but their contents were not read.
* ✅ **TK18 ring (LuckRing app)**: a wholesale spec sheet from XingFei Technology lists CPU "AB2026B3", heart-rate sensor "HX3918", G-sensor "DA267", 15–20 mAh battery, BLE 5.0, "APP: LuckRing", features heart rate, sleep, SpO2, steps, pressure/stress, "HRV arrhythmia" — **no temperature sensor and no EDA listed** ([xing-fei.com TK18](https://xing-fei.com/product/smart-ring-tk18/)). ⚠️ The Halo Ring 4 may be a different model in the same app family.
* ✅ **Colmi/Yawell**: Yawell Intelligent holds FCC ID 2AOM3-R02 for the R02 ([fccid.io](https://fccid.io/2AOM3-R02)) and runs QRing; Colmi is the best-known licensed brand ([Gadgetbridge](https://gadgetbridge.org/gadgets/rings/yawell/)). **No evidence found that Halo Ring 4 is Colmi/Yawell hardware.**
* ✅ Counter-evidence that Halo-branded rings are not one hardware design: a buyer's box said "LuckRing" while the order was a "Halo Ring" ([r/SmartRings](https://www.reddit.com/r/SmartRings/comments/1r1l6kl/halo_ring_scam/)); a separate "Halo Ring 3" reseller page says Qring ([search snippet, halosmartring.co.uk](https://halosmartring.co.uk/), fetch returned HTTP 500).
* ⚠️ Related storefronts using the same brand: tryhaloring.com, haloring.world ("HALO Ring International", same Austin address), wehaloring.com, usehalosmart.com, haloring.shop, haloring.us. They may or may not be the same operator. Make sure the owner buys from the exact site she intends to.

**Conclusion:** most probable OEM for a unit that ships with the LuckRing app is **Shenzhen Coolwear/Kewo ("K6", service F618)**. Hardware could still vary per batch (QRing/Yawell, MoYoung, others).

---

## 4. Health Connect / Samsung Health support of these apps (question 2)

| App | Health Connect | Samsung Health | Evidence |
|---|---|---|---|
| **LuckRing** | ❌ NOT FOUND; ✅ user review says the connection is missing | ❌ NOT FOUND (a review says no sync to Fit or Samsung Health) | [Play DE listing review, 10 Aug 2026](https://play.google.com/store/apps/details?hl=de&id=com.kewo.coolring); Play "what's new" only says "Fixed known bugs" |
| **QRing** | ⚠️ UNVERIFIED. Play listing and changelog snippets mention nothing; 2024 Reddit posts show a **Google Fit** link that some users could not authorize ([r/SmartRings](https://www.reddit.com/r/SmartRings/comments/1d085el/qring_app_colmi_r02_google_fit_now_possible/), [AppBrain](https://www.appbrain.com/app/qring/com.app.cq.ring)). Google Fit is not a usable target. | ❌ NOT FOUND | — |
| **Da Rings** | ❌ NOT FOUND on Google Play listing; ✅ Apple Health sync is listed for iOS | ❌ NOT FOUND | [Play](https://play.google.com/store/apps/details?hl=en_US&id=com.moyoung.ring), [App Store](https://apps.apple.com/us/app/da-rings/id6443980625) |
| **HALO Device** (Brazil; different product) | ✅ yes, record types unpublished | ⚠️ via HC only | [Play](https://play.google.com/store/apps/details?id=com.halodevices.app) |

General fact (✅): Samsung Health ↔ Health Connect is two-way ([Samsung](https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect)), so *if* an app writes to Health Connect, Samsung Health can see it — but none of the three apps above is confirmed to write.

**Third-party route that does write to Health Connect:** Gadgetbridge (for supported rings only; ✅ [HC docs](https://gadgetbridge.org/basics/integrations/health-connect/)). A Gadgetbridge pull request for MoYoung "Da Ring" (VRing R26) claims "Health Connect export for all metrics except stress" but is **still an open, unmerged PR** ([#6366](https://codeberg.org/Freeyourgadget/Gadgetbridge/pulls/6366), [#6136](https://codeberg.org/Freeyourgadget/Gadgetbridge/pulls/6136); ⚠️ status as read on 2026-12-14).

---

## 5. Gadgetbridge support (question 3)

### 5.1 Supported hardware (✅ [Gadgetbridge Yawell/Colmi](https://gadgetbridge.org/gadgets/rings/yawell/))

Colmi **R02, R03, R06, R07, R09, R10, R12**, Yawell **R05**, and "Yawell AI Health WatchPad". Support applies to rings that work with the QRing app; Gadgetbridge notes that some rings with the same name but different hardware/app are **not** supported.

### 5.2 Metrics Gadgetbridge actually reads on that family (✅ same page)

Battery; steps; heart rate; **sleep (deep/light/REM/awake)**; **SpO2**; **stress level**; **HRV (needs recent firmware)**; **temperature (R05 and R09 only)**; HR-measurement interval; manual one-off HR; find device. **No EDA** is listed. ✅ Health Connect export types: steps, distance, calories, HR, SpO2, HRV, body/skin temperature, resting HR, sleep sessions and more ([docs](https://gadgetbridge.org/basics/integrations/health-connect/)).

### 5.3 How the ring is recognized, and "can an unknown HALO name be force-paired?"

* ✅ Gadgetbridge matches **Colmi rings by advertised name** ("R02_xxxx" style) in its coordinator classes (e.g. `ColmiR02Coordinator`, `ColmiR03Coordinator`… listed in [pipeline file list](https://ci.codeberg.org/repos/632/pipeline/6017/changed-files)). ⚠️ The exact name patterns were not read from source (the source pages could not be fetched).
* ✅ **Recognition is fragile even for real Colmi rings:** in Nov–Dec 2026 users report a current-firmware **Colmi R02 and an R09** advertising as "COLMI R02_4E00" with service `0xFEE7` and manufacturer data `0x1234`, shown as **"Unsupported"** in Gadgetbridge 2026.11.1; one tried firmware 3.00.03 and still failed ([issue #7440](https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/7440)). So even a QRing-family Halo unit **might not pair** today.
* ✅ **"Add test device"** exists: on an unsupported scan result you can long-press and add it as the most similar supported device. The docs say not to do this unless advised and it does not bond at Bluetooth level ([pairing docs](https://gadgetbridge.org/basics/pairing/)). ✅ An older request shows the risk: a ring that "connects as Colmi" at BLE level did **not** measure because it used a completely different protocol ([issue #4503](https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/4503)). **For a LuckRing (K6) ring, force-pairing as a Colmi device would be expected to fail** (⚠️ ASSUMPTION based on protocol difference).
* ⚠️ A device-request/PR to add LuckRing/Coolwear to Gadgetbridge: none found. Adding it would need new Java driver code (the K6 spec exists only in PulseLoop's repo, see 6.3).

---

## 6. Bluetooth protocols and Web Bluetooth feasibility (question 4)

### 6.1 Colmi/Yawell (QRing) protocol (✅ community-documented)

| Item | Detail | Source |
|---|---|---|
| Command service | Nordic-UART style `6E40FFF0-B5A3-F393-E0A9-E50E24DCCA9E`; write `6E400002`, notify `6E400003`; fixed **16-byte** packets, last byte = sum of first 15 bytes & 0xFF; no pairing keys | [colmi_r02_client](https://github.com/tahnok/colmi_r02_client/), [openring](https://raw.githubusercontent.com/robinojw/openring/main/README.md) |
| Heart-rate log | cmd **21** (288 × 5-min slots/day); settings cmd **22** | openring |
| Steps/activity | cmd **67** | openring |
| Real-time HR / SpO2 | start **105**, stop **106**, keep-alive **30**; reading kinds include HR, SpO2, HRV(10), temperature(5) in some docs | [real_time module](https://tahnok.github.io/colmi_r02_client/colmi_r02_client/real_time.html), [Colmi command notes](https://colmi.puxtril.com/commands/) |
| **HRV log** | cmd **57**; ⚠️ openring: "firmware HRV **proxy** — a relative trend per slot, **not clinical RMSSD or R-R intervals**" (experimental) | openring |
| **Sleep** and **SpO2 history** | second "Big Data" service `DE5BF728-D711-4E47-AF26-65E3012A5DC7`; request opcode `0xBC`; sleep dataId `0x27`, SpO2 dataId `0x2A`; multi-fragment reassembly (experimental decoders) | openring |
| Temperature | ✅ Colmi docs show a "supportsTemperature" capability flag and temperature reading kind; ✅ Gadgetbridge says R05/R09 only; ⚠️ command-level detail not read | [Colmi notes](https://colmi.puxtril.com/commands/) |
| Stress | ✅ Gadgetbridge reads it; ⚠️ not in tahnok's client | Gadgetbridge |
| EDA | ❌ not mentioned anywhere | — |

Note: the tahnok README status list on its docs site shows SpO2 logs / sleep / stress as items, but the checkbox state did not render in what was fetched; the GitHub README fetched earlier showed them unchecked. ⚠️ Treat as "partially/experimentally decoded" and rely on openring/Gadgetbridge for sleep and SpO2.

### 6.2 MoYoung "Da Rings" (CRP) protocol (✅ from an open Gadgetbridge PR)

Service `FDDA` (write `FDD2`, notify `FDD3`, live steps `FDD1`), frame `FD DA 10 <len> <cmd> <sub> <payload>` little-endian, no CRC. Reports: spot HR/SpO2/HRV/stress/skin temperature/BP, 5-minute timelines, per-day sleep stages, 30-min step histogram ([PR #6366](https://codeberg.org/Freeyourgadget/Gadgetbridge/pulls/6366)). Companion docs: PulseLoop labels its Da Rings driver "Limited" ([README](https://raw.githubusercontent.com/saksham2001/PulseLoopiOS/main/README.md)).

### 6.3 Coolwear/Kewo "K6" protocol — **the most likely one for Halo Ring 4** (✅ community, single source)

Source: PulseLoop's TK18/LuckRing page, reverse-engineered from the decompiled vendor Android app ([docs](https://raw.githubusercontent.com/saksham2001/PulseLoopiOS/main/docs/hardware/luckring.md), [PR #90](https://github.com/saksham2001/PulseLoopiOS/pull/90)). Tested by its author on **one** TK18 unit.

| Item | Detail |
|---|---|
| Identification | Advertised name `TK18` (that unit); **manufacturer company ID `0xFF64`**; service `0000f618-0000-1000-8000-00805f9b34fb` |
| Channels | write `0000b002-…` (**write-without-response only**), notify `0000b001-…`; fixed **20-byte** frames, little-endian, CRC disabled; cleartext; binding is a plaintext TLV bundle; standard Heart Rate Service `0x180D` present but ignored |
| Secondary service | `FF12` believed OTA — do not touch |
| Important behavior | Firmware default has **auto-monitoring OFF**: the app must push the HR/SpO2 interval config (opcode **128**) or the ring never logs on its own; there is a destructive "clear history" opcode **207** — never send it |
| Sleep | light / deep / awake (+ "movement"); **no REM** |
| Metrics ✅ (tested) | HR (spot/live/history), **SpO2**, **HRV (ms)**, steps/distance, sleep, battery |
| Metrics 🧪 (unconfirmed) | **skin temperature** (value/10 °C), blood-pressure trend, stress |
| Not available | REM, real blood sugar, **menstrual cycle** (vendor app's cycle feature is user-entered calendar data, not a sensor), continuous streaming while disconnected |
| Data flow | Ring **logs on its own and history is read when connected** — no always-on connection needed |

This is the first public spec of this family per its authors; ⚠️ one tester, one unit; Halo Ring 4 may differ.

### 6.4 Web Bluetooth from Chrome on Android — is it feasible?

* ✅ Chrome for Android ships GATT communication without a flag; HTTPS and a **user gesture** are required; the chooser can filter by service, **name/prefix, or manufacturer data (Chrome 92+)**; `acceptAllDevices` is allowed; services not in the filter must be listed in `optionalServices` ([Chrome docs](https://developer.chrome.com/docs/capabilities/bluetooth), [implementation status](https://github.com/WebBluetoothCG/web-bluetooth/blob/main/implementation-status.md)). So a filter on company ID `0xFF64` (K6) or name prefix is technically expressible. ⚠️ Whether Android hides the ring's manufacturer data from Chrome's filter was not tested.
* ✅ The Web Bluetooth GATT blocklist (HID, DFU-style and a few others) **does not contain** `6E40FFF0`, `DE5BF728`, `F618` or `FDDA` ([blocklist](https://github.com/WebBluetoothCG/registries/blob/master/gatt_blocklist.txt)) — so these services are not blocked. The list covers HID, Nordic DFU (00001530-…) and a few other services. Note the K6 secondary OTA service `FF12` is not blocked, so code must never touch it.
* ✅ **Limits:** page must be open and user taps to connect (no background sync); connection state is lost on tab close; ✅ Chrome notes `disconnect()` does not stop other apps talking to the device. ⚠️ ASSUMPTIONS (untested): the ring accepts only one active connection, so the vendor app must be closed/disconnected; Android may need Nearby-devices/location permission for scanning; write-without-response is exposed by the API but not tested with K6; long history reads over 20-byte frames need careful flow control; some Android BLE stacks flake on repeated reads.
* ✅ Because the K6 ring **stores history and is read on connect**, a manual "Sync ring now" button is a natural fit; a *fully automatic background* sync is **not** possible from a web page.
* ❌ No existing Web Bluetooth client for Colmi, MoYoung or K6 was found. The closest TypeScript code is **openring** for Colmi (Node/React Native; Big Data decoders are pure functions) — ✅ reusable *as reference* for packet framing and decoders ([openring](https://raw.githubusercontent.com/robinojw/openring/main/README.md)); the K6 driver exists only as Swift in PulseLoop.
* ⚠️ Pairing/binding for K6 uses a plaintext TLV bundle; a first bind may be easier through the vendor app (then close it). If the owner binds with LuckRing first, Bloom may need to read without re-binding — untested.

---

## 7. Data export in these apps (question 5)

| App | Export found? | Notes |
|---|---|---|
| LuckRing | ❌ NOT FOUND (no CSV/JSON export in Play listing, privacy policy or reviews; one review says screenshots were the only way to share history) | [Play](https://play.google.com/store/apps/details?hl=en&id=com.kewo.coolring), [policy](https://luckring.coolwear.fit/app/LuckRing/privacyPolicy-en.html) |
| QRing | ❌ NOT FOUND ([Reddit asks if data can be extracted](https://www.reddit.com/r/SmartRings/comments/1iyik59/qring_for_android/); an old APK reportedly supported something, unverified) | |
| Da Rings | ❌ NOT FOUND | |
| Third-party readers | ✅ Gadgetbridge (Colmi family): ZIP/DB auto-export; ✅ Ringlo (paid: 14 days free then $3.99/month or $29.99/year) reads Colmi/QRing, MoYoung/Da Rings and some others, and for **"TK16 and TK18 rings … sleep only so far"** ([ringloapp.com](https://ringloapp.com/)); it is a subscription, so out of scope for the owner's free/local goal. ✅ PulseLoop reads LuckRing/TK18 but is **iOS-only**. ⚠️ Android equivalent not found. | |

---

## 8. What to check the day the ring arrives (no seller contact)

1. **Photograph the box, the insert card and the ring (no personal info: crop out name/address).** Note any brand/model text and the **QR code's destination app name** (scan with the phone camera and read the app name before installing). Which app is named is the single most useful fact.
2. **Shape:** flat outer surface = Halo Ring 4, concave = Halo Ring 3 ([vendor page](https://tryhaloring.com/pages/halo-ring-4-vs-halo-ring-3-updated)).
3. **Install only the app the box names** (LuckRing / QRing / Da Rings). Do not bind the ring to several apps; Reddit reports mismatches and failed binds.
4. **In the app, record:** app name + version, ring name shown at pairing (e.g. `TK18`, `R02_xxxx`, `SMART_RING`), and whether the app shows **temperature**, **HRV**, **SpO2**, sleep stages, and any "export", "Health Connect", "Google Fit" or "Samsung Health" setting. Write down "none" explicitly.
5. **Health Connect check:** Settings → Health Connect → App permissions → is the ring app listed? Which data types? (Also Settings → Connected apps in Samsung Health.)
6. **BLE identity check (free, no code):** install a BLE scanner (e.g. nRF Connect) with the vendor app **closed** and the ring off its charger and worn or awake (rings often stop advertising while charging or asleep; ⚠️ untested); record advertised **name**, **service UUIDs**, and **manufacturer company ID**. Match against section 6: `6E40FFF0` / name `R0x_` = Colmi/QRing; `F618` + company ID `0xFF64` = Coolwear K6/LuckRing; `FDDA` = MoYoung/Da Rings. Do **not** write to any characteristic during this step. Redact the MAC address before sharing the notes.
7. **Gadgetbridge test (only if step 6 shows `6E40FFF0`/Colmi name):** open Gadgetbridge, Settings → show unsupported devices; see if it identifies the ring. If it says "Unsupported", stop — do not add it as a test device unless you have been advised (issue #7440 shows this is a known state).
8. **Test the 30-night return window** by wearing it for 3–5 nights and comparing the sleep/HR it shows. Keep the order email and delivery proof. Pay by credit card or a method with chargeback rights if she hasn't already bought it. (Section 1, item 6.)
9. **Share back (without health data):** the app name/version, BLE name/service UUIDs, and the list of metrics the app displays, so the integration plan can be set.

---

## 9. Does the recommended path change? Yes.

| Plan item in HALO-INTEGRATION.md | Before | Now |
|---|---|---|
| Phase 2: "vendor app → Health Connect, or Gadgetbridge" for ring B | primary route | **Low probability for this ring.** LuckRing has no Health Connect; Gadgetbridge has no K6 driver and even real Colmi rings are failing to be recognized right now (#7440). Keep only as a *test* if step 6 shows a Colmi-family ring. |
| Bloom Bridge companion | reads Health Connect | **Reframe as "Ring Reader"**: either (a) skip it and use the Web Bluetooth path below, or (b) later, a small Android app that talks K6/QRing directly and *writes* to Health Connect and/or Bloom's import file. Medium–High effort; only worth it if Web Bluetooth proves unreliable. |
| Web Bluetooth | experimental | **Promoted to the primary automatic-ish route for this ring family**, as a manual "Sync ring" button (history is on the ring). Requires a successful BLE identity check first. |
| Manual import / Share Target / data model | Phase 1 | **Unchanged and still first.** Add a manual-entry fallback. |
| Metrics expectations | sleep/HR/HRV/SpO2/skin temp | **Revised:** expect HR, SpO2, steps, sleep (no REM) with good confidence; HRV is a **firmware proxy** (not RMSSD) on Colmi and "ms" on K6 (⚠️ definition unverified); **skin temperature and EDA are unconfirmed on this ring**. Do not build features that depend on temperature for cycle analysis yet. |
| Colmi as hardware fallback | "technical reference only" | **Unchanged** — the owner is buying Halo regardless. |

**Practical recommendation:** (1) do not wait for the ring to ship Phase 1 Bloom work; (2) on arrival run section 8; (3) if the ring is K6/LuckRing, prototype a Web Bluetooth read of battery + history HR/SpO2/steps/sleep in a throw-away test page (never committed with real data), using PulseLoop's frames as the spec; (4) if it is Colmi/QRing, try Gadgetbridge once, otherwise use openring-style framing; (5) keep manual entry for anything the ring does not deliver.

---

## 10. Proposed edits to HALO-INTEGRATION.md

1. **Summary item 3 and 5**: replace "Gadgetbridge … likely compatible" with "most probable companion app is LuckRing (Coolwear, K6 protocol, not Colmi); Gadgetbridge unlikely; Health Connect unlikely".
2. **Section 2 candidate table (B):** add the three app/OEM families, mark "Halo Ring 4 → LuckRing per owner reports", add Coolwear FCC ID 2BKWA-L01 and the TK18 spec; note ⚠️ Halo→TK18 link unproven.
3. **Section 2.3 / "Owner's device" checklist:** replace with section 8 above (QR-code app name first, BLE scanner identity check).
4. **Section 4 capability matrix:** add columns/rows for LuckRing and Da Rings (Health Connect ❌, export ❌, BLE K6/CRP community-documented); mark the Colmi family row "does not apply to Halo Ring 4 unless the BLE check shows `6E40FFF0`".
5. **Section 4.4 Bluetooth details:** add K6 (`F618`, company ID `0xFF64`, 20-byte frames, write-without-response, auto-monitoring default off, opcode 207 warning) and the CRP (`FDDA`) summaries; note HRV on Colmi is a proxy.
6. **Per-metric table:** temperature = ⚠️ 🧪 unconfirmed on Halo Ring 4; EDA = ❌ not found; sleep REM = ❌ on K6; HRV = ms (K6) / proxy (Colmi).
7. **Section 6 architecture:** promote Web Bluetooth "Sync ring" to primary for this ring; demote the HC-reading Bridge to "if a Health Connect source appears"; add "Ring Reader" option (b) above.
8. **Section 3 (developer docs):** add that LuckRing/QRing/Da Rings have no public API/SDK docs (✅ vendor SDK is closed; only community reverse engineering).
9. **Section 8 (privacy):** add LuckRing's data safety (data not encrypted, shared device IDs, account data collected) and recommend running the ring app **offline/without registration** where possible (⚠️ app behavior untested), and noting that vendor app data may be unrecoverable ("Data can't be deleted").
10. **Add a "purchase risk" note** (neutral): public reports of delivery/refund problems; use a chargeback-capable payment; keep delivery proof. Do not instruct the owner to contact the seller.
11. **Open questions:** drop "which app" questions answered here; add "what does the box QR code say?", "BLE name/UUIDs from a scanner", "does the ring show temperature in the app?".
12. **Source list:** add the sources in section 11.

---

## 11. Sources (this update)

* Halo / reseller: https://tryhaloring.com/products/halo-ring · https://tryhaloring.com/pages/halo-app · https://tryhaloring.com/pages/halo-ring-4-vs-halo-ring-3-updated · https://haloring.world/products/halo-ring-3
* Reddit (user reports; Reddit pages fetched as summaries): https://www.reddit.com/r/HaloRing/comments/1wuc94x/tracking_bbt/ · https://www.reddit.com/r/HaloRing/comments/1txvmth/which_app_do_you_use/ · https://www.reddit.com/r/SmartRings/comments/1r1l6kl/halo_ring_scam/ · https://www.reddit.com/r/SmartRings/comments/1qj7sdj/warning_hal%C5%8D_ring_tryhaloring_is_a_scam_shell/ (scam-warning thread; text read) · https://www.reddit.com/r/HaloRing/comments/1x1xr9z/halo_ring_4_review/ (positive review; says the insert guided app download and pairing)
* Independent review: https://wearablexp.com/smart-rings/halo-ring-scam/ (secondary source; cites Trustpilot/BBB/TikTok complaints and a reported 20% restocking fee; ⚠️ not independently checked; BBB page could not be fetched)
* LuckRing / Coolwear: https://play.google.com/store/apps/details?hl=en&id=com.kewo.coolring · https://play.google.com/store/apps/details?hl=de&id=com.kewo.coolring · https://luckring.coolwear.fit/app/LuckRing/privacyPolicy-en.html · https://fccid.io/2BKWA-L01 · https://fccid.io/2BKWA · https://xing-fei.com/product/smart-ring-tk18/ · https://raw.githubusercontent.com/saksham2001/PulseLoopiOS/main/docs/hardware/luckring.md · https://github.com/saksham2001/PulseLoopiOS/pull/90 · https://github.com/saksham2001/PulseLoopiOS/releases/tag/v2.4.0-beta.1 · https://raw.githubusercontent.com/saksham2001/PulseLoopiOS/main/README.md
* QRing / Colmi / Yawell: https://play.google.com/store/apps/details?id=com.app.cq.ring · https://www.appbrain.com/app/qring/com.app.cq.ring · https://fccid.io/2AOM3-R02 · https://github.com/tahnok/colmi_r02_client/ · https://tahnok.github.io/colmi_r02_client/colmi_r02_client/real_time.html · https://raw.githubusercontent.com/robinojw/openring/main/README.md · https://colmi.puxtril.com/commands/ · https://blog.smittytone.net/2025/04/09/hoard-of-the-rings-colmi/
* Da Rings / MoYoung: https://play.google.com/store/apps/details?hl=en_US&id=com.moyoung.ring · https://apps.apple.com/us/app/da-rings/id6443980625 · https://codeberg.org/Freeyourgadget/Gadgetbridge/pulls/6366 · https://codeberg.org/Freeyourgadget/Gadgetbridge/pulls/6136
* Gadgetbridge: https://gadgetbridge.org/gadgets/rings/ · https://gadgetbridge.org/gadgets/rings/yawell/ · https://gadgetbridge.org/basics/integrations/health-connect/ · https://gadgetbridge.org/basics/pairing/ · https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/7440 · https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/4503
* Third-party apps: https://ringloapp.com/ · SRing: https://play.google.com/store/apps/details?hl=en_US&id=com.tenqus.sring
* Web Bluetooth: https://developer.chrome.com/docs/capabilities/bluetooth · https://github.com/WebBluetoothCG/web-bluetooth/blob/main/implementation-status.md · https://github.com/WebBluetoothCG/registries/blob/master/gatt_blocklist.txt
* Samsung / Health Connect: https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect

_No personal data, credentials, MAC addresses or tracking history are included in this document. Do not paste scanner output containing the owner's device MAC address into the repo._
