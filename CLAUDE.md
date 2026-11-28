# AL KIDS

Proje durumu: başlangıç aşaması, henüz uygulama kodu yok. Teknik kararlar Şahika (teknik plan) tarafından hazırlanıp Helin onayıyla `docs/decisions.md` dosyasına yazılır.

## Dil
- İletişim (yanıtlar, raporlar, planlar, dokümanlar): **Türkçe**.
- Kaynak kod (değişken, fonksiyon, dosya adları, kod yorumları, commit mesajları): **İngilizce**.

## Temel ilkeler
- **Minimum kod, maksimum hazır altyapı.** Önce yönetilen servis, framework özelliği, standart kütüphane veya kurulu bağımlılık; kendi kodumuz en son seçenek.
- **Basit mimari.** Gereksiz soyutlama, katman, wrapper, konfigürasyon veya "ileride lazım olur" kodu yok.
- **Tekrar yok.** Yeni kod yazmadan önce projede var olan yardımcıyı, bileşeni veya deseni ara ve kullan.
- **Kapsamı genişletme.** Yalnızca isteneni yap. Faydalı görünen ek bir fikir varsa uygulamadan öner.
- **Kararları gerekçelendir.** Önemli teknik kararlar (stack, veri modeli, bağımlılık, servis seçimi) `docs/decisions.md` dosyasına tarih, karar, gerekçe ve değerlendirilen alternatifle kısa bir kayıt olarak girilir.

## Görev yönetimi
- İşleri küçük, bağımsız ve test edilebilir parçalara böl. Her parçanın net bir "bitti" ölçütü olsun.
- Önemsiz olmayan her yeni mantık (dallanma, döngü, ayrıştırma, yetki, ödeme) en az bir test ile gelir.

## Ajan koordinasyonu
Ekip modeli **Kintsugi akışıdır** (karar: Helin, 2026-11-28). İş akışı ve roller Kintsugi ekip charter'ından gelir; bu projede ayrı bir ajan seti tanımlanmaz.

- Talep ve issue açma → Yaprak (triyaj). Ürün kararı, kapsam ve sprint planı → Burhan. Teknik plan ve yürütme → Şahika; uygulama ve test ajanlarını o dağıtır.
- Geliştirme bittiğinde inceleme her zaman yapılır (Fatoş kod incelemesi; auth, tenant, PII ve migration yüzeylerinde İffet).
- Birbirine bağımlı olmayan işler paralel yürütülür; aynı dosyalara dokunan işler paralel çalıştırılmaz.

## Güvenlik ve veri (en yüksek öncelik)
- **Çocuk verisi hassastır.** Yalnızca gerçekten gereken veri toplanır. Kişisel veri loglara, hata mesajlarına, URL'lere veya analitik araçlarına yazılmaz.
- **Okullar arası veri izolasyonu zorunludur.** Her sorgu ve her API uç noktası okul (tenant) kapsamında çalışır; bir okulun kullanıcısı başka bir okulun verisini hiçbir yoldan göremez. İzolasyon mümkünse veritabanı katmanında (ör. satır düzeyi güvenlik) zorunlu kılınır, yalnızca uygulama koduna bırakılmaz.
- İzolasyon ve yetki kuralları için test yazılır: "A okulunun kullanıcısı B okulunun verisine erişemez" türü testler zorunludur.
- Güven sınırında (API girişi, form, dosya yükleme) doğrulama ve yetki kontrolü asla atlanmaz.
- Gizli anahtarlar koda veya repoya girmez; ortam değişkenleri kullanılır.

## Onay gerektiren işlemler
Şunlardan önce kullanıcıdan açık onay al:
- Yıkıcı işlemler: veri/tablo/dosya silme, migration geri alma, `git push --force`, `git reset --hard`, geçmişi yeniden yazma.
- Ücretli servisler: yeni bulut kaynağı, ücretli API, abonelik veya maliyeti artıran plan değişikliği.
- Üretim ortamına deploy ve üretim verisine dokunan her işlem.

## Repository

repo: HelinBulut/al-kids
default_branch: main
ci_posture: none
single_author_repo: true
autonomous_sprint_merge: true
