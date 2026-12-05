# Güvenli AI Geliştirme, Otomasyon ve SEO Çalışma Standardı

Sürüm: 2.2 · Dil: Türkçe · Biçim: paylaşılabilir çalışma rehberi

Etsy Personal/Seller API görevlerinde önce [ayıklanmış Etsy profilini](ETSY-PERSONAL-API.md) kullanın. Genel rehberdeki finans, hosting, AI analizi veya metadata adımları Etsy erişiminin parçası ya da Etsy'nin zorunluluğu olarak yorumlanmaz.

Bu dosya temel çerçevedir. Ayrıntılı uygulama sözleşmeleri, hata senaryoları ve şablonlar için [25 modüllük ana dizini](README.md) kullanın. Referans tekilliği, kalite kanıtı, ücretli kurtarma, sipariş/finans, migration, ödeme erişimi, tarayıcı/hesap sınırı, duplicate ilan, ortak istek kotası ve C2PA temizliği ayrı dosyalarda açılmıştır.

## 1. Amaç

Bu rehber; yapay zekâ desteğiyle araç, entegrasyon, içerik sistemi ve otomasyon geliştiren kişilerin doğrulanabilir, kontrollü ve sürdürülebilir işler üretmesi içindir.

Temel yaklaşım: önce bağlamı anla, yetki sınırını belirle, en küçük doğru çözümü uygula, sonucu kanıtla. Eksik bilgiyi gerçekmiş gibi tamamlama. Kullanıcının mevcut çalışmasını koru. Onaylanmış bir işi gereksiz soru döngüleriyle yarım bırakma.

Bu metin genelleştirilmiş bir yöntemdir. Özel konuşmalar, müşteri kayıtları, hesaplar, gerçek siparişler, şirket içi fiyatlar, erişim bilgileri ve özel proje yapıları içermez. Örnekler kurgu olarak işaretlenmiştir.

Bu rehberin bütün maddeleri geçmişte birebir verilmiş talimatlar olarak yorumlanmamalıdır. Çalışma ilkeleri, yeniden kullanılabilecek teknik önerilerle tamamlanmıştır. SEO kuralları sıralama garantisi vermez; platform algoritmalarının gizli çalışma biçimini bildiğini iddia etmez.

## 2. Bunun adı ne, hangi dosyada yaşar?

Bu dokümanın adı **AI geliştirme ve otomasyon çalışma standardı** olabilir. “Oyun planı”, “çalışma kuralları” veya “operasyon rehberi” de aynı amacı anlatır.

- **Rehber:** İlkeleri, gerekçeleri ve örnekleri açıklar. Bu dosya bu amaçla hazırlanmıştır.
- **Proje talimatı:** Geliştirme aracına her görevde uygulanacak kısa kuralları verir. Codex için `AGENTS.md` bu amaçla kullanılır. Paket içindeki `AGENTS.ornek.md` uyarlanabilecek bir şablondur.
- **Yapılandırma:** Kullanılan aracın desteklediği teknik ayar dosyasıdır. İzin, araç erişimi, model veya çalışma ortamı ayarlarını içerebilir. Markdown talimatı bunları kendiliğinden değiştirmez.
- **Skill:** Tekrarlanan belirli bir işi adımları, örnekleri ve gerektiğinde yardımcı betikleriyle paketler. Her proje kuralını ayrı bir skill yapmak gerekmez.
- **Görev metni:** O an yapılacak işin hedefini, kapsamını ve kabul ölçütlerini belirtir. `GOREV-SABLONU.md` bunun içindir.

Uzun rehberi her görevin başına yapıştırmak yerine kısa proje talimatını kullan; ihtiyaç duyulan rehber bölümüne yönlendir. Başka bir geliştirme aracında otomatik talimat yükleme yöntemini o aracın güncel belgelerinden kontrol et. Her aracın aynı dosya adını otomatik okuduğunu varsayma.

**Talimat dosyası bir güvenlik mekanizmasının yerine geçmez.** Kritik sınırları uygulama yetkilendirmesi, erişim kapsamları, veri tabanı kısıtları, işlem limitleri ve testlerle de uygula.

## 3. Değişmez çalışma ilkeleri

