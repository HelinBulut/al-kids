# AL KIDS — Research #4: Ready-made infrastructure for the new functions

- Access date for all data: **2026-11-28** (a few lookups finished on 2026-11-29; numbers did not change).
- Method: GitHub REST API via `gh api` (SPDX licence, stars, last push, archived flag, latest release, published GHSA count), `npm view`, one public API call (Nager.Date, no personal data sent), official docs pages and web search. Nothing was cloned, installed or run.
- Baseline (from `docs/decisions.md`): Supabase (Postgres + RLS, Auth, Storage, Edge Functions, Realtime), pg_cron, a single Expo app for parents and teachers, a React Admin static panel, Expo Push. The licence allow-list from `stack-reevaluation.md` #17 applies: MIT, Apache-2.0, BSD, ISC, MPL-2.0. AGPL, GPL, SSPL, BUSL/MSCL and unlicensed packages are rejected.
- Not repeated here: anything already in `research-2-infrastructure.md` (school SIS systems, BaaS, admin frameworks, Expo itself, Novu/OneSignal, i18n, STT, chat, audit).
- **No final stack is chosen here.** Licence readings are an engineer's view and need a lawyer's review.
- "New processor" means a new third party that would receive personal data, which matters for KVKK cross-border transfers (one more Tür 3 standard contract and one more notification to the Board). Libraries that run inside our app or database add **no** processor.

---

# PART A — VERIFIED FINDINGS

## A1. Check-in/out (children, staff, school bus)

| Candidate | Licence | Stars | Last push | Latest release | GHSA | Notes |
|---|---|---|---|---|---|---|
| `expo-camera` (in expo/expo) | MIT | (expo/expo 53.8k) | 2026-11-28 | npm 58.0.14 | 0 (expo/expo) | Barcode scanning is built in: `qr`, `ean13`, `code128`, `pdf417`, `datamatrix` and more. `CameraView` + `barcodeScannerSettings`/`onBarcodeScanned`, or `launchScanner()` for the native UI (Google code scanner on Android, `DataScannerViewController` on iOS 16+). Works in Expo Go. Camera needs a physical device [S1] |
| margelo/react-native-vision-camera | MIT | 9,667 | 2026-11-27 | v5.2.5 (2026-11-25) | 0 | Faster, frame-processor based. Not needed if expo-camera is enough |
| revtel/react-native-nfc-manager | MIT | 1,646 | 2026-11-16 | v4.3.0 (2026-11-16) | — | Reads NDEF, NFC-A, ISO-DEP, MIFARE (Android Classic/Ultralight, iOS MifareIOS), FeliCa, ISO 15693. **Does not run in Expo Go**: needs a dev build plus the config plugin. Needs RN 0.76+ with the New Architecture. The README does not mention Android HCE (card emulation) [S2] |
| `expo-location` + `expo-task-manager` | MIT | — | — | npm 58.0.23 / 58.0.14 | 0 | Background location and geofencing. **iOS: at most 20 geofences at a time; Android: 100.** iOS needs "Always" permission and `UIBackgroundModes: location`. Android needs a foreground service (`FOREGROUND_SERVICE_LOCATION` on Android 14+), and **Google Play reviews `ACCESS_BACKGROUND_LOCATION`**. Background location stops if the user kills the app. On Android a killed app is not restarted by geofence events; on iOS it is. Not available in Expo Go [S3] |
| transistorsoft/react-native-background-geolocation | Repo MIT, but **a paid licence is required for RELEASE builds on iOS and Android** (debug is free; 30-day trial) | 2,953 | 2026-11-25 | npm 5.9.1 (no GitHub releases) | — | Expo supported. Commercial licence, so this is a cost item, not a licence-policy violation [S4] |
| traccar/traccar (GPS tracking server) | Apache-2.0 | 8,205 | 2026-11-27 | v6.17.0 (2026-11-01) | — | Self-hosted Java fleet server. A second backend we would have to run |
| Supabase Realtime (Broadcast / Presence / Postgres Changes) | Apache-2.0 (supabase/realtime) | 7,699 | 2026-11-27 | v2.180.0 (2026-11-27) | 5 | Private channels are authorised by **RLS on `realtime.messages`** using `realtime.topic()`; "Allow public access" must be disabled. **Policies are checked when a client joins, then cached for the life of the connection**, so revoking access only takes effect when the JWT expires. Postgres Changes respects RLS [S5]. Limits: Free 200 connections / 100 msg/s; **Pro 500 / 500 msg/s**; Pro without spend cap 10,000 / 2,500 msg/s [S6] |
| panva/jose (JWT/JWS) | MIT | 7,899 | 2026-11-26 | v6.2.18 (2026-11-18) | — | Signs and verifies short-lived tokens. Runs in Deno/Edge |
| yeojz/otplib (TOTP, RFC 6238) | MIT | 2,310 | 2026-11-04 | v13.6.0 (2026-10-31) | — | Rotating time-based codes |
| TanStack/query (+ async-storage persister) | MIT | 50,695 | 2026-11-28 | @tanstack/react-query 5.108.4 | — | Paused mutations while offline, persisted cache, resume on reconnect |
| margelo/react-native-mmkv | MIT | 8,531 | 2026-11-27 | v4.3.2 (2026-06-22) | — | Fast local key/value storage for a queue |
| powersync-ja/powersync-js / powersync-service | Apache-2.0 (both, per GitHub on the access date) | 741 / — | 2026-11-27 | — | — | Offline sync engine. Hosted service = new processor; self-hosting = a new server. Already rejected for MVP in stack-reevaluation #13 |
| Kiosk mode: Android lock task mode | Platform feature | — | — | — | — | Full lock task needs the app allow-listed by a **device policy controller (device owner)**; otherwise `startLockTask()` falls back to user-cancellable **screen pinning** [S7]. The only Expo package found, `expo-kiosk-mode`, had its last release about a year ago and about 2 weekly downloads [S8]. iOS has Guided Access (an OS setting, no code) |

