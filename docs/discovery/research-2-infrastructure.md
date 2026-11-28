# AL KIDS — Spike #2: Open-source and ready-made infrastructure survey

- Access date for all data: **2026-11-28**
- Method: GitHub REST API via `gh api` (stars, SPDX licence, last push, archived flag, latest release, published repository security advisories, SECURITY.md presence, contributor count, commits in the last 90 days), GitHub repo search, web search, and official docs pages. No code was cloned or run.
- Scope: research only. **No final stack is chosen here.** Licence conclusions are an engineer's reading and **must be reviewed by a lawyer** before any adoption decision.

## How to read the numbers

| Field | Meaning |
|---|---|
| Stars | `stargazers_count` from the GitHub API on 2026-11-28 |
| Last push | `pushed_at` (any branch) |
| Latest release | `releases/latest` tag and date; "none" = repo publishes no GitHub releases (it may still tag or publish to npm/pub) |
| GHSA | Number of **published GitHub repository security advisories** for that repo (API page capped at 100). It is not a CVE total. A high count often means an active, transparent disclosure process as much as a risky codebase; it is a prompt to read the advisories, not a verdict. |
| SECURITY.md | Whether a security policy file was found (link in Sources) |
| Contrib. / 90d | Contributor count (incl. anonymous) / commits on default branch since 2026-08-28 (capped at 100) — only measured for some repos |

---

# PART A — VERIFIED FINDINGS

## A1. School / kindergarten management systems

GitHub searches for "daycare management", "kindergarten management", "preschool management", "childcare management", "nursery management system", "anaokulu", "kita verwaltung", "creche" and "parent teacher communication app" returned **no mature, maintained daycare/preschool platform**. Top results had ≤38 stars and were mostly student or thesis projects (e.g. `666bears/KindergartenManagement` 38 stars, no licence; `jgmuchiri/carepro` 8 stars, last push 2018; `gatsinski/kindergarten-management-system` 5 stars, GPL-3.0, last push 2018). The only crèche-specific project found with releases is `studio1247/gertrude` (French, GPL-3.0). [S1–S4]

| Project | Licence (GitHub) | Stars | Last push | Latest release | GHSA | SECURITY.md | Contrib. / 90d | Turkish locale | Notes |
|---|---|---|---|---|---|---|---|---|---|
| GibbonEdu/core | GPL-3.0 | 645 | 2026-11-27 | v30.0.03 (2026-11-18) | 1 | yes | 65 / 100+ | **yes** (`tr_TR` in GibbonEdu/i18n) | PHP/MySQL K-12 school platform, very active |
| francoisjacquet/rosariosis | GPL-2.0 | 659 | 2026-11-25 | v13.0.4 (2026-11-09) | 0 | yes | 13 / 100+ | **yes** (`tr_TR.utf8`) | PHP SIS, small maintainer group |
| OS4ED/openSIS-Classic | GPL (README; GitHub detects none) | 353 | 2026-10-26 | V9.2 (2025-10-30) | 0 | not found | — | no (ar/en/es/fr only) | PHP SIS |
| openeducat/openeducat_erp | LGPL-3.0 (LICENSE file) | 915 | 2026-11-25 | none | 0 | not found | 99 / 6 | not checked | Odoo-based ERP; low recent activity |
| frappe/education | GPL-3.0 (license.txt) | 718 | 2026-11-23 | v16.1.0 (2026-06-29) | 1 | not found | 83 / 32 | no (`translations/` has only `ar.csv`) | Frappe Framework app |
| projectfedena/fedena | Apache-2.0 (README) | 547 | **2020-05-18** | none | 0 | not found | — | not checked | Dormant 6+ years |
| instructure/canvas-lms | **AGPL-3.0** | 6,931 | 2026-11-10 | none | 0 | yes | — | not checked | LMS, not school ops |
| moodle/moodle | GPL-3.0 | 7,657 | 2026-11-24 | none | 0 | yes | — | not checked | LMS |
| 4jean/lav_sms | MIT | 1,191 | 2024-03-06 | none | 0 | yes | — | not checked | Laravel SMS, inactive since 2024 |
| hrshadhin/school-management-system | **AGPL-3.0** | 1,158 | 2025-04-18 | v3.0.1 (2020-09-04) | 0 | not found | — | not checked | Laravel |
| studio1247/gertrude | GPL-3.0 | 17 | 2024-04-18 | 1.22.39 (2022-09-12) | 0 | not found | — | French | Crèche management, stale |

