# Finans, İade ve Mutabakat: Görünür Geçmiş, Doğru Toplam

[Ana sayfa](../README.md)

Bu belge operasyonel rapor tasarımını anlatır; resmî muhasebe standardı veya vergi değerlendirmesi değildir. Gerçek ödeme, müşteri, fiyat ve şirket verisi içermez. Kurgu terimler ve değişkenler yalnızca karar mantığını göstermek içindir.

## 1. Üç ayrı gerçeği birbirine karıştırma

Bir işin operasyonel olarak iptal edilmesi, banka veya cüzdan hareketini silmez. Tedarikçiye gerçekten ödeme yapılmış olabilir; geri ödeme henüz gerçekleşmemiş olabilir; bir ikame deneme ayrıca ücretlendirilmiş olabilir. “Sipariş sayılmasın” ile “para hiç hareket etmedi” farklı ifadelerdir.

Bu nedenle en az üç katmanı ayır:

1. **Operasyonel deneme:** Hangi ürünün hangi üretim girişiminin aktif olduğunu gösterir.
2. **Finansal olay:** Tahsilat, tedarikçi ödemesi, kargo ödemesi, iade ve düzeltme gibi gerçekleşen hareketleri tutar.
3. **Raporlama görünümü:** Belirli amaç ve dönemde hangi denemelerin toplama katıldığını hesaplar.

Raporlama görünümü değişebilir; gerçek hareket geçmişi sessizce değiştirilemez. Bir kaydı toplamdan çıkarmak için kaynak finansal olayı silmek, mutabakatı ve denetimi bozar.

## 2. Dahil etme sözleşmesini önce yaz

Örnek operasyonel kârlılık raporunda doğrulanmış iptal veya tam iade edilmiş üretim denemesi görünür kalır; ancak aktif iş toplamlarına katılmaz. Satırda `İptal edildi` etiketi ve kırmızı üstü çizili görünüm kullanılır. Renk tek başına anlam taşımamalıdır; metin ve gerekçe de bulunur.

| Durum | Aktif iş toplamı | Satır görünümü | Ek kontrol |
| --- | --- | --- | --- |
| Aktif, iade yok | Dahil | Normal | Gelir ve maliyet kaynağı belli |
| Aktif, kısmi fiyat iadesi | Dahil | İade ayrı gösterilir | Net gelir hesabı sözleşmesi uygulanır |
| Aktif, yalnızca kısmi kargo iadesi | Dahil | İade türü açık | Üretim denemesi iptal sayılmaz |
| Doğrulanmış idari iptal | Hariç | İptal etiketi, görünür geçmiş | Tam hesap ve deneme kimliğine bağlı |
| Doğrulanmış tam iade | Hariç | İptal etiketi, gerekçe | Başka denemenin iadesiyle karışmaz |
| İptal edilmiş denemenin aktif ikamesi | İkame dahil | İki ayrı satır | İlişki gösterilir, maliyetler birleşmez |
| İade kanıtı belirsiz | Otomatik karar verme | İnceleme gerekli | Ham durumu kesin iptal gibi yorumlama |

Bu sözleşme raporun başında veya açıklamasında bulunmalıdır. Aynı ekran aktif iş kârlılığı ve nakit hareketi gösteriyorsa iki toplamı farklı adlandır. “Toplam maliyet” gibi kapsamı belirsiz bir başlık kullanma.

## 3. Önerilen veri alanları

