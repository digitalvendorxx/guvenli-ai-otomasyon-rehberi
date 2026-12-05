# 14 — Veri tabanı teşhisi, şema geçişi ve canlı bütünlük

[Ana dizin](../README.md)

Bu modül özellikle gömülü veri tabanları ve çok süreçli uygulamalarda teşhis ile şema değişikliğini ele alır. Her komutun kullanılan motor ve sürüm için doğrulanması gerekir. Burada gerçek veri tabanı yolları, tablolar veya geçmiş arıza kayıtları bulunmaz.

## 1. Hata sayısını kök nedene dönüştürme

“İşler başarısız” gözlemi bir veri tabanı kilidi teşhisi değildir. Kalıcı hata kodu, zaman, sorgu aşaması, işçi durumu ve dış servis sonucu birlikte incelenir. Büyük dosya, büyük WAL veya yüksek kuyruk yaşı araştırma sinyalidir; tek başına engelleyen kilit kanıtı değildir.

Günlükteki örneğin süresini ve kapsadığı süreci kaydet. İşçi ayrı süreçteyse web sunucusunun sağlıklı olması onu doğrulamaz. İnceleme sırasında dağıtım değişmişse yeni çalışan sürümde kritik sorguları yeniden çalıştır.

## 2. Teşhis sırası

1. Doğru ortam, çalışan sürüm ve gerçek kalıcı depolama hedefini doğrula.
2. Salt okunur bütünlük kontrolünü uygun araçla yap.
3. Hata kodlarını uygulama iş durumlarıyla ilişkilendir.
4. İşlem sürelerini, kilit beklemelerini ve uzun transaction'ları değerlendir.
5. İlgili indeks, sorgu planı ve yazma yoğunluğunu kontrol et.
6. Dış API beklemesinin transaction içinde tutulup tutulmadığını araştır.
7. Kanıtlanan nedene dar düzeltme uygula.

Veri tabanını kopyalarken aktif WAL veya motorun tutarlılık mekanizmasını göz ardı etme. Yalnızca ana dosyayı taşımak tutarlı yedek elde edildiğini göstermeyebilir. Seçilen motorun desteklediği snapshot/backup yöntemini kullan.

## 3. Busy timeout, WAL ve checkpoint neyi çözmez?

Bekleme süresini artırmak sorunu daha geç görünür hale getirebilir. Transaction gereksiz uzunsa önce nedenini düzelt. WAL okuma/yazma davranışını değiştirebilir; sınırsız eşzamanlı yazma garantisi değildir.

Checkpoint bakımının gerekliliği iş yüküne, açık okuyuculara ve disk koşullarına bağlıdır. Büyük dosyayı gördüğün için canlıda rastgele checkpoint, vacuum veya dosya silme çalıştırma. Bakımın duraklatma, disk alanı ve yedek gereksinimini değerlendir.

## 4. Tablo değiştirmek yalnızca tabloyu değiştirmek değildir

Bir tabloyu kopyala-yeniden adlandır yaklaşımıyla değiştirmeden önce bağımlılık haritasını çıkar:

- Foreign key bağları ve silme/güncelleme davranışı.
- Trigger'lar ve onların başvurduğu tablolar.
- View'lar, indeksler, unique ve check kısıtları.
- Migration ledger ve uygulamanın beklediği şema sürümü.
- Eski ve yeni uygulama süreçlerinin aynı anda erişme olasılığı.

Bir tablo adı migration sonunda geri gelse bile aradaki DDL adımları ve bağımlılıklar motorun kurallarına göre hata doğurabilir. Gerekirse bağımlı trigger'ları kontrollü kaldır, tablo geçişini tamamla ve aynı korumaları yeniden kur. “Uygulama açıldı” diyerek trigger'ın geri geldiğini varsayma.

## 5. İki süreç aynı migration'ı çalıştırırsa

Şema geçişlerini tek bir yetkili yürütücü veya uygun kilit mekanizmasıyla sıraya al. Aynı migration kaydı iki kez eklenmeye çalışıyorsa benzersizlik hatasını gizlemek yeterli değildir. İlk işlem gerçekten bitti mi, şema ve ledger uyuşuyor mu, kısmi değişiklik kaldı mı kontrol et.

Başarısız migration'ı geçmişten silip yeniden numaralandırmak canlı gerçeği düzeltmez. Özellikle bazı ortamlarda uygulanmış bir dosyayı değiştiriyorsan checksum ve sürüm politikasını gözet; gerekirse düzeltici yeni migration tasarla. Bu tercih motorun işlem desteğine ve mevcut dağıtım modeline bağlıdır.

## 6. Canlı doğrulama sözleşmesi

| Kontrol | Neyi doğrular? |
|---|---|
| Migration ledger | Beklenen geçişler kayıtlı mı? |
| Şema nesneleri | Tablo, indeks, trigger ve view gerçekten var mı? |
| Referans bütünlüğü | Foreign key ve ilgili iş kuralları tutarlı mı? |
| Veri kontrolü | Satırların anlamlı alanları ve korunması beklenen değerler doğru mu? |
| Uygulama davranışı | Etkilenen okuma/yazma yolu yeni şemayla çalışıyor mu? |
| Dağıtım kimliği | Kontrol edilen süreç amaçlanan sürüm mü? |

Bir durum panelinde “başarılı” yazması bu kontrollerin toplamı değildir. Süreç çalışıyor olabilir ama migration engeli nedeniyle ilgili route hata verebilir.

## 7. Hata ve kurtarma örnekleri

- **Tablo geçişinden sonra endpoint hata veriyor:** Önce bağımlı trigger/view ve gerçek hata kodunu kontrol et. Veri tabanını sıfırlamak ilk çözüm değildir.
- **Ledger'da tekrar anahtarı hatası:** Birden fazla başlangıç sürecini ve migration sahipliğini araştır. Körlemesine migration satırını silme.
- **Yerel bütünlük kontrolü geçti:** Canlı veri tabanı için aynı sonucu iddia etme.
- **İşçi timeout aldı:** Lease hâlâ geçerli olabilir. DB kilidi diye bütün iş claim'lerini boşaltma.
- **Bakım sonrası dosya küçüldü:** İş akışının düzeldiğini ayrıca doğrula; boyut tek başarı ölçütü değildir.

## Kabul kontrolleri ve dar görev

- [ ] Başlangıçtaki veriler ve iş kuralları korunuyor.
- [ ] Trigger ve indeks bağımlılıkları test ediliyor.
- [ ] Eşzamanlı başlatmada tek migration yürütücüsü var.
- [ ] Yedek alınmışsa geri yükleme yolu ve tutarlılığı değerlendiriliyor.
- [ ] Başarı raporu ledger, şema ve etkilenen davranışla destekleniyor.

> Önce güncel çalışan hedefte hatayı ve kalıcı iş durumunu doğrula. Kilit kanıtı ile işçi/API hatalarını ayır. Şema değişikliği gerekiyorsa bağımlılıkları çıkar, migration yarışını kontrol et, ilgili regresyonu çalıştır. Yetkili yayından sonra gerçek şema nesnelerini ve etkilenen uygulama akışını yeniden doğrula.
