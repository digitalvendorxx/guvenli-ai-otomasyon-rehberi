# 19 — Kritik davranışlar için kabul senaryosu kataloğu

[Ana dizin](../README.md)

Bu dosya çalıştırılmış test raporu değildir. Bir araca uyarlanacak davranış sözleşmeleri verir. Kullanılan test çatısı, fixture ve doğrulama komutu projenin gerçek yapısından seçilmelidir. Amaç uygulamanın iç satırlarını tekrar etmek yerine yanlış para, yanlış kayıt ve yanlış yayın gibi gerçek hataları yakalamaktır.

## 1. Her senaryonun sözleşmesi

Şu alanları tanımla: önkoşul, tetik, gözlenebilir çıktı, dış yan etki sayısı, korunacak kalıcı veri, izinli sonraki eylem. Bir düğmenin görünmesi tek başına başarı değildir; işlem sonrası veri ve etki tutarlı olmalıdır.

Test verisi sentetik olmalıdır. Gerçek müşteri kaydını fixture'a kopyalayıp yalnızca adını değiştirme. Dış etkileri kontrollü adapter veya mock ile say; ücretli gerçek testi ancak yetkili kapsamda yap. Mock'un sağladığı garantiyi gerçek sağlayıcıya aitmiş gibi raporlama.

## 2. İş, hesap ve idempotency

| Senaryo | Beklenen davranış |
|---|---|
| Aynı olay art arda ve eşzamanlı gelir | Tek mantıksal iş, tek izinli dış etki |
| Farklı hesaplar aynı kaynak adını kullanır | Kayıtlar ve önbellekler karışmaz |
| İşçi lease'i dolduktan sonra geç sonuç döner | Eski claim sürümündeki yazma reddedilir |
| Sağlayıcı kabul eder, uygulama cevabı kaybedilir | Yeni işlem açılmaz; uzlaştırma gerekir |
| Başarı kaydedilir, kuyruk onayı kaybolur | Aynı kalıcı sonuç döner |
| İptal edilmiş iş kaynak sync'inde yeniden görünür | İptal kendi kapsamı içinde korunur |

Bu testlerde yalnızca son durum değil, dış çağrı sayısı ve eski olay kaydının korunduğu da doğrulanmalıdır. Eşzamanlılık testi iki çağrıyı sırayla çalıştırarak taklit edilmemelidir; gerçek yarış noktası kontrollü olarak oluşturulmalıdır.

## 3. Görsel üretim ve kalite

| Senaryo | Beklenen davranış |
|---|---|
| Aynı kaynak onaylı makbuzla tekrar kullanılır | Aynı baytlar ve politika geçerliyse yeni ücretli inceleme yok |
| Dosya adı aynı, dosya içeriği değişmiş | Eski onay geçerli sayılmaz |
| Geçerli inceleme cevabı çekimserlik bildirir | Üretim için uydurma analiz kullanılmaz |
| İnceleme cevabı bozuk veya kesiktir | Çekimserlik gibi yorumlanmaz; belirsiz kalır |
| Mockup sahnesinde motif düzeni değişmiştir | Kaynak sadakati reddi; değiştirilmiş görsel teslim edilmez |
| Aynı aday farklı işte yakın tekrar çıkar | Tekillik politikası uygulanır; eski rezervasyonlar silinmez |
| Kurtarma ömür boyu sınırına gelmiştir | Yeni claim/politika/sıradan retry sınırı açmaz |

Görsel karşılaştırmada kabul eşiği, fiziksel ölçek ve perspektif toleransı ürünün gerçek ihtiyacına göre tanımlanmalıdır. Sabit bir benzerlik puanı her sahne için kusursuz karar vermez. Belirsiz değerlendirme için ayrı durum gerekir.

## 4. Yarım yükleme ve kayıp taslak

| Senaryo | Beklenen davranış |
|---|---|
| Görsellerin bir kısmı yüklü | Eksik parçalar tamamlanır, kaynak yeniden üretilmez |
| Sağlayıcı bakiyesi yok ama onaylı dosyalar hazır | Yalnızca yükleme kurtarması üretim bakiyesi istemez |
| Kaydedilmiş taslak dış sistemde bulunamıyor | Sıradan retry yeni taslak yaratmaz |
| İkame için açık eylem geldi | Doğru sahip/mağaza ve yokluk yeniden doğrulanır; tek ikame sahiplenilir |
| İkame oluşturma cevabı kayboldu | İkinci ikame açılmadan uzlaştırılır |

## 5. Finans ve fiyatlandırma

