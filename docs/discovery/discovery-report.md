# AL KIDS — Ürün Keşfi Raporu (#1–#4)

Tarih: 2026-11-28 · Hazırlayan: Burhan (ürün) · Durum: **TASLAK — Helin onayı bekliyor. MVP kesinleşmedi, geliştirme başlamadı.**

Kaynaklı ayrıntılar:
- Rakip analizi (#1): `research-1-competitors.md` (12 ürün × 17 özellik tablosu, tüm kaynak linkleri)
- Altyapı araştırması (#2): `research-2-infrastructure.md` (50+ kaynak, GitHub API verileri)

Etiketler: **[D]** = kaynakla doğrulanmış bulgu · **[Ü]** = üretici beyanı (bağımsız doğrulanmamış) · **[Ö]** = bizim önerimiz.

---

## 1. Doğrulanmış bulgular (özet)

### 1.1 Pazar
- **[D]** Türkiye 2025-26: 1.739.723 okul öncesi öğrenci ([MEB](https://www.meb.gov.tr/20252026orgunegitimistatistikleriaciklandi/haber/42058/tr)). Özel kurum payı %18,8 (2024-25, MEB duyurusunun arama özetinden).
- **[D]** Temel işlevler ucuz ve yaygın: Minnak ₺399/öğrenci/yıl ([minnak.app](https://www.minnak.app/)), Minimini 20 TL/kullanıcı/ay ([miniminiokul.com](https://miniminiokul.com/anaokulu-yonetim-yazilimi/)), Kreş Cepte ₺1.999,99/ay ([App Store](https://apps.apple.com/tr/app/id6751167449)).
- **[D]** Her üründe ortak "masa bahsi": devam, günlük defter (yemek/uyku/duygu), foto/video, mesaj, duyuru. Türkiye'de ek olarak aidat, servis ve "okula geliyorum" yaygın.

### 1.2 En yakın rakip: Minik İz
- **[D]** "Minikiz" aslında **Minik İz** ([minikiz.com.tr](https://minikiz.com.tr/)); minikiz.com park edilmiş bir alan adı.
- **[Ü]** MEB kazanımları, EDE gözlemleri, haftalık eğitim planı, onay formları ve isteğe bağlı Gemini AI'ı var. AI haftalık ve yıl sonu rapor metni taslağı çıkarıyor.
- **[D]** Sitesinde AI'a giden verinin nereye gittiğine dair tek satır yok.

### 1.3 Rakiplerde AI
- **[D]** AI'ın çoğu "metni düzelt" seviyesinde (Famly Sidekick, Educa, Ovivio).
- **[D]** Gözlemlerden özet üretenler yalnızca Storypark, Kinderpedia ve Minik İz.
- **[Ü]** "AI gözlem uydurmaz" taahhüdü yalnızca Storypark'ta var ([Storypark](https://www.storypark.com/blog/introducing-storypark-ai-carefully-considered-tools-for-ece)).
- **[D]** AI'ın zaman tasarrufunu bağımsız ölçen bir çalışma bulunamadı. Kinderpedia'nın "haftada 6–9 saat" iddiası üretici beyanı ([Kinderpedia](https://www.kinderpedia.co/en/features/kinderpedia-ai)).
- **[Ü]** Storypark çocuğun adını, yaşını ve cinsiyetini ABD'deki modellere gönderiyor ([bilgi notu](http://help.storypark.com/en/articles/10114616-storypark-assist-fact-sheet)).
- **[D]** Famly, öğretmen AI kullandığında veliye bunu göstermiyor ([help](https://help.famly.co/en/articles/9059315-sidekick)).

### 1.4 MEB uyumu
- **[D]** MEB 2024 programı dört gelişim alanı tanımlıyor: bilişsel, sosyal-duygusal ve değerler, dil, fiziksel ve sağlık. Değerlendirme e-Okul'da her kazanım için 4 seviyeli bir ölçekle yapılıyor ([MEB rehberi](https://tegm.meb.gov.tr/meb_iys_dosyalar/2025_05/30110555_gelisimraporu1.pdf)).
- **[D]** Vizyon dokümanının §5.5 bölümündeki alanlar farklı: sosyal-duygusal, STEM, erken okuryazarlık, dil. Akademi şablonu MEB'le eşleşmezse öğretmen aynı veriyi iki kez girer.

### 1.5 Sık görülen kullanıcı şikâyetleri
- **[D]** Bildirimler geç geliyor ya da hiç gelmiyor.
- **[D]** Medya yavaş yükleniyor.
- **[D]** Web ve mobil sürüm tutarsız davranıyor.
- **[D]** Çevrimdışı kullanım yok.
- **[D]** Ödeme ve fatura sorunları yaşanıyor.

Türkçe şikâyet verisi neredeyse yok. Bu nedenle öğretmen ve veli görüşmeleri gerekli.

### 1.6 Hazır altyapı
- **[D]** Olgun bir açık kaynak kreş platformu yok. Bulunan depolar ≤38 yıldızlı ve lisanssız ya da bakımsız.
- **[D]** Gibbon ve RosarioSIS aktif ve Türkçe destekli, ama GPL lisanslı PHP K-12 sistemleri. Yalnızca veri modeli için referans olabilirler.
- **[D]** Supabase'de okullar arası izolasyon veritabanı, dosya ve realtime katmanlarının hepsinde Postgres RLS ile sağlanıyor. Bu, CLAUDE.md kuralıyla birebir örtüşüyor. Frankfurt bölgesi ve pgaudit desteği var; Türkiye bölgesi yok.
- **[D]** Kaçınılacaklar:
  - PocketBase: arşivlenmiş ve 1.0 öncesi.
  - AdminJS: yaklaşık 16 aydır güncellenmiyor.
  - Fedena: 2020'den beri hareketsiz.
  - Refine: son 90 günde yalnızca 4 commit.
- **[D]** Lisans riski taşıyanlar:
  - AGPL: ToolJet, Zitadel v3+, Synapse, Mattermost kaynak kodu.
  - Kaynağı açık ama açık kaynak değil: Directus (MSCL).
- **[D]** Whisper large-v3 Türkçe benchmark'ta yaklaşık %6–8 kelime hata oranı veriyor. Konuşma dilindeki Türkçe sette bu oran %43,7'ye çıkıyor. Gerçek sınıf sesiyle test şart.
- **[D]** KVKK Md. 9 (7499 sayılı Kanun ile, 1.6.2024'ten beri): çocuk verisini alan her yurt dışı sunucu, bulut STT ya da AI API'si yurt dışı aktarım sayılır. Bunun için standart sözleşme imzalanıp Kurum'a bildirilmesi gerekir ([KVKK](https://www.kvkk.gov.tr/Icerik/2053/Yurtdisina-Aktarim)).

---

## 2. Farklılaştırma önerileri ve puanlama (#3) [Ö]

Puanlar 1 ile 5 arasında:
- **Değer:** müşteriye sağladığı fayda.
- **Maliyet:** 5 en ucuz, 1 en pahalı.
- **Ticari:** satış ve fark yaratma potansiyeli.
- **Toplam:** üç puanın toplamı, en fazla 15.

Puanlar araştırmaya dayalı ürün yargısıdır, ölçüm değildir. Pilotta doğrulanmalı.

### Öğretmen
| # | Öneri | Değer | Maliyet | Ticari | Toplam | Dayanak |
|---|---|---|---|---|---|---|
| Ö1 | Kısa veya sesli not → AI günlük veli raporu (öğretmen onaylar) | 5 | 3 | 5 | **13** | Vizyon §5.1; rakiplerde yalnızca "metin düzeltme" var |
| Ö2 | Toplu hızlı kayıt ("hepsi yedi" + yalnızca istisnaları işaretleme) | 5 | 4 | 4 | **13** | Vizyon §5.2; rakiplerde en çok vakit alan iş |
| Ö3 | Aylık gelişim raporu taslağı: her cümle kaynak gözleme bağlı, "yetersiz veri" uyarısı var | 5 | 2 | 5 | **12** | Hiçbir rakipte cümle düzeyinde kaynak bağlantısı yok |
| Ö4 | Akademi günlük planını görme, yapıldı işareti, öne çıkan hatırlatmalar | 4 | 4 | 4 | **12** | Vizyon §5.4; Türkiye'de yalnızca Minik İz'de haftalık plan var |
| Ö5 | e-Okul ölçeğine hazır çıktı (4 seviye, kopyalanabilir) | 4 | 3 | 5 | **12** | Çift girişi önler; uygulanabilirliği doğrulanmadı |
| Ö6 | İki not türü (veliye açık / özel gözlem) ve AI'ın sınıflandırma önerisi | 4 | 4 | 3 | **11** | Vizyon §5.6 |
| Ö7 | Çevrimdışı kayıt ve sonradan eşitleme | 3 | 2 | 3 | **8** | Brightwheel şikâyeti; maliyeti yüksek |

### Veli
| # | Öneri | Değer | Maliyet | Ticari | Toplam | Dayanak |
|---|---|---|---|---|---|---|
| V1 | Paylaşılan kayıt ve fotoğrafların anlık akışı, güvenilir bildirim | 5 | 4 | 4 | **13** | En sık şikâyet bildirimler; vizyon §4'te en çok kullanılan işlev |
| V2 | Çocuk bazında foto ve AI onayı, veliye görünen "AI destekli" etiketi | 4 | 4 | 4 | **12** | Minnak'ta foto onayı var; Famly'de etiket yok |
| V3 | Gelişim raporunu görüntüleme | 4 | 5 | 3 | **12** | Ö3'ü yeniden kullanır |
| V4 | Öğretmenle mesajlaşma | 4 | 4 | 3 | **11** | Masa bahsi |
| V5 | AI haftalık ev etkinliği önerileri (tanı koymaz) | 3 | 3 | 4 | **10** | Hiçbir rakipte yok; tanı riski var |
| V6 | Velinin sesli veya yazılı gözlem girmesi | 2 | 3 | 2 | **7** | Talep kanıtı yok |

### Okul / şube yönetimi
| # | Öneri | Değer | Maliyet | Ticari | Toplam | Dayanak |
|---|---|---|---|---|---|---|
| Y1 | Öğretmen, sınıf, öğrenci, veli hesapları ve roller | 5 | 4 | 3 | **12** | Masa bahsi; okul izolasyonu buna dayanıyor |
| Y2 | Günlük rapor tamamlanma panosu | 4 | 4 | 3 | **11** | Vizyon §7 |
| Y3 | Duyurular | 4 | 5 | 2 | **11** | Masa bahsi |
| Y4 | İlaç akışı (veli onayı, uygulama kaydı) | 4 | 3 | 3 | **10** | Vizyon §5.7; mevcut uygulamada kullanılmıyor |
| Y5 | Aidat ve ödeme | 3 | 2 | 3 | **8** | Türkiye'de yaygın, vizyonda yok |
| Y6 | Yönetici AI soru-cevap (Brightwheel benzeri) | 2 | 2 | 2 | **6** | ABD'de bile pilot aşamasında |

### Üst yönetim / akademi
| # | Öneri | Değer | Maliyet | Ticari | Toplam | Dayanak |
|---|---|---|---|---|---|---|
| A1 | Plan hazırlama ve şube veya sınıfa yayınlama (ilk adım: dosya içe aktarma) | 5 | 3 | 5 | **13** | Türkiye'de bu akışı sunan rakip yok |
| A2 | Aylık rapor inceleme, geri bildirim ve revizyon döngüsü | 4 | 3 | 5 | **12** | Türkiye'de rakip yok |
| A3 | Pilotta zaman tasarrufunun ölçülmesi (rapor başına dakika, önce ve sonra) | 3 | 4 | 5 | **12** | Hiçbir rakip bağımsız rakam yayınlamıyor |
| A4 | Şubeler arası süreç panosu | 3 | 3 | 4 | **10** | Vizyon §8 |
| A5 | Merkezi ve şube bazlı duyuru | 3 | 4 | 3 | **10** | Vizyon §8 |

### Tüm rolleri kapsayan
| # | Öneri | Değer | Maliyet | Ticari | Toplam | Dayanak |
|---|---|---|---|---|---|---|
| K1 | KVKK'ya şeffaf AI: AI'a göndermeden önce isim gizleme, veriyle model eğitmeme, yurt dışı aktarım dayanağı, açık veri politikası | 4 | 3 | 5 | **12** | Minik İz ve Storypark bu konuda zayıf |
| K2 | Günlük defterde karakter sınırı olmaması | 4 | 5 | 3 | **12** | Vizyon §4 |

**Önerilen konumlandırma (doğrulanmalı):** "Türkiye'deki okul öncesi zincirleri için MEB uyumlu, KVKK'ya şeffaf, AI destekli dokümantasyon ve akademi platformu." Zaman tasarrufu pilotta ölçülecek.

---

## 3. MVP kapsam TASLAĞI (#4) [Ö] — kesin değil

| Grup | İşlevler | Gerekçe |
|---|---|---|
| **1. Olmazsa olmaz** | Y1 roller ve okul izolasyonu · Ö2 toplu hızlı kayıt · devam · V1 anlık akış ve bildirim · galeri ve V2 foto onayı · V4 mesaj · Y3 duyuru · K2 sınırsız not · denetim kaydı ve temel KVKK süreçleri | Bunlar olmadan ürün kullanılmaz; çocuk verisi gereği zorunlu |
| **2. Rekabet avantajı (MVP adayı)** | Ö1 AI günlük rapor · Ö3 aylık rapor taslağı (kaynaklı) · Ö4 + A1 plan akışı (basit) · A2 rapor inceleme · K1 şeffaf AI · A3 pilot ölçümü | En yüksek puanlar burada; Türkiye'de karşılığı yok |
| **3. Sonraki sürüm** | Ö5 e-Okul çıktısı (V2, önce doğrulama) · Y2 tamamlanma panosu (V2) · Y4 ilaç (V2, soru 3'e bağlı) · V3 rapor görüntüleme (Ö3 ile birlikte gelebilir) · V5 ebeveyn AI rehberi (V2) · Ö6 AI sınıflandırma (V2; MVP'de iki not türü elle seçilir) · A4, A5 (V2) · Ö7 çevrimdışı (V2) · V6 (V3) | Önce temel döngü pilotta kanıtlanmalı |
| **4. Şimdilik gereksiz** | Y6 yönetici AI soru-cevap · Y5 aidat ve ödeme · servis takibi · kendi sohbet sunucumuz · baştan çoklu AI ajanı | Düşük puan ya da vizyon dışı; mesajlaşma için tablo ve realtime yeterli |

---

## 4. Doğrulanmamış kritik konular
1. Akademinin gerçek rapor şablonu ve plan dosya formatı. Ö3, A1 ve Ö5 bunlara bağlı.
2. e-Okul gelişim raporu kreş ve gündüz bakımevlerinde de kullanılıyor mu, yoksa yalnızca MEB anaokullarında mı?
3. Veri nerede tutulacak? AB'de standart sözleşme ve bildirimle mi, yalnızca Türkiye'de mi? Tahsin'in hukuki görüşü gerekli.
4. Çocuk sesi bulut STT'ye gidebilir mi, yoksa Whisper kendi sunucumuzda mı çalışmalı?
5. Minik İz'in fiyatı, kullanıcı sayısı ve gerçek kullanıcı yorumları bilinmiyor.
6. Öğretmenlerin ve velilerin gerçek ihtiyaçları. Türkçe şikâyet verisi yok, görüşme gerekli.

## 4b. `docs/decisions.md` dosyasındaki 2026-11-26 kararlarıyla çakışmalar

Bu dosya araştırma bittikten sonra okundu. 2026-11-26 tarihli kayıtlarda stack, AI kapsamı ve PO kararları zaten var.

| Konu | 2026-11-26 kaydı | Bu raporun önerisi | Durum |
|---|---|---|---|
| AI kapsamı | "AI: tek özellik, aylık rapor taslağı; günlük rapor ve duyuru AI'ı kaldırıldı" | Ö1 (AI günlük rapor) MVP adayı | **Çakışıyor**, Helin kararı gerekli |
| Yönetim paneli | Next.js + shadcn/ui | #2 React Admin önerdi | Çakışıyor; mevcut karar geçerli, #2 önerisi yalnızca alternatif |
| Backend | Supabase + RLS | #2 de Supabase önerdi | Uyumlu |
| Mobil | Tek Expo uygulaması | #2'de Expo bir seçenek | Uyumlu |
| Veri yeri | Frankfurt önerisi, hukuki onay gerekli | Hukuki görüş bekleniyor | Uyumlu, açık |
| Ödeme | MVP'de yok | Y5 "şimdilik gereksiz" | Uyumlu |
| Akademi | Opsiyonel modül, `report_approvers` | D-001: zincirler ilk hedef | Uyumlu |
| Vizyon §15 | "Henüz teknoloji seçimi yapma" | Stack kararları 2026-11-26'da alınmış | Belge ile karar kaydı çelişiyor |

## 5. Sonraki adımlar (Helin onayından sonra)
- Tahsin hukuki görüş verecek: KVKK, yurt dışı aktarım, lisanslar, çocuk verisi.
- Dilber MVP kararını eleştirecek (charter §5a.3).
- Tech-lead kısa listeden stack kararını `docs/decisions.md` dosyasına yazacak.
- Vizyon dokümanı araştırma sonuçlarına göre güncellenecek (Helin onayıyla).
