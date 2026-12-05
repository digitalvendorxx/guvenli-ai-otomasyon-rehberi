# Tedarikçi dosya kabul profili

[Ana dizin](../README.md) · [Baskı ve üretim dosyaları](../docs/06-baski-kesim-ve-tedarikci-dosyalari.md)

Bu şablon gerçek tedarikçi anlaşması içermez. Ölçü ve toleransları güncel teknik sözleşmeden doldurun. Gerçek iş ortağı veya müşteri bilgilerini public sürüme eklemeyin.

## Üretim artwork'ü

- Kabul edilen dosya türü ve renk profili: [DOLDUR]
- Tam çözünürlük ve etkin DPI ihtiyacı: [ÜRÜNE GÖRE]
- Bitmiş ürün ölçüsünün dayandığı sınır: [KESİM YOLU / DİĞER]
- Kesim yolunun kapalı ve düzgün olması: [KURAL]
- İç renk payı: [ÖLÇÜ + BİRİM]
- Dış taşma/bleed payı: [ÖLÇÜ + BİRİM]
- Ölçüm toleransı ve köşe/boğaz kısıtları: [DOLDUR]

## Belge rolleri

- Çok sayfalı orijinal: [TÜM SAYFALAR KORUNUR]
- Önizleme eklenen tam kopya: [ORİJİNALDEN AYRI]
- Önizleme güvenli boş bölgesi: [KOORDİNAT/BÖLGE + ÇAKIŞMA KONTROLÜ]
- Tedarikçi packing-slip slotunun sayfa sınırı: [DOĞRULA]
- Tek sayfalık formun türetildiği kaynak: [DOĞRULA]
- Production artwork ile form önizlemesinin ayrımı: [DOĞRULA]

## Mevcut kargo etiketi

- Sayfa boyutu ve yönü: [SAĞLAYICI SÖZLEŞMESİ]
- Boşluk kırpma ve ölçekleme kuralı: [BARKODU BOZMAYAN YÖNTEM]
- Korunacak hizmet/adres/takip alanları: [DEĞİŞTİRİLMEZ]
- Barkod okunabilirlik yöntemi: [DOLDUR]
- Yeni etiket satın alma: [BU BİÇİMLEME GÖREVİNİN DIŞINDA]

## Son kontrol

- [ ] Üretim dosyası ve tüm sayfalar render edilerek incelenmiş.
- [ ] Kesim sınırı gerçek bitmiş ölçüyle eşleşiyor.
- [ ] Önizleme metin, toplam ve footer'ı örtmüyor.
- [ ] Gereken tek sayfalık dosya çok sayfalı orijinalin yerine geçmiyor.
- [ ] Barkod ve etiket içeriği korunmuş.
- [ ] Güncelleme mevcut doğru üretim kaydına yapılacak; ikinci sipariş açılmayacak.
- [ ] Yerel hazırlık, yükleme ve uzaktan doğrulama ayrı kayıtlı.
