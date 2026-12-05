# Güvenli AI Geliştirme ve Otomasyon Rehberi

Yapay zekâyla araç geliştirirken güvenli otomasyon, anlaşılır algoritmalar ve SEO açısından tutarlı içerik üretmek için Türkçe çalışma standardı.

Temel yaklaşım: **önce bağlamı anla, yetki sınırını belirle, mevcut işi koru, sonucu doğrula.**

## İçindekiler

- **[Ayrıntılı rehber](REHBER.md):** Gizlilik, yetki, API entegrasyonları, çift işlem önleme, hata sonrası kurtarma, maliyet sınırları, algoritma kuralları, SEO, test ve teslim.
- **[Proje talimatı şablonu](AGENTS.ornek.md):** Kendi projenize uyarlayabileceğiniz kısa kurallar.
- **[Görev şablonu](GOREV-SABLONU.md):** AI aracına iş tarif ederken hedef, kapsam, yetki ve kabul ölçütlerini belirleme.

## Başlangıç

1. Rehberi okuyun; projenizle ilgili kuralları seçin.
2. Proje talimatı şablonundaki alanları doldurun. Mevcut talimatlarınızı koruyarak birleştirin; dosyanın üzerine körlemesine yazmayın.
3. Codex kullanıyorsanız uygun kısa kuralları projenizin `AGENTS.md` dosyasına ekleyin. Başka araçlarda desteklenen talimat yöntemini kontrol edin.
4. Görev şablonuyla küçük, geri alınabilir bir iş tanımlayın.
5. Kritik kuralları erişim kontrolleri, işlem sınırları ve testlerle de uygulayın.

## Neyi esas alır?

- Eksik veriyi uydurmamak, doğrulanamayanı açıkça belirtmek.
- Aynı olay tekrar geldiğinde çift ödeme, kayıt veya dış işlem üretmemek.
- Yetkilendirilmiş işi tamamlamak; yeni yetkiyi varsaymamak.
- Sırları ve kişisel verileri koddan, istemlerden ve günlüklerden uzak tutmak.
- SEO'da gerçek kullanıcı ihtiyacını ve doğru ürün bilgisini esas almak.
- Taslak, yerel hazırlık, dış sisteme yazma ve canlı doğrulamayı ayırmak.

Bu içerik özel proje veya müşteri verileri yerine genelleştirilmiş yöntemler ve sentetik örnekler kullanır. SEO sıralama garantisi vermez. Markdown talimatları teknik güvenlik kontrollerinin yerine geçmez.

Resmî başvuru kaynakları ve ayrıntılı kontrol listeleri [rehberin sonunda](REHBER.md#16-resmî-başvuru-kaynakları) yer alır.
