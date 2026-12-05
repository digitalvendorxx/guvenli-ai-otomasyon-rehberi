# Görsel Kalite, Kaynak Kimliği ve Mockup Galerisi

[Ana dizine dön](../README.md)

Bir kaynak eserin güzel görünmesi, üretilen galerinin o eseri doğru temsil ettiği anlamına gelmez. Bu modül kaynak onayı, uygulama doğruluğu, galeri rolleri ve kesintiden sonra devam etme kurallarını birbirinden ayırır. Ölçüler, eşikler ve galeri büyüklüğü ürün profiline aittir; aşağıdaki sözleşmeler gerçek bir müşterinin galerisi değildir.

## 1. Dört ayrı değerlendirme yüzeyi

| Değerlendirme | Temel soru | Hatalı kısa yol |
| --- | --- | --- |
| Kaynak kalitesi | Artwork, amaçlanan ürünün görsel standardına uygun mu? | “Dosya açılıyor, o halde onaylı.” |
| Kaynak kimliği | Bu mockup tam olarak hangi artwork'ten türetildi? | Dosya adını eşitlik kanıtı saymak |
| Uygulama doğruluğu | Sahnede motif ve yerleşim korunmuş mu? | Promptta “aynısını kullan” yazması |
| Galeri rolü | Görsel kullanıcıya doğru ve farklı bilgi veriyor mu? | Aynı sahnenin küçük kırpmalarını çeşitlilik saymak |

Bu yüzeyler tek bir “kalite puanı” içinde kaybolmamalıdır. Bir görsel estetik açıdan güçlü olup yanlış ürünü gösterebilir. Diğeri kaynak açısından doğru olup yüzeyde gerçekçi görünmeyebilir.

## 2. Kaynak onayını doğru dosyaya bağla

Fotoğrafın yükleme kopyasında C2PA kaldırılıyorsa [metadata ve türev kabul sözleşmesini](25-c2pa-ve-fotograf-metadata.md) uygula. Yeni dosya hash'i kaynak onayının üstüne sessizce yazılmaz; eski/yeni dosya ve görüntü korunumu ayrı türev kaydında bağlanır.

Onay kaydı yalnızca proje kimliğine bağlı olmamalıdır. Projedeki dosya değiştiğinde eski onayın otomatik olarak yeni dosyaya taşınması ciddi bir boşluktur.

Örnek kalite kanıtı alanları:

```text
sahip_kapsamı, kaynak_varlık_kimliği, kaynak_sha256
dosya_ölçüleri, kaynak_sürümü, kalite_politikası_sürümü
inceleme_türü, karar, sınırlı_gerekçe
inceleme_isteği_kimliği, sonuç_durumu, sağlayıcı_profili
kabul_edilen_sahiplenme_sürümü, doğrulama_zamanı
```

Yeni üretim zaten geçerli bir görsel inceleme sonucuyla dönmüşse aynı dosyayı ikinci kez ücretli incelemeye göndermemek gerekir. Kaynak dosyanın kabulü ile ona ait kalite kanıtını tutarlı kaydet; biri oluşup diğeri kaybolduğunda devam etme davranışını tanımla.

Eski bir dosya güncel politika için kanıt taşımıyorsa doğrudan yayın paketine alma. Önce gerçekten saklanan baytları doğrula ve gerekli sınırlı incelemeyi yap. Eski onayın kapsamı hâlâ yeterliyse gereksiz yeniden değerlendirme ve maliyet oluşturma. Politika değişiminde hangi kuralların geriye dönük kontrol gerektirdiğini açıkça belirt.

## 3. Üretim ve inceleme faturası farklıdır

Görsel üretimi tamamlandıktan sonra yapılan kalite incelemesinin erişim sorunu yaşaması, görselin ücretsiz üretildiği anlamına gelmez. Birbirinden ayrı dış işlemlerin mali durumunu tek bir “başarısız” alanına indirme.

