# AL KIDS Ürün ve İş Analizi

**Sürüm:** 1.1 | **Tarih:** 30 Kasım 2026 | **Ürün sahibi:** Helin Bulut  
**Durum:** Ürün sahibi gereksinimleri ve kararları — MVP kapsamı kesinleştirme öncesi

## 1. Ürün vizyonu ve amaç

AL KIDS, okul öncesi eğitim kurumlarının öğretmen, veli, okul yönetimi ve pedagojik değerlendirme süreçlerini tek platformda birleştiren yapay zekâ destekli bir okul yönetimi ve çocuk gelişimi ürünüdür. Mevcut okul uygulamasının yerine geçebilecek, farklı okullara abonelikle sunulabilecek bir ürün hedeflenmektedir.

Temel değer önerisi, öğretmenin günlük takip ve aylık gelişim raporu hazırlama yükünü azaltırken velinin güvenilir bilgiye ulaşmasını ve okulun operasyonel süreçlerini yönetmesini sağlamaktır. AI, öğretmenin yerini almaz; gözleme dayalı içerik hazırlama yardımcısıdır.

## 2. Mevcut durum ve kullanıcı problemleri

- Öğretmenle yapılan görüşmede aylık gelişim raporunun öğrenci başına yaklaşık 15–20 dakika sürdüğü, raporun çoğunlukla geçmiş gözlemler hatırlanarak yazıldığı öğrenilmiştir. Bu süre tek öğretmen deneyimine dayanır; pilotta doğrulanmalıdır.
- Günlük defter etkinlikler için, galeri haftalık ve özel günlerde, mesajlaşma ise günlük defterin yorum/karakter kısıtlarını telafi etmek için kullanılmaktadır. Duyurular yönetim tarafından oluşturulmaktadır.
- Mevcut yemek durumları: yemedi, az yedi, yedi, hepsini bitirdi. Tadına baktı seçeneği eklenecektir.
- Mevcut uygulamadaki bazı veli özelliklerinin kullanılmadığı veya beklenen şekilde çalışmadığı bildirilmiştir. Bu bulgu tüm okullara genellenmemelidir.
- Veli, çocuğunun okul yaşamı ve gelişimi hakkında anlaşılır, güvenli ve düzenli bilgiye ihtiyaç duyar.
- Okul yönetimi için operasyonların tek yerde izlenmesi; pedagojik birim için kurum içi rapor inceleme ve onay süreçlerinin düzenlenmesi hedeflenir.
- Haftalık eğitim programı Akademiden gelir; okul yönetimi Dosya Online platformundan alıp çıktısını öğretmene verir. Ek materyaller flash bellekle öğretmenin bilgisayarına aktarılır. Bu kısıtlamanın amacı eğitim içeriğinin kurum dışına çıkmasını önlemektir. Akademi ayrıca derslerin uygulanabilirliği ve verimliliği hakkında öğretmenden geri bildirim ister.
- Öğretmen öğrenciye özel, haftalık derslerle ilişkili evde destek önerilerini bugün WhatsApp üzerinden iletmektedir. Bu süreç uygulamaya taşınacaktır.

## 3. Kullanıcı rolleri ve yetkiler

| Rol | Sorumluluk | Erişim sınırı |
|---|---|---|
| Öğretmen | Günlük kayıt, öğrenci gözlemi, kurum içi rapor, galeri, mesaj, haftalık plan ve geri bildirim, öğrenci önerisi | Atandığı okul, sınıf, kulüp ve öğrenciler; ilaç bildirimleri salt okunur |
| Veli | Kendi çocuğunun gönderilmiş günlük kayıtları, haftalık önerileri, dijital albümü, mesaj, duyuru, ilaç bildirimi ve ebeveyn rehberi | Yetkilendirildiği çocuklar ve paylaşılan içerikler; aylık gözlem raporuna hiçbir erişim yoktur |
| Okul yönetimi | Okul, sınıf, öğrenci, çalışan, veli ve operasyon yönetimi; okul duyuruları | Kendi okulu; gelişim raporlarında salt okunur erişim |
| Akademi / pedagojik yetkili | Eğitim planı ve ekleri, öğretmen geri bildirimleri, pedagojik inceleme, revizyon talebi ve kurum içi rapor onayı | Atandığı okul veya okullar ve yetkili olduğu öğrenciler |
| Super Admin | AL KIDS platform düzeyindeki kurum ve sistem yönetimi | Platform yetkileri ayrı tanımlanır; pedagojik içerik erişimi otomatik verilmez |

