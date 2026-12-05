# Ürün Akışları: Doğru Bağlam, Görünür Eylem ve Dürüst Geri Bildirim

[Ana dizine dön](../README.md)

Operasyon aracının güvenliği yalnızca backend kontrollerinden oluşmaz. Kullanıcı hangi mağazanın kaydına baktığını, düğmenin ne açtığını ve işlemin gerçekten tamamlanıp tamamlanmadığını anlayamıyorsa doğru çalışan bir sistemde bile yanlış işlem başlatabilir. Bu bölüm, özellikle çok hesaplı sipariş ve üretim ekranlarında uygulanabilecek arayüz sözleşmelerini açıklar. Tüm senaryolar kurgudur.

## 1. Her satır kendi bağlamını taşısın

Birden fazla mağazanın kaydı aynı tabloda görünüyorsa mağaza adı yalnızca sayfa başlığında kalmamalıdır. Her satırda ayırt edilebilir mağaza bilgisi bulunmalıdır. Sıralama, filtreleme ve sayfalama bağlamı kaybettirmemelidir. Aynı dış sipariş gösterimi farklı kaynaklarda bulunabiliyorsa görüntülenen kısa numara tek başına eylem anahtarı yapılmaz.

Kayıtta mağaza adı yok fakat güvenilir teknik mağaza referansı varsa açık bir yedek gösterim kullanılabilir: “Mağaza adı alınamadı · kayıtlı mağaza referansı mevcut”. Kullanıcıya başka mağazadan tahmin edilen isim gösterilmez. Referansın görünür olması kişisel veya gizli hesap bilgisini açığa çıkarıyorsa güvenli bir yerel etiket üretilir; tam teknik kimlik herkesin ekranına basılmaz.

Sunucudaki sahiplik kontrolü yine zorunludur. Satırda doğru mağaza adının görünmesi, gönderilen isteğin o mağazaya yetkili olduğunu kanıtlamaz. Arayüz bağlamı yanlışlığı önler; backend yetkilendirmesi sınırı uygular.

## 2. Eylem görünür bir sonraki adım açmalı

“Üretime gönder” düğmesi sayfanın aşağısında bir form açıyorsa kullanıcı düğmeye bastıktan sonra formun varlığını anlayabilmelidir. İlgili form kaydırılarak görünür alana alınır ve uygun ilk alana veya form başlığına klavye odağı taşınır. Hareket tercihi ve sabit başlık nedeniyle içeriğin örtülmesi dikkate alınır.

Form açılması üretime gönderim değildir. Düğme doğrudan işlem yapmıyorsa metni ve geri bildirimi bu ayrımı desteklemelidir. Formda mağaza, ürün, seçilen varyasyon ve işlem kapsamı tekrar görünür olmalıdır. Kullanıcının bir satırdan açıp başka satırın verileriyle işlem yapması engellenir.

Liste yenilenirken satır kaybolursa açık formun hangi kayda bağlı olduğu korunmalı veya güvenle kapatılmalıdır. Formu yalnızca tablodaki sıra numarasına bağlamak, sıralama değişiminde hedefi değiştirebilir. Kalıcı, kapsamlı kimlik kullanılır.

## 3. Birincil işlem ile ikincil yenilemeyi ayır

Üretim isteği başarılı olabilir; hemen ardından etiket listesini yenileme isteği başarısız olabilir. Bu iki isteği tek genel `başarısız` durumuna indirgemek kullanıcıyı üretime tekrar göndermeye yönlendirir.

| Birincil işlem | İkincil liste yenileme | Gösterilecek sonuç | İzin verilecek eylem |
|---|---|---|---|
| Doğrulanmış başarılı | Başarılı | İşlem tamamlandı; güncel liste | Sonraki normal adım |
| Doğrulanmış başarılı | Başarısız | İşlem tamamlandı; liste güncellenemedi | Yalnızca listeyi yenile |
| Sonuç belirsiz | Başarılı veya başarısız | İşlem sonucu doğrulanıyor | Durumu sorgula; çift gönderme yapma |
| Kesin reddedildi | İlgisiz | İşlem yapılmadı; düzeltilebilir neden | Uygun düzeltmeden sonra yeni deneme |

İkincil hata mevcut yüklenmiş satırları silmemelidir. Eski verinin gösterildiği ve son başarılı yenileme zamanı gerekiyorsa belirtilir. Liste boş görünüyorsa kullanıcı yanlışlıkla “henüz gönderilmemiş” sonucu çıkarmamalıdır.

## 4. Durum alanlarını ayrı modelle

Tek bir `yükleniyor` veya `hata` değişkeni bütün ekranı temsil etmez. En azından liste yükleme, form hazırlama, teklif alma, işlem gönderme ve sonuç doğrulama ayrı durumlara sahip olmalıdır. Bir alandaki hata diğerinin doğrulanmış sonucunu geri çevirmemelidir.

İşlem modelinde yararlı alanlar:

- Satırın hesap, mağaza ve kaynak kayıt kapsamı.
- Kullanıcının başlattığı eylem ve tekillik anahtarı.
- Formun bağlı olduğu kayıt sürümü.
- Teklif sürümü ve geçerlilik durumu.
- Birincil işlem sonucu ve varsa dış işlem referansı.
- İkincil veri yenilemesinin sonucu ve son başarılı güncelleme.
- Kullanıcının yapabileceği güvenli sonraki eylem.
- İç hata ayrıntısından ayrı kullanıcı mesajı.