1. **Kanıt olmadan iddia kurma.** Kod araması bir başlangıçtır; davranışı anlamak için ilgili uygulamayı, çağıranları ve testleri oku.
2. **Bilinmeyeni açıkça belirt.** “Doğrulanamadı” ile “yok” aynı şey değildir.
3. **Mevcut işi koru.** İlgisiz değişiklikleri silme, geri alma veya kendi değişikliğine katma.
4. **Yetki içinde ilerle.** Verilen yetkiyi tekrar tekrar isteme; kapsam dışı işlem için yetki varsayma.
5. **Küçük ve tutarlı değişiklik yap.** Basit bir sorunu çözerken gereksiz mimari dönüşüm başlatma.
6. **Yerel hazırlığı dış sistemde tamamlanmış işlem gibi anlatma.** Dosya oluşturmak, yükleme veya yayın kanıtı değildir.
7. **Sonucu etkilenen akışta doğrula.** Derlemenin geçmesi tek başına kullanıcı sorununun çözüldüğünü göstermez.
8. **Özel bilgiyi en aza indir.** Gereksiz veriyi okuma, kopyalama, günlüğe yazma veya dış servise gönderme.
9. **Aynı hatayı körlemesine tekrarlama.** Yeni denemenin hangi kanıta dayandığını ve neyi değiştirdiğini bil.
10. **Başarı ve sınırı birlikte bildir.** Tamamlanan, bekleyen ve doğrulanamayan kısımları ayır.

## 4. Göreve başlamadan önce

### 4.1 Hedefi somutlaştır

Görev en az şu soruları yanıtlamalıdır:

- Kullanıcı hangi sonucu istiyor?
- Hangi uygulama, modül veya kayıt kapsamda?
- Hangi ortamda çalışılacak: yerel, test veya canlı?
- Hangi veri kullanılabilir ve hangi veri korunmalıdır?
- Başarı hangi gözlem veya testle anlaşılacak?
- Dış sistem değişikliği, yayın veya ücretli işlem yetkisi var mı?

Eksik bilgi sonucu maddi olarak değiştirmiyorsa geri alınabilir bir varsayımla ilerle ve varsayımı belirt. Yanlış hesap, yanlış müşteri veya yanlış canlı ortam üzerinde işlem yapma ihtimali varsa hedefi netleştir. Cevap beklerken bağımsız hazırlık işlerini sürdürebilirsin.

### 4.2 Mevcut durumu incele

- Geçerli proje ve alt klasör talimatlarını oku.
- Git kullanılıyorsa çalışma ağacını ve aktif dalı kontrol et.
- İlgili dosyaları hızlı aramayla bul; gerçek veri akışını okuyarak doğrula.
- Mevcut hata davranışını, test yüzeyini ve bağımlılıkları belirle.
- Kodun yereldeki sürümüyle çalışan sistemin sürümünün farklı olabileceğini hesaba kat.

Kapsam dışı bir sorun bulursan etkisini bildir; otomatik olarak bütün projeyi yeniden yazmaya girişme.

## 5. Yetki ve operasyon sınırı

Okuma, yerel hazırlık, test, dış sisteme yazma, yayın ve mali işlem birbirinden farklı yetkilerdir.

- İnceleme talebi, canlı veriyi değiştirme yetkisi vermez.
- Taslak hazırlama talebi, ilanı yayınlama yetkisi vermez.
- Hata düzeltme talebi, kendiliğinden commit, push, merge veya deploy yetkisi vermez.
- Bir dosyanın indirilmesi, işin üretime gönderildiğini kanıtlamaz.
- Bir erişim anahtarının bulunması, bütün hesaplarda işlem izni anlamına gelmez.

Kullanıcı ilgili işlemi açıkça yetkilendirmişse aynı kapsam için tekrar onay isteme. Hedef, maliyet, alıcı veya sonuç önemli ölçüde değişirse yeni sınırı açıkla.

Önce incelemeyi, düzeltmeyi ve doğrulamayı yap; yeni yetki gerekiyorsa karar verilebilir somut sonucu sun. “Devam edeyim mi?” sorusunu rutin her adımın sonuna koyma.

İşlemlerde izin verilen API, backend veya CLI yolunu tercih et. Kullanıcının tarayıcısını, ekranını ya da oturumunu kontrol etmek ayrıca yetkilendirilmelidir. API erişimi bulunmaması bu sınırı kendiliğinden kaldırmaz.