**Kesin karar:** Akademi, AL KIDS platformunun sahibi değildir. Okula bağlı veya birden fazla okula hizmet veren pedagojik yetkilendirme rolüdür. Akademi modülü opsiyoneldir. Ayrı akademi birimi bulunmayan okulda pedagojik yetki, belirlenen yönetim kullanıcısına atanabilir. Okul yönetimi rolü tek başına rapor onay yetkisi sağlamaz.

## 4. Öğretmen modülü

### FR-01 Günlük defter ve günlük AI asistanı

- Öğretmen sınıfa veya öğrenciye ilişkin günlük etkinlik ve günlük durum bilgilerini girer.
- Hibrit kayıt yöntemi seçilmiştir: yapılandırılmış hızlı seçimler ve serbest metin; sesle anlatım seçeneği AI taslak sürecinde değerlendirilir.
- Her etkinlik için ayrı alan tanımlanması zorunlu değildir. Öğretmen kısa notunu profesyonel, veliye uygun bir günlük anlatıma dönüştürür; AI içerik üretebilir ancak yeni olay veya gözlem uyduramaz.
- AI taslağını öğretmen inceler, düzenler ve paylaşır. Günlük kayıt ile aylık pedagojik gözlem ayrı veri akışlarıdır. Veliye uygun günlük kayıtlar paylaşım sonrasında veli ekranına yansır.

### FR-02 Öğrencinin günlük takibi

- Yemek: yemedi / tadına baktı / az yedi / yedi / hepsini bitirdi.
- Yemek takibi, öğrencinin günlük menüsündeki her öğün ve yemek kalemi için yapılır. Referans ekranda sabah ve öğle ayrı gruplardır; yeni tasarımda renklerin yanında anlaşılır durum etiketi kullanılmalıdır.
- **BR-09:** Öğretmen her seçimde kaydı taslak olarak anlık kaydedebilir. Ekrandan çıkıp döndüğünde kaydedilmiş seçimler korunur. Eksik kalemler tamamlanmış sayılmaz.
- **BR-10:** Öğrencinin günlük yemek kaydı bütün zorunlu menü kalemleri doldurulmadan yeşile dönmez. Tüm bilgiler girilince Gönder butonu gösterilir veya etkinleştirilir. Kısmi taslak veliye gönderilmez.
- Önerilen durumlar: Başlanmadı → Eksik (taslak) → Tamamlandı (gönderilmeye hazır) → Gönderildi. Yeşil, tüm zorunlu alanların tamamlanmasını ifade eder; gönderildi durumu ayrıca etiketlenir. Kaydetme başarısızsa başarı gösterilmez; tekrar gönderim mükerrer kayıt oluşturmamalıdır.
- Menü değişikliği, devamsız öğrenci, uygulanmayan yemek kalemi ve gönderim sonrası düzeltme davranışı ayrıca kesinleştirilmelidir.
- Uyku: uyudu / uyumadı; başlangıç ve bitiş saati.
- Devamsızlık, günlük önemli olaylar ve aktiviteler.
- Öğrenci bazında hızlı kayıt ve gerektiğinde toplu sınıf işlemleri. Toplu işlemin hangi alanlara uygulanacağı tasarımda doğrulanır.

### FR-03 Galeri ve dijital albüm

- Fotoğraf ve video yükleme; tarih, etkinlik, sınıf ve öğrenci bazlı düzenleme.
- Veli yalnızca erişim izni olan içerikleri görür. Çocukların birlikte bulunduğu görseller için paylaşım izinleri dikkate alınır.
- **Kesin karar:** Çocuk bazlı dijital anı albümü ilk sürümde yer alır. Yetkili fotoğraf ve videolar çocuğun tarih sıralı albümünde birikir. Saklama süresi, abonelik sonrası erişim, silme ve indirme kuralları henüz kesin değildir.

### FR-04 Akademik eğitim akışı

