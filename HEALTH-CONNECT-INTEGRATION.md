# Health Connect integration for Bloom

_Research note, 2026-12-14. Documentation only. No app or Android project is created here. Third-party claims are tagged. This file has no personal health data._

Bloom's web app cannot read Health Connect. The plan is one small Android app, **Bloom Bridge**, that reads standard Health Connect records from whatever app wrote them and hands Bloom an encrypted daily summary. The planned Halo Ring 4 is one possible writer. Oura, Samsung Health (including a Galaxy Ring that syncs into Samsung Health), Google Health / Fitbit, Garmin Connect, and Gadgetbridge are the same kind of writer. The bridge does not talk to those vendors' clouds.

Ring-specific research stays in [HALO-INTEGRATION.md](HALO-INTEGRATION.md). The file format it defines (section 7) is the file this bridge produces. Task order is in [DEVELOPMENT-ROADMAP.md](DEVELOPMENT-ROADMAP.md).

**Legend**

| Tag | Meaning |
|---|---|
| ✅ CONFIRMED | Read on the cited page while writing this note. |
| ⚠️ ASSUMPTION | Inference, a conflict between two pages, or something that has to be checked on a phone. |

---

## 1. Why the PWA cannot read Health Connect itself

✅ Health Connect is an on-device store with Android client APIs for foreground reads, background reads, and history reads. The guides describe `HealthConnectClient` in an Android app, not a browser endpoint ([Read raw data](https://developer.android.com/health-and-fitness/health-connect/read-data), [Read aggregated data](https://developer.android.com/health-and-fitness/health-connect/aggregate-data)).

✅ A web page on GitHub Pages, or any other origin, has no API in those guides. The bridge is a separate installed app. Hand-off into Bloom is a file, described in section 6.

---

## 2. Records the bridge should read

Bloom stores **one summary per civil date**, not the raw series. Prefer `aggregate` where the table below lists a metric. Use `readRecords` when the aggregate table has no metric for that type, or when the summary needs stages or a source package.

✅ The aggregate table dated 2026-12-09 lists metrics for steps, heart rate, resting heart rate, sleep duration, and skin-temperature **deltas**. It does **not** list heart-rate variability or oxygen saturation ([aggregate data](https://developer.android.com/health-and-fitness/health-connect/aggregate-data)). Those two still have read permissions (section 3), so they are read with `readRecords`.

✅ Skin temperature in Health Connect is a baseline plus a list of deltas, not a basal body temperature ([Measure skin temperature](https://developer.android.com/health-and-fitness/health-connect/features/skin-temperature)). Keep it off Bloom's manual °F `temp` field.

✅ There is no readiness, recovery, stress, or "body battery" row in that aggregate table, and the user-facing category list (activity, body measurement, cycle tracking, nutrition, sleep, vitals) does not name those scores ([Android Health Connect help](https://support.google.com/android/answer/13770320?hl=en)). Vendor scores stay inside the vendor app. If a score is shown in Bloom, Bloom computes it and labels it as an estimate ([HALO-INTEGRATION.md](HALO-INTEGRATION.md) section 7.4).

| Bloom field | Health Connect record | Read it with | Permission (✅ [HealthPermissions](https://developer.android.com/reference/android/health/connect/HealthPermissions)) |
|---|---|---|---|
| Sleep duration and stages | `SleepSessionRecord` | `readRecords` for stages. ✅ Aggregate only offers `SLEEP_DURATION_TOTAL`, not stages. | `android.permission.health.READ_SLEEP` |
| Heart rate min / max / avg | `HeartRateRecord` | Aggregate `BPM_MIN`, `BPM_MAX`, `BPM_AVG`, **with a `dataOriginFilter`** (section 4) | `android.permission.health.READ_HEART_RATE` |
| Resting heart rate | `RestingHeartRateRecord` | Aggregate `BPM_AVG` / `BPM_MIN` / `BPM_MAX`, again with an origin filter | `android.permission.health.READ_RESTING_HEART_RATE` |
| HRV | ✅ Permission exists. Record name `HeartRateVariabilityRmssdRecord` is the type cited from the [data types](https://developer.android.com/health-and-fitness/health-connect/data-types) page in the Halo note. This pass confirmed the permission constant, not a second copy of that row. | `readRecords`, then a daily mean. No aggregate metric in the 2026-12-09 table. | `android.permission.health.READ_HEART_RATE_VARIABILITY` |
| SpO2 | ✅ Permission exists (`READ_OXYGEN_SATURATION`). Class name `OxygenSaturationRecord` is the type already cited in the Halo note from the data types page. | `readRecords`. No aggregate metric in the 2026-12-09 table. | `android.permission.health.READ_OXYGEN_SATURATION` |
| Skin temperature | `SkinTemperatureRecord` | Deltas via aggregate `TEMPERATURE_DELTA_AVG` / `MAX` / `MIN`, or `readRecords` if the baseline is needed. ✅ Availability is a feature flag, `FEATURE_SKIN_TEMPERATURE` ([record reference](https://developer.android.com/reference/androidx/health/connect/client/records/SkinTemperatureRecord)). | `android.permission.health.READ_SKIN_TEMPERATURE` |
| Steps | `StepsRecord` | Aggregate `COUNT_TOTAL` | `android.permission.health.READ_STEPS` |
| Distance | `DistanceRecord` | Aggregate `DISTANCE_TOTAL` | `android.permission.health.READ_DISTANCE` |
| Active calories | `ActiveCaloriesBurnedRecord` | Aggregate `ACTIVE_CALORIES_TOTAL` | `android.permission.health.READ_ACTIVE_CALORIES_BURNED` |

Do **not** request cycle-tracking reads (`Menstruation`, flow, ovulation tests, sexual activity) or medical-record reads. ✅ Google Health's Health Connect help lists those as their own categories, including pregnancy, labs, and medications ([Google Health help](https://support.google.com/googlehealth/answer/14506680?hl=en)). Bloom already stores cycles in `data.logs`. Importing another app's period log would mix two sources. Skin temperature is requested as the vitals/skin type above, not as a cycle-tracking permission.

✅ Each type permission has to be declared in the manifest before the runtime request. Background and history are extra permissions, not implied by the type permissions ([data types](https://developer.android.com/health-and-fitness/health-connect/data-types)).

---

## 3. Background reads, history, and scheduling

### 30-day default

✅ By default an app can read Health Connect for up to 30 days before the first time any Health Connect permission was granted. Without `PERMISSION_READ_HEALTH_DATA_HISTORY`, a read of a single record older than that returns an error, and other reads omit those points. The feature has to be checked with `HealthConnectFeatures.FEATURE_READ_HEALTH_DATA_HISTORY` ([HealthPermission](https://developer.android.com/reference/kotlin/androidx/health/connect/client/permission/HealthPermission), [aggregate guide](https://developer.android.com/health-and-fitness/health-connect/aggregate-data)).

✅ On Android 14 and later, an app can read its **own** previously written data without that history limit. Another app's data is still under the 30-day rule. On Android 13 and earlier, the 30-day rule applies to any data. Reading history still requires the history permission to go past the default window ([Read raw data](https://developer.android.com/health-and-fitness/health-connect/read-data)).

✅ Uninstalling the bridge clears its permissions. After reinstall, the 30-day window starts again from the new grant ([aggregate guide](https://developer.android.com/health-and-fitness/health-connect/aggregate-data)).

The bridge should request history only if the owner wants more than that window (open question in the roadmap). It should still function when the user denies it.

### Background permission

✅ Declare `android.permission.health.READ_HEALTH_DATA_IN_BACKGROUND`. Check `FEATURE_READ_HEALTH_DATA_IN_BACKGROUND` before scheduling. A background read without the permission can fail. If the user grants only some type permissions, the job still runs with what was granted ([Read raw data](https://developer.android.com/health-and-fitness/health-connect/read-data)).

### WorkManager

✅ The Android sample uses `PeriodicWorkRequest` and `enqueueUniquePeriodicWork` ([Read raw data](https://developer.android.com/health-and-fitness/health-connect/read-data)). ✅ Periodic work's minimum interval is 15 minutes. The first run starts immediately unless constraints defer it. Later runs are inexact because of Doze and other battery limits. It is the wrong tool for an exact clock time ([PeriodicWorkRequest](https://developer.android.com/reference/androidx/work/PeriodicWorkRequest)).

⚠️ A once-or-twice-daily period is the right shape for Bloom (daily summaries, not live HR). That is a design choice. The 15-minute floor is the confirmed API limit, not a reason to poll every 15 minutes.

### Rate limits

✅ Health Connect applies periodic and daily quotas on reads and on changelog calls. The published page says the numbers vary by operation and are stricter in the background. It does not publish the numeric quotas. It recommends changelog sync instead of re-reading everything, and `aggregate` instead of large raw reads ([Plan to avoid rate limiting](https://developer.android.com/health-and-fitness/health-connect/rate-limiting), [Read raw data](https://developer.android.com/health-and-fitness/health-connect/read-data)).

✅ `readRecords` pages default to 1000 records. Keep paging until `pageToken` is null or empty. Some builds return `""` instead of null when paging is done ([Read raw data](https://developer.android.com/health-and-fitness/health-connect/read-data)).

The bridge should keep a changelog token, re-read a bounded window if the token expires, and aggregate steps and resting heart rate instead of pulling every sample into the file. Raw series stay on the phone.

### Where Health Connect lives

✅ The read guide distinguishes Android 14 and later from Android 13 and earlier for history rules ([Read raw data](https://developer.android.com/health-and-fitness/health-connect/read-data)). ✅ Garmin's Health Connect help says Garmin's sharing feature itself is only offered on Android 14 and above ([Garmin](https://support.garmin.com/en-US/?faq=JToBEy0jfe6pIygark2Ui5)). ⚠️ The Halo note's statement that Android 13 and earlier use a separate Play Store Health Connect app is from Gadgetbridge's docs, not re-fetched for this file. Check the phone: Settings → Health Connect, or a Play Store app, before debugging a missing provider.

---

## 4. Data origin and duplicates

### What "source" means

✅ After a record is inserted, `Metadata.dataOrigin` is the application that wrote it. A value set by the writer before insert is ignored. Health Connect fills the origin ([Metadata](https://developer.android.com/reference/androidx/health/connect/client/records/metadata/Metadata)).

So the origin is a **package name**, not "Halo Ring 4" or "Galaxy Watch". A Galaxy Ring that syncs through Samsung Health shows up as Samsung Health. ⚠️ Exact package names (`com.sec.android.app.shealth`, Gadgetbridge's application id, and whichever of qRing / Luck Ring / Smart Ring is installed) were not read off a device for this note. The bridge should store the package string it actually receives, not a hardcoded table.

✅ `clientRecordId` dedupes **inside one writing app**: one row per id per type, and a higher `clientRecordVersion` wins ([Metadata](https://developer.android.com/reference/androidx/health/connect/client/records/metadata/Metadata), [Synchronize data](https://developer.android.com/health-and-fitness/health-connect/sync-data)). It does not dedupe the same heart rate written by two different apps. The bridge is read-only, so it does not mint client ids. It only sees ids the writer chose.

### What Health Connect already dedupes

✅ For **activity and sleep**, `aggregate` keeps the user's highest-priority app when two apps wrote the same kind of data for the same time. The user sets that order. Only those categories are deduped. For every other type, aggregate **adds the sources together** ([Read aggregated data](https://developer.android.com/health-and-fitness/health-connect/aggregate-data)).

That is why heart rate, resting heart rate, and skin-temperature deltas must be aggregated with `dataOriginFilter` (the guide shows this filter on an aggregate request). An unfiltered BPM average would mix two watches.

✅ Steps recorded by Health Connect itself (not by a third-party app) are, from the June 2026 update, attributed to a synthetic package name. Older built-in steps used the package name `android` ([Track steps](https://developer.android.com/health-and-fitness/health-connect/features/steps)). The bridge should treat that synthetic origin as its own source, not drop it as unknown. ⚠️ Copy the exact synthetic package from a record on the device. This note confirms the mechanism and the old `android` name, not the new package string.

### Bloom's rule

Store on each day, per metric, the package that won. Do not average heart rates across packages. Do not sum steps in Bloom if Health Connect already aggregated them.

Default winner, until the owner picks one in the bridge:

1. If the owner has set a preferred package, use it.
2. Else for steps, distance, and sleep duration, use the priority-aware aggregate (no origin filter) so the user's Health Connect order applies.
3. Else for vitals, use the origin with the most samples that day and keep the other origins out of the summary. Keep the losing package names in a short `alsoSeen` list so a bad choice is visible. Do not put both into `hr.avgBpm`.

Re-importing the same day from the same path replaces that day's metrics (the Halo schema is already idempotent per date). A different path on a later import replaces the day only when the owner confirms, or when the new path is the preferred package. ⚠️ That confirmation rule is a Bloom choice, not a Health Connect feature.

Changelog re-reads can duplicate if the app naively appends. ✅ Android's synchronize-data guide says to dedupe with identifiers when a token expires, and calls "read 30 days and allow duplicates" the worst option ([Synchronize data](https://developer.android.com/health-and-fitness/health-connect/sync-data)). The bridge should upsert the Bloom day. It should not append a second copy of the same night.

---

## 5. Which apps write which metrics

"Writes" means the vendor's own page says the data is sent **to** Health Connect. It does not mean every unit of hardware records it. Empty cells are "not on that page," which is not a proof that a future app version will never write them.

✅ Several vendors say the set can change with the app version (Samsung says this outright). Re-check on the phone after an update: Health Connect → App permissions → the app.

### Halo Ring 4 companion app (planned purchase, not yet owned)

⚠️ **UNVERIFIED.** The seller's page names qRing, Luck Ring, or Smart Ring. No public page reviewed for this note shows a Health Connect write list for those apps. The Halo research file already marks QRing → Health Connect as unverified. Do not fill this row by copying product A's HALO Device app. That is a different company. After delivery, the permission screen is the source. Gadgetbridge compatibility of this unit is also unverified ([HALO-INTEGRATION.md](HALO-INTEGRATION.md)).

### Gadgetbridge

✅ Gadgetbridge's Health Connect page says it can sync, when the gadget records them: steps, distance, active calories, heart rate, SpO2, blood glucose, blood pressure, HRV, body/skin temperature, respiratory rate, resting heart rate, sleep sessions, weight, VO2 max, hydration, exercise sessions, and (in the nightly) basal metabolic rate ([Gadgetbridge Health Connect](https://gadgetbridge.org/basics/integrations/health-connect/)).

⚠️ Whether a Halo Ring 4 is one of those gadgets is not on that page. Colmi R02/R03/R06/R07/R09/R10/R12 support is a protocol reference in the Halo note, not evidence this purchase will pair.

### Samsung Health and Galaxy Ring

✅ Samsung's developer article (18 Feb 2025) says Samsung Health syncs **both ways** with Health Connect, and lists: steps, blood glucose, blood oxygen, blood pressure, exercise session plus exercise calories, distance, heart rate, power, speed, and VO2 max, heart rate, nutrition, sleep session and stage, weight, body fat, basal metabolic rate, and height ([Samsung developer blog](https://developer.samsung.com/health/blog/en/accessing-samsung-health-data-through-health-connect)).

✅ The same page says exercise calories, distance, power, speed, and VO2 max match the **exercise** tracker, not the all-day activity tracker. All-day activity distance and calories are not in that sync. Continuous Galaxy Watch heart rate is not uploaded immediately. The watch syncs when it reconnects, and Samsung Health picks data up when its home screen is opened. The article says the synchronized set can change with the Samsung Health version.

✅ That table does **not** list HRV, resting heart rate, skin temperature, respiratory rate, or menstrual cycle. ⚠️ It is an assumption, not a retest in December 2026, that current Samsung Health still omits them. ⚠️ It is a further assumption that a Galaxy Ring's skin temperature and HRV, even if Samsung Health shows them, do not reach Health Connect while they are absent from that table. The article does not name the Galaxy Ring as a separate Health Connect writer. The path it documents is device → Samsung Health → Health Connect.

Because sync is two-way, Samsung Health can also **read** other apps. The bridge must not grant write permissions, so it does not become another source Samsung Health copies.

### Oura

✅ Oura's member-care article, updated 19 Aug 2026, says export to Health Connect is available for Gen2, and for Gen3 or later with an active membership, Android only. Exported: active calories, distance, exercise, steps, height, weight, sleep, heart rate, heart rate variability. The user turns types on under Settings → Data sharing → Health Connect ([Oura support](https://support.ouraring.com/hc/en-us/articles/10786105824531-Health-Connect-by-Android-Integration)).

That export list does **not** name SpO2, skin temperature, readiness, or a separate resting-heart-rate type.

⚠️ A 30 Sep 2025 Oura blog post describes the Android export as including total and active calories, and sleep that includes nighttime resting heart rate ([Oura blog](https://ouraring.com/blog/data-sharing-partner-integrations/)). The later support article does not list total calories or resting heart rate as their own exports. Treat the support article as the list to build against, and treat the blog's extra fields as a conflict to confirm on device.

### Garmin Connect

✅ Garmin's help says Connect **sends** data to Health Connect and does not read it. The feature is Android 14 and above, and sync runs after each successful device sync. Listed activity data: active and total calories, cycling cadence, distance, elevation gained, heart rate, speed, steps, swimming strokes. Listed wellness data: body fat, total calories, floors, heart rate, sleep stages, steps and step distance, weight ([Garmin support](https://support.garmin.com/en-US/?faq=JToBEy0jfe6pIygark2Ui5)).

That page does **not** list HRV, resting heart rate, SpO2, respiration, or skin temperature. ⚠️ Community write-ups say those stay in Garmin. They are not the source for this row. The Garmin page is.

### Google Health app (Fitbit accounts move here)

✅ Google's help page for the Google Health app lists what that app can **write** to Health Connect ([Google Health help](https://support.google.com/googlehealth/answer/14506680?hl=en)):

| Category | Writes |
|---|---|
| Fitness | Steps, speed, step cadence, VO2 max, floors, distance, elevation gained, exercise, exercise route, total calories burned |
| Temperature | Body temperature |
| Sleep | Sleep session, sleep stages |
| Vitals | Skin temperature, blood glucose, heart rate, heart rate variability, respiratory rate, resting heart rate |
| Body | Weight, body fat percentage |
| Nutrition | Hydration, nutrition |
| Cycle | Periods, flow, intermenstrual bleeding |
| Medical records | Allergies, conditions, labs, medications, and the other medical types on that page |

✅ The **write** column on that page does **not** include oxygen saturation. The **read** column does. The write column also omits active calories (it writes total calories). ⚠️ A third-party tracker has reported seeing Fitbit SpO2 arrive through Health Connect anyway. That report is not used here as a confirmed write. Confirm on the phone's permission screen.

The bridge does not request the cycle or medical types, even though Google Health can write them.

⚠️ Google's page describes the Google Health app. It says Fitbit accounts move to a Google account. It does not promise that every older Fitbit Android build writes this same set. If the phone still has a separate Fitbit app, read that app's Health Connect permission screen. Package name ⚠️ unverified here.

---

## 6. Hand-off into the web app

Only Bloom, unlocked, can write the encrypted store. The bridge cannot see `localStorage`.

Design, matching [HALO-INTEGRATION.md](HALO-INTEGRATION.md) section 6.3:

1. Bloom generates a random 256-bit sync key with `crypto.getRandomValues`, stores it inside the encrypted Bloom state, and shows it once for the owner to paste or scan into the bridge.
2. The bridge builds the section 7 daily JSON, encrypts it with AES-GCM, and writes `bloom-wearable-YYYY-MM-DD.bloomsync` as `{v, iv, cipher}`. Plaintext health JSON is not written to Downloads.
3. The owner imports that file with the file picker (and later, Web Share Target). Bloom decrypts with the sync key, validates, and upserts `localStorage['bloom-wearable-v1']`.
4. The bridge's manifest has no `INTERNET` permission, so a network upload is a visible Play/sideload fact, not a policy hope.
5. The bridge requests only the read permissions in section 2, plus background and, if the owner asks, history. No write permissions. No cycle permissions. No medical permissions.

⚠️ A `localhost` HTTP fetch from the PWA to the bridge is not the v1 path. Local-network prompts for an HTTPS page were not tested.

The second storage key, the salt shared with `bloom-v1`, and the chunked base64 fix are Bloom-side work. They are specified in the Halo note and tracked as audit items M1 and the PIN rules in [CODE-AUDIT.md](CODE-AUDIT.md).

---

## 7. Samsung-specific cautions for the bridge

- ✅ Two-way sync means Samsung Health may import other apps' data into itself and then write them back out under Samsung Health's origin. Filtering on origin is what keeps a Galaxy Watch and a ring from being averaged together (section 4). Source: the Samsung article in section 5.
- ✅ All-day steps are in the sync table. All-day distance and all-day calories are not. An empty distance from a Galaxy watch, while steps exist, matches that article. It is not a bridge bug.
- ✅ Sleep stages are in the table (`SleepSessionRecord`). HRV and skin temperature are not, as of that article.
- ⚠️ Opening Samsung Health is part of their sync story. A bridge that runs overnight can still miss a watch day that Samsung Health has not pulled yet. The file should carry `importedAt` so Bloom can show that the summary is only as fresh as the last successful read.

---

## 8. What to verify on a phone

No seller contact. These are local screens.

1. Android version, and whether Health Connect is the system settings page or a separate app.
2. After the Halo Ring 4 arrives: which app paired, and that app's Health Connect toggles.
3. Gadgetbridge pairing result for that unit.
4. For any other wearable already in use: Health Connect → the app → the write toggles, compared with section 5.
5. One synthetic day from the bridge (a Health Connect toolbox record, or a file encrypted with a test key) imported into a Bloom profile that has no real logs.

Package names, the post-June 2026 synthetic steps origin, and the Halo companion's write set stay ⚠️ until those screens are read.