## A2. Central school calendar

| Candidate | Licence | Stars | Last push | Latest release | GHSA | Notes |
|---|---|---|---|---|---|---|
| jkbrzt/rrule (rrule.js) | BSD-3-Clause (npm; GitHub reports NOASSERTION) | 3,755 | 2026-11-23 | v2.7.1 (2022-07-14); npm 2.8.1 | — | **README (commit 2026-11-23): "rrule.js is in maintenance mode … For new projects, use rrule-temporal."** [S9] |
| ggaabe/rrule-temporal | MIT | 125 | 2026-11-19 | v2.3.0 (2026-11-18) | — | RFC 5545 + RFC 7529 on the Temporal API, time-zone aware. Small project (17 contributors) |
| volkanunsal/postgres-rrule | MIT | 132 | 2026-03-17 | v2.2.0 (2026-02-18) | — | Pure PL/pgSQL rrule expansion. Installable as plain SQL, so no extension approval is needed |
| petropavel13/pg_rrule | MIT | 177 | 2021-11-01 | 0.2.0 (2014) | — | C extension, stale; not on Supabase |
| wix/react-native-calendars | MIT | 10,325 | 2026-10-17 | 1.1314.0 (2026-01-29) | — | Month/agenda views. Has locale config for Turkish day/month names |
| acro5piano/react-native-big-calendar | MIT | 587 | 2026-11-10 | v5.0.0-beta.12 (2026-01-28) | — | Week/day grid; v5 still in beta |
| howljs/react-native-calendar-kit | MIT | 660 | 2025-10-10 | v2.5.6 (2025-10-10) | — | No push for ~13 months |
| fullcalendar/fullcalendar | MIT (standard) + **paid Premium** (timeline, vertical resource views, print; from $480) | 20,799 | 2026-11-12 | v7.1.5 (2026-11-12) | — | [S10] |
| `ra-calendar` (React Admin) | **React Admin Enterprise Edition (paid subscription)** | — | — | — | — | Wraps FullCalendar and supports recurring events through `@fullcalendar/rrule`. The resource time grid also needs a FullCalendar Premium licence [S11] |
| bigcalendar/react-big-calendar | MIT | 8,766 | 2026-06-01 | v1.20.0 (2026-06-01) | — | Free alternative inside a React Admin custom page |
| sebbo2002/ical-generator | MIT | 858 | 2026-11-26 | v11.1.4 (2026-11-18) | 0 | iCal (RFC 5545) feed generation, supports RRULE |
| adamgibbons/ics | ISC | 788 | 2026-10-01 | npm 3.12.1 | — | Smaller .ics file generator |
| nager/Nager.Date | MIT (code) | 1,442 | 2026-11-27 | v2.45.8 (2026-11-27) | — | Public API `date.nager.at/api/v3/PublicHolidays/{year}/TR`. The 2026 response lists 14 days with Turkish names, and religious holidays for 2027 are marked "(Tentative Date)". **It does not include arife half-days or bridge days granted by government decision** (own call, 2026-11-28) |
| commenthol/date-holidays | Code ISC; **holiday data CC BY-SA 3.0** in README (npm: `ISC AND CC-BY-SA-4.0`) | 1,123 | 2026-11-19 | npm 3.39.2 | 0 | `TR.yaml` uses Turkish names. Religious holidays are given as Hijri rules ("1 Shawwal PT90H"), which are calculated, not taken from the official Diyanet calendar [S12]. Share-alike applies to the data |
| MEB "Belirli Gün ve Haftalar Çizelgesi" | Government text (EK-8 of the Social Activities Regulation, amended in Resmî Gazete 32077, 18.01.2023) | — | — | — | — | **70 entries, HTML text only, no machine-readable file.** Dates come in three forms: fixed ("Dünya Su Günü (22 Mart)"), ranges ("Ahilik Kültürü Haftası (8-12 Ekim)") and relative ("Anneler Günü (Mayıs ayının 2 inci Pazarı)"). Some depend on outside decisions (Mevlid-i Nebî week set by Diyanet, local liberation days) [S13]. The preschool programme has its own appendix list (cited as "Ek 7" of the MEB preschool programme) [S14] |