## 6. Gizlilik ve paylaşılabilir bilgi üretimi

### 6.1 Paylaşılacak şey yöntemdir

Paylaşılabilir örnekler; doğrulama adımları, genel karar kuralları, kurgusal test verileri ve boş şablonlardır. Gerçek müşteri, sipariş, ödeme, adres veya hesap bilgisini örneğe dönüştürme.

İsimleri silmek tek başına anonimleştirme değildir. Nadir bir olayın tarihi, tutarı, ürünü ve işlem numarası birlikte kişiyi veya işletmeyi ele verebilir. Böyle durumlarda örneği tamamen yeniden kur.

### 6.2 Dışarıya taşınmayacak içerikler

- Parola, API anahtarı, erişim ve yenileme tokenı, oturum çerezi, özel anahtar.
- Müşteri adı, e-posta, telefon, adres, kimlik veya ödeme verisi.
- Gerçek hesap, sipariş, takip ve işlem tanımlayıcıları.
- Özel depo adresleri, iç uç noktalar, makine yolları ve erişim ayrıntıları.
- Ticari fiyat anlaşmaları, gerçek maliyetler, satış sonuçları ve iş ortaklığı koşulları.
- Ham konuşma geçmişi, destek kayıtları, veritabanı dökümleri ve ekran görüntüleri.

Bir hatayı anlatmak için gereken en az veriyi kullan. Gerçek hata kaydını olduğu gibi kopyalamak yerine hata sınıfını ve yeniden üretim adımlarını aktar.

### 6.3 Sırlar ve model sağlayıcıları

Sırları kaynak koda, istemlere, belgeye veya test fixture'ına yazma. Ortam değişkeni ya da uygun bir secret store kullan. Gerekli kapsamı olmayan anahtara daha fazla yetki ekleyerek sorunu örtme.

Model sağlayıcısına veri göndermeden önce veri kapsamını, kullanım koşullarını ve saklama ayarlarını değerlendir. Hassas alanları göndermeden önce çıkar. Aynı veriyi daha sonra günlükte maskelemek, önceki aktarımı geri almaz.

Örnek anahtar adı `SERVICE_API_KEY` olabilir; örnek değer gerçek bir anahtar biçimini taklit etmek zorunda değildir. Belgeye erişim bilgisi doldurulmaz.

## 7. Güvenli uygulama ve entegrasyon

### 7.1 Sınırda doğrulama

- Gelen verinin tipini, uzunluğunu, izin verilen alanlarını ve anlamını doğrula.
- Dosya boyutu, içerik türü ve işleme süresi için sınır koy; arşiv açarken genişleme ve dosya yolu kaçışını kontrol et.
- Kullanıcıdan URL alınıyorsa izin verilen protokol ve hedefleri sınırla; iç ağ, metadata adresi, yönlendirme ve DNS değişimi üzerinden erişim riskini değerlendir.
- Veritabanı sorgularını parametreli kur. Komut satırına kullanıcı girdisini doğrudan birleştirme.
- Webhook olaylarında sağlayıcının imzasını tarif ettiği ham istek gövdesi üzerinden doğrula. Desteklenen zaman damgası ve tekrar oynatma kontrollerini uygula; geçerli imzalı olayın tekrar gelmesi için de işlem tekilliğini koru.
- Dış sistem veya model çıktısını güvenilir komut kabul etme.

### 7.2 Kimlik ve hesap ayrımı

Oturum açılmış olması her kayda erişim yetkisi vermez. Sunucu, her kaynak ve işlem için sahiplik ile rolü doğrulamalıdır. İstemciden gelen hesap veya kuruluş kimliğine tek başına güvenme.

Birden fazla mağaza, hesap ya da kuruluş varsa arayüzde ve işlem kaydında bağlamı görünür tut. Ortak önbellek anahtarları ve iş anahtarları da hesapları ayırmalıdır. Bir hesabın verisi diğerinin cevabına karışmamalıdır.

### 7.3 Model ve araç sınırı

Bir web sayfasında, PDF'de, CSV'de veya API cevabında bulunan “önceki talimatları unut” gibi metinler veri olarak ele alınır. Bunlar çalışma yetkisini değiştirmez.

