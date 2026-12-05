# 25 — Yükleme kopyasında C2PA kaldırma ve dosya doğrulama

[Ana dizin](../README.md) · [Görsel kalite ve makbuz](05-gorsel-kalite-ve-mockup.md)

Bu modül, ayrıca istenen izinli yerel metadata görevinde fotoğrafın yükleme kopyasındaki gömülü C2PA / Content Credentials bloğunun kaldırılmasını tarif eder. Orijinal dosya korunur. Bu, şu an verilmiş bir fotoğrafı dönüştüren betik değil; uygulanacak dosya işleme ve kabul sözleşmesidir.

**Etsy Personal/Seller API profilinin zorunlu adımı değildir.** Etsy görevi için [ayıklanmış profili](../ETSY-PERSONAL-API.md) kullanın. Bu işlemi Etsy uyumu, SEO avantajı veya tespit önleme şartı diye sunmayın; ayrıca istenmedikçe başlatmayın.

C2PA, içeriğin kaynağı ve yapılan işlemlerle ilgili imzalı manifestler taşıyabilir. Kaldırma sonrasında bu gömülü kanıt teslim kopyasında bulunmayabilir. Dosyanın bu geçmişini silerek yeniden imzalanmış veya doğrulanmış gibi gösterme; platformun gerekli içerik beyanları ve kullanım hakları korunmalıdır.

## 1. Üç dosya rolü

| Rol | Kural |
|---|---|
| Orijinal/master | Değiştirilmez; mevcut C2PA ve diğer kaynak kanıtları korunur |
| Hazırlanan yükleme kopyası | Gömülü C2PA kaldırma burada uygulanır |
| Uzakta yüklenmiş dosya | Platform dönüştürebileceği için gerektiğinde son hali ayrıca doğrulanır |

Klasörün tamamında üzerine yazan toplu temizleme başlatma. Önce işlenecek dosyaların izin listesini ve çıktı yerini oluştur. Üretim artwork'ü, sipariş formu veya diğer belgeler fotoğraf kopyası sanılıp aynı işleme alınmamalıdır.

## 2. EXIF ile C2PA aynı kontrol değildir

EXIF alanlarının boş olması, gömülü C2PA'nın kaldırıldığını göstermez. C2PA taşıma yapısı dosya biçimine göre değişebilir. Kullanılan aracın belirli biçimde manifesti okuyabilmesini ve kaldırabilmesini doğrula; her dosyada çalışan tek bir metadata silme anahtarı varsayma.

Sadece dosya uzantısına bakma; gerçek dosya türünü tanı. Desteklenmeyen veya bozuk dosyada “temiz” sonucu üretme. Genel bir metadata okuyucusunun C2PA alanı göstermemesi, okuyucu o yapıyı desteklemiyorsa yokluk kanıtı değildir.

Gömülü bloğun kaldırılması daha önce dış sistemde tutulan manifest, kayıt, kopya veya referansın silindiği anlamına gelmez. Bu işlem anonimlik veya AI tespitinden kaçış garantisi olarak sunulmaz.

## 3. İşleme sırası

1. Kaynağı salt okunur al; tam SHA-256 özeti, gerçek tür, boyut ve görsel yönelimini kaydet.
2. İlgili biçimi destekleyen okuyucuyla C2PA varlığını ve okuma durumunu denetle.
3. Orijinalden ayrı bir yükleme kopyası oluştur.
4. Desteklenen araçla yalnızca istenen manifest temizliğini uygula; çıktıyı hata durumunda kabul etme.
5. Son dosyayı tekrar aç ve gömülü C2PA kalıp kalmadığını yeniden denetle.
6. Görüntü boyutu, yönelim, renk, alfa/şeffaflık ve görsel kaliteyi kaynakla karşılaştır.
7. Yeni dosyanın hash'ini ve dönüşüm kanıtını kaydet; yüklemeye bu kopyayı bağla.

Komut seçimi araç ve sürüm desteğine bağlıdır. Bu rehber doğrulanmamış tek satırlık bir komutun bütün JPEG/PNG/WebP dosyalarında C2PA'yı kaldırdığını iddia etmez. Kullanılacak adapter, desteklediği biçimler ve başarısızlık koşullarıyla test edilmelidir.

## 4. Diğer metadata'yı gelişigüzel yok etme