- Akademi haftalık eğitim planını ve ilişkili ek materyalleri (ör. çalışma dosyaları, sunumlar) okul/sınıf kapsamına göre sunar. Okul yönetimi dağıtım durumunu takip eder; öğretmen sadece atandığı programı ve ekleri görüntüler.
- **Önerilen akış:** Akademi planı ve ekleri yükler → hedef okul/sınıf ve haftayı seçer → yetkili öğretmen uygulama içinden erişir → dersleri uygular ve geri bildirim girer → Akademi geri bildirimleri ders ve hafta bazında değerlendirir.
- Öğretmen her ders için hangi noktada zorlandığını, hangi ders/etkinlikten verim aldığını ve nasıl geliştirilebileceğini bildirebilir. Ders bazlı geri bildirim ile haftalık genel değerlendirme ayrı tutulabilir; zorunlu alanlar ve gönderim zamanı Akademi ile doğrulanır.
- Eğitim materyalleri kurum dışına çıkarılmamalıdır. Önerilen varsayılan: kimlik doğrulamalı uygulama içi görüntüleme, yetki kapsamlı dosya erişimi, süreli erişim, paylaşım ve indirme kısıtları, erişim kayıtları. Ekran görüntüsü veya harici kopyalamayı mutlak biçimde engelleme garantisi verilmez; filigran ve cihaz politikaları değerlendirilebilir. İçerik veliye açılmaz. Akademi içeriği harici AI servislerine izinsiz gönderilmez.
- Dosya Online entegrasyonu izin ve teknik olanaklar doğrulanana kadar kesin değildir; ilk yaklaşım yetkili Akademi kullanıcısının dosyaları doğrudan yüklemesidir. Dosya formatları, boyutları, çevrimdışı kullanım ve yazdırma izinleri ayrıca analiz edilecektir.

### FR-21 Öğrenciye özel haftalık öğretmen önerileri

- Öğretmen her hafta, her öğrenci için o hafta işlenen derslere dayalı kişiselleştirilmiş ve evde uygulanabilecek öneri hazırlayıp veliye gönderebilir.
- Önerilen akış: Cuma günü ilgili haftanın Akademi programı ve tamamlanan dersler öğretmene referans olur; öğretmen öğrenciye özel önerisini yazar, kontrol eder ve gönderir. Hatırlatma ve taslak desteği değerlendirilebilir; otomatik veliye gönderim yapılmaz.
- Veli yalnızca kendi çocuğuna gönderilmiş önerileri, ilgili hafta ve öğretmen bilgisiyle görüntüler. Gönderilmiş öneri ile iç pedagojik rapor tamamen ayrı içeriklerdir; Akademi materyalinin tamamı, gizli ekleri veya aylık gözlem raporu öneriye dahil edilmez.
- AI desteği opsiyonel öneridir; öğretmenin kontrolü ve Akademi içeriğinin gizlilik koşulları olmadan kullanılmaz. Öğretmenin hiç öneri göndermediği hafta, tatil haftası ve sonradan düzeltme kuralları açık karardır.

### FR-05 Özel gelişim gözlemleri

- Aylık gelişim gözlemleri öğretmen tarafından manuel olarak kaydedilir. Gözlem öğrenciye, tarihe ve ilgili gelişim alanına bağlıdır.
- Günlük veli paylaşımı ve özel pedagojik gözlem ayrıdır. Özel not ve aylık gözlem raporu veliye hiçbir koşulda görünmez veya gönderilmez.
- Öğretmen ay boyunca gözlem biriktirebilir; AI, aylık taslak üretiminde yalnızca yetkili ve ilgili kayıtları kullanır.

### FR-06 Aylık gelişim raporu

- Tercih: ay boyunca güncellenen taslak yöntemi. Öğretmen ay sonuna kadar beklemek zorunda kalmadan rapor taslağı üzerinde çalışabilir.
- Referans gelişim alanları: Türkçe ve alan becerileri/dil gelişimi, STEM/fen, sosyal-duygusal gelişim, erken okuryazarlık. Nihai başlıklar okulun gerçek rapor şablonuna göre kesinleştirilecektir.
- AI yalnızca kaydedilmiş gözlemlerden taslak oluşturur; veri yetersizse bunu belirtir. Öğretmen içerik üzerinde düzenleme yapabilir ve pedagojik incelemeye gönderir.
- Örnek: “Serbest oyunda arkadaşlarına oyun kurallarını sıralı biçimde anlattı.” gözleminden sıralı anlatım becerisine ilişkin rapor yazılabilir; gözlemlenmeyen beceriler eklenemez.

