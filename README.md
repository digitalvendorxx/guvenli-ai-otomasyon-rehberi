# Güvenli AI Geliştirme ve Otomasyon Çalışma Sistemi

**Sürüm 2.2 — 25 uygulama modülü, 10 uyarlama şablonu ve Etsy için ayıklanmış profil.**

**Etsy Personal/Seller API kullanımı için başlangıç: [ayıklanmış Etsy profili](ETSY-PERSONAL-API.md).** Bu profil, genel derslerden kapsam dışı olanları çıkarır; güncel erişim türleri, OAuth, anahtar düzeyinde kota ve veri kullanım kısıtlarını kaynaklarıyla açıklar. Aşağıdaki genel modüller kendiliğinden Etsy izin veya zorunluluğu sayılmaz. C2PA kaldırma Etsy profilinin zorunlu adımı değildir.

AI ile araç, pazaryeri içerik sistemi ve operasyon otomasyonu geliştirenler için Türkçe çalışma standardı. Odak; aynı işi iki kez yapmamak, belirsiz dış sonuçta ücretli döngüye girmemek, yanlış hesaba yazmamak ve sonucu doğrulamadan tamamlandı dememektir.

Bu set, uzun süreli geliştirme ve operasyon kararlarından genelleştirilmiş bir yöntemdir. Özel konuşma dökümü veya müşteri verisi içermez. Gerçek hesaplar, siparişler, fiyatlar, ticari anlaşmalar ve iç altyapı ayrıntıları paylaşılmaz. Örnekler sentetik veya boş şablondur. Teknik tamamlamalar, geçmişte birebir verilmiş kullanıcı talimatlarının alıntısı olarak sunulmaz.

## İlk okuyuş

1. Genel yaklaşım için [temel rehberi](REHBER.md) okuyun.
2. İşinize uygun modülleri aşağıdan seçin; bütün seti her göreve yüklemeniz gerekmez.
3. [Proje talimatını](AGENTS.ornek.md) kendi yapınıza uyarlayın. Mevcut proje talimatının üzerine körlemesine yazmayın.
4. [Görev şablonuyla](GOREV-SABLONU.md) hedefi, yetkiyi ve kabul ölçütünü belirtin.
5. Kritik kuralları uygulama yetkileri, veri tabanı kısıtları ve testlerle de güvenceye alın.

Markdown kuralları ve örnek JSON dosyaları erişim kontrolünü kendiliğinden uygulamaz; bir araçta otomatik çalışan config değildir. Gerçek uygulamanın bu sözleşmeleri doğrulaması ve yürütmesi gerekir. SEO önerileri sıralama garantisi veya gizli algoritma bilgisi değildir.

## Uygulama modülleri