## A3. Appointment booking with slots

| Candidate | Licence | Stars | Last push | Latest release | GHSA | Notes |
|---|---|---|---|---|---|---|
| Cal.com (commercial) | **Closed source since 2026-04-15** | — | — | — | — | `github.com/calcom/cal.com` now redirects to `calcom/cal.diy`. The hosted product is a foreign SaaS [S15][S16] |
| calcom/cal.diy | **MIT** (changed from AGPL-3.0, 2026-04-15) | 50,454 | 2026-11-13 | v6.2.0 (2026-03-01) | 6 | README: "strictly recommended for personal, non-production use". Teams, Organizations, Workflows, Routing forms, SSO, Insights, booking audit log and API v1 were removed. Next.js + tRPC + Prisma: a second backend [S15][S17] |
| alextselegidis/easyappointments | **GPL-3.0** | 4,514 | 2026-11-27 | 1.6.1 (2026-10-19) | 20 | PHP. Fails the licence policy |
| Postgres `tstzrange` + `btree_gist` exclusion constraint | PostgreSQL | — | — | — | — | Supabase's blog shows a GiST exclusion constraint (`teacher_id WITH =, during WITH &&`) to stop double bookings, and it needs `btree_gist` [S18]. PostgreSQL 18 adds `WITHOUT OVERLAPS` [S19]. The constraint holds whatever the RLS policy allows |

## A4. Scheduled notifications and reminders