| Alan | Amaç |
| --- | --- |
| `owner_scope`, `attempt_key` | Doğru hesap ve üretim denemesini bağlamak |
| `financial_event_key` | Gerçek finansal olayı tekilleştirmek |
| `event_kind` | Tahsilat, iade, tedarikçi ödemesi veya düzeltmeyi ayırmak |
| `currency`, `amount_minor` | Para birimini ve uygun kesinlikte tutarı saklamak |
| `source_reference` | Sağlayıcıdaki erişimi kontrollü kanıta bağlanmak |
| `refund_scope` | Satır, kargo, sipariş veya deneme kapsamını belirtmek |
| `excluded_from_active_totals` | Bu rapor görünümüne katılımı belirtmek |
| `exclusion_reason` | İptal/tam iade gibi açık nedeni tutmak |
| `cost_state` | Biliniyor, eksik, dağıtılmamış veya tahmini ayrımı |
| `allocation_basis`, `allocation_version` | Paylaştırmanın dayanağını açıklamak |
| `report_policy_version` | Toplamın hangi sözleşmeyle hesaplandığını göstermek |

Boş maliyet ile sıfır maliyet aynı değildir. Sıfırın da bir kaynağı olmalıdır. Bir tutarın bilinmemesi o kaydın otomatik olarak kârlı olduğu anlamına gelmez. Tahmini değer kullanılıyorsa tahmin alanı ve gerçek değer ayrı saklanır.

## 4. Toplamlar aynı filtreyi kullanmalı

Hariç tutulan deneme; gelir, tedarikçi maliyeti, kargo maliyeti, kâr, aktif sipariş adedi ve eksik maliyet adedinden birlikte çıkarılmalıdır. Yalnızca kâr toplamında filtre uygulamak yeterli değildir. Aynı filtre ekranda, arka uç özetinde, sayfalama sayacında ve dışa aktarımda kullanılmalıdır.

Kurgu hesap mantığı şu şekilde ifade edilebilir:

```text
aktif_kume = rapor kapsamındaki ve hariç tutulmamış denemeler
aktif_adet = aktif_kume içindeki geçerli iş tanımına göre adet
eksik_maliyet_adedi = aktif_kume içinde gerekli maliyeti bilinmeyenler
hesaplanabilir_kar = tam maliyetli aktif denemelerin net gelir eksi gideri
```

Maliyeti eksik aktif kayıtları sıfır maliyet kabul ederek kâra dahil etmek yanıltıcıdır. Toplam kârın yalnızca tam verili alt kümeyi kapsadığı belirtilmeli veya toplam “eksik veri nedeniyle tamamlanmadı” durumuyla sunulmalıdır. Proje hangi yaklaşımı seçerse seçsin bunu görünür kılmalıdır.

Sayfalı tablonun yalnızca ekrandaki satırlarından genel toplam hesaplama. Sunucunun kullandığı sorgu kapsamını, tarih dilimini ve para birimini doğrula. İptal filtresi toplam sorgusunda unutulursa satırlar doğru görünse bile sonuç yanlış olur.

## 5. Dışa aktarımda boş, sıfır ve hariç farklıdır

CSV gibi düz aktarımda hariç tutulan satırı silme. Kimlik ve açıklama alanları kalmalı; hariç işareti ve nedeni bulunmalıdır. Sayısal adet ve tutar hücreleri boş bırakılır. Böylece dosyayı alan kişi satırı görür, fakat basit toplama işlemiyle eski tutarı tekrar toplama katmaz.

`0` yazmak işin gerçekleştiği ama değerinin sıfır olduğu izlenimini verebilir. `-` veya metni sayısal alana doldurmak da sonraki işlemleri bozabilir. Şema açıklamasında boş sayısal alanın hariç kayıt anlamı ve eksik maliyetin nasıl temsil edildiği belirtilir. Bu iki boşluk nedeni ayrı durum sütunlarıyla ayırt edilir.

Aktarımın satır sayısı görünür geçmişi, aktif adet ise dahil kayıtları anlatabilir. Başlıkları farklı olsun. Ekran ile aktarım için aynı sentetik veri kümesinden beklenen sonuç oluştur; filtrelerin birbirinden kopmasını böyle yakala.

## 6. Paylaşılan tedarikçi faturası tuzağı