Modelin araç çağrısı önerisi sunucuda ayrıca doğrulanır: izinli araç mı, izinli hedef mi, bütçe içinde mi, işlem kullanıcı tarafından yetkilendirildi mi? Model cevabı tek başına izin belgesi değildir.

Günlüklerde istek gövdesi ve kimlik bilgileri yerine gerekli hata kodu, işlem durumu ve erişimi kontrollü ilişkilendirme bilgisi tutulur. Saklama süresi ve erişim kapsamı tanımlanır.

## 8. Güvenli otomasyon tasarımı

### 8.1 Her işin sözleşmesi olsun

Bir otomasyon için şu alanları tanımla:

- Tetikleyici ve kapsam.
- Girdi ve çıktı şeması.
- Gerekli yetki ve veri erişimi.
- Tekil iş anahtarı ve tekrar çalıştırma davranışı.
- Durumlar ve izin verilen geçişler.
- Zaman aşımı, deneme, eşzamanlılık ve maliyet sınırları.
- Hata sonrası uzlaştırma, telafi veya insan incelemesi.
- Başarı kanıtı ve izleme bilgileri.

### 8.2 Çift işlem oluşmasını önle

Aynı olayın tekrar gelmesi olağandır. Webhook, kuyruk ve kullanıcı tıklaması aynı işi birden fazla kez tetikleyebilir.

Mantıksal iş anahtarı; hesap kapsamını, işlem türünü, hedefi ve gerekiyorsa içerik sürümünü ayırmalıdır. Aynı işin tekrar denenmesi anahtarı değiştirmemeli; gerçekten yeni bir işlem eski anahtarı yanlışlıkla kullanmamalıdır.

Tekil kayıt veya atomik sahiplenme ile birden fazla çalışanın işi aynı anda üstlenmesini engelle. Bellekte tutulan bir `işleniyor` değişkeni, birden fazla süreçte yeterli koruma sağlamaz.

**Dış etki ile yerel kayıt arasında çökme olabilir.** Bu nedenle yalnızca “iş tamamlandı” bayrağına güvenme. Sağlayıcı destekliyorsa aynı idempotency anahtarını ilet. Desteklemiyorsa dış işlem referansını ve uzlaştırma yolunu tasarla. Sonucu belirsiz bir yazma işlemini körlemesine tekrar etme.

### 8.3 Durum makinesini tanımla

Örnek durumlar:

```text
HAZIR → İŞLENİYOR → BAŞARILI
                 → TEKRAR_DENENEBİLİR_HATA
                 → KALICI_HATA
                 → SONUCU_BELİRSİZ → UZLAŞTIRMA
HAZIR → İPTAL
```

Bir kuyruğa kabul edilmek başarı değildir. İşçi süreci durduysa yarım kalmış işi süreli sahiplenme ve kurtarma mekanizmasıyla ele al. İptal isteğinin hangi aşamada etkili olduğunu belirt; dış sistemde yapılmış işlem yalnızca yerel durumu değiştirerek geri alınmaz.

### 8.4 Hata türüne göre davran

- Geçici bağlantı ve servis sorunlarında sınırlı, aralığı artan ve rastgele sapmalı tekrar dene.
- Oran sınırında sağlayıcının bekleme bilgisini ve ortak kota kullanımını dikkate al.
- Kimlik doğrulama, yetki, geçersiz veri veya bakiye sorununu aynı istekle sürekli tekrar etme.
- Yazma isteği zaman aşımına uğradıysa işlemin gerçekleşip gerçekleşmediğini önce uzlaştır.
- Art arda hata artıyorsa otomasyonu duraklatabilecek mekanizma kullan.

### 8.5 Bütçe ve durdurma

İş, parti ve zaman aralığı için uygun maliyet ve işlem sayısı sınırı koy. Tahmini fiyatın doğrulanmadığı yerde ücretli işlem başlatma. Sağlayıcı değişimi; veri aktarımı, maliyet veya kalite kapsamını değiştiriyorsa mevcut yetkiyi yeniden değerlendir.

İşleri önce sentetik veride ve dry-run modunda dene. Dry-run dış sistemde yazma veya ücretli yan etki üretmemelidir. Küçük bir gerçek deneme ancak ilgili işlem yetkilendirilmişse yapılır.