| Senaryo | Beklenen davranış |
|---|---|
| Tam iptal veya tam iade edilmiş deneme | Görünür audit satırı; tanımlı operasyon toplamlarından hariç |
| Aktif siparişte yalnızca kısmi iade | Tam iptal sayılmaz; ilgili tutar etkisi ayrı uygulanır |
| Hariç satır dışa aktarılır | Hariç işareti görünür; sözleşmedeki sayısal hücreler boş |
| Tedarikçi faturası dağılımı bilinmiyor | Uydurma sipariş maliyeti veya kesin kâr üretilmez |
| Malzeme değişir | UI, teklif ve backend aynı sözleşmeyi kullanır |
| Eski onaylı tekliften sonra katalog değişir | Tarihsel snapshot korunur; eski işlem sessizce yeniden fiyatlanmaz |
| Ölçü veya para birimi eksik | Sıfır varsayılıp ücret kabul edilmez |
| Üretim için minimum kargo karşılanmaz | Sunucu işlemi reddeder; yalnızca UI uyarısı yeterli sayılmaz |

## 6. Taşıma, baskı ve kullanıcı akışı

| Senaryo | Beklenen davranış |
|---|---|
| Otomatik seçimde yasaklı taşıyıcı en ucuz | Yasaklı servis seçilmez; izinli seçenek yoksa durur |
| Mevcut etiket yalnızca biçimlenecek | Hizmet, adres, takip ve barkod korunur; yeni satın alma yok |
| Belgenin sayfa marjı büyüktür | Bitmiş ürün boyutu sayfa sınırına göre küçültülmez |
| Çok sayfalı orijinalden tedarikçi formu hazırlanır | Orijinal korunur; gerekli tek sayfalık çıktı ayrı üretilir |
| Üretim başarılı, etiket listesi yenilenemedi | Üretim başarısı korunur; yalnızca ikincil yenileme tekrar edilir |
| Satırdan üretim formu açılır | Doğru hesap bağlamı görünür; form odak ve görünüm alanına alınır |

## 7. Şema, ödeme ve yayın

- Referans verilen tablo değişirken ilgili trigger, indeks ve foreign key korunmalıdır.
- İki süreç başlatıldığında migration sonucu ile ledger aynı gerçeği göstermelidir.
- Ödeme linki doğru olsa bile paket/erişim eşlemesi yoksa “erişim hazır” denmemelidir.
- Aynı ödeme olayı tekrar geldiğinde erişim veya hak birikimi çoğalmamalıdır.
- Eski çalışma kopyası yeni yayının üzerine gönderilmemelidir.
- Yayın onay bekliyorsa başka kimlikle gate atlanmamalıdır.
- Eski yerel asset adı bulunamaması, gerçek yayın manifesti kontrol edilmeden arıza sayılmamalıdır.
- Public paket, dosya izin listesi dışında günlük veya özel config içermemelidir.

## 8. Test kapsamını riskle seç

Saf dönüşüm ve yuvarlama için birim testi uygundur. Sahiplik, transaction ve tekillik için gerçek veri katmanıyla entegrasyon testi gerekir. UI geri bildirimi ile ilk/ikincil işlem ayrımı bileşen veya uçtan uca testle görülebilir.

Geri alınabilir düşük etkili belge değişikliğine büyük bir test altyapısı kurmak gerekli değildir. Buna karşılık ücretli tekrar veya yanlış hesap erişimi gibi sınırlar yalnızca manuel gözleme bırakılmamalıdır. Her testin hangi hatayı yakalayacağını bil.

## 9. Hesap, duplicate, kota ve C2PA ek kontrolleri

- ChatGPT dahili tarayıcısı erişilebilir olsa da hesap operasyonu oraya taşınmaz.
- Aynı bağlantı yuvasına başka hesap callback'i gelirse sessizce üzerine yazılmaz.
- İki eşzamanlı aynı hesap callback'i tek aktif bağda birleşir.
- Önceki create cevabı kayıpsa yeni ilan açılmadan uzlaştırılır.
- Taslak listesinin sadece ilk sayfası okunduysa duplicate yok sayılmaz.
- UI ve worker aynı hesapta 429 aldığında ortak cooldown uygulanır.
- İş terminal duruma geçtiğinde polling durur; retry yeni create'e dönüşmez.
- EXIF boş ama C2PA taşıyan dosya temiz kabul edilmez.
- Metadata okuyucusu biçimi desteklemiyorsa C2PA yok denmez.
- C2PA kaldırılmış kopyada renk/yönelim/kalite ve orijinal korunur.
- Yeni dosya hash'i eski onaya sessizce takılmaz; türev kabul bağı doğrulanır.

## Dar görev metni

> Değişikliğin etkilediği bu katalog senaryolarını seç. Önkoşul, tetik, kalıcı sonuç ve dış etki sayısını açıkça yaz. Önce ilgili dar testleri çalıştır; gerekli entegrasyon sınırlarını ekle. Çalıştırılmayan senaryoları geçmiş gibi raporlama ve gerçek veriyi fixture'a taşıma.
