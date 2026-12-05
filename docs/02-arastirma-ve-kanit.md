# 02 — Kanıta dayalı araştırma, teşhis ve kaynak kullanımı

[Ana dizin](../README.md)

Bir arama sonucunda sembolün bulunması, kodun o yolu çalıştırdığını göstermez. Günlükte hata görülmemesi de o hatanın hiç yaşanmadığını kanıtlamaz. Bu modül, gözlemden sonuca geçerken atlanmaması gereken basamakları tanımlar.

## 1. İddiayı test edilebilir hale getir

“Sistem tıkanıyor” bir belirtidir. Şunlar farklı hipotezlerdir: veri tabanı kilidi, dış API gecikmesi, işçi sürecinin ölmesi, süresi bitmeyen sahiplenme, oran sınırı, yanlış ortam veya yanıtı kaybolmuş başarılı işlem.

Her hipoteze beklenen kanıt yaz. Veri tabanı kilidi iddiasında kilit/bekleme bilgisi ve kalıcı hata kodları aranır. İşçi gecikmesinde kuyruk yaşı, sahiplenme süresi ve heartbeat incelenir. Dış serviste istek referansı, sağlayıcı durumu ve timeout aşaması önemlidir. Bunları tek bir “backend sorunu” başlığıyla birleştirip rastgele ayar değiştirme.

## 2. Kanıt kaydının alanları

Bir teşhis notunda `iddia`, `kaynak_turu`, `ortam`, `surum`, `gozlem_zamani`, `kapsam`, `gozlem`, `yorum`, `sinir` ve `sonraki_dogrulama` bulunabilir. Ham kişisel veriyi veya erişim anahtarını kayda ekleme.

Gözlem ve yorum ayrı yazılmalıdır. “Belirli zaman aralığındaki örnekte kilit hatası görülmedi” gözlemdir. “Kilit sorunu yok” daha güçlü, ayrıca kanıt isteyen bir sonuçtur.

| Kanıt | Desteklediği sonuç | Tek başına desteklemediği sonuç |
|---|---|---|
| Metin aramasında fonksiyon bulundu | Bir tanım veya kullanım mevcut | Etkilenen istekte bu yol çalışıyor |
| Sağlık adresi başarılı | O kontrol o anda cevap verdi | Sipariş veya üretim akışı sağlıklı |
| Yerel test geçti | Test edilen kurulumda beklenti sağlandı | Canlı aynı sürümü kullanıyor |
| Eski görev özeti | Daha önce gözlenen durum ve kararlar | Bugünün veri ve dağıtım durumu |
| Eğitim ekranında tamamlandı işareti | Sistem ilerleme işareti gösteriyor | İçerik izlendi, anlaşıldı ve uygulanabilir |

## 3. Kod davranışını nasıl doğrularsın?

Önce ilgili dosya ve sembolleri hızlı aramayla bul. Sonra uygulamayı, çağıranları, veriyi dönüştüren katmanları ve sonucu kullanan ekran veya servisi oku. Özellikle doğrulamanın yalnızca istemcide mi, sunucuda da mı olduğunu kontrol et.

Eksik sembol aramasıyla “bu özellik yok” demeden önce farklı adlandırmaları, route haritasını, ortak yardımcıları ve oluşturulan kodu değerlendirmek gerekir. Arama kapsamı dışarıda bırakılmışsa bunu sonuçta belirt.

Kodun ne yapması gerektiğiyle ne yaptığı farklı olabilir. Mümkünse sentetik girdiyle ilgili akışı çalıştır; kalıcı sonuç, cevap ve günlük birbiriyle uyuşsun. Testin içindeki beklenti üretim davranışının yerine geçmez; testin çalıştığı katmanı bil.

## 4. Ortam ve sürüm değişimini hesaba kat

Bir inceleme sırasında servis yeniden dağıtılmışsa ilk günlükler eski sürece, sonraki sorgular yeni veri tabanına ait olabilir. Sürümü değişen hedefte kritik sorguları yeniden çalıştır. Sonuca farklı sürümlerde toplanmış kanıtları tek anlık fotoğrafmış gibi koyma.

Yerel dosyanın varlığı canlı volume'un varlığını kanıtlamaz. Büyük veri tabanı veya WAL dosyası da tek başına kilit kanıtı değildir. Boyut bir kapasite araştırması başlatabilir; kilit teşhisinin yerine geçmez.

## 5. Belge, eğitim ve güncel dış bilgi

Kullanıcının belirlediği bir eğitim veya yöntem kaynak önceliğine sahip olabilir. İçerik erişilebilir değilse onu öğrendiğini söyleme. Video varsa erişilebilir kayıt, altyazı veya transkript gerekir. Yalnızca ders başlığından ayrıntılı öğretim çıkarma.

Eğitimden çıkarılan bir yöntemle güncel platform sözleşmesi farklı türde bilgidir. Bir eğitim çalışma yaklaşımını belirleyebilir; platformun bugün kabul ettiği API alanları ve zorunlu limitler güncel resmî kaynaktan kontrol edilmelidir. Erişilemeyen kaynak yerine sessizce genel internet bilgisini “dersin anlattığı” diye sunma.

Bir kaynak çelişkisinde hangi hükmün daha güncel ve hangi kapsamda olduğunu yaz. Tarihsel tercihi güncel uygulama kanıtı, pazarlama iddiasını teknik sözleşme gibi kullanma.

## 6. Hipotezden düzeltmeye

Teşhis talebiyle düzeltme talebini ayır; düzeltme de istenmişse yalnızca raporda durma. Kanıtlanan davranış için en küçük değişikliği uygula ve aynı gözlemi yeniden doğrula. Onarılmamış hipotezleri “çözüldü” listesinden çıkar.

Başarısız denemede hangi varsayımın yanlış çıktığını kaydet. Aynı komutu farklı sonuç bekleyerek yinelemek yerine hedefi, kanıtı veya yaklaşımı değiştir. Sırf bir komut başarısız oldu diye izinleri genişletme veya güvenlik kontrolünü kapatma.

## 7. Kabul senaryoları

- Canlı süreç değiştiğinde eski süreçteki gözlemler ayrı etiketlenir.
- Sağlık kontrolü başarılıyken iş akışı hatası varsa sorun kapanmaz.
- Kilit kodu olmayan işçi hataları otomatik kilit teşhisine dönüşmez.
- Eğitim içeriği okunamadığında “öğrenildi” iddiası üretilmez.
- Yerel düzeltme doğrulandıysa fakat yayın yapılmadıysa rapor bunu söyler.
- Arama kapsamı sınırlıysa yokluk iddiası bu sınırı taşır.

## Dar görev metni

> Belirtiyi ayrı hipotezlere böl. Her hipotez için mevcut kanıtı, eksik kanıtı ve onu çürütebilecek kontrolü yaz. Ortam ve sürümü sabitle. İlgili davranışı uygulama ve tüketicileriyle doğrula. Düzeltme yetkisi içindeyse kanıtlanan sorunu çöz; teşhisi tamamlanmış ama uygulanmamış işi düzeltilmiş gibi raporlama.
