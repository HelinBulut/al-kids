# AL KIDS: Competitor Analysis of Preschool / Kindergarten Management Apps (Turkey + Global)

- Issue: #1
- Research date (all pages accessed): **2026-11-28**
- Method: web search and fetches of official sites, help centers, app store listings, review aggregators and government documents. Several review sites (Capterra review pages, some App Store pages) returned HTTP 403/429 to automated fetches, so review evidence relies on search-result excerpts where noted.
- Labelling: **[V]** = vendor claim / marketing (not independently verified). **[3P]** = third-party (review site, government, press). "unknown" = not found.

---

## 0. Key name correction

"Minikiz" is the product **Minik İz** (minikiz.com.tr). `minikiz.com` is a parked domain for sale ([GoDaddy redirect from minikiz.com](https://www.minikiz.com)); the real product site is https://minikiz.com.tr/ with apps on [Google Play](https://play.google.com/store/apps/details?id=com.irfansural.minikiz) and the [App Store](https://apps.apple.com/app/minik-i-z/id6768801839).

---

# PART A: VERIFIED FINDINGS (sourced)

## A1. Product profiles

### Turkish products

#### Minik İz (minikiz.com.tr)
- **Target market:** Turkish anaokulu and kreş institutions ([minikiz.com.tr](https://minikiz.com.tr/)).
- **Roles:** parent, teacher, institution admin; separate screens and permissions per role. A multi-institution "super admin" exists but is explicitly excluded from the public overview ("Süper admin (çoklu kurum) ekranları bu tanıtım kapsamında yer almaz") ([minikiz.com.tr](https://minikiz.com.tr/)).
- **Core features [V]:** attendance; daily report (meal, sleep, mood, toilet); parent-teacher messaging; class feed with child tagging and parent likes/comments; medication records with parent-defined schedules; pickup location sharing; weekly education plan, menu, reminders, appointments; portfolio; EDE (Erdem-Değer-Eylem) observations; MEB learning outcomes in development entry; MEB-aligned year-end development report with Word export; digital consent forms (KVKK, photo permission, trip, pickup, health); dues/payment tracking; teachers' room; per-institution module toggles ([minikiz.com.tr](https://minikiz.com.tr/)).
- **AI [V]:** optional, per-institution toggle. "Kurumda AI açıksa: not analizi, mesaj tonu, haftalık/yıl sonu metin desteği (Gemini)". It analyses short observations and polishes messages, and drafts weekly AI report text and year-end report text using Google Gemini ([minikiz.com.tr](https://minikiz.com.tr/)).
- **Pricing:** not public; "modül seti, fiyatlandırma ... birlikte planlayabiliriz" ([minikiz.com.tr](https://minikiz.com.tr/)).
- **Privacy:** KVKK appears only as one of the consent-form types. The site states push tokens are removed on logout, and admins can read parent-teacher messages read-only. It gives no statement on data residency, on whether data is sent to Gemini outside Turkey, or on retention ([minikiz.com.tr](https://minikiz.com.tr/)).
- **Reviews / installs:** unknown (the Play Store page did not render for the fetcher).
- **UX notes:** unknown from independent sources.

#### Minnak (minnak.app)
- **Target:** anaokulu and kreş, including multi-branch schools ([minnak.app](https://www.minnak.app/)).
- **Roles:** teacher, parent, management; owners get a cross-branch summary view ([minnak.app](https://www.minnak.app/)).
- **Features [V]:** attendance and absence notifications; daily/weekly/term report cards; messaging; announcements; photo sharing with **per-child photo consent tracked** (a child without consent cannot have progress photos added); event photos visible only to that class's parents; RSVP calendar; medication with dose times; menus; class materials; multi-branch. "Coming soon": development tracking, secure pickup, and the parent mobile app itself ([minnak.app](https://www.minnak.app/)).
- **AI:** none mentioned.
- **Pricing (public, incl. VAT, yearly, accessed 2026-11-28):** Free (1 branch, ≤5 students); Professional **₺399/student/year**; Brand (white-label app + website) **₺449/student/year** ([minnak.app](https://www.minnak.app/)).
- **Privacy [V]:** template KVKK disclosure and explicit consent forms supplied to schools; KVKK notice, privacy policy and DPA linked; student records deletable ([minnak.app](https://www.minnak.app/)).

#### Okulum Mobil (okulummobil.com.tr)
- **Target:** anaokulu, kreş and schools. **Roles:** parent, teacher, guidance counsellor (rehber öğretmen), admin. 26 toggleable modules, including a daily journal (günlük defter), gallery, menus, digital permission forms, attendance, medication and bus info ([okulummobil.com.tr](https://okulummobil.com.tr/)).
- **AI:** none mentioned. **Pricing:** quote only.
- **Privacy [V]:** per-school isolated data ("JWT-based school isolation"); KVKK requests to kvkk@okulummobil.com.tr resolved within 30 days ([okulummobil.com.tr](https://okulummobil.com.tr/)).

#### Minik Bulut (minikbulut.com)
- **Target:** anaokulu, kreş, gündüz bakımevi, anasınıfı. Roles: principal, teacher and accounting on a web panel (unlimited users); parents on mobile ([minikbulut.com](https://minikbulut.com/)).
- **Features [V]:** attendance, dues tracking, daily report (meal/sleep/mood/health), announcements, menus, Excel import, siblings under one account, and a school website on its own domain.
- **AI:** none. **Pricing:** first year free, no minimum term; prices on a separate page that was not retrieved (unknown).
- **Privacy [V]:** "%100 KVKK uyumlu", per-school isolated data ([minikbulut.com](https://minikbulut.com/)).

#### Minimini Okul (miniminiokul.com)
- **Target:** anaokulu, 36-66 months. Roles: admin (web), teacher, branch teachers (English/music/sport) across classes, parents ([miniminiokul.com](https://miniminiokul.com/anaokulu-yonetim-yazilimi/)).
- **Features [V]:** attendance, daily flow and development reports, calendar/menus, photo/video limited to authorised parents, meal/nap logs, announcements, surveys, messaging, "okuldan almaya geliyorum" pickup notice, dues, appointments, UI in TR/EN/DE/RU.
- **AI [V]:** "AI-supported reporting" that turns institutional data into charts/insights, plus a 24/7 support assistant. There is no AI writing of child reports.
- **Pricing (accessed 2026-11-28):** Standard **20 TL/user/month**, where students and teachers count as users and parents are free. Plus/Premium (multi-branch) prices are not public ([miniminiokul.com](https://miniminiokul.com/anaokulu-yonetim-yazilimi/)).

#### Kreş Cepte (Rakun Eğitim Ltd.)
- **Roles:** admin, teacher, parent panels. **Features [V]:** classes, announcements, menus/schedules, dues, fee reports, attendance, medication, status reports, photo/video, homework, pickup status, SMS integration ([App Store TR](https://apps.apple.com/tr/app/id6751167449)).
- **AI:** none. **Pricing (App Store in-app purchase, accessed 2026-11-28):** **₺1.999,99/month or ₺19.999,99/year** ([App Store TR](https://apps.apple.com/tr/app/id6751167449)).
- **Reviews:** 4.5/5 from only 8 ratings ([App Store TR](https://apps.apple.com/tr/app/id6751167449)).

#### Other Turkish apps found (store-listing level only)
- **Single-school white-label apps.** Many listings are built for one school, e.g. İlkgün Anaokulu (photo/video, notifications, bulletin, menu, messaging, sleep/meal, medication) ([App Store](https://apps.apple.com/tr/app/i-lkg%C3%BCn-anaokulu/id1385144922)), Küçük Şeyler ([App Store](https://apps.apple.com/us/app/id1039411742)), Mod Anaokulu (announcements, bulletins, surveys, medication, dues, bus tracking) ([App Store](https://apps.apple.com/uy/app/mod-anaokulu/id1446409840)) and ATİ Anaokulu ([App Store](https://apps.apple.com/cz/app/ati-anaokulu/id1424262275)). This points to agency-built templated apps resold per school.
- **Mobil Kreş (Elips Bilişim):** dues, bus tracking, development tracking, attendance, photo/video, "okula geliyorum" ([App Store](https://apps.apple.com/tr/app/mobil-kre%C5%9F/id1076259122?l=tr)).
- **Other parent-communication apps:** e-Kreş (messaging, voice messages) ([App Store](https://apps.apple.com/us/app/e-kres/id1171107576)), Power Kids ([App Store](https://apps.apple.com/us/app/power-kids-anaokulu-ve-kre%C5%9F/id1435602243)), Anaokulum Online ([App Store](https://apps.apple.com/us/app/id1342370648)), Kırmızı Otobüs (meal/sleep/mood/bus) ([App Store](https://apps.apple.com/us/app/id1445434044)), YuvadaBugun ([App Store](https://apps.apple.com/ng/app/yuvadabugun/id1324781934)) and Okul Cep (rated 2.7/5 on App Store per search excerpt; details not retrievable) ([App Store](https://apps.apple.com/tr/app/okul-cep/id1076103048)).
- **Twigsee (Czech):** listed on the Turkish App Store but English-only, aligned to Czech curricula, from 29 EUR/preschool ([App Store TR](https://apps.apple.com/tr/app/twigsee/id1478569576?l=tr), [twigsee.com](https://www.twigsee.com/en/about-application/)).
- **AI search:** a Turkish search for AI-supported development-report apps for teachers found no established institutional product besides Minik İz ([search summary; MEB guide](https://tegm.meb.gov.tr/meb_iys_dosyalar/2025_05/30110555_gelisimraporu1.pdf)).

#### Turkish regulatory / market context (very relevant)
- **MEB 2024 Okul Öncesi Eğitim Programı** defines **four development domains**: *bilişsel gelişim; sosyal-duygusal gelişim ve değerler; dil gelişimi; fiziksel gelişim ve sağlık*, based on "kazanım" and "gösterge" ([MEB teacher guide 2024-25, p.3](https://tegm.meb.gov.tr/meb_iys_dosyalar/2025_05/30110555_gelisimraporu1.pdf)).
- **Development reports go into e-Okul.** For anaokulları, the development report is entered in **e-Okul** using a **4-level rubric** per kazanım: not yet achieved / partially, needs support / mostly, with some errors / independently. The system auto-generates a descriptive statement plus home suggestions that parents read in the e-Okul Veli Bilgilendirme Sistemi. A free-text "Genel Değerlendirme" field exists. Teachers rate only the kazanımlar covered in their monthly plans ([MEB guide, pp.4-7](https://tegm.meb.gov.tr/meb_iys_dosyalar/2025_05/30110555_gelisimraporu1.pdf)).
- **Market size:** 2024-25: 17,640 preschool-level schools and 1,741,314 preschool students; private institutions' share in preschool is 18.8% ([MEB 2024-25 statistics, via search summary of meb.gov.tr](https://meb.gov.tr/2024-2025-orgun-egitim-istatistikleri-aciklandi//haber/38473/tr)). 2025-26 preschool students: 1,739,723 ([MEB 2025-26](https://www.meb.gov.tr/20252026orgunegitimistatistikleriaciklandi/haber/42058/tr)).

### Global products

#### Kinderpedia (Romania; offices in BR, PT, RO, CH, UAE, UK)
- **Target:** preschools, nurseries, K-12, international schools, school chains/franchises; claims 2,000+ customers in 40+ countries and 40+ languages [V] ([kinderpedia.co](https://www.kinderpedia.co/en/)).
- **Roles:** owners/directors, teachers, parents/students, finance, IT, admissions ([kinderpedia.co](https://www.kinderpedia.co/en/)).
- **Core features [V]:** 27+ modules: daily timeline and attendance, QR check-in, gradebook, progress monitoring with curriculum templates and portfolios, gallery, newsletter, medical records, menu, billing, staff, surveys, incidents, admissions CRM ([kinderpedia.co](https://www.kinderpedia.co/en/), [progress monitoring](https://www.kinderpedia.co/en/features/progress-monitoring)).
- **AI [V]:** available now: drafting/correcting/summarising parent messages, AI-generated incident/accident reports, AI-summarised progress reports. Coming soon: voice assistant, pattern/risk detection in learning evaluation, adaptive recommendations ([Kinderpedia AI](https://www.kinderpedia.co/en/features/kinderpedia-ai)).
- **Numbers [V]:** "6-9 hours saved per teacher each week" (platform overall) and "about two additional hours per week" from AI ([Kinderpedia AI](https://www.kinderpedia.co/en/features/kinderpedia-ai)). These are vendor claims with no methodology.
- **Pricing (third-party listings, conflicting, accessed 2026-11-28):** Capterra lists Starter €61/mo, Essentials €124, Business Plus custom ([Capterra](https://www.capterra.com/p/174857/KINDERPEDIA/pricing/)); Zoftwarehub says from €49/center/mo annual ([Zoftwarehub](https://zoftwarehub.com/products/kinderpedia/pricing)). The official site is quote-only.
- **Privacy [V]:** "GDPR-compliant"; AWS hosting; Stripe payments. Nothing is stated on AI training use ([Kinderpedia AI](https://www.kinderpedia.co/en/features/kinderpedia-ai)).
- **Reviews:** Capterra pages blocked the fetcher (unknown).

#### Brightwheel (US)
- **Target:** US childcare centers, preschools, home-based providers, multi-site ([mybrightwheel.com](https://mybrightwheel.com/solutions/schools)).
- **Roles:** admin/director, teacher/staff, parent; multi-site, but the AI answers per site and the user switches accounts ([AI assistant](https://mybrightwheel.com/ai-assistant/)).
- **Core features:** check-in/out, daily reports, messaging, photos, billing/tuition payments, enrollment, staff scheduling, ratios ([mybrightwheel.com](https://mybrightwheel.com/preschool-daily-report/), [staff scheduling](https://mybrightwheel.com/childcare-staff-scheduling-software/)).
- **AI [V]:** "brightwheel AI" is a chat assistant answering **admin** questions (billing, enrollment, attendance, ratios, rosters, staff, contacts) from the program's own data, plus "Spotlight" proactive alerts. It runs on the **web only** today and "never acts without your approval" ([AI assistant](https://mybrightwheel.com/ai-assistant/)). About 2,000 schools were in the 2026 pilot [V] ([blog](https://mybrightwheel.com/blog/ai-in-childcare-management)). Teacher-facing AI is marked "Coming soon" ([Back-to-school 2026](https://mybrightwheel.com/back-to-school-2026/)). Top pilot questions were: are ratios OK now, who is clocked in, families not on autopay, active roster [V] ([blog](https://mybrightwheel.com/blog/ai-in-childcare-management)).
- **Numbers:** no AI time-saved figure is published. The platform claims ~20 hours/month saved for admins and staff [V] ([brightwheel page, via search excerpt](https://mybrightwheel.com/preschools/entering-reports-manually-into-a-system/)).
- **Pricing:** not public, sales call required. Third-party estimates (accessed 2026-11-28) put it around $2-4 per enrolled child per month or $150-400+/mo per center; these come partly from competitors ([Capterra](https://www.capterra.com/p/144060/brightwheel/pricing/), [MyKidReports (competitor)](https://mykidreports.com/brightwheel-alternative-and-pricing)).
- **Ratings [3P]:** App Store 4.9 from 158K ratings ([App Store](https://apps.apple.com/us/app/brightwheel-child-care-app/id902823296)); Capterra 4.7 from 3,255 reviews; Trustpilot 1.6 from 304 reviews, the Trustpilot reviews being largely billing/payment disputes ([Capterra](https://www.capterra.com/p/144060/brightwheel/reviews/), [Trustpilot](https://nz.trustpilot.com/review/mybrightwheel.com)).
- **UX weaknesses [3P, anecdotal]:** web and app behave differently and messaging is "very confusing"; paying in-app is hard; there is no offline/print fallback during internet outages; slow video downloads; iPad date-picker regression making backdating entries harder; one director says it "distract[s] teachers" ([Trustpilot](https://nz.trustpilot.com/review/mybrightwheel.com), [Capterra reviews](https://www.capterra.com/p/144060/brightwheel/reviews/), [G2](https://g2.com/products/brightwheel/reviews), [App Store](https://apps.apple.com/us/app/brightwheel-child-care-app/id902823296)).
- **UX strengths [3P]:** "easy to learn"; parents read notifications more than paper notes ([Capterra reviews](https://www.capterra.com/p/144060/brightwheel/reviews/)).

#### Famly (Denmark/UK; also US)
- **Target:** nurseries/childcare settings, single site through groups of 10+ sites ([pricing](https://www.famly.co/pricing)).
- **Roles:** staff/practitioners, managers, parents (parents can add their own observations to the learning journey) ([child development](https://www.famly.co/platform/child-development)).
- **Core features:** child development/learning journeys (observations, photos, assessments, EYFS), daily logs, newsfeed/messaging, payments/invoicing, sign in/out, medication and accident forms, rotas, occupancy, safeguarding reports ([pricing](https://www.famly.co/pricing)).
- **AI:** **Sidekick** writing assistant: proofread, more professional, improve writing, polite, shorten, and "Descriptive" in observations. It can draft from an instruction and works in observations, assessments, two-year checks, newsfeed and messages. Staff only; **parents are not told staff used it** ([help center](https://help.famly.co/en/articles/9059315-sidekick), [Sidekick page](https://www.famly.co/sidekick)). Live translation is in the Professional tier ([pricing](https://www.famly.co/pricing)). Sidekick has been used ">1 million times" [V] ([AI principles](https://famly.co/blog/famlys-principles-building-ai)).
- **AI principles [V]:** suggestions not mandates, sparkle icon marks AI, users accept a data privacy agreement before use; a help article says user data is not used for training ([AI principles](https://famly.co/blog/famlys-principles-building-ai), [help](https://help.famly.co/en/articles/8177474-sidekick)).
- **Pricing (UK, excl. VAT, accessed 2026-11-28):** Foundation **£79/mo**, Premium **£159/mo**, Professional **£209/mo**, Custom for 10+ sites (cross-site analytics, SSO, white-label, API) ([famly.co/pricing](https://www.famly.co/pricing)).
- **Reviews:** Capterra and App Store pages blocked the fetcher (unknown).

#### Lillio (formerly HiMama; Canada/US)
- **Target:** home-based providers, centers, multi-site, enterprise ([lillio.com](https://www.lillio.com/)).
- **Roles:** owners/directors, educators, families ([lillio.com](https://www.lillio.com/)).
- **Core features:** attendance, auto-created daily report at check-in, menu auto-populates into daily reports, learning/milestone tags, standards-aligned curriculum (Lillio Learning), billing, registration/waitlist, Lillio Academy PD courses ([lillio.com](https://www.lillio.com/), [daily reports blog](https://www.lillio.com/blog/10-time-saving-features-with-lillio-daily-reports)).
- **AI:** none found on the official site or in reviews (as of 2026-11-28).
- **Pricing:** not public in the US; Canada reportedly per-child/month; a competitor estimates $150-300/mo for 40 children ([G2](https://www.g2.com/products/himama/pricing), [PebbleDesk (competitor)](https://pebbledesk.pages.dev/compare/pricing/lillio)).
- **UX [3P]:** reviewers praise quick daily/weekly reports and learning tags but want better reporting/analytics; one complains of "no notification when a note was posted" ([Capterra reviews](https://capterra.com/p/134048/HiMama-Preschool-Child-Care-App/reviews/), [TrustRadius](https://www.trustradius.com/products/lillio/details)).

#### Storypark (New Zealand/Australia; also US/CA)
- **Target:** early learning services; claims 11,850+ services [V] ([Storypark blog](https://www.storypark.com/blog/introducing-storypark-ai-carefully-considered-tools-for-ece)).
- **Roles:** educators, leaders/managers, families (free); multi-site/enterprise with centralized reporting ([pricing](https://www.storypark.com/pricing)).
- **Core features:** portfolios/learning stories, daily routines, observations, curriculum/philosophy tagging, planning, incident reporting, attendance ([pricing](https://www.storypark.com/pricing)).
- **AI (Storypark Assist) [V]:** spelling/grammar that preserves children's quoted words; translation (launched with 6 languages); story review in two sections ("Reflect on the learning", "Future opportunities and possibilities"); first-draft generation; voice notes with transcripts; a learning-tag suggestion prototype; and "Summary of Learning", built **only** from stories/notes the educator links: "it won't create observations from nothing" ([blog](https://www.storypark.com/blog/introducing-storypark-ai-carefully-considered-tools-for-ece), [Storypark Assist](https://www.storypark.com/lp/ai-at-storypark), [help: draft with AI](https://help.storypark.com/en/articles/13431968-educators-draft-with-ai)).
- **AI data handling [V], the most transparent found:** LLMs from OpenAI and Anthropic (US servers) plus AWS Bedrock (Sydney); no training on customer data; partners may retain up to 30 days for abuse monitoring. Data is **not fully anonymised**: the child's first name, age and gender plus the selected stories are sent, while images, videos, PDFs and comments are not. AI is an admin-controlled add-on with a 7-day trial; no per-child opt-out is mentioned ([Storypark Assist fact sheet](http://help.storypark.com/en/articles/10114616-storypark-assist-fact-sheet)).
- **Pricing (accessed 2026-11-28):** from **US$1.59/child/month** (Documentation tier, AI as add-on); AU$1.79/child/month prepaid annually; families free ([storypark.com/pricing](https://www.storypark.com/pricing), [AU pricing](https://www.storypark.com/au/pricing)).
- **Numbers:** no time-saved figure published ([blog](https://www.storypark.com/blog/introducing-storypark-ai-carefully-considered-tools-for-ece)).

#### Procare (US)
- **Target:** US childcare; claims 40,000+ businesses [V] ([press release](https://www.procaresoftware.com/about-us/press-room/procare-solutions-launches-roomrunner-the-first-ai-powered-enrollment-planning-tool-for-child-care-centers/)).
- **Features:** attendance, tuition billing, subsidy documentation, parent communication ([G2 discussion](https://www.g2.com/discussions/what-is-the-best-child-care-software-for-reducing-administrative-work)).
- **AI [V]:** RoomRunner (May 2026) is AI enrollment planning that forecasts up to 12 months, at no extra cost. The roadmap mentions "agentic capabilities" for admin tasks ([press release](https://www.procaresoftware.com/about-us/press-room/procare-solutions-launches-roomrunner-the-first-ai-powered-enrollment-planning-tool-for-child-care-centers/), [AI dev post](https://www.procaresoftware.com/about-us/press-room/ai-is-changing-how-procare-builds-software-heres-what-that-looks-like/)). Brightwheel says Procare acquired Playground and its "Camber" assistant, which is a competitor's characterisation ([brightwheel blog](https://mybrightwheel.com/blog/ai-in-childcare-management)).
- **Pricing:** unknown.

#### Educa (NZ/AU/UK)
- **Features:** learning documentation, family sharing, pre-loaded early childhood frameworks ([educa.com.au](https://educa.com.au)).
- **AI [V]:** "Educa Assist": writing fine-tuning, validation, translation; "AI partners do not use your Educa data to train their public models" ([Educa Assist](https://geteduca.com/?p=44545)).
- **Pricing:** unknown.

#### Tadpoles (US)
- **Features:** daily reports, attendance, lesson planning, photo sharing. **AI:** none documented (G2 shows "not enough data") ([G2 compare](https://www.g2.com/compare/tadpoles-vs-brightwheel), [Capterra](https://www.capterra.com/p/118895/Childcare/)).
- **Pricing:** from $25/month ([Software Advice](https://www.softwareadvice.com/child-care/tadpoles-profile/)).
- **Reviews [3P]:** Capterra 4.4 from 83 reviews; "great beginner software, but we outgrew it" ([Capterra reviews](https://www.capterra.com/p/118895/Childcare/reviews/)).

#### Kidizz (France)
- **Features:** parent-facing news feed, menus, calendar, photo albums, documents, messaging; free for parents; operator-branded variants for crèche groups and a département ([App Store](https://apps.apple.com/us/app/kidizz/id727118807), [Ma crèche & Vous](https://apps.apple.com/us/app/id1604205684)).
- **AI:** none found.
- **Reviews [3P]:** slow photo/text download; notifications "late or not at all" ([App Store](https://apps.apple.com/us/app/kidizz/id727118807)).

#### AI-first newcomers (for context)
- **illumine.** Its "AI daily report" turns teacher photos into a per-child daily story. Claims [V]: "reclaim over 10 hours weekly", "3x faster" end-of-day reporting, 500+ educators; the feature is pre-order ([illumine](https://illumine.app/ai-daily-report)).
- **Ovivio (UK).** "Bloom" AI assistant improves wording of observations and daily diary entries, free in all packages; "nothing is shared with Bloom other than what you've written" [V] ([Ovivio](https://ovivio.com/uk/features/care/ai-observations/)).
- **Others.** TeachScribe offers voice-powered AI observational assessment (UK) ([BESA](https://www.besa.org.uk/supplier/teachscribe-ltd)). KinderNotes removes student names before sending to AI ([KinderNotes](https://sites.google.com/view/kindernotes)).

---

## A2. Feature comparison table

Legend: ✔ = documented on official/store page; ✘ = not found; ~ = partial / coming soon / add-on; ? = unknown.

| Feature | Minik İz | Minnak | Okulum Mobil | Minimini | Kreş Cepte | Kinderpedia | Brightwheel | Famly | Lillio | Storypark | Procare | Tadpoles |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Daily log (meal/sleep) | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ? | ✔ |
| Photo/video gallery | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ? | ✔ |
| Per-child photo consent | ~ (forms) | ✔ | ~ (forms) | ~ | ? | ? | ? | ~ (custom permissions) | ? | ? | ? | ? |
| Messaging | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ~ | ✔ | ? |
| Announcements | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ? | ✔ | ? |
| Attendance | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| Medication tracking | ✔ | ✔ | ✔ | ? | ✔ | ✔ (medical) | ? | ✔ (Premium) | ? | ? | ? | ? |
| Development/observations | ✔ (MEB, EDE) | ~ (soon) | ~ | ✔ | ~ | ✔ | ~ | ✔ | ✔ (tags) | ✔ (core) | ? | ~ |
| Curriculum/plan delivery | ✔ (weekly plan) | ✘ | ✘ | ✔ (monthly program) | ✘ | ✔ | ? | ✔ (custom curriculums) | ✔ (Lillio Learning) | ✔ (planning) | ? | ✔ |
| Billing/dues | ✔ | ✘ | ? | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ~ | ✔ | ? |
| Multi-branch / HQ view | ~ (super admin, not shown) | ✔ | ? | ~ (paid tier) | ✘ | ✔ | ~ (per site) | ✔ (10+ sites) | ✔ | ✔ | ✔ | ? |
| AI: message polish | ✔ | ✘ | ✘ | ✘ | ✘ | ✔ | ✘ | ✔ | ✘ | ✔ | ✘ | ✘ |
| AI: report/observation draft | ✔ (weekly + year-end) | ✘ | ✘ | ✘ | ✘ | ✔ (summaries) | ✘ (teacher AI "soon") | ✔ (draft on instruction) | ✘ | ✔ (draft + Summary of Learning) | ✘ | ✘ |
| AI: voice input | ✘ | ✘ | ✘ | ✘ | ✘ | ~ (soon) | ✘ | ✘ | ✘ | ✔ (voice notes) | ✘ | ✘ |
| AI: admin Q&A / analytics | ✘ | ✘ | ✘ | ~ (charts) | ✘ | ~ (soon) | ✔ | ✘ | ✘ | ✘ | ✔ (enrollment) | ✘ |
| AI: translation | ✘ | ✘ | ✘ | ✘ | ✘ | ? | ✘ | ✔ (Pro tier) | ✘ | ✔ | ✘ | ✘ |
| Parent-facing AI guidance | ✘ | ✘ | ✘ | ✘ | ✘ | ~ (soon) | ✘ | ✘ | ✘ | ✘ | ✘ | ✘ |
| Public pricing | ✘ | ✔ | ✘ | ✔ (Standard) | ✔ (IAP) | ✘ (3P only) | ✘ | ✔ | ✘ | ✔ | ✘ | ✔ (3P) |

Sources: per-product sections above.

---

## A3. Answers to vision §10 questions (evidence only)

**1. Which features are common?**
Every product reviewed has the same "table stakes" set: attendance, daily log (meal/sleep/mood), photo/video sharing, parent messaging, announcements. Most also have medication and billing/dues (see table A2). In Turkey, dues (aidat), bus (servis) tracking and "pickup / okula geliyorum" notices are notably common ([Minik Bulut](https://minikbulut.com/), [Mod Anaokulu](https://apps.apple.com/uy/app/mod-anaokulu/id1446409840), [Mobil Kreş](https://apps.apple.com/tr/app/mobil-kre%C5%9F/id1076259122?l=tr), [Minimini](https://miniminiokul.com/anaokulu-yonetim-yazilimi/)).

**2. Where do teachers spend the most time?**
- No independent time-and-motion study of preschool app usage was found.
- **Paperwork in general (UK, Early Years Alliance) [3P]:**
  - 78% of practitioners (n=2,039, 2018) said paperwork/admin is a regular source of stress ([EYA Minds Matter](https://childcarecanada.org/sites/default/files/2018_minds_matter_report_pre-school_learning_alliance.pdf)).
  - 84% (n=1,261, 2019) believed they produce more paperwork than the statutory framework requires ([Nursery World](https://www.nurseryworld.co.uk/news/article/early-years-practitioners-doing-more-paperwork-than-necessary)).
  - 70% did extra paperwork "in case" Ofsted asked ([Nursery World](https://www.nurseryworld.co.uk/news/article/early-years-practitioners-doing-more-paperwork-than-necessary)).
- **Where vendors aim their writing AI:** observations, learning stories, progress summaries and messages (Famly, Storypark, Kinderpedia, Ovivio, Minik İz). This implies, but does not prove, that documentation writing is the perceived time sink.
- **In Turkey:** the formal development report is rubric-based in e-Okul, for the kazanımlar in the monthly plan ([MEB guide](https://tegm.meb.gov.tr/meb_iys_dosyalar/2025_05/30110555_gelisimraporu1.pdf)).
- Teacher time share by task: **unknown**.

**3. What do parents value most?**
- No independent ranked parent survey was found.
- **Vendor survey claims [V]:**
  - 76% of parents expect weekly communication, and 42% want milestone updates (photos, naps, meals) several times a week ([LineLeader blog](https://blog.lineleader.com/digital-communication-in-childcare-the-role-of-software-in-boosting-parent-satisfaction)).
  - 95% of brightwheel users say the app improves family communication ([brightwheel, via search excerpt](https://mybrightwheel.com/blog/early-childhood-education-software)).
- **Review evidence [3P, anecdotal]:** parents repeatedly praise daily notifications, daily reports and photos ([Capterra parent reviews](https://www.capterra.com/p/179039/Parent/reviews/)).
- This matches vision §4: the gallery, daily log and messages are what actually gets used.

**4. Recurring usability problems [3P, anecdotal]**
- **Notifications late, missing or absent:** Kidizz, and Lillio "no notification when a note was posted" ([Kidizz](https://apps.apple.com/us/app/kidizz/id727118807), [Lillio Capterra](https://capterra.com/p/134048/HiMama-Preschool-Child-Care-App/reviews/)).
- **Slow media downloads:** brightwheel video, Kidizz photos ([G2](https://g2.com/products/brightwheel/reviews), [Kidizz](https://apps.apple.com/us/app/kidizz/id727118807)).
- **Inconsistent web vs mobile, confusing messaging:** brightwheel ([Trustpilot](https://nz.trustpilot.com/review/mybrightwheel.com)).
- **No offline fallback:** brightwheel ([Capterra](https://www.capterra.com/p/144060/brightwheel/reviews/)).
- **Update regressions** affecting time-entry/backdating: brightwheel ([App Store](https://apps.apple.com/us/app/brightwheel-child-care-app/id902823296)).
- **Billing/payment friction:** brightwheel Trustpilot 1.6 ([Trustpilot](https://nz.trustpilot.com/review/mybrightwheel.com)).
- **"Outgrew it" / limited reporting:** Tadpoles, Lillio ([Tadpoles Capterra](https://www.capterra.com/p/118895/Childcare/reviews/), [TrustRadius](https://www.trustradius.com/products/lillio/details)).
- **Turkish-specific review evidence is thin.** Most Turkish apps have very few store ratings, e.g. Kreş Cepte has 8 ([App Store](https://apps.apple.com/tr/app/id6751167449)). No Şikayetvar or Ekşi Sözlük threads specifically about preschool apps were found; Şikayetvar preschool complaints are about fees and school communication, not software ([Şikayetvar özel anaokulu](https://www.sikayetvar.com/milli-egitim-bakanligi/anaokulu/ozel-anaokulu)).

**5. Where does AI give measurable benefit? (all published numbers found)**

| Claim | Source | Type |
|---|---|---|
| 6-9 h/week saved per teacher (platform), ~2 h/week extra from AI | [Kinderpedia AI](https://www.kinderpedia.co/en/features/kinderpedia-ai) | Vendor claim, no methodology |
| "Reclaim over 10 hours weekly", "3x faster" daily reporting | [illumine](https://illumine.app/ai-daily-report) | Vendor claim, product is pre-order |
| ~20 h/month saved (platform, not AI) | [brightwheel](https://mybrightwheel.com/preschools/entering-reports-manually-into-a-system/) | Vendor claim |
| Sidekick used >1 million times | [Famly](https://famly.co/blog/famlys-principles-building-ai) | Vendor usage stat, not benefit |
| ~2,000 schools in AI pilot | [brightwheel](https://mybrightwheel.com/blog/ai-in-childcare-management) | Vendor usage stat |
| 29% of US public pre-K teachers used gen-AI for work; 9% weekly; 81% believe ed-tech can reduce admin time | RAND survey, cited by [brightwheel](https://mybrightwheel.com/blog/ai-in-childcare-management) | Third-party survey (secondary citation) |

**No independent, measured study of AI time savings in preschool documentation was found.** Storypark and brightwheel publish no time figures.

**6. Real differentiation opportunities:** see Part B.

## A4. Privacy / consent handling (where visible)

- **Storypark.** Most explicit of all vendors: providers, regions and retention are named; no training; but the child's first name, age and gender are sent to US LLMs ([fact sheet](http://help.storypark.com/en/articles/10114616-storypark-assist-fact-sheet)).
- **Famly.** Users must accept a privacy agreement before using AI; no training on user data; **parents get no indication** that AI was used ([help](https://help.famly.co/en/articles/9059315-sidekick), [principles](https://famly.co/blog/famlys-principles-building-ai)).
- **Brightwheel.** AI is scoped to permitted data per program, does not act autonomously, is labelled "AI" and is web only ([AI assistant](https://mybrightwheel.com/ai-assistant/)).
- **Educa / Ovivio.** No training on data; only the written text is sent ([Educa Assist](https://geteduca.com/?p=44545), [Ovivio](https://ovivio.com/uk/features/care/ai-observations/)).
- **Kinderpedia.** "GDPR-compliant" with no AI data detail ([Kinderpedia AI](https://www.kinderpedia.co/en/features/kinderpedia-ai)).
- **Turkish vendors:**
  - Minnak: per-child photo consent enforced, KVKK templates, DPA ([minnak.app](https://www.minnak.app/)).
  - Okulum Mobil: per-school isolation, KVKK request channel, 30-day SLA ([okulummobil.com.tr](https://okulummobil.com.tr/)).
  - Minik Bulut: claims "%100 KVKK uyumlu" with isolated data ([minikbulut.com](https://minikbulut.com/)).
  - Minik İz: uses Gemini but states nothing on cross-border transfer or AI data handling ([minikiz.com.tr](https://minikiz.com.tr/)).
- **KVKK context [3P]:**
  - Cross-border transfer rules changed by Law 7499, in force 1 June 2024. Standard contracts must be notified to the Authority; explicit-consent-based transfer was accepted only during a transition until 1 Sept 2024 ([KVKK yurt dışı aktarım](https://www.kvkk.gov.tr/Icerik/2053/Yurtdisina-Aktarim), [KVKK SCC notification module](https://www.kvkk.gov.tr/Icerik/8043/Standart-Sozlesme-Bildirim-Modulu-Hakkinda-Kamuoyu-Duyurusu), [Erdem & Erdem](https://www.erdem-erdem.av.tr/bilgi-bankasi/kisisel-verilerin-korunmasi-kanununda-neler-degisti)).
  - Kurul decision 2021/572 concerned a school's use of a child's photos under a signed parental consent form ([KVKK 2021/572](https://kvkk.gov.tr/Icerik/7118/2021-572)).
  - Decision 2022/776 concerned using a child's data for commercial promotion without parental consent ([KVKK 2022/776](https://www.kvkk.gov.tr/Icerik/7572/2022-776)).
  - The Authority has published guidance for parents on children using AI tools ([KVKK](https://www.kvkk.gov.tr/Icerik/8580/yapay-zeka-araclari-kullanan-cocuklar-icin-ebeveynlere-yonelik-tavsiyeler)).
  - A KVKK guideline specific to preschool apps: **unknown / not found**.

---

# PART B: OUR INTERPRETATION / OPPORTUNITIES (proposals, not verified facts)

## B1. What the evidence implies

1. **Table stakes are commoditised and cheap in Turkey.** Minnak charges ₺399/student/year, Minimini 20 TL/user/month, Kreş Cepte ₺1,999/month per school. AL KIDS cannot win on daily log + gallery + messages alone; it can only win if those are *better* (faster, more reliable) and the AI layer saves real time.
2. **AI in this market is mostly "polish my text".** Only Storypark (Summary of Learning from linked notes), Kinderpedia (progress summaries) and Minik İz (weekly/year-end text via Gemini) go further, to *synthesis from accumulated observations*. Only Storypark publicly commits that AI "won't create observations from nothing". Nobody publishes measured, independent time savings.
3. **Minik İz is the closest Turkish competitor to the AL KIDS vision.** It already has MEB kazanım entries, EDE observations, weekly AI report text, a year-end report, a weekly education plan and consent forms. AL KIDS's differentiation must therefore be in *quality, trust and workflow*, not in "having AI".
4. **The MEB domains differ from the vision's §5.5 domains.** MEB's four domains are bilişsel / sosyal-duygusal ve değerler / dil / fiziksel ve sağlık, and the official report is a 4-level rubric in e-Okul. The vision lists social-emotional / STEM / early literacy / language. The academy's template must be reconciled with MEB, or teachers will double-enter.
5. **The multi-branch "Academy" role is under-served in Turkey.** Minnak has a cross-branch owner summary; Minik İz has a hidden super admin. No Turkish product found offers academy-authored plans pushed to branches plus report review/approval workflows. Globally only enterprise tiers (Famly Custom, Storypark Enterprise, Kinderpedia for chains) approach this.

## B2. Top unmet needs (ranked)

1. **Observation-to-report pipeline with traceability.** Teachers capture short or voice notes during the day. The AI drafts the daily parent report and, monthly, a development report where *every sentence links to source observations*, flags "insufficient data" per domain, and maps to MEB kazanım levels. No competitor shows sentence-level source linking; Storypark comes closest with "no invented observations".
2. **No double entry with e-Okul.** Produce the e-Okul rubric ratings (4 levels per kazanım covered in the monthly plan) as a pre-filled checklist the teacher confirms, plus the "Genel Değerlendirme" text. This needs verification: whether direct e-Okul integration is possible (likely not; manual copy-ready output is the realistic MVP), and which institutions (MEB anaokulu vs. kreş under other licensing) actually use e-Okul.
3. **Academy → branch → teacher plan delivery and report review loop.** The academy publishes daily/weekly plans with reminders; teachers mark activities done; monthly reports route to the academy for feedback/revision. This is absent in Turkish competitors and is the vision's natural moat for chains/franchises.
4. **Trustworthy, KVKK-explicit AI.** Publish exactly what goes to which model and region, pseudonymise child names before LLM calls (KinderNotes does this; Storypark does not), no training, a cross-border transfer basis under the post-2024 KVKK regime, per-child consent for photos *and* AI processing, and "AI-assisted" labelling visible to parents (Famly does not tell parents). This is a sales argument for privacy-anxious Turkish parents and schools.
5. **Reliability basics that competitors fail on:** guaranteed notifications, fast media, offline capture with later sync, and **no character limit** on daily notes (vision §4 pain). Low glamour, but these are the most frequent complaints found.

Also worth considering (lower priority): parent-facing weekly home-activity suggestions grounded in school observations. No competitor offers this today; it is closest to MEB's auto-generated "öneriler" in e-Okul. It needs strict no-diagnosis guardrails.

## B3. Positioning hypothesis (to validate)
"The AI-assisted documentation and academy platform for Turkish preschool chains": MEB-aligned, KVKK-transparent, with teacher time saved *measured in the pilot* (e.g. minutes per daily report and per monthly report, before vs. after). Since no competitor publishes independent numbers, a credible pilot measurement would itself be a differentiator.

---

## C. Research gaps / limitations
- **Minik İz:** store ratings, install count, pricing and real user feedback are unknown (Play Store page did not render).
- **Reviews:** Capterra review pages (Famly, Storypark, Kinderpedia) and several App Store pages returned 403/429; review findings rely on search-result excerpts and are anecdotal and small-sample.
- **Turkish user complaints:** no Şikayetvar or Ekşi Sözlük content specific to preschool *apps* was found; Turkish complaint data is effectively missing. Direct teacher/parent interviews are needed.
- **Pricing:** brightwheel, Lillio, Kinderpedia, Famly AI add-on details, Okulum Mobil, Minik İz and Minik Bulut prices are not public or not retrieved.
- **Seesaw:** not researched (primarily K-12 portfolio, low relevance).
- **Kindertales:** no relevant result found.
- **Studies:** no independent study of teacher time by task, or of measured AI time savings, in early childhood.
- **MEB statistics:** taken from a search summary of the MEB press release (page not fetched directly); the private-preschool count is not broken out.
- **e-Okul scope:** whether e-Okul development reporting applies to kreş/gündüz bakımevi (as opposed to MEB anaokulları) is not verified.

## D. Sources (all accessed 2026-11-28)

Turkish products and context
- https://minikiz.com.tr/
- https://play.google.com/store/apps/details?id=com.irfansural.minikiz
- https://apps.apple.com/app/minik-i-z/id6768801839
- https://www.minnak.app/
- https://okulummobil.com.tr/
- https://minikbulut.com/
- https://miniminiokul.com/anaokulu-yonetim-yazilimi/
- https://apps.apple.com/tr/app/id6751167449 (Kreş Cepte)
- https://apps.apple.com/tr/app/i-lkg%C3%BCn-anaokulu/id1385144922
- https://apps.apple.com/uy/app/mod-anaokulu/id1446409840
- https://apps.apple.com/tr/app/mobil-kre%C5%9F/id1076259122?l=tr
- https://apps.apple.com/us/app/e-kres/id1171107576
- https://apps.apple.com/us/app/power-kids-anaokulu-ve-kre%C5%9F/id1435602243
- https://apps.apple.com/us/app/id1445434044
- https://apps.apple.com/tr/app/okul-cep/id1076103048
- https://apps.apple.com/tr/app/twigsee/id1478569576?l=tr
- https://www.twigsee.com/en/about-application/
- https://tegm.meb.gov.tr/meb_iys_dosyalar/2025_05/30110555_gelisimraporu1.pdf
- https://meb.gov.tr/2024-2025-orgun-egitim-istatistikleri-aciklandi//haber/38473/tr
- https://www.meb.gov.tr/20252026orgunegitimistatistikleriaciklandi/haber/42058/tr
- https://www.sikayetvar.com/milli-egitim-bakanligi/anaokulu/ozel-anaokulu
- https://www.kvkk.gov.tr/Icerik/2053/Yurtdisina-Aktarim
- https://www.kvkk.gov.tr/Icerik/8043/Standart-Sozlesme-Bildirim-Modulu-Hakkinda-Kamuoyu-Duyurusu
- https://www.erdem-erdem.av.tr/bilgi-bankasi/kisisel-verilerin-korunmasi-kanununda-neler-degisti
- https://kvkk.gov.tr/Icerik/7118/2021-572
- https://www.kvkk.gov.tr/Icerik/7572/2022-776
- https://www.kvkk.gov.tr/Icerik/8580/yapay-zeka-araclari-kullanan-cocuklar-icin-ebeveynlere-yonelik-tavsiyeler

Global products
- https://www.kinderpedia.co/en/
- https://www.kinderpedia.co/en/features/kinderpedia-ai
- https://www.kinderpedia.co/en/features/progress-monitoring
- https://www.capterra.com/p/174857/KINDERPEDIA/pricing/
- https://zoftwarehub.com/products/kinderpedia/pricing
- https://mybrightwheel.com/ai-assistant/
- https://mybrightwheel.com/blog/ai-in-childcare-management
- https://mybrightwheel.com/back-to-school-2026/
- https://mybrightwheel.com/preschool-daily-report/
- https://mybrightwheel.com/preschools/entering-reports-manually-into-a-system/
- https://www.capterra.com/p/144060/brightwheel/pricing/
- https://www.capterra.com/p/144060/brightwheel/reviews/
- https://nz.trustpilot.com/review/mybrightwheel.com
- https://g2.com/products/brightwheel/reviews
- https://apps.apple.com/us/app/brightwheel-child-care-app/id902823296
- https://mykidreports.com/brightwheel-alternative-and-pricing
- https://www.famly.co/pricing
- https://www.famly.co/platform/child-development
- https://www.famly.co/sidekick
- https://help.famly.co/en/articles/9059315-sidekick
- https://help.famly.co/en/articles/8177474-sidekick
- https://famly.co/blog/famlys-principles-building-ai
- https://www.lillio.com/
- https://www.lillio.com/blog/10-time-saving-features-with-lillio-daily-reports
- https://capterra.com/p/134048/HiMama-Preschool-Child-Care-App/reviews/
- https://www.trustradius.com/products/lillio/details
- https://www.g2.com/products/himama/pricing
- https://pebbledesk.pages.dev/compare/pricing/lillio
- https://www.storypark.com/pricing
- https://www.storypark.com/au/pricing
- https://www.storypark.com/blog/introducing-storypark-ai-carefully-considered-tools-for-ece
- https://www.storypark.com/lp/ai-at-storypark
- https://help.storypark.com/en/articles/13431968-educators-draft-with-ai
- http://help.storypark.com/en/articles/10114616-storypark-assist-fact-sheet
- https://www.procaresoftware.com/about-us/press-room/procare-solutions-launches-roomrunner-the-first-ai-powered-enrollment-planning-tool-for-child-care-centers/
- https://www.procaresoftware.com/about-us/press-room/ai-is-changing-how-procare-builds-software-heres-what-that-looks-like/
- https://www.g2.com/discussions/what-is-the-best-child-care-software-for-reducing-administrative-work
- https://educa.com.au
- https://geteduca.com/?p=44545
- https://www.capterra.com/p/118895/Childcare/
- https://www.capterra.com/p/118895/Childcare/reviews/
- https://www.softwareadvice.com/child-care/tadpoles-profile/
- https://www.g2.com/compare/tadpoles-vs-brightwheel
- https://apps.apple.com/us/app/kidizz/id727118807
- https://apps.apple.com/us/app/id1604205684
- https://illumine.app/ai-daily-report
- https://ovivio.com/uk/features/care/ai-observations/
- https://www.besa.org.uk/supplier/teachscribe-ltd
- https://sites.google.com/view/kindernotes

Workload / parent surveys
- https://childcarecanada.org/sites/default/files/2018_minds_matter_report_pre-school_learning_alliance.pdf
- https://www.nurseryworld.co.uk/news/article/early-years-practitioners-doing-more-paperwork-than-necessary
- https://blog.lineleader.com/digital-communication-in-childcare-the-role-of-software-in-boosting-parent-satisfaction
- https://www.capterra.com/p/179039/Parent/reviews/
