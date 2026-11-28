# AL KIDS — Hukuki Uyum Değerlendirmesi (Task Compliance Review, consult)

_Dahili legal-tech risk değerlendirmesidir; hukuki görüş veya avukat çalışması değildir. Yargı alanına bağlı maddeler ⚠️ JURISDICTION ile işaretlidir. CRITICAL/HIGH bulgularla hareket etmeden önce güncel mevzuatı yetkin bir avukatla doğrulayın._

- **Tarih:** 2026-11-28 · **Hazırlayan:** Tahsin (kd-legal-advisor), consult modu
- **Kapsam:** Veri yerleşimi (KVKK m.9), AI işleme (LLM + STT), çocuk fotoğraf/video, açık kaynak lisansları. Kod yok; değerlendirme ürün vizyonu ve iki araştırma notu üzerinedir.
- **Varsayımlar:** Pazar Türkiye, veri sahipleri Türkiye'deki çocuklar/veliler/öğretmenler, ilk müşteri çok şubeli okul zinciri/akademi (B2B). AL KIDS'in Türkiye'de kurulu bir şirket olacağı varsayıldı (⚠️ doğrulanmadı).
- **Doğrulama sınırı:** kvkk.gov.tr bu ortamdan TLS sertifika hatası verdiği için doğrudan okunamadı; KVKK sayfalarının içeriği arama özetleri ve hukuk bürosu yayınları üzerinden doğrulandı. Resmi sayfa URL'leri yine de kaynak olarak verildi. Kanun metninin (mevzuat.gov.tr PDF) metni çıkarılamadı.

**Pre-flight checks (okunanlar):**
- `docs/AL-KIDS-Product-Vision.txt` §5.1–5.7, §6, §9, §11 (satır 88–293)
- `scratchpad/research-2-infrastructure.md` A5 (STT, satır 135–147), A6 (167–172), B4 (239–246), B5 (248–257)
- `scratchpad/research-1-competitors.md` A4 (228–247), Türk pazar bağlamı (69–73)
- Web: aşağıdaki "Kaynaklar" bölümü

---

## 0. Kısa sonuç

| Soru | Karar | Tek cümle |
|---|---|---|
| 1. AB'de barındırma | **Koşullu (clears-with-conditions)** | Hukuka uygun; her yurt dışı alıcıyla değiştirilmemiş KVKK standart sözleşmesi + 5 iş günü içinde Kurum'a bildirim şart. Açık rıza bu aktarımın dayanağı olamaz. |
| 2. Bulut LLM + STT | **Koşullu** | Aynı m.9 rejimi geçerli; ek olarak eğitim yasağı, veri en aza indirme, sağlık verisinin AI'a hiç gitmemesi ve insan onayı şart. |
| 3. Fotoğraf/video | **Koşullu** | Çocuk başına, kullanım türü başına veli açık rızası; abonelik sonunda tanımlı ihracat penceresi + silme. |
| 4. Lisanslar | **Koşullu (temiz yol var)** | AGPL/GPL/MSCL'den kaçın; open-core'da `ee/` dizinlerine dokunma; CI'da lisans izin listesi. |

Hiçbir soru "blocks" değil. Tek sert engel: **gerçek çocuk verisi, geçerli bir m.9 güvencesi (imzalı + bildirilmiş standart sözleşme) kurulmadan yurt dışındaki hiçbir sisteme gitmez.** Bu geliştirmeyi değil, gerçek veriyle canlıya çıkışı (pilot dahil) bağlar.

---

## 1. Soru 1 — Veri yerleşimi (KVKK m.9, 7499 sayılı Kanun sonrası)

### 1.1 Mevzuat (doğrulanan)
- 7499 sayılı Kanun (RG 12.03.2024) m.9'u değiştirdi, yürürlük 01.06.2024. Aktarım yolları sırasıyla: **yeterlilik kararı** → **uygun güvenceler** → **arızi aktarım**. [Erdem & Erdem — değişiklik özeti]
- Türkiye henüz yeterlilik kararı listesi yayımlamadı; AB ülkeleri dahil aktarımlar pratikte uygun güvenceye, özellikle standart sözleşmeye dayanıyor. [EY KVKK yayını; KVKK Yurt Dışı Aktarım Rehberi, 02.01.2025]
- Uygun güvenceler: Kurul izinli kamu kurumları anlaşması, Kurul onaylı bağlayıcı şirket kuralları, **Kurul'un ilan ettiği standart sözleşme**, Kurul izinli yazılı taahhütname. Yalnız standart sözleşme Kurul onayı beklemeden kullanılabilir. [Erdem & Erdem; imer.av.tr rehber]
- **Bildirim:** Standart sözleşme, imzaların tamamlanmasından itibaren **5 iş günü** içinde Kurum'a bildirilir (fiziki, KEP veya Standart Sözleşme Bildirim Modülü). Taraflar aksini kararlaştırmadıkça bildirimden **veri aktaran** sorumludur. Süre kanundadır (m.9/5), idari düzenlemeyle esnetilemez. [KVKK duyurusu 8043; Aktarım Yönetmeliği m.14 — prighter.com]
- **Metin kuralları:** Standart sözleşme metni **hiç değiştirilmeden** kullanılır (yalnız seçimlik/alternatif maddeler); yabancı dilde de imzalanırsa **Türkçe metin her iki tarafça imzalanır ve Türkçe metin esastır**; her iki tarafın imza tarihi metinde yazılı olmalı; geçerli imza yoksa sözleşme geçersiz. [KVKK duyurusu 8170; prighter m.14]
- **Dört tür:** (1) veri sorumlusu→veri sorumlusu, (2) veri sorumlusu→veri işleyen, (3) veri işleyen→veri işleyen, (4) veri işleyen→veri sorumlusu. Rol tespiti sözleşmedeki etikete göre değil fiili kontrole göre yapılır. [KVKK Standart Sözleşmeler sayfası 7929/7991; imer.av.tr]
- **Açık rızanın rolü:** Açık rıza artık yalnız **arızi** aktarım istisnalarından biridir ("mevcut riskler hakkında bilgilendirmeye dayalı açık rıza") ve arızi = süreklilik taşımayan, tek seferlik/birkaç seferlik aktarım. Olağan faaliyet akışındaki aktarımlar arızi sayılmaz. Eski rejimde alınan aktarım rızaları 01.09.2024'e kadar geçerliydi. [Erdem & Erdem; EY]
  → **Sonuç: Bir SaaS'ın veritabanını sürekli AB'de tutması için veli açık rızası hukuki dayanak OLAMAZ.** Standart sözleşme şarttır.