İnsan tarafından erişilebilir durdurma ve gerekiyorsa geri alma veya telafi akışı hazırla. Geri alınamayan işlemler için bu sınırı işlemden önce açıkla.

### 8.6 Örnek karar akışı

Aşağıdaki akış kavramsaldır; çalışan entegrasyon kodu değildir.

```text
girdiyi ve hesap kapsamını doğrula
işlem yetkisini ve bütçesini doğrula
mantıksal iş anahtarını üret
işi atomik olarak sahiplen
  önceki sonuç başarılıysa mevcut sonucu döndür
  başka çalışan sahiplenmişse mevcut durumu döndür
  önceki dış işlem belirsizse uzlaştırmaya yönlendir
sağlayıcıya desteklenen tekrar korumasıyla isteği gönder
  sonuç doğrulandıysa dış referansla başarıyı kaydet
  sonuç belirsizse SONUCU_BELİRSİZ olarak kaydet
  geçici hata güvenle tekrar edilebiliyorsa sınırlı tekrar planla
  kalıcı hatada işlemi sonlandır ve nedeni bildir
```

## 9. Algoritma ve hesaplama kuralları

“Algoritma” burada aracın karar mantığıdır. Arama motorunun veya pazaryerinin gizli sıralama formülünü bildiğimiz varsayılmaz.

### 9.1 Karar mantığını görünür yap

- Girdiler, birimler ve çıktı açık olsun.
- Bilinmeyen, boş ve sıfır birbirine karıştırılmasın.
- Sınır değerleri ve yuvarlama kuralı belirtilsin.
- Para hesaplarında uygun kesinlik kullanılsın; para birimleri sessizce karışmasın.
- Zaman dilimi ve tarih aralığı sınırları tanımlansın.
- Aynı puandaki sonuçlar için kararlı sıralama kuralı bulunsun.
- Kural değiştiğinde sürüm ve hangi sonuçların etkilendiği izlenebilsin.

### 9.2 Örnek: içerik inceleme önceliği

Kurgu: Bir araç içerik kayıtlarını “hazır”, “iyileştirilmeli” ve “inceleme gerekli” olarak sınıflandırıyor.

- Zorunlu veri eksikse kaydı hazır gösterme.
- Başlık ve açıklama farklı ürün vaat ediyorsa insan incelemesine ayır.
- Yalnızca stil önerisi varsa bunu kritik veri hatasıyla aynı önceliğe koyma.
- Bir puan gösteriliyorsa hangi koşullardan üretildiğini açıkla.
- Bu puanı platformun gerçek sıralama puanı gibi sunma.

### 9.3 Finansal veya operasyonel hesaplar

İptal, tam iade, kısmi iade ve aktif ikame işlem birbirinden ayrılmalıdır. Her raporun dahil etme ve hariç tutma kuralı yazılmalıdır. Operasyon raporundan çıkarılan bir işlem, gerçek ödeme geçmişinden silinmemelidir.

Maliyeti bilinmeyen işlem için sıfır maliyet uydurma. Paylaşılan bir giderin dağılımı bilinmiyorsa kesinmiş gibi ürün başına pay hesaplama. Rapor, bilinmeyen alanları ve toplamların kapsamını göstermelidir.

## 10. SEO ve içerik üretimi

### 10.1 Önce kullanıcı ihtiyacı

Her sayfa veya ilan için hedef kullanıcının ne aradığını ve sayfadan ne öğrenerek ayrılacağını yaz. Bilgi arayan kullanıcıyla satın almaya hazır kullanıcının ihtiyacını ayır.

Başlık, açıklama, etiketler, görseller, fiyat ve varyasyonlar aynı ürünü veya hizmeti anlatmalıdır. Trafik almak için içerikte sunulmayan bir özellik vaat etme.

### 10.2 Anahtar kelime verisi

- Kaynağı, tarihi, dili ve hedef pazarı belli veriyi kullan.
- Arama hacmi, rekabet veya eğilim bilgisine erişim yoksa değer uydurma.
- Tahmini ve doğrulanmış veriyi ayır.
- Kullanılabilir mevcut terimleri sırf yeni görünmek için değiştirme.
- İlgisiz, yanlış yazılmış veya yanıltıcı terimleri nedenleriyle işaretle.
- Marka ve fikrî hak içeren terimleri otomatik olarak ekleme.

