# Hata ve kurtarma kaydı

[Ana dizin](../README.md) · [Sağlayıcı ve maliyet](../docs/12-saglayici-hatalari-ve-maliyet.md)

Bu şablon ham payload, sır veya kişisel veri için değildir. Gerçek işlem referansları yalnızca yetkili özel sistemde tutulur.

## Gözlem

- Mantıksal iş ve hesap kapsamı: [ÖZEL REFERANS]
- Çalışan ortam/sürüm: [DOLDUR]
- Aşama: [ANALİZ / ÜRETİM / İNCELEME / YÜKLEME / DİĞER]
- İlk hata sınıfı: [DEĞİŞTİRME; İLK SEBEBİ KORU]
- Son hata sınıfı: [DOLDUR]
- Sonuç: [KESİN BAŞARI / KESİN RET / BELİRSİZ]
- Sonuç sınıfının kanıtı: [SIR İÇERMEYEN ÖZET]

## Korunacak durum

- Kabul edilmiş kaynak ve tam içerik özeti: [VAR / YOK / BELİRSİZ]
- Geçerli kalite kanıtı: [VAR / YOK / BELİRSİZ]
- Önceki dış etki veya yayın izi: [VAR / YOK / BELİRSİZ]
- Dış isteğin kabul edilip edilmediği: [KANIT]
- Kaynak/reçete/geçmiş rezervasyonları: [KORUNUYOR]
- Mantıksal işin ömür boyu kurtarma sayacı: [ÖZEL KAYITTA]

## Karar

- Yalnızca eksik adım: [DOLDUR]
- Yeniden ücret doğacak mı: [EVET / HAYIR / BELİRSİZ]
- Ücret ve işlem yetkisi kapsamı: [DOLDUR]
- Aynı dış anahtarla sorgulama/uzlaştırma yolu: [DOLDUR]
- Geçerli sahiplenme/fencing kontrolü: [DOLDUR]
- Durdurma veya insan incelemesi nedeni: [GEREKİRSE]

## Sonuç

[Hangi eylem gerçekten yapıldı, hangi dosya/olay kanıtı oluştu, hangi kısım hâlâ belirsiz? Sıradan retry ile ilk hatayı, eski dış kimliği veya kurtarma sayacını silme.]