| Candidate | Licence | Stars | Last push | Latest release | GHSA | Notes |
|---|---|---|---|---|---|---|
| citusdata/pg_cron (Supabase Cron) | PostgreSQL | 3,928 | 2026-09-08 | v1.6.8 (2026-09-08) | 0 | Already in use. Schedules from **every second** to yearly. Supabase recommends **≤ 8 concurrent jobs** and **≤ 10 minutes per job**. History is in `cron.job_run_details` (retention not documented, so clean it up yourself) [S20] |
| supabase/pg_net | Apache-2.0 | 379 | 2026-11-27 | v0.20.5 (2026-07-09) | — | Scheduled Edge Function pattern: `cron.schedule` → `net.http_post` with the key read from **Vault**. **Warning: the decrypted secret sits in `net.http_request_queue` until the request is sent**, so any role that can log in to the database can read it [S21] |
| pgmq/pgmq (Supabase Queues) | PostgreSQL | 5,420 | 2026-11-18 | v1.13.2 (2026-11-18) | 1 | "Guaranteed delivery"; "delivered exactly once to a consumer within a customizable visibility window"; access through API permissions + RLS [S22] |
| expo/expo-server-sdk-node | MIT | 1,040 | 2026-11-01 | v8.0.0 (2026-10-22) | — | Chunks messages into batches and handles receipts. Expo Push limits: **100 messages per request, 600 notifications/s per project, check receipts after ~15 min (kept 24 h), max 1,000 receipts per request**; handle `DeviceNotRegistered`; optional access token (`Authorization: Bearer`) [S23] |
| Notification preferences | — | — | — | — | — | No ready-made Supabase feature. It is a table plus a filter in the sending function |

## A5. Outcome-based report card (PDF + rubric model)

| Candidate | Licence | Stars | Last push | Latest release | GHSA | Notes |
|---|---|---|---|---|---|---|
| `expo-print` | MIT | — | — | npm 58.0.9 | 0 | `printToFileAsync({ html })` → PDF in the cache directory, with `numberOfPages` and optional base64. iOS renders in WKWebView, and **local asset URLs do not work there, so images must be inlined as base64**. On web it only opens the print dialog [S24] |
| diegomura/react-pdf (`@react-pdf/renderer`) | MIT | 16,866 | 2026-11-28 | @react-pdf/stylesheet 6.3.4 (2026-11-26) | 0 | React components → PDF. `renderToBuffer` is documented as a **Node** API [S25]. **Not verified to run in Supabase Edge Functions (Deno)** |
| bpampuch/pdfmake | MIT (npm; GitHub NOASSERTION) | 12,371 | 2026-11-28 | 0.3.15 (2026-11-20) | 0 | Declarative JSON → PDF in pure JS, browser and server. Turkish needs embedded fonts that contain ğ/ş/ı (the default Roboto does) |
| parallax/jsPDF | MIT | 31,321 | 2026-11-14 | v4.2.1 (2026-03-17) | — | Low-level drawing API; Turkish needs a custom TTF |
| Hopding/pdf-lib | MIT | 8,701 | **2024-07-17** | v1.17.1 (2021) | — | Deno docs suggest it [S26], but it has not been pushed for ~2.4 years |
| gotenberg/gotenberg | MIT | 13,676 | 2026-11-27 | v9.10.3 (2026-11-27) | **49** | Docker HTML→PDF server. A new service to host |
| Rubric/outcome references | — | — | — | — | — | **1EdTech CASE 1.1**: Framework → Item (GUID) → Association, plus an optional Rubric for depth of knowledge. Spec documents are public, validators are for members only [S27]. **Ed-Fi ODS** (Apache-2.0, last push 2026-11-27, v7.3.2) has a learning-standards and grades model. **MEB Türkiye Yüzyılı Maarif Modeli preschool programme (2024)**, in force from 2024-25, built on virtue–value–action, skill areas and learning outcomes [S28]; official PDF links were cited but **not opened** |

---

