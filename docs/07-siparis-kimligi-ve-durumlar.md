# Sipariş Kimliği, Üretim Denemeleri ve Durum Senkronizasyonu

[Ana sayfa](../README.md)

Bu belge bir tasarım sözleşmesidir. Örnek adlar ve kimlikler kurgudur; belirli bir mağazanın verisini veya mevcut bir sistemin doğrulanmış davranışını anlatmaz.

## 1. Bir sipariş numarası neden yeterli değildir?

Pazaryeri siparişi, sipariş satırı, üretime gönderme denemesi, tedarikçi işi ve gönderi aynı nesne değildir. Tek bir siparişin farklı ürünleri ayrı üretilebilir; bir ürün iptal edilip yeniden üretilebilir; bir üretim birden fazla pakete ayrılabilir. Bütün bunları tek `status` alanına sıkıştırmak, tekrar üretim ve yanlış müşteriye bağlama hatası doğurur.

Önce şu kimlik zincirini tanımla:

```text
hesap → mağaza → kaynak sipariş → kaynak satır
                              → üretim denemesi → tedarikçi işi
                                                → gönderi → etiket
```

Kaynak sipariş kimliği tek başına sistem çapında benzersiz kabul edilmemelidir. Entegrasyon, mağaza ve hesap kapsamıyla birlikte anlam kazanır. Kullanıcı tarafından görülen kısa numara, veri tabanındaki yetki anahtarı yerine kullanılmaz.

Üretim denemesi ayrı kimlik taşır. Bir iptalin ardından açılan ikame deneme, ilk denemenin geçmişini silmez. Kullanıcı iki kaydı “aynı ürün” diye görse bile bunların maliyeti, dosyası, tedarikçi referansı ve iptal kanıtı ayrıdır.

## 2. Önerilen veri alanları

| Alan | Görevi | Dikkat edilecek sınır |
| --- | --- | --- |
| `owner_scope` | Yetkili hesap/kuruluş kapsamı | İstemcinin serbestçe değiştirebildiği değer olmamalı |
| `connection_key` | İlgili entegrasyon bağlantısı | Yeniden bağlanma geçmişini kaybetmemeli |
| `shop_key` | Kaynak mağaza | Her liste satırında anlaşılabilir karşılığı bulunmalı |
| `source_order_key` | Kaynak sipariş | Mağaza ve entegrasyonla birlikte değerlendirilir |
| `source_line_key` | Sipariş satırı | İki benzer ürün aynı satır sayılmaz |
| `attempt_key` | Üretim denemesi | İptal ve ikame ilişkisi burada tutulur |
| `replaces_attempt_key` | İkame bağlantısı | Yeni denemeye eski iptali taşımamalı |
| `source_revision` | Son görülen kaynak sürümü | Eski olayın yeni durumu ezmesini önlemeye yarar |
| `local_decision` | Yerel idari karar | Kaynak senkronizasyonundan ayrı tutulur |
| `decision_evidence_ref` | Kararın erişimi kontrollü kanıtı | Ham kişisel veri günlüğe kopyalanmaz |
| `supplier_job_ref` | Gerçek üretim işi | İndirme veya taslak hazırlık kanıtı değildir |

Bu adlar örnek sözleşmedir; projedeki veri modelini gereksiz yere yeniden adlandırmak gerekmez. Önemli olan her ilişkiyi açık ve doğrulanabilir tutmaktır.

## 3. Durumları ayrı eksenlerde tut

Kaynak sipariş durumu, üretim durumu, finansal durum ve kargo durumu birbirinden ayrılmalıdır. “Kargolandı” üretim maliyetinin bilindiğini söylemez; “ödendi” tedarikçinin işi kabul ettiğini kanıtlamaz. Bir kullanıcı ekranı tek özet gösteriyorsa bu özetin hangi alanlardan türetildiği belirtilmelidir.

| Gelen bilgi | Yerel durum | Beklenen karar |
| --- | --- | --- |
| Kaynak sipariş aktif | İlgili deneme idari olarak iptal | Kaynağı güncelle; iptal kararını kaldırma |
| Aynı kaynak olayı tekrar geldi | Daha önce aynı sürüm işlendi | Yeni deneme veya mali hareket üretme |
| Aynı satır için ikame talebi | Önceki deneme iptal | Yeni deneme oluştur; önceki kanıtı koru |
| Geç gelen eski olay | Daha yeni sürüm işlenmiş | Alanları eskiye döndürme; olayı izlenebilir kaydet |
| Dış iş referansı mevcut | Üretim isteğinin cevabı kayıp | Yeni iş açmadan mevcut işi uzlaştır |
| Üretim sonucu başarılı | İkincil etiket listesi yenilenemedi | Üretim başarısını koru; liste hatasını ayrı göster |

İptalin sahibi, mağazası, kaynak satırı ve denemesi kesin bağlanmalıdır. Aynı siparişin başka satırını veya başka hesabın benzer numarasını iptal etmek kabul edilemez. Bu sınır yalnızca arayüz filtresinde değil, sunucudaki sorgu ve yazma koşulunda da bulunmalıdır.

## 4. Senkronizasyon iptali diriltmemeli

Kaynak platform bazı yerel kararları bilmez. Kaynağın hâlâ “aktif” bildirmesi, iptal edilmiş üretim denemesini yeniden hesaplamaya katmak için gerekçe değildir. Bu nedenle dış durum ile yerel karar ayrı saklanır; birleşik görünüm açık bir öncelik kuralından üretilir.

