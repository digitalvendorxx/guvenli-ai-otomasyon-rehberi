# Baskı, Kesim ve Tedarikçi Dosyalarının Hazırlanması

[Ana dizine dön](../README.md)

Bir sipariş formunda artwork'ün görünmesi, dosyanın üretime hazır olduğu anlamına gelmez. Üretim sanat dosyası, müşteriye gösterilen önizleme, sipariş belgesi, tedarikçi formu ve taşıma etiketi farklı amaçlara hizmet eder. Bu modül bunların karışmasını önleyen sözleşmeyi tanımlar. Verilen ölçü ilişkileri genel teknik bilgidir; müşteri ölçüsü veya tedarikçi anlaşması paylaşılmaz.

## 1. Önce teslim profilini çıkar

Dosya düzenlemeden önce tedarikçinin doğrulanmış teknik gereksinimlerini bir profile dönüştür. Kesim çizgisi adı, renk türü, taşma, güvenli alan, sayfa ölçüsü, çözünürlük ve kabul edilen dosya türü evrensel değildir.

Örnek profil alanları:

```text
profil_sürümü, üretim_türü, kabul_edilen_biçimler
bitmiş_en, bitmiş_boy, ölçü_birimi
kesim_çizgisi_kuralı, iç_renk_payı, dış_taşma
çözünürlük_koşulu, renk_ve_font_kuralları
form_sayfa_sınırı, etiket_sayfa_ölçüsü
uzaktan_dosya_değiştirme_yetkisi
```

Profil doğrulanmadıysa özellikle renk yönetimi, kontur biçimi veya sayfa boyutunu tahmin ederek “üretime hazır” deme. Güvenle yapılabilen dosya envanteri ve önizleme hazırlığını ayrı raporla.

## 2. Dosya rollerini ayır

| Rol | İçeriği | Kullanım sınırı |
| --- | --- | --- |
| Orijinal artwork | Tam çözünürlüklü kaynak | Korunur; belge içindeki küçük önizlemeden türetilmez |
| Üretim artwork'ü | Doğru ölçü, taşma ve kesim düzeni | Doğrulanmış üretim gereksinimine göre hazırlanır |
| Orijinal sipariş belgesi | Bütün orijinal sayfalar | Üzerine yazılmaz; geçmişin kaynağıdır |
| Önizlemeli tam belge | Orijinalin bütün sayfaları ve ek önizleme | Tanımlama ve kontrol içindir |
| Tedarikçi formu | Gerektiğinde tek sayfalık türev | Form slotunun sözleşmesine uyar |
| Taşıma etiketi | Mevcut satın alınmış hizmetin etiketi | Yeniden biçimlendirme satın alma değildir |

Dosya adı tek başına rol kanıtı değildir. Manifestte rol, kaynak özeti, türetim ilişkisi, sayfa sayısı ve doğrulama sonucu bulunmalıdır. Üretim alanına küçük bir form önizlemesi yüklenmesini rol kontrolüyle engelle.

## 3. Bitmiş ürün ölçüsü, sayfa ölçüsü değildir

Sipariş edilen fiziksel boyut kesim sınırına uygulanmalıdır. Sayfaya boş kenar ekleyip toplam sayfa boyutunu doğru göstermek, içerideki ürünü doğru boyuta getirmez. Ölçüm, ilgili çizginin gerçek geometrik sınırından yapılmalıdır.

PDF'de noktadan fiziksel birime dönüşüm gerekir: bir inç 72 nokta, bir inç 25,4 milimetredir. Bu dönüşümler kullanılırken dosyadaki kullanıcı birimi veya ölçek dönüşümleri de hesaba katılır. Görsel düzenleyicide ekranda görülen yüzde, fiziksel üretim ölçüsünün kanıtı değildir.

En ve boyun hangi yönelimde tanımlandığını kaydet. Oranı bozarak iki hedef sayıya zorlamak yerine yanlış kaynağı, kırpma ihtiyacını veya ölçü uyuşmazlığını görünür yap. Nihai ölçüye tolerans uygulanacaksa bu da profilin açık bir parçası olmalıdır.

