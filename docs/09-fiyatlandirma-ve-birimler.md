# Fiyatlandırma Sözleşmesi, Birimler ve Geçmiş Fiyatın Korunması

[Ana sayfa](../README.md)

Buradaki oranlar, alan adları ve profiller tasarım örnekleridir. Ticari fiyat, maliyet veya özel anlaşma açıklanmaz. Formüllerdeki dönüşüm sabitleri fiziksel birim dönüşümüdür; örnek tarifeler gerçek işletme fiyatı değildir.

## 1. Tek fiyat etiketi yerine tek fiyat sözleşmesi

Ölçüye, malzemeye veya varyasyona göre fiyatlanan bir üründe “başlangıç fiyatı” bütün işlemlerin gerçeği değildir. Liste, hesaplayıcı, teklif, ödeme, üretime kabul ve finansal kayıt aynı sözleşmeyi kullanmalıdır. Arayüzde seçilen malzeme başka, arka uçta tahsil edilen malzeme başka olamaz.

Fiyat sözleşmesi yalnızca bir oran tablosu değildir. Hangi birimin kabul edildiği, net alanın nasıl hesaplandığı, minimum ücretin bulunup bulunmadığı, fire veya panel kuralının nasıl uygulandığı, yuvarlamanın nerede yapıldığı ve hangi para biriminin geçerli olduğu da sözleşmenin parçasıdır.

“Tek kaynak” bütün uygulamalara aynı dosyayı kopyalamak demek değildir. Yetkili fiyatlandırma servisi veya sürümlü ortak sözleşme belirlenir; diğer yüzeyler bu kaynaktan türeyen sonucu kullanır. Arayüzün yaptığı önizleme, sunucudaki kesin doğrulamanın yerine geçmez.

## 2. Fiyat profilinin veri alanları

| Alan | Anlamı | Kontrol |
| --- | --- | --- |
| `material_key` | Kararlı malzeme kimliği | Görünen ad değişince tarife karışmamalı |
| `price_unit` | Alan, uzunluk, adet veya başka esas | Hesaplama yöntemiyle tutarlı olmalı |
| `rate_minor` | Tarife | Para birimi ve ölçek belli olmalı |
| `currency` | Para birimi | Dönüşüm varsa kaynak ve anı tutulmalı |
| `dimension_unit` | Girdinin birimi | Birim belirtilmeden ölçü kabul edilmemeli |
| `rounding_policy` | Yuvarlama sırası ve yönü | Ekran ve kesin hesap aynı davranmalı |
| `minimum_policy` | Minimum alan veya ücret kuralı | Varsa açıkça adlandırılmalı |
| `shipping_floor_policy` | Üretime kabul için kargo alt sınırı | Sunucu kararında uygulanmalı |
| `policy_version` | Kural sürümü | Eski teklifi açıklamaya yeterli olmalı |
| `valid_from`, `valid_until` | Geçerlilik | Belirsiz zaman dilimi kullanılmamalı |

Malzeme kimliği bilinmiyorsa varsayılan en ucuz tarifeye sessizce düşme. Önce seçim iste veya kuralın izin verdiği açık bir “malzeme bilinmiyor” durumunu göster. Fiyatın kesinleşmediğini söylemek yanlış tahsilattan daha doğru bir sonuçtur.

## 3. Boyut hesabında sıra önemlidir

Alan bazlı kurgu ürün için temel hesap:

```text
genislik_m = birim_donustur(genislik, giris_birimi, metre)
yukseklik_m = birim_donustur(yukseklik, giris_birimi, metre)
net_alan_m2 = genislik_m × yukseklik_m
faturalanabilir_alan = tanimli_alan_kurali(net_alan_m2, uretim_profili)
urun_tutari = para_yuvarla(faturalanabilir_alan × secili_malzeme_orani)
```

İnçten metreye dönüşüm `1 inç = 0,0254 metre` sabitine dayanır. Ancak alan dönüşümünde yalnızca tek boyutu dönüştürmek yeterli değildir. Önce iki kenarı aynı birime getir veya alan dönüşüm katsayısını doğru uygula. Santimetreyi metre gibi kabul etmek katlanarak büyüyen hata yaratır.

Üretim paneli, kesim payı veya fire faturalanıyorsa bu bilgi alıcıya ve teklife açık olmalıdır. Böyle bir kural yoksa kendiliğinden ekleme. Sipariş edilen bitmiş ölçü ile üretim dosyası ölçüsü farklı amaçlar taşır; fiyatın hangisine dayandığını belirt.

Ara adımları ekranda gösterilecek basamak sayısına yuvarlayıp sonra yeniden çarpmak, toplu işlerde fark biriktirir. İç hesap için yeterli kesinliği koru; para tutarını tanımlanmış noktada yuvarla. Birden çok satırda yuvarlamanın satır bazında mı toplamda mı yapıldığı açık olsun.

## 4. Numune de gerçek boyuta bağlı olabilir

Numune ürününün sabit fiyatlı olması her model için doğru değildir. Kural “ölçü ve malzemeye göre fiyat” ise numune de seçilen malzeme oranı ve fiziksel boyutuyla hesaplanmalıdır. Ürün adında “sample” geçmesi, sunucunun eski sabit tutarı kullanması için gerekçe değildir.

Numune için minimum üretim ücreti veya paketleme bedeli varsa bunları ayrıca tanımla. Alan bedeliyle gizlice birleştirme. Bir profilin pasif olması, tarihsel siparişlerdeki numune kaydını anlamsız kılmamalıdır; geçmiş kayıt kendi fiyat anlık görüntüsüne dayanır.