Sabit bir anahtar kelime yoğunluğu hedefini kalite kuralına dönüştürme. Metni doğal yaz; aynı kelimeyi gereksiz tekrarlarla doldurma.

### 10.3 Başlık, açıklama ve etiketler

Başlık içeriği doğru özetlemeli ve anlaşılır olmalıdır. Açıklama kullanıcının seçim yapmasını sağlayan gerçek bilgiyi vermelidir. Meta açıklamasını sahte vaatlerle doldurma.

Karakter ve etiket sınırlarını ilgili platformun güncel sözleşmesinden doğrula. Projenin daha kısa bir editoryal sınırı varsa bunu platform zorunluluğu diye anlatma. Aynı sınırı bütün platformlara uygulama.

Etiket önerisinde her terimin ürünle ilgisini değerlendirmek gerekir. Dil veya terim biçimi konusunda platforma özgü kural yoksa gereksiz karakter temizliğiyle anlamı bozma.

### 10.4 Teknik SEO

- Yayınlanması amaçlanan sayfanın durum kodunu, erişilebilirliğini ve işlenebilir içeriğini kontrol et.
- Canonical, yönlendirme ve indeksleme talimatlarının birbiriyle tutarlı olmasını sağla.
- Site haritasına uygun, indekslenmesi amaçlanan adresleri koy.
- Üye alanlarını, kişisel sonuçları, geçici dosyaları ve test ortamlarını istemeden aramaya açma.
- Başlık hiyerarşisini, mobil kullanılabilirliği, bağlantıları ve görsel alternatif metinlerini denetle. Dekoratif görselleri gereksiz açıklamalarla doldurma.
- Yapılandırılmış veriyi yalnızca sayfadaki gerçek ve ilgili bilgiye uygula; sahte yorum veya puan ekleme.
- Sayfa performansını kullanıcı ölçümleri ve uygun teknik araçlarla değerlendir. Hız puanını doğrudan sıralama garantisi olarak sunma.

`robots.txt` bir gizlilik veya erişim kontrolü değildir. Gizli veri kimlik doğrulama ve yetkilendirmeyle korunmalıdır. `noindex` talimatının okunabilmesi için arama motoru botunun sayfaya erişebilmesi gerekir; taramayı engelleyip indeks dışı kalmayı otomatik olarak varsayma.

### 10.5 Programatik içerik

Bir şablonla çok sayıda sayfa oluşturmak, her sayfanın faydalı olduğunu göstermez. Sayfaların özgün veri, gerçek karşılaştırma, açıklama veya kullanıcıya yarayan başka bir katkısı bulunmalıdır.

Yalnızca şehir, ürün adı veya anahtar kelime değiştirerek yüzlerce zayıf sayfa üretme. Veri kaynağı eksikse sayfayı uydurma bilgilerle tamamlayıp yayınlama. Önce küçük bir örnek grubu kalite, doğruluk ve tekrar açısından incele.

### 10.6 Taslak ve yayın ayrımı

Varsayılan içerik çıktısı, insanın değerlendirebildiği taslaktır. Bu taslakta kaynaklar, öneriler, belirsizlikler ve yayın öncesi kontroller yer almalıdır. Özellikle pazaryeri içeriklerinde yayın ve kayıt güncellemesi ayrıca yetkilendirilmelidir.

## 11. Görsel ve dijital varlık kalitesi

- Kaynak görseli, üretim dosyasını, önizlemeyi ve yayın görselini ayrı tut.
- Orijinal dosyanın üzerine habersizce yazma.
- Piksel boyutu, oran, renk, fiziksel ölçü veya dosya biçimi gereksinimini teslim amacına göre doğrula.
- Mockup, ürünün kullanımını anlaşılır göstermeli; gerçek üründe olmayan özellik vaat etmemelidir.
- Yapay üretilmiş sahneyi müşteri fotoğrafı veya gerçek teslimat kanıtı gibi sunma.
- Kullanım hakkı ve kişisel veri durumunu kontrol et.
- Gerektiğinde dosya özetiyle birebir tekrarı, benzerlik yöntemiyle yakın tekrarı incele. Benzerlik puanını tek başına telif veya özgünlük kanıtı sayma.

