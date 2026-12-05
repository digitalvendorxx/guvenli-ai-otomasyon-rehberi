# 18 — Ajanlarla çalışma, kalıcı kurallar ve temiz devir

[Ana dizin](../README.md)

Uzun süreli AI çalışmasında iki hata sık görülür: bütün geçmişi her göreve taşımak ve önceki kararları hiç kontrol etmemek. İyi bir devam sistemi, gerekli kararı bulur; onu güncel kanıtla sınar ve yalnızca ilgili bağlamı göreve alır.

## 1. Bilgiyi yaşam süresine göre ayır

| Bilgi | Uygun yer | Yanlış kullanım |
|---|---|---|
| Her görevde geçerli proje kuralı | Kısa proje talimatı ve sürümlü dokümantasyon | Yalnızca eski sohbette bırakmak |
| Tekrarlanan uzmanlık prosedürü | İlgili modül veya skill | Bütün prosedürü global talimata doldurmak |
| Bu görevin aşaması ve kalan işi | Görev/issue/handoff notu | Geçici hatayı kalıcı proje gerçeği yapmak |
| Güncel hesap veya canlı durum | Yetkili kaynaktan o anda okuma | Eski notu bugünün durumu saymak |
| Sır ve müşteri kaydı | Yetkili güvenli veri sistemi | Hafıza, prompt veya paylaşım paketi |

Kalıcı kural ile hatırlatma aynı şey değildir. Bir güvenlik sınırı sadece modelin hatırlamasına bırakılamaz. Sunucuda uygulanan kural ve ilgili test, metinsel rehberi desteklemelidir.

## 2. Önce küçük bir bağlam taraması

Görevle ilgili anahtar kavramları belirle. Önce kısa dizin veya karar kaydında ara; doğrudan bütün sohbet arşivini okumaya başlama. İlgili bir not bulunursa yalnızca gerekli kaynağa git.

Eski not iki şeyi sağlayabilir: kullanıcının tercihi ve daha önce denenmiş yaklaşım. Güncel kod, dağıtım veya dış hesap bilgisi gerektiğinde bunları tekrar doğrula. Notun tarihi veya kapsamı belirsizse “hatırlanan bilgi” ile “şimdi doğrulanan bilgi”yi ayır.

Örneğin önceki görevde kuyruk boş bulunmuş olması bugünkü hatayı çürütmez. Buna karşılık kullanıcının açık bir yayın sınırı, güncel isteğiyle değiştirilmedikçe hâlâ görev planını yönlendirebilir. Çelişkili notlar varsa en yakın geçerli proje talimatını ve mevcut isteği incele.

## 3. Bağımsız iş bölümü

Alt görevler hız veya inceleme kalitesini artırıyorsa böl. “Her dosya için ayrı ajan” bir amaç değildir. Aynı dosyada eşzamanlı iki yazar çatışma üretir; aynı canlı hedefte iki yayımlayıcı daha ciddi sonuç doğurabilir.

Bir görev brief'i şunları taşımalıdır: amaç, izin verilen dosyalar, yasak alanlar, beklenen çıktı, kanıt türü ve yayın yetkisi. İnceleme görevi alan ajan salt okunur kalmalıdır. Yazma görevi verilen alan tek sorumluda olmalıdır.

Ana görev gereksinimleri birleştirir, anlaşmazlıkları çözer ve son sonucu doğrular. Alt ajanın “tamamlandı” mesajını okumak yerine kritik değişiklik ve test kanıtını kontrol et. Birden çok katkının ayrı ayrı doğru olması birleşik davranışı otomatik doğrulamaz.

## 4. İyi bir handoff neleri taşır?

Bir devir notu yeni çalışan kişinin şu soruları cevaplamasını sağlamalıdır:

- Asıl hedef ve korunacak sınırlar ne?
- Şu anda hangi somut dosyalar veya çıktılar var?
- Ne gerçekten çalıştırıldı; sonuç neydi?
- Hangi yaklaşım neden başarısız oldu?
- Hangi iş yalnızca teşhis edildi, hangisi uygulandı, hangisi yayınlandı?
- Dış sistemde belirsiz veya henüz tamamlanmamış işlem var mı?
- Sonraki en küçük güvenli adım ne?

Sırları, ham kişisel veriyi veya özel payload'u devre ekleme. Gerekirse güvenli sistemdeki kayda bir referans ver; bu referans public sürüme alınmaz. Erişim bilgisinin kendisi devir kolaylığı için belgeye yazılmaz.

## 5. Yapılmamış işi tamamlanmış göstermeme

Bir görev yalnızca araştırmada kaldıysa “teşhis edildi; düzeltme uygulanmadı” yaz. Kod değişti ama test çalışmadıysa bunu belirt. Test geçip push yapılmadıysa canlı onarım iddia etme.

Aynı ayrım kaynak tüketimi veya erişim kesintisi nedeniyle yarıda kalan görevlerde de geçerlidir. Yeni çalışan kişi eski görevin bütün planını uygulanmış varsaymamalıdır. Kurtarma, mevcut dosya ve dış durum üzerinden devam eder.

## 6. Public bilgi üretiminde ek kural

Özel devir notu, isimleri silinerek public dokümana çevrilmez. Olayı yeniden tanımlatan tarih, tutar, dosya yolu ve kimlik kombinasyonları kalabilir. Paylaşılabilir yöntemi yeniden yaz; örneği sentetik kur.

Public rehberin kaynak iddiası da dürüst olmalıdır: “genelleştirilmiş çalışma standardı” demek mümkündür; erişilemeyen bütün geçmişin eksiksiz aktarımı gibi sunulmaz. Sonradan eklenen teknik önerileri kullanıcıdan birebir alınmış alıntılar gibi gösterme.

## Kabul kontrolleri

- [ ] Kalıcı kural, geçici durum ve güncel dış bilgi ayrılmış.
- [ ] Eski ortam/sürüm gözlemleri gerektiğinde yenilenmiş.
- [ ] Her yazma alanında tek sorumlu var.
- [ ] Kritik alt görev bulguları kaynak veya testle kontrol edilmiş.
- [ ] Devirde uygulanmayan, yayınlanmayan ve belirsiz işler açık.
- [ ] Public kopyada özel geçmiş veya erişim referansı yok.

## Dar görev metni

> Mevcut hedefe devam etmek için yalnızca ilgili kararları ve son doğrulanmış durumu çıkar. Eski bilgiyi güncel ortamla kontrol et. İlgisiz geçmişi ve özel veriyi taşımadan bir devir notu hazırla. Alt görev varsa kapsamını ve dosya sahipliğini belirle; birleşik sonucu ana görevde doğrula.