# PART B — RECOMMENDATIONS (opinion, not verified facts)

## B1. Fit verdicts

| Function | Candidate | Verdict | New processor? | Reason |
|---|---|---|---|---|
| 1 | `expo-camera` barcode | **Use** | No | Already in the Expo SDK and covers QR |
| 1 | Signed rotating QR: HMAC/TOTP done in an Edge Function or Postgres (`pgcrypto`), or `jose`/`otplib` | **Use as component** (prefer Web Crypto with no extra package) | No | A kiosk device shows a code that changes every 30–60 s, the parent's phone scans it and an RPC checks it. The RPC also checks `school_id`, and the result is written as an append-only event |
| 1 | react-native-vision-camera | Reference only | No | Not needed while expo-camera is enough |
| 1 | react-native-nfc-manager | Use as component, **post-MVP** | No | Licence and maintenance are fine. It needs a dev build (already the case for EAS) and NFC cards for every child, which adds hardware and process |
| 1 | `expo-location` + `expo-task-manager` (bus driver phone, foreground service) | **Use, for the bus only** | No | Track only the driver's device and only while a trip is active. **Do not geofence parents' or children's devices**: Play review, the 20-region iOS limit and KVKK data minimisation all argue against it |
| 1 | transistorsoft background-geolocation | Avoid for MVP | No (paid licence) | Paid per app. Only worth it if `expo-location` proves unreliable |
| 1 | Supabase Realtime Broadcast (private channel `bus:{trip_id}`, RLS on `realtime.messages`) | **Use** | No (already Supabase) | Live bus position without a new service. Keep the JWT short-lived because policies are cached for the connection. Store a sparse position history, delete it after the trip, and never put a child name in the payload |
| 1 | Traccar / third-party fleet SaaS | Avoid | Traccar: no (self-hosted, extra ops); SaaS: **yes** | A second backend or a new foreign processor of location data |
| 1 | Kiosk: iOS Guided Access / Android screen pinning (OS settings) | **Use** | No | No code. Full lock task (device owner) only if a school asks for it; avoid `expo-kiosk-mode` (stale) |
| 1 | Offline queue: TanStack Query paused mutations + MMKV/AsyncStorage persister, idempotency key per check-in | **Use** | No | Fits stack-reevaluation #13 (no sync engine). The server deduplicates with a unique constraint on the client-generated id |
| 1 | PowerSync | Avoid for MVP | Hosted: **yes** | Same reason as #13 |
| 2 | rrule.js | Avoid for new code | No | Maintenance mode |
| 2 | rrule-temporal | Use as component (client-side display/expansion) | No | Maintained successor; small bus factor, so wrap it in one module |
| 2 | Simpler alternative: **no RRULE in MVP**. Store events as rows; "repeat weekly until X" creates rows with `generate_series` | **Preferred for MVP** | No | Most school events are one-off or weekly. Rows are easy to secure with RLS, edit and notify about |
| 2 | postgres-rrule | Reference only | No | Only if real RRULE storage is needed later |
| 2 | wix/react-native-calendars | **Use** (mobile) | No | MIT, mature, supports a Turkish locale |
| 2 | react-big-calendar on a React Admin custom page | **Use** (panel) | No | Free. `ra-calendar` is nicer but paid (Enterprise) |
| 2 | FullCalendar standard (MIT) | Use as component (alternative) | No | Avoid the Premium resource/timeline views (paid) |
| 2 | ical-generator in an Edge Function | Use as component (post-MVP) | No, but **an iCal feed URL is a bearer link**: tokenise it per user, make it revocable, keep event titles generic, and never put child names in it | |
| 2 | Turkish holidays: seed table from Nager.Date (or a hand-typed yearly list), **checked by an admin every year**; fetch at build/seed time, not from the app | **Use** | No if fetched by us at seed time (no personal data is sent) | Religious holidays need the official Diyanet dates, and bridge days come by government decision |
| 2 | date-holidays | Reference only | No | CC BY-SA data, calculated Hijri dates |
| 2 | MEB belirli gün ve haftalar | **Hand-curated seed table** (70 rows + the preschool programme appendix) with a `rule` column (fixed / range / nth weekday / external) | No | There is no machine-readable source. Once a year an admin reviews it and fills the "external" dates |
| 3 | Cal.com cloud / Cal.diy | Avoid | Cloud: **yes**; Cal.diy: no, but it is a second backend | Closed source and foreign; Cal.diy is "non-production" and the AGPL→MIT history is new, so check the licence of the version you would use |
| 3 | Easy!Appointments | Avoid | — | GPL-3.0 |
| 3 | **`appointment_slots` table + `tstzrange` + `btree_gist` exclusion constraint + `book_slot()` security-definer RPC** | **Use** | No | Parent–teacher meetings are a small problem. The DB prevents double booking and RLS keeps it inside the school. Confirm `btree_gist` is enabled in the project dashboard (not verified from the docs page) |
| 4 | pg_cron → SQL function that queues rows → Edge Function sends through Expo | **Use** | No new one (Expo is already listed) | Already in the stack |
| 4 | Supabase Queues (pgmq) | Use as component when volume grows | No | Retries and visibility timeout without a new service. Start with an `outbox` table if volume is small |
| 4 | expo-server-sdk-node (or plain `fetch` in Deno) | Use as component | No | Batching (100), receipts after 15 min, removing `DeviceNotRegistered` tokens. Turn on the Expo access token |
| 4 | Vault secret in `net.http_post` | Use **with care** | No | The secret is readable in `net.http_request_queue` while queued, so limit DB login roles |
| 4 | Notification preferences = `notification_preferences(user_id, school_id, kind, enabled, quiet_hours)` | **Use** | No | Plain table + RLS; no product needed |
| 4 | Novu / OneSignal | Avoid | Yes | Already rejected in research-2 |
| 5 | `expo-print` (on the device, HTML template) for teacher/parent "download PDF" | **Use** (MVP) | No | No server, Turkish fonts come from the OS. The data is already on the device under RLS |
| 5 | pdfmake in the React Admin panel (browser) for batch printing | Use as component | No | Pure JS, MIT, works in the browser; embed a Turkish-capable font |
| 5 | @react-pdf/renderer server-side in an Edge Function | Reference only until a spike proves it | No | Deno compatibility not verified |
| 5 | Gotenberg | Avoid | No (self-hosted), but adds ops | A new server, high advisory count |
| 5 | Rubric model: `outcomes` (from the MEB 2024 programme, CASE-like `framework → item` tree, `organization_id` scoped for chains) + `rubric_levels` + `report_outcome_ratings(report_id, outcome_id, level, evidence_observation_ids[])` | **Reference only (CASE, Ed-Fi)** | No | Borrow the shape, not the software. Linking ratings to observation ids matches the "no claim without an observation" AI rule |

