# Etsy Personal / Seller API için ayıklanmış çalışma profili

[Ana dizin](README.md)

Bu profil, genel rehberdeki dersleri kendi Etsy mağazası için onaylı uygulama geliştirme kapsamına daraltır. Genel modüllerdeki her işlem Etsy API izni veya zorunluluğu değildir. Gerçek API anahtarı, uygulama onayı, mağaza verisi veya OAuth yetkisi bu dosyada bulunmaz.

Resmî belgeler 5 Aralık 2026 tarihinde kontrol edilmiştir. Kullanımdan önce uygulamanın Developer Portal'daki güncel erişimi ve onaylı kullanım amacı yeniden doğrulanmalıdır. Bu belge Etsy tarafından verilmiş bir uyumluluk veya erişim onayı değildir.

## 1. Önce uygulama türünü doğru belirle

Güncel giriş belgesi yeni uygulamaları **Seller App** olarak tanımlıyor: kayıtlı kendi mağazasına erişim, başka satıcıların özel mağaza verilerine veya geniş satıcı kitlesine hizmet verme kapsamı yok. Aynı belge, mevcut onaylı **Personal App** uygulamalarının çalışmaya devam ettiğini; yeni Personal App oluşturmanın artık açık olmadığını belirtiyor. **Commercial Access** başvurusu mevcut onaylı Personal App üzerinden ayrı değerlendiriliyor.

Bu nedenle eski bir “Personal Access belirli sayıda mağazaya izin verir” bilgisini yeni Seller App'e uygulama. Mağaza sayısını veya erişim hakkını bu dosyadan tahmin etme. Gerçek uygulama türünü, izin verilen hedefleri ve kullanım amacını doğrula. Bu profil kendi onaylı mağaza işlemleri içindir; başka satıcılara bağlantı açan SaaS yetkisi vermez.