Kurgu olarak `FATURA_A`, birden fazla üretim denemesinin toplam ödemesidir. Denemelerden biri iptal edilmiştir; faturada deneme bazlı tutar yoktur. İptal edilen satırı rapordan çıkarınca kalan tutarı aktif denemelere eşit dağıtmak, kanıtlanmamış maliyet üretir.

Önce faturanın kapsamını, iptal edilen denemeye ait gerçek tahakkuku, geri ödemeyi ve kalan işlere ait tutarı araştır. Bunlar bilinmiyorsa gerçek toplam ödeme korunur; sipariş bazlı dağılım “bilinmiyor” kalır. Rapor, nakit ödemeyi gösterirken aktif işlerin maliyet dağılımının tamamlanmadığını belirtir.

Sonradan güvenilir döküm gelirse sürümlü dağılım oluştur. Eski varsayımı geçmişe uygulanmış gerçekmiş gibi değiştirme. Yuvarlama farkının hangi satırda tutulduğunu ve dağıtılan toplamın fatura toplamıyla uzlaştığını denetle. İade ve ek ücretler aynı faturayı etkiliyorsa bunları da ayrı olay olarak değerlendir.

## 7. Değişmezler

- Cüzdan ve gerçek ödeme hareketleri rapor filtresi nedeniyle silinmez.
- Kısmi iade aktif denemeyi kendiliğinden iptal etmez.
- İptal, tam hesap ve deneme kimliğiyle sınırlıdır.
- İkame deneme ayrı maliyet ve katılım kararı taşır.
- Bütün aktif iş toplamları aynı dahil etme sözleşmesini uygular.
- Bilinmeyen dağılım kesin maliyet gibi gösterilmez.
- Aynı finansal olay tekrar işlendiğinde ikinci kez yazılmaz.

## 8. Hata senaryoları

**Satır çizildi ama toplam değişmedi:** Görsel etiket ile toplama sorgusu farklı kaynak kullanıyor. Sunucu katılım kuralını ortaklaştır; gelir, maliyet, adet ve eksik maliyet sayacını birlikte test et.

**Kısmi iade iptal sayıldı:** Yalnızca `refund_exists` alanına bakılmış. İadenin kapsamını ve doğrulanmış tamlık kararını ayır; üretim durumunu varlık kontrolünden türetme.

**Senkronizasyon iptali kaldırdı:** Kaynak işlem aktif görünüyor diye yerel idari karar ezilmiş. Yerel karar kanıtını koru; yeni kaynağı ham durum olarak kaydet.

**Ortak fatura yanlış paylaştırıldı:** İptal edilen işin maliyeti bilinmeden kalanlara dağıtılmış. Dağılımı doğrulanmamış olarak ayır; gerçek ödeme geçmişine dokunma.

**Dosya toplamı ekranı tutmuyor:** Aktarım hariç satırlarda eski sayıları taşımış. Sayısal hücreleri boş bırak; hariç nedeni ve aktif toplam kapsamını doğrula.

## 9. Kabul kontrolleri ve görev metni

- İptal satırı görünür, metinle etiketli ve aktif toplamlardan hariç.
- Kısmi iade aktif kalır; tam iade ve idari iptal ayrı kanıt taşır.
- İkame, eski denemeden bağımsız hesaplanır.
- Ekran ve dışa aktarım aynı katılım kümesini üretir.
- Ortak fatura dağılımı bilinmediğinde kâr tamamlanmış gibi gösterilmez.
- Finansal olay tekrarında ikinci cüzdan hareketi oluşmaz.

> Sentetik aktif, kısmi iadeli, tam iadeli, idari iptal ve ikame denemelerle operasyonel kârlılık görünümünü doğrula. İptal geçmişini görünür tut; bütün aktif toplamlar ile dışa aktarımda aynı katılım kuralını uygula. Gerçek cüzdan veya tedarikçi hareketini silme. Dağılımı bilinmeyen ortak faturaya sipariş maliyeti uydurma. Yalnızca yerel test verisiyle çalış.