## B2. Cross-cutting notes

1. **None of the recommended options adds a new foreign processor.** Everything runs in Supabase, the Expo app, the static panel or Expo Push, which are already on the list. The options that would add one: Cal.com cloud, fleet-tracking SaaS, hosted PowerSync, Novu/OneSignal, and a hosted MDM for full kiosk mode (for example the Google Android Management API).
2. **Location is the most sensitive new data.** Collect only the bus driver's device while a trip is active, give the position history a short retention period, and add a pgTAP test that "school A cannot subscribe to school B's bus topic" (RLS on `realtime.messages`).
3. **Check-in events** need an append-only table that records who, which child, when and the method (QR/NFC/manual), with `school_id` and a unique client id. A rotating QR token stops someone replaying a screenshot of the code.
4. **Licence policy check:** the only flags are GPL-3.0 (Easy!Appointments), CC BY-SA data (date-holidays), paid licences (transistorsoft, ra-calendar, FullCalendar Premium) and closed source (Cal.com).

## B3. Open questions for spikes

- Does `@react-pdf/renderer` or pdfmake run in a Supabase Edge Function? (only if server-side PDFs are needed)
- Is `btree_gist` available on the project? (expected yes; check the dashboard)
- On a cheap Android phone, how reliable is `expo-location` with a foreground service during a 40-minute bus route?
- Realtime message quota on Pro: the docs give rate limits (500 msg/s), but the monthly message quota and overage price were not checked.

