# 15 — Eşzamanlı geliştirme, ortak hedef ve yayın doğrulaması

[Ana dizin](../README.md)

Farklı görevlerin aynı servis veya siteye çıktığı ortamda asıl tehlike yalnızca merge çatışması değildir. Eski bir çalışma kopyasından üretilmiş paket, daha yeni yayının değişikliklerini sessizce kaybettirebilir. Bu modül hedefe göre sıralama ve kanıt zincirini açıklar.

## 1. Önce çalışma ağacını koru

İlgili checkout'ta hangi değişikliklerin sana ait olduğunu belirle. Kullanıcının ilgisiz değişikliklerini stash, reset veya silme işlemiyle ortadan kaldırma. Ayrı çalışma alanı gerekiyorsa kapsamı temiz ve bilinen bir temele bağla; yalnızca klasör adına güvenme.

Bağımsız incelemeler paralel yürüyebilir. Aynı dosya alanında bir yazarı, aynı canlı hedefte tek yayın sorumlusunu belirle. Bir alt görevin tamamlanması tüm birleşik değişikliğin test edildiği anlamına gelmez.

## 2. Dört sürümü kaydet

- Çalışmanın başladığı temel sürüm.
- Hedefin güncel kanonik uzak sürümü.
- Yayınlanacak birleşik kaynak sürümü ve üretilen paket.
- Canlıda gerçekten çalışan sürüm.

Bu değerlerin aynı olması her zaman gerekmez; aralarındaki ilişki kanıtlanmalıdır. Yerel son commit canlıdaki son commit değildir. Build çıktısı varsa hangi kaynak ve ayar profiliyle üretildiği belli olmalıdır; erişim anahtarı gibi hassas ayar değerleri kayda yazılmaz.

## 3. Ortak hedefte karar tablosu

| Durum | Yapılacak işlem |
|---|---|
| Uzak dal ilerledi | Yeni değişiklikleri incele, kendi işini güncel temele ekle |
| Aynı hedefte dağıtım sürüyor | Birleşik yayın koordine et veya bitmesini bekle |
| Farklı servisler aynı depoda | Hangi dosyanın hangi servisi tetiklediğini doğrula |
| Panel ayarı repo dosyasıyla çelişiyor | Gerçek etkili build/start ayarını doğrula |
| Yayın insan onayı bekliyor | Durumu bildir; başka kimlik bağlayarak sınırı aşma |
| Eski yerel bundle hazır | Güncel birleşik kaynakla yeniden üret ve kontrol et |

“Üzerine ekle” kuralı her değişikliği körlemesine merge et demek değildir. Çatışan davranışları uzlaştır, birleşik kabul ölçütlerini test et. Başka görevin düzeltmesini kaybeden başarılı build kabul edilmez.

## 4. Kanonik yolu kullan

Projenin normal yayın yolu dal tetikleyicisi, workflow veya platform bağlantısı olabilir. Hızlı göründüğü için farklı bir CLI yayın yoluna geçmek build ayarlarını, çevre değişkenlerini ve izlenebilirliği değiştirebilir. Mevcut yolun gerçekten ne yaptığı kaynaktan ve etkili servis ayarlarından anlaşılmalıdır.

Web, cron ve worker farklı başlatma komutları kullanabilir. Yalnızca web servisi yeni sürüme geçti diye arka plan işinin de geçtiğini varsayma. Watch path veya monorepo sınırı nedeniyle bazı servisler tetiklenmeyebilir.

## 5. Yayın sonrası kanıt zinciri

1. Uzak kaynak sürümü amaçlanan değişikliği içeriyor.
2. Hedef için beklenen dağıtım gerçekten oluşturulmuş.
3. Build ve migration sonuçları uygun.
4. Amaçlanan sürüm terminal başarılı durumda çalışıyor.
5. Runtime günlüklerinde ilgili başlangıç veya işlem hatası yok.
6. Etkilenen canlı davranış izinli yöntemle doğrulanmış.

Her adımın kapsamı farklıdır. Sağlık cevabı, iş mantığını; workflow başarısı, ödeme veya üretim akışını tek başına doğrulamaz. Canlı testin ücret veya gerçek yan etki doğurması gerekiyorsa bu etki ayrıca görev yetkisine uymalıdır.

## 6. Statik dosya ve önbellek tuzakları

Bir asset'in eski yerel hash'li adıyla canlıda arama yapmak yanlış negatif üretebilir. Gerçek yayınlanan HTML veya build manifestindeki dosya adını kullan. CDN önbelleği, service worker ve eski sekme farklı sürümleri gösterebilir; hangi katmanı kontrol ettiğini belirt.

İçeriğin yenilenmesi için cache ayarını gelişigüzel gevşetme. Sürümle dosya adı üretimi, cache invalidation ve HTML/paket uyumu proje örüntüsüne göre incelenmelidir.

## 7. Geri alma ve düzeltici yayın

Geri alma yalnızca kodu etkileyebilir; veri migration'ı, dış ödeme veya oluşturulmuş kayıt geri dönmeyebilir. Önceki kodun yeni şemayla uyumunu kontrol et. Gerekirse kontrollü ileri düzeltme, rastgele eski pakete dönmekten daha uygun olabilir.

Geri alma kararı da canlı hedef ve mevcut en son sürüm üzerinden verilir. Başka yayın tamamlandıktan sonra eski geri alma planını aynen uygulamak o yayını da silebilir.

## Kabul kontrolleri

- [ ] İlgisiz çalışma korunmuş, birleşik değişiklik gözden geçirilmiş.
- [ ] Uzak dal ve aktif dağıtım son anda yeniden kontrol edilmiş.
- [ ] Aynı hedefte yayınlar sıraya alınmış.
- [ ] Web/worker/cron kapsamı ayrı doğrulanmış.
- [ ] Paket kaynağı ve canlı sürüm eşleştirilmiş.
- [ ] Etkilenen canlı davranış ile kalan doğrulama sınırı raporlanmış.

## Dar görev metni

> Yetkili yayından önce kanonik uzak sürümü ve hedefteki aktif dağıtımları kontrol et. Başka değişikliklerin üzerine kendi işini ekle veya ortak hedefin boşalmasını bekle. Birleşik testleri tamamla, kanonik yayın yolunu kullan ve çalışan sürümü doğrula. Eski asset adı veya yerel build sonucu üzerinden canlı başarısı ya da başarısızlığı ilan etme.