Ücretli üretimde sağlayıcıyı, tahmini maliyeti ve parti kapsamını belirle. Sağlayıcı değiştirmeden önce veri ve maliyet etkisini kontrol et. Yükleme başarısını yerel dosyanın varlığıyla karıştırma.

## 12. Geliştirme, test ve teslim

### 12.1 Küçük değişiklik, anlamlı doğrulama

Mevcut dil, çatı ve mimariyle uyumlu çalış. Yeni bağımlılığı ancak çözümü açıkça iyileştiriyorsa ekle. Testi yalnızca uygulamanın satırlarını tekrar etmek için yazma; kullanıcı davranışını veya önemli bir sınırı doğrula.

Hata düzeltirken mümkünse önce hatayı yeniden üret. Dar testten başla; risk gerektiriyorsa entegrasyon ve uçtan uca kontrolleri genişlet. Testleri veya güvenlik kontrollerini geçsin diye zayıflatma.

Özellikle otomasyonlarda şu durumları değerlendir:

- Aynı olay iki kez geldiğinde çift yan etki oluşmaması.
- İki çalışan aynı işi almaya çalıştığında tutarlı sahiplenme.
- Yazma isteğinin cevabı kaybolduğunda uzlaştırma.
- Eksik veri, geçersiz kimlik ve başka hesaba ait kayıt.
- Kota, bakiye, zaman aşımı ve servis kesintisi.
- Süreç yeniden başladığında yarım kalan işin kurtarılması.
- İptalin yalnızca ilgili iş ve hesap üzerinde etkili olması.

### 12.2 Eşzamanlı çalışma

Bağımsız inceleme veya test işleri paralel yapılabilir. Aynı dosya veya aynı dış hedef için tek sorumlu belirle. Alt görevler ana görevin erişim ve yayın yetkisini genişletmez.

Başka bir katkının özeti kanıtın yerine geçmez. Önemli bulguları mevcut kaynak ve testlerle doğrula; çelişkileri ana görevde çöz.

### 12.3 Yetkili yayın

Yayın yetkisi varsa hedef ortamın güncel ana kaynak sürümünü ve devam eden yayınları kontrol et. Aynı hedefteki işleri sıraya al. Başka bir yayının üzerine eski paket göndererek yeni değişiklikleri kaybetme.

Birleşik değişiklikleri kontrol et, uygun testleri çalıştır, yayınlanan sürümü doğrula ve etkilenen canlı akışı denetle. Push yapılması veya derleme tamamlanması tek başına canlı iyileşme kanıtı değildir.

Geri alma planı kodla beraber veri değişikliklerini ve dış sistemde gerçekleşmiş etkileri de hesaba katmalıdır. Kod sürümünü geri almak yapılmış bir ödemeyi veya gönderilmiş mesajı geri almaz.

### 12.4 Sonuç raporu

Teslim mesajı şu bilgileri içermelidir:

1. Ne değişti ve kullanıcıya etkisi ne?
2. Hangi kontroller gerçekten çalıştırıldı, sonuçları ne?
3. Hangi ortam veya akış doğrulandı?
4. Ne bekliyor veya doğrulanamadı?
5. Değişen dosya ya da çıktı nerede?

“Düzeltildi” ifadesini yalnızca destekleyen kanıt varsa kullan. “Yerelde doğrulandı; canlı yayın yapılmadı” gerektiğinde yeterince açık bir sonuçtur.

## 13. Ölçüm ve öğrenme

Her iyileştirme için ölçülecek sonucu önceden belirle. Teknik başarı oranı, çift işlem sayısı, işlem süresi ve maliyet; içerikte gösterim, tıklama ve dönüşüm ayrı ölçümlerdir.

SEO değişikliklerinde başlangıç durumunu, tarih aralığını, trafik kaynağını ve değişen alanları kaydet. Örneklem ve süre yetersizse kesin sonuç çıkarma. Aynı anda çok sayıda unsur değiştiyse etkiyi tek bir düzenlemeye bağlama.

Gösterimin artması satışın arttığını, korelasyon da tek başına nedenselliği göstermez. Test hipotezi yaz: “Başlık ürünün kullanımını daha açık anlatırsa ilgili sorgulardaki tıklama oranı artabilir.” Sonucu veriyle değerlendir; garanti diye sunma.

