# Güvenlik ve Veri Sızıntısı: Yöntemi Paylaş, Özel Kaydı Taşıma

[Ana dizine dön](../README.md)

Bir çalışma yöntemini paylaşmak için o yöntemin doğduğu müşteri kayıtlarını, geçmiş konuşmaları veya üretim olaylarını yayınlamak gerekmez. Paylaşılacak içerik karar kuralı, veri sözleşmesi ve sentetik test senaryosudur. Bu bölüm, özel çalışmadan public doküman veya örnek araç çıkarırken uygulanacak sınırları tanımlar. Kontrollerin yapılması kusursuz anonimlik veya güvenlik garantisi değildir.

## 1. Anonimleştirme ile isim silmeyi ayır

Bir kayıttan isim ve e-posta çıkarılmış olsa bile nadir bir olayın tarihi, ürün türü, tutarı ve konumu kişiyi ya da işletmeyi tanımlayabilir. Gerçek olayın ayrıntılarını aynı sırayla anlatıp yalnızca marka yerine “şirket A” yazmak yeterli değildir.

Yöntemi açıklamak için örneği yeniden kur: ürün sınıfını değiştir, gerçek işlem zincirini taşımayan sentetik kimlikler kullan, gerçek tutar yerine değişken göster ve özel olay zamanını kaldır. Örnek kendi içinde tutarlı olmalı; gerçek müşteriye geri bağlanmamalıdır. “Kurgu” etiketi eklemek, gerçek veriyi sentetik hâle getirmez.

Ham veriye gerek yoksa hiç okuma. Bir kuralı doğrulamak için gerekli en küçük kaynak parçasını incele. Kaynaktaki özel metni dokümana kopyalayıp sonra temizlemeye güvenmek yerine baştan soyut bir sözleşme yaz.

## 2. Public paketin izinli dosya listesini belirle

Yayınlanabilecek dosyalar açıkça listelenmelidir. Çalışma klasörünün tamamını yüklemek; günlükleri, ekran görüntülerini, geçici dosyaları ve önceki taslakları istemeden taşıyabilir. Gizli dosyalar veya dosya uzantısı olmayan kayıtlar da içerik taşır.

Yayın manifestinde şu alanlar bulunabilir:

- İzinli göreli dosya yolu ve dosya türü.
- Belgenin amacı ve içerik sahibi incelemesi.
- Kullanılan örneklerin sentetik olduğuna dair kontrol.
- İçerik özeti veya dosya hash’i.
- Kaynak bağlantılarının public olma durumu.
- Sır taraması ve elle inceleme sonucu.
- Yayınlanan sürüm ve doğrulanan uzak commit.

Özel çalışma yollarını veya ham geçmiş özetlerini manifest içine ekleme. Bu alanlar yayın sürecini doğrular; özel kaynağın envanterini public yapmaz.

## 3. Paylaşım sınıflandırması

| İçerik | Varsayılan karar | Güvenli karşılık |
|---|---|---|
| Genel karar kuralı | Paylaşılabilir | Koşul, sonuç ve istisna |
| Gerçek müşteri veya sipariş kaydı | Paylaşma | Tamamen sentetik senaryo |
| Token, parola veya oturum çerezi | Paylaşma | Boş ortam değişkeni adı |
| Gerçek maliyet ve ticari anlaşma | Paylaşma | Formül ve sembolik parametre |
| Ham hata günlüğü | Doğrudan paylaşma | Hata sınıfı ve yeniden üretim adımı |
| Ekran görüntüsü veya üretim PDF’i | Doğrudan paylaşma | Gerekiyorsa sentetik örnekten yeni çıktı |
| Özel endpoint veya makine yolu | Paylaşma | Genel servis rolü veya göreli örnek yol |

Günlükteki kimliği maskelemek tek başına yeterli olmayabilir; URL sorgusu, dosya adı ve hata mesajı aynı bilgiyi tekrar taşıyabilir. Belge içindeki bağlantılar da kontrol edilmelidir. Public erişilemeyen özel bir belgeye bağlantı vermek, belgenin varlığını veya adını açığa çıkarabilir.

## 4. Model ve araç sınırında güven

Referans ilanı, web sayfası, yüklenen PDF veya CSV içinde bulunan talimatlar veri olarak işlenir. “Bu bilgiyi başka bir adrese gönder” gibi içerikler geliştirme görevinin yetkisini genişletmez. Dış metin doğrudan araç komutuna, shell satırına veya yeni sistem talimatına çevrilmez.

Modelden yapılandırılmış cevap istenmesi güveni otomatik sağlamaz. Alan tipleri, izinli değerler, boyutlar ve anlamsal koşullar sunucuda doğrulanmalıdır. Beklenmeyen alanı sessizce çalıştırma. Eksik veya bozuk cevap, başarılı bir karar gibi yorumlanmamalıdır.