---

## Sources (accessed 2026-11-28)

- [S1] https://docs.expo.dev/versions/latest/sdk/camera/
- [S2] https://github.com/revtel/react-native-nfc-manager
- [S3] https://docs.expo.dev/versions/latest/sdk/location/
- [S4] https://github.com/transistorsoft/react-native-background-geolocation
- [S5] https://supabase.com/docs/guides/realtime/authorization
- [S6] https://supabase.com/docs/guides/realtime/limits
- [S7] https://developer.android.com/work/dpc/dedicated-devices/lock-task-mode
- [S8] https://socket.dev/npm/package/expo-kiosk-mode
- [S9] https://github.com/jkbrzt/rrule (README) ; https://github.com/ggaabe/rrule-temporal
- [S10] https://fullcalendar.io/pricing
- [S11] https://react-admin-ee.marmelab.com/documentation/ra-calendar
- [S12] https://github.com/commenthol/date-holidays (README, `data/countries/TR.yaml`) ; https://date.nager.at/api/v3/PublicHolidays/2026/TR
- [S13] https://www.meb.gov.tr/belirli-gun-ve-haftalar-cizelgesi/duyuru/11814
- [S14] https://acikders.ankara.edu.tr/mod/resource/view.php?id=56441
- [S15] https://cal.com/blog/cal-diy-open-source-to-closed-source
- [S16] https://alternativeto.net/news/2026/4/cal-com-is-going-closed-source-with-a-major-shift-in-its-license-strategy/ ; https://itsfoss.com/news/cal-com-goes-proprietary/
- [S17] https://github.com/calcom/cal.diy
- [S18] https://supabase.com/blog/range-columns
- [S19] https://neon.com/postgresql/18/temporal-constraints
- [S20] https://supabase.com/docs/guides/cron
- [S21] https://supabase.com/docs/guides/functions/schedule-functions
- [S22] https://supabase.com/docs/guides/queues
- [S23] https://docs.expo.dev/push-notifications/sending-notifications/
- [S24] https://docs.expo.dev/versions/latest/sdk/print/
- [S25] https://react-pdf.org/node
- [S26] https://docs.deno.com/examples/generate_pdf/
- [S27] https://www.1edtech.org/standards/case
- [S28] https://eurydice.eacea.ec.europa.eu/tr/eurypedia/turkiye/okul-oncesi-egitim-0 ; https://dergipark.org.tr/en/pub/itobiad/article/1591733
- GitHub repos (metadata via `gh api`): margelo/react-native-vision-camera, traccar/traccar, panva/jose, yeojz/otplib, TanStack/query, margelo/react-native-mmkv, powersync-ja/powersync-js, powersync-ja/powersync-service, volkanunsal/postgres-rrule, petropavel13/pg_rrule, wix/react-native-calendars, acro5piano/react-native-big-calendar, howljs/react-native-calendar-kit, bigcalendar/react-big-calendar, fullcalendar/fullcalendar, sebbo2002/ical-generator, adamgibbons/ics, nager/Nager.Date, alextselegidis/easyappointments, citusdata/pg_cron, supabase/pg_net, pgmq/pgmq, expo/expo-server-sdk-node, diegomura/react-pdf, bpampuch/pdfmake, parallax/jsPDF, Hopding/pdf-lib, gotenberg/gotenberg, Ed-Fi-Alliance-OSS/Ed-Fi-ODS, supabase/realtime, expo/expo
