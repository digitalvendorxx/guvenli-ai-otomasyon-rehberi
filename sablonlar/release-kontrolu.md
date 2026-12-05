# Yetkili yayın kontrolü

[Ana dizin](../README.md) · [Yayın koordinasyonu](../docs/15-eszamanli-gelistirme-ve-release.md)

Bu şablon yayın yetkisi vermez. Gerçek iç hedef ve erişim referansları doldurulduğunda public depoda tutulmaz.

## Yayın öncesi

- [ ] Hedef ve yayın yetkisi açık.
- [ ] İlgisiz çalışma korunmuş.
- [ ] Başlangıç ve güncel kanonik sürüm kontrol edilmiş.
- [ ] Aynı hedefte devam eden dağıtım yok veya birleşik yayın koordine edilmiş.
- [ ] Birleşik değişiklik diğer görevlerin sonuçlarını koruyor.
- [ ] Gerçek etkili build/start/watch ayarları kontrol edilmiş.
- [ ] İlgili test ve production build tamamlanmış.
- [ ] Migration, worker ve veri etkisi değerlendirilmiş.
- [ ] Geri alma veya ileri düzeltme yolu anlaşılmış.

## Kanıt zinciri

| Katman | Amaçlanan sürüm/durum | Gerçekte gözlenen | Sonuç |
|---|---|---|---|
| Uzak kaynak | [DOLDUR] | [DOLDUR] | [UYUMLU/BELİRSİZ] |
| Build/paket | [DOLDUR] | [DOLDUR] | [UYUMLU/BELİRSİZ] |
| Web süreci | [DOLDUR] | [DOLDUR] | [UYUMLU/BELİRSİZ] |
| Worker/cron | [DOLDUR] | [DOLDUR] | [UYUMLU/BELİRSİZ] |
| Şema ve korumalar | [DOLDUR] | [DOLDUR] | [UYUMLU/BELİRSİZ] |
| Etkilenen akış | [DOLDUR] | [DOLDUR] | [UYUMLU/BELİRSİZ] |

## Yayın sonrası

- [ ] Doğru dağıtım terminal durumda ve çalışan sürüm doğrulanmış.
- [ ] İnsan onayı bekleyen adım varsa atlanmadan raporlanmış.
- [ ] Runtime ve migration sonuçları incelenmiş.
- [ ] Gerçek yayın manifestindeki asset'ler kontrol edilmiş.
- [ ] Etkilenen davranış yetki kapsamındaki yöntemle doğrulanmış.
- [ ] Yayın sonrası ek değişiklik olduysa son durum yeniden okunmuş.
- [ ] Yapılmayan mali veya canlı test açıkça belirtilmiş.
