# Karar Kayıtları

Format: Tarih — Karar / Gerekçe / Alternatif. Ayrıntı: `docs/architecture.md`.

---

### 2026-11-26 — Backend: Supabase (Postgres + RLS, Auth, Storage, Edge Functions)
- **Gerekçe:** Tek geliştirici için ayrı bir backend yazmadan auth, DB, dosya ve sunucu fonksiyonlarını tek yönetilen serviste toplar. Tenant izolasyonu RLS ile DB katmanında zorunlu kılınır.
- **Alternatif:** Kendi Node/Nest API'miz + yönetilen Postgres. Çok daha fazla kod ve bakım gerektirir.

### 2026-11-26 — Mobil: tek Expo uygulaması (Veli + Öğretmen), Expo Router, React Native Paper, EAS Build/Update, Expo Push
- **Gerekçe:** Hazır router, OTA güncelleme ve push sayesinde native altyapı kodu yazılmaz. Rollere göre ayrı uygulama yerine tek uygulamada rol bazlı sekmeler var.
- **Alternatif:** Rol başına ayrı uygulama (iki kat mağaza ve bakım yükü); Tamagui/NativeWind (Paper erişilebilirlik ve olgunluk açısından daha hazır).

### 2026-11-26 — [DEĞİŞTİRİLDİ 2026-11-28 → "Web panel: React Admin"] Web panel: Next.js + shadcn/ui, Vercel'de; yalnızca Yönetim ve Akademi kullanır
- **Güncelleme (2026-11-26):** Panel kullanıcıları: Yönetim, Akademi (yeni tanım) ve Super Admin.
- **Gerekçe:** Hazır tablo ve form bileşenleri, sıfır yapılandırmayla hosting. Panel de anon key + kullanıcı JWT'si ile çalışır, yani izolasyonu RLS sağlar.
- **Alternatif:** Panel işlevlerini mobile koymak (masaüstü veri girişi için zayıf); Netlify/Cloudflare (Next.js için daha fazla sürtünme).

### 2026-11-26 — Tenant izolasyonu: her tabloda `school_id` + RLS + security definer yardımcı fonksiyonlar + pgTAP testleri
- **Gerekçe:** İzolasyon uygulama koduna bırakılmaz. Composite FK/trigger, başka okulun `school_id`'siyle satır yazılmasını engeller.
- **Alternatif:** Okul başına ayrı şema veya ayrı proje (operasyon maliyeti yüksek, tek geliştiriciye uygun değil).

### 2026-11-26 — Roller JWT claim'de değil `memberships` tablosunda
- **Gerekçe:** Rol değişikliği ve erişim iptali anında geçerli olur, çoklu okul desteklenir, ek hook kodu gerekmez.
- **Alternatif:** Custom Access Token Hook ile JWT claim (daha hızlı policy, ama iptal JWT süresine bağlı). Performans gerekirse sonra geçilir.

### 2026-11-26 — Kayıt yalnızca davetle, giriş e-posta OTP; Yönetim ve Akademi için MFA zorunlu
- **Gerekçe:** Public signup kapalı olunca yabancı hesap oluşamaz. E-posta OTP ek servis gerektirmez, mobilde deep link karmaşası yaratmaz.
- **Alternatif:** SMS OTP (ücretli sağlayıcı gerekir, açık soru); şifreli giriş (şifre sıfırlama yükü).

### 2026-11-26 — [DEĞİŞTİRİLDİ 2026-11-26 → "Roller: beş ayrı rol" ve "Rapor akışı" kayıtları] "Akademi" = platform sahibi / süper yönetici; varsayılan olarak çocuk verisini görmez (Varsayım — kullanıcı onayı gerekli)
- **Değişiklik nedeni:** Varsayım yanlıştı. Kullanıcının iş analizine göre Akademi, atandığı okullardaki aylık gelişim raporlarını pedagojik açıdan değerlendiren ve onaylayan ayrı bir roldür. Platform yöneticiliği ayrı bir rol olan Super Admin'e geçti.
- **Gerekçe:** Tenant yönetimi için gereken metadata ile sınırlı tutulur. Çocuk verisine erişim en az kişide kalır.
- **Alternatif:** Akademi'nin tüm okul verisini görmesi (KVKK riski yüksek); Akademi'nin bir eğitim/içerik rolü olması (kullanıcı netleştirmeli).