Bu model, aynı anda iki farklı satırda yürüyen eylemler için de açık davranmalıdır. Bir satırın gönderim durumu tüm tablonun hedefini yanlışlıkla değiştirmemelidir.

## 5. Teklif, onay ve gönderim aynı an değildir

Kullanıcının gördüğü fiyat veya teslim seçeneği işlem anına kadar değişebilir. Teklifin sürümü ve geçerliliği bulunmalıdır. Malzeme, ölçü, adres kapsamı veya hizmet değiştiğinde eski onay yeni koşullara sessizce taşınmaz.

Onay ekranı kullanıcı açısından anlamlı bilgiyi gösterir: ne gönderilecek, hangi mağaza için, hangi hizmetle ve hangi toplamla. İç işçi adı, veritabanı tablo adı veya sağlayıcı exception metni bu kararın parçası değildir. Gerekli teknik ayrıntı erişimi kontrollü teşhis kaydında kalır.

İşlem kesinleştiğinde doğrulanmış özet gösterilir. Sonuç yalnızca kuyruğa kabul edilmişse “tamamlandı” yerine “işleme alındı” denir. Kullanıcıya sonraki durumun nasıl görüleceği belirtilir. Ekranı kapatmak işin iptali sayılmaz; iptal ayrı bir eylemse kapsamı açıklanır.

## 6. Hata metni güvenli sonraki adımı vermeli

“Bir hata oluştu” tek başına çoğu operasyon için yetersizdir. Mesaj; işlemin yapılıp yapılmadığını, kullanıcıdan ne beklendiğini ve tekrarın güvenli olup olmadığını açıklamalıdır. Aynı zamanda sır, kişisel veri veya iç sistem ayrıntısı açığa çıkarmamalıdır.

Kurgu örnek: “Üretim talebi kaydedildi. Etiket listesi yenilenemedi; yeniden üretime göndermeyin. Listeyi yenileyebilirsiniz.” Bu mesaj iki sonucun ayrımını korur. “Gönderim başarısız” yazıp altta başarı bildirimi göstermek çelişkili bir sözleşmedir.

Belirsiz sonuçta bir kez daha tıklanabilen genel gönder düğmesi yerine durum sorgulama eylemi sunulur. Sunucu tekillik koruması yine gereklidir; yalnızca düğmeyi devre dışı bırakmak ağ tekrarı ve çoklu sekme sorununu çözmez.

## 7. Hata ve kurtarma senaryoları

1. **Düğmeye basıldı ama form görünmüyor:** Formun açıldığı konum, odak ve kaydırma kontrol edilir. Yalnızca renk değişimi yeterli kabul edilmez.
2. **Üretim başarılı, liste yenileme başarısız:** Başarı korunur, eski liste silinmez ve yalnızca yenileme tekrar edilir.
3. **Kullanıcı listeyi sıralarken form açık:** Form kalıcı kayıt kimliğini korur; tablo sırası yeni hedef olmaz.
4. **İstek cevap vermedi:** İşlem sonucu belirsiz gösterilir. Durum sorgulaması olmadan yeni gönderim önerilmez.
5. **Mağaza adı yüklenmedi:** Tahminî isim yerine açık yedek etiket kullanılır. Kaynak bağlamı erişim kontrolünden bağımsız doğrulanır.
6. **Teklif form açıkken değişti:** Eski toplamla gönderim durdurulur; yeni koşullar anlamlı bir özetle yeniden sunulur.
7. **Sadece klavye kullanan kişi işlemi başlattı:** Odak görünür bir hedefe gider; hata ve durum mesajları erişilebilir biçimde duyurulur.

## 8. Kabul kontrolleri

- [ ] Her satır mağaza bağlamını taşıyor.
- [ ] Form hangi kayıt için açıldığını açıkça gösteriyor.
- [ ] Form açılınca görünür ve klavyeyle ulaşılabilir oluyor.
- [ ] Birincil başarı ikincil hata nedeniyle başarısız gösterilmiyor.
- [ ] Eski veri korunuyor ve gerekiyorsa güncellik sınırı belirtiliyor.
- [ ] Belirsiz sonuç için durum sorgulama yolu var.
- [ ] Teklif değişikliği eski onaya sessizce uygulanmıyor.
- [ ] Teknik ayrıntılar ürün kararını gölgelemiyor veya sır sızdırmıyor.
- [ ] Çift tıklama, çoklu sekme ve sıralama değişimi senaryoları test ediliyor.
- [ ] Başarı bildirimi gerçek, doğrulanmış işlem aşamasıyla eşleşiyor.

## Dar görev metni

> Sentetik çok mağazalı sipariş ekranında her satırın mağazasını göster. Satır içi işlem formu açıldığında görünür alana getir ve odağı uygun hedefe taşı. Üretim talebi başarılı olup etiket yenilemesi başarısız olduğunda iki sonucu ayrı göster; tekrar üretim yerine yalnızca liste yenilemeyi sun. Form açıkken sıralama değişimi, belirsiz cevap ve klavye kullanımını doğrula. Gerçek üretim isteği gönderme.
