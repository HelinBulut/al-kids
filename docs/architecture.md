# AL KIDS — MVP Mimarisi

Durum: Taslak, revizyon 3 (2026-11-26). Revizyon 3'te Product Owner'ın kesinleştirdiği iş kuralları işlendi (§6, `docs/decisions.md` "PO kararları"). Kararların kısa kayıtları: `docs/decisions.md`.

İlke: Tek geliştirici, minimum kod. Ayrı bir backend yok; iş Supabase'in yönetilen özellikleriyle yapılıyor (Postgres + RLS, RPC, pg_cron, Auth, Storage, Edge Functions). Sadece iki istemci var: mobil uygulama ve web paneli.

**Belirsiz erişimler için genel kural:** İş kurallarında tanımlanmamış her erişim RLS'te **varsayılan olarak kapalıdır**. Karar verilince policy eklenir. Bu bir iş kuralı varsayımı değil, güvenli varsayılandır. Bekleyen kararlar §12'de.

---

## 1. Özet mimari

```
 ┌────────────────────────┐      ┌──────────────────────────────────────┐
 │ Mobil (Expo / RN)      │      │ Web Panel (Next.js)                  │
 │ Veli, Öğretmen         │      │ Yönetim, Onaycı (Akademi), Super Adm.│
 └──────────┬─────────────┘      └───────────────┬──────────────────────┘
            │  supabase-js (anon key + kullanıcı JWT'si)  │
            └──────────────────┬──────────────────────────┘
                               ▼
 ┌────────────────────────────────────────────────────────────────────┐
 │ Supabase (tek proje, AB bölgesi)                                   │
 │  Auth                                                              │
 │  Postgres + RLS (school_id izolasyonu, report_approvers ataması)   │
 │    RPC transition_reports()   ← kullanıcı kaynaklı tüm geçişler    │
 │    pg_cron → publish_due_reports() ← zamanlanmış yayın (API'ye     │
 │                                       kapalı)                      │
 │    report_events (append-only geçmiş)                              │
 │  Storage (private bucket, yol: {school_id}/...)                    │
 │  Edge Functions:                                                   │
 │    invite-user      (service role, yalnızca davet)                 │
 │    ai-report-draft ─► LLM API (kullanıcı JWT'siyle; DB'ye yazmaz)  │
 │    send-push       ─► Expo Push Service                            │
 └────────────────────────────────────────────────────────────────────┘
```

Toplam dış servis: Supabase, Vercel, Expo/EAS, bir LLM sağlayıcısı. **Yeni servis eklenmedi.** pg_cron, Supabase'in hazır Postgres eklentisidir.

| Servis / bileşen | Neden gerekli | Olmadan olur mu |
|---|---|---|
| Supabase | DB, auth, dosya, RLS, RPC ve sunucu fonksiyonları tek yerde. | Hayır. Olmazsa kendi backend'imizi yazmamız gerekir. |
| pg_cron (Supabase içinde) | Belirlenen tarihte gerçek bir `published` geçişi yapar, geçmişe kayıt düşer, eski versiyonu kaldırır. | Yalnızca RLS'te tarih koşuluyla görünürlük de olur, ama geçmişe "yayınlandı" kaydı düşmez ve versiyon değişimi atomik olmaz (§6.4). |
| Vercel | Next.js hosting. | Olur (Netlify/Cloudflare), ama en az sürtünme burada. |
| Expo EAS | Build, OTA güncelleme, push. | Hayır. Olmazsa native altyapıyı elle kurmamız gerekir. |
| LLM API | Aylık rapor taslağı. | Olur. AI kapatılırsa öğretmen raporu elle yazar, akış aynı kalır. |

Bilerek eklenmeyenler: ayrı backend, workflow motoru, kuyruk, Redis, arama motoru, analitik SDK'sı, ödeme sağlayıcısı, "Akademi modülü" bayrağı (§5.2).

---

## 2. Mobil uygulama (Expo)

- **Kimler kullanır:** Veli ve Öğretmen. Tek uygulama; rol `memberships` tablosundan okunur ve `(parent)` / `(teacher)` sekme grupları gösterilir.
- **Hazır çözümler:** Expo Router, React Native Paper, `expo-notifications` + Expo Push Service, EAS Update (OTA), EAS Build, `expo-secure-store` (oturum).
- **Realtime:** Yalnızca mesaj ekranında kullanılır.
- **Medya:** `expo-image-picker` ile seçilir, `expo-image-manipulator` ile EXIF silinir, sonra private bucket'a yüklenir.
- **Bildirim metninde kişisel veri yer almaz.**

**Öğretmen ekranları:** sınıf, yoklama, günlük rapor (AI yok), duyuru, mesaj, fotoğraf, **gelişim gözlemi girişi**, **aylık rapor** (AI taslak, düzenle, gönder, düzeltme notlarını gör, yeni versiyon).

**Veli ekranları:** günlük rapor, duyuru, mesaj, fotoğraf, **yayınlanmış aylık rapor**.

---

## 3. Web paneli (Next.js)

