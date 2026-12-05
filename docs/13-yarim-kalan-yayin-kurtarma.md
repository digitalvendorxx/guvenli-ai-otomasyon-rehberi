# Yarım Kalan Yayını Kayıp ve Çift İşlem Üretmeden Kurtarma

[Ana dizine dön](../README.md)

Yeni dış kayıt oluşturmadan önce [duplicate ilan kapısı](23-duplicate-ilan-onleme.md) uygulanır. Mevcut taslak/ilan geçmişi ve belirsiz create sonucu sıradan retry ile atlanamaz.

Bir ürünün kaynak görseli hazır, mockup’ları kaydedilmiş ve dış platformda taslağı oluşmuş olabilir; yalnızca sonraki yükleme adımı kesilmiş olabilir. Böyle bir durumda bütün üretim zincirini baştan başlatmak, yeni ücret ve mükerrer ilan üretir. Kurtarma akışı hangi kısmın gerçekten tamamlandığını kanıtlayarak devam etmelidir. Bu bölüm bir tasarım sözleşmesidir; herhangi bir gerçek hesabın veya yayının mevcut durumunu bildirmez.

## 1. Birbirinden ayrı üç kimlik

En az üç seviyeyi ayır: iç ürün kimliği, üretim işinin kimliği ve dış platformdaki ilan kimliği. Bunlar aynı şey değildir. Yeniden deneme sırasında iş kaydı değişebilir; ürün ve dış ilan aynı kalabilir. Yeni ilan oluşturmadan aynı ilanı tamamlama mümkünse önce bu yol değerlendirilir.

Her kimlik hesap ve mağaza bağlamıyla tutulmalıdır. Dış ilan numarasının tek başına bilinmesi, o ilan üzerinde işlem yetkisi vermez. Aynı kaynak dosyanın başka bir üründe kullanılmış olması da sahiplik kanıtı değildir. Kurtarma isteği iç ürün, sahip hesap, bağlı mağaza ve mevcut yayın geçmişini birlikte doğrulamalıdır.

Günlük kota veya kabul hakkı bulunan sistemlerde sıradan yükleme tekrarının yeni ürün kabulü sayılıp sayılmayacağı açık olmalıdır. Var olan ürünün eksik yüklemesini tamamlamak, yeni ürün üretimi gibi hak tüketmemelidir; gerçek yeni ürün de eski kimliğe saklanarak sınırı aşmamalıdır.

## 2. Durum yerine olay geçmişini de koru

Tek bir `son_hata` alanı ilk başarısızlığın nedenini kaybettirebilir. Yayın olayları eklemeli bir geçmişte tutulmalıdır. Kullanıcıya kısa son durum gösterilirken operasyon tarafı ilk hatayı, sonraki denemeleri ve her denemenin sonucunu izleyebilmelidir.

Önerilen olay alanları:

- Ürün ve hesap kapsamı.
- Yayın denemesi kimliği ve önceki denemeyle ilişkisi.
- İşlem türü: taslak oluşturma, görsel yükleme, metadata yazma veya doğrulama.
- Hedef mağaza ve varsa dış ilan referansı.
- İstek tekillik anahtarı, sahiplenme sürümü ve deneme zamanı.
- İstek öncesi durum, doğrulanmış sonuç veya belirsizlik sınıfı.
- Kaynak dosya sürümleri ve tamamlanmış yükleme makbuzları.
- İlk hata ile sonraki hataların ayrı kayıtları.

Ham erişim tokenı, alıcı bilgisi veya bütün API gövdesi bu günlükte tutulmaz. İşlem kanıtı için gereken en az veri yeterlidir.

## 3. Kurtarma karar tablosu

| Gözlenen durum | Güvenli yol | Yapılmayacak işlem |
|---|---|---|
| Taslak var, bazı görseller eksik | Kaydedilmiş çıktılarla aynı taslağı tamamla | Yeni kaynak üretmek veya yeni ilan açmak |
| Taslak var, dış cevap kaybolmuş | İlanı ve yükleme durumunu uzlaştır | Cevap gelmedi diye otomatik ikinci oluşturma |
| Kaydedilmiş taslak erişilemiyor | Erişim, mağaza ve gerçekten yokluk kontrolü | Her erişim hatasını silinmiş taslak saymak |
| Taslak doğrulanmış biçimde yok | İlgili ürün için açık yeniden oluşturma işlemi | Sıradan tekrar düğmesinin sessizce yeni ilan açması |
| Kaynak dosya bütünlüğü doğrulanamıyor | Kaydı koru ve incelemeye ayır | Başka dosyayı aynı onaylı çıktı gibi kullanmak |
| Geçmişte bilinçli kapatılmış mükerrer kayıt | Kapatma kararını koru | Arızalı sanıp yeniden etkinleştirmek |

Bir HTTP hata kodu bağlamdan koparılamaz. Yetkisi olmayan oturum bazı servislerde kaydı yokmuş gibi görebilir. Bağlı mağaza doğrulanmadan “silindi” sonucuna varma. İlanın kullanıcı tarafından bilinçli kaldırılmış olması da yeniden oluşturma yetkisi değildir.

## 4. Yalnızca yükleme tekrarının sözleşmesi

Bu yol yeni görsel üretmez. Kaydedilmiş kaynak, mockup, metadata ve ilgili kalite makbuzlarını kullanır. Görsel üretim sağlayıcısının bakiyesini eksik görsel yükleme işinin önkoşulu yapma. Bununla birlikte dış platform erişimi, varsa yükleme maliyeti ve yayın yetkisi kendi kurallarına tabidir; “yeniden görsel üretilmiyor” bütün işlemin ücretsiz olduğu anlamına gelmez.