- **Ceza:** Bildirim yükümlülüğüne uymamak m.18 kapsamında idari para cezası; 2026 tutarı ikincil kaynaklarda **90.308 TL – 1.806.177 TL** (bir kaynakta üst sınır 1.806.377 TL — yazım farkı; resmi tablo 8145 doğrulanmalı). Hem veri sorumlusuna hem veri işleyene uygulanabilir. [KVKK ceza tablosu 8145; Erdem & Erdem; Kazım Ceylan]
- Hukuka aykırı aktarım (güvencesiz) ayrıca m.12 veri güvenliği yükümlülüğü ihlali sayılabilir — tutar ve nitelendirme avukata (needs-verification).

### 1.2 Roller (AL KIDS ↔ okul zinciri)
| Veri / akış | Veri sorumlusu | Veri işleyen | Not |
|---|---|---|---|
| Çocuk günlük kayıtları, gözlemler, fotoğraf, ilaç, veli verisi | **Okul zinciri / akademi** (tüzel kişi) | **AL KIDS** | Okul amaç ve araçları belirler; AL KIDS talimatla işler. Piyasa normu da bu (Minnak DPA: okul = veri sorumlusu, Minnak = veri işleyen). |
| Barındırma (Supabase vb.), LLM, STT, push, e-posta, CDN | — | **Alt veri işleyen** | Yurt dışındaysa her biri ayrı aktarımdır. |
| Okul yönetici hesapları, faturalama, AL KIDS'in kendi ürün analitiği | **AL KIDS** | Sağlayıcılar | AL KIDS'in kendi aydınlatma metni gerekir. |
| Velinin doğrudan yazdığı/söylediği gözlemler (§6 Ebeveyn Rehberi) | **Belirsiz** ⚠️ | — | AL KIDS bu özelliğin amacını kendisi belirliyorsa ortak/ayrı veri sorumlusu olabilir. Avukata. |
| Okul aboneliği bittikten sonra velinin albüme erişmeye devam etmesi | **AL KIDS olur** | — | Rol değişir: AL KIDS veliyle doğrudan ilişki kurar, kendi hukuki sebebi ve aydınlatması gerekir. Ürün kararı. |