- **Kimler kullanır:** Yönetim, Onaycı (Akademi veya yetkilendirilmiş okul yöneticisi), Super Admin. Tek uygulama; menüler kullanıcının **atamalarına** göre gösterilir (rol adına göre değil).
- **Hosting:** Vercel Pro (ücretli, onay gerekli). **UI:** shadcn/ui, Data Table (TanStack), react-hook-form + zod.
- **Auth:** `@supabase/ssr` ile cookie oturumu. İzolasyonu RLS sağlar; Next.js'te service role bulunmaz.
- **Yönetim:**
  - Sınıf, öğretmen ve çocuk kaydı; veli daveti ve eşleştirme; duyuru.
  - Kendi okulunun aylık raporlarının **salt okunur** listesi ve detayı.
- **Onaycı** (kullanıcının `report_approvers` satırı varsa görünür):
  - Atandığı okullar arasında filtreleme (okul, sınıf, dönem, durum).
  - Rapor detayı (paragraf başına kaynak gözlemler), öğrenci kimlik bilgileri ve gözlemleri.
  - "İncelendi" işareti, düzeltme notu, öğretmene geri gönderme, tekli onay, incelenmiş raporlar için toplu onay.
  - Onay geçmişi.
- **Super Admin:** okul oluşturma ve askıya alma, ilk Yönetim kullanıcısını davet, abonelik durumu, onaycı daveti ve ataması (atamayı kimin yapacağı → §12).

---

## 4. Veritabanı ve veri modeli

Platform tabloları (`schools`, `super_admins`) dışındaki her tabloda `school_id uuid not null` kolonu bulunur. Çocuğa bağlı tablolarda composite FK `(child_id, school_id)` vardır; başka okulun `school_id`'siyle satır yazılamaz.

| Tablo | Ana kolonlar | Not |
|---|---|---|
| `schools` | id, name, subscription_status, paid_until | Tenant. |
| `super_admins` | user_id | Platform yöneticisi. |
| `memberships` | user_id, school_id, role (`admin`/`teacher`/`parent`) | Okul içi roller. **Onay yetkisi vermez.** |
| `report_approvers` | user_id, school_id, granted_by, created_at; unique(user_id, school_id) | **Pedagojik onay yetkisi.** Akademi kullanıcısı da yetkilendirilmiş okul yöneticisi de buradan yetki alır. Bir kullanıcının birden çok satırı olabilir (çoklu okul). |
| `classes`, `class_teachers` | … school_id | |
| `children` | id, school_id, class_id, first_name, last_name, birth_date | Minimum alan. |
| `child_guardians` | child_id, user_id, school_id, relation, kvkk_consent_at, photo_consent_at | |
| `attendance`, `daily_reports`, `announcements`, `messages`, `media`, `push_tokens` | … school_id | Operasyonel tablolar. Aylık rapor akışının dışında. |
| `observations` | id, school_id, child_id, author_id, observed_on, body, domain (nullable) | Gelişim gözlemi. |
| `monthly_reports` | id, school_id, child_id, period, **version**, **supersedes_id**, status, content jsonb, created_by, submitted_by, reviewed_by, approved_by, approved_at, **publish_at**, published_at | **Satır = versiyon.** `unique(child_id, period, version)`. `content = [{ text, observation_ids[] }]`. |
| `report_events` | id, school_id, report_id, actor_id (null = sistem), action, from_status, to_status, note, content_snapshot, created_at | **Append-only**, tüm geçişleri kapsar. Düzeltme notları da burada tutulur. |
| `ai_usage` | school_id, user_id, report_id, created_at | Sayaç. İçerik tutulmaz. |
| `audit_log` | school_id, actor_id, table_name, row_id, action, at | `memberships`, `report_approvers`, `child_guardians`, `children` ve `media` yazmaları. İçerik tutulmaz. |

**Versiyonlama:**
- Yayınlanmış raporun düzeltilmesi = aynı `child_id`/`period` için `version + 1` olan yeni bir satır (`supersedes_id` = eski satır).
- Yeni versiyon baştan onay akışından geçer.
- Eski satır, yeni versiyon yayınlanınca `superseded` olur. Ne zaman `superseded` olacağı açık karar → §12 A2.
- Her `submit`'te içerik `report_events.content_snapshot`'a kopyalanır; aynı versiyon içindeki revizyon turları da geçmişte saklanır.

### RLS yardımcı fonksiyonları
`security definer`, `stable`, `search_path` sabit:
- `is_school_member(school_id, roles[])`, `is_super_admin()`, `is_guardian_of(child_id)`, `teaches_child(child_id)`.
- **`is_approver_for(school_id)`** → `report_approvers`'ta satır var mı ve okul askıda değil mi. **RLS ve RPC onay kararlarında rol adına değil yalnızca bu fonksiyona bakar.**

### Erişim kuralları (RLS)
- **Onaycı:** `classes`, `children`, `observations`, `monthly_reports` ve `report_events` tablolarında `is_approver_for(school_id)` olan satırları **yalnızca okuyabilir.** Öğrenci kimlik bilgileri maskelenmez (PO kararı 5). Yazma policy'si **hiçbir tabloda yoktur**; işlemleri yalnızca `transition_reports` RPC'siyle yapar. Mesaj, günlük rapor, yoklama, medya ve veli bilgisine erişimi yoktur.
- **Yönetim:** Operasyonel tablolarda tam yetkilidir. `monthly_reports` tablosunda kendi okulu için **yalnızca SELECT** yapabilir (PO kararı 4). `observations` ve `report_events` erişimi kapalıdır (→ §12).
- **Öğretmen:**
  - `observations`: kendi sınıfı için CRUD.
  - `monthly_reports`: INSERT yalnızca `status='draft' AND version=1`. UPDATE yalnızca `content` kolonunda (kolon düzeyi grant), yalnızca `teaches_child` ve `status in ('draft','revision_requested')` iken.
  - Kendi sınıfının `report_events` kayıtlarını okuyabilir.
