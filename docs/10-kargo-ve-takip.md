# Kargo Seçimi, Etiket Yaşam Döngüsü ve Takip Sahipliği

[Ana sayfa](../README.md)

Bu belge kargo otomasyonunun tasarım kurallarını verir. Taşıyıcı adları, numaralar ve profil anahtarları sentetiktir. Belirli bir işletmenin taşıyıcı tercihleri, ücretleri, anlaşmaları veya gerçek gönderileri paylaşılmaz.

## 1. Teklif, satın alma ve takip ayrı işlemlerdir

Kargo fiyatı sorgulamak, taşıyıcı seçmek, ücretli etiketi satın almak, mevcut etiketi yeniden indirmek ve takip numarasını siparişe bağlamak aynı yetki değildir. Birinci adımın yapılmış olması sonraki bütün adımları yetkilendirmez.

Gönderi taslağı, fiyat teklifi, satın alma denemesi, satın alınmış etiket ve takip ilişkisi ayrı kimliklerle izlenmelidir. Kullanıcıya gösterilen “etiket hazır” ifadesi, yerel bir PDF taslağı için kullanılmamalıdır. Etiketin gerçekten satın alındığını söylemek için sağlayıcı referansı ve satın alma sonucunun doğrulanması gerekir.

Yeni etiket satın alma yetkisi yoksa mevcut dosyayı düzenlemek veya yeniden indirmek mümkün olabilir; fakat bunun sonunda otomatik olarak yeni bir etiket alınmaz. Aynı şekilde bir takip kodunun verilmesi, hangi siparişe ait olduğu belli olmadan ilişki kurma yetkisi sayılmaz.

## 2. Taşıyıcı politikasını uçtan uca uygula

Kurgu bir projede `YASAKLI_TASIYICI` gelecekteki işlemler için engellenmiş olsun. Bu karar yalnızca açılır menüden bir seçeneği kaldırmakla uygulanmış olmaz. Fiyat listesi, otomatik en ucuz seçici, arka plan işçisi, kaydedilmiş tercih ve doğrudan satın alma uç noktası aynı politikayı kullanmalıdır.

Taşıyıcıların isim varyasyonları, sağlayıcı kimlikleri ve hizmet kodları eşlenmelidir. Görünen ada basit metin karşılaştırması yapmak, aynı taşıyıcının başka yazımla seçilmesine yol açabilir. Kısıt taşıyıcı düzeyindeyse alt hizmetlerden biri “farklı servis” diye geçiş yapmamalıdır.

Filtreyi teklif aşamasında uygula; ayrıca yazmadan hemen önce yeniden doğrula. Arada politika değişmiş veya teklif süresi dolmuş olabilir. “Teklif alınırken uygundu” satın alma anında yeterli değildir. Politika sürümünü ve uygunluk kararını gerekli kapsamda kaydet.

Uygun alternatif kalmıyorsa dur. En ucuz veya tek kalan seçenek yasaklıysa otomatik istisna yaratma. Kullanıcıya uygun hizmet bulunamadığını ve hangi ek bilginin kararı değiştirebileceğini açıkça göster; satın alma başarısızlığını genel servis arızası gibi sunma.

## 3. Veri sözleşmesi

| Alan | İşlev | Sınır |
| --- | --- | --- |
| `owner_scope`, `shop_key` | Doğru hesap ve mağaza | Her yazmada sunucu doğrular |
| `attempt_key`, `shipment_key` | Üretim ve paket bağlamı | Bir siparişin birden fazla paketi olabilir |
| `carrier_key`, `service_key` | Taşıyıcı ve hizmet | Görünen ada güvenilmez |
| `rate_ref`, `rate_expires_at` | Süreli fiyat teklifi | Başka gönderiye taşınamaz |
| `policy_version` | Uygunluk kararının sürümü | Satın alma öncesi tekrar değerlendirilir |
| `purchase_attempt_key` | Ücretli denemeyi tekilleştirme | Yenileme yeni satın alma olmamalı |
| `provider_label_ref` | Sağlayıcıdaki satın alınmış etiket | Yerel dosya adı bunun yerine geçmez |
| `tracking_code`, `tracking_carrier` | Takip kimliği | Kapsam ve sahiplik çözülmeden bağlanmaz |
| `label_state` | Taslak, belirsiz, satın alındı, iptal vb. | “Dosya var” durumundan türetilmez |
| `evidence_ref` | Erişimi kontrollü kanıt | Alıcı kişisel verisi genel günlükte bulunmaz |

