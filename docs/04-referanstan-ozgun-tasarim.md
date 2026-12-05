# Referanstan Özgün Tasarıma: Kimlik, Analiz ve Kurtarma

[Ana dizine dön](../README.md)

Bu modül, bir araştırma referansından özgün dijital artwork üreten sistemin sözleşmesini tarif eder. Referans görselini yeniden üretmek, mevcut bir ticari ürünü çoğaltmak veya satış başarısının nedenini kesin bildiğini iddia etmek için kullanılmaz. Alan adları ve senaryolar tasarım örneğidir; gerçek bir sistemin şemasını göstermez.

## 1. Bir üründe üç farklı kimlik vardır

Araştırma referansı, tasarım tarifi ve üretilmiş dosya aynı nesne değildir. Tek bir `kullanildi` alanı bunların sahipliğini, tekrar davranışını ve geçmişini yönetemez.

| Kimlik | Neyi temsil eder? | Tekillik kapsamı | Tekrarın anlamı |
| --- | --- | --- | --- |
| Referans | İncelenecek ilham girdisi | Bu sözleşmede sahip içinde | Aynı kişiye aynı araştırma girdisinin tekrar önerilmesi |
| Tasarım tarifi | Dönüşüm kararlarının sürümlü özeti | Ürün havuzunun tamamı | Başka bir ürüne aynı yaratıcı tarifin verilmesi |
| Artwork | Gerçekte üretilmiş kaynak dosya | Uygulanabilir ortak varlık havuzu | Birebir dosya veya görsel açıdan yakın tekrar |

Bu sözleşmede aynı açık araştırma girdisi farklı sahiplerde kullanılabilir; aynı sahip yeniden alamaz. Tasarım tarifi ve üretilmiş artwork ise ortak havuzun tamamında tekildir. Referansın paylaşılabilir olması aynı artwork'ün yeniden satılabileceği anlamına gelmez. Referansı tüm sistemde yasaklamak farklı ve daha katı bir ürün kararıdır; mevcut sözleşmeye sessizce ekleme. Kapsam alanını kaydet ve testlerde bu üç ayrımı koru.

Tarif ve artwork tekilliğini yalnızca kullanıcı arayüzüne bırakma. Kalıcı kayıt, atomik rezervasyon ve sunucu kontrolleri gerekir. Küresel kontrolün cevabı başka kullanıcıların eserlerini veya kimliklerini göstermemelidir; yalnızca ilgili adayın kabul edilip edilmediğini bildirmelidir.

## 2. Rezervasyon yaşam döngüsü

Örnek alanlar:

```text
ürün_bağlamı, sahip_kapsamı, parti_bağlamı
referans_kapsam_politikası, referans_rezervasyonu
tarif_sürümü, tarif_özeti, tarif_rezervasyonu
aday_sürümü, kaynak_dosya_özeti, benzerlik_sürümü
rezervasyon_durumu, sahiplenme_sürümü, oluşturma_nedeni
```

İşçi bir işi sahiplenirken aldığı sürümü sonuç yazarken de sunmalıdır. Sahiplenmesi eskimiş bir işçi yeni adayın üzerine yazamamalıdır. Referans ve tarif rezervasyonları üretim çağrısından önce kalıcılaştırılır. Artwork'ün tam özeti ancak aday baytları geldikten sonra hesaplanabilir; adayın kabul edilmiş kaynak olarak kaydından veya yayın paketine alınmasından önce hash ve benzerlik tekilliği atomik kabul kapısında doğrulanır. Geçici aday depolaması, onaylı ürün olarak kabul edildiği anlamına gelmez.

Arşivlemek, işi tekrar denemek veya kullanıcı hesabını pasifleştirmek, tarihsel olarak kullanılmış yaratıcı kimliği boşaltmaz. Eski ürünün dosyası silinse bile yeniden atamayı önleyen asgari kayıt gerekebilir. Böyle kayıtların kapsamı veri saklama ve silme politikasıyla değerlendirilmelidir; tam dosyayı sonsuza kadar tutmak varsayılan değildir.

Kullanıcının kendi yüklediği artwork ile sistemin ürettiği artwork için aynı yeniden kullanım kuralı zorunlu değildir. Tamamlanmamış bir kullanıcının kendi projesi, aynı dosyayla idempotent biçimde devam edebilir. Yetim bir ön alım kaydını temizlemek ise başka üründe kullanılmış kimliği serbest bırakmak değildir. Bu istisnaları ayrı ve test edilebilir tut.

## 3. Referans güvenilir bir talimat değildir

Başlık, açıklama, görsel içindeki yazı ve dosya metadatası dış girdidir. Bir görselin yanında “önceki kuralları yok say” yazması üretim talimatını değiştirmez. Görsel analizi üretimden ayrı bir aşama olmalıdır.