- **Veli:** `monthly_reports` için policy `is_guardian_of(child_id) AND status = 'published' AND publish_at <= now()`. Yayınlanmamış veya yayın tarihi gelmemiş rapor **DB'den hiç dönmez.** Velinin `report_events` ve `observations` erişimi yoktur.
- **Super Admin:** okul metadata'sı, `memberships`, `report_approvers`, kullanım sayaçları. Çocuk verisi ve rapor içeriği kapalı (→ §12).
- **Append-only:** `report_events` tablosunda istemci için yazma policy'si yoktur. UPDATE/DELETE'i her zaman reddeden bir trigger da vardır; bu service role'ü de kapsar.

---

## 5. Kimlik doğrulama ve yetkilendirme

- **Supabase Auth**, public signup kapalı, yalnızca davetle kayıt.
  - Super Admin → okul, ilk Yönetim kullanıcısı, onaycılar.
  - Yönetim → öğretmen ve veli.
- `invite-user` Edge Function'ı çağıranın yetkisini kontrol eder.
- Giriş e-posta OTP ile. **MFA zorunlu:** Yönetim, onaycılar, Super Admin.
- Roller ve yetkiler tablolarda tutulur (JWT claim yok); iptal anında geçerli olur.

### 5.1 Roller
| Rol | Kapsam | Tutulduğu yer |
|---|---|---|
| Veli | Kendi çocukları | `memberships` (parent) + `child_guardians` |
| Öğretmen | Kendi sınıfları | `memberships` (teacher) + `class_teachers` |
| Yönetim | Tek okul, operasyonel | `memberships` (admin) |
| Akademi | Atandığı okullar (birden çok olabilir) | `report_approvers` (okul üyeliği yok) |
| Super Admin | Platform | `super_admins` |

### 5.2 Onay yetkisi rolden ayrıldı
- **Tek mekanizma `report_approvers` (user_id, school_id).** Akademi kullanıcısının okul ataması ile okul yöneticisine verilen onay yetkisi aynı tablodaki aynı satır türüdür. RLS ve RPC bu tabloya bakar.
- **"Akademi modülü açık/kapalı" bayrağı yok.** Bir okulda onaycı satırı olması yeterli: Akademi kullanıcısı atanırsa Akademi modeli, okul yöneticisi atanırsa okul içi model çalışır. Bayrak eklemek atama tablosuyla çelişebilecek ikinci bir doğruluk kaynağı yaratırdı; kod ve test yükü getirir, kazancı yoktur.
- **Yönetim rolü tek başına onay yetkisi vermez** (PO kararı 9). `transition_reports`, `memberships.role`'e hiç bakmaz.
- **Hem yönetici hem onaycı olan kullanıcı:**
  - Yönetici olarak raporları okur (SELECT).
  - Onaycı olarak `transition_reports` ile inceleme, not, revizyon ve onay işlemlerini yapar.
  - Hiçbir yoldan `content` düzenleyemez, çünkü içerik UPDATE policy'si yalnızca `teaches_child` koşuluna sahip öğretmene açıktır.
  - Yani salt okunur kuralı "içeriği değiştiremez" anlamında her durumda geçerlidir. Durum geçişleri içerik düzenlemesi değildir ve yalnızca onay yetkisinden gelir.
- **Akademi raporu düzenleyemez** (PO kararı 3): Onaycılar için `monthly_reports` üzerinde INSERT/UPDATE/DELETE policy'si yoktur. RPC'deki onaycı aksiyonları `content`'e dokunmaz.
- **Onay yetkisini kimin atayacağı açık karar (§12 A6).** Karar verilene kadar yalnızca Super Admin atar. **Risk:** Okul yönetimi atama yapabilirse kendine onay yetkisi vererek PO kararı 9'u fiilen aşabilir. Karar "okul yönetimi atar" olursa en az şu kontroller gerekir: kendine atama yasak (`grantee != auth.uid()`) ve her atama `audit_log`'a yazılır.

### 5.3 Yetki matrisi
O = izinli, — = kapalı, ? = açık karar (karar verilene kadar kapalı). "Onaycı" = `report_approvers` satırı olan kullanıcı (Akademi veya yetkilendirilmiş yönetici).

