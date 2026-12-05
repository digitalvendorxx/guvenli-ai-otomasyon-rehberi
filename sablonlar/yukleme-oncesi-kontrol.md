# İlan/fotoğraf yükleme öncesi kontrol

[Ana dizin](../README.md)

Gerçek hesap ve dosya bilgileriyle doldurulmuş kopya özel tutulur. Bu şablon yayın yetkisi vermez.

Etsy Personal/Seller API görevinde önce [ayıklanmış profili](../ETSY-PERSONAL-API.md) uygula. Buradaki metadata adımları ayrıca istenen yerel dosya görevi içindir; Etsy API zorunluluğu değildir.

## Operasyon kanalı ve hesap

- [ ] ChatGPT dahili tarayıcısı hesap operasyonunda kullanılmıyor.
- [ ] İzinli API/backend/CLI yolu ve dış işlem yetkisi belli.
- [ ] Hedef workspace, mağaza, bağlantı yuvası ve kalıcı dış kimlik doğrulanmış.
- [ ] Aynı hedefte ikinci aktif hesap bağı yok.
- [ ] Bekleyen işin hesap/mağaza/bağlantı sürümü değişmemiş.

## Duplicate ve dış sonuç

- [ ] Mantıksal ürünün mevcut taslak/ilan kimliği ve olay geçmişi okunmuş.
- [ ] İlgili envanter durumu, pagination ve cache tazeliği yeterli.
- [ ] Başlık/dosya adı değişimi yeni ürün sayılmamış.
- [ ] Belirsiz create sonucu yeni create ile geçiştirilmemiş.
- [ ] Aynı iş için eşzamanlı tek create claim'i var.

## Kota

- [ ] UI, cron, worker ve retry ortak kota kullanıyor.
- [ ] Hesap/endpoint/eşzamanlılık sınırları tanımlı.
- [ ] Sağlayıcı bekleme bilgisi ve ortak cooldown uygulanıyor.
- [ ] İstek birleştirme/cache uygun; terminal polling durmuş.
- [ ] Hesap/anahtar/proxy döndürerek kota aşılmıyor.

## İsteğe bağlı fotoğraf metadata işlemi

Bu bölüm yalnızca ayrıca yetkilendirilmiş C2PA kaldırma işlemi varsa uygulanır; diğer görevlerde uygulanmaz olarak işaretlenir.

- [ ] Orijinal/master korunmuş.
- [ ] Yükleme kopyasında C2PA okuma ve kaldırma desteği doğrulanmış.
- [ ] Gömülü C2PA son dosyada yok; okunamayan dosya temiz sayılmamış.
- [ ] Renk/yönelim/piksel boyutu/şeffaflık/kalite korunmuş.
- [ ] Kaynak ve teslim hash'i türev kabul kaydında bağlı.
- [ ] Gerekli içerik beyanları ve kullanım hakkı bilgileri korunmuş.

## Sonuç

- Yerel hazırlık sonucu: [TAMAM / ENGELLİ / BELİRSİZ]
- Dış işlem sonucu: [YAPILMADI / DOĞRULANDI / BELİRSİZ]
- Bir sonraki izinli eylem: [DOLDUR]
