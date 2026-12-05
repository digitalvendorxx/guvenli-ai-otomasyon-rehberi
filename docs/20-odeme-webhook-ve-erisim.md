# 20 — Ödeme bağlantısı, webhook ve erişim hakkının birlikte doğrulanması

[Ana dizin](../README.md)

Bir ödeme bağlantısının açılması, satın alan kişinin doğru pakete erişeceğini kanıtlamaz. Sağlayıcı tarafında fiyat oluşturma, uygulamada paket eşleme, webhook işleme ve erişim verme ayrı sözleşmelerdir. Bu modül gerçek hesap, tutar veya ödeme bağlantısı içermez.

## 1. Link oluşturmadan önce mevcut sözleşmeyi oku

Yeni tutar veya yeni paket için önce şu zinciri incele:

```text
ürün/paket tanımı
→ sağlayıcı fiyatı ve ödeme modu
→ checkout metadata eşlemesi
→ webhook doğrulama ve olay işleme
→ ödeme kaydı
→ erişim/hak verme
→ kullanıcı hesabında gerçek durum
```

Uygulama paketleri yalnızca belirli bir fiyat veya metadata kimliği üzerinden tanıyorsa sağlayıcıda rastgele yeni tutar açmak yeterli değildir. Kayıtlı eşlemeyi ve olay tüketicilerini kontrol etmeden bağlantıyı “hazır” diye sunma.

## 2. Mode ve miktar ayrımları

| Alan | Sorulacak soru |
|---|---|
| Test/canlı modu | Görev hangi ortamı yetkilendiriyor? |
| Tek seferlik/abonelik | İstenen ödeme davranışı hangisi? |
| Para birimi | Fiyat ve uygulama eşlemesi aynı birimi kullanıyor mu? |
| Birim tutar | Sağlayıcının minor-unit kuralı doğru uygulanıyor mu? |
| Adet | Beklenmeyen çoklu adet veya ek satır var mı? |
| Paket kimliği/sürümü | Erişim sözleşmesinin hangi sürümü? |
| Aktiflik | Yeni ve eski bağlantıların kullanım politikası ne? |

Bütün para birimlerinin aynı ondalık basamak sayısını kullandığını varsayma. Gösterilen fiyat ile sağlayıcıya gönderilen tamsayı tutar arasındaki dönüşüm para birimi sözleşmesine bağlı olmalıdır.

## 3. Yeni link yaratmak mı, mevcut linki kullanmak mı?

Aynı paket için mevcut geçerli bağlantı varsa yeni kopya açmadan önce onu incele. Oluşturma isteği belirsiz sonuçlandıysa ikinci linki körlemesine yaratma. Sağlayıcı anahtarı veya paket kimliğiyle uzlaştır.

Yeni link oluşturulmuşsa sağlayıcıdan yeniden oku: fiyat, para birimi, ödeme türü, kalem sayısı, adet ve metadata. Yerel isteğin doğru olması sağlayıcının son kaydını okumakla aynı değildir. Eski linkleri kapatmak veya fiyat değiştirmek ayrıca görev kapsamına uymalıdır.

## 4. Webhook güvenliği ve tekillik

Olayı sağlayıcının imza yöntemine göre ham gövde üzerinde doğrula. Desteklenen zaman damgası kontrollerini uygula. İmzanın geçerli olması olayın daha önce işlenmediğini göstermez; olay kimliğinde ve mantıksal ödeme etkisinde tekrar koruması gerekir.

Olaylar beklenen sırada gelmeyebilir. Henüz uygulama kaydı oluşmadan ödeme olayı gelmesi veya eski bir güncellemenin sonra ulaşması için deterministik davranış tasarla. Webhook'a başarılı cevap vermekle erişim verme işinin tamamlanması ayrı olabilir; kullanılan kuyruk modeli bunu görünür tutmalıdır.

Kullanıcının tarayıcıdaki “başarılı” sayfasına gelmesi ödeme kanıtı değildir. Erişim kararını doğrulanmış sunucu olayına ve ödeme durumuna bağla. Metadata'yı da sahiplik doğrulaması olmadan rastgele hesap erişimine dönüştürme.

## 5. İade ve erişim politikası

Tam iade, kısmi iade, itiraz ve abonelik sonlandırma aynı durum değildir. Her birinin erişim etkisi açıkça tanımlanmalıdır. Kısmi iadenin otomatik tam erişim kesmesi veya tam iadenin hiçbir etkisi olmaması ancak ürünün bilinçli politikasıysa uygulanabilir.

Ödeme geçmişini silerek erişim sorununu düzeltme. Erişim değişikliğini kendi olay kaydıyla izle. Bir webhook tekrarı daha önce geri alınmış hakkı yanlışlıkla tekrar açmamalıdır.

## 6. Kontrol düzeyleri

**Bağlantı kontrolü:** Sayfa açılıyor, doğru paket ve fiyat görünüyor.

**Sözleşme kontrolü:** Uygulama fiyatı/paketi tanıyor; webhook ve erişim yolları uyumlu.

**Uçtan uca kontrol:** Yetkilendirilmiş test satın alması veya uygun test olayı ödeme kaydı ve erişim sonucunu oluşturuyor.

Gerçek ödeme yapma yetkisi yoksa ilk iki kontrolü tamamla; uçtan uca mali testin yapılmadığını belirt. HTTP 200, gerçek tahsilat veya erişim kanıtı değildir.

## Hata senaryoları

- Yeni fiyat sağlayıcıda oluştu ama uygulama paket eşlemesi yok: erişim hazır sayılmaz.
- Linkte fazladan satır veya değişebilir adet var: istenen satın alma sözleşmesi yeniden kontrol edilir.
- Webhook tekrarlanıyor: ikinci hak veya bakiye doğmaz.
- Yanlış ortamdan olay geliyor: ilgili ortamın işleme kuralına göre reddedilir; canlı hak açılmaz.
- Ödeme olayı kaydedildi, hak verme işi yarıda kaldı: ödeme yeniden tahsil edilmeden hak verme adımı sürdürülür.
- İade sonrası eski tamamlandı olayı geliyor: son durum politikası ihlal edilmez.

## Kabul kontrolleri ve görev

- [ ] Link sağlayıcıdan yeniden okunarak doğrulanmış.
- [ ] Paket/fiyat/metadata eşlemesi güncel tüketicilerle uyumlu.
- [ ] İmza, olay tekilliği ve sahiplik kontrolü var.
- [ ] Erişim değişikliği ödeme tekrarı gerektirmiyor.
- [ ] Gerçek mali test yapılıp yapılmadığı açıkça raporlanıyor.

> İstenen ödeme türü ve paket için mevcut checkout, webhook ve erişim sözleşmesini incele. Gerekliyse yalnızca yetkili linki oluştur ve sağlayıcıdan yeniden doğrula. Tekrar olayları, ortam ayrımı ve yarım erişim verme adımını test et. Linkin açılmasını gerçek satın alma ve erişim başarısı gibi sunma.