Kaynak: [Etsy API giriş ve erişim türleri](https://developers.etsy.com/documentation/).

## 2. Önceki 50 maddenin elemesi

Aşağıdaki numaralar önceki 50 maddelik ders envanterine aittir; mevcut modül numaraları değildir.

| Karar | Önceki ders numaraları | Neden |
|---|---|---|
| Etsy uygulamasında kullanılabilir çekirdek | 1, 4–12, 26, 28, 30–31, 39–40, 42–43, 45–47, 50 | İzinli kanal, doğru hedef, işlem tekilliği, veri bütünlüğü, hata ayrımı, güvenlik ve taslak disiplini |
| İfade ve kapsam düzeltilerek tutulur | 2–3 | ChatGPT tarayıcısını kullanmama bir çalışma tercihi; tek bağlantı yuvası bir uygulama kuralıdır. Bunlar bütün Etsy erişim türlerine ait evrensel hesap yasağı değildir |
| Personal API çekirdeğinden çıkarılır | 13–25, 27, 29, 32–38, 41, 44, 48–49 | Yerel muhasebe, harici ödeme sistemi, DB bakımı, hosting/deploy, Git taşıma ve metadata temizliği Etsy Personal API işlev veya zorunluluğu değildir |

Hariç tutma, bütün bu mühendislik uygulamalarının yasak olduğu anlamına gelmez. Ayrı uygulama modülünde gerekebilirler; Etsy API'nin doğrudan yaptığı veya zorunlu tuttuğu işlem gibi sunulmazlar. Özellikle yerel ledger düzeltmesi Etsy'de iade/iptal işlemi, harici ödeme linki de Etsy checkout alternatifi olarak anlatılmaz.

## 3. Kalan çalışma kuralları

1. **Onaylı uygulama kapsamı içinde kal.** Kayıt, OAuth veya anahtar sahibi olmak her kullanım amacına izin verildiği anlamına gelmez. Uygulamanın onaylı amacı ve Etsy koşulları birlikte değerlendirilir.
2. **Yalnızca izinli mağazada çalış.** Mağaza kimliğini yerel ayardan veya ekran adından tahmin etme; oturum ve dış kimlik bağını doğrula.
3. **Resmî OAuth akışını kullan.** İzin ve kapsamları doğrula; kullanıcı adı/parola veya çerez toplama yoluyla API yetkisi oluşturma.
4. **Gerekli en az scope'u iste.** Okuma için yazma veya silme izni isteme. Scope değişiyorsa belgeli yeniden yetkilendirme yolunu kullan.
5. **ChatGPT dahili tarayıcısını hesap operasyonu yolu yapma.** Bu profilin çalışma tercihidir. Kullanıcının resmî OAuth onayını uygun tarayıcıda vermesi ayrı bir adımdır.
6. **Aynı mantıksal bağlantıyı çoğaltma.** Aynı hesabın geri dönüşünü mevcut bağda işle; farklı dış hesap gelirse sessizce üzerine yazma. İzinli mağaza kapsamını uygulama erişimi belirler.
7. **Duplicate create üretme.** Aynı ürün/hedef için mevcut dış ilan kimliğini ve olay geçmişini kontrol et. Bu mühendislik korumasını Etsy'nin bütün benzer ilanları yasakladığı iddiasına dönüştürme.
8. **Belirsiz yazma sonucunu uzlaştır.** Timeout veya eksik liste cevabı üzerine ikinci taslak oluşturma. Etsy'nin her uç noktasında genel idempotency anahtarı desteği olduğunu varsayma.
9. **Mevcut taslağı tamamla.** Kısmi görsel/metin yüklemesi için yeni ürün veya görsel üretimi başlatma. Bilerek kapatılmış kaydı otomatik diriltme.
10. **API anahtarı düzeyindeki ortak kotayı uygula.** UI, cron ve worker aynı anahtarın QPS/QPD tüketimine katılır; her OAuth bağlantısı ayrı tam kota almış gibi davranma.
11. **QPD'yi gece yarısı sıfırlanıyor sanma.** Güncel belge kayan 24 saatlik pencere tanımlıyor. Gerçek limitleri Portal ve yanıt başlıklarından oku.
12. **429 beklemesini paylaş.** Etsy'nin `retry-after` saniye bilgisini dikkate al; sınırlı backoff uygula, terminal işte polling'i durdur. Ek anahtar veya uygulama açarak sınırı aşma.
13. **Kaynak olay ve kayıtları tekilleştir.** Aynı siparişin tekrar gelmesi ikinci üretim veya yerel kayıt oluşturmamalı. Tarihsel export partisini yeni kayıtlarla karıştırma.
14. **Alanların anlamını koru.** Dosya indirme, üretime gönderme veya Etsy kaydını değiştirme kanıtı değildir. İlk işlemle ikincil liste yenilemesinin sonuçlarını ayır.
15. **API hatasını doğru sınıflandır.** Yetki, kota, ağ, belirsiz dış etki ve yerel DB hatası aynı retry yoluna bağlanmamalı. Timeout, işin dış sistemde yapılmadığını göstermez.
16. **Sır ve müşteri verisini sınırla.** Tokenları, shared secret'ı ve kişisel payload'u public dosya, istem veya günlükte tutma. API verisini yalnızca gerekli kapsam ve süre boyunca işle.
17. **Kaynak altyapıyı anlamadan değiştirme.** Mevcut auth ve adapter'ı incele; basit bir Etsy entegrasyonu için gereksiz yeni servis şartı koyma. Testler gerçek mağazaya yazmamalı.
18. **Veri uydurma.** API'nin vermediği satış, arama hacmi, rekabet, sıralama veya gizli metrikleri doğrulanmış değer gibi üretme.
19. **Taslak ve yayın yetkisini ayır.** Bu çalışma profilinde varsayılan çıktı yerel inceleme taslağıdır. Etsy'de taslak oluşturmak da dış yazmadır. Resmî Listings API taslak ve durum güncelleme işlemlerini destekler; bu nedenle “Etsy API otomatik yayını teknik olarak hiç desteklemez” iddiası kurulmaz.
20. **İşi doğru kapsamda tamamla.** Başarıyı etkilenen kayıt ve izinli akışla doğrula. Hazırlanan, yazılan ve doğrulanamayan sonucu ayrı raporla.

## 4. Onay olmadan bu profile alınmayacak kullanımlar

Etsy API Terms of Use §5, belirli otomatik erişim/analiz/scraping kullanımlarını ve API üzerinden analitik, makine öğrenmesi, AI model eğitimi gibi amaçlarla içerik toplama/tarama/isteme faaliyetlerini açık yazılı Etsy iznine bağlıyor. Uygulamanın genel API erişimi veya bir kullanıcının OAuth onayı bu özel kapsamı otomatik olarak karşılıyor diye varsayılmaz.

Bu profilin varsayılan kapalı alanları:

- Rakip mağaza/ilan tarama, toplu pazar analizi ve API'den çekilen içerikle izinsiz AI/analitik hattı.
- Başka satıcıların özel verisini toplama veya kişisel erişimle herkese hizmet veren uygulama açma.
- Kullanıcı adı/parola ya da çerez toplama; iç/legacy API kullanma; tarayıcı eklentisiyle izinsiz erişim.
- Anahtar/uygulama çoğaltarak kota aşma; sahte görüntülenme, yorum veya etkileşim üretme.
- Etsy checkout'u atlatma, Etsy satışını dış ödeme linkine yönlendirme.
- Gerekli yazılı izin olmadan API verisiyle müşterilere harici e-posta/SMS üzerinden sipariş, kargo veya takip bildirimi gönderme.

API üzerinden alınan veriyi önce yerel dosyaya kaydetmek, sonra analiz etmek bu veri kullanım koşullarını ortadan kaldırmaz. Kullanıcının bağımsız oluşturduğu ve işleme hakkına sahip olduğu yerel taslaklar ile Etsy API'den alınan içerik aynı kaynak değildir; köken kaydı korunmalıdır.

İlgili kaynak: [Etsy API Terms of Use — §3 ve §5](https://www.etsy.com/legal/api/).

## 5. C2PA ve genel görsel işlemleri

İncelenen Etsy API belgelerinde gömülü C2PA bloğunu kaldırmak Personal/Seller API kullanımı için zorunlu adım olarak belgelenmiyor. Bu nedenle **bu profil C2PA kaldırmayı zorunlu tutmaz ve otomatik başlatmaz**. Metadata temizliğinin Etsy uyumu, SEO avantajı veya tespitten kaçış sağladığı iddia edilmez.

Kullanıcı ayrıca izinli bir yerel metadata işlemi isterse [isteğe bağlı modül](docs/25-c2pa-ve-fotograf-metadata.md) kullanılabilir; orijinal ve gerekli beyanlar korunur. Bu ayrı dosya işlemi API'den alınan içerik için ek veri kullanma yetkisi sağlamaz.

Duvar kâğıdı üretimi, baskı/kesim, tedarikçi faturası, cüzdan, ödeme linki, hosting ve deploy modülleri de bu profilin varsayılan görev kapsamına dahil değildir.

## 6. Makineye uyarlanacak örnek profil

[Etsy Personal/Seller örnek JSON](sablonlar/etsy-personal-api-profili.ornek.json) gerçek erişim bilgisi içermez ve çalışır uygulama ayarı değildir. App türü, onay ve mağaza kapsamı doğrulanmadan dış çağrı başlatılmamalıdır. `null` alanlar yetki veya limitsiz kullanım anlamına gelmez.

## 7. Kaynaklar ve uygulama öncesi kontrol

- [Erişim türleri ve başvuru kapsamı](https://developers.etsy.com/documentation/)
- [OAuth ve scope sözleşmesi](https://developers.etsy.com/documentation/essentials/authentication/)
- [İstek standartları](https://developers.etsy.com/documentation/essentials/requests/)
- [API anahtarı düzeyinde QPS/QPD ve kayan pencere](https://developers.etsy.com/documentation/essentials/rate-limits/)
- [Taslak ve ilan yaşam döngüsü](https://developers.etsy.com/documentation/tutorials/listings/)
- [API kullanım koşulları](https://www.etsy.com/legal/api/)

Uygulamaya geçmeden önce: app türü ve onaylı amaç, izinli mağaza, OAuth scope'ları, gerçek kota, yapılacak dış yazma ve veri kullanım amacı birlikte doğrulanır. Bu inceleme belirli bir gerçek uygulamanın hesabını veya onay durumunu doğrulamamıştır.