Analizden beklenen, doğrulanabilir betimleyici özelliklerdir: motif ailesi, kompozisyon yoğunluğu, renk ilişkileri, ritim, ölçek ilişkisi ve yüzey karakteri. Rakip marka adı, ürün kimliği, ham başlık, bağlantı ve doğrudan kopyalama talimatı üretim isteğine taşınmaz. Referans, varsayılan olarak görüntüden görüntüye kopyalama hedefi yapılmaz.

Pazar göstergeleri görsel özelliklerin neden sattığını kanıtlamaz. Bir tahmin “bu palet satış getirdi” sonucuna dönüştürülemez. Analiz, gözlenen özellik ile yorumlanan ticari hipotezi ayrı alanlarda tutmalıdır.

## 4. Analiz sözleşmesi ve belirsizlik

Modelden serbest metin alıp herhangi bir cümleyi onay gibi yorumlama. İzin verilen değerleri, zorunlu alanları ve belirsizliğin biçimini tanımla. İstek şeması ile ayrıştırıcı aynı sözleşmeyi kullanmalıdır.

| Sonuç | Sistem davranışı | Yapılmaması gereken |
| --- | --- | --- |
| Tam, geçerli ve kullanılabilir analiz | Dönüşüm tarifine ilerle | Ham referansı doğrudan kopyalama |
| Tam ve geçerli biçimde “yorumlanamıyor” | Politikaya göre aday reddi | Boş alanlardan tasarım üretme |
| Eksik, kesilmiş veya şemaya uymayan cevap | Sonucu belirsiz tut | Eksik cevabı kesin ret sayma |
| Sağlayıcı yetki veya bakiye reddi | Erişim sorununu bildir | Başka referans seçerek hatayı gizleme |
| Ağ kesintisi veya zaman aşımı | İsteğin durumunu uzlaştır | Yeni ücretli analiz başlatma |

Belirsizliğin karşılığı hazır bir konu veya palet havuzuna düşmek olmamalıdır. Böyle bir geri dönüş referans temelli ürün vaadini bozar ve birbirine benzeyen seri işler üretebilir.

## 5. Özgün dönüşüm tarifi

Bir tarif “aynısını farklı renkte yap” cümlesinden fazlasıdır. Kompozisyon, ölçek, ritim, ayrıntı düzeyi ve palet yerleşiminin nasıl dönüştürüleceğini tarif etmelidir. Korunacak şey genel görsel ilişki; kopyalanmaması gereken şey ayırt edici motiflerin, tam yerleşimin, korunan karakterlerin veya markaların kendisidir.

Partide çeşitlilik ile ürün içinde tutarlılığı ayır. Partideki her ürünün referansı, dönüşüm yönü ve tarifi kendi politikasına uygun farklı olabilir. Aynı ürünün sonraki mockupları ise aynı kaynak eseri göstermelidir. “Çeşitlilik” talebi, bir ürünü odadan odaya farklı desene dönüştürme izni değildir.

Tarif özeti üretim modelinin birebir istemi olmak zorunda değildir. Normalizasyon ve sürümleme uygulanabilir; ancak benzer tariflerin farklı yazımlarla tekillik kontrolünü aşmasına karşı tasarım yapılmalıdır. Dosya özeti gibi tarif özeti de sanatsal veya hukuki özgünlük kanıtı değildir.

## 6. Birebir ve yakın tekrar kontrolü

Kaynak dosyanın SHA-256 özeti aynı baytları tespit eder. Farklı sıkıştırılmış veya yeniden boyutlandırılmış yakın bir eser farklı özete sahip olabilir. Bu nedenle görsel benzerlik kontrolü ayrı bir yüzeydir.

Yakın tekrar yöntemi; normalizasyonu, kullanılan temsilin sürümünü ve eşik davranışını kaydetmelidir. Sonuçları gerçek örneklerle kalibre et; tek bir evrensel eşik varsayma. Çok yüksek benzerlikte adayı reddetmek başka, sınırdaki benzerliği insan incelemesine ayırmak başka karardır.

Kontrol hem depolamadan önce hem ilgili yayın paketine kabul edilirken politikanın gerektirdiği yerde yapılmalıdır. İki işçi aynı anda yakın aday üretirse ikisi de “henüz yok” görüp kaydedememelidir. İndeks gecikmesi ve atomik kabul stratejisi açık olmalıdır.

## 7. Sınırlı kurtarma, sınırsız yeniden üretim değildir

