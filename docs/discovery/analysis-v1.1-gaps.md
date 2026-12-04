# AL KIDS Analiz v1.1: açık noktalar listesi

**Tarih:** 3 Aralık 2026
**Kaynak:** `AL-KIDS-Urun-ve-Is-Analizi.md` v1.1 (30 Kasım 2026)
**Sıra (Helin, 3 Aralık 2026):** Önce dokümandaki eksikler netleşir. Ardından MVP, sonra tasarım kesinleşir. Yazılım bunlardan sonra başlar.

Her satır v1.1'de "açık", "ayrıca kesinleştirilecek" ya da "doğrulanacak" diye bırakılmış bir noktadır. **Öneri** sütunu ekibin varsayılan önerisidir; karar Helin'indir.

**Kim karar verir:**
- **H:** Helin bugün karar verebilir.
- **O:** Okul, Akademi ya da veliden öğrenilmesi gerekir; saha görüşmesinde sorulur.
- **T:** Ekip teknik öneri hazırlar, Helin onaylar.
- **L:** Hukuki görüş gerekir: önce Tahsin, sonra avukat.

## Alınan kararlar (Helin)

| Tarih | Madde | Karar |
|---|---|---|
| 2026-12-04 | M1 | Güvenli haftalık plan ve Akademi ders geri bildirimi (FR-04) MVP'de. |
| 2026-12-04 | M1, V3 | Veli ilaç bildirimi (FR-07) MVP'de. Sağlık verisi olduğu için hukuki görüş gerekir. |
| 2026-12-04 | V4, V5 | **Sınıf paylaşımı** MVP'de. Öğretmen kendi sınıfına özel duyuruları ve haftalık çalışmalara dayalı standart ev önerilerini buradan paylaşır. Veli yalnızca görüntüler; yorum ya da cevap yazamaz. Her çocuğa ayrı öneri (eski FR-21) ve yapay zekâ ile ebeveyn rehberi (FR-11) MVP'de yok. |
| 2026-12-04 | M1, K3, K4 | Branş dersi hatırlatması (FR-19) ve özel gün duyuruları (FR-18) MVP'de. Kulüp grupları (FR-16) ve veli randevusu (FR-17) sonraki sürümde. **Açık:** kulüp modülü olmadan branş programının nereden geleceği (her sınıfa haftalık branş programı girmek gibi). Helin bunu sonraki bir aşamaya bıraktı. |
| 2026-12-04 | M2 | Sesli not girişi teste bağlı. #6 Türkçe ses-yazı testi iyi sonuç verirse MVP'ye girer, vermezse sonraki sürüme kalır. |
| 2026-12-04 | G2 | Menüdeki tüm yemek kalemleri zorunlu. Yönetim menüyü girerken bir kalemi "isteğe bağlı" işaretleyebilir; isteğe bağlı kalem boş kalsa da kayıt tamamlanır. |
| 2026-12-04 | G3 | Devamsız işaretlenen çocuk için yemek ve uyku kaydı istenmez. Kayıt "gelmedi" etiketiyle tamamlanmış sayılır; velinin akışında "bugün okulda değil" görünür. |
| 2026-12-04 | G4 | Menüdeki bir kalem verilmediyse yönetim o günün menüsünü günceller (çıkarır ya da değiştirir); değişiklik tüm sınıflara yansır. Öğretmen yalnızca verilen kalemleri işaretler. |
| 2026-12-04 | G5 | Gönderilmiş günlük kaydı öğretmen aynı gün içinde düzeltebilir; veli "güncellendi" etiketini görür. Ertesi gün kayıt kilitlenir. |
| 2026-12-04 | G6 | Toplu sınıf işlemi yalnızca devam ve uyku için yapılır ("hepsi geldi", "hepsi uyudu"); ardından istisnalar düzeltilir. Yemek her çocuk için ayrı girilir. |
| 2026-12-04 | R2 | Onaylanmış aylık raporun eski sürümlerini yalnızca Akademi (pedagojik yetkili) ve okul yönetimi görür. Öğretmen yalnızca güncel sürümü görür, veli hiçbir sürümü görmez (BR-05). |
| 2026-12-04 | A4 | Akademi planı ve ekleri yalnızca uygulama içinde görüntülenir; indirme kapalıdır. Sayfada öğretmenin adı filigran olarak görünür, her erişim kayda alınır. Ekran görüntüsünü engelleme garantisi verilmez. |
| 2026-12-04 | V1 | Veli kendi çocuğunun albümündeki izinli içeriği indirebilir. Okulun aboneliği biterse veliye 90 gün indirme süresi tanınır, sonra içerik silinir. **Açık:** sürenin hukuken uygunluğu Tahsin'e sorulacak. |
| 2026-12-04 | V2 | Veli öğretmene her zaman mesaj yazabilir; bildirim öğretmene her saatte gider. Saat kısıtı yoktur. |
| 2026-12-04 | K4 | Branş hatırlatmasının zamanı ve kanalı ertelendi. Branş ve kulüp derslerinin işleyişi sahada öğrenildikten sonra karar verilecek (konuşulacaklar listesinde). |
| 2026-12-04 | P1 | Pilot başarı hedefi: aylık gelişim raporu süresi öğrenci başına 15–20 dakikadan **5 dakikanın altına** inmeli. |
| 2026-12-04 | P2 | Pilot tam ücretli sunulacak. Fiyat, kurulum ücreti ve sözleşme modeli henüz belirlenmedi. |