### 2026-11-26 — [DEĞİŞTİRİLDİ 2026-11-26 → "AI: tek özellik, aylık rapor taslağı" kaydı] AI: yalnızca `ai-draft` Edge Function üzerinden, iki taslak özelliği, ad maskeleme, içerik loglanmaz
- **Değişiklik nedeni:** Aylık gelişim raporu akışı geldi. Günlük rapor ve duyuru taslağı özellikleri kaldırıldı.
- **Gerekçe:** Anahtar istemciye inmez, rol kontrolü ve kota sunucuda yapılır. LLM'e çocuk kimliği gönderilmez. Taslağı insan onaylar.
- **Alternatif:** İstemciden doğrudan LLM çağrısı (anahtar sızar, kabul edilemez); daha geniş AI kapsamı (MVP için gereksiz).

### 2026-11-26 — MVP'de ödeme entegrasyonu yok; manuel faturalama + `schools.subscription_status`
- **Gerekçe:** Az sayıda B2B müşteriyle manuel tahsilat yeterli. Askıya alma RLS ile tek alandan yönetilir.
- **Alternatif:** iyzico abonelik entegrasyonu (okul sayısı arttığında yeniden değerlendirilecek).

### 2026-11-26 — Medya: tek private bucket, `{school_id}/...` yolu, storage RLS, kısa ömürlü signed URL, EXIF temizleme
- **Gerekçe:** Public URL ile çocuk fotoğrafı sızma riski ortadan kalkar. İzolasyon kuralı tablolarla aynıdır.
- **Alternatif:** Public bucket + tahmin edilemez dosya adları (güvenlik değil, gizleme).

### 2026-11-26 — Tek repo, workspace aracı yok; DB tipleri script ile iki uygulamaya üretilir
- **Gerekçe:** Paylaşılan tek şey üretilmiş tipler. Bunun için Turborepo veya workspace yapılandırması gereksiz yük olur.
- **Alternatif:** pnpm workspaces + `packages/db-types` (gerçekten paylaşılan kod çoğalırsa geçilir); ayrı repolar (tip senkronizasyonu zorlaşır).

### 2026-11-26 — Supabase AB bölgesi (Frankfurt) önerisi (hukuki onay gerekli)
- **Gerekçe:** Türkiye bölgesi yok ve en yakın bölge Frankfurt. KVKK yurt dışı aktarım süreci gerektirir.
- **Alternatif:** Türkiye'de self-hosted Supabase/Postgres (operasyon yükü tek geliştirici için çok yüksek).

### 2026-11-26 — [DEĞİŞTİRİLDİ 2026-11-26 → "Onay yetkisi rolden ayrıldı: `report_approvers`"] Roller: beş ayrı rol; Akademinin kapsamı `academy_school_assignments` ile sınırlı
- **Değişiklik nedeni:** PO kararları 8–9 gereği onay yetkisi rolden ayrıldı. `academy_school_assignments` yerine `report_approvers` kullanılıyor. Beş rol aynı kaldı.
- **Karar:** Roller Veli, Öğretmen, Yönetim (`memberships`), Akademi (`academy_school_assignments`) ve Super Admin (`super_admins`) olarak ayrıldı. Akademinin erişimi RLS'te `is_academy_for(school_id)` ile atandığı okullarla sınırlı. İş analizinde tanımlanmamış her erişim karar verilene kadar kapalı.
- **Gerekçe:** Akademi okullar üstü çalışıyor ama her okula değil. Atama tablosu çoklu okul atamasını ve anında iptali ek kod olmadan sağlıyor.
- **Alternatif:** Akademiyi `memberships`'te `academy` rolü olarak tutmak (okul başına satır yine gerekir, Yönetim rolüyle karışır); JWT claim (iptal gecikmeli).