Sources: S1–S12, S60.

## A2. Backend-as-a-service (BaaS)

| Project | Licence | Stars | Last push | Latest release | GHSA | SECURITY.md | Contrib. / 90d |
|---|---|---|---|---|---|---|---|
| supabase/supabase (monorepo, Studio, docs) | Apache-2.0 | 115,489 | 2026-11-28 | v1.26.08 (2026-08-07, self-host bundle) | 0 | not found in monorepo | 2,190 / 100+ |
| supabase/auth (GoTrue) | MIT | 2,613 | 2026-11-26 | v2.199.0 (2026-11-25) | 4 | yes | — |
| supabase/storage | Apache-2.0 | 1,356 | 2026-11-28 | v1.101.1 (2026-11-27) | 5 | yes | — |
| supabase/realtime | Apache-2.0 | 7,699 | 2026-11-27 | v2.180.0 (2026-11-27) | 5 | yes | — |
| appwrite/appwrite | BSD-3-Clause | 58,603 | 2026-11-28 | 2.7.4 (2026-11-19) | 0 | yes | 558 / 100+ |
| pocketbase/pocketbase | MIT | 61,594 | 2026-10-26 | v0.40.6 (2026-10-23) | 3 | yes | — |
| nhost/nhost (Postgres + Hasura) | MIT | 9,400 | 2026-11-28 | nhost-js 4.10.0 (2026-11-27) | 9 | yes | — |
| hasura/graphql-engine | Apache-2.0 | 32,129 | 2026-11-19 | v2.51.9 (2026-11-19) | 4 | yes | — |
| firebase/firebase-js-sdk (Firebase itself is a proprietary Google service) | Apache-2.0 (+BSD-3 protobuf) | 5,163 | 2026-11-27 | 13.4.0 (2026-11-16) | 0 | not found | — |

Verified capability facts:

- **Supabase RLS.** Postgres row-level security is the core access model. The secret key runs as `service_role` with `bypassrls`, and "bypasses RLS only when the request carries no user access token". Docs warn not to add `or auth.uid() is null` branches, to store authorization data in `raw_app_meta_data` (not user-editable `raw_user_meta_data`), that JWT claims are stale until token refresh, and to index every column policies filter on and wrap `auth.uid()` as `(select auth.uid())`. RLS is not automatically enabled on every new table; docs point to event triggers for that. [S20]
- **Supabase Storage.** Access is governed by RLS policies on `storage.objects`; with no policies, uploads are denied. Signed URLs are created with `createSignedUrl(path, expiresIn)` and need `select` on `storage.objects`. Signed URLs can be revoked by rotating the URL signing key (another docs page says to contact support — conflicting docs; cached URLs also need CDN purge). [S21, S22, S23]
- **Supabase image transformations** are Pro plan and above; max 50 MB / 110 MP, width/height 1–3000; no video transformation listed; overage $5 per 1,000 origin images. [S24]
- **Supabase Realtime.** Broadcast and Presence on private channels are authorized by RLS policies on `realtime.messages` (public access must be disabled). Postgres Changes are "sent only to clients who are allowed to read them based on your RLS policies". [S25]
- **Supabase audit.** The PGAudit extension is supported and can be enabled from the dashboard; it writes to the Postgres log, not to tables. `supabase/supa_audit` (table-based audit) is **archived** (last push 2024-01-03). [S26, S27, S13]
- **Supabase regions.** Central EU (Frankfurt) is available; Postgres, Auth and Storage objects stay in the chosen region, while backups, logs, Edge Functions and sub-processors still need residency analysis. Supabase states region choice is not proof of compliance; a DPA is offered. No Turkey region was seen. [S28, S29]
- **Appwrite multi-tenancy** recommends one Team per tenant; row security must be enabled per table; requests with an API key bypass row and file permissions. Appwrite's native PostgreSQL product has no built-in link to Appwrite permissions (RLS must be wired manually). Isolation is enforced in Appwrite's application layer, not in Postgres RLS. [S30, S31, S32]
- **PocketBase**: the GitHub repo is **archived**, README says "The repo has moved to https://ganigeorgiev.com/pocketbase/pocketbase"; official docs say it is "NOT recommended for production critical applications yet" and full backward compatibility is not guaranteed before v1.0.0. Third-party commentary notes single-process / single-server SQLite. [S14, S33, S34]