Etiket dosyasının adres veya barkod taşıdığı unutulmamalıdır. Dosyayı herkese açık nesne deposunda tahmin edilebilir adla sunma. Süreli erişim, sahiplik kontrolü ve uygun saklama süresi kullan; paylaşılabilir hata örneğinde gerçek etiketi gösterme.

## 4. Karar tablosu

| Durum | Doğru davranış |
| --- | --- |
| Uygun teklifler var, satın alma yetkisi yok | Teklifleri göster; ücretli işlem yapma |
| Yasaklı taşıyıcı en ucuz | Seçimden önce hariç tut |
| Bütün teklifler uygunsuz | İşlemi durdur; otomatik alternatif uydurma |
| Kaydedilmiş teklif artık politika dışı | Satın alma öncesi reddet; yeni teklif al |
| Satın alma cevabı kayıp | Sağlayıcıda uzlaştır; körlemesine tekrar satın alma |
| Önceden alınmış etiket yeni politikaya uymuyor | Tarihsel etiketi koru; kendiliğinden değiştirme |
| Takip kodu var, hedef belirsiz | Platform, hesap ve gönderiyi netleştir |
| Etiket listesi yenilenemedi, satın alma doğrulandı | Satın alma başarısını koru; liste hatasını ayrı göster |

Politikanın ileriye dönük olması ile tarihsel etiketin geçerliliği farklıdır. Yeni kural, daha önce alınmış hizmeti kendiliğinden iptal etmek veya yeniden ücretlendirmek için yetki vermez. Mevcut etiketi değiştirmenin gerekip gerekmediği ayrıca değerlendirilir.

## 5. Belirsiz satın alma sonucunu uzlaştır

Etiket satın alma zaman aşımına uğrarsa ücret alınmış ve etiket oluşmuş olabilir. Yeni istek göndermeden önce sağlayıcının desteklediği idempotency anahtarı, işlem referansı veya güvenilir sorgu yöntemiyle sonucu bul. Tek başına yerel “başarısız” bayrağı dış işlemin gerçekleşmediğini kanıtlamaz.

Sağlayıcı aynı anahtarla güvenli tekrar destekliyorsa kapsam ve süre sınırlarını öğren. Desteklemiyorsa belirsiz denemeyi insan incelemesine veya özel uzlaştırma yoluna yönlendir. Farklı anahtar üretip yeniden göndermek çift tahsilat korumasını bozabilir.

İptal veya geri ödeme de ayrı durumdur. “İptal isteği alındı”, “etiket kullanılamaz” ve “ücret iade edildi” aynı aşama değildir. Takip ve finans görünümünü yalnızca doğrulanmış olaylarla güncelle. İptal edilmiş etiketin numarası, yanlışlıkla aktif gönderiye geri bağlanmamalıdır.

## 6. Mevcut etiketi biçimlendirirken korunacaklar

Bir etiketin sayfa boşluğunu azaltmak veya uygun baskı sayfasına yerleştirmek satın alma işlemi değildir. Taşıyıcı, hizmet, alıcı, adres, takip kodu ve barkod içeriği aynen korunmalıdır. Sığdırma sırasında barkodu kesme, esnetme veya yeniden çizme.