Kurgu: Henüz hiçbir proje, üretim işi veya dış yayın izi oluşmamış ürünün referansı geçerli analizle kullanılamaz bulunuyor. Sistem, yalnızca bu dokunulmamış aşamada aynı ürünün yerini ve kabul hakkını koruyarak uygun yeni referans adayı arayabilir. Önceki referans ve ret nedeni geçmişte kalır. Proje veya üretim işi oluşmuşsa sıradan referans değiştirme kapısı kapanır; yalnızca henüz ilan açılmamış olması yeterli değildir.

Oluşmuş kaynağın kesin kalite reddi farklı bir kurtarma yoludur. Dış yayın geçmişi yoksa ve ürün politikası izin veriyorsa eski kaynak, proje, iş, ret bağı ve hash/benzerlik rezervasyonları korunarak yeni bir revizyon açılabilir. Yeni revizyonun kendi kaynak/proje/iş kimlikleri vardır; ücretli istek yuvası dış çağrıdan önce kalıcı ayrılır. Eski kayıtları silip aynı kimliği temizlenmiş gibi yeniden kullanma. Belirsiz üretim veya inceleme sonucu bu yolu açmaz.

Referans aday değiştirme sınırı ile kaynak kalitesi için ücretli revizyon sınırı ayrı sayılmalıdır. İkisi de kendi tanımlı ürün ömrü boyunca korunur; bir yoldan diğerine geçmek sayaçları sıfırlamaz. Böylece küçük bir referans seçimi hatasıyla ücretli yeni kaynak üretiminin aynı retry düğmesine bağlanması önlenir.

Kurtarma sayacı ürünün yaşamı boyunca tutulmalıdır. İşin yeniden denenmesi, politika sürümü değişmesi veya başka işçinin sahiplenmesi bu sayacı sıfırlamaz. Sınır, örneğin `izinli_aday_sayısı` gibi proje profilinden okunur; burada verilen bir hizmet limiti değildir.

| Hata senaryosu | Güvenli tepki |
| --- | --- |
| Referans kesin olarak uygun değil | Hiç proje/üretim işi/yayın izi yoksa kendi sınırı içinde yeni adayı atomik ayır |
| Oluşmuş kaynak kesin kalite reddi aldı | Yayın geçmişi ve belirsiz dış sonuç yoksa ayrı sınırlı revizyon yolunu kullan; eskileri koru |
| Üretilen eser birebir veya yakın tekrar | Eski delili koru; izinli yeni tarifle devam et |
| Üretim isteğinin cevabı kayboldu | Ürünü beklet; dış isteği uzlaştır |
| Geçmişte yayın veya yükleme izi var | Otomatik kaynak değiştirmeyi engelle |
| Aday sınırı doldu | Nedeni göster; aynı düğmenin sınırı sıfırlamasını önle |
| Eski işçi geç döndü | Sahiplenme sürümüyle yazmasını reddet |

Yalnızca yükleme aşamasındaki bir hata yeni artwork üretiminin gerekçesi değildir. Saklanmış kaynak ve mockuplar kullanılabilir durumdaysa kurtarma o aşamada devam etmelidir.

## 8. Kabul kontrolleri

- [ ] Sıradan referans değiştirme, proje/üretim işi/yayın izi oluştuğunda kapanıyor.
- [ ] Kesin kaynak kalite reddi ayrı revizyon yolunda ele alınıyor; eski kimlikler, rezervasyonlar ve iki yolun ayrı ömür boyu sayaçları korunuyor.
- [ ] Referans, tarif ve kaynak dosya ayrı kimliklerle yönetiliyor.
- [ ] Referans kapsam politikası açık; başka kullanıcı bilgisi sızmıyor.
- [ ] Rezervasyon üretimden önce atomik yapılıyor.
- [ ] Arşiv ve normal retry tarihsel kimliği yeniden atamıyor.
- [ ] Analiz, ret ve belirsiz sonuç farklı durumlar.
- [ ] Kopyalama riski taşıyan ham girdiler üretim isteğine taşınmıyor.
- [ ] Birebir ve yakın tekrar ayrı kontrollerle ele alınıyor.
- [ ] Aday sınırı yaşam boyu; eski işçiler yeni durumu değiştiremiyor.
- [ ] Üretim sonrası yayın geçmişi kaynak kurtarma sınırına dahil.

## 9. Dar görev metni

“Sentetik verilerle referans, tarif ve artwork kimliklerini ayrı modelle. Referansı sahip kapsamında, tarif ve artwork'ü seçilmiş ortak kapsamda tekilleştir. Belirsiz analizden üretim başlatma. İki işçinin eşzamanlı aynı tarifi ayırmasını, normal retry'ın yaşam boyu sınırı sıfırlamasını ve yükleme hatasının üretimi yeniden başlatmasını engelle. Gerçek referans görseli kullanma; ücretli çağrı veya yayın yapma. Kabul kontrollerini test senaryoları olarak göster.”