| Sonuç | Anlamı | Devam yolu |
| --- | --- | --- |
| Geçerli ve bağlı onay | Belirli dosya belirli politika için kabul edildi | Aynı dosyayla ilerle |
| Geçerli ret | Kaynak kalite kriterini karşılamıyor | Yetkili, sınırlı yeni aday akışı |
| Belgelenmiş ve kabul edilmemiş erişim reddi | Sağlayıcı ilgili isteği kabul etmedi | Erişim düzeltildikten sonra açık devam |
| Zaman aşımı, bozuk cevap veya kayıp sonuç | İşlem ve ücret durumu belirsiz olabilir | Uzlaştır; otomatik yeni ücretli istek gönderme |

Bir dosyanın reddedilmesi geçmiş üretim kaydını, maliyetini veya tekillik kaydını silmez. Yeni adayın kendi kaynak sürümü ve onay kanıtı olmalıdır. Onay, eski kayıttan kopyalanmaz.

## 4. Bir ürün, galerinin tamamında aynı artwork

Sahne, kamera, ışık, mobilya, crop ve perspektif değişebilir. Motif şekilleri, renk ilişkileri, kompozisyon, tekrar geometrisi, yön ve amaçlanan fiziksel motif ölçeği değişmemelidir. Aynı ürünün farklı görsellerinde farklı desenler sunmak bir kalite problemi kadar ürün vaadi problemidir.

Kaynağın sahneye uygulanması için yöntem seçilirken bu ayrım korunmalıdır. Kontrollü geometriyle kaplama ve üretken sahne oluşturma farklı seçeneklerdir. Hiçbiri tek başına üstünlük garantisi taşımaz; kabul edilen sonucun kaynak kimliğini ve sahne gerçekçiliğini sağlaması gerekir. Daha kolay yöntem seçmek, önceden tanımlanmış kaliteyi sessizce düşürme gerekçesi değildir.

Fiziksel ölçek perspektifteki piksel boyutuna eşit değildir. Aynı motif uzak duvarda daha küçük görünür. Karşılaştırma, uygulanmış yüzeyi veya dönüşümü dikkate almalı; bütün görselde ham piksel eşitliği aramamalıdır. İnsan incelemesi gereken durumları otomatik puanla gizleme.

## 5. Mockup kabul sözleşmesi

Her çıktı kaynağa bağlı türev olarak kaydedilir. Kontrolün amacı, modelden “evet aynıdır” cevabı almak değil, kaynakla sahne arasındaki değişmezleri denetlemektir.

Örnek alanlar:

```text
ürün_kimliği, kaynak_sha256, çıktı_sha256
galeri_rolü, sahne_türü, dönüşüm_bilgisi
ölçek_referansı, çıktı_politikası_sürümü
kaynak_uyumu_kararı, sahne_gerçekçiliği_kararı
inceleme_kanıtı, kabul_durumu, reddedilme_nedeni
```

İnceleme kaydı gerçekten denetlenen çıktı baytlarına bağlanmalıdır. Sıkıştırma veya başka dönüşümle yeni dosya oluştuğunda hangi kontrollerin yeniden gerekli olduğu belirlenir. Dosya adı aynı kaldı diye eski çıktı onayı geçerli sayılmaz.

Bir çıktı açıkça uyuşmuyorsa aynı kaynaktan sınırlı biçimde yeniden üretilebilir. İnceleme cevabı bozuksa önce aynı dosyanın inceleme sonucunu güvenle kurtarmayı değerlendir; kaynağı değiştirme. Belirsizlik devam ediyorsa sınırlı politika sonunda kapalı kal, yanlış ürünü yayın paketine koyma.

## 6. Galeri rolleri ve ilk görsel

Galerinin ilk görseli ürünün gerçek kullanımını anlaşılır gösteren uygulanmış bir mockup olmalıdır. Ham kaynak artwork, üretim dosyası veya düz desen önizlemesi bu rolün yerine geçmez. Kaynak dosyanın dışarıda tutulması gerekiyorsa yalnızca arayüzde gizlemek yetmez; backend yayın paketi de kaynak türünü reddetmelidir.