**Standart sözleşme türü seçimi (öneri, avukat teyidi gerekli):**
- AL KIDS (Türkiye'deki veri işleyen) → yurt dışı alt işleyen (Supabase Frankfurt, LLM, STT…): **Tür 3 — veri işleyenden veri işleyene.** Veri aktaran AL KIDS'tir; bildirimi AL KIDS yapar.
- AL KIDS'in kendi verileri (veri sorumlusu sıfatıyla) → yurt dışı sağlayıcı: **Tür 2 — veri sorumlusundan veri işleyene.**
- Okul zinciri ile AL KIDS arasında (ikisi de Türkiye'de): aktarım yok, standart sözleşme değil **KVKK m.12 uyumlu veri işleme sözleşmesi (DPA)** + alt işleyen listesi ve ülkeleri.
- Okulun kendi aydınlatma metni yurt dışı aktarımı ve alıcı gruplarını adlandırmalı (m.10). AL KIDS okula şablon verir (piyasa normu: Minnak şablon veriyor).

**Pratik engel (HIGH):** Küresel sağlayıcılar Türk standart sözleşmesini değiştirilmeden, Türkçe metinle imzalamaya direnç gösterebiliyor [Chambers TMT 2026 Türkiye]. Supabase, LLM ve STT sağlayıcılarının Türk standart sözleşmesini imzalayıp imzalamayacağı **doğrulanmadı**. GDPR SCC'si veya sağlayıcının kendi DPA'sı KVKK standart sözleşmesinin yerine geçmez. Sağlayıcı seçmeden önce bu sorulmalıdır.

### 1.3 AB barındırma vs Türkiye'de barındırma
| Kriter | AB (ör. Supabase Frankfurt, yönetilen) | Türkiye (yerli bulut veya Türkiye'de self-host Supabase) |
|---|---|---|
| m.9 yükü | Her yurt dışı alıcı için standart sözleşme + 5 iş günü bildirim, alt işleyen değişince yeniden | Barındırma için yok |
| Sağlayıcı imza riski | Var (bkz. yukarı) | Yok |
| Operasyon yükü | Düşük (yönetilen servis — CLAUDE.md "maksimum hazır altyapı" ilkesine uygun) | Yüksek (yedek, güncelleme, güvenlik, izleme bizde) |
| AI/STT | Yine yurt dışı → standart sözleşme yine gerekir | **Yine yurt dışı** → Türkiye barındırma AI aktarım sorununu çözmez (LLM'ler ve STT de self-host edilmedikçe) |
| Satış argümanı | "KVKK standart sözleşmeli AB" — Minnak modeli | "Verileriniz Türkiye'de" — zincir okullar için güçlü pazarlama, hukuken zorunlu değil |

**Önerilen yol (piyasa normu):** AB'de yönetilen barındırma + her yurt dışı alt işleyenle Tür 3 standart sözleşme + 5 iş günü bildirim + okul DPA'sında alt işleyen ve ülke listesi. Norm: **partial** — Minnak açıkça bunu yapıyor (Hetzner Almanya/Finlandiya, Cloudinary/OneSignal/Cloudflare ABD, "Kurul'un ilan ettiği standart sözleşmeler" + Kurum'a bildirim; minnak.app/dpa). Okulum Mobil ve Minik İz sitelerinde barındırma yeri yazmıyor. Famly/Storypark yabancı ürün, Türk kuralına tabi okunmadı.
**Above-norm seçenek:** Türkiye'de barındırma. Maliyet: yüksek operasyon + self-host bakım. Kazanç: barındırma için m.9 yükü ve sağlayıcı imza riski kalkar, satış argümanı. `required by: none` (Türkiye'de genel veri yerelleştirme zorunluluğu okul öncesi için bulunmadı; telekom/bankacılık gibi sektörlere özgü). Helin seçer. **Ara yol:** sağlayıcı Türk standart sözleşmesini imzalamazsa Türkiye'ye geçiş zorunlu hale gelir — bu nedenle sağlayıcıdan imza teyidi, BaaS kararından önce alınmalı.

---

## 2. Soru 2 — AI işleme (bulut LLM + bulut STT)

### 2.1 Hukuki sebep
- Günlük rapor ve gelişim raporu taslağı: okulun eğitim/bakım sözleşmesinin ifası ve meşru menfaat (m.5/2-c, m.5/2-f) savunulabilir; AI bunun **işleme yöntemi**dir, ayrı amaç değildir. Ancak çocuk verisi + yurt dışı + yeni teknoloji birleşimi nedeniyle okulun aydınlatma metninde açıkça yazılmalı (m.10). ⚠️ needs-verification
- KVKK "Üretken Yapay Zekâ ve Kişisel Verilerin Korunması Rehberi (15 Soruda)" (24.11.2025) AI yaşam döngüsünde kişisel veri işlenirse Kanun'un uygulandığını; hukuki sebep, yurt dışı aktarım, şeffaflık, ilgili kişi hakları ve güvenlik tedbirlerinin değerlendirilmesini öngörüyor. Rehberin tam metni bu ortamdan okunamadı — ayrıntı için resmi metin okunmalı.
- **Yalnızca otomatik analiz:** KVKK m.11 ilgili kişiye, münhasıran otomatik sistemlerle analiz sonucu aleyhine bir sonuç çıkmasına itiraz hakkı verir. Vizyonun "öğretmen kontrol edip onaylar" kuralı (§5.1, §5.5, §9) bu riski karşılar — **zorunlu tutulmalı.**

### 2.2 Yurt dışı boyutu
- LLM ve STT API'leri yurt dışındaysa her biri m.9 aktarımıdır: Tür 3 standart sözleşme + bildirim. Sağlayıcının "veri AB'de işlenir" seçeneği aktarımı ortadan kaldırmaz (AB de yurt dışı).
- Piyasa örneği: Minik İz Gemini kullanıyor ama yurt dışı aktarım hakkında hiçbir şey yazmıyor — bu norm değil, risk örneği.

### 2.3 Sağlık verisi (ilaç, alerji) — KVKK m.6
- Sağlık verisi **özel nitelikli kişisel veri**dir. 7499 ile m.6 yeniden düzenlendi; açık rıza dışında yeni işleme şartları eklendi ("açık rıza olmaksızın işleyebilecektir"). Sağlığa özgü istisna (koruyucu hekimlik, teşhis, tedavi vb.) **sır saklama yükümlülüğü altındaki kişiler/yetkili kurumlar** içindir; anaokulu öğretmeninin ilaç vermesinin buna girdiği kabul edilmemeli. ⚠️ Yeni m.6 bentlerinin lafzı resmi metinden doğrulanamadı → avukata.
- **Önerilen hukuki sebep:** velinin ilaç talep/onay formu = **açık rıza** (zaten iş akışının kendisi). Norm: Minnak DPA "rızası olmayan çocuğun alerji ve ilaç bilgisi girilmez", teşhis/rapor girilmez.
- Özel nitelikli veri için Kurul'un "yeterli önlemler" kararı (2018/10) gereği ek teknik/idari tedbirler (erişim kısıtı, log, şifreleme, personel eğitimi) beklenir. ⚠️ Kararın 7499 sonrası güncel hali doğrulanmalı.
- **AI'a hiç gönderilmemeli:** ilaç, alerji, sağlık notları LLM/STT yüküne girmez. Vizyon §5.7 "AI hiçbir zaman ilaç/doz kararı vermez" ile uyumlu.

### 2.4 En aza indirme ve takma ad
- Norm (≥3 okundu): Educa/Ovivio yalnız yazılı metni gönderiyor; Storypark çocuğun adı, yaşı, cinsiyetini ABD LLM'lerine gönderiyor; Famly eğitimde kullanmıyor. → Norm: "metin gönderilir, kimlik verisi asgari".
- **Önerilen:** LLM'e yalnız gözlem metni + yaş grubu; soyadı, T.C. kimlik, veli adı, okul adı, sağlık verisi gönderilmez. Ad → yer tutucu (`{child}`) değişimi uygulama tarafında yapılır ve geri yerleştirilir. Bu, vizyon §11 "AI sistemlerine aktarılan verilerin sınırlandırılması" sahip gereksinimidir; `required by: owner requirement (vision §11)`, yasal zorunluluk değil ama m.4 ölçülülük ilkesine destek.
- Serbest metindeki isimleri (öğretmen başka çocuğun adını yazarsa) yakalamak için sınıf listesine göre basit isim maskeleme — kalan risk kabul edilir; tam NER above-norm.

### 2.5 Ses (STT)
- Öğretmen sesi = öğretmenin kişisel verisi; sınıf ortamında kaydedilirse çocuk sesleri de girer. Kimlik doğrulama için kullanılmadıkça ses kaydı biyometrik veri sayılmaz (⚠️ needs-verification), ama çocuk sesi hassas bağlamdır.
- **Önerilen:** yalnız öğretmen dikte'si (bas-konuş), sürekli sınıf kaydı yok; ses dosyası transkripsiyon sonrası silinir (saklama yok); STT sağlayıcısında veri saklama/eğitim kapalı. Veli sesli girişi (§6) için de aynı kural.
- **Above-norm:** STT'yi self-host (Whisper/faster-whisper, MIT) Türkiye'de/AB'de kendi sunucumuzda çalıştırmak → STT için m.9 alıcısı kalkar. Maliyet: GPU/ops; Türkçe konuşma WER'i yüksek (research-2 A5: konuşma dilinde ≈0,44). `required by: none`.

### 2.6 Eğitim yasağı ve saklama
- Norm (≥3): Famly, Educa, Storypark "müşteri verisiyle model eğitilmez" diyor. Vizyon §11 de zorunlu kılıyor.
- **Koşul:** sağlayıcı sözleşmesinde (kurumsal/API şartları) eğitimde kullanmama ve sınırlı saklama (kötüye kullanım izleme süresi dahil) yazılı olmalı; tüketici sürümü (chat arayüzü) kullanılmaz. Sağlayıcının güncel şartları seçim anında okunmalı (needs-verification — şartlar değişebilir).

### 2.7 Veli şeffaflığı ("AI destekli" etiketi)
- Norm karışık: Brightwheel AI etiketliyor; Famly veliye AI kullanıldığını göstermiyor. → norm **partial**.
- Önerilen: okul aydınlatma metninde AI işleme + yurt dışı sağlayıcı yazılır (m.10 — bu yasal); rapor üzerinde küçük "AI desteğiyle hazırlandı, öğretmen onayladı" etiketi. Etiket maliyeti çok düşük, KVKK AI rehberinin şeffaflık vurgusu ve çocuk verisi bağlamı nedeniyle önerilen yola alındı; Helin isterse kaldırılabilir (accept: veli AI kullanımını yalnız aydınlatma metninden öğrenir).

---

## 3. Soru 3 — Çocuk fotoğraf ve videoları

### 3.1 Rıza modeli
- Fotoğraf paylaşımı eğitim hizmetinin zorunlu parçası değildir → hukuki sebep **veli açık rızası**. Kurul 2021/572 sayılı karar, okulun imzalı veli rıza formuyla çocuk fotoğrafı kullanımını; 2022/776 sayılı karar ise velinin rızası olmadan çocuk verisinin ticari tanıtımda kullanılmasını ele almıştır (research-1 A4; karar metinleri bu ortamdan okunamadı).
- Norm (≥3 okundu): Minnak — fotoğraf onayı her öğrencinin kartında, onaysız çocuğa fotoğraf eklenemez, etkinlik fotoğrafı yalnız o sınıfın velilerine; Okulum Mobil ve Minik İz — dijital fotoğraf izin formu.
- **Önerilen model (çocuk başına, kullanım başına):**
  1. `gallery_own_parent` — çocuğun kendi velisine özel galeri.
  2. `gallery_class_parents` — çocuğun göründüğü grup fotoğraflarının sınıf velilerine gösterilmesi.
  3. `marketing` — okul sosyal medya/tanıtım; **varsayılan kapalı**, ayrı onay.
- Grup fotoğrafında rızası olmayan çocuk varsa: fotoğraf o çocuğun etiketiyle sınıfa açılamaz (Minnak gibi engelle). Otomatik bulanıklaştırma/yüz tanıma **above-norm** ve yüz tanıma biyometrik veri riskini doğurur — önerilmez.
- Rıza geri alınınca ilgili içerik görünürlükten kaldırılır (Minnak DPA'sı aynı yükümlülüğü okula yüklüyor).
- Velinin indirip başka yerde paylaşmasını teknik olarak engellemek mümkün değil; okul kuralları ve kullanım şartlarında "sınıf fotoğrafları paylaşılamaz" maddesi norm-uyumlu en ucuz önlem.
- Fotoğraf erişimi süreli imzalı URL ile (Minnak normu); kalıcı açık URL yok.

### 3.2 Saklama ve abonelik sonrası (vizyon §5.3)
- KVKK m.7: işleme amacı kalkınca silme/yok etme/anonimleştirme; Kişisel Verilerin Silinmesi Yönetmeliği periyodik imha (en geç 6 ay) öngörür ⚠️ (süre doğrulanmalı).
- **Önerilen (norm):** sözleşme bitince okul zincirine **90 gün** ihracat penceresi, ardından canlı sistemden silme; yedeklerde yedek döngüsü sonunda silinme (döngü süresi yazılı olmalı — Minnak bunu yazmamış, biz yazmalıyız). Okul içinde: çocuk okuldan ayrılınca okulun belirlediği süre sonunda silme.
- Vizyonun "dijital anı albümü" hedefi: okul bitmeden veliye **albümü indirme** imkânı (zip) — veriyi AL KIDS'te tutmadan hedefi karşılar.
- **Above-norm/ürün kararı:** okul ayrıldıktan sonra albümün AL KIDS'te veli hesabında devam etmesi → AL KIDS veri sorumlusu olur, veliden ayrı açık rıza + ayrı aydınlatma gerekir. `decision_needed: true`.

---

## 4. Soru 4 — Lisanslar (research-2 §B4 teyidi)

| Grup | Örnekler | SaaS (sunucu) | Mobil uygulama | Karar |
|---|---|---|---|---|
| AGPL-3.0 | Canvas, ToolJet, Zitadel v3+, Synapse, Mattermost kaynak | Değiştirip ağ üzerinden sunarsak kaynak açma yükümlülüğü; kodu ürüne gömmek kapalı kaynağı tehdit eder | Gömülemez | **Kaçın.** Değiştirilmemiş, ayrı servis olarak çalıştırma savunulabilir ama → **avukata** (yalnız güçlü sebep varsa). |
| GPL-2/3 | Gibbon, RosarioSIS, openSIS, Frappe Education, Moodle, Tinode, Budibase | Değiştirilmemiş kendi sunucumuzda kullanım dağıtım sayılmaz (GPL'de "ağ" tetikleyicisi yok); kod kopyalamak türev eser riski | Uygulamaya girerse dağıtımdır; App Store şartları ile GPL uyumsuzluğu bilinen sorun | **Kaçın** (kod kopyalama ve mobil). Yalnız fikir/şema ilhamı güvenli. |
| Kaynağı açık, OSI değil | Directus MSCL-1.0-GPL | Küçük kuruluşlar (<50 çalışan ve <5M $ gelir) için ücretsiz hibe; eşik aşılınca ticari lisans; sürüm 4 yıl sonra GPL-3.0 olur | — | **Kaçın** (büyüyünce lisans bedeli + kilitlenme). Kullanılacaksa → **avukata**. Eşik ifadesi kaynaklarda tutarsız ("total finances" / "annual revenue"). |
| Open-core | Novu, Rocket.Chat, Tolgee | Çekirdek MIT/Apache güvenli; `ee/` / enterprise dizinleri tescilli | Aynı | **Güvenli, koşullu:** enterprise dizinlerinden import yok; CI'da kontrol. |
| Bilinmiyor | formatjs (GitHub lisans algılamadı), openSIS | — | — | **Doğrula:** paket `package.json` `license` alanı ve LICENSE dosyası okunmadan eklenmez. |
| Değiştirilmiş MIT | OneSignal SDK | — | Mobilde | **Doğrula:** ek maddeyi oku; muhtemelen kullanım şartı (hizmetle birlikte kullanma) içeriyor. |
| MIT / Apache-2.0 / BSD | Supabase, Whisper, faster-whisper, vosk | — | — | **Güvenli** (atıf/NOTICE dosyası yükümlülüğü). |

**Koşul:** CI'da lisans izin listesi (MIT, Apache-2.0, BSD-2/3, ISC, MPL-2.0 dosya bazında) ve ret listesi (AGPL, GPL, SSPL, BUSL/MSCL, lisanssız). Mobil uygulamada "Açık kaynak lisansları" ekranı (atıf yükümlülüğü). Hazır araçlar: `license-checker` / Flutter `LicenseRegistry`.

---

## 5. Risk listesi (önem sırasına göre)

### LR-001 — Yurt dışı alt işleyenlere güvencesiz sürekli aktarım [CRITICAL]
**Alan:** Cross-border transfer · **Kanıt:** research-2 A6 ("any foreign-hosted BaaS… cloud STT, push relay or AI API receiving child data is a cross-border transfer"); vizyon §5.1 (sesli anlatım), §9 (AI) · **Dayanak:** KVKK m.9 (7499 sonrası), Aktarım Yönetmeliği m.14 · **Maruziyet:** hukuka aykırı aktarım, m.18 idari para cezası, okul zincirinin ihale/denetimde AL KIDS'i elemesi · **Norm:** partial — Minnak (minnak.app/dpa) standart sözleşme + bildirim · **Engel:** **evet** — kanuni aktarım şartı; gerçek çocuk verisiyle canlıya/pilota çıkışı bağlar, geliştirmeyi bağlamaz · **Seçenekler:** önerilen: her yurt dışı alıcıyla Tür 3 standart sözleşme (Türkçe, değiştirilmemiş, tarihli imzalı) + 5 iş günü bildirim · above-norm: Türkiye'de barındırma (yalnız DB/storage için çözer) · accept: yok (kabul edilemez — engel) · **Efor:** M · **Durum:** inferred (kod yok)

### LR-002 — Sağlayıcı Türk standart sözleşmesini imzalamayabilir [HIGH]
**Alan:** Cross-border transfer · **Kanıt:** Chambers TMT 2026 Türkiye ("global technology companies may resist Turkish-law standard contractual clauses"); vendor imzası doğrulanmadı · **Maruziyet:** seçilen BaaS/LLM ile yasal aktarım yapılamaz, geç fark edilirse taşıma maliyeti · **Engel:** hayır (seçim öncesi doğrulama) · **Seçenekler:** önerilen: BaaS/LLM/STT seçiminden önce her sağlayıcıdan yazılı teyit · above-norm: Türkiye'de barındırma + self-host STT · accept: seçimi teyitsiz yap, sonra taşınma riskini al · **Efor:** S · **Durum:** needs-verification

### LR-003 — Sağlık verisinin (ilaç/alerji) hukuki sebebi ve AI'dan dışlanması [HIGH]
**Alan:** Data privacy (özel nitelikli) · **Kanıt:** vizyon §5.7 (satır 181–187) · **Dayanak:** KVKK m.6 (7499 sonrası), Kurul 2018/10 yeterli önlemler · **Norm:** Minnak DPA — rızasız ilaç/alerji girilmez · **Engel:** hayır · **Seçenekler:** önerilen: veli ilaç formu = açık rıza kaydı; sağlık alanları AI yükünden hariç; rol bazlı erişim + log · accept: — · **Efor:** M · **Durum:** inferred

### LR-004 — Fotoğraf/video rıza modeli [HIGH]
**Alan:** Consent · **Kanıt:** vizyon §5.3 (satır 121–131) · **Dayanak:** KVKK m.5 açık rıza; Kurul 2021/572, 2022/776 · **Norm:** Minnak, Okulum Mobil, Minik İz — dijital fotoğraf izni (Minnak çocuk başına zorunlu) · **Engel:** hayır · **Seçenekler:** önerilen: çocuk başına 3 bayrak, pazarlama varsayılan kapalı, rızasız çocuk grup fotoğrafında engellenir · above-norm: yüz bulanıklaştırma (önerilmez) · accept: tek genel rıza — sınıf velilerine istem dışı ifşa riski · **Efor:** M · **Durum:** inferred

### LR-005 — AI sağlayıcısında eğitim/saklama şartları [HIGH]
**Alan:** Data privacy · **Kanıt:** vizyon §11 ("model eğitimi amacıyla izinsiz kullanılmaması") · **Norm:** Famly, Educa, Storypark — eğitim yok · **Seçenekler:** önerilen: yalnız kurumsal/API şartlarıyla, eğitim kapalı, saklama süresi yazılı sağlayıcı · accept: — · **Efor:** S · **Durum:** needs-verification (sağlayıcı şartları)

### LR-006 — Okul ↔ AL KIDS veri işleme sözleşmesi (DPA) ve aydınlatma şablonu [HIGH]
**Alan:** Contracts · **Kanıt:** müşteri kararı (çok şubeli zincir) · **Dayanak:** KVKK m.10, m.12 · **Norm:** Minnak DPA + veli aydınlatma/açık rıza şablonu · **Seçenekler:** önerilen: DPA (roller, alt işleyen + ülke listesi, silme, ihlal bildirimi) + okula aydınlatma ve açık rıza şablonları · **Efor:** M (avukat yazımı) · **Durum:** inferred

### LR-007 — LLM yükünde veri en aza indirme [MEDIUM]
**Alan:** Data privacy · **Kanıt:** vizyon §9, §11 · **Norm:** Educa yalnız metin; Storypark ad/yaş/cinsiyet gönderiyor · **Seçenekler:** önerilen: ad yer tutucu, soyadı/ID/okul/sağlık yok · above-norm: NER tabanlı tam anonimleştirme · accept: adla gönder (Storypark seviyesi) · **Efor:** S · **Durum:** inferred

### LR-008 — Ses kaydı kapsamı ve saklanması [MEDIUM]
**Alan:** Data privacy · **Kanıt:** vizyon §5.1, §6 · **Seçenekler:** önerilen: bas-konuş dikte, transkripsiyon sonrası ses silinir · above-norm: self-host Whisper · **Efor:** S · **Durum:** inferred

### LR-009 — Abonelik sonrası saklama/silme tanımsız [MEDIUM]
**Alan:** Data retention · **Kanıt:** vizyon §5.3 ("ayrıca tanımlanmalıdır") · **Norm:** Minnak 90 gün kopya + silme · **Seçenekler:** önerilen: 90 gün ihracat, sonra silme, yedek döngüsü yazılı; veliye albüm indirme · above-norm: AL KIDS'te veli albümü devamı (rol değişir) · **Efor:** M · **Durum:** inferred

### LR-010 — Veli-doğrudan AI özelliğinde rol belirsizliği [MEDIUM] ⚠️ JURISDICTION
**Alan:** Data privacy · **Kanıt:** vizyon §6 "AI Destekli Ebeveyn Rehberi" · **Seçenekler:** önerilen: MVP'de okulun hizmeti olarak çerçevele (okul = veri sorumlusu); avukata rol teyidi · **Efor:** S · **Durum:** needs-verification

### LR-011 — Copyleft/source-available bağımlılık sızması [MEDIUM]
**Alan:** IP & licensing · **Kanıt:** research-2 B4 · **Seçenekler:** önerilen: CI lisans izin listesi + mobil lisans ekranı · **Efor:** S · **Durum:** observed (araştırma notunda)

### LR-012 — AI çıktısının veliye etiketlenmesi [LOW]
**Alan:** Transparency · **Norm:** partial (Brightwheel etiketli, Famly değil) · **Seçenekler:** önerilen: "AI desteğiyle, öğretmen onaylı" etiketi · accept: yalnız aydınlatma metni · **Efor:** S

### LR-013 — Push bildirim içeriğinde kişisel veri [LOW]
**Alan:** Cross-border / communications · Push içeriği Apple/Google üzerinden geçer. Önerilen: bildirim metni genel ("Yeni günlük rapor var"), çocuk sağlık/gözlem içeriği yok. **Efor:** S

### LR-014 — VERBİS ve ihlal bildirimi hazırlığı [INFO]
Okul zincirleri veri sorumlusu olarak VERBİS kaydı yükümlülüğü kapsamında olabilir (eşikler avukata); veri ihlalinde Kurul'a 72 saat bildirim pratiği (Kurul 2019/10) için DPA'da AL KIDS'in okula gecikmesiz bildirim yükümlülüğü yazılmalı. ⚠️ needs-verification

---

## 6. MVP kabul kriterlerine girecek sert koşullar

1. **Aktarım kapısı:** Gerçek çocuk/veli/öğretmen verisi, yurt dışındaki hiçbir sisteme (DB, storage, LLM, STT, push, e-posta, CDN, hata izleme) o alıcıyla imzalı ve Kurum'a 5 iş günü içinde bildirilmiş KVKK standart sözleşmesi olmadan gitmez. Alt işleyen listesi (ad, ülke, sözleşme tarihi, bildirim tarihi) tutulur. Test/demo ortamında yalnız sahte veri.
2. **Sağlayıcı teyidi:** BaaS, LLM ve STT seçimi `docs/decisions.md`'ye yazılmadan önce sağlayıcının Türk standart sözleşmesini değiştirilmeden imzalayacağı yazılı teyit edilir; edilmezse Türkiye'de alternatif seçilir.
3. **Sağlık verisi:** İlaç/alerji kaydı, veli onayı (açık rıza) kaydı olmadan girilemez; sağlık alanları hiçbir AI isteğine girmez (test: AI payload oluşturucusu sağlık alanlarını içermez); erişim yalnız yetkili rol; her okuma/yazma denetim kaydına düşer.
4. **AI yükü:** LLM'e yalnız gözlem metni + yaş grubu gider; çocuk adı yer tutucuya çevrilir; soyadı, kimlik no, veli/okul adı gönderilmez (test ile). Sağlayıcı kurumsal/API şartlarıyla, eğitim kapalı.
5. **İnsan onayı:** AI üretimi hiçbir içerik öğretmen onayı olmadan veliye veya akademiye gitmez; onaylanan içerik "AI desteğiyle hazırlandı, öğretmen onayladı" etiketi taşır; özel gözlem notları veli ekranına asla düşmez (test).
6. **Ses:** Yalnız bas-konuş dikte; ses dosyası transkripsiyon sonrası silinir; sağlayıcıda saklama/eğitim kapalı.
7. **Fotoğraf rızası:** Çocuk başına `gallery_own_parent`, `gallery_class_parents`, `marketing` (varsayılan kapalı) bayrakları; rızasız çocuk etiketli içerik ilgili kitleye görünmez (test); rıza geri alınınca içerik görünürlükten kalkar; medya yalnız süreli imzalı URL ile.
8. **Saklama/silme:** Sözleşme bitiminde 90 gün ihracat penceresi, sonra canlı veriden silme; yedek döngüsü süresi yazılı; veliye albüm indirme.
9. **Sözleşme paketi:** Okul zinciriyle DPA (roller, alt işleyen + ülkeler, silme, ihlal bildirimi) ve okula veli aydınlatma metni + açık rıza şablonu canlıya çıkıştan önce hazır.
10. **Lisans kapısı:** CI'da lisans izin listesi; AGPL/GPL/SSPL/BUSL/MSCL/lisanssız paket build'i kırar; mobilde açık kaynak lisansları ekranı.
11. **Okullar arası izolasyon** (CLAUDE.md'de zaten zorunlu): RLS + "A okulu B'yi göremez" testleri; fotoğraf storage yolları da tenant kapsamlı.

## 7. Gerçek avukat gereken maddeler

1. Standart sözleşme türü (Tür 3 vs Tür 2) ve "veri aktaran" sıfatının AL KIDS mı okul mu olacağı; bildirimi kimin yapacağının sözleşmeye yazılması.
2. DPA, veli aydınlatma metni ve açık rıza formlarının yazımı (çocuk, sağlık, fotoğraf, AI, yurt dışı).
3. 7499 sonrası m.6'nın güncel lafzı: ilaç kaydı için açık rıza dışında bir şart (ör. hukuki yükümlülük — MEB/özel öğretim kurumları mevzuatı) var mı.
4. Veli-doğrudan AI özelliği ve okul sonrası albüm devamında AL KIDS'in veri sorumlusu olup olmadığı.
5. Okul öncesi kayıtları için MEB/e-Okul ve özel öğretim kurumları mevzuatındaki asgari saklama süreleri (silme politikasıyla çakışma).
6. VERBİS kaydı ve ihlal bildirim yükümlülüğünün AL KIDS ve okul zinciri için kapsamı.
7. AGPL bir bileşenin değiştirilmeden ayrı servis olarak kullanılması gündeme gelirse.
8. Kişisel Verilerin Silinmesi Yönetmeliği periyodik imha süresi ve yedeklere uygulanışı.

Tahmini maliyet: tek seferlik KVKK paketi (DPA + aydınlatma + rıza + standart sözleşme süreci) için bir KVKK avukatından teklif alınmalı — tutar uydurulmadı.

---

## Kaynaklar (erişim 2026-11-28)

Resmi (kvkk.gov.tr TLS hatası nedeniyle içerik arama özetleriyle doğrulandı):
- KVKK — Yurt Dışına Aktarım: https://www.kvkk.gov.tr/Icerik/2053/Yurtdisina-Aktarim
- KVKK — Standart Sözleşmeler: https://www.kvkk.gov.tr/Icerik/7929/Standart-Sozlesmeler · İngilizce: https://kvkk.gov.tr/Icerik/7991/Standard-Contracts
- KVKK — Standart Sözleşme Bildirim Modülü duyurusu: https://www.kvkk.gov.tr/Icerik/8043/Standart-Sozlesme-Bildirim-Modulu-Hakkinda-Kamuoyu-Duyurusu
- KVKK — Standart sözleşmelerde dikkat edilecek hususlar: https://www.kvkk.gov.tr/Icerik/8170/Yurt-Disina-Kisisel-Veri-Aktariminda-Kullanilacak-Standart-Sozlesmelerde-Dikkat-Edilmesi-Gereken-Hususlara-Iliskin-Kamuoyu-Duyurusu
- KVKK — İdari para cezası tutarları: https://www.kvkk.gov.tr/Icerik/8145/6698-sayili-kisisel-verilerin-korunmasi-kanunu-kapsaminda-idari-para-cezasi-tutarlari
- KVKK — Özel nitelikli verilerin işlenme şartları: https://www.kvkk.gov.tr/Icerik/8364/Ozel-Nitelikli-Kisisel-Verilerin-Islenme-Sartlari
- KVKK — Üretken Yapay Zekâ Rehberi (15 Soruda): https://www.kvkk.gov.tr/Icerik/8547/uretken-yapay-zeka-ve-kisisel-verilerin-korunmasi-rehberi-15-soruda
- KVKK — Kurul 2021/572: https://kvkk.gov.tr/Icerik/7118/2021-572 · 2022/776: https://www.kvkk.gov.tr/Icerik/7572/2022-776
- Aktarım Yönetmeliği m.14 (İngilizce çeviri): https://prighter.com/resources/laws/turkish-kvkk/by-laws/the-procedures-and-principles-for-the-transfer-of-personal-data-abroad/articles/article-14

İkincil:
- Erdem & Erdem — 7499 değişiklikleri: https://www.erdem-erdem.av.tr/bilgi-bankasi/kisisel-verilerin-korunmasi-kanununda-neler-degisti
- Erdem & Erdem — 2026 cezaları: https://www.erdem-erdem.av.tr/bilgi-bankasi/6698-sayili-kisisel-verilerin-korunmasi-kanunu-kapsamindaki-idari-para-cezalari-guncellendi
- Kazım Ceylan — ceza hesaplama: https://www.kazimceylan.av.tr/kvkk-idari-para-cezasi-hesaplama
- imer.av.tr — standart sözleşme rehberi: https://imer.av.tr/kvkk-araclari/yurt-disina-veri-aktarimi-standart-sozlesme-rehberi
- EY — KVKK yayını: https://ey.com/content/dam/ey-unified-site/ey-com/tr-tr/services/law/documents/ey-tr-kisisel-verilerin-korunmasi.pdf
- Chambers TMT 2026 Türkiye: https://practiceguides.chambers.com/practice-guides/tmt-2026/turkey/trends-and-developments/O26312
- Directus lisans: https://directus.io/mscl · https://directus.com/resources/directus-v12-license-change

Piyasa normu (okunan):
- Minnak DPA: https://www.minnak.app/dpa · ana sayfa: https://www.minnak.app/
- Okulum Mobil: https://okulummobil.com.tr/
- Minik İz: https://minikiz.com.tr/
- Storypark, Famly, Brightwheel, Educa/Ovivio: research-1 A4 bağlantıları