## A3. Admin panel / internal tool frameworks

| Project | Licence | Stars | Last push | Latest release | GHSA | SECURITY.md | Contrib. / 90d | Notes |
|---|---|---|---|---|---|---|---|---|
| marmelab/react-admin | MIT | 27,008 | 2026-11-24 | v5.15.7 (2026-11-13) | 1 | not found | 765 / 100+ | React SPA, data-provider based |
| refinedev/refine (Refine Core) | MIT | 36,087 | 2026-09-10 | @refinedev/core 5.0.12 (2026-04-02) | 0 | yes | 330 / **4** | Vendor says primary focus shifted to its AI product; Core "remains" maintained. Has multitenancy guide (tenant in route/subdomain, passed in `meta`). [S35, S36] |
| SoftwareBrothers/adminjs | MIT | 9,005 | 2025-07-15 | v7.8.17 (2025-07-15) | 0 | not found | — | No push for ~16 months |
| filamentphp/filament | MIT | 32,593 | 2026-11-28 | v5.12.0 (2026-11-21) | 24 | yes | 1,673 / 100+ | Laravel/PHP only |
| directus/directus | **MSCL-1.0-GPL** (LICENSE file; formerly BSL 1.1, formerly GPLv3) | 38,728 | 2026-11-27 | v12.7.0 (2026-11-18) | 83 | not found | — | Free use only under size thresholds (<$5M revenue; v12 adds <50 employees per vendor) [S37, S38] |
| payloadcms/payload | MIT | 46,038 | 2026-11-28 | v3.94.2 (2026-11-24) | 56 | yes | 608 / 100+ | Next.js-native CMS/app framework |
| appsmithorg/appsmith | Apache-2.0 | 41,322 | 2026-11-28 | v2.7.2 (2026-11-19) | 52 | yes | — | Low-code internal tools |
| Budibase/budibase | GPL-3.0 "overall" (per-package licences) | 28,458 | 2026-11-27 | v4.1.0 (2026-11-23) | 100 (cap) | yes | — | Says built apps don't include GPL code [S39] |
| ToolJet/ToolJet | **AGPL-3.0** | 41,320 | 2026-11-28 | v3.21.99-lts (2026-11-25) | 53 | yes | — | |

## A4. Mobile app starters

| Project | Licence | Stars | Last push | Latest release | GHSA | Notes |
|---|---|---|---|---|---|---|
| expo/expo | MIT | 53,841 | 2026-11-28 | expo-template-tabs 58.0.36 (2026-11-26) | 0 | SECURITY.md yes; 2,355 contributors / 100+ commits 90d |
| infinitered/ignite | MIT (LICENSE file) | 19,959 | 2026-11-11 | v11.5.0 (2026-03-18) | 0 | RN/Expo boilerplate |
| obytes/react-native-template-obytes | MIT | 4,384 | 2026-10-08 | v9.0.0 (2026-01-27) | 0 | Expo starter |
| t3-oss/create-t3-turbo | MIT | 6,114 | 2026-11-25 | none | 0 | Expo + Next.js monorepo template |
| VeryGoodOpenSource/very_good_cli | MIT | 2,433 | 2026-11-27 | site-v1.3.0 (2026-11-16) | 0 | Flutter project generator |
| supabase/supabase-flutter | MIT | 1,049 | 2026-11-26 | supabase_test-v0.9.0 (2026-11-17) | 0 | Official Flutter client |

## A5. Reusable components

### Auth / RBAC