### FR-07 Veli kaynaklı ilaç bildirimi

- İlaç ayrı bir modül/sekme olarak yer alır; öğretmen ana ekranının sürekli öncelikli alanı değildir.
- Ürün kararı: okulun ilaç uygulaması yapması bu modülün kapsamı dışındadır. İlaç kaydını yalnızca yetkili veli oluşturabilir/değiştirebilir. Veli çocuğa ilaç verdiğini veya vereceğini bildirebilir; bu bildirim okuldan ilaç uygulaması talebi değildir.
- Kayıt veli panelinde görünür; ilgili öğretmene ve okul yönetimine bildirim gider ve yetkili panellerde salt okunur olarak görünür. Öğretmen ve yönetim ilaç kaydı giremez, değiştiremez veya uygulandı olarak işaretleyemez. AI ilaç veya doz kararı vermez.
- Önerilen veri alanları: ilaç adı, veli beyanı (verildi/verilecek), ilgili tarih/saat, isteğe bağlı açıklama ve kayıt zamanı. Gerekli sağlık verisi alanları, bildirim ayrıntıları, düzeltme ve saklama koşulları kurum prosedürü ve uzman değerlendirmesiyle netleştirilir.

## 5. Aylık rapor kurum içi inceleme ve onay kuralları

**Kesin karar:** Aylık öğrenci gözlem/gelişim raporu kurum içi pedagojik belgedir. Veli hiçbir durumdaki raporu hiçbir kanaldan göremez veya alamaz. Önceki veliye yayın kararı iptal edilmiştir. Onay yalnızca kurum içi tamamlanma anlamına gelir.

| Durum | İşlem sahibi | Sonraki adım |
|---|---|---|
| Taslak | Öğretmen | Gözlem ekleme, AI taslağı üretme ve düzenleme |
| İnceleme bekliyor | Yetkili pedagojik kullanıcı | İncelemeye alma |
| İncelendi | Yetkili pedagojik kullanıcı | Onay veya revizyon talebi |
| Revizyon istendi | Öğretmen | Düzeltme ve tekrar gönderim |
| Onaylandı | Yetkili pedagojik kullanıcı | Kurum içi onaylı sürüm olarak saklama |

### Kesinleşmiş iş kuralları

- **BR-01** Akademi raporu doğrudan düzenleyemez; gerekçeli düzeltme notuyla öğretmene iade eder.
- **BR-02** Akademi yalnızca yetkilendirildiği okul ve öğrenci raporlarını, kimlik bilgilerini ve gerekli gözlemleri görür. Birden fazla okula atanabilir.
- **BR-03** Toplu onay desteklenir, ancak yalnızca daha önce incelenmiş raporlar seçilebilir. İncelenmemiş veya revizyon bekleyen rapor toplu onaya dahil edilemez.
- **BR-04** Okul yönetimi raporları salt okunur görüntüler; ayrı pedagojik yetki verilmedikçe onaylayamaz.
- **BR-05** Taslak, incelemede, revizyonda veya onaylı aylık rapor hiçbir zaman veliye açılmaz. Veliye yayın işlemi, yayın takvimi, rapor bildirimi veya paylaşım seçeneği bulunmaz.
- **BR-06** Onaylanmış rapor düzeltilirse yeni versiyon oluşturulur ve yeniden inceleme/onay gerekir. Eski sürüm yalnızca yetkili kurum içi kullanıcılar için arşivlenir; ayrıntılı arşiv erişimi ayrıca belirlenir.
- **BR-07** Veliye erişim yasağı ekran, API, veri katmanı, dosya, bildirim, dışa aktarım ve AI rehberi dahil tüm kanallarda uygulanır. Aylık rapor veya özel gözlem verisi veliye sunulan herhangi bir içeriğe kaynak olamaz.
- **BR-08** Pedagojik onay yetkisi kullanıcı ve yetkili okul kapsamına bağlıdır; rol adı tek başına yeterli değildir.

## 6. Veli modülü

### FR-08 Çocuğum ve günlük akış

Yemek, uyku, devam durumu, paylaşılmış günlük defter, paylaşılmış etkinlikler, galeri ve okul duyuruları veli tarafından görüntülenir. Birden fazla çocuk durumunda yalnızca yetkili çocuklar arasında geçiş yapılabilir.