### 2026-11-26 — [DEĞİŞTİRİLDİ 2026-11-26 → "Rapor akışı v2"] Rapor akışı: durum makinesi + tek RPC `transition_reports(ids[], action, note)`
- **Değişiklik nedeni:** PO kararlarıyla `reviewed` ve `superseded` durumları, zamanlanmış yayın ve versiyonlama eklendi.
- **Karar:** Durumlar `draft`, `submitted`, `revision_requested`, `approved` ve `published`. Durum yalnızca `security definer` RPC ile değişir; RPC her rapor için rol ve durum kontrolü yapar. `status` kolonunda istemcinin UPDATE yetkisi yok, ayrıca bir trigger RPC dışındaki değişikliği reddediyor. `auth.uid()` boşsa (service role/AI) RPC reddediyor. `approved` ve `published` ayrı tutuldu; aradaki adımın davranışı açık karar ve karar gelene kadar `publish` kapalı.
- **Gerekçe:** İş kuralları (AI onaylayamaz, Akademi onayı olmadan veli göremez) DB'de zorunlu kılınıyor. Tekli ve toplu işlem aynı fonksiyonda, ek servis yok.
- **Alternatif:** İstemciden serbest UPDATE + uygulama kontrolü (atlatılabilir); Edge Function'da iş akışı (ikinci bir yetki katmanı, daha fazla kod); workflow motoru (gereksiz servis).

### 2026-11-26 — Toplu onay "ya hep ya hiç", tek transaction, en fazla 100 rapor
- **Güncelleme (2026-11-26):** PO kararı 7 gereği yalnızca `reviewed` durumundaki raporlar onaylanabilir (tekli onay dahil).
- **Gerekçe:** Kısmi başarı durumu arayüzde ve geçmişte karmaşa yaratır; tek transaction en basit doğru davranış. İş tarafının teyidi açık soru olarak bırakıldı.
- **Alternatif:** Rapor bazında kısmi onay ve sonuç listesi.

### 2026-11-26 — Onay/revizyon geçmişi: append-only `report_events`; sürümleme = submit anında `content_snapshot`
- **Güncelleme (2026-11-26):** Yayın sonrası düzeltmeler için versiyon = yeni `monthly_reports` satırı (bkz. "Rapor akışı v2"). `content_snapshot` versiyon içindeki revizyon turlarını tutmaya devam ediyor.
- **Gerekçe:** Tek tablo hem geçmişi, hem düzeltme notlarını (`revision_requested`, `comment`), hem gönderilen sürümleri tutuyor. Değiştirilemezlik, istemci policy'si olmaması ve service role'ü de kapsayan bir UPDATE/DELETE trigger'ıyla sağlanıyor.
- **Alternatif:** Ayrı `report_versions` ve `report_comments` tabloları (daha fazla şema, kazanç yok); pgaudit (iş geçmişi için uygun değil).

### 2026-11-26 — [KISMEN DEĞİŞTİRİLDİ 2026-11-28 → D-002: günlük rapor AI'ı MVP'ye geri alındı; diğer kurallar geçerli] AI: tek özellik, aylık rapor taslağı (`ai-report-draft`); günlük rapor ve duyuru AI'ı kaldırıldı
- **Karar:** Fonksiyon öğretmenin JWT'siyle yalnızca o çocuğun o aya ait gözlemlerini okur, DB'ye yazmaz ve service role kullanmaz. Çıktı paragraf başına kaynak gözlem referansı içerir; kaynağı olmayan paragraflar `unsupported` olarak işaretlenir. Ad maskelenir, içerik loglanmaz.
- **Gerekçe:** "Gözleme dayanmayan bilgi yok" kuralı kaynak referansı ve iki aşamalı insan incelemesiyle yaklaşık sağlanıyor; %100 garanti edilemez. Tek AI akışı bakım ve KVKK yüzeyini küçültüyor.
- **Alternatif:** AI'ın taslağı doğrudan DB'ye yazması (yazma yetkisi gerektirir, gereksiz risk); ikinci bir LLM ile doğrulama (maliyet ve karmaşıklık; MVP sonrası değerlendirilebilir).

