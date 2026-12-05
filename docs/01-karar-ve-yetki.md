# 01 — Görevden işlem yetkisine: ne zaman ilerlenir, ne zaman durulur?

[Ana dizin](../README.md)

Bu modül, bir AI aracının kullanıcının istediği işi tamamlamasını ve kapsam dışına çıkmamasını birlikte ele alır. Bir izin matrisi olmadan “otonom çalış” talimatı, yanlış hesaba yazma veya gereksiz onay döngüsü doğurabilir. Buradaki alanlar tasarım önerisidir; gerçek sistem erişimi içermez.

## 1. İsteği işlem sözleşmesine dönüştür

Bir görevde şu altı şeyi birbirinden ayır:

1. **Sonuç:** Kullanıcı neyi yapabilir hale gelecek?
2. **Hedef:** Hangi proje, hesap, mağaza, kayıt ve ortam?
3. **Yapılabilir işlemler:** Okuma, yerel dosya düzenleme, test, dış yazma, ücret, yayın.
4. **Sınırlar:** Korunacak veriler, değiştirilmeyecek ürünler, maliyet ve zaman sınırı.
5. **Kanıt:** Tamamlandığı hangi gözlemle anlaşılacak?
6. **Kurtarma:** Yanlış veya belirsiz sonuçta nasıl durulacak?

Hedef birden fazla hesaba uyabiliyorsa isim benzerliği üzerinden karar verme. Bir takip numarası, dosya adı veya tutar tek başına hedef kimliği değildir. Buna karşılık kullanıcı aynı hesabı ve aynı işlemi daha önce açıkça yetkilendirdiyse rutin her adımda yeniden sormak gerekmez.

## 2. İşlem sınıfları

| İşlem | Gereken kapsam | Yanlış çıkarım |
|---|---|---|
| Yerel kodu inceleme | İstenen görevle ilgili dosyalar | “Bütün diski tarayabilirim” |
| Hata düzeltme | İlgili davranış ve testler | “Canlı yayına da geçebilirim” |
| İlan taslağı hazırlama | Metin, görsel planı, kontrol listesi | “Pazaryerindeki taslağı oluşturabilirim” |
| Dış hesapta değişiklik | Belirli hesap, kaynak ve işlem | “Bağlı tüm hesaplarda aynı yetki var” |
| Ücretli üretim | Sağlayıcı, adet/kapsam ve bütçe | “İlk sağlayıcı hata verdi; başkasına ücret ödeyebilirim” |
| Yayın | Hedef, dal/sürüm ve ortam | “Herhangi bir mevcut paketi göndermek yeterli” |

Bir API anahtarının dosyada bulunması kullanıcı niyetinin kanıtı değildir. Uygulama rolü de görev yetkisini genişletmez: teknik olarak mümkün bir işlem görev dışında kalabilir.

## 3. Gereksiz soru döngüsünü önle

Karar vermeden önce konuşmada zaten bulunan yetkiyi kontrol et. Kullanıcı “bu değişikliği public depoya yükle” dediyse ilgili dosyaları incelemek, paylaşım için giriş sayfası hazırlamak ve o depoya yazmak kapsam içindedir. Aynı isteği her dosya için yeniden onaylatmak gerekmez. Ancak bu, başka bir hesabı bağlamayı veya ücretli dağıtım açmayı kapsamaz.

Eksik bir seçim için şu sırayı kullan:

- Mevcut proje kuralı cevabı veriyorsa uygula.
- İki seçenek de geri alınabilir ve sonucu aynıysa mevcut örüntüyü izle.
- Cevap veri kaybı, maliyet, alıcı, gizlilik veya canlı davranışı değiştiriyorsa netleştir.
- Cevap beklenirken bağımsız inceleme ve yerel hazırlığı sürdür.

Onay gerekiyorsa kullanıcının değerlendirebileceği somut çıktı hazır olsun: değişen dosyalar, hedef, maliyet etkisi, doğrulama ve kalan risk. Henüz incelenmemiş belirsiz bir plan için son adım onayı isteme.

## 4. İki farklı durma nedeni

**Yetki sınırı:** Kullanıcının vermediği dış işlem veya ücret yetkisi gerekiyor. Bağımsız hazırlık tamamlanır; ilgili işlem yapılmaz.

**Kanıt sınırı:** İşlemin sonucu belirsizdir. Örneğin ödeme isteğine cevap gelmemiştir. Kullanıcı işlemi yetkilendirmiş olsa da ikinci ödeme başlatılmaz; önce sonuç uzlaştırılır. Kullanıcı onayı veri belirsizliğini kendiliğinden çözmez.

Bu ayrım arayüzde de görünmelidir. “Onay bekliyor” ile “sağlayıcı sonucu araştırılıyor” aynı durum değildir; aynı “yeniden dene” düğmesiyle çözülmemelidir.

## 5. Kapsam matrisi

Birden fazla proje veya ortam için “hepsi” gibi geniş isteklerde görünür bir liste oluştur. Kapsam içinde oldukları halde erişilemeyen hedefleri atlama; “erişilemedi” olarak bırak. Geçmişte bir ortamın sağlıklı olması diğerinin durumunu kanıtlamaz.

Örnek satır alanları: `hedef_turu`, `ortam`, `okuma_yetkisi`, `yazma_yetkisi`, `son_gozlem`, `kanit_durumu`, `sonraki_adim`. Gerçek erişim bilgisi veya sır bu tabloya yazılmaz.

## 6. Hata senaryoları

| Durum | Güvenli davranış |
|---|---|
| “Düzelt” dendi, yayın izni yok | Düzelt, ilgili kontrolleri tamamla, yerel sonuç olarak bildir |
| Yayın zaten açıkça istendi | Güncel hedefi ve diğer yayınları kontrol et; aynı yetkiyi tekrar isteme |
| Kayıt iki mağazada benzer görünüyor | Hesap+mağaza+kayıt bağını netleştir; tahmini ilişki yazma |
| Bir işlem çalıştı, sonraki liste yenilemesi başarısız | İlk işlemin sonucunu koru; liste yenilemesini ayrı kurtar |
| Sağlayıcı değişimi gerekli görünüyor | Mevcut yetkinin yeni veri aktarımı ve maliyeti kapsayıp kapsamadığını kontrol et |
| Kullanıcı yalnızca taslak istedi | Dış sistemde taslak oluşturmayı bile ayrı dış yazma olarak değerlendir |

## 7. Kabul kontrolleri

- [ ] Aynı yetki tekrar tekrar sorulmuyor.
- [ ] Hedef kimliği yazma işleminden önce doğrulanıyor.
- [ ] İnceleme, taslak, yayın ve ücret birbirine karıştırılmıyor.
- [ ] Bağımsız hazırlık, cevap beklenirken gereksizce durmuyor.
- [ ] Belirsiz dış sonuç yeni işlem yetkisi gibi yorumlanmıyor.
- [ ] Rapor tüm kapsamı ve erişilemeyen hedefleri gösteriyor.

## Dar görev metni

> İstenen iş için sonuç, hedef, işlem yetkisi ve kabul kanıtını çıkar. Önceden verilmiş yetkiyi kullan; eksik kritik hedefi tahmin etme. Yerel hazırlığı ve testleri tamamla. Gerekirse yalnızca henüz yetkilendirilmemiş somut son işlem için net bir karar iste. Belirsiz dış sonucu yeni bir işlem başlatarak çözmeye çalışma.