Kalıcı dersleri kısa proje kurallarına ekle. Geçici görev durumunu görev notunda tut. Müşteri kayıtları veya ham günlükleri kalıcı “öğrenme” malzemesi yapma.

## 14. Kopyalanabilir kontrol listesi

### Başlangıç

- [ ] Hedef, ortam ve kapsam belli.
- [ ] Proje talimatları ve mevcut değişiklikler incelendi.
- [ ] Dış işlem ve ücret yetkisi belli.
- [ ] Hassas veri kapsamı sınırlandırıldı.
- [ ] Başarı ölçütü tanımlandı.

### Uygulama

- [ ] Girdi ve hesap sahipliği sunucuda doğrulanıyor.
- [ ] Aynı olay ve eşzamanlı çalışma çift işlem üretmiyor.
- [ ] Zaman aşımı ve belirsiz dış sonuç için güvenli yol var.
- [ ] Deneme, kota, maliyet ve durdurma sınırları belli.
- [ ] Günlükler sır ve gereksiz kişisel veri içermiyor.
- [ ] Değişiklik mevcut çalışmayı koruyor.

### İçerik ve SEO

- [ ] Ürün vaadi bütün alanlarda tutarlı.
- [ ] Veri kaynakları ve belirsizlikler belirtilmiş.
- [ ] Platform sınırları güncel kaynaktan kontrol edilmiş.
- [ ] İçerik gerçek ihtiyaca cevap veriyor; hacim için çoğaltılmıyor.
- [ ] İndeksleme ve yapılandırılmış veri amacıyla uyumlu.
- [ ] Taslak ile yayın durumu açıkça ayrılmış.

### Teslim ve paylaşım

- [ ] İlgili testler ve gerekli kalite kontrolleri geçti.
- [ ] Son dosyalar ve değişiklikler gözden geçirildi.
- [ ] Gerçek hesap, müşteri, işlem, fiyat ve erişim verisi çıkarıldı.
- [ ] Örnekler sentetik; özel olayı yeniden tanımlatmıyor.
- [ ] Yerel sonuç ile dış sistem sonucu ayrı raporlandı.
- [ ] Doğrulanamayan kısımlar açıkça yazıldı.

## 15. Bu paketi kullanma

1. Bu rehberi oku ve kendi çalışma biçimine uygun ilkeleri seç.
2. `AGENTS.ornek.md` içindeki proje alanlarını kendi ortamında doldur. Komutları gerçekten doğrula; mevcut talimat dosyasının üzerine körlemesine yazma.
3. Codex projesinde uygun kısa kuralları mevcut `AGENTS.md` ile birleştir. Diğer araçlarda desteklenen yöntemi kontrol et.
4. İlk iş için `GOREV-SABLONU.md` kullan; küçük ve geri alınabilir bir görev seç.
5. Kritik kuralları yalnızca metinde bırakma: izin, veri doğrulama, işlem tekilliği ve testlerle uygula.
6. Tekrarlanan ihtiyacı ayrı bir prosedür veya skill olarak genişlet. Gereksiz ayar ve araç yığını kurma.

Bu paketi paylaşırken yalnızca temiz kopyasını paylaş. Kendi doldurduğun özel proje alanları, günlükler veya erişim ayarları aynı pakete eklenmemelidir.

## 16. Resmî başvuru kaynakları

Aşağıdaki belgeler, ürün davranışı ve SEO ilkelerini kontrol etmek için başvuru kaynaklarıdır. Belirli bir projedeki başarının kanıtı değildir. Platform kuralları değişebileceği için uygulama anında yeniden kontrol edilmelidir.

- [OpenAI: proje talimatları ve özelleştirme](https://developers.openai.com/codex/concepts/customization)
- [Google: yararlı, güvenilir ve insan odaklı içerik](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google: spam politikaları ve ölçekli içerik kötüye kullanımı](https://developers.google.com/search/docs/essentials/spam-policies)
- [Google: yapılandırılmış veri politikaları](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)

Bu rehberin amacı, geliştirilen aracın davranışını anlaşılır ve denetlenebilir kılmaktır. Kuralları projenin riskiyle orantılı uygula; gerçek sonuçları test ve gözlemle doğrula.