| Project | Licence | Stars | Last push | Latest release | GHSA | SECURITY.md |
|---|---|---|---|---|---|---|
| supabase/auth | MIT | 2,613 | 2026-11-26 | v2.199.0 (2026-11-25) | 4 | yes |
| better-auth/better-auth | MIT | 30,910 | 2026-11-28 | v1.7.28 (2026-11-24) | 49 | yes |
| keycloak/keycloak | Apache-2.0 | 38,101 | 2026-11-28 | 26.8.2 (2026-11-05) | 84 | yes |
| ory/kratos | Apache-2.0 | 14,003 | 2026-07-29 | v26.2.0 (2026-03-20) | 2 | yes |
| zitadel/zitadel | **AGPL-3.0** (since v3, 2025; SDKs stay Apache-2.0) | 15,672 | 2026-11-28 | v4.20.6 (2026-11-25) | 87 | yes |
| apache/casbin (redirected from casbin/casbin) | Apache-2.0 | 20,514 | 2026-11-25 | v3.11.0 (2026-08-20) | 0 | yes |

Zitadel relicensing details: [S40, S41].

### Media upload / processing

| Project | Licence | Stars | Last push | Latest release | GHSA |
|---|---|---|---|---|---|
| transloadit/uppy | MIT | 31,094 | 2026-11-28 | @uppy/companion 7.2.4 (2026-11-19) | 1 |
| tus/tusd | MIT | 3,928 | 2026-11-27 | v2.10.4 (2026-11-26) | 2 |
| imgproxy/imgproxy | Apache-2.0 | 11,224 | 2026-11-24 | v4.0.25 (2026-11-23) | 11 |
| lovell/sharp | Apache-2.0 | 32,874 | 2026-11-27 | v0.35.5 (2026-09-27) | 5 |

### Push notifications

| Project | Licence | Stars | Last push | Latest release | GHSA | Notes |
|---|---|---|---|---|---|---|
| Expo Push Service (via expo/expo `expo-notifications`) | MIT SDK; hosted service | — | — | — | — | Relays to FCM v1 / APNs; **no SLA**; push receipts must be checked; direct FCM/APNs also possible. [S42, S43] |
| novuhq/novu | MIT outside `enterprise/`; proprietary inside | 40,435 | 2026-11-28 | v3.21.0 (2026-11-24) | 41 | Notification orchestration [S44] |
| OneSignal/react-native-onesignal | "Modified MIT" SDK; SaaS backend | 1,586 | 2026-11-24 | 5.6.0 (2026-11-21) | 0 | Third-party SaaS processes device data [S45] |

### i18n (Turkish)

| Project | Licence | Stars | Last push | Latest release | GHSA |
|---|---|---|---|---|---|
| i18next/i18next | MIT | 8,668 | 2026-11-27 | v27.2.10 (2026-11-27) | 3 |
| i18next/react-i18next | MIT | 10,073 | 2026-11-22 | none | 0 |
| formatjs/formatjs | **unknown** (GitHub detects no licence file at root) | 14,757 | 2026-11-28 | eslint-plugin-formatjs 8.4.1 (2026-11-26) | 0 |
| tolgee/tolgee-platform (translation management) | Apache-2.0 outside `ee/`; EE licence inside | 4,166 | 2026-11-27 | v3.248.1 (2026-11-27) | 15 |

Turkish-specific i18n pitfalls (dotted/dotless i casing, plural rules) were not tested in this spike.

### Speech-to-text (teacher voice notes)

| Option | Licence | Stars | Last push | Latest release | Turkish |
|---|---|---|---|---|---|
| openai/whisper | MIT | 113,619 | 2026-08-31 | v20250625 (2025-06-26) | large-v3 ≈6.0% WER FLEURS / ≈7.7% Common Voice (independent paper, greedy decoding) [S46]; vendor page claims 7.5% FLEURS [S47] |
| ggml-org/whisper.cpp | MIT | 55,596 | 2026-11-26 | v1.9.6 (2026-11-23) | same models |
| SYSTRAN/faster-whisper | MIT | 27,083 | 2026-11-25 | v1.2.1 (2025-10-31) | same models |
| alphacep/vosk-api | Apache-2.0 | 15,294 | 2026-10-15 | v0.3.50 (2024-04-22) | not checked |
| Google Cloud STT Chirp 3 (proprietary API) | commercial | — | — | — | `tr-TR` listed GA, V2 API only [S48] |
| Azure Speech | commercial | — | — | — | **not verified** in this spike |