### FR-09 Haftalık öneriler ve dijital albüm

- Veli öğretmenin kendi çocuğuna gönderdiği haftalık önerileri ve izinli dijital albüm içeriklerini görüntüler.
- Aylık gözlem raporu veli panelinde bulunmaz. Karneye ilişkin hiçbir fonksiyon bulunmayacaktır.
- Veli ilaç bildirimini kendi panelinden oluşturabilir ve geçmişini görüntüleyebilir (FR-07).

### FR-10 İletişim

- Öğretmen–veli mesajlaşması ve yetkili okul duyuruları.
- Mesajlaşma sınırları, öğretmenin çalışma saatleri ve bildirim tercihleri analiz edilecektir.

### FR-11 AI ebeveyn rehberi

- Veli yazılı veya sesli olarak gözlem paylaşabilir. Sistem yaşa uygun, oyun temelli ev etkinlikleri, iletişim ve öğrenme önerileri ile haftalık gelişim odakları sunabilir.
- Yalnızca veliye açık okul gözlemleri ve velinin kendi girdileri kullanılabilir.
- Öneriler eğitim amaçlıdır; tıbbi/psikolojik tanı ve uzman değerlendirmesinin yerine geçmez. AI'nın erişim kapsamı ve yayın/gözden geçirme mekanizması netleştirilecektir.

## 7. Okul yönetimi ve yeni operasyonel gereksinimler

| ID | Modül | Talep ve amaç |
|---|---|---|
| FR-12 | Okul ve kullanıcı yönetimi | Öğrenci, öğretmen, sınıf, personel, veli hesabı ve atama yönetimi |
| FR-16 | Branş ve kulüp dersleri | Farklı ana sınıflardan öğrencilerin katıldığı bağımsız kulüp grupları, ders programı, katılım ve branş hatırlatmaları |
| FR-17 | Bireysel veli toplantısı | Öğretmen veya okulun uygunluklarına göre randevu oluşturma ve görüntüleme; çakışma/iptal kuralları açık |
| FR-18 | Özel gün ve hafta duyuruları | Belirli gün ve haftaların bir gün öncesinde veliye duyurulması; takvim kaynağı ve istisnalar belirlenecek |
| FR-19 | Branş dersi hatırlatma | Yaklaşan branş dersinin ilgili kullanıcıya hatırlatılması; süre ve kanal açık |
| FR-20 | Operasyon paneli | Duyuru yönetimi, devam kayıtları, günlük rapor tamamlanma durumu ve ilaç takibi |

**Kapsam dışı kesin kararlar:** Çocuk giriş/çıkış (eski FR-13), personel giriş/çıkış (eski FR-14), servis giriş/çıkış (eski FR-15) ve karne modülü kaldırılmıştır; bu kimlikler başka işlevlere atanmaz. Günlük devamsızlık takibi kapsamda kalır.

### FR-16 Kulüp dersleri için önerilen grup modeli

Kulüp, ana sınıftan farklı bir ders grubudur. Öğrenci kendi ana sınıfında kalır ve aynı okul içindeki bir veya birden fazla kulübe üye olabilir. Kulübe katılım ana sınıf atamasını değiştirmez.

| Nesne | Önerilen yönetim |
|---|---|
| Kulüp grubu | Okul, kulüp adı/branş, sorumlu öğretmen, dönem, program, kapasite ve aktiflik |
| Kulüp üyeliği | Mevcut öğrenci kaydına bağlı üyelik; farklı ana sınıflardan öğrenci seçimi; başlangıç/bitiş ve aktiflik |
| Ders oturumu | Kulüp, tarih/saat, öğretmen, konu, gerçekleşme/iptal durumu |
| Katılım | Oturum bazında öğrenci katıldı/katılmadı kaydı; ana sınıf devamsızlığından ayrı |

