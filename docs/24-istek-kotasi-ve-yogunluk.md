# 24 — Aşırı istek göndermeme ve ortak kota yönetimi

[Ana dizin](../README.md) · [Kuyruk ve işçi](11-kuyruk-idempotency-ve-isci.md)

“Çok istek gönderme” kuralı yalnızca bir döngüye bekleme eklemek değildir. Aynı hesabın web ekranı, worker, cron, retry ve token yenileme istekleri birlikte bütçelenmelidir. Burada evrensel bir güvenli istek sayısı verilmez; servis sözleşmesi ve gerçek yanıtlar esas alınır.

## 1. Kotaları ayrı tanımla

Etsy için özel kapsam: [güncel oran sınırı belgesi](https://developers.etsy.com/documentation/essentials/rate-limits/) QPS ve QPD'yi API anahtarı düzeyinde uyguluyor; QPD kayan 24 saatlik pencere kullanıyor. Her OAuth hesabına ayrı tam kota verme veya gece yarısında sayacı sıfırlama varsayımı kullanma. Gerçek sınırları uygulama Portal'ı ve yanıt başlıklarından doğrula.

| Sınır | Ne için? |
|---|---|
| Uygulama genel kotası | Ortak API anahtarı veya proje kapasitesi |
| Hesap/bağlantı kotası | Tek mağazanın bütün işçileri |
| Endpoint/işlem sınıfı kotası | Okuma, arama, görsel yükleme, yazma |
| Eşzamanlılık | Aynı anda açık istek sayısı |
| Zamana yayılan hız/burst | Kısa sürede birikmiş isteğin patlaması |
| Günlük/iş başı maliyet | Ücretli sağlayıcı kullanım üst sınırı |

Bu kısıtlar birbirinin yerine geçmez. Eşzamanlılık düşükken hızlı kısa istekler yine hız kotasını aşabilir. İstek hızı uygunken çok uzun upload aynı anda kaynakları tüketebilir. Tüm süreçler aynı kota kararını paylaşmalıdır; her worker'ın kendi ayrı limiti ortak hesabı korumaz.

## 2. Boş veya bilinmeyen limit

Limit bilinmiyorsa sınırsız moda geçme. Güncel belgede limitin hangi kapsamı tarif ettiğini kontrol et; servis destekliyorsa cevap başlıklarından kalan ve yenilenme bilgisini oku. Kimlik/anahtar/plan kapsamını göz ardı etme.

Platform izin verdiği halde proje daha düşük bir sınır koyabilir. Bu editoryal/operasyonel tercih platformun zorunlu limiti diye sunulmamalıdır. Geçersiz limit, negatif değer veya zaman birimi belirsizliği güvenli bir konfigürasyon hatası olmalıdır.

## 3. İstek azaltma sırası

1. Aynı anda gelen eşdeğer okumaları birleştir; tek sonucu paylaş.
2. Uygun ve hesap kapsamlı cache kullan; tazelik şartını açık tut.
3. Her ekranda bütün mağazayı yeniden çekmek yerine pagination/delta kullan.
4. Servis destekliyorsa koşullu istek veya toplu okuma değerlendir; bunların da kota tüketebileceğini kontrol et.
5. Desteklenen webhook ile polling ihtiyacını azalt; olayları yine tekilleştir.
6. Polling gerekiyorsa durum değişimine göre aralığı büyüt; terminal işte durdur.

Bir butonun yükleniyor olması kullanıcıyı her saniye aynı create isteğini göndermeye itmemelidir. Durum sorgulama ile dış yazma ayrı operasyonlardır. Çift tıklamayı kapatmak yararlıdır; sunucu tekilliğinin yerine geçmez.

## 4. 429 ve servis hataları

Oran sınırı yanıtında sağlayıcının desteklediği bekleme bilgisini uygula. `Retry-After` mevcutsa biçimini doğru yorumla; servis saniye veya HTTP tarih biçimi kullanabilir. Ortak bağlantı için cooldown'u paylaş; başka worker boşluktan yeniden saldırmasın.

Başlık yoksa sınırlı exponential backoff ve jitter kullanılabilir. Aynı saniyede bütün işçilerin uyanması yeni bir yoğunluk dalgası oluşturur. Tekrar sayısı, toplam süre ve maliyet sınırı olsun.

Kimlik/izin hatasını hız hatası gibi tekrar etme. Yazma çağrısının timeout'u da yalnızca bekleyip yeni bir write göndermekle çözülemez; dış etkiyi önce uzlaştır. Ayrıntılar [sağlayıcı maliyeti modülünde](12-saglayici-hatalari-ve-maliyet.md).

## 5. Arka basınç ve adalet

Kuyruk dolduğunda daha fazla paralel işçi açmak her zaman çözüm değildir. Dış servis kotası aynıysa yalnızca daha fazla reddedilen istek ve retry üretir. Kabul hızı, yürütme hızı ve kuyruk uzunluğu birlikte yönetilmelidir.

Tek hesabın büyük partisi diğer hesapları aç bırakmamalıdır. Hesap başına adil sıra ve eşzamanlılık kullan. Aynı müşterinin kota engelini başka hesap, anahtar veya proxy ile aşmaya çalışma. Resmî kota artışı gerekiyorsa bunu ayrı kapasite kararı olarak ele al.

## 6. Ölçülecek alanlar

Gerekli örnek alanlar: kota kapsamı, işlem sınıfı, kabul edilen/ertelenen istek sayısı, 429 oranı, bekleme süresi, uçtan uca iş süresi, retry sayısı, cache tazeliği ve terminal hata sınıfı. İstek gövdesini veya müşteri verisini metrik etiketi yapma.

| Senaryo | Beklenen davranış |
|---|---|
| UI ve cron aynı kaydı aynı anda istiyor | Uygun okuma birleştirme/cache; ortak kota |
| Sağlayıcı bekleme süresi verdi | İlgili ortak kapsam duraklar |
| Bir worker yeniden başladı | Ortak cooldown ve iş tekilliği kaybolmaz |
| İş tamamlandı | Polling durur |
| Günlük limit doldu | Yeni istek kabulü politikaya göre bekler; gizli anahtar dönüşümü yok |
| Sağlayıcı uzun süre hata veriyor | Sınırlı devre kesme ve kontrollü yeniden deneme |
| Envanter okuma kotaya takıldı | Duplicate kontrolü tamamlandı sayılmaz |

## Kabul kontrolleri ve görev

- [ ] Kota süreçler arasında ortak uygulanıyor.
- [ ] Okuma, yazma ve ücretli üretim farklı sınıflarda.
- [ ] Polling terminal durumlarda duruyor.
- [ ] Backoff/jitter, ortak cooldown ve deneme sınırı var.
- [ ] Bilinmeyen limit sınırsız istek izni vermiyor.
- [ ] Timeout olmuş write uzlaştırılmadan yeniden gönderilmiyor.
- [ ] Anahtar/hesap değiştirerek kota aşma yok.

> İstek kaynaklarını UI, cron, worker ve retry olarak çıkar. Aynı bağlantı için ortak kota ve cooldown uygula. Eşdeğer okumaları birleştir, terminal polling'i durdur. Servis limitini güncel kapsamıyla doğrula; sabit bir sayıyı bütün API'lere uygulama. 429 ve timeout-write yollarını ayrı kabul senaryolarıyla kontrol et.