## 4. Kesim çizgisi ve renk payları

Kesim çizgisi düzgün, kapalı ve gereksiz düğümlerden arındırılmış olmalıdır. Piksel sınırındaki her küçük çıkıntıyı izlemek, fiziksel kesimde titreşimli veya aşırı karmaşık yol üretebilir. Basitleştirme yapılırken siluet ve sipariş edilen boyut korunur.

İç renk payı, kesim çizgisinin içinde ürünü renkli tutan güvenli bölgedir. Dış taşma, kesim toleransında beyaz kenar oluşmaması için çizginin dışına devam eden artwork'tür. Bunları aynı sayıya veya tek bir “kenar” alanına indirgeme. Gerekli değerleri profil belirlesin.

Geometri kontrolleri şunları kapsamalıdır: açık uç, kendini kesme, istenmeyen çift çizgi, küçük kopuk parçalar, iç delikler, yanlış yön ve taşma boyunca renksiz alan. Konturun kapalı olması tek başına bütün bu sorunları çözmez.

Bir dış offset üretirken sivri köşeler ve dar aralıkların nasıl işlendiğine bak. Otomatik offset'in görseli bozmadan uygun taşma ürettiğini varsayma. Her farklı kesim topolojisini üretim profilinin desteklediği sınırlar içinde değerlendir.

## 5. Sipariş belgesinde büyük ama güvenli önizleme

Orijinal belgenin bütün sayfalarını koru. Artwork önizlemesini ilk sayfanın alt sağındaki uygun boş bölgeye yerleştirmek bir yerleşim tercihidir; gerçek sayfada boşluk yoksa sipariş metninin üstüne basmak için izin değildir.

Önce sayfa ölçülerini, metin kutularını, toplamları, dipnotları ve mevcut görselleri belirle. Sonra önizlemeyi okunabilir büyüklükte, ilgili alanlarla çakışmadan yerleştir. Altbilgiye fazla yaklaşma; sayfa kesimi veya görüntüleyici farkı yüzünden örtülme oluşabilir.

Önizleme yalnızca artwork'ü tanıtmalıdır. Üretim için yeterli çözünürlükte olduğu varsayılmaz. Müşterinin onayladığına dair işaret, e-posta veya kayıt ancak gerçekten doğrulandıysa belgeye eklenir. Bir dosyanın hazırlanması müşteri onayı değildir.

## 6. Tek sayfalık tedarikçi formu

Tedarikçi form slotu tek sayfa istiyorsa, çok sayfalı orijinal belgeyi o alana yükleme. Tam ilk sayfayı temel alan tek sayfalık türevi üret; ilk sayfadaki gerekli bilgiyi sırf önizlemeyi büyütmek için kesme.

Üç ayrı çıktı korunabilir: orijinal çok sayfalı belge, önizleme eklenmiş tam belge ve tek sayfalık tedarikçi formu. Bunlar birbirinin yerine geçmez. İkinci sayfada üretim açısından zorunlu bilgi varsa tek sayfalık formun yeterli olduğunu varsayma; ek bilgi için tedarikçinin kabul ettiği yöntemi belirle.

Kişisel veri içeren formun kimle ve hangi amaçla paylaşılacağını sınırla. Genel bir rehbere veya herkese açık örnek paketine gerçek form eklenmez.

## 7. Etiketi düzenlerken hizmeti koru

Mevcut satın alınmış etikette alıcı, adres, hizmet ve takip bilgisi korunmalıdır. Boş sayfa alanını kaldırmak ile barkodu kırpmak farklı işlemdir. Etiketi uygun yönelimde ve profilin tanımladığı sayfa ölçüsünde hazırla; orantısız esnetme yapma.