Same paper reports Whisper large-v3 at 0.4366 WER on a conversational Turkish set (Real-TurnTurk) — real classroom audio may be much worse than benchmark audio. [S46]

### Chat / messaging

| Project | Licence | Stars | Last push | Latest release | GHSA |
|---|---|---|---|---|---|
| RocketChat/Rocket.Chat | MIT outside `ee/` dirs; EE licence inside | 46,491 | 2026-11-28 | 9.0.0 (2026-11-10) | 21 |
| mattermost/mattermost | Source: **AGPL-3.0** (or commercial); compiled binaries MIT | 39,729 | 2026-11-28 | v12.1.0 (2026-11-05) | 0 |
| element-hq/synapse (Matrix) | **AGPL-3.0** since 2023-12 (CLA for contributors) | 4,829 | 2026-11-27 | v1.166.0 (2026-11-24) | 22 |
| tinode/chat | **GPL-3.0** | 13,583 | 2026-11-22 | v0.25.5 (2026-11-22) | 0 |

Synapse relicensing: [S49, S50].

### Audit logging

| Project | Licence | Stars | Last push | Latest release | Notes |
|---|---|---|---|---|---|
| pgaudit/pgaudit | PostgreSQL Licence | 1,734 | 2026-11-17 | 19.0 (2026-11-17) | Writes to Postgres log; supported on Supabase [S26] |
| supabase/supa_audit | Apache-2.0 | 670 | 2024-01-03 | none | **Archived** |
| pgMemento/pgMemento | LGPL-3.0 | 417 | 2026-04-27 | v0.7.4 (2022-10-31) | Trigger-based history; old release |

## A6. Regulatory facts relevant to infrastructure choice (KVKK)

- KVKK Art. 9 (cross-border transfer) was amended by Law No. 7499 (Official Gazette 12.03.2024), effective 01.06.2024. Standard contracts are now an appropriate safeguard; the Board published four standard contract types (decision 2024/959, 04.06.2024); a signed standard contract must be **notified to the Authority** (notification module exists). The transfer regulation was published 10.07.2024; a transfer guide on 02.01.2025. A secondary source cites 2026 fines for missing notification of 90,308–1,806,377 TL. [S51, S52, S53]
- Practical consequence: any foreign-hosted BaaS (Supabase Frankfurt, Firebase, Appwrite Cloud), cloud STT, push relay or AI API receiving child data is a cross-border transfer needing a safeguard. Only the KVKK sources themselves are authoritative; **legal review required**.

---

# PART B — MY RECOMMENDATIONS (opinion, not verified facts)

## B1. Fit verdicts