| Modül | Somut olarak ele aldığı konu |
|---|---|
| [01 — Karar ve yetki](docs/01-karar-ve-yetki.md) | Verilmiş yetkiyle ilerleme, kritik eksikte durma, hedef/işlem/ortam ayrımı |
| [02 — Araştırma ve kanıt](docs/02-arastirma-ve-kanit.md) | Arama sonucundan davranış iddiasına geçmeme, sürüm ve kaynak doğrulama, eğitim içeriği erişimi |
| [03 — Pazaryeri SEO ve etiketler](docs/03-pazaryeri-seo-ve-etiketler.md) | Kaynak terimleri koruma, gerekçeli ikame, teklif tutarlılığı, gerçek veri ve bilinmeyen ayrımı |
| [04 — Referanstan özgün tasarım](docs/04-referanstan-ozgun-tasarim.md) | Sahip kapsamlı referans; ortak havuzda tarif/artwork tekilliği; referans ve kaynak revizyonunun ayrılması |
| [05 — Görsel kalite ve mockup](docs/05-gorsel-kalite-ve-mockup.md) | Tam dosyaya bağlı onay, bütün sahnelerde aynı artwork, fiziksel ölçek, galeri rolleri |
| [06 — Baskı, kesim ve tedarikçi dosyaları](docs/06-baski-kesim-ve-tedarikci-dosyalari.md) | Kesim yoluna göre bitmiş ölçü, renk payı/bleed, tam orijinal ve ayrı tek sayfalık form |
| [07 — Sipariş kimliği ve durumlar](docs/07-siparis-kimligi-ve-durumlar.md) | Hesap/mağaza/satır/deneme bağları, iptali diriltmeyen sync, ikame ve sabit export partisi |
| [08 — Finans, iade ve mutabakat](docs/08-finans-iade-ve-mutabakat.md) | Kısmi/tam iade, görünür iptal geçmişi, toplamlar/CSV, bilinmeyen ortak gider dağılımı |
| [09 — Fiyatlandırma ve birimler](docs/09-fiyatlandirma-ve-birimler.md) | Malzeme+ölçü fiyatı, numune hesabı, sunucuda minimumlar, teklif ve tarihsel snapshot |
| [10 — Kargo ve takip](docs/10-kargo-ve-takip.md) | Yasaklı taşıyıcı politikası, otomatik seçim, belirsiz satın alma, etiket koruma, takip sahipliği |
| [11 — Kuyruk ve işçi](docs/11-kuyruk-idempotency-ve-isci.md) | Mantıksal iş/deneme/dış etki kimliği, lease, fencing, outbox ve çökme pencereleri |
| [12 — Sağlayıcı hatası ve maliyet](docs/12-saglayici-hatalari-ve-maliyet.md) | Kesin ret/belirsiz sonuç, üretim/inceleme ücreti, sabit sağlayıcı, ömür boyu kurtarma sınırı |
| [13 — Yarım kalan yayın kurtarma](docs/13-yarim-kalan-yayin-kurtarma.md) | Kayıtlı kaynakla eksik yüklemeyi tamamlama, kayıp taslak için açık ve tekil ikame |
| [14 — Veri tabanı ve migration](docs/14-veritabani-ve-migrasyon.md) | Kilit kanıtı, işçi hatası ayrımı, trigger bağımlılığı, migration yarışı, şema kontrolü |
| [15 — Eşzamanlı geliştirme ve yayın](docs/15-eszamanli-gelistirme-ve-release.md) | Güncel uzak sürüm, ortak hedefte sıralama, web/worker ayrımı, gerçek yayın kanıtı |
| [16 — Ürün akışı ve geri bildirim](docs/16-urun-akislari-ve-dogru-geribildirim.md) | Satırda mağaza, form odağı, birincil başarı ile ikincil yenileme hatasını ayırma |
| [17 — Güvenlik ve veri sızıntısı](docs/17-guvenlik-ve-veri-sizintisi.md) | Yeniden tanımlanabilirlik, public dosya izin listesi, prompt injection, log ve metadata |
| [18 — Ajan, hafıza ve görev devri](docs/18-ajan-hafiza-ve-handoff.md) | Kalıcı kural/geçici durum ayrımı, dosya sahipliği, kanıta dayalı temiz handoff |
| [19 — Kabul senaryoları](docs/19-kabul-testleri-ve-senaryolar.md) | Çift işlem, dosya onayı, kısmi yükleme, iade, kargo, migration ve yayın kontrolleri |
| [20 — Ödeme, webhook ve erişim](docs/20-odeme-webhook-ve-erisim.md) | Linkin doğruluğu ve erişimin verilmesi arasındaki sözleşme, tekrar olaylar |
| [21 — Oturum ve entegrasyon](docs/21-oturum-erisim-ve-entegrasyon-sozlesmesi.md) | Mevcut auth'u anlamadan servis değiştirmeme, hesap/scope/sahiplik, istemci geçişi |
| [22 — Tarayıcı ve hesap bağlantısı](docs/22-tarayici-ve-hesap-baglantisi.md) | ChatGPT tarayıcısında hesap operasyonu yapmama, aynı hedefte tek aktif hesap bağı |
| [23 — Duplicate ilan önleme](docs/23-duplicate-ilan-onleme.md) | Yeni ilan öncesi mevcut dış kimlik, taslak/ilan envanteri ve belirsiz create uzlaştırması |
| [24 — İstek kotası ve yoğunluk](docs/24-istek-kotasi-ve-yogunluk.md) | Süreçler arası ortak hız/eşzamanlılık, 429 cooldown, sınırlı retry, terminal polling |
| [25 — C2PA ve fotoğraf metadata](docs/25-c2pa-ve-fotograf-metadata.md) | Orijinali koruyup yükleme kopyasında gömülü C2PA kaldırma, son dosya ve türev hash kabulü |

Modüller; veri alanları, değişmezler, karar tabloları, hata/kurtarma senaryoları, kabul kontrolleri ve dar görev metinleri içerir.

## İşe göre kısa okuma yolları

