# 23 — Duplicate ilan oluşturmama ve yayın öncesi uzlaştırma

[Ana dizin](../README.md) · [Yarım yükleme kurtarma](13-yarim-kalan-yayin-kurtarma.md)

Bu çalışma sözleşmesinde aynı mantıksal ürün için duplicate ilan girilmez. Başlıkta birkaç kelime değiştirmek, görseli yeniden sıkıştırmak veya yeni bir yerel iş kimliği üretmek ikinci ilanı yeni ürün yapmaz. Belirli bir pazaryerinin bütün duplicate politikalarını bildiğimiz varsayılmaz; güncel platform kuralları ayrıca kontrol edilir.

## 1. Ürün tekrarı, istek tekrarı ve görsel benzerliği

Üç denetim birbirini tamamlar:

- **İstek tekilliği:** Aynı yayın eyleminin retry veya çift tıklamayla iki kez çalışmaması.
- **Ürün–ilan bağı:** Aynı ürünün aynı hedef mağazada zaten bir taslak/ilan veya yarım yayın kaydı olup olmadığı.
- **İçerik benzerliği:** Farklı ürün kimliğiyle gelen adayın mevcut teklifle gerçekten aynı olup olmadığı.

SHA-256 aynı dosyayı yakalar; aynı ürünün farklı sıkıştırılmış görselini veya farklı yazılmış başlığını tek başına yakalamaz. Benzerlik skoru da tek başına her iki ürünün aynı olduğunu kesinleştirmez. Kimlik bağı, teklif içeriği ve kanıt birlikte değerlendirilmelidir.

## 2. Yayın kapısında gerekli bağlam

| Alan | Amaç |
|---|---|
| Hesap, hedef mağaza, bağlantı sürümü | Doğru yayın kapsamı |
| Mantıksal ürün ve anlamlı ürün sürümü | Aynı üründe retry ile gerçek revizyonu ayırma |
| İlk yayın eylemi ve dış ilan referansı | Yeni create yerine mevcut kayda devam |
| Yayın olay geçmişi | İlk hata ve sonraki denemeleri koruma |
| Kaynak/görsel özetleri | Birebir ve yakın tekrar kontrolü |
| Teklif özeti | Ürün türü, varyasyon, adet, lisans veya teslim içeriği |
| Envanter gözleminin kapsamı/tazeliği | “Bulunamadı” sonucunun güvenilirliği |
| Duplicate kararı ve gerekçesi | Engel veya insan incelemesinin açıklanması |

Başlık+mağaza adını tek anahtar yapmak yeterli değildir. Başlığın değişmesi bağı koparmamalı; gerçek yeni ürün de yanlış bir normalizasyonla eski ürüne birleştirilmemelidir.

## 3. Create çağrısından önce

1. Yayın yetkisini ve hedefi doğrula.
2. Yerel ürünün mevcut dış kimliğini ve olay geçmişini kontrol et.
3. Mevcut taslak/ilan varsa izinli güncelleme veya eksik yükleme yoluna yönlendir.
4. Önceki create sonucu belirsizse uzlaştır; yeni create gönderme.
5. Hedefte duplicate adayını kontrol et; listeleme tüm sayfaları ve ilgili durumları kapsamalı.
6. Yeni create ancak kanıt yeterli ve tekil claim alınmışsa gönderilir.

Okunamayan mağaza listesi boş liste değildir. Yetki hatası, kota, pagination eksikliği ve eski cache durumunda “duplicate yok” diye yayın kapısını açma. Bütün hedef envanterini her tıklamada çekmek yerine delta/cache kullanılabilir; tazelik ve eksik kapsam kararın içinde görünür olmalıdır.

## 4. Taslak, pasif ve arşivlenmiş kayıtlar

Yalnızca aktif ilanlarda arama yapmak yeterli değildir. Aynı ürünün taslağı veya yarım kalmış dış kaydı bulunabilir. Pasif kaydın nasıl kullanılacağı platform ve ürün politikasına bağlıdır; sıradan retry bunu yok sayıp yeni ilan açmaz.

Kaydedilmiş taslak gerçekten silinmişse açık ikame eylemi gerekir. Eski kimlik, hedef, yokluk ve kullanıcının ilgili yetkisi yeniden doğrulanır. İkame tekil olarak sahiplenilir ve eski kayda bağlanır. Bu yol, duplicate engelini “zorla yayınla” düğmesiyle aşma yolu değildir.

## 5. Karar ve hata senaryoları

| Gözlem | Karar |
|---|---|
| Çift tıklama, aynı ürün ve hedef | Mevcut sonucu veya işlem durumunu döndür |
| Önceki create timeout aldı | Yeni create öncesi dış sonucu uzlaştır |
| Aynı ürünün taslağı var | Aynı taslağı tamamla; yeni ilan açma |
| Başlık farklı ama teklif ve artwork aynı | Duplicate adayı olarak durdur/incele |
| Görsel benzer ama farklı doğrulanmış ürün | Kanıtla ayır; körlemesine birleştirme |
| Hedefte sadece ilk sayfa okunabildi | Kontrol eksik; duplicate yok sayma |
| Üretim/ilan listesi yenilemesi başarısız | İlk başarıyı koru; create'i tekrar çağırma |
| Başka mağaza veya hesapta kayıt bulundu | Sahiplik ve platform politikası ayrı; otomatik kopya yayınlama |

## 6. Görünür engel ve kabul kriterleri

Kullanıcıya hangi ürünün zaten bağlı olduğunu ve izinli sonraki eylemi göster. Başka hesabın özel ilan veya görsel bilgilerini bu gerekçeye dökme. “İlan zaten var; eksik görseli tamamla” ile “sonuç henüz doğrulanamadı” farklı eylemler gerektirir.

- [ ] Aynı mantıksal iş eşzamanlı create üretmiyor.
- [ ] Retry, yeniden adlandırma ve yeni job kimliği duplicate kontrolünü sıfırlamıyor.
- [ ] Mevcut dış kimlik ve olay geçmişi ilk kontrol ediliyor.
- [ ] Pagination, taslak durumları ve cache tazeliği hesaba katılıyor.
- [ ] Eksik/başarısız envanter okuması “kayıt yok” sayılmıyor.
- [ ] Duplicate engeli backend'de uygulanıyor.
- [ ] İkame yetkisi ve eski kimlik bağı korunuyor.

## Dar görev metni

> Aynı mantıksal ürünün aynı mağazada ikinci ilana dönüşmesini engelle. Önce kayıtlı dış kimliği ve yayın geçmişini oku. Kısmi yayında mevcut kaydı tamamla; timeout sonucunu uzlaştır. Başlık veya dosya adı değişimini yeni ürün kanıtı sayma. Envanter kontrolü eksikse create'i kapalı tut. Gerçek dış yazma yetkisi yoksa yalnızca yerel denetim taslağı hazırla.