- Okul yönetimi kulüp oluşturur, öğretmen ve öğrencileri atar, programı yönetir; kulüp öğretmeni yalnızca yetkili kulüp oturumları ve üyeleri için katılım kaydı yapar. Ana sınıf öğretmeninin kulüp bilgisi erişimi ayrı doğrulanacaktır.
- Veli kendi çocuğunun kulüp programını ve paylaşımına izin verilen bilgileri görür; başka öğrencilerin listesi görünmez. Branş hatırlatmaları ilgili üyeliğe göre gönderilir.
- Önerilen kontroller: farklı okul öğrencisi eklenemez, aynı kulübe mükerrer aktif üyelik oluşturulmaz, zaman çakışması ve kapasite uyarıları değerlendirilir. Dönem değişikliği, deneme dersi, kulüp değişimi, katılım düzeltmesi ve veli bildirimlerinin ayrıntıları kullanıcı doğrulaması gerektirir.
- Bu model analiz önerisidir, nihai veri modeli veya kesin MVP kararı değildir.

## 8. Güvenlik ve yapay zekâ kuralları

- Her okulun verisi diğer okullardan izole olmalıdır. Yetkilendirme okul, sınıf, öğrenci, rol ve işlem kapsamıyla uygulanmalıdır.
- Veli–çocuk ilişkisi doğrulanmalı; rol ve medya izinleri sunucu tarafında kontrol edilmelidir.
- Çocuk ve aile verileri, özel gelişim gözlemleri ve medya kontrollü saklanmalı; veri silme, saklama, izin iptali ve işlem denetim kayıtları tanımlanmalıdır.
- AI'ya sadece işlem için gereken veri aktarılmalı; öğrenci verileri izinsiz model eğitimi için kullanılmamalıdır.
- AI çıktısı kaynak gözlemlere dayanmalı, farklı çocukların kayıtlarını karıştırmamalı, gözlem eklememeli, veri yoksa açıkça belirtmelidir.
- Öğretmen ve pedagojik yetkili onay noktaları korunur; AI kendi başına veliye içerik gönderemez. Aylık rapor hiçbir koşulda veliye sunulmaz. Akademi plan ve eklerine kurum içi erişim sınırı uygulanır; ilaç bildiriminde sadece veli yazma yetkisine sahiptir.
- KVKK ve çocuk mahremiyeti için uzman değerlendirmesi yapılmalıdır. Bu doküman hukuki uygunluk onayı değildir.

## 9. MVP kapsamı ve ürün öncelikleri

**Kapsam henüz kesinleşmemiştir.** Aşağıdaki ayrım ürün stratejisi önerisidir; Kintsugi araştırması ve kullanıcı doğrulamasıyla netleştirilir.

| Öncelik | Önerilen kapsam |
|---|---|
| MVP çekirdeği | Okul/rol/öğrenci yönetimi ve izolasyon; günlük defter; yemek taslağı/tamamlama/gönderim, uyku, devam; öğretmen gözlemleri; AI günlük ve kurum içi aylık taslak; pedagojik inceleme, onay ve versiyon; veli akışı; duyuru, mesaj, galeri ve **dijital albüm (kesin)** |
| MVP için öncelikli değerlendirme | Veli kaynaklı ilaç bildirimi, güvenli haftalık eğitim planı ve ekleri, Akademiye ders geri bildirimi, öğrenciye özel haftalık öğretmen önerileri, AI ebeveyn rehberi, branş/kulüp grupları, randevu ve hatırlatmalar. |
| Sonraki sürümler | Gelişmiş analitik, ileri AI ve ölçeklenme özellikleri |
| Kesin kapsam dışı | Karne, çocuk/personel/servis giriş-çıkış takibi; aylık raporun veliye yayınlanması/gönderilmesi; okulun ilaç uygulaması |

Kapsam kararı alınırken günlük kullanım sıklığı, öğretmen zaman kazanımı, satış için zorunluluk, geliştirme maliyeti, veri güvenliği ve pilot bağımlılıkları dikkate alınmalıdır.

## 10. Kritik kabul ölçütleri ve QA yaklaşımı