### 2026-11-26 — PO kararları (Product Owner tarafından kesinleştirildi)
1. [İPTAL — Analiz v1.1, 2026-11-30, BR-05: aylık rapor hiçbir durumda veliye açılmaz; onay yalnızca kurum içi tamamlanmadır] ~~Onay ve yayın ayrı işlemlerdir. Akademi onaylar; rapor belirlenen tarihte veliye yayınlanır.~~
2. Yayınlanmış raporun düzeltilmesi gerekirse yeni versiyon oluşturulur ve tekrar onaya gönderilir.
3. Akademi raporu doğrudan düzenleyemez; yalnızca düzeltme notu ekleyip öğretmene geri gönderebilir.
4. Okul yönetimi kendi okulunun raporlarını salt okunur görüntüler.
5. Akademi, yetkilendirildiği öğrencilerin kimlik bilgilerini ve gelişim gözlemlerini maskesiz görüntüleyebilir.
6. Bir Akademi kullanıcısı birden fazla okula atanabilir.
7. Toplu onay yalnızca daha önce incelenmiş raporlar için yapılabilir.
8. Akademi modülü opsiyoneldir. Ayrı Akademi birimi olmayan okulda pedagojik onay yetkisi, okul yönetimindeki yetkilendirilmiş bir kullanıcıya atanabilir.
9. Okul yönetimi rolü tek başına rapor onaylama yetkisi vermez.
- Açık kalanlar `docs/architecture.md` §12'de (A1–A22).

### 2026-11-26 — Onay yetkisi rolden ayrıldı: `report_approvers(user_id, school_id)`; modül bayrağı yok
- **Karar:** Akademi kullanıcısının okul ataması ve okul yöneticisine verilen onay yetkisi aynı tabloda tutuluyor. RLS ve `transition_reports`, `memberships.role`'e değil `is_approver_for(school_id)` fonksiyonuna bakıyor. "Akademi modülü açık/kapalı" bayrağı yok; okulda onaycı satırının olması yeterli. Hem yönetici hem onaycı olan kullanıcı raporu okur ve RPC ile onaylar, ama içerik UPDATE policy'si yalnızca öğretmene açık olduğu için içeriği hiçbir yoldan değiştiremez. Atamayı karar verilene kadar yalnızca Super Admin yapar.
- **Gerekçe:** Tek mekanizma, tek doğruluk kaynağı, en az kod. Bayrak, atama tablosuyla çelişebilecek ikinci bir kaynak olurdu.
- **Alternatif:** `memberships` üzerinde capability kolonu (Akademi kullanıcısının okul üyeliği olmadığı için çalışmaz); ayrı Akademi atama tablosu + yönetici onay bayrağı (iki mekanizma, iki test seti).