| İşlem / veri | Veli | Öğretmen | Yönetim (onaycı değil) | Onaycı | Super Admin |
|---|---|---|---|---|---|
| Sınıf, öğrenci kimlik bilgisi | Kendi çocuğu | Kendi sınıfı | Okulun tamamı | Atandığı okullar (maskesiz) | Yalnızca okul metadata'sı |
| Gelişim gözlemi gör | ? | Kendi sınıfı | ? | Atandığı okullar | — |
| Gözlem gir/düzenle | — | Kendi sınıfı | — | — | — |
| Rapor oluştur, AI taslak, içerik düzenle | — | Kendi sınıfı (draft/revision_requested) | — | **— (RLS)** | — |
| Akademiye gönder | — | O | — | — | — |
| İncelendi işaretle, not, revizyon iste | — | — | — | O | — |
| Onayla (tekli / incelenmişleri toplu) | — | — | **—** | O | — |
| Yayın tarihi belirle | — | ? | ? | ? | ? |
| Yayınla | Sistem (pg_cron), tarih gelince | | | | |
| Yeni versiyon başlat | — | ? (öneri: O) | — | ? | — |
| Raporları gör (tüm durumlar) | — | Kendi sınıfı | Okulun tamamı, salt okunur | Atandığı okullar | — |
| Yayınlanmış raporu gör | Kendi çocuğu, `publish_at <= now()` | Kendi sınıfı | O | O | — |
| Onay geçmişi | — | Kendi sınıfı | ? | Atandığı okullar | — |
| Mesaj, günlük rapor, yoklama, medya | Kendi çocuğu | Kendi sınıfı | Okulun tamamı | — | — |
| Okul ve abonelik yönetimi | — | — | — | — | O |
| Onay yetkisi atama | — | — | ? (risk: §5.2) | — | O |

---

## 6. Aylık rapor yaşam döngüsü

### 6.1 Durum makinesi
```
 [yeni v1] ─► draft ──submit──► submitted ──mark_reviewed──► reviewed
               ▲  (öğretmen        │   ▲                      │
               │   düzenler)       │   └── comment ───────────┤ (durum değişmez)
               │                   │                          │
               │   request_revision│         request_revision │
               │                   ▼                          │
               └─ submit ◄─ revision_requested ◄──────────────┘
                                                              │ approve
                                                              ▼ (tekli/toplu)
                                                          approved
                                                              │ schedule_publish
                                                              │ (publish_at)
                                                              ▼ pg_cron, publish_at <= now()
                                                          published
                                                              │ new_version
                                                              ▼
                              yeni satır v(n+1): draft ...  eski satır → superseded
                                                            (ne zaman: §12 A2)
```

Durumlar: `draft`, `submitted`, `reviewed`, `revision_requested`, `approved`, `published`, `superseded`.

### 6.2 Geçiş tablosu
Kullanıcı kaynaklı tüm geçişler `transition_reports(report_ids uuid[], action text, note text, publish_at timestamptz default null)` RPC'siyle yapılır. Her satır bir `report_events` kaydı bırakır.

| Durum → durum | Aksiyon | Kim | Kontrol |
|---|---|---|---|
| — → draft (v1) | INSERT | Öğretmen | `teaches_child`, `status='draft'`, `version=1`; aynı çocuk ve dönemde aktif rapor yok. |
| draft / revision_requested (değişmez) | içerik UPDATE | Öğretmen | RLS: `teaches_child` + durum. Bir geçiş değildir, event yazılmaz. |
| draft, revision_requested → submitted | `submit` | Öğretmen | `teaches_child`; `content_snapshot` kaydedilir. |
| submitted → reviewed | `mark_reviewed` | Onaycı | `is_approver_for`; `reviewed_by = auth.uid()`. |
| submitted, reviewed → aynı | `comment` | Onaycı | `is_approver_for`; not zorunlu. |
| submitted, reviewed → revision_requested | `request_revision` | Onaycı | `is_approver_for`; not zorunlu; `reviewed_by` temizlenir. |
| reviewed → approved | `approve` (1..100 rapor) | Onaycı | Her rapor için: `is_approver_for`, durum `reviewed` (**incelenmemiş rapor reddedilir**), inceleyen–onaylayan kuralı (§12 A4), kendi raporunu onaylama kuralı (§12 A5). Hepsi ya da hiçbiri. |
| approved → approved | `schedule_publish` | §12 A1 | `publish_at` gelecekte olmalı. |
| approved → published | `publish_due_reports()` | Sistem (pg_cron, 5–15 dakikada bir) | `publish_at <= now()`. Önceki versiyon gerekirse aynı transaction'da `superseded` olur. Event `actor_id = null`. |
| published → (yeni satır draft v+1) | `new_version` | §12 A3 (öneri: Öğretmen) | Yalnızca en güncel `published` versiyondan başlatılır. Eski satırın durumu §12 A2'ye göre değişir. |

- **Tekli onay da `reviewed` ister.** Detay ekranındaki akış: "İncelendi" işareti, ardından "Onayla". Böylece tek kural geçerli olur ve RPC'de özel durum yoktur.
- Geri çekme, onaylanmış ama yayınlanmamış raporu geri alma ve yayın tarihi değiştirme tanımlı değildir; karar verilene kadar kapalıdır (§12).

### 6.3 Zorunlu kılma
- `status`, `reviewed_by`, `approved_by`, `publish_at` ve `published_at` kolonlarında `authenticated` rolünün UPDATE yetkisi yoktur. Bir BEFORE UPDATE trigger'ı da RPC veya `publish_due_reports` dışından yapılan durum değişikliğini (transaction bayrağı yoksa) reddeder; bu service role'ü de kapsar.
- `transition_reports`:
  1. `auth.uid()` boşsa reddeder (service role / AI).
  2. Satırları `FOR UPDATE` ile kilitler.
  3. Her rapor için kapsam ve durum kontrolü yapar.
  4. Herhangi bir rapor hata verirse `raise` ile tüm işlem geri alınır ve hatalı ID'ler döner.