Barkod çevresindeki sessiz alanları ve okunabilir insan metnini koru. Orijinal ve türevdeki barkodu yerel olarak çözüp aynı veriyle eşleştiğini kontrol etmek yararlı bir kanıttır; çözülen kişisel veya takip bilgisini genel günlüğe dökme. Görsel olarak iyi görünmesi tek başına makine okunurluğunu kanıtlamaz.

Yeni etiket satın almak, taşıyıcı veya hizmet değiştirmek bu düzenlemenin kapsamına girmez. Mevcut etiket iptal edilmişse dosyayı düzeltmek onu yeniden geçerli kılmaz.

## 8. Hata ve kurtarma tablosu

| Senaryo | Güvenli tepki |
| --- | --- |
| Sayfa doğru, kesim sınırı küçük | Geometriyi bitmiş ürün boyutuna göre düzelt; taşmayı yeniden kontrol et |
| Kontur kapalı ama kendini kesiyor | Topolojiyi düzelt; yalnızca kapanmış olmasına güvenme |
| Önizleme toplam alanını örtüyor | Uygun boş bölgeyi yeniden hesapla veya yerleşim engelini bildir |
| Form slotu tek sayfa istiyor | Ayrı tek sayfa türevi kullan; orijinal sayfaları silme |
| Barkod yeni çıktıda okunmuyor | Çıktıyı reddet; kayıpsız kaynak ve doğru ölçekle yeniden hazırla |
| Uzak yükleme cevabı kayboldu | Aynı siparişte mevcut dosyayı uzlaştır; yeni sipariş açma |
| Tedarikçi dosyayı yeniden işledi | ETag'i içerik özeti varsayma; indirilen veya görüntülenen son içeriği doğrula |

## 9. Render ve yükleme kanıtı

Hazırlanan belgenin her sayfasını görüntüle. Sayfa sayısı, metinlerin korunması, yönelim, önizleme konumu, fiziksel boyut ve barkod okunurluğu ayrı kontrollerdir. Vektör yolu gereken üretimde yalnızca raster render'a bakarak kesim çizgisinin doğru katman veya türde olduğunu söyleme; dosyanın yapısal kontrolünü de yap.

Uzak dosya değişimi ayrıca yetkilendirilmişse doğru hesap ve mevcut sipariş üzerinde çalış. Yerel manifesti uzak slot rolüyle eşleştir. Başarılı HTTP cevabı son ürünün doğruluğunu garanti etmez; dosyanın doğru yerde, doğru sürümde ve beklenen içerikle bulunduğunu kontrol et. Yükleme doğrulanmadıysa sonucu “yerel hazırlık tamam” diye sınırla.

## 10. Kabul kontrolleri ve görev metni

- [ ] Tedarikçi profilindeki ölçü ve biçimler doğrulandı.
- [ ] Bitmiş boyut sayfadan değil, kesim geometrisinden ölçüldü.
- [ ] İç renk payı ve dış taşma ayrı kontrol edildi.
- [ ] Tam çözünürlüklü üretim artwork'ü ayrı tutuldu.
- [ ] Orijinal sayfaların tamamı ve metinleri korundu.
- [ ] Önizleme, sipariş bilgisi ve altbilgiyle çakışmıyor.
- [ ] Tek sayfalık form gerekiyorsa ayrı türev hazırlandı.
- [ ] Etiket hizmeti değişmedi; barkod ve sayfa ölçüsü doğrulandı.
- [ ] Yerel hazırlık ile mevcut siparişte doğrulanmış yükleme ayrıldı.

“Yalnızca sentetik bir belge manifesti üzerinden üretim teslim kontrolü tasarla. Üretim artwork'ünü, tam sipariş belgesini, tek sayfalık formu ve etiketi ayrı rollerle izle. Sayfa boyutu doğru olsa bile kesim sınırı yanlışsa reddet. Önizleme toplamları örtemesin; orijinal sayfalar kaybolmasın. Uzak yükleme veya etiket satın alma yapma. Eksik profil bilgisini üretime hazır kabul etme.”