Baskı profili gerektiriyorsa örneğin standart bir etiket sayfası seçilir; bunun evrensel zorunluluk olduğu iddia edilmez. Oranı koruyarak yerleştir, barkod çevresindeki gerekli boş alanı bırak, yönü ve sayfa sınırlarını kontrol et. Görsel olarak okunaklı görünen barkodun makinece çözümlendiğini ayrıca doğrulamak gerekir.

Orijinal dosyayı sakla; düzenlenmiş sürümü ayrı kimlik veya dosya adıyla tut. PDF'deki görünür takip kodu ile çözümlenen barkod ve sağlayıcı kaydı uyumlu olmalıdır. Doğrulama gerçek alıcı verisini halka açık rapora kopyalamadan yapılır.

## 7. Takip kodunu doğru hedefe bağla

Kurgu `KURGU_TAKIP_A` tek başına hedef değildir. Önce ilgili platformu, hesabı, mağazayı ve gönderiyi belirle. Tedarikçinin verdiği kodun hangi üretim denemesine ait olduğunu da doğrula. Bir kod birden fazla adayla eşleşiyorsa en yeni siparişi otomatik seçme.

Bir takip kodunun yerel kayıtlarda bulunamaması, bunun yeni ve doğru bir kod olduğunu göstermez. İlgili dış kaynağa erişim yoksa bu sınırı belirt. Yazma yapılacaksa eski ilişkiyi, yeni hedefi ve yetkiyi kontrol et; kodu başka hesaptan “taşıma” yoluyla bağlama.

## 8. Hata senaryoları

**Arka plan seçicisi yasağı deldi:** Arayüz filtrelenmiş ama işçi ham teklifleri kullanıyor. Ortak uygunluk kararını yazmadan önce zorunlu kıl; tüm giriş yollarını test et.

**Politika güncellendi, eski teklif satın alındı:** Kaydedilmiş teklifte sürüm kontrolü yok. Satın alma anında güncel politikayı ve gönderi girdisini yeniden doğrula.

**Zaman aşımı sonrası çift ücret:** Her yeniden denemede yeni anahtar üretilmiş. Belirsiz denemeyi uzlaştır; aynı mantıksal satın alma için kimliği koru.

**Biçimlendirme yeni etikete dönüştü:** “Yenile” düğmesi dosya indirmek yerine satın alma çağırıyor. Yeniden indirme ile satın almayı ayrı işlem ve metinlerle sun.

**Takip başka siparişe yazıldı:** Koddan tahminle eşleştirme yapılmış. Doğru hesap, mağaza ve gönderi doğrulanana kadar yazmayı engelle.

**Liste hatası tekrar satın aldırdı:** Satın alma başarılı, etiket listesinin yenilenmesi hatalı. Sağlayıcı sonucunu koru; kullanıcıya yalnızca liste yenilemesini tekrar denet.

## 9. Değişmezler, kabul kontrolleri ve görev metni

- Yasaklı taşıyıcı fiyat, seçim, yetkilendirme ve satın alma yollarının tamamında engellenir.
- Uygun teklif kümesi boşsa ücretli işlem başlamaz.
- Mevcut satın alınmış etiket yeni politika nedeniyle kendiliğinden değiştirilmez.
- Belirsiz sonuç uzlaştırılmadan ikinci satın alma yapılmaz.
- Takip yazımı hesap, mağaza ve gönderi sahipliğini doğrular.
- Etiket biçimlendirme testi içerik, oran ve barkod okunabilirliğini korur.
- Satın alma başarısı ikincil liste hatasından ayrı gösterilir.

> Sentetik taşıyıcı ve gönderilerle denylist politikasını teklif, otomatik seçim ve satın alma öncesinde aynı şekilde uygula. Mevcut etiketi koru; gerçek etiket satın alma veya takip ilişkisi yazma. Zaman aşımı sonrası uzlaştırmayı, hedefi belirsiz takip kodunun engellenmesini ve ikincil liste hatasının tekrar satın alma üretmemesini doğrula.