- **Yeni bir otomasyon:** 01 → 11 → 12 → 17 → 19.
- **Referanstan özgün ürün üretimi:** 03 → 04 → 05 → 12; dış yazma yetkisi varsa 13.
- **Baskı/tedarikçi hazırlığı:** 06 → 07 → 10; mevcut sipariş üzerinde dosya değiştirme sınırını koruyun.
- **Finans veya fiyat aracı:** 07 → 08 → 09 → 19.
- **İşler takılıyor:** 02 → 11 → 12 → 14; kilit teşhisini kanıta bağlayın.
- **Yarım kalan yükleme:** 05 → 12 → 13; kaynak üretimini yeniden başlatmayın.
- **Ödeme linki veya paket erişimi:** 20 → 21 → 11.
- **Birden fazla geliştirici ve canlı hedef:** 01 → 15 → 18 → 19.
- **Kendi yöntemini özel verisiz paylaşma:** 17 → 18; temiz dosya izin listesi kullanın.
- **Hesap bağlama ve ilan yükleme:** 22 → 23 → 24; tek aktif bağı, mevcut ilanı ve ortak kotayı doğrulayın.
- **Fotoğraf yükleme kopyası hazırlama:** 05 → 25 → yükleme öncesi kontrol; orijinali ve kaynak onayını koruyun.

## Uyarlama şablonları

| Şablon | Kullanımı |
|---|---|
| [Operasyon profili — JSON](sablonlar/operasyon-profili.ornek.json) | Yetki, sağlayıcı, bütçe, tekillik, kargo ve içerik politikaları |
| [Görsel teslim manifesti — JSON](sablonlar/gorsel-teslim-manifesti.ornek.json) | Kaynak, türev, onay, fiziksel ölçü, belge rolleri ve doğrulama bağları |
| [Sipariş/üretim devri](sablonlar/siparis-handoff.md) | Deneme, fiyat snapshot'ı, dosyalar, yükleme ve dış doğrulama ayrımı |
| [SEO değişiklik defteri](sablonlar/etiket-degisiklik-defteri.md) | Korunan/çıkarılan/önerilen terimleri gerekçeleriyle izleme |
| [Hata ve kurtarma kaydı](sablonlar/hata-ve-kurtarma-kaydi.md) | İlk hata, belirsiz sonuç, korunacak kaynak ve izinli devam adımı |
| [Yayın kontrolü](sablonlar/release-kontrolu.md) | Uzak kaynak, paket, çalışan sürüm, migration ve canlı davranış kanıtı |
| [Görev devri](sablonlar/gorev-devri.md) | Teşhis, uygulama, yerel kontrol ve dış doğrulamayı ayrı aktarma |
| [Tedarikçi dosya profili](sablonlar/tedarikci-dosya-profili.md) | Ölçü/tolerans, kesim, belge sayfa rolü ve mevcut etiket gereksinimleri |
| [Yükleme öncesi kontrol](sablonlar/yukleme-oncesi-kontrol.md) | Tarayıcı/hesap, duplicate, ortak kota, C2PA ve fotoğraf türevi kabul kapısı |
| [Etsy Personal/Seller API profili](sablonlar/etsy-personal-api-profili.ornek.json) | Gerçek erişim türü/mağaza/scope doğrulaması, API-key kotası ve varsayılan kapalı özel veri kullanımları |

Boş veya null alanlar tamamlanmış bilgi değildir. Özellikle hedef, bütçe ve izin alanları doldurulmadan bunlara bağlı dış işlem başlatılmaz. Şablonların gerçek verilerle doldurulmuş özel kopyalarını bu depoya geri koymayın.

## Sınırlar ve kaynaklar

Bu bir otomatik yayın botu, çalışan servis veya hazır güvenlik garantisi değildir. İnsan incelemesi, açık yetki ve uygulamada zorlanan kurallar gerektirir. Bir metinde “onaylı” yazması gerçek onay kanıtı oluşturmaz.

Genel SEO ve araç davranışı için resmî başvuru kaynakları [temel rehberin kaynaklar bölümünde](REHBER.md#16-resmî-başvuru-kaynakları) bulunur. Platform sınırları ve sağlayıcı sözleşmeleri uygulama anında yeniden doğrulanmalıdır. Modüllerdeki özel politika örnekleri evrensel platform zorunluluğu olarak yorumlanmamalıdır.

Genişleme özeti: [sürüm notları](SURUMLER.md).