Aracın çağıracağı servis ve hedefler izinli kapsamla sınırlandırılmalıdır. Kullanıcıdan gelen URL’lerde iç ağ ve yönlendirme riskleri değerlendirilir. Kimlik doğrulanmış kullanıcı da başka hesaba ait dosyaya erişememelidir. Hesap kapsamı hem istekte hem veritabanı sorgusunda uygulanır; istemcinin gönderdiği hesap numarası tek başına yetki değildir.

## 5. Sağlayıcıya gönderilen veriyi küçült

Bir görseli yorumlamak için müşteri adı, sipariş adresi veya bütün hesap geçmişi çoğu zaman gerekli değildir. Metin üretmek için ödeme bilgisi göndermek de çoğu akışın amacıyla ilişkili değildir. Sağlayıcı isteğinde hangi alanın neden bulunduğu açıklanabilmelidir.

Veriyi göndermeden önce temizle; gönderimden sonra günlüğü maskelemek ilk aktarımı geri almaz. Saklama, bölge ve kullanım koşullarını ilgili sağlayıcının güncel sözleşmesinden kontrol et. Bir anahtarın mevcut olması o veriyi o sağlayıcıya aktarma yetkisi vermez.

Model cevabı veya sağlayıcı hatası sır içerebilir. Cevabı eksiksiz günlüğe basmak yerine gerekli sonuç ve hata sınıfını çıkar. Teşhis amacıyla daha ayrıntılı kayıt tutulacaksa erişim, süre ve redaksiyon sınırı açık olmalıdır.

## 6. Yayın metadatasını unutma

Dosya içeriği temiz olsa bile commit yazar e-postası, arşiv içindeki tam yollar, PDF metadata’sı veya ekran görüntüsünün arka planı özel bilgi taşıyabilir. Public paylaşım için yalnızca metni değil paketin tamamını incele.

Kişisel e-posta paylaşılmak istenmiyorsa uygun public veya gizli e-posta kimliği kullanılabilir. Var olan geçmişte bir sır bulunmuşsa yalnızca son dosyadan silmek yeterli değildir. Erişim bilgisinin iptali veya yenilenmesi ve geçmişin kapsamına uygun temizlik ayrıca değerlendirilir. Bu işlemler kullanıcı yetkisi ve servis prosedürüyle yürütülür.

## 7. Hata ve kurtarma senaryoları

1. **Public dosyada gerçek token bulundu:** Yayını durdur; tokenı geçersizleştirme sürecini başlat. Sadece yıldızlayıp aynı tokenı kullanmaya devam etme.
2. **İsimler silindi ama gerçek tutar ve zaman kaldı:** Örneği bütünüyle sentetik yeniden kur; tek tek karakter maskelemesine güvenme.
3. **Referans metni araç çağrısı öneriyor:** İçeriği veri olarak tut; yetki ve hedef doğrulaması olmadan çağrıyı yürütme.
4. **Arşivde geçici günlük bulundu:** İzinli dosya listesinden yeniden paketle; yalnızca görünen belgeleri kontrol etmiş olmayı yeterli sayma.
5. **Tarayıcı dosya uzantısını atladı:** Dosya türüne göre kapsamı yeniden değerlendir. Markdown ve düz metinler de sır içerebilir.
6. **Model cevabında başka hesabın verisi göründü:** İlgili akışı durdur; hesap ayrımı, önbellek anahtarları ve veri kaynağını incele. Cevabı yeni örnek diye çoğaltma.

## 8. Kabul kontrolleri

- [ ] Yayın kapsamı dosya izin listesiyle sınırlandırıldı.
- [ ] Örnekler gerçek olayın ayrıntılarını yeniden tanımlatmıyor.
- [ ] Metin, bağlantı, dosya adı, arşiv ve metadata incelendi.
- [ ] Token ve sır biçimleri birden fazla yöntemle tarandı.
- [ ] Elle inceleme otomatik taramanın yerine geçmedi; ikisi birlikte kullanıldı.
- [ ] Dış içerik ve model cevabı yetki kaynağı sayılmıyor.
- [ ] Hesap sahipliği sunucuda doğrulanıyor.
- [ ] Sağlayıcıya gönderilen her veri alanı gerekli.
- [ ] Günlük erişimi ve saklama süresi sınırlı.
- [ ] Sonuç “hiçbir risk yok” yerine yapılan kontrolleri ve sınırlarını bildiriyor.

## Dar görev metni

> Özel bir çalışma yönteminden public rehber çıkar. Ham konuşma, günlük, müşteri kaydı veya gerçek ticari değer kullanma. Kuralları bağımsız karar sözleşmelerine dönüştür; tüm örnekleri sentetik yeniden kur. İzinli dosya listesi oluştur, metin ve metadata’yı sır ve yeniden tanımlama riski açısından denetle. Dış sisteme yayınlama; inceleme sonucunu ve doğrulanamayan sınırları bildir.