| Candidate | Verdict | One-line reason |
|---|---|---|
| Gibbon | Reference only | Active, has Turkish, but GPL-3 PHP K-12 monolith; useful for attendance/medication/parent-portal data-model ideas |
| RosarioSIS | Reference only | GPL-2, Turkish locale; small maintainer team; SIS-shaped, not preschool |
| openSIS-Classic | Reference only | GPL, no Turkish, K-12 grading focus |
| OpenEduCat | Reference only | LGPL-3 on Odoo; low activity, heavy ERP fit |
| Frappe Education | Reference only | GPL-3; would tie us to Frappe stack; no Turkish |
| Fedena | Avoid | Dormant since 2020 |
| Canvas LMS | Avoid | AGPL-3 and wrong domain (LMS) |
| Moodle | Avoid | LMS, GPL-3, wrong domain |
| lav_sms / hrshadhin SMS | Avoid | Inactive / AGPL |
| Daycare-specific repos (all found) | Avoid / reference only | Student-grade, unlicensed or stale |
| **Supabase** | **Adopt as base (candidate)** | Only BaaS here where tenant isolation is Postgres RLS across DB, Storage and Realtime — exactly the CLAUDE.md rule |
| Appwrite | Use as alternative candidate | Permissive BSD-3, good DX, but isolation lives in Appwrite's app layer, not DB RLS |
| Nhost / Hasura | Reference only | Postgres-based, but adds GraphQL permission layer on top of RLS; extra concept |
| PocketBase | Avoid | Pre-1.0, archived on GitHub, single-node SQLite, no DB-level tenancy |
| Firebase | Avoid as base | No Postgres RLS model; proprietary lock-in; not evaluated deeply here |
| React Admin | Use as component (admin web) | MIT, very active, generic data-provider fits Supabase |
| Refine Core | Use as component with caution | MIT and has multitenancy guide, but activity dropped (4 commits/90d) |
| AdminJS | Avoid | No push for ~16 months |
| Filament | Use only if backend is Laravel | Excellent but PHP-only |
| Directus | Avoid | Source-available MSCL with revenue/headcount thresholds; not OSI |
| Payload | Reference only | MIT, active, but a second backend next to a BaaS duplicates auth/data |
| Appsmith | Use as component (internal ops only) | Apache-2.0; fine for staff-internal tooling, not for school-facing UI |
| Budibase / ToolJet | Avoid | GPL-3 / AGPL-3, plus high advisory counts |
| Expo (+ Expo push) | Use as component (if React Native) | MIT, most active mobile toolchain; push relay has no SLA |
| Ignite / Obytes / create-t3-turbo | Use as component (pick one if RN) | MIT starters, saves setup |
| very_good_cli + supabase-flutter | Use as component (if Flutter) | MIT, active |
| Supabase Auth | Use as component | Comes with the base; avoids a separate IdP |
| Better Auth | Reference only | Only needed if not using a BaaS |
| Keycloak / Ory Kratos | Reference only | Heavy to operate for an MVP |
| Zitadel | Avoid (self-host) | AGPL-3 since v3 |
| Casbin | Avoid for MVP | RBAC should live in RLS policies, not a second engine |
| Uppy + tus | Use as component | MIT, resumable uploads for large videos |
| imgproxy / sharp | Use as component (if image transforms needed beyond Supabase Pro) | Apache-2.0 |
| Novu | Reference only | Overkill for MVP; enterprise dir proprietary |
| OneSignal | Avoid | Another foreign processor of child-adjacent data |
| i18next / react-i18next | Use as component (if RN/web) | MIT, de-facto standard |
| formatjs | Hold | Licence not detected; check before use |
| Tolgee | Reference only | Only if non-devs must edit translations |
| Whisper / faster-whisper / whisper.cpp | Use as component (self-hosted STT candidate) | MIT, strong Turkish benchmarks, keeps voice data in our infra |
| Google Chirp 3 | Use as component (cloud STT candidate) | tr-TR GA; but cross-border transfer of child voice data |
| Rocket.Chat / Mattermost / Synapse / Tinode | Avoid | Separate user/tenant model; AGPL/GPL on some; parent-teacher messaging is simple enough to model as RLS tables + Realtime |
| pgaudit | Use as component | Permissive, DB-level, supported on Supabase |
| supa_audit | Avoid | Archived |
| pgMemento | Reference only | LGPL-3, stale releases |

## B2. Shortlist (to hand to tech-lead, not a decision)

1. **Base:** Supabase (managed, EU region) — Postgres RLS for tenant isolation + Auth + Storage with signed URLs + Realtime respecting RLS + pgaudit. Fallback: Appwrite.
2. **Mobile:** Expo (with Ignite or Obytes starter) **or** Flutter (very_good_cli + supabase-flutter). Both are MIT; choice is a team-skill question.
3. **Admin web:** React Admin on top of Supabase.
4. **Components:** Uppy/tus uploads, Expo push (or direct FCM/APNs), i18next, Whisper-family STT (self-host) or Google Chirp 3, pgaudit.

## B3. Biggest time-savers

- Supabase replaces our own auth, file service, signed-URL logic, realtime server and much of authorization (RLS) in one product.
- Messaging, daily-report feed and "share to parent instantly" can all be RLS tables + Realtime subscriptions — no chat server.
- React Admin gives CRUD screens for school/branch management nearly for free.
- Open-source Whisper avoids a paid STT API and a cross-border transfer for voice notes.

## B4. Licence red flags (needs legal review)