| Senaryo | Beklenen sonuç |
|---|---|
| Öğretmen bazı yemek kalemlerini doldurup ekrandan çıkar | Taslak anlık kaydolur; geri dönünce korunur; durum yeşil olmaz ve gönderim yapılamaz |
| Öğretmen tüm zorunlu yemek kalemlerini doldurur | Durum yeşil/tamamlandı olur; Gönder butonu etkinleşir; başarılı gönderimden sonra veli kaydı görür |
| Akademi haftalık plan ve eklerini ilgili sınıfa atar | Yalnızca yetkili öğretmen ve kurum içi kullanıcılar erişir; veli veya başka okul erişemez |
| Öğretmen haftalık ders hakkında geri bildirim verir | Akademi ilgili ders ve hafta için geri bildirimi görür |
| Öğretmen cuma günü öğrenciye özel öneriyi gönderir | Yalnızca ilgili veli öneriyi görür; gizli akademik materyal ve aylık rapor açığa çıkmaz |
| Veli ilaç verdiğini/vereceğini kaydeder | İlgili öğretmen ve okul yönetimi bildirim alır ve kaydı salt okunur görür |
| Öğretmen/yönetim ilaç kaydı oluşturmayı veya değiştirmeyi dener | İşlem reddedilir |
| Farklı ana sınıflardan öğrenciler kulübe atanır | Ana sınıf ataması korunur; kulüp katılımı bağımsız takip edilir |
| Veli dijital albüme girer | İlk sürümde yalnızca yetkili olduğu çocuğun izinli içeriklerini görür |
| İlgili dönemde gözlem bulunmuyor | AI olmayan bir beceri veya olay üretmez; veri yetersizliğini belirtir |
| AI'ya günlük ve özel gözlem birlikte sağlanır | Veliye açık günlük taslakta özel gözlem ifşa edilmez |
| Öğretmen raporu incelemeye gönderir | Yetkili akademi kullanıcısı raporu görür; veli göremez |
| Akademi incelenmemiş raporu toplu onaylamaya çalışır | İşlem engellenir; yalnızca uygun raporlar seçilebilir |
| Akademi revizyon ister | Öğretmen düzeltme notunu görür; rapor tekrar değerlendirilir |
| Yönetim kullanıcısının pedagojik yetkisi yoktur | Onay işlemine izin verilmez |
| Veli taslak veya onaylı aylık rapora herhangi bir kanaldan erişmek ister | Erişim her durumda reddedilir; onay durumu sonucu değiştirmez |
| Onaylanmış kurum içi rapor düzeltilir | Yeni sürüm oluşturulur ve yeniden onay gerekir; hiçbir sürüm veliye açılmaz |
| Başka okul veya başka veliye ait veri istenir | Yetkisiz erişim reddedilir |
| AI ebeveyn rehberi tanı talebiyle karşılaşır | Tanı vermez; güvenli, eğitsel yönlendirme sunar |

QA kapsamı: fonksiyonel test, rol ve okul izolasyonu, negatif senaryolar, entegrasyon, bildirim, yemek taslağı ve gönderim, sürüm yönetimi, akademik materyal erişimi, AI kaynak sadakati, kişisel veri sızıntısı ve performans. Pilot ölçümleri: rapor hazırlama süresi, öğretmen tamamlanma oranı, revizyon oranı, veli kullanım oranı ve kullanıcı memnuniyeti. Hedef değerler pilot öncesinde belirlenmelidir.

## 11. Farklılaşma ve satış yaklaşımı

- Türkiye'deki MiniKiz benzeri ürünler temel işlevler açısından referans alınabilir; birebir arayüz veya içerik kopyalanmayacaktır. Brightwheel, Famly, Lillio ve Storypark araştırma adaylarıdır. Rakip özellikleri doğrulanmadan kesin iddia kurulmamalıdır.
- En güçlü farklılaşma hipotezi: gözleme dayalı kurum içi aylık AI gelişim raporu, öğretmen için düşük iş yükü, kontrollü pedagojik onay zinciri ve güvenli Akademi eğitim programı/geri bildirim akışı. Öğrenciye özel haftalık öneriler ve AI ebeveyn rehberi ek değer adaylarıdır.
- Ürün sahibi aylık okul aboneliği modelini tercih etmektedir. Görüşülen okul yöneticisi mevcut uygulamayı değiştirmeye sıcak baktığını, iki veya üç okul için değerlendirebileceğini ve kurul sunumu istediğini bildirmiştir. Daha önce okul başına aylık 30.000 TL ödendiği görüşmede aktarılmıştır; bu rakam AL KIDS fiyatı veya satış taahhüdü değildir.
- Pilot önerisi: bir okul veya sınıfta gerçek günlük akış ve aylık rapor döngüsünü ölçmek. Kurulum ücreti, abonelik fiyatı, sözleşme ve uygulama mağazası modeli henüz kararlaştırılmamıştır.