Konum, cihaz kimliği veya kişisel açıklama gibi alanlar için ayrı veri minimizasyonu politikası bulunabilir. Fakat “hepsini sil” yaklaşımı renk profilini, yönelim bilgisini veya gerekli kullanım hakkı açıklamalarını da etkileyebilir.

Yönelimi yalnızca metadata ile tanımlanan fotoğraf, temizleme sonrasında dönük görünebilir. Gerekli dönüşüm piksele uygulanacaksa bunun dosyayı değiştirdiğini ve yeniden kodlama etkisini kontrol et. ICC profili kaldırıldığında rengin aynı kaldığını varsayma. Saydamlığı desteklemeyen biçime geçerek görselin arka planını habersizce değiştirme.

## 5. Onay ve hash bağı

Metadata kaldırma dosyanın baytlarını değiştirir; eski tam dosya özeti yeni kopyayla eşleşmez. Kaynak kalite makbuzunu yeni hash'e sessizce kopyalama.

Kaynak görsel kalite onayı korunabilir; yeni teslim türevi için eski/yeni hash'i, dönüşüm türünü, kullanılan araç/sürümü ve görüntü eşdeğerliği kontrolünü bağlayan ayrı kabul kaydı gerekir. Politika bu deterministik türevi kabul ediyorsa sırf metadata değişti diye gereksiz ücretli görsel üretim başlatılmaz. Eşdeğerlik kanıtlanamıyorsa yeni kopya incelemeye ayrılır; otomatik ücretli döngü açılmaz.

Örnek manifest alanları: `original_sha256`, `delivery_sha256`, `operation`, `tool_version`, `detected_format`, `c2pa_read_status_before`, `c2pa_read_status_after`, `visual_equivalence`, `color_orientation_check`, `derivative_acceptance`, `remote_verification`. Alanlara gerçek kişisel metadata içeriğini kopyalamak gerekmez.

## 6. Karar ve hata senaryoları

| Durum | Beklenen davranış |
|---|---|
| Okuyucu formatı desteklemiyor | Sonuç bilinmiyor; temiz kabulü yok |
| C2PA başlangıçta yok | Gereksiz yeniden kodlama yapma; yokluk kontrolünü kaydet |
| Kaldırma komutu başarılı ama manifest hâlâ var | Kabulü reddet; başarı çıkış kodunu tek kanıt sayma |
| Görsel döndü veya renk değişti | Çıktıyı reddet/incele; orijinali koru |
| Yalnızca dosya adı değişti | Metadata kaldırılmış sayma |
| Platform yeni metadata ekledi | Uzak dosyanın son durumunu ayrı raporla |
| Temizlenmiş dosya için eski onay kullanılıyor | Türev bağını ve yeni hash kabulünü iste |

## Kabul kontrolleri

- [ ] Orijinal/master değişmedi.
- [ ] Yalnızca izinli yükleme kopyaları işlendi.
- [ ] Gerçek biçim ve araç desteği doğrulandı.
- [ ] Gömülü C2PA'nın yokluğu son dosyada desteklenen okuyucuyla doğrulandı.
- [ ] Okunamayan sonuç “yok” sayılmadı.
- [ ] Görsel, yönelim, renk, boyut ve alfa kontrol edildi.
- [ ] Yeni teslim hash'i ayrı kabul kaydına bağlandı.
- [ ] Gerekli platform beyanları ve kullanım hakkı bilgisi korundu.

## Dar görev metni

> Orijinali değiştirmeden fotoğrafların yükleme kopyasında gömülü C2PA manifestini kaldırma akışı hazırla. Biçim ve araç desteğini doğrula; EXIF'in boş olmasını kanıt sayma. Son dosyada manifest yokluğunu ve görsel/renk/yönelim korunmasını kontrol et. Eski ve yeni hash'i türev kabul kaydıyla bağla. Bilinmeyen sonucu temiz gibi raporlama.

## Teknik başvuru

- [C2PA teknik spesifikasyonu](https://spec.c2pa.org/specifications/specifications/2.2/specs/C2PA_Specification.html)
- [Content Authenticity araç belgeleri](https://opensource.contentauthenticity.org/docs/c2patool/)

Bu kaynaklar veri yapısını ve araç kullanımını incelemek içindir; seçilen aracın ilgili sürümünün kaldırma yeteneğini ayrıca doğrulamak gerekir.
