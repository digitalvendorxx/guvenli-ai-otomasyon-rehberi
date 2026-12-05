# 12 — Sağlayıcı hataları, belirsiz sonuçlar ve ücretli tekrarlar

[Ana dizin](../README.md)

Görsel üretimi, görsel incelemesi, içerik analizi ve dış yükleme aynı maliyet olayı değildir. Bu modül bunları ayrı aşamalar olarak ele alır. “İş başarısız” etiketi, hangi ücretin doğduğunu veya hangi aşamanın tekrarlanabileceğini söylemeye yetmez.

## 1. Sağlayıcıyı işin başında sabitle

Bir üretim partisi için sağlayıcı profili, model/işlem sınıfı, veri kapsamı ve bütçe belirlenir. Parti içindeki sıradan hata başka sağlayıcıya sessizce geçme izni değildir. Sağlayıcı değişimi yeni veri aktarımı, farklı fiyat ve farklı kalite anlamına gelebilir.

Bu sabitleme sadece istem metninde kalmamalıdır. İşin kalıcı kaydında sağlayıcı profili ve işlem politikası yer alır. Kullanıcı kendi anahtarını kullanıyorsa anahtarın kendisi yerine erişimi kontrollü bir secret referansı saklanır.

Bir yüklemeyi tamamlamak için daha önce onaylanmış görseli tekrar üretmek gerekmez. İşin sağlayıcısı sabit olsa bile o aşamada sağlayıcı çağrısı hiç gerekmeyebilir.

## 2. Üç sonuç sınıfı

| Sınıf | Örnek kanıt | Sonraki işlem |
|---|---|---|
| Kesin kabul/başarı | Kalıcı sağlayıcı referansı ve doğrulanmış çıktı | Sonucu kaydet, eksik sonraki adıma geç |
| Kesin ret | Sağlayıcının belgeli, tipli ve isteğin kabul edilmediğini belirten yanıtı | İlgili hatayı bildir; koşullar düzeldiyse kontrollü devam |
| Belirsiz sonuç | Timeout, bağlantı kopması, kesilmiş/bozuk cevap, bilinmeyen serbest metin | Ücret ve etkiyi uzlaştır; otomatik yeni ücretli istek başlatma |

Bir hata metninde “credit” kelimesinin geçmesi kesin ücretsiz ret kanıtı değildir. Sağlayıcının gerçek sözleşmesi, cevap tipi ve çağrının hangi aşamada reddedildiği gerekir. Faturalama varsayımı yalnızca HTTP durum koduna bağlanmamalıdır.

## 3. İstek bütçesi ile finansal bütçeyi ayır

Maliyet korumasında en az dört sayaç düşün:

- Mantıksal işin toplam ücret üst sınırı.
- Belirli aşamanın azami ücretli istek sayısı.
- İşin bütün ömründeki kurtarma istek sayısı.
- Hesap ve zaman aralığı başına ortak kullanım sınırı.

Her ücretli istekten önce dayanıklı bir istek yuvası ayır. Aksi halde eşzamanlı işçiler aynı “son bir deneme” hakkını kullanabilir. Bir ret hiç ücret doğurmasa bile bir kurtarma yuvasını tüketebilir; bu, maliyet muhasebesinden farklı bir koruma politikasıdır. Hangi sayacın ne zaman arttığını sözleşmede yaz.

Retry düğmesi, iş arşivleme, politika sürümü değişimi veya yeni worker claim'i ömür boyu sınırı sıfırlamamalıdır. Yeni politika yeni bir değerlendirme gerektiriyorsa bunun ayrı ve açık yetkisi olmalıdır.

## 4. Üretim ve kalite incelemesi farklı etkilerdir

Kaynak görsel üretildi, kalite analizi sırasında yetki hatası çıktıysa görselin üretilmediğini varsayma. Kaynağı ve üretim kanıtını koru; tekrar üretmek yerine inceleme engelini çöz.

Onay makbuzu; hesap, kaynak varlık, tam dosya özeti ve politika sürümüne bağlı olmalıdır. Aynı onaylı dosya yeniden yüklenecekse yeniden ücretli kalite incelemesi istenmez. Baytlar değiştiyse aynı dosya adına güvenilmez.

