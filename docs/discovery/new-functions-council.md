# Yeni fonksiyon talepleri — Ekip değerlendirmesi ve kapsam önerisi

Tarih: 2026-11-29 · Sonucu toparlayan: Burhan · Durum: **ÖNERİ — Helin onayı bekliyor, geliştirme yok.** Güncelleme 2026-11-29: talep 8 (dönemlik karne) Helin kararıyla kapsam dışı. Karar soruları saha görüşmeleri bitene kadar askıda (`interview-guide.md`).
Girdi: `request-2026-11-28-new-functions.md`. Araştırma: `research-3-new-functions-competitors.md`, `research-4-new-functions-infrastructure.md`.
Bağımsız görüşler: Dilber (eleştiri), Sertaç (alternatif), Şahika (teknik), Tahsin (hukuk, avukat görüşü değil), İffet (güvenlik), Cem (öğretmen iş yükü).

## Puanlama (1–5; Maliyet 5 = ucuz, Risk 5 = düşük risk; toplam en fazla 15)

| # | Talep | Değer | Maliyet | Risk | Toplam | Öneri | MVP önceliği |
|---|---|---|---|---|---|---|---|
| 1 | Öğrenci giriş-çıkış + yetkili teslim | 5 | 3 | 3 | 11 | KÜÇÜLT: personel teslimi onaylar, yetkili kişi listesi (alma ve bilgi alma izni ayrı), veli "geliyorum", kapanışta "hâlâ okulda" uyarısı. QR ve konum yok. | **MVP** |
| 2 | Personel giriş-çıkış | 2 | 4 | 2 | 8 | KES: hazır PDKS ürünleri var; çalışan verisi ve iş hukuku yükü; biyometrik olursa engelli | Kapsam dışı |
| 3 | Servis giriş-çıkış | 3 | 4 (GPS'siz) / 1 (GPS) | 2 | 9 | DOĞRULA: okulun servisi varsa rehber personel "bindi/indi" dokunuşu; canlı konum yok | V2 (doğrulamaya bağlı) |
| 4 | Branş ve kulüp dersleri | 4 | 2 | 3 | 9 | KÜÇÜLT: branş öğretmeni rolü ve sınıf ataması; kulüp ücreti yok | **MVP** (yalnızca branş rolü; RLS'i etkilediği için erken yapılmalı); kulüpler V2 |
| 5 | Veli toplantısı randevusu | 3 | 3 | 5 | 11 | DOĞRULA: MEB'in randevu sistemi özel okulları kapsıyor mu? Kapsıyorsa: öğretmen saat aralığı açar, veli seçer | V2 |
| 6 | Belirli gün ve hafta bildirimleri | 3 | 4 | 4 | 11 | KÜÇÜLT: elle tutulan liste + hazır şablon; kampanya içeriği yok (İYS) | V2 |
| 7 | Branş dersi hatırlatmaları | 3 | 4 | 5 | 12 | TUT: ucuz, rakiplerde yok; 4'e bağlı | V2 |
| 8 | Dönemlik kazanım karnesi | 5 | 2 | 3 | 10 | TUT, koşullu: e-Okul'un 4 seviyesi saklanır, "Gözlemlenmedi" seviye değil ayrı bir işaret; AI seviye önerir, "Gözlemlenmedi"yi hiç seçmez; öğretmen onaylar; e-Okul aktarım ekranı | **MVP adayı** (e-Okul doğrulamasına bağlı) |

Puanlar araştırmaya ve ekip görüşüne dayalı ürün yargısıdır, ölçüm değildir.

## Helin'in çözüm önerilerine ekibin yanıtı

| Öneri | Ekip görüşü | Gerekçe |
|---|---|---|
| Ortak giriş-çıkış altyapısı | **İtiraz** (Şahika, Dilber) | Teslim, mesai ve konum farklı işler; personel ve çocuk verisi aynı yetki kuralını paylaşamaz. Ortak olan yalnızca arayüz kalıbı ve append-only olay kaydı; tablolar ayrı. |
| Merkezi okul takvimi | **İtiraz** (Şahika, Dilber, Sertaç) | Ayrı takvim motoru gereksiz. Asıl ihtiyaç zamanlanmış bildirim (pg_cron). Takvim, kaynak tablolar üzerinde salt okunur bir görünüm olarak sonra gelir. |
| 4 seçenekli ölçek | **İtiraz** (Dilber, Sertaç, Cem, araştırma) | e-Okul'da 4 başarı seviyesi var, "Gözlemlenmedi" seviye değil. 3 seviyeye indirmek bilgi kaybettirir ve öğretmeni çift girişe zorlar. |
| Gözlem → aylık → dönem entegrasyonu | **Küçült** (Dilber, Şahika) | Gözlemlerin kaynak bağlantısı korunur; aylık rapordan karneye yalnızca özet akar. Tam otomatik birleştirme maliyeti XL'e çıkarır ve öğretmen yükünü gizler. |
| AI değerlendirme önerisi, karar öğretmende | **Kabul, koşullu** (hepsi) | Kaynak gözlem yoksa öneri boş kalır; öğretmen satır satır onaylar. D-002'yi aşan yeni AI özelliği olduğu için ayrı karar kaydı (D-003) gerekir. |

## Açık fikir ayrılıkları

1. **Girişi kim işaretler?**
   - Cem: Veli kapıdaki dönen QR kodu okutsun, öğretmen yalnızca istisnaları işaretlesin. Gerekçe: sabah ve akşam saatlerinde öğretmene en az yük.
   - Sertaç, Şahika, İffet: Personel teslimi yetkili kişi listesinden onaylasın.
   - İffet BLOCK verdi: QR yalnızca bir telefonun kodu gördüğünü kanıtlar, çocuğu alan kişiyi değil; kodun fotoğrafı başkasına iletilebilir.
   - **Burhan:** Teslim alma (çıkış) personel onayıyla olur. Sabah girişinde veli QR'ı yalnızca yoklama kaydı olarak V2'de değerlendirilir.
2. **Belirli gün bildirimleri:**
   - Sertaç: otomatik zamanlanmış gönderim.
   - Dilber: öğretmenin tetiklediği hazır şablon; gerekçe, yanlış tarihte toplu bildirim riski.
   - **Burhan:** Hazır şablon, yönetim onayıyla zamanlanır.

## Listede olmayan öneriler

| Öneri | Değer | Maliyet | Risk | Kaynak |
|---|---|---|---|---|
| Akademi kapsama paneli: bu ay hiç gözlemi olmayan çocuklar, onay gecikmesi, şube bazında | 4 | 4 | 5 | Sertaç; D-001 ile uyumlu |
| e-Okul aktarım ekranı: puanlar e-Okul sırasıyla tek ekranda | 4 | 4 | 4 | Sertaç, Cem |
| Tek seferlik alma kodu: veli verir, personel doğrular; fotoğraf saklanmaz | 4 | 4 | 3 | Sertaç; İffet'in kuralıyla birlikte |
| Kapanışta "hâlâ okulda" uyarısı idareye gider | 5 | 4 | 5 | Cem, Sertaç (talep 1'e dahil edildi) |

## Güvenlik ve hukuk koşulları (MVP kabul kriteri adayı)
- A okulunun kullanıcısı B okulunun giriş-çıkış, konum, randevu ve karne verisini okuyamaz, yazamaz (İffet).
- Alma izni olmayan kişi için teslim kaydı oluşturulamaz. Alma izni ile bilgi alma izni ayrı tutulur; velayet kısıtı hukukçuya teyit ettirilir (İffet, Tahsin).
- Branş öğretmeni yalnızca atandığı sınıfların çocuklarını, yalnızca atama süresince görür (İffet).
- Veli yalnızca karnenin yayınlanmış sürümünü görür, AI önerilerini görmez (İffet).
- Bildirimlerde çocuk adı ve teslim alan kişinin adı kilit ekranında görünmez (İffet).
- Yetkili kişi fotoğrafı yalnızca gözle teyit içindir; yüz tanıma yok (Tahsin).
- Karnede serbest metne tanı yazılmaz; karne e-Okul'daki resmi raporun yerine geçmez (Tahsin).
- Hizmet bildirimleri ticari ileti değildir; kampanya içeriği eklenmez (Tahsin; İYS kapsamı avukata sorulmalı).

## Karar bekleyen konular
1. Teslim alma modeli: personel onayı mı, veli QR'ı mı?
2. Karne ölçeği: e-Okul 4 seviyesi ve ayrı "Gözlemlenmedi" işareti mi, önerilen 4 seçenek mi?
3. Personel giriş-çıkışı kapsam dışı mı?
4. AI'ın dönem karnesine seviye önermesi (D-003) MVP'de mi?

Ayrıca doğrulanacaklar (#5): Okul servis işletiyor mu? Okul e-Okul kullanıyor mu? MEB randevu sistemi özel okulları kapsıyor mu?