Rol örnekleri şunlardır: genel kullanım görünümü, farklı açı, detay, ölçek hissi ve doğrulanmış bilgi kartı. Bunlar sabit bir adet zorunluluğu değildir. Her rolün ürün kararı açısından neyi açıklayacağı belli olmalıdır.

Bilgi kartı kendi başına teknik veri uyduramaz. Malzeme, ölçü, uygulama yöntemi veya dayanıklılık iddiası doğrulanmış ürün sözleşmesinden gelmelidir. Görselde güzel görünen bir oda da gerçek müşteri teslimatı olarak etiketlenemez.

## 7. Sağlayıcı ve parti tutarlılığı

Sağlayıcı seçimi tek üretim veya parti başında belirlenir; sonradan hesap profilindeki farklı bir varsayılan bu işi sessizce devralmamalıdır. Seçimin kapsamı ve ilgili maliyet sınırı saklanır. Başka sağlayıcıya geçmek, aynı kişisel veriyi yeni bir tarafa göndermek veya farklı maliyet doğurmak anlamına gelebilir.

Parti içindeki bütün görsel aşamalarının aynı servisle yapılması her ürün için teknik zorunluluk değildir. Ancak ürün sözleşmesi bunu gerektiriyorsa uygulama buna uymalıdır. İzinli mimari farklı servisler içeriyorsa bu da açıkça tanımlanır; gizli fallback yapılmaz.

## 8. Kesinti ve hata senaryoları

| Senaryo | Güvenli davranış |
| --- | --- |
| İlk mockup motif rengini değiştirdi | Çıktıyı reddet; aynı kaynakla sınırlı kurtarma uygula |
| Son görsel yüklenemedi | Onaylı dosyaları kullanarak yüklemede devam et |
| Süreç onaydan sonra kapandı | Kalıcı kanıtı bul; tekrar ücretli inceleme başlatma |
| Kaynağın üzerine başka dosya yazıldı | Özet bağını bozulan olarak tespit et; eski onayı kullanma |
| Profil sağlayıcısı iş sürerken değişti | İşin sabitlenmiş seçimini koru veya açık geçiş kararı al |
| Kaynakla uyumlu ama yinelenen sahneler üretildi | Rol çeşitliliğini değerlendir; aynısını farklı dosya diye kabul etme |
| Eski kısmi çıktılar güncel kanıt taşımıyor | Her çıktıyı politikasına göre değerlendir; bütün galeriyi yeniden üretme |

## 9. Kabul kontrolleri

- [ ] Kaynak onayı sahip, tam dosya özeti ve politika sürümüne bağlı.
- [ ] Üretim ve inceleme istekleri ayrı izleniyor; belirsiz sonuç ücretli tekrarı tetiklemiyor.
- [ ] Bütün mockuplar tek ürünün aynı kaynağını gösteriyor.
- [ ] Fiziksel ölçek ve perspektif uygun yöntemle değerlendiriliyor.
- [ ] Galeri başlangıcı gerçekten uygulanmış kullanım sahnesi.
- [ ] Ham kaynak ve onaysız bilgi kartı backend paketine giremiyor.
- [ ] Her kabul edilmiş çıktı kendi denetlenen baytlarına bağlı kanıt taşıyor.
- [ ] Kısmi yükleme kurtarması görüntü üretimini yeniden başlatmıyor.
- [ ] Çeşitlilik görünüşte dosya sayısıyla değil, anlamlı sahne ve rollerle doğrulanıyor.

## 10. Dar görev metni

“Sentetik kaynak ve çıktı kayıtlarıyla bir galeri kabul kapısı tasarla. Kaynak onayını dosya özeti ve politika sürümüne bağla. İlk görselin uygulanmış mockup olmasını ve bütün çıktılarda aynı kaynak kimliğinin korunmasını kontrol et. Bozuk inceleme cevabını geçerli ret sayma; yükleme hatasında üretimi yeniden başlatma. Kaynak değişimi, kısmi eski galeri ve profil değişimi senaryolarını göster. Ücretli işlem veya dış sistem yayını yapma.”