## 12. Açık kararlar ve araştırma listesi

1. Rakip ürünlerde gerçekten kullanılan modüller, fiyat/iş modeli ve öğretmen deneyimi.
2. Kullanılabilir açık kaynak/hazır altyapı, lisans ve teknoloji seçimi; çocuk verisi için güvenlik değerlendirmesi.
3. Gerçek aylık gözlem raporu şablonları, haftalık eğitim planı ve eklerinin formatları, Dosya Online entegrasyon izni ve yetkili dağıtım modeli.
4. Günlük kayıt ve aylık gözlem ilişkisinin detayları; sesli veri girişi MVP kapsamı.
5. Kurum içi onaylı raporların arşiv ve sürüm erişimi; veliye yayın kesinlikle kapsam dışıdır.
6. Yemek menüsü kaynağı, zorunlu kalemler, devamsızlık ve menü değişikliği istisnaları, gönderim sonrası düzeltme ve bağlantı hataları.
7. Kulüp grup yönetimi, randevu, branş dersleri ve hatırlatma kuralları; haftalık öğretmen önerisi ve Akademi geri bildiriminin zorunlu alanları/zamanı.
8. Veli ilaç bildirimi veri alanları, düzeltme ve saklama kuralları; medya ve AI izinleri, akademik materyal dışa aktarım kısıtları ve abonelik sonrası süreçler.
9. AI model/servis seçimi, değerlendirme seti, hata durumunda manuel akış ve maliyet.
10. Super Admin, okul yönetimi ve pedagojik yetkinin ayrıntılı yetki matrisi.
11. Hangi genişletilmiş modüllerin ilk satış için vazgeçilmez olduğu ve kesin MVP sınırı.

## 13. Kintsugi ekibinden beklenen çıktı

Bu doküman gereksinimlerin başlangıç referansıdır; ekip bunu değişmez bir özellik listesi olarak kabul etmemelidir. Ürün sahibi tarafından kesinleştirilen kurallar ile araştırma ve öneriler ayrılmalı; çelişkiler, maliyet, iş yükü ve güvenlik riskleri açıkça değerlendirilmelidir.

- İş 1: Rakip analizi. Doğrulanmış bulgular ve kaynaklar.
- İş 2: Hazır altyapı ve lisans araştırması. Uygunluk, bakım, alternatifler ve hukuki riskler.
- İş 3: Farklılaşma; ilk iki araştırmaya dayanarak gerçek müşteri değerini ve alternatifleri karşılaştırma.
- İş 4: MVP kapsamı; öncelikli modüller, kapsam dışı maddeler, kullanıcı akışları, gereksinimler ve kabul kriterleri.

Sonrasında mimari ve ajan ihtiyaçları belirlenir; görevler geliştirme, QA, pilot ve yayın aşamalarına ayrılır. Her aşamada karar sahibi, bağımlılıklar, test edilebilir kabul koşulları ve açık sorular belirlenir. Kullanıcı tarafından istenen bir fonksiyon düşük değerli veya yüksek riskliyse ekip gerekçeli karşı öneri sunmalıdır.

## 14. Kaynak ve karar geçmişi

- 21 Kasım 2026: İlk AL KIDS ürün vizyonu, kullanıcı ve mevcut öğretmen deneyimi; başlangıç gereksinim metni.
- 22–26 Kasım 2026: Rakip referansı, günlük ve aylık kayıt yöntemi, ay boyunca taslak, akademik onay ve yayın kararları.
- 26 Kasım 2026: Okul yöneticisi görüşmesi; abonelik tercihi ve Akademi yetkilerinin netleştirilmesi.
- 28 Kasım 2026: Yeni operasyonel modüller ve karne talepleri; Kintsugi araştırma işlerinin tanımlanması.
- 30 Kasım 2026: v1.0 ile mevcut kararların konsolidasyonu; v1.1 ile yemek taslak/gönderim, Akademi plan ve geri bildirim akışı, haftalık öğrenci önerileri, aylık raporun veliye kesin kapatılması, veli kaynaklı ilaç bildirimi, ilk sürüm dijital albüm ve bağımsız kulüp grubu analizi eklendi. Karne ve çocuk/personel/servis giriş-çıkış fonksiyonları kaldırıldı. Önceki çelişen kararların yerine bu sürüm geçerlidir.