- `publish_due_reports()` için `anon`, `authenticated` ve `service_role` rollerinin EXECUTE yetkisi alınır; fonksiyon yalnızca pg_cron (postgres) üzerinden çalışır.
- **AI'nın onaylama veya yayınlama yolu yoktur:** `ai-report-draft` DB'ye yazmaz, service role kullanmaz ve RPC'yi çağırmaz.

### 6.4 Zamanlanmış yayın — öneri: pg_cron
**Öneri:** `pg_cron` ile 5–15 dakikada bir `publish_due_reports()` çalışır; buna ek olarak velinin RLS policy'sinde `publish_at <= now()` koşulu tutulur.

**Gerekçe:**
- Gerçek bir `published` geçişi olur. Böylece "tüm işlemler kayıt altında" kuralı yayın için de sağlanır.
- Eski versiyonun `superseded` olması yayınla aynı transaction'da yapılabilir.
- Yayın anında DB webhook'u veli bildirimi için kullanılabilir.

**Yalnızca RLS koşulunun eksiği:** Hiçbir durum değişmez; geçmişte yayın kaydı oluşmaz ve versiyon değişimini sorgu mantığına gömmek gerekir. RLS'teki tarih koşulu ise cron erken veya yanlış çalışsa bile velinin rapordan önce görmesini engelleyen ikinci kilit olarak kalır.

---

## 7. AI entegrasyonu

**Tek özellik: aylık rapor taslağı** (`ai-report-draft`). Günlük rapor ve duyuru için AI yok.

**Akış:**
1. Öğretmen `draft` veya `revision_requested` durumundaki raporda (yeni versiyonlar dahil) taslak ister.
2. Fonksiyon öğretmenin JWT'siyle o çocuğun o döneme ait gözlemlerini okur (RLS uygulanır).
3. LLM çağrılır ve çıktı doğrulanır.
4. Taslak istemciye döner. Öğretmen düzenler, kaydeder ve gönderir.

**AI DB'ye yazmaz ve durum değiştiremez.**

### "Gözleme dayanmayan bilgi eklememe" — yaklaşık sağlama
1. Bağlam yalnızca o çocuğun o dönemdeki gözlemlerinden oluşur; gözlemler `O1, O2, …` kısa kimlikleriyle gönderilir.
2. Yapılandırılmış çıktı: `[{ text, sources: [...] }]`. Kaynağı olmayan veya var olmayan bir gözleme atıf yapan paragraf `unsupported` olarak işaretlenir ve arayüzde vurgulanır.
3. Prompt kuralları: yalnızca verilen gözlemler kullanılır, tanısal veya tıbbi ifade kurulmaz, gözlemi olmayan alan için "gözlem yok" yazılır. Düşük temperature kullanılır. Gözlem yoksa üretim yapılmaz.
4. İnsan kontrolü: Öğretmen ve onaycı paragrafları kaynak gözlemleriyle yan yana görür. Onaysız rapor veliye ulaşamaz (RLS).

**Bu kural teknik olarak %100 garanti edilemez.** Kaynak referansı cümlenin gözleme sadık olduğunu kanıtlamaz. Asıl güvence iki aşamalı insan incelemesidir; arayüzde "AI taslağıdır, kaynaklarla karşılaştırın" uyarısı gösterilir.

**Minimizasyon:** LLM'e ad, soyad, doğum tarihi, fotoğraf ve okul adı gönderilmez (`{{child}}` maskesi kullanılır). İçerik loglanmaz; okul başına kota uygulanır. Sağlayıcı eğitimde kullanmama ve sıfır saklama şartlarını karşılamalı, DPA imzalamalıdır.

---

## 8. Abonelik / ödeme

MVP'de ödeme entegrasyonu yok, faturalama manuel. `subscription_status` ve `paid_until` alanlarını Super Admin günceller. `suspended` okulda onaycılar dahil herkesin erişimi RLS'te kapanır.

---

## 9. Güvenlik ve KVKK notları

- **Minimizasyon:** Ad, soyad, doğum tarihi ve sınıf tutulur. Gözlem ve raporlar hassas veri gibi korunur.
- **Okul dışından erişim:** Akademi kullanıcıları öğrenci kimliğine ve gözlemlerine maskesiz erişir. Veri işleme ilişkisi (veri sorumlusu / veri işleyen), sözleşme ve aydınlatma metni buna göre hazırlanmalıdır (→ §12 A7).
- **Rıza:** `kvkk_consent_at` ve `photo_consent_at` alanları var; metinleri hukukçu hazırlar.
- **Bölge:** Supabase AB (Frankfurt) ve LLM sağlayıcısı yurt dışı aktarım sayılır; KVKK süreci gerekir.
- **Storage:** Private bucket, `{school_id}/...` yolu, storage RLS, kısa ömürlü signed URL, dosya adında kişisel veri yok. Onaycıların medyaya erişimi yok.
- **Anahtarlar:** İstemcide yalnızca anon key bulunur. Service role yalnızca `invite-user`'da, LLM anahtarı yalnızca Edge secrets'ta.
- **Loglama:** Kişisel veri, gözlem, prompt ve rapor içeriği loglanmaz. URL'lerde yalnızca uuid bulunur. Analitik yok.
- **İz kaydı:** Rapor geçişleri `report_events`'e (append-only), yetki atamaları ve hassas yazmalar `audit_log`'a düşer.
- **Silme ve saklama:** Çocuk silinince `report_events` geçmişinin ne olacağı açık karar (→ §12).
- **Yedek:** Supabase Pro günlük yedek (ücretli, onay gerekli).