Eski kaynağın hiç makbuzu yoksa doğrulanmış dosya üzerinde sınırlı bir inceleme yolu tanımlanabilir. Fakat kaybolan bir inceleme sonucunu “onay yok, tekrar ücret ödeyelim” diye otomatik döngüye dönüştürme. Kaynak ve rezervasyonlar korunarak durum belirsiz kalır.

## 5. Katı çıktı şeması ve çekimserlik

Modelden beklenen alanlar, enum değerleri ve eksiksizlik şartı; istem, sağlayıcı isteği ve parser arasında aynı sözleşmeyi kullanmalıdır. Parser serbest bir cevabı kendi tahminiyle geçerli analize çevirmemelidir.

Belgelenmiş eksiksiz bir “yeterli kanıt yok” cevabı geçerli çekimserlik olabilir. Eksik alan, bozuk JSON, kesilmiş cevap, içerik reddi veya yanlış enum ise aynı şey değildir. Bunlar bilinmeyen sonuç sınıfıdır. İkisini birleştirmek, bozuk cevabı yeni referans veya ücretli üretim yetkisine dönüştürür.

Örnek politika: tüm gerekli alanlar mevcut; karar alanı izinli çekimserlik değeri; açıklayıcı diziler boş; kullanılmayan özellikler `null`. Ancak bu şekil sağlayıcının ve uygulamanın tasarlanan şemasına göre tanımlanmalıdır; bu doküman evrensel bir API formatı vermez.

## 6. Hangi aşama kurtarılır?

| Gözlem | Korunacak şey | Yanlış kurtarma |
|---|---|---|
| Referans kesin uygunsuz | İş sırası, kabul, geçmiş referanslar | Bütün partiyi sıfırlamak |
| Kaynak kesin kalite reddi aldı, dış yayın yok | Eski kaynak, reddin bağı, kullanılan bütçe | Eski hash rezervasyonunu silmek |
| İnceleme sonucu kayıp | Kaynak ve isteğin belirsiz kaydı | Yeni ücretli incelemeyi otomatik başlatmak |
| Yalnızca yükleme eksik | Kaynak, mockuplar, metadata | Üretim kotası veya sağlayıcı bakiyesi istemek |
| Sağlayıcı erişimi düzeltildi | Aynı hesap/iş bağlamı | Başka hesabın bekleyen claim'ini açmak |
| Kurtarma limiti doldu | Bütün eski kanıtlar | Yeni job kimliğiyle limiti aşmak |

## 7. İşletilebilir hata mesajı

Kullanıcı; hangi adımın durduğunu, mevcut dosyaların korunup korunmadığını ve hangi eylemin gerektiğini görmelidir. İç ham cevap, anahtar veya sistem yolu gösterilmez.

“Sağlayıcı erişimi doğrulanamadı; kayıtlı görseller korunuyor. Erişim ayarını düzelttikten sonra aynı işi sürdürebilirsin” işe yarayan bir geri bildirimdir. “Bir hata oluştu, tekrar dene” her hata türünü aynı riskli eyleme yönlendirir.

## Kabul kontrolleri

- [ ] Her aşamanın ücret ve tekrar politikası ayrı.
- [ ] Bütçe çağrıdan önce atomik ayrılıyor.
- [ ] Tipli kesin ret ile belirsiz sonuç ayrılıyor.
- [ ] Sağlayıcı kendiliğinden değişmiyor.
- [ ] Geçerli onay aynı dosyada tekrar ücretli inceleme doğurmuyor.
- [ ] Yükleme kurtarması üretim başlatmıyor.
- [ ] Politika/claim değişimi ömür boyu sınırı sıfırlamıyor.

## Dar görev metni

> Sağlayıcı çağrılarını üretim, analiz ve yükleme aşamalarına ayır. Her sonuç için kesin başarı, kesin ret veya belirsiz sınıfını kanıta göre belirle. Ücretli yuvaları kalıcı ve atomik ayır. Dosya onayını tam içerik ve politika sürümüne bağla. Eski çıktıları koruyarak yalnızca gerekli aşamayı kurtar; timeout veya bozuk cevap üzerine otomatik ücretli tekrar ekleme.