## Konuşulacaklar listesi (sahada öğrenilip sonra karar verilecek)

| Eklenme | Konu | Neden bekliyor |
|---|---|---|
| 2026-12-04 | Branş ve kulüp derslerinin işleyişi: hangi dersler var, sınıflar mı ayrı gruplar mı katılıyor, program kim tarafından ve ne sıklıkla değişiyor | Branş hatırlatması (K4) ve branş programının kaynağı bu bilgiye bağlı. Helin okulda mantığı öğrendikten sonra karar verilecek. |

## 1. MVP sınırı

| # | Konu (v1.1) | Kim | Öneri |
|---|---|---|---|
| M1 | "Öncelikli değerlendirme" listesindeki 7 modülün hangileri MVP'ye girer (§9) | H + O | Saha sonucuna kadar **güvenli haftalık plan + Akademi ders geri bildirimi** ve **veli ilaç bildirimi** MVP adayı. Haftalık öğrenci önerisi, AI ebeveyn rehberi, kulüp, randevu ve hatırlatmalar sonraki sürüme. |
| M2 | Sesle not girişi MVP'de mi (FR-01, §12.4) | H + T | MVP'de değil. Önce Türkçe ses-yazı testi (#6) yapılır, sonuç iyiyse eklenir. |
| M3 | Hangi modüller ilk satış için vazgeçilmez (§12.11) | O | Okul yöneticisine sorulur: "Bu olmadan geçiş yapmazsınız" dediği üç şey. |

## 2. Günlük kayıt ve yemek (FR-02)

| # | Konu | Kim | Öneri |
|---|---|---|---|
| G1 | Menü kaynağı: kim girer, ne sıklıkla | O | Yönetim haftalık menüyü panelden girer. Öğretmen menü giremez. |
| G2 | Hangi yemek kalemleri zorunlu | H | Menüdeki tüm kalemler zorunlu. Yönetim bir kalemi "isteğe bağlı" işaretleyebilir. |
| G3 | Devamsız öğrencinin yemek kaydı | H | Devamsız işaretlenen öğrenci için yemek kaydı istenmez; tamamlanmış sayılır. |
| G4 | Uygulanmayan kalem, menü değişikliği | H | Öğretmen kalemi "verilmedi" diye işaretler. Yönetim gün içinde menüyü değiştirebilir. |
| G5 | Gönderim sonrası düzeltme | H | Aynı gün içinde öğretmen düzeltebilir; veli "güncellendi" etiketini görür. Ertesi gün kilitlenir. |
| G6 | Toplu sınıf işlemi hangi alanlara uygulanır | H + tasarım | Devam ve uyku toplu; yemek her çocuk için ayrı. |
| G7 | Bağlantı koptuğunda kayıt | T | Taslak cihazda saklanır, bağlantı gelince gönderilir; mükerrer kayıt oluşmaz. |

## 3. Aylık rapor ve inceleme (FR-05, FR-06, §5)

| # | Konu | Kim | Öneri |
|---|---|---|---|
| R1 | Nihai gelişim alanları ve şablon (FR-06, §12.3) | O | Akademinin gerçek rapor şablonu istenir. MEB 2024 programındaki 4 alanla uyumu kontrol edilir. |
| R2 | Onaylı raporların arşiv ve sürüm erişimi (BR-06, §12.5) | H | Eski sürümleri yalnızca pedagojik yetkili ve yönetim görür; öğretmen yalnızca son sürümü görür. |
| R3 | Rapor teslim takvimi | O | Akademiye sorulur: ayın son günü mü, sonraki ayın ilk haftası mı? |

## 4. Akademi eğitim akışı (FR-04)

| # | Konu | Kim | Öneri |
|---|---|---|---|
| A1 | Dosya Online entegrasyonu | O + T | MVP'de yok; Akademi dosyaları kendisi yükler. Entegrasyon izni sonra sorulur. |
| A2 | Dosya formatları, boyut, çevrimdışı kullanım, yazdırma | O | Akademiden gerçek bir haftalık plan ve ek örneği istenir. |
| A3 | Ders geri bildiriminin zorunlu alanları ve gönderim zamanı | O | Önerilen 3 alan: "verim aldım / zorlandım / öneri". Haftalık genel değerlendirme isteğe bağlı. |
| A4 | Materyal koruma düzeyi: filigran, indirme kapalı | H + L | Uygulama içinde görüntüleme, indirme kapalı, isim filigranı, erişim kaydı. Ekran görüntüsünü engelleme garantisi verilmez. |

## 5. Veli tarafı

| # | Konu | Kim | Öneri |
|---|---|---|---|
| V1 | Albüm saklama süresi, abonelik bitince erişim, silme, indirme (FR-03) | H + L | Veli kendi çocuğunun izinli içeriğini indirebilir. Abonelik bitince 90 gün erişim, sonra silme. Süreler Tahsin'e sorulur. |
| V2 | Mesajlaşma sınırları ve öğretmen çalışma saatleri (FR-10) | H | Mesaj her zaman yazılabilir; öğretmene bildirim yalnızca okul saatlerinde gider. Hafta sonu sessiz. |
| V3 | İlaç bildirimi veri alanları, düzeltme, saklama (FR-07) | O + L | Okulun bugünkü ilaç formu istenir. İlaç bildirimi sağlık verisidir; açık rıza ve saklama süresi Tahsin'e sorulur. |
| V4 | Haftalık öğrenci önerisi: gönderilmeyen hafta, tatil, düzeltme (FR-21) | H | MVP dışıysa sonraya kalır. İçerideyse öneri isteğe bağlıdır; öğretmene cuma hatırlatması gider. |
| V5 | AI ebeveyn rehberinin erişim kapsamı ve gözden geçirme (FR-11) | H + L | Sonraki sürüm. Çocuk verisiyle doğrudan veli–AI etkileşimi en yüksek riskli özellik. |

## 6. Operasyon modülleri (FR-16–FR-19)

| # | Konu | Kim | Öneri |
|---|---|---|---|
| K1 | Kulüp kuralları: dönem, deneme dersi, ana sınıf öğretmeninin erişimi | O | Okulda kulüp sayısı ve işleyişi sorulur. MVP dışı önerisi. |
| K2 | Randevu çakışma ve iptal kuralları (FR-17) | O | Okul bugün randevuyu nasıl yönetiyor, sorulur. MVP dışı önerisi. |
| K3 | Özel gün takvimi kaynağı ve istisnalar (FR-18) | O | Okulun kendi yıllık takvimi istenir. |
| K4 | Branş hatırlatması süresi ve kanalı (FR-19) | H | Bir gün önce, uygulama bildirimi. |

## 7. Yetki, yapay zekâ ve güvenlik

| # | Konu | Kim | Öneri |
|---|---|---|---|
| Y1 | Super Admin, yönetim ve pedagojik yetkili için ayrıntılı yetki matrisi (§12.10) | T | Şahika ve İffet bir taslak hazırlar, Helin onaylar. |
| Y2 | AI servis seçimi, değerlendirme seti, hata durumunda manuel akış, maliyet (§12.9) | T + L | Tek sağlayıcı. 20 kurgusal gözlemle doğruluk testi yapılır. AI çalışmazsa öğretmen elle yazar. Sağlayıcı sözleşmeleri #8'de. |
| Y3 | KVKK uzman değerlendirmesi (§8) | L | Pilot öncesi avukat görüşü alınır. Soru listesi `legal-review.md` içinde hazır. |

## 8. Pilot ve ticari

| # | Konu | Kim | Öneri |
|---|---|---|---|
| P1 | Pilot ölçütlerinin hedef değerleri (§10) | H + O | Rapor süresinin 15–20 dakikadan en az yarıya inmesi. Öğretmenin günlük kayıt tamamlama oranı %90. |
| P2 | Kurulum ücreti, abonelik fiyatı, sözleşme, mağaza modeli (§11) | H | Pilot sonrası belirlenir. Pilot ücretsiz mi ücretli mi, önce bu karar verilir. |

## 9. Repo kayıtlarında v1.1 ile çelişenler

| # | Konu | Öneri |
|---|---|---|
| C1 | `docs/decisions.md` 2026-11-30 kaydı: personel giriş-çıkışı "basit iç kullanım" | v1.1'e göre kaldırıldı diye işaretlensin. |
| C2 | `docs/decisions.md` 2026-11-26 kaydı: "rapor belirlenen tarihte veliye yayınlanır" | v1.1 BR-05'e göre iptal edildi diye işaretlensin. |
| C3 | v1.1 dosyası repoda yok | `docs/` altına konulup commit edilsin. |