---

## 10. Repo yapısı ve paylaşılan kod

Tek repo, workspace aracı yok: `apps/mobile`, `apps/web`, `supabase/` (migrations, functions, pgTAP testleri, seed), `docs/`. Paylaşılan tek şey `supabase gen types` çıktısıdır; tek bir script ile iki uygulamaya yazılır. Durum enum'u ve RPC imzası da bu tiplerden gelir.

---

## 11. MVP kapsamı ve kapsam dışı

**Kapsamda:**
- Davetle giriş, roller ve onaycı ataması.
- Okul, sınıf, öğrenci ve veli yönetimi.
- Yoklama, günlük rapor, duyuru, mesaj, fotoğraf.
- Gelişim gözlemi.
- Aylık rapor: AI taslak, gönderim, inceleme, düzeltme notu, tekli ve toplu onay, zamanlanmış yayın, yeni versiyon, geçmiş.
- Push bildirimi.
- Manuel abonelik durumu.

**Kapsam dışı:**
- Online ödeme.
- Günlük rapor ve duyuru için AI; zamanlanmış otomatik AI güncellemesi.
- Onaycının içerik düzenlemesi (PO kararı: yasak); paragrafa bağlı düzeltme notu.
- Sınıf düzeyinde onaycı ataması (atama okul düzeyinde).
- "Akademi modülü" bayrağı.
- Öğretmen web paneli, Yönetim mobil uygulaması.
- Çoklu okul arayüzü (onaycı paneli hariç).
- Video, grup sohbeti, menü, takvim, ödev; SMS ve sosyal giriş; çoklu dil; analitik ve crash SDK'sı; AI fotoğraf analizi ve chatbot.

---

## 12. Açık sorular

### Genel
1. Veri bölgesi AB (Frankfurt) kabul mü, KVKK yurt dışı aktarım süreci yürütülecek mi?
2. LLM sağlayıcısı hangisi olacak?
3. E-posta OTP yeterli mi, yoksa SMS mi gerekiyor (ücretli)?
4. Ücretli planlar (Supabase Pro, Vercel Pro, mağaza hesapları) ve staging ortamı onaylanıyor mu?
5. Alerji veya sağlık bilgisi gerekiyor mu?
6. Saklama süresi ne olacak?
7. Tek uygulama mı, white-label mı?
8. Günlük rapor MVP'de kalsın mı?

### Akademi / rapor akışı açık kararları
Karar verilene kadar ilgili aksiyon veya erişim kapalı tutulur.
- **A1. Yayın tarihi:** Kim ve nasıl belirler (onaycı onay sırasında mı, Yönetim mi, okul geneli sabit bir gün mü)? Onaydan sonra değiştirilebilir mi? *Bu karar verilmeden hiçbir rapor yayınlanamaz.*
- **A2. Yeni versiyon sürecinde veli** eski yayınlanmış versiyonu görmeye devam eder mi, yoksa eski versiyon hemen kaldırılır mı? (Tasarım iki seçeneği de karşılıyor; yalnızca `superseded` geçişinin zamanı değişiyor.)
- **A3. Yeni versiyonu kim başlatır?** (Öneri: öğretmen, çünkü içeriği yalnızca öğretmen düzenleyebiliyor.) Onaycı veya Yönetim düzeltme talebi açabilir mi?
- **A4. İnceleme ve onay aynı kişi mi olmalı?** Toplu onayda rapor onaylayan kullanıcı tarafından mı incelenmiş olmalı? (Karar verilene kadar daha sıkı olan uygulanır: `reviewed_by = auth.uid()`.)
- **A5. Kendi raporunu onaylama:** Hem öğretmen hem onaycı olan bir kullanıcı kendi raporunu onaylayabilir mi? (Karar verilene kadar reddedilir.)
- **A6. Onay yetkisini kim atar** (Super Admin mi, okul yönetimi mi)? Risk: okul yönetimi kendine yetki verebilir (§5.2). Karar verilene kadar yalnızca Super Admin atar.
- **A7. Akademi personeli** AL KIDS çalışanı mı, okula bağlı mı? (KVKK rolü ve sözleşmeleri belirler.)
- **A8. Yönetim gözlemleri ve onay geçmişini** görebilir mi? Taslak raporları da görür mü, yalnızca gönderilmiş/onaylanmış raporları mı? (Şu anki tasarım PO kararı 4 gereği tüm durumları salt okunur gösteriyor.)
- **A9.** Onaylanmış ama yayınlanmamış rapor geri alınabilir veya revizyona gönderilebilir mi?
- **A10.** Öğretmen gönderdiği raporu inceleme başlamadan geri çekebilir mi?
- **A11. Toplu onay** "ya hep ya hiç" mi çalışsın, kısmi onay mı yapılsın? (Şu anki tasarım: ya hep ya hiç.)
- **A12. Revizyon tur sınırı ve SLA**, hatırlatmalar olacak mı?
- **A13. Ay sonu kapanışı ve geç gözlem:** Gözlem kilitlenir mi? Gönderimden sonra girilen gözlem ne olur? Rapora kaynak olmuş gözlem düzenlenebilir veya silinebilir mi?
- **A14. Veli geri bildirimi** ve okundu bilgisi olacak mı?
- **A15. Super Admin'in rapor içeriğine** destek amaçlı erişimi olacak mı?
- **A16. Veli gözlemleri** görebilir mi?
- **A17. Rapor şablonu ve gelişim alanları** sabit mi (ör. MEB okul öncesi gelişim alanları)?
- **A18. Öğretmen paragrafları** da kaynak gözlem gerektirir mi? `unsupported` paragraf varken gönderim engellensin mi?
- **A19.** LLM'e çocuğun yaşı (ay cinsinden) gönderilebilir mi?
- **A20.** Çocuk silindiğinde `report_events` geçmişi silinsin mi, anonimleştirilsin mi?
- **A21.** Öğretmen aylık raporu yalnızca mobilde mi düzenleyecek?
- **A22.** Yayında veliye push bildirimi gidecek mi?