| Girdi veya durum | Karar |
| --- | --- |
| Boyut ve malzeme geçerli | İlgili profil üzerinden hesapla |
| Malzeme seçilmemiş | Kesin fiyat veya tahsilat üretme |
| Numune, ölçü bazlı profil | Gerçek boyutla aynı sözleşmeyi uygula |
| Negatif, sıfır veya sınırı aşan ölçü | Sınır doğrulamasında reddet |
| Teklif süresi dolmuş | Güncel teklif iste; eski tutarı sessizce değiştirme |
| Kargo bedeli kabul alt sınırının altında | Üretime kabulü sunucuda reddet |
| Geçmiş sipariş, yeni tarife | Geçmiş fiyatı anlık görüntüden göster |

## 5. Teklif ile sipariş arasında bağ kur

Teklif; fiyatlandırma sonucunun kimlikli ve süreli kaydıdır. Seçili malzemeyi, boyutları, adetleri, para birimini, ücret kalemlerini ve kural sürümünü kapsamalıdır. Kullanıcı üretime gönderirken yalnızca istemcinin gönderdiği toplamı kabul etme; teklifin doğru hesaba ve değişmemiş girdiye ait olduğunu doğrula.

Tekliften sonra malzeme veya ölçü değişirse aynı teklif geçerli sayılmaz. Teklifin bağlı olduğu veri özeti veya sürümüyle değişikliği yakala. Yetkili sunucu yeniden fiyat üretmeli; yeni toplamı kullanıcıya açıkça göstermelidir. Bakiye veya tahsilat kontrolü eski teklife göre yapılmamalıdır.

Kargo alt sınırı uygulanıyorsa kontrol yalnızca metinde veya düğme devre dışı bırakmada kalmamalıdır. Doğrudan API çağrısı, arka plan işi ve eski istemci de aynı kurala tabi olmalıdır. Kargo taban ücreti, hizmet bedeli ve üretim maliyeti ayrı kalemlerse bu ayrımı koru; birini diğerine ekleyip iki kez sayma.

## 6. Geçmiş maliyeti güncel tarifeyle yeniden yazma

Sipariş kabul edildiğinde gerekli fiyat anlık görüntüsünü kaydet: malzeme kimliği ve görünen adı, boyutlar ve birimleri, hesaplanan alan, uygulanmış oran, para birimi, ücret kalemleri, teklif referansı, kural sürümü ve kabul anı. Gerekli ayrıntıların erişimini uygun kapsamla sınırla.

Sonraki tarife değişikliği eski siparişin maliyetini sessizce değiştirmemelidir. İptal ve ikame varsa yeni deneme kendi teklifine bağlanır. Geçmiş siparişe sonradan düzeltme gerekiyorsa orijinal kayıtla ilişkilendirilmiş açık düzeltme olayı oluştur; bugünkü katalog değerini geçmişin gerçeğiymiş gibi gösterme.

Tarife migrasyonunda fiyatı birden fazla yerde sabit yazılmış halde bırakmamaya dikkat et. Liste fiyatı, hesaplayıcı, numune, teklif, kabul ve finans görünümü için aynı sentetik örnek matrisi çalıştır. Yalnızca ana ürünün etiketini kontrol etmek eksik doğrulamadır.

## 7. Hata senaryoları

**Malzeme değişti, fiyat değişmedi:** Ekran önbelleği malzeme kimliğini anahtara katmıyor. Önbellek ve teklif bağını incele; benzer isimli varyasyonları da test et.

**Numune eski sabit tutarda:** Ürün türü ayrı kısa yola gönderiliyor. Numuneyi geçerli ölçü sözleşmesine bağla; varsa minimum ücretin ayrı kaldığını doğrula.

**API düşük kargoyu kabul etti:** Alt sınır yalnızca arayüzde. Kabul ve arka plan yazma yollarına sunucu kontrolü ekle; sınırın hemen altı, kendisi ve üstünü test et.

**Katalog güncellemesi eski kârı değiştirdi:** Rapor anlık görüntü yerine güncel tarife kullanıyor. Tarihsel tutarı koru; veri eksikse kesinmiş gibi geriye hesaplama yapma.

**Birim sessizce değişti:** İstemci inç yolladı, sunucu santimetre varsaydı. Birim alanını zorunlu doğrula; dönüştürülmüş ölçüyü teklifte görünür kıl.

**Yuvarlama farkı birikti:** Her ara alan gösterim basamağına yuvarlanmış. Yuvarlama sözleşmesini belirle; satır toplamı ile nihai tahsilatı uzlaştır.

## 8. Değişmezler ve kabul kontrolleri

- Aynı geçerli girdi ve kural sürümü aynı fiyatı üretir.
- Malzeme kimliği, boyut ve adet değişimi eski teklifi geçersiz kılar.
- Bilinmeyen birim veya malzeme kesin fiyata sessizce dönüşmez.
- Doğrudan API ve arka plan işleri fiyat kabul kurallarını atlayamaz.
- Geçmiş sipariş güncel katalogdan bağımsız açıklanabilir.
- Sunucu ile arayüz aynı sentetik boyut/malzeme matrisiyle tutarlı sonuç verir.
- Teklif süresi, hesap kapsamı ve değişen girdi ayrı ayrı test edilir.
- Özel ticari rakamlar test fixture'ına veya paylaşılacak belgeye taşınmaz.

## 9. Dar görev metni

> Gerçek fiyatları kullanmadan değişken oranlı malzeme profilleri ve sentetik boyutlarla fiyat akışını incele. Liste, hesaplayıcı, numune, teklif ve üretime kabul arasında aynı sözleşmeyi koru. Birim dönüşümünü, yuvarlamayı, alt sınır kontrolünü ve geçmiş anlık görüntüyü doğrula. Canlı katalog veya ödeme kaydı değiştirme; gerçek tutarları çıktıya taşıma.