### 2026-11-26 — Rapor akışı v2: `reviewed` durumu, satır = versiyon, `superseded`
- **Karar:** Durumlar `draft`, `submitted`, `reviewed`, `revision_requested`, `approved`, `published` ve `superseded`. "İncelendi" = onaycının `mark_reviewed` aksiyonu (`status='reviewed'`, `reviewed_by`, event). `approve` tekli olsun toplu olsun yalnızca `reviewed` raporu kabul eder. Yeni versiyon, `version + 1` ve `supersedes_id` ile yeni bir satırdır. Varsayılanlar (karar verilene kadar): inceleyen = onaylayan, kendi raporunu onaylama yasak.
- **Gerekçe:** İnceleme bir durum olunca RPC kontrolü tek bir koşula iner. Satır başına versiyon, mevcut RLS ve RPC'yi değiştirmeden çalışır.
- **Alternatif:** İnceleme bilgisini yalnızca event olarak tutmak (RPC'de event sorgusu gerekir); ayrı `report_versions` tablosu (yeni RLS seti).

### 2026-11-26 — Zamanlanmış yayın: pg_cron + `publish_due_reports()`; RLS'te ek olarak `publish_at <= now()`
- **Gerekçe:** Gerçek bir `published` geçişi geçmişe kayıt bırakır, eski versiyonun `superseded` olması aynı transaction'da yapılır, yayın anında bildirim tetiklenebilir. pg_cron Supabase'in hazır eklentisidir. Fonksiyon API'ye kapalıdır. RLS'teki tarih koşulu erken yayına karşı ikinci kilittir.
- **Alternatif:** Yalnızca RLS'te tarih koşulu (job yok ama geçmişte yayın kaydı ve atomik versiyon değişimi de yok); harici zamanlayıcı (yeni servis).

### 2026-11-28 — İlk hedef müşteri: çok şubeli okul öncesi zincirleri ve akademiler (D-001)
- **Karar:** Akademi plan akışı ve aylık rapor inceleme döngüsü ilk sürüm adayıdır. Tek okullar desteklenmeye devam eder (PO kararı 8).
- **Gerekçe:** Bu akışı sunan Türk rakip bulunamadı. Temel işlevler Türkiye'de ucuz ve yaygın. Ayrıntı: `vault/decisions/D-001-first-target-segment-chains-academies.md`.
- **Alternatif:** Önce tek okullar (daha küçük MVP ama ucuz rakiplerle doğrudan fiyat rekabeti).

### 2026-11-28 — MVP AI kapsamı: günlük rapor taslağı + aylık gelişim raporu taslağı (D-002)
- **Karar:** Öğretmenin kısa ya da sesli notundan AI günlük veli raporu taslağı MVP'ye girer. Öğretmen onaylamadan veliye gitmez. Aylık rapor taslağı aynen kalır. 2026-11-26 AI kurallarının hepsi (sunucu tarafı, ad maskeleme, loglama yok, kaynak referansı, insan onayı) iki özellik için de geçerlidir.
- **Gerekçe:** Keşif puanlamasında öğretmen için en yüksek puanlı özellik oldu (13/15). Rakiplerdeki AI çoğunlukla metin düzeltmekle sınırlı. Ayrıntı: `vault/decisions/D-002-mvp-ai-daily-and-monthly-report-drafts.md`.
- **Alternatif:** Yalnızca aylık rapor (öğretmenin günlük yükü azalmaz); günlük AI'ı pilottan sonra eklemek.

### 2026-11-28 — Web panel: React Admin, statik uygulama (Supabase veri sağlayıcısı); Vercel yok
- **Karar:** Yönetim, Akademi ve Super Admin paneli React Admin ile statik bir uygulama olarak yapılır. İzolasyonu yine kullanıcı JWT'si ve RLS sağlar.
- **Gerekçe:** Yönetim ekranları hazır gelir, daha az kod yazılır. Vercel'e gerek kalmadığı için yurt dışı alıcı sayısı bir azalır ve ayrı bir KVKK sözleşmesi gerekmez. Ayrıntı: `docs/discovery/stack-reevaluation.md`.
- **Alternatif:** Next.js + shadcn/ui (daha esnek arayüz ama daha çok ekran kodu, Vercel için ek sözleşme).
- **Not:** Stack değerlendirmesinin diğer maddeleri (Frankfurt koşullu, tek LLM+STT sağlayıcısı, `organizations` tablosu) henüz kayda geçmedi; tech-lead önerisi olarak `docs/discovery/stack-reevaluation.md` dosyasında duruyor.

### 2026-11-28 — Ekip modeli: Kintsugi akışı
- **Karar:** Projede iş Kintsugi ekip akışıyla yürür: Yaprak triyaj, Burhan ürün ve sprint, Şahika teknik plan ve yürütme. `CLAUDE.md` bu modele göre güncellendi.
- **Gerekçe:** İki ayrı ajan modeli aynı işi farklı yerlere yönlendiriyordu; issue'lar (#6, #7) zaten Kintsugi sahipleriyle açılmıştı.
- **Alternatif:** `.claude/agents/` altındaki tech-lead / designer / developer / qa-engineer seti.

### 2026-11-29 — Dönemlik kazanım karnesi yapılmayacak
- **Karar:** Okulun talep ettiği dönemlik dijital gelişim karnesi kapsam dışı. Karne ölçeği ve AI'ın karneye seviye önermesi soruları da bu kararla kapandı.
- **Gerekçe:** Helin'in kararı (2026-11-29). Ekip değerlendirmesinde ölçeğin e-Okul ile uyumsuzluğu ve çift giriş riski öne çıkmıştı (`docs/discovery/new-functions-council.md`).
- **Alternatif:** e-Okul'un 4 seviyesiyle karne ve AI seviye önerisi.

### 2026-11-30 — [KISMEN İPTAL — Analiz v1.1: personel giriş-çıkışı da kapsam dışı (eski FR-14); çocuk giriş-çıkışı kararı geçerli] Çocuk giriş-çıkışı yok; personel giriş-çıkışı yalnızca basit iç kullanım
- **Karar:** Öğrenci giriş-çıkış ve teslim takibi kapsam dışı. Personel için yalnızca basit "geldim/çıktım" kaydı olur. Kaydı öğretmen girer, yalnızca kendi okulunun yönetimi görür. Veli ve akademi göremez. Biyometrik veri yok ve PDKS'nin yerine geçmez.
- **Gerekçe:** Helin'in kararı (2026-11-30). Hukuk görüşü (`docs/discovery/new-functions-council.md`): QR/PIN yeterli, biyometrik engelli, personel aydınlatma metni gerekir.
- **Alternatif:** Çocuk teslimi için personel onayı ya da veli QR'ı (ekip değerlendirmesinde öneriliyordu); personel takibini tamamen kapsam dışı bırakmak.

### 2026-12-04 — Analiz v1.1 açık noktaları: Helin kararları
- **Karar:** Analiz v1.1'deki açık noktalardan 14 tanesi karara bağlandı. Öne çıkanlar:
  - MVP'ye girenler: güvenli haftalık plan ve ders geri bildirimi, veli ilaç bildirimi, öğretmenin sınıf paylaşımı (veli yalnızca okur), branş hatırlatması ve özel gün duyuruları.
  - Sesli not teste bağlı (#6).
  - Kulüp, veli randevusu, çocuğa özel öneri ve yapay zekâ ebeveyn rehberi sonraki sürümde.
  - Pilot tam ücretli; hedef aylık rapor süresinin öğrenci başına 5 dakikanın altına inmesi.
  - Tam liste ve diğer kararlar (yemek kuralları, düzeltme, materyal koruma, albüm, mesaj): `docs/discovery/analysis-v1.1-gaps.md` "Alınan kararlar" tablosu.
- **Gerekçe:** Helin'in sırası: önce dokümandaki eksikler, sonra MVP, sonra tasarım, en son yazılım. Kararlar tek tek soru turlarıyla alındı.
- **Alternatif:** Ekip önerileri her maddede tabloda; Helin'in ayrıldığı noktalar: mesaj bildirimi her saatte (öneri: okul saatleri), pilot hedefi 5 dakika (öneri: yarıya), pilot tam ücretli (öneri: ücretsiz, hedefe bağlı geçiş).

