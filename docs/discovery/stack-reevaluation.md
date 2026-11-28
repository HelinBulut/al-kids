# AL KIDS — Stack yeniden değerlendirmesi (öneri)

- **Tarih:** 2026-11-28 · **Hazırlayan:** tech-lead · **Durum:** Öneri. Karar Helin'in. `docs/decisions.md`, `docs/architecture.md` ve `vault/` değiştirilmedi.
- **Girdiler:** 2026-11-26 kararları, D-001 (çok şubeli zincir/akademi önce), D-002 (günlük ve aylık AI taslağı, sesli not), research-2 (altyapı taraması, 2026-11-28), legal-review (dahili KVKK görüşü, avukat görüşü değil).

## Kısa sonuç

Çekirdek yerinde kalıyor: Supabase + RLS + tek Expo uygulaması. Yeni girdilerin getirdiği asıl değişiklik teknik değil, **alıcı sayısıyla ilgili**. Çocuk verisi alan her yurt dışı servis ayrı bir KVKK standart sözleşmesi (Tür 3, Türkçe, değiştirilmemiş metin) ve 5 iş günü içinde Kurum'a bildirim demek. Ayrıca her biri "imzalamayabilir" riski taşıyor. Bu yüzden öneri, yurt dışı alıcı sayısını en aza indirmek:

1. Panel statik SPA olsun. Böylece Vercel veri yolundan çıkar.
2. LLM ve STT aynı sağlayıcıdan alınsın. İki sözleşme yerine bir sözleşme olur.
3. Ses kaydı Storage'a hiç yazılmasın.

Sağlayıcı imza vermezse yedek plan uygulama kodunu değiştirmiyor: Supabase'i Türkiye'de self-host etmek.

## Karar tablosu