Yeniden senkronizasyonda ürün açıklaması veya müşteri notu değişebilir. Bu alanları güncellerken `local_decision`, iptal kanıtı veya deneme ilişkisini boş değerle ezme. Alanların sahipliğini tanımla: kaynak tarafından yönetilen, yerel olarak yönetilen ve hesaplanmış alanlar aynı güncelleme yordamını paylaşmak zorunda değildir.

İkame deneme açıkça yaratılmışsa, eski denemenin idari iptal işareti buna otomatik miras kalmamalıdır. Buna karşılık ikamenin hangi denemenin yerine açıldığı korunmalıdır. İptal ve ikame iki ayrı olaydır; aynı satır üzerinde “iptali kaldır” kestirmesi çoğu zaman geçmişi belirsizleştirir.

## 5. İndirilmiş parti ile yeni gelen işleri ayır

Bir dışa aktarım, alındığı ana ait sabit bir görünüm olarak ele alınmalıdır. Dosyayı daha sonra açmak onu güncel durum raporuna dönüştürmez. Tarihsel partinin kimlik kümesini koru; sonradan gelen işleri aynı dosyaya sessizce ekleme.

Parti manifestinde şu bilgiler yeterlidir: sentetik örnekte `PARTI_A` gibi parti anahtarı, oluşturma anı, kaynak kapsamı, satır sayısı, kapsanan sipariş/satır/deneme anahtarları, şema sürümü ve dosya özeti. Alıcı adı veya adresini manifestte tekrar tutmak çoğu zaman gerekli değildir.

Yeni partiyi hazırlarken eski küme ile kesişimi hesapla. “Yeni”, “önceki partide var” ve “kimlik eşleştirmesi belirsiz” ayrı gruplardır. Yalnızca sipariş numarasına bakmak yetmez; satır ve deneme kimliği de karşılaştırılır. Aynı siparişe sonradan eklenen farklı satırın yanlışlıkla kaybolmaması gerekir.

Bir dosyanın hazırlanması üretime gönderme değildir. Gönderildi demek için doğru tedarikçi iş referansı ve güncel dış durum gerekir. Kullanıcı durum değiştirme işini kendisi yapacağını belirtmişse indirme talebini o işlem için yetki sayma.

## 6. Değişmezler

- Her yazma işlemi sunucuda doğru hesap kapsamına bağlanır.
- Tekrar gelen kaynak olay yeni üretim denemesi açmaz.
- İptal kararı yalnızca hedeflenen denemeyi etkiler.
- Kaynak senkronizasyonu yerel iptal kanıtını silemez.
- İkame deneme eski kaydı değiştirmeden ayrı kimlikle yaşar.
- Tarihsel parti kimlik kümesi sonradan genişletilmez.
- Üretim, dosya, finans ve gönderi kanıtları birbirinin yerine kullanılamaz.

## 7. Hata senaryoları ve doğru toparlama

**Yanlış mağaza:** Kurgu `MAGAZA_A` ve `MAGAZA_B` aynı görünen sipariş numarasını taşıyor. Tek numarayla eşleştirme yapma. Hesap, bağlantı, mağaza ve kaynak sipariş bileşimini yeniden doğrula; belirsizlik çözülmeden yazma.

**İptalin geri gelmesi:** Gece senkronizasyonu iptal edilmiş denemeyi aktif yaptı. Sadece ekrandaki etiketi düzeltmekle yetinme. Alan sahipliğini ve güncelleme koşulunu incele; iptal kanıtını geri bağla ve aynı senkronizasyonla regresyonu doğrula.

**Çift tedarikçi işi:** Kullanıcı yenileme hatası görünce tekrar gönderdi. Önce dış iş referansını ara; başarıyı ikincil veri yenileme hatasından ayır. İdempotent istek anahtarı ve mevcut sonuç gösterimiyle tekrar gönderimi güvenli kıl.

**Eski dosyanın güncel sanılması:** Tarihsel partideki kayıt artık başka durumda. Parti dosyasını değiştirmek yerine güncel durumu ayrı kaynaktan sorgula. Raporun “partiye alındığı anda” ve “şu an” alanlarını ayır.

**İkamenin kaybolması:** Kaynak satırına tek üretim kaydı zorunluluğu konmuş. İş kuralının gerçekten tek aktif deneme mi, yoksa tek tarihsel deneme mi istediğini ayır; geçmişi silerek kısıtı geçme.

## 8. Kabul kontrolleri

- İki hesapta aynı görünen numarayla test, çapraz erişimi reddediyor.
- Aynı kaynak olayı art arda ve eşzamanlı işlendiğinde tek deneme kalıyor.
- İptal sonrası yeniden senkronizasyonda iptal görünümü ve kanıtı korunuyor.
- Aktif ikame ayrı sayılıyor; eski deneme rapordan silinmiyor.
- Tarihsel partiyle kesişen kayıt “yeni” listesine girmiyor.
- Üretim başarısı sonrası etiket listesi hatasında tekrar üretim başlamıyor.
- Her tablo satırında mağaza bağlamı görünür; bilinmeyen mağaza adı için açık sınırlama var.

## 9. Dar görev metni

> Sentetik iki hesap ve iki mağazayla sipariş/satır/deneme kimliğini incele. İptal edilmiş bir denemeyi kaynak senkronizasyonunun diriltmesini engelle; aktif ikameyi ayrı tut. Tarihsel parti kesişimini yeni kayıtlardan ayır. Dış sistemde iş açma veya durum değiştirme. Kimlik izolasyonunu, tekrar olayı ve iptal sonrası senkronizasyonu anlamlı testlerle doğrula; sonucu yerel kapsamıyla raporla.
