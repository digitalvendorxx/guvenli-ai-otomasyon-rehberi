# AI ile Araç Geliştirme Görev Şablonu

Bu metni kendi görevin için doldur. Sır, müşteri verisi, gerçek sipariş veya özel ticari bilgi ekleme. Teknik ayrıntı bilinmiyorsa “inceleyerek belirle” yaz; kritik yetki alanlarını belirsiz bırakma.

## İstediğim sonuç

[Kullanıcının yapabileceği işlemi ve çözülmesini istediğin sorunu yaz.]

## Kapsam

- Proje veya modül: [DOLDUR]
- Çalışma ortamı: [YEREL / TEST / CANLI]
- Değiştirilebilecek alanlar: [DOLDUR]
- Korunacak alanlar ve mevcut davranış: [DOLDUR]
- Kullanılabilecek veri: [SENTETİK / AÇIK VERİ / YETKİLİ VERİNİN SINIRLI KAPSAMI]
- İlgili ayrıntılı modüller: [ANA DİZİNDEN SEÇ; HEPSİNİ YÜKLEMEK ZORUNLU DEĞİL]

## Kritik değişmezler ve kurtarma

- Aynı işin tekrarında korunacak kimlik ve kayıtlar: [DOLDUR]
- Yeni revizyon veya ikameyi hangi koşul açabilir: [DOLDUR / UYGULANMAZ]
- Belirsiz dış sonuçta yapılmayacak işlem: [DOLDUR]
- Bilinmeyen veri ve maliyet nasıl gösterilecek: [DOLDUR]
- Birincil işlem ile ikincil yenilemenin başarı ölçütleri: [AYRI TANIMLA]
- Tek aktif hesap bağı ve mevcut taslak/ilan kontrolü: [DOLDUR]
- Ortak istek limiti, cooldown ve terminal polling davranışı: [DOLDUR]
- Fotoğraf tesliminde C2PA kaldırma ve türev kabulü: [DOLDUR / UYGULANMAZ]

## İşlem yetkisi

- Yerel dosya düzenleme ve test: [İZİNLİ / İZİNSİZ]
- Dış sistemi salt okuma: [HANGİ HEDEF VE KAPSAM / YOK]
- Dış sisteme yazma: [HANGİ İŞLEM VE HEDEF / YOK]
- Ücretli servis kullanımı: [SAĞLAYICI VE AZAMİ BÜTÇE / YOK]
- Commit/push/merge: [TAM OLARAK İZİNLİ İŞLEMLER / YOK]
- Yayın/deploy: [HEDEF VE KAPSAM / YOK]
- Kullanıcının tarayıcısı veya ekranına erişim: [KAPSAM / YOK]

## Kabul ölçütleri

1. [Başarılı davranışın gözlenebilir sonucu.]
2. [Hatalı veya eksik girdide beklenen davranış.]
3. [Tekrar çalıştırma ya da hesap ayrımı gibi kritik sınır.]
4. [SEO veya içerik varsa doğrulanacak bilgi tutarlılığı.]

## Çalışma talimatı

Geçerli proje talimatlarını ve mevcut değişiklikleri önce incele. İlgili uygulamayı, çağıranları ve testleri anlayarak ilerle. En küçük tutarlı çözümü uygula; ilgisiz işi koru. Eksik veri uydurma. Geri alınabilir küçük tercihlerde varsayımını bildirerek ilerle; kritik hedef veya yetki eksikse netleştir.

Yetki kapsamında işi tamamla. Aynı onayı rutin adımlarda tekrar isteme. Dış işlem, maliyet veya yayın yetkisi verilmediyse o sınırda dur; incelemeyi, yerel hazırlığı ve doğrulamayı tamamla.

Otomasyon varsa işlem tekilliği, eşzamanlı çalışma, belirsiz dış sonuç, yeniden deneme ve bütçe sınırlarını ele al. İçerik varsa gerçek veri ve kullanıcı ihtiyacını esas al; çıktıyı yetkilendirilmedikçe yayınlama.

Sonuçta ne değiştiğini, neyi hangi ortamda doğruladığını, değişen dosyaları ve kalan belirsizlikleri bildir. Çalıştırmadığın kontrolü yapılmış gibi yazma.

## Kurgu başlangıç örneği

“Yerel sentetik veriyle çalışan bir içerik kontrol aracı hazırla. Başlık ile açıklama farklı ürün vaat ediyorsa inceleme uyarısı versin; eksik veriyi otomatik tamamlamasın. Aynı kayıt tekrar işlendiğinde kopya sonuç üretmesin. Gerçek hesaplara bağlanma, ücretli servis kullanma, yayın veya deploy yapma. Çıktıda öneriyi, gerekçesini ve doğrulanamayan alanları göster. İlgili davranışı test et.”