- **AGPL-3.0:** Canvas, ToolJet, Zitadel (v3+), Synapse, Mattermost source, hrshadhin SMS — network use triggers source disclosure.
- **GPL-2/3:** Gibbon, RosarioSIS, openSIS, Frappe Education, Moodle, Tinode, Budibase — copying code into our product risks copyleft; GPL code shipped inside the mobile app is distribution.
- **Source-available, not OSI:** Directus MSCL-1.0-GPL (threshold-based free use).
- **Open-core:** Novu, Rocket.Chat, Tolgee — enterprise directories are proprietary; easy to import by accident.
- **Unknown:** formatjs (no licence detected by GitHub), openSIS (GitHub detects none; README says GPL).
- **Modified MIT:** OneSignal SDK — read the modification.

## B5. Open questions

1. Is a non-Turkey (EU) host acceptable under KVKK with standard contracts + notification, or must data stay in Turkey (→ self-host Supabase on a Turkish provider)?
2. Can child voice recordings go to a cloud STT/AI provider, or must STT be self-hosted?
3. Flutter vs React Native — depends on the team; not decidable from this research.
4. Video volume and retention — drives Storage cost and whether Supabase Pro image transforms suffice.
5. Need for an offline mode for teachers? (affects BaaS choice; not researched.)
6. Azure Speech Turkish support and real classroom-audio WER were not verified — a small pilot test is needed.

---

# Sources (accessed 2026-11-28)

GitHub API data (stars, licence, push, releases, advisories) for every repo in the tables came from `https://api.github.com/repos/<owner>/<repo>` and its `/releases/latest`, `/security-advisories`, `/contributors`, `/commits`, `/license` endpoints. Human-readable repo URLs:

- S1 https://github.com/search?q=daycare+management&type=repositories
- S2 https://github.com/666bears/KindergartenManagement
- S3 https://github.com/gatsinski/kindergarten-management-system
- S4 https://github.com/studio1247/gertrude
- S5 https://github.com/GibbonEdu/core — SECURITY: https://github.com/GibbonEdu/core/blob/v31.0.00/.github/SECURITY.md — locales: https://github.com/GibbonEdu/i18n
- S6 https://github.com/francoisjacquet/rosariosis — SECURITY: https://github.com/francoisjacquet/rosariosis/blob/mobile/SECURITY.md — locales: https://github.com/francoisjacquet/rosariosis/tree/master/locale
- S7 https://github.com/OS4ED/openSIS-Classic — licence: https://github.com/OS4ED/openSIS-Classic/blob/master/docs/License.txt
- S8 https://github.com/openeducat/openeducat_erp/blob/19.0/LICENSE
- S9 https://github.com/frappe/education/blob/develop/license.txt
- S10 https://github.com/projectfedena/fedena
- S11 https://github.com/instructure/canvas-lms ; https://github.com/moodle/moodle
- S12 https://github.com/4jean/lav_sms ; https://github.com/hrshadhin/school-management-system
- S13 https://github.com/supabase/supabase ; https://github.com/supabase/auth ; https://github.com/supabase/storage ; https://github.com/supabase/realtime ; https://github.com/supabase/supa_audit
- S14 https://github.com/pocketbase/pocketbase
- S15 https://github.com/appwrite/appwrite ; https://github.com/nhost/nhost ; https://github.com/hasura/graphql-engine ; https://github.com/firebase/firebase-js-sdk/blob/main/LICENSE
- S16 https://github.com/marmelab/react-admin ; https://github.com/refinedev/refine ; https://github.com/SoftwareBrothers/adminjs ; https://github.com/filamentphp/filament ; https://github.com/payloadcms/payload ; https://github.com/appsmithorg/appsmith ; https://github.com/ToolJet/ToolJet
- S17 https://github.com/expo/expo ; https://github.com/infinitered/ignite ; https://github.com/obytes/react-native-template-obytes ; https://github.com/t3-oss/create-t3-turbo ; https://github.com/VeryGoodOpenSource/very_good_cli ; https://github.com/supabase/supabase-flutter
- S18 https://github.com/better-auth/better-auth ; https://github.com/keycloak/keycloak ; https://github.com/ory/kratos ; https://github.com/zitadel/zitadel ; https://github.com/apache/casbin
- S19 https://github.com/transloadit/uppy ; https://github.com/tus/tusd ; https://github.com/imgproxy/imgproxy ; https://github.com/lovell/sharp ; https://github.com/i18next/i18next ; https://github.com/i18next/react-i18next ; https://github.com/formatjs/formatjs ; https://github.com/tolgee/tolgee-platform/blob/main/LICENSE ; https://github.com/openai/whisper ; https://github.com/ggml-org/whisper.cpp ; https://github.com/SYSTRAN/faster-whisper ; https://github.com/alphacep/vosk-api ; https://github.com/RocketChat/Rocket.Chat/blob/develop/LICENSE ; https://github.com/mattermost/mattermost/blob/master/LICENSE.txt ; https://github.com/element-hq/synapse ; https://github.com/tinode/chat ; https://github.com/pgaudit/pgaudit/blob/main/LICENSE ; https://github.com/pgMemento/pgMemento
- S20 https://supabase.com/docs/guides/database/postgres/row-level-security
- S21 https://supabase.com/docs/guides/storage/security/access-control
- S22 https://supabase.com/docs/reference/swift/storage-from-createsignedurl
- S23 https://supabase.com/docs/guides/storage/security/signing-keys.md ; https://supabase.com/docs/guides/storage/serving
- S24 https://supabase.com/docs/guides/storage/serving/image-transformations
- S25 https://supabase.com/docs/guides/realtime/authorization
- S26 https://supabase.com/docs/guides/database/extensions/pgaudit
- S27 https://pganalyze.com/blog/5mins-postgres-auditing-pgaudit-supabase-supa-audit
- S28 https://supabase.com/docs/guides/platform/regions ; https://supabase.com/regions
- S29 https://supabase.com/docs/guides/security/gdpr-compliance ; https://supabase.com/legal/privacy-resources/data-residency-and-transfers-faq
- S30 https://appwrite.io/docs/products/auth/multi-tenancy
- S31 https://appwrite.io/docs/products/databases/tablesdb/permissions ; https://appwrite.io/blog/post/appwrite-permissions
- S32 https://appwrite.io/docs/products/databases/postgresql/concepts/access-control
- S33 https://pocketbase.io/docs
- S34 https://encore.dev/articles/pocketbase-alternatives
- S35 https://refine.dev/blog/refine-core-introduction
- S36 https://www.mintlify.com/refinedev/refine/advanced/multi-tenancy (mirror of Refine docs)
- S37 https://github.com/directus/directus/blob/main/license ; https://directus.io/bsl-faq
- S38 https://directus.com/resources/directus-v12-license-change ; https://directus.io/blog/why-we-are-relicensing-directus
- S39 https://github.com/Budibase/budibase/blob/master/LICENSE
- S40 https://zitadel.com/blog/apache-to-agpl
- S41 https://zitadel.com/license-faq
- S42 https://docs.expo.dev/push-notifications/overview/
- S43 https://docs.expo.dev/push-notifications/sending-notifications-custom/
- S44 https://github.com/novuhq/novu/blob/next/LICENSE-ENTERPRISE
- S45 https://github.com/OneSignal/react-native-onesignal/blob/main/LICENSE
- S46 https://arxiv.org/pdf/2611.03605
- S47 https://elevenlabs.io/speech-to-text/turkish
- S48 https://docs.cloud.google.com/speech-to-text/docs/models/chirp-3
- S49 https://element.io/blog/element-to-adopt-agplv3/
- S50 https://matrix.org/blog/2023/11/06/future-of-synapse-dendrite/
- S51 https://www.kvkk.gov.tr/Icerik/2053/Yurtdisina-Aktarim
- S52 https://www.kvkk.gov.tr/Icerik/7938/Standart-Sozlesmeler-ve-Baglayici-Sirket-Kurallarina-Iliskin-Dokumanlar-Hakkinda-Kamuoyu-Duyurusu
- S53 https://cottgroup.com/tr/blog/kvkk-gdpr/item/standart-sozlesme-bildirim-yukumlulugu-ve-yaptirimlari (secondary; fine amounts)
- S60 https://github.com/search?q=anaokulu&type=repositories

## Not checked in this spike

Individual CVE contents (only advisory counts were taken), Firebase security-rules depth and EU residency, Azure Speech Turkish, Flutter i18n packages, offline-sync options, Supabase pricing beyond image transforms, self-hosting Supabase in Turkey, and whether React Admin / Payload ship multi-tenant helpers.