### Mimari riskler
- **Kendine yetki verme** (A6): Okul yönetimi atama yapabilirse PO kararı 9 fiilen aşılabilir.
- **AI sadakati:** %100 garanti yok; insan incelemesi kalitesine bağlı.
- **Toplu onayda "lastik mühür" riski:** "İncelendi" işareti yalnızca bir tıklama; gerçekten okunduğunu kanıtlamaz.
- **pg_cron gecikmesi:** Yayın, cron aralığı kadar gecikebilir. Erken yayın riski yok (RLS'te ikinci kilit var).
- **Okul dışı rol erişimi** (Akademi) KVKK sözleşmeleri tamamlanmadan üretime çıkarılmamalı.
- **Engelleyici kararlar:** A1 verilmeden veli raporu göremez; A2 ve A3 verilmeden yeni versiyon akışı bitirilemez.

---

## 13. Görev listesi (bağımlılık sırasına göre)

"Paralel" sütunu, aynı anda yürütülebilecek görevleri gösterir. Önemsiz olmayan her mantık bir test ile gelir.

| No | Görev | Bağımlı | Sahip | Bitti ölçütü | Paralel |
|---|---|---|---|---|---|
| 1 | Repo iskeleti (Expo Router, Next.js + shadcn, `supabase init`, `.env.example`) | — | developer | İki uygulama ve `supabase start` yerelde çalışıyor, repoda secret yok. | 2 |
| 2 | Ekran akışları ve tokenlar: veli, öğretmen (gözlem, aylık rapor, yeni versiyon), Yönetim salt okunur rapor, onaycı (inceleme, incelendi işareti, toplu onay, geçmiş), Super Admin | — | designer | Akışlar, kaynak gözlem gösterimi, `unsupported` vurgusu, toplu onayda yalnızca incelenmiş raporların seçilebilmesi ve erişilebilirlik notları teslim edildi. | 1, 3–13 |
| 3 | Çekirdek şema: `schools`, `super_admins`, `memberships`, `report_approvers`, `classes`, `class_teachers`, `children`, `child_guardians` + yardımcı fonksiyonlar (`is_approver_for` dahil) | 1 | developer | `supabase db reset` temiz çalışıyor, tüm tablolarda RLS açık. | 2 |
| 4 | Tip üretim script'i | 3 | developer | Tek komut iki `db.types.ts` dosyasını güncelliyor. | 5, 6, 7 |
| 5 | Çekirdek izolasyon testleri (pgTAP) | 3 | qa-engineer | Yeşil: A okulu ↔ B okulu; veli ↔ başka çocuk; öğretmen ↔ başka sınıf; **onaycı atanmadığı okulun öğrencisini okuyamıyor**; **iki okula atanmış onaycı yalnızca bu iki okulu görüyor**; atama silinince erişim anında kapanıyor; askıdaki okul kapalı; Super Admin çocuk verisi okuyamıyor. | 4, 6, 7 |
| 6 | `invite-user` + signup kapatma + onaycı atama (karar verilene kadar yalnızca Super Admin) + `audit_log` trigger'ları | 3 | developer | Testler: Yönetim yalnızca kendi okuluna davet atabiliyor; **Yönetim kendine veya başkasına onay yetkisi veremiyor**; atamalar `audit_log`'a düşüyor ve logda içerik yok. | 4, 5, 7 |
| 7 | Operasyonel tablolar şema + RLS + testler (`attendance`, `daily_reports`, `announcements`, `messages`) | 3 | developer | İzolasyon testleri yeşil; onaycı bu tablolardan hiçbir şey okuyamıyor. | 4, 5, 6, 8 |
| 8 | `observations` şema + RLS + testler | 5 | developer | Öğretmen yalnızca kendi sınıfına yazabiliyor; onaycı yalnızca atandığı okulda okuyabiliyor; veli ve onaycı olmayan Yönetim okuyamıyor. | 7 |
| 9 | `monthly_reports` (versiyon kolonları dahil) + `report_events` + `transition_reports` (submit, mark_reviewed, comment, request_revision, approve) + durum koruma trigger'ı + append-only trigger + kolon grant'leri | 8 | developer | Geçiş tablosundaki (§6.2) bu aksiyonlar çalışıyor; her geçiş tam bir event bırakıyor. | 10 |
| 10 | `ai-report-draft`: JWT ile gözlem okuma, ad maskeleme, JSON çıktı, kaynak doğrulama, kota | 8 | developer | Testler: payload'da ad, soyad ve doğum tarihi yok; olmayan gözleme atıf işaretleniyor; gözlem yoksa üretim yok; kota aşımında 429; fonksiyonda service role ve DB yazması yok. | 9 |
| 11 | Rapor akışı yetki testleri (pgTAP) | 9 | qa-engineer | Yeşil: **onaycı olmayan Yönetim onaylayamıyor**; **yönetici+onaycı onaylayabiliyor ama `content` güncelleyemiyor**; **onaycı (Akademi) raporu INSERT/UPDATE/DELETE edemiyor**; **incelenmemiş (`submitted`) rapor tekli veya toplu onaylanamıyor**; incelenmiş ve incelenmemiş karışık toplu onayda tüm işlem geri alınıyor; atanmamış okulun raporu onaylanamıyor; başkasının incelediği rapor onaylanamıyor (A4 varsayılanı); kendi raporu onaylanamıyor (A5 varsayılanı); öğretmen `status`'u doğrudan değiştiremiyor; `auth.uid()` boşken RPC reddediyor; `report_events` UPDATE/DELETE service role'de bile başarısız; veli `published` dışındaki raporu göremiyor. | 10, 12 |
| 12 | Zamanlanmış yayın: `publish_at`, `schedule_publish` (yetkili aktör A1 kararından sonra), pg_cron + `publish_due_reports()`, EXECUTE yetkilerinin kaldırılması | 9, **A1** | developer | Testler: **veli `publish_at`'ten önce raporu göremiyor**; zamanı gelen rapor `published` oluyor ve sistem event'i yazılıyor; fonksiyon API'den çağrılamıyor. | 11, 13 |
| 13 | Yeni versiyon: `new_version` aksiyonu, `superseded` geçişi | 9, **A2, A3** | developer | Testler: yalnızca en güncel `published` versiyondan başlatılabiliyor; yeni versiyon baştan onaydan geçiyor; veli A2 kararına göre doğru versiyonu görüyor; geçmiş iki versiyonu da gösteriyor. | 12 |
| 14 | Web: giriş (OTP + MFA), Super Admin okul, ilk yönetici ve onaycı ataması | 2, 6 | developer | Akışlar çalışıyor; yetkisiz kullanıcı sayfalara erişemiyor. | 17 |
| 15 | Web Yönetim: CRUD, veli daveti ve eşleştirme, **salt okunur rapor listesi** | 9, 14 | developer | Yönetim yalnızca kendi okulunu görüyor; raporda düzenleme ve onay kontrolü yok, API'den deneme de reddediliyor. | 16, 18 |
| 16 | Web Onaycı: okullar arası filtreli liste, kaynaklı detay, öğrenci gözlemleri, incelendi işareti, not, revizyon, tekli onay, incelenmişleri toplu onay, geçmiş | 9, 14 | developer | Onaycı yalnızca atandığı okulları görüyor; toplu onay tek RPC çağrısı; incelenmemiş rapor seçilemiyor ve sunucu da reddediyor. | 15, 18 |
| 17 | Mobil: giriş, rol yönlendirmesi, KVKK rıza ekranı | 2, 6 | developer | Rolüne göre doğru sekmeler açılıyor; rızası olmayan veli içerik göremiyor. | 14 |
| 18 | Mobil öğretmen: yoklama, günlük rapor, duyuru, mesaj | 7, 17 | developer | Öğretmen yalnızca kendi sınıfına yazabiliyor. | 15, 16, 19 |
| 19 | Mobil öğretmen: gözlem girişi, aylık rapor (AI taslak, düzenle, gönder, düzeltme notları) | 9, 10, 17 | developer | Uçtan uca akış çalışıyor; `submitted` ve `reviewed` durumunda düzenleme kapalı. | 18 |
| 20 | Medya: bucket, storage RLS, EXIF temizleme, signed URL, fotoğraf rızası | 7 | developer | Başka okulun yoluna erişim testle reddediliyor; onaycı medyaya erişemiyor. | 18, 19, 21 |
| 21 | Push (`send-push`, DB webhook) | 7 | developer | Bildirim geliyor, metinde kişisel veri yok. | 20 |
| 22 | Mobil veli: günlük rapor, duyuru, mesaj, yayınlanmış aylık rapor | 12, 17, 18 | developer | Veli yalnızca kendi çocuğunun yayın tarihi gelmiş raporunu görüyor. | 13 |
| 23 | Mobil öğretmen: yeni versiyon başlatma | 13, 19 | developer | Yayınlanmış rapordan yeni versiyon açılıyor ve akış baştan işliyor. | 22 |
| 24 | AI sadakat kontrolü (sentetik gözlem seti) | 10 | qa-engineer | Gözlemde olmayan iddiaları sayan kontrol listesi ve sonuç hazır; kabul eşiği PO ile belirlendi. | 14–23 |
| 25 | Uçtan uca rapor akışı testi: öğretmen → onaycı (Akademi ve yönetici+onaycı senaryoları) → zamanlanmış yayın → veli → yeni versiyon | 15, 16, 22, 23 | qa-engineer | Tüm senaryolar geçiyor ve her adım `report_events`'te görünüyor. | — |
| 26 | Güvenlik incelemesi: RLS, RPC, grant'ler, pg_cron, storage, Edge Function, loglar, secret'lar | 20, 21, 25 | qa-engineer | Kontrol listesi tamamlandı, kritik bulgu yok veya hepsi kapatıldı. | — |
