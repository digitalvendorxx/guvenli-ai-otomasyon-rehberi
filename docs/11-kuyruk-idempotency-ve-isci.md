# 11 — Kuyruk, işlem tekilliği ve işçi sahiplenmesi

[Ana dizin](../README.md)

Bu modül kuyruktaki işin birden fazla kez teslim edilmesini normal kabul eder. Hedef, “tam bir kez teslim garantisi” ilan etmek yerine aynı mantıksal işin güvenle devam etmesi ve dış etkilerin kontrol edilmesidir. Alan adları örnektir; hazır entegrasyon kodu değildir.

## 1. Üç kimliği ayır

**İş kimliği** kullanıcının istediği mantıksal sonucu tanımlar. **Deneme kimliği** aynı işin belirli yürütmesini tanımlar. **Dış işlem kimliği** sağlayıcının kabul ettiği etkiyi izler. Bir deneme başarısız olduğunda iş kimliğini değiştirip tüm korumaları sıfırlama.

Örnek tekillik bileşimi: hesap kapsamı + işlem türü + kaynak kimliği + anlamlı sürüm. Tarih-saat eklemek her tıklamada yeni iş yaratıyorsa çift işlem koruması sağlamaz. İçerik gerçekten değiştiğinde eski sonucu yanlışlıkla döndürmemek için sürüm politikasını açık tut.

## 2. Örnek kalıcı veri sözleşmesi

| Alan | Amaç |
|---|---|
| `logical_key` | Aynı mantıksal işin tekrarlarını birleştirir |
| `owner_scope` | Hesaplar arası çakışmayı önler |
| `attempt_id` | Bir yürütmeyi diğerinden ayırır |
| `lease_until` | İşçinin sahiplenmesinin geçerli olduğu süre |
| `claim_version` | Eski işçinin sonradan yazmasını engelleyen artan sahiplik sürümü |
| `provider_request_key` | Destekleniyorsa dış idempotency anahtarı |
| `external_reference` | Sağlayıcının kesinleşmiş işlem referansı |
| `outcome_class` | Kesin başarı, kesin ret veya belirsiz sonuç |
| `first_error` / `last_error` | İlk sebebi kaybetmeden son durumu izler |
| `recovery_budget_used` | Ömür boyu kurtarma sınırının harcanan kısmı |

Anahtarların tekilliği ve sahiplenme yalnızca UI'da kontrol edilmez. Veritabanı kısıtı ve atomik güncelleme gerekir. Hata günlüğünde bütün payload yerine gerekli, erişimi kontrollü ilişkilendirme bilgisi tutulur.

## 3. Lease ve fencing aynı şey değildir

Süreli sahiplenme, işi uzun süre sahipsiz bırakmamaya yarar. Fencing ise eski işçinin geç gelen sonucunun yeni işçinin kararını ezmesini önler. Süre dolmuş işçinin “başarılı” yazması ancak güncel claim sürümüyle eşleşirse kabul edilmelidir.

Heartbeat uzatımı da aynı sahiplik koşuluna bağlı olmalıdır. Başkasının lease'ini uzatan veya iptal eden bir işçi, eşzamanlılık korumasını bozar. Sağlayıcı isteğinin uzun sürmesi lease'in gelişigüzel silinmesini haklı çıkarmaz.

Yerel fencing dış sağlayıcının daha önce kabul ettiği etkiyi geri almaz. Dış etkide idempotency veya uzlaştırma yine gerekir. “Lease bitti, yeni ödeme başlat” güvenli bir kurtarma kuralı değildir.

## 4. Çökme pencereleri

| Kesinti noktası | Beklenen kurtarma |
|---|---|
| İş kalıcı kaydedilmeden önce | Aynı mantıksal anahtarla güvenli kabul |
| İş kaydedildi, kuyruk mesajı çıkmadı | Outbox veya tarayıcıyla teslimi yeniden kur |
| Dış çağrı gönderilmeden süreç öldü | Çağrı başlamadığı kanıtlanabiliyorsa devam et |
| Sağlayıcı kabul etti, cevap kayboldu | Aynı dış anahtarla sorgula/uzlaştır; yeni etki üretme |
| Sonuç kaydedildi, kuyruk onayı kayboldu | Kalıcı başarıyı döndür, dış çağrıyı tekrarlama |
| Eski işçi yeni sahiplenmeden sonra döndü | Sahiplik sürümü uymayan yazmayı reddet |

Outbox, kendi veri tabanındaki niyet ile mesaj teslimi arasındaki boşluğu yönetir. Dış sağlayıcıda tam bir kez etkiyi tek başına garanti etmez. Kullanılan kuyruk ve veri tabanının gerçek işlem yeteneklerine göre tasarla.

## 5. İptal ve geri dönüş

İptal istenmesi ile iptalin tamamlanması ayrı durumlardır. Çağrı öncesi iptal, dış etkiyi önleyebilir. Çağrı sonrası iptal ise sağlayıcıda ayrı bir iptal, iade veya telafi gerektirebilir.

İptal edilmiş bir işi UI'dan gizlemek kanıtı silmek değildir. İşin son durumu, önceki denemeler ve dış referansları korunur. Yeni ikame iş gerekiyorsa eski işten türeme bağıyla yeni iş kimliği kullanılır; sıradan retry yeni iş yaratmaz.

## 6. Adalet, kota ve parti sırası

Tek hesap büyük parti gönderdiğinde diğer hesapları aç bırakma. Hesap başına eşzamanlılık, sağlayıcı kotası ve global kaynak sınırlarını ayrı uygula. Bir alt işin yeniden denenmesi partinin kabul edilen toplamını veya kullanıcının orijinal sıra yerini otomatik artırmamalıdır.

Parti tamamlanmasını yalnızca “çalışan iş kalmadı” diye ölçme. Başarılı, kalıcı hatalı, iptal, bekleyen ve belirsiz alt iş sayıları tutarlı olmalıdır. Terminal hata bir alt işin başarılı teslim edildiği anlamına gelmez.

## 7. Kabul testleri

- İki eşzamanlı kabul aynı iş için tek kalıcı iş oluşturur.
- İki işçi yarıştığında yalnızca biri dış işlemi sahiplenebilir; eski sahiplenme sürümündeki işçinin yazması reddedilir.
- Cevabı kaybolmuş dış istek yeni anahtarla tekrarlanmaz.
- Süreç yeniden başladığında kalıcı başarı korunur.
- Sahiplenme süresi dolması ömür boyu kurtarma bütçesini sıfırlamaz.
- İptal sonrası sync eski işi aktif hale getirmez.
- Bir hesaptaki iptal veya kurtarma başka hesabın işini etkileyemez.

## Dar görev metni

> Mevcut kuyruğun mantıksal iş, deneme, sahiplenme ve dış etki kimliklerini çıkar. Çökme pencerelerini test et. İşin sahibi değiştiğinde eski işçinin yazmasını engelle. Belirsiz dış sonucu körlemesine tekrarlama; uzlaştırma durumunu kalıcılaştır. Başarılı alt işleri ve kullanıcının parti sırasını koruyarak yalnızca eksik adımı devam ettir.
