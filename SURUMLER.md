# Sürüm notları

[Ana dizin](README.md)

## 2.2 — Etsy Personal/Seller API için kapsam elemesi

- Önceki 50 ders, uygulanabilir çekirdek/ifadesi düzeltilen/kapsam dışı olarak eşlendi.
- Güncel Seller App, mevcut Personal App ve Commercial Access ayrımı resmî kaynaklarla açıklandı.
- Harici ödeme, yerel muhasebe, hosting/deploy ve genel veri tabanı işleri Etsy API çekirdeğinden ayrıldı.
- C2PA kaldırma zorunlu varsayılan olmaktan çıkarıldı; ayrı talep gerektiren yerel dosya işlemi olarak tutuldu.
- API-key düzeyinde QPS/QPD, kayan 24 saat, OAuth ve izinli mağaza kontrolü netleştirildi.
- Genel erişimin scraping, API içerikli analitik/AI veya harici müşteri bildirimi için gerekli özel yazılı izin yerine geçmediği açıklandı.
- Ayrı Etsy profil JSON'u eklendi; gerçek hesap veya uygulama onayı doğrulandığı iddia edilmedi.

## 2.1 — Hesap, duplicate, istek yoğunluğu ve C2PA

- ChatGPT dahili tarayıcısında mağaza ve hesap operasyonu yapmama kuralı.
- Aynı bağlantı hedefinde ikinci aktif hesap bağını engelleme; aynı hesabın tekrarını mevcut bağda işleme.
- Mevcut taslak/ilan ve yayın geçmişiyle duplicate ilan önleme; belirsiz create sonucunu önce uzlaştırma.
- UI/cron/worker için ortak kota, 429 beklemesi, sınırlı backoff/jitter ve terminal polling'i durdurma.
- Orijinali koruyarak fotoğrafın yükleme kopyasındaki gömülü C2PA bloğunu kaldırma; son dosyada yokluk ve görüntü korunumu kontrolü.
- Değişen dosya hash'ini ayrı türev kabul kaydına bağlama.
- İşlem profili, görsel manifesti, görev/kabul listesi ve yeni yükleme öncesi şablonuna bu kontrollerin eklenmesi.

## 2.0 — Uygulama sözleşmeleri ve niş senaryolar

Temel rehber, proje talimatı ve görev metni korunarak ayrıntılı modüller eklendi. İlk sürümün genel ilkeleri; belirli hata ve operasyon sınırlarında uygulanabilecek sözleşmelere genişletildi.

- Referans, tasarım tarifi ve artwork için farklı tekillik kapsamları.
- Dokunulmamış referans değiştirme ile oluşmuş kaynağın revizyon kurtarmasının ayrılması.
- Dosyanın tam içeriğine ve politika sürümüne bağlı kaynak/mockup onayı.
- Ücretli inceleme/üretim belirsizliği ve ömür boyu kurtarma sayaçları.
- Yeni görsel üretmeden kısmi dış yüklemeye devam etme; kayıp taslak için açık ikame.
- Sipariş satırı/denemesi, iptali koruyan sync ve sabit tarihsel parti.
- Tam/kısmi iade, görünür audit satırı, hariç toplamlar ve bilinmeyen fatura dağılımı.
- Malzeme/ölçü fiyatı, numune, tarihsel snapshot ve sunucuda minimumlar.
- Taşıyıcı politikasını otomatik seçimde de uygulama; mevcut etiket ve takip bağını koruma.
- Fiziksel kesim sınırı, ayrı tam orijinal ve tek sayfalık tedarikçi formu.
- Lease/fencing, dış sonuç uzlaştırma ve çökme pencereleri.
- Trigger/migration bağımlılığı ve ortak hedefte yayın sıralama.
- Birincil başarı/ikincil yenileme hatası, hesap bağlamı ve form odağı.
- Ödeme linki, webhook ve erişim hakkının birlikte kontrol edilmesi.
- Sentetik veriyle paylaşım, yayın metadata'sı ve temiz görev devri.
- Uyarlanabilir JSON profilleri, manifestler ve operasyon kayıt şablonları.

Bu değişiklikler çalışan bir entegrasyon veya yapılmış test iddiası değildir. Kabul senaryoları ve boş şablonlar, gerçek projeye uyarlanacak tasarım materyalidir.

## 1.0 — Temel çalışma çerçevesi

Güvenli AI geliştirme, otomasyon ve SEO için genel rehber; kısa proje kuralları ve görev şablonu yayınlandı.
