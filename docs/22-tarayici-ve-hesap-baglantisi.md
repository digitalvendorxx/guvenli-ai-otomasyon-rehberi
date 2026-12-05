# 22 — ChatGPT tarayıcısı ve tek hedefte hesap bağlantısı

[Ana dizin](../README.md)

Bu modül bir çalışma politikasıdır: mağaza ve hesap operasyonlarını ChatGPT'nin dahili tarayıcısında yürütme. İzinli API/backend/CLI yolunu kullan. Aynı entegrasyon hedefindeki mevcut hesap bağını kontrol etmeden ikinci hesap bağlama. Kurallar herhangi bir platformda ceza alınmayacağı veya farklı bir tarayıcının otomasyonu görünmez yapacağı iddiasını taşımaz.

## 1. ChatGPT tarayıcısında operasyon yapma

Mağaza oturumu açma, OAuth bağlantısı kurma, ilan gönderme, sipariş değiştirme ve ücretli işlem gibi hesap operasyonlarında ChatGPT'nin dahili tarayıcısını kullanma. API erişimi bulunmaması bu yasağı kendiliğinden kaldırmaz. Başka izinli yol yoksa eksik erişimi bildir; güvenli yerel hazırlığı tamamla.

Bu politika, genel bir kamu belgesini okumaktan ayrı olarak hesap oturumu ve durum değiştiren operasyonlara uygulanır. Kullanıcının mevcut tarayıcısı da otomatik yedek yol değildir; onun kontrolü ayrıca açıkça yetkilendirilmelidir. Bir tarayıcıya izin verilmiş olsa bile hedef ve işlem yetkisi ayrıca doğrulanır.

Oturum çerezini, şifreyi veya tarayıcı profilini bir ortamdan diğerine kopyalama. Bir giriş kontrolü veya platform güvenlik adımı çıktığında tekrar tekrar oturum açmayı deneme. Belgeli bağlantı akışına dön veya kullanıcının gerekli erişimi tamamlamasını bekle. IP/proxy/hesap döndürerek kısıt aşma yolu kurma.

## 2. “Aynı yer” hangi hedef?

Bağlantı kuralı için hedefi açık tanımla: çalışma alanı + entegrasyon + bağlantı yuvası. Dış platformun kalıcı hesap/mağaza kimliği de ayrı tutulur. Ekrandaki mağaza adı veya e-posta benzerliği güvenilir tekillik anahtarı değildir.

Bu sözleşmede aynı yayın yuvasında aynı anda tek aktif dış hesap bağı bulunur. Çok mağazalı ürünlerde ayrı açık yuvalar kullanılabilir; bu, aynı yuvaya ikinci hesap eklemek anlamına gelmez. Takım üyeleri ortak bir bağlantıyı izinleriyle kullanabilir; her takım üyesi için aynı dış mağazayı yeniden bağlamak gerekmez.

Aynı otomasyon oturumuna farklı hesapları üst üste bağlama; oturum, token, çerez ve geçici cache bağlamları hesaplar arasında karışmamalıdır. Bağlantı izolasyonu, platformun çoklu hesap kurallarını veya kota sınırını aşma yöntemi değildir.

### Örnek veri alanları

| Alan | Görevi |
|---|---|
| `workspace_scope` | Bağlantının uygulamadaki kapsamı |
| `provider_key` | Entegrasyon türü |
| `connection_slot` | Tek aktif bağ kuralının uygulandığı hedef |
| `external_account_key` | Sağlayıcıdan doğrulanan kalıcı dış kimlik |
| `external_shop_key` | Gerekliyse ayrı mağaza kimliği |
| `binding_owner` | Bağlantı sahipliği veya yetkili takım |
| `binding_version` | Hesap değişiminde artan sürüm |
| `state` | Bağlı, yetki yenileme gerekli, ayrılıyor vb. |
| `pending_jobs` | Eski bağa sabitlenmiş bekleyen işler |

Kimlik bağının tekilliği backend ve uygun veri tabanı kısıtında uygulanır. UI'da düğmenin gizlenmesi iki eşzamanlı OAuth dönüşünü engellemez.

## 3. Bağlamadan önce kontrol et

1. İstenen workspace, entegrasyon ve yuvayı doğrula.
2. Yuvanın mevcut aktif bağını sunucudan oku.
3. Dış hesap kimliğini sağlayıcının güvenilir cevabından doğrula.
4. Aynı hesap zaten bağlıysa mevcut bağı kullan; ikinci kayıt açma.
5. Başka hesap bağlıysa otomatik üzerine yazma; açık hesap değiştirme akışını kullan.
6. Aynı dış hedefin başka sahipteki kaydına rastlanırsa erişim ve paylaşım politikasını kontrol et; başka sahibin bilgilerini ifşa etme.

Hesap değiştirme, “yeni token geldi, eski alanı güncelle” işlemi değildir. Eski bağlantıdaki bekleyen yayınlar, ücretli işler, webhook eşlemeleri ve geçmiş kayıtlar korunmalıdır. Yeni bağlantı eski işleri yeni mağazaya taşımaz.

## 4. Karar tablosu

| Durum | Davranış |
|---|---|
| Aynı hesap aynı yuvaya tekrar bağlanıyor | Mevcut bağı doğrula/güncelle; yeni bağ oluşturma |
| Başka hesap aynı yuvaya bağlanıyor | Açık geçiş olmadan reddet |
| Yetki yenileme dönüşü farklı hesap getirdi | Sessiz hesap değişimini engelle |
| İki callback eşzamanlı geldi | Tekil ve sürümlü kabul; biri diğerini ezemez |
| Eski iş yeni bağlantıyla çalışmak üzere | İşin sabitlenmiş dış kimlik ve bağ sürümünü kontrol et |
| API yolu yok, ChatGPT tarayıcısı erişilebilir | Hesap operasyonunu oraya taşıma |
| Takımın ikinci üyesi erişim istiyor | Mevcut bağlantıda üyelik/rol denetle; kopya mağaza bağı açma |

## 5. Kabul kontrolleri

- [ ] ChatGPT dahili tarayıcısı mağaza/hesap operasyonunun yürütme yolu değil.
- [ ] Başka tarayıcıya sessiz fallback veya çerez taşıma yok.
- [ ] Aynı hedef yuvasında ikinci aktif hesap bağı engelleniyor.
- [ ] Aynı hesabın tekrar bağlanması idempotent.
- [ ] Callback ve token yenilemesi dış hesap kimliğini sessizce değiştirmiyor.
- [ ] Bekleyen işler yeni mağazaya kendiliğinden taşınmıyor.
- [ ] Hesap ve bağlantı bilgileri public günlük veya örneğe girmiyor.

## Dar görev metni

> Entegrasyon için hedef yuvasını, mevcut hesabı ve kalıcı dış kimliği doğrula. ChatGPT'nin dahili tarayıcısında oturum veya mağaza işlemi yapma. Aynı hedefte ikinci aktif hesap bağını backend'de engelle; aynı hesabın dönüşünü mevcut bağda işle. Hesap değişimini bekleyen işlerin hedefini bozmadan açık geçiş olarak tasarla.