| # | Mevcut karar (2026-11-26) | Öneri | Tek satır gerekçe | Yeni girdilerin etkisi |
|---|---|---|---|---|
| 1 | Backend: Supabase (Postgres+RLS, Auth, Storage, Edge Functions) | **Koru** | Tenant izolasyonunu DB, Storage ve Realtime'da RLS ile zorunlu kılan tek yönetilen BaaS bu. Appwrite izolasyonu uygulama katmanında yapıyor, PocketBase arşivlenmiş ve 1.0 öncesi. | D-001: değişmiyor. D-002: Edge Function sayısı artıyor (STT). Hukuk: Supabase bir yurt dışı alıcı. |
| 2 | Bölge: Supabase Frankfurt | **Koru, koşullu** | Hukuken uygun ve piyasa normu da bu (Minnak: AB + standart sözleşme + bildirim). Operasyon yükü en düşük seçenek. | **Ön koşul:** Supabase'in Türk standart sözleşmesini (Tür 3) değiştirmeden imzalayacağına dair yazılı teyit. **Yedek plan:** Türkiye'deki bir sağlayıcıda self-host Supabase. Aynı migration, RLS, pgTAP ve istemci kodu kullanılır, yalnızca operasyon (yedek, güncelleme, izleme) bize geçer. Ek olarak doğrulanacaklar: yedek, log ve Edge Function çalışma bölgesi (research-2'ye göre bunlar bölge seçimiyle garanti altına girmiyor) ve Supabase'in kendi alt işleyenleri. |
| 3 | Mobil: tek Expo uygulaması, Expo Router, RN Paper, EAS | **Koru** | Panel ile aynı dil (TS) ve aynı üretilmiş tipler kullanılıyor, MIT lisanslı ve en aktif mobil araç zinciri. Flutter'ın bu ürün için ek kazancı yok, panelle kod/tip paylaşımını bozar. | D-002: bas-konuş kayıt için `expo-audio` yeterli, native kod gerekmiyor. D-001: etkisi yok. |
| 4 | Web panel: Next.js + shadcn/ui, Vercel | **Değiştir → React Admin (MIT) statik SPA, Supabase data provider** | Yönetim ekranları (şube, sınıf, öğretmen, çocuk, veli) neredeyse tamamen CRUD; React Admin bunları hazır veriyor. SPA'da tarayıcı doğrudan Supabase'e bağlanıyor, statik host kişisel veri görmüyor. Böylece Vercel yurt dışı alıcı olmaktan çıkıyor ve Vercel Pro maliyeti kalkıyor. | D-001: zincir düzeyinde şube listeleri ve filtreler çoğalıyor, bu CRUD kazancını artırıyor. Onaycı ekranları (kaynaklarla yan yana görünüm, toplu onay) React Admin içinde özel sayfa olarak yazılır, bu kod iki seçenekte de aynı. Bedel: shadcn yerine MUI görünümü. Supabase data provider paketinin bakım durumu işe başlarken doğrulanmalı. |
| 5 | Tenant izolasyonu: her tabloda `school_id` + RLS + pgTAP | **Koru + genişlet** | Şube = okul = tenant olarak kalıyor. İzolasyon modeli değişmiyor. | D-001: `organizations` (zincir) tablosu ve `schools.organization_id` eklenir. Akademi planı zincir düzeyinde yazılıp şubelere dağıtılıyor, bu yüzden plan tabloları `organization_id` kapsamında ve RLS'li olur. Yeni zorunlu testler: "Zincir A, zincir B'yi göremez" ve "Şube A personeli şube B'yi göremez" (aynı zincir içinde de). |
| 6 | Roller `memberships`'te, onay `report_approvers`'ta | **Koru** | Çoklu şube ataması ve anında iptal ek kod gerektirmeden çalışıyor. | D-001: Akademi kullanıcısının çok sayıda şubeye atanması zaten destekleniyor (PO kararı 6). Zincir yöneticisi rolü gerekirse `organization_id` kapsamlı tek bir üyelik eklenir, ama ancak iş tarafı isterse. |
| 7 | Davetle kayıt, e-posta OTP, panelde MFA | **Koru** | Ek servis gerektirmiyor. | Etkisi yok. E-posta sağlayıcısı (Supabase SMTP veya harici) da alt işleyen listesine girer. |
| 8 | AI: yalnızca aylık taslak, `ai-report-draft` | **Değiştir → tek `ai-draft` Edge Function, `kind: daily \| monthly`** | Maskeleme, sağlık alanlarını dışlama, loglamama ve kota tek kod yolunda kalır ve bir kez test edilir. İki ayrı fonksiyon bu kodu kopyalardı. | D-002: günlük taslak geri geliyor, tüm kurallar geçerli. Hukuk: payload oluşturucuya iki test zorunlu: sağlık alanı içermemeli; soyad, veli ve okul adı içermemeli. Veliye giden metinde "AI desteğiyle hazırlandı, öğretmen onayladı" etiketi olmalı. |
| 9 | LLM sağlayıcısı (açık soru §12-2) | **Açık, kısıtlar net** | Seçimi kısıtlar belirler, tat belirlemez. | Sağlayıcı şu sırayla elenir: (a) Türk standart sözleşmesini imzalıyor mu (yazılı teyit), (b) API/kurumsal şartlarda eğitim kapalı ve saklama süresi yazılı mı (sıfır saklama tercih edilir), (c) AB işleme bölgesi var mı, (d) yapılandırılmış JSON çıktısı ve Türkçe kalitesi. **LLM ve STT'yi aynı sağlayıcıdan almak tercih edilir** (bir sözleşme, bir bildirim). Örneğin Google Vertex AI (Gemini + Chirp 3; `tr-TR` GA doğrulandı) ya da Azure (OpenAI + Speech; Türkçe STT doğrulanmadı). Liste örnektir, karar değildir. |
| 10 | STT (yeni) | **Bulut STT, LLM ile aynı sağlayıcı; self-host Whisper yalnızca yedek plan** | Self-host Whisper GPU sunucusu ve operasyon demek, "maksimum yönetilen altyapı" ilkesine ters. Hukuk bunu "normun üstü" sayıyor, zorunlu değil. AB'de barındırılırsa yine yurt dışı aktarım olur. | D-002 + hukuk akışı: bas-konuş → `expo-audio` → Edge Function (ses yalnızca bellekte) → STT → metin döner, ses atılır. **Storage'a yazılmadığı için ayrıca silme işi de yok.** Sağlayıcıda saklama ve eğitim kapalı olmalı. Risk: Whisper'ın konuşma dilinde Türkçe WER değeri yaklaşık 0,44. Gerçek öğretmen sesiyle küçük bir WER denemesi yapılmadan sağlayıcı seçilmemeli. Yedek plan: hiçbir STT sağlayıcısı sözleşmeyi imzalamazsa Türkiye'de faster-whisper (MIT). |
| 11 | Push: Expo Push Service | **Koru, koşullu** | En az kodla çalışan çözüm bu. Bildirim metni genel tutuluyor ("Yeni günlük rapor var"), içinde kişisel veri yok. | Hukuk: Expo, cihaz token'ları nedeniyle bir yurt dışı alıcı ve SLA'sı yok. Expo sözleşmeyi imzalamazsa veya alıcı sayısı düşürülmek istenirse doğrudan FCM HTTP v1 kullanılır (iOS'a APNs üzerinden FCM ile gidilir). Bu küçük bir Edge Function kodu demek. Apple ve Google hangi yolda olursa olsun zincirde kalıyor. |
| 12 | Medya: private bucket, `{school_id}/...`, signed URL, EXIF temizleme | **Koru + rıza bayrakları** | İzolasyon ve sızıntı modeli doğru. | Hukuk: çocuk başına `gallery_own_parent`, `gallery_class_parents`, `marketing` (varsayılan kapalı) bayrakları tutulur. Rızası olmayan çocuğun etiketli olduğu içerik ilgili kitleye RLS ile gizlenir (test gerekir). **Maliyet:** fotoğraf yüklemeden önce cihazda küçültülür (zaten kullanılan `expo-image-manipulator` ile). Böylece Pro image transformations ücreti (1.000 görsel başına 5 $ aşım) gerekmez. **Video MVP dışında kalıyor** (mevcut kapsam). V2'de gelirse süre ve boyut sınırı, cihazda sıkıştırma ve Supabase Storage'ın kendi resumable (TUS) yüklemesi kullanılır. Uppy veya tusd eklenmez. D-001: zincirlerde hacim büyük olacak, bu yüzden pilotta öğrenci başına aylık depolama ve egress ölçülmeli. Sözleşme bitiminde 90 günlük ihracat süresi ve sonrasında silme. |
| 13 | Çevrimdışı kayıt (yeni, araştırılmadı) | **MVP'de senkron motoru yok; yerel taslak + yeniden deneme** | PowerSync veya WatermelonDB yeni bir bağımlılık (ve bir servis daha, yani bir alıcı daha) getirir. Öğretmen için asıl risk yazdığı notun kaybolması. | Yazılan not veya transkript gönderilene kadar cihazda tutulur, gönderim başarısız olursa "tekrar dene" gösterilir. Çıkışta yerel veri silinir. Sağlık alanı yerelde tutulmaz. Pilotta sınıflarda bağlantı sorunu ölçülürse yeniden değerlendirilir. |
| 14 | Tek repo, workspace yok, üretilmiş tipler | **Koru** | Panel SPA olsa da paylaşılan tek şey tipler. | Etkisi yok. |
| 15 | Ödeme yok, manuel faturalama | **Koru** | Zincir müşterisi az sayıda ve B2B. | D-001 bunu güçlendiriyor. |
| 16 | pg_cron ile zamanlanmış yayın | **Koru** | Hazır eklenti. | Günlük taslak için cron gerekmiyor. |
| 17 | Lisans politikası (yeni) | **Ekle** | Hukukun sert koşulu (10). | Bağımlılık eklerken izin listesi kontrol edilir: MIT, Apache-2.0, BSD, ISC, MPL-2.0. AGPL, GPL, SSPL, BUSL/MSCL ve lisanssız paketler reddedilir. `ci_posture: none` olduğu için bu kontrol `license-checker` script'i ve QA kontrol listesi maddesi olarak yürür. Mobilde açık kaynak lisansları ekranı bulunur. |

## Yurt dışı alıcı listesi (öneri uygulanırsa)

Supabase (DB, Auth, Storage, Functions), LLM ve STT sağlayıcısı (tek firma), Expo Push (veya yalnızca Google FCM), e-posta (OTP), Apple ve Google mağaza/push altyapısı. Mevcut plandan çıkan: Vercel. Bu listedeki her alıcı için Türk standart sözleşmesi imzalanır ve 5 iş günü içinde Kurum'a bildirilir. İmza ve bildirim tamamlanana kadar test ve demo ortamlarında yalnızca sahte veri kullanılır.

## Görev listesi

| # | Görev | Sahip | Bitti ölçütü |
|---|---|---|---|
| 1 | Supabase, aday LLM+STT sağlayıcısı, Expo ve e-posta sağlayıcısına "Türk standart sözleşmesi Tür 3'ü değiştirilmemiş Türkçe metinle imzalar mısınız; eğitim/saklama şartlarınız nedir; Edge Functions/yedek/log bölgesi nedir" sorusunu yazılı göndermek | Helin (insan işi) | Her sağlayıcı için yazılı evet/hayır yanıtı alınmış |
| 2 | STT WER denemesi: 2 aday sağlayıcı, gerçek öğretmen dikte örnekleriyle (sahte çocuk adlarıyla) | developer | Sağlayıcı başına WER ve süre tablosu var, ses dosyası hiçbir yerde saklanmamış |
| 3 | `organizations` + `schools.organization_id` + plan tabloları, RLS ve pgTAP ("zincir A ≠ B", "şube A ≠ B") | developer | pgTAP testleri yeşil |
| 4 | Panel iskeleti: React Admin SPA + Supabase data provider, statik host, şube/sınıf/çocuk CRUD | designer (ekran listesi) → developer | Yönetim kullanıcısı yalnızca kendi şubesini görüyor (test) |
| 5 | `ai-draft` (daily/monthly) + `transcribe` Edge Function'ları; payload testleri (sağlık alanı yok, kimlik alanı yok, ad maskeli) | developer | Testler yeşil, içerik loglanmıyor, ses Storage'a yazılmıyor |
| 6 | Fotoğraf rıza bayrakları + RLS görünürlük testi + cihazda küçültme | designer → developer | Rızasız çocuğun etiketli fotoğrafı sınıf velisine görünmüyor (test) |
| 7 | Lisans izin listesi script'i + mobil lisans ekranı | developer | Yasaklı lisanslı bir paket eklenince script hata veriyor |
| 8 | Her teslim için bağımsız kontrol | qa-engineer | QA "geçti" demiş |

Görev 1 diğer bütün işlerin önünde, ama geliştirmeyi bekletmiyor: geliştirme sahte veriyle başlayabilir. Görev 3, 4 ve 7 paralel yürütülebilir. Görev 5, görev 2'nin sonucunu bekler.

## Helin için açık sorular (en fazla 2)

1. **Bölge:** (a) Frankfurt'ta yönetilen Supabase, imza teyidi gelmezse Türkiye'de self-host (önerilen; operasyon yükü yalnızca gerekirse bize geçer), ya da (b) baştan Türkiye'de self-host ("verileriniz Türkiye'de" satış argümanı, ama yedek, güncelleme ve güvenlik operasyonu ilk günden bizde ve LLM/STT yine yurt dışında kalıyor).
2. **Panel:** (a) React Admin SPA (önerilen; hazır CRUD, Vercel alıcı ve maliyet olarak çıkıyor, görünüm MUI), ya da (b) Next.js + shadcn'i korumak (daha özelleştirilebilir görünüm, ama Vercel için ayrı standart sözleşme veya yalnızca istemci tarafı render, ve daha fazla CRUD kodu).