Dosya adını görmek yeterli değildir. Beklenen dosya kimliği, sürümü, özeti ve sahipliği kontrol edilir. Eksik veya bozulmuş dosya varsa yükleme tamamlandı gösterilmez. Dosyaların hangilerinin dış sistemde mevcut olduğu makbuz veya doğrulanmış dış durumla karşılaştırılır. Yalnızca eksik adımlar çalıştırılır.

Metadata’nın da sürümü olmalıdır. Kullanıcı sonradan açıklamayı değiştirmişse eski açıklamayı sırf kurtarma paketinde bulunduğu için geri yazma. Kaydedilmiş snapshot ile hedefin güncel durumu arasında hangi alanın kaynak kabul edileceği belirlenir; çelişki sessizce ezilmez.

## 5. Kaybolmuş taslağı yeniden oluşturma

Yeniden oluşturma, olağan yeniden denemeden ayrı bir eylemdir. İstek tam olarak ilgili ürün ve eski dış ilan kimliğine bağlı olmalıdır. Kullanıcıya “eski kayıt doğrulanmış biçimde bulunamadı, yerine bir yeni taslak oluşturulacak” sonucu gösterilir.

İşlem anında yeniden kontrol yapılır. Önceki ekranda yok görünen taslak sonradan geri gelmiş olabilir. Bağlı mağaza da değişmiş olabilir. Onay ile işlem arasındaki bu fark, tek kullanımlık eylem sürümü veya benzer bir mekanizmayla ele alınmalıdır.

Başarılı yeniden oluşturma yeni ilan kimliğini eski kimliğe bağlar; eski olayları silmez. Aynı onayın tekrar gönderilmesi ikinci bir ikame ilan üretmez. Yeni taslakta da kesinti olursa yeni dış kimlik üzerinden uzlaştırılır; üçüncü taslağa sıçranmaz.

## 6. Eşzamanlı sahiplenme ve belirsiz sonuç

İki çalışan veya iki kullanıcı sekmesi aynı kurtarmayı başlatabilir. Hesap, ürün ve eylem sürümü üzerinde atomik sahiplenme gerekir. Süreli iş sahipliği kullanılıyorsa eski çalışanın geç gelen sonucunun yeni çalışanın kararını ezmesini engelleyen sürüm kontrolü de gerekir.

Dış oluşturma isteği gönderilip cevap alınamazsa sonucun belirsiz olduğu kaydedilir. Sağlayıcının idempotency desteği varsa aynı mantıksal işlem için aynı anahtar kullanılır. Yoksa erişilebilen dış referanslar ve kontrollü arama ile uzlaştırma yapılır. Bu mekanizma olmadan sınırsız otomatik tekrar güvenli değildir.

## 7. Hata ve kurtarma senaryoları

1. **Son görsel yüklenirken ağ kesildi:** Önce yükleme makbuzları ve dış görsel listesi karşılaştırılır. Kaynak üretimine geri dönülmez.
2. **İlan var ama erişim yetkisi yenilenmeli:** Erişim onarılır. “Kayıp taslak” akışı başlatılmaz.
3. **Kullanıcı iki kez yeniden oluştur dedi:** Aynı eylem anahtarı mevcut sonucu döndürür; ikinci ilan oluşmaz.
4. **Eski işçi sonradan başarı döndürdü:** Sahiplenme sürümü kontrol edilir; yeni denemenin durumu körlemesine ezilmez.
5. **Taslak elle silinmiş:** Açık yeniden oluşturma yetkisi olmadan yeni taslak açılmaz. Silme nedeni tahmin edilmez.
6. **Üretim sağlayıcısında bakiye yok:** Mevcut doğrulanmış dosyaların yüklemesi gereksiz yere engellenmez; yeni üretim gerekiyorsa ayrı neden ve yetki değerlendirilir.
7. **Eski dosya bulunamadı:** Başka hesabın benzer dosyasıyla boşluk kapatılmaz. Eksik varlık ve etkisi bildirilir.

## 8. Kabul kontrolleri

- [ ] İlk hata ve bütün yayın denemeleri korunuyor.
- [ ] Aynı taslağa devam etmek varsayılan kurtarma yolu.
- [ ] Kısmi yükleme tekrarı üretim sağlayıcısını çağırmıyor.
- [ ] Dosyaların sahipliği, özeti ve sürümü kontrol ediliyor.
- [ ] Erişim sorunu ile doğrulanmış yokluk ayrılıyor.
- [ ] Yeniden oluşturma tam ürün ve eski ilanla bağlı açık bir eylem.
- [ ] İşlem anında mağaza ve yokluk yeniden doğrulanıyor.
- [ ] Çift tıklama ve eşzamanlı çalışan testleri var.
- [ ] Dış sonucu belirsiz istek otomatik mükerrer oluşturmuyor.
- [ ] Son mesaj “kuyruğa alındı”, “tamamlandı” ve “doğrulanamadı” durumlarını ayırıyor.

## Dar görev metni

> Sentetik bir ürünün iki görseli yüklenmiş, son yükleme kesilmiş olsun. Aynı taslakta yalnızca eksik adımı sürdüren kurtarma tasarla. Kaynak, mockup ve metinleri yeniden üretme. Taslak gerçekten kayıpsa sıradan tekrar yerine ayrı, ürün ve eski ilan kimliğine bağlı yeniden oluşturma eylemi kullan. Eşzamanlı tıklama, kaybolan dış cevap ve geç gelen işçi sonucu için kabul testlerini tanımla. Gerçek hesaba bağlanma.
