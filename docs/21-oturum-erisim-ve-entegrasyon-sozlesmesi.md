# 21 — Mevcut kimlik sistemini koruyarak entegrasyon geliştirme

[Ana dizin](../README.md)

Operasyon kanalı ve tek hedefte hesap bağı için [tarayıcı/hesap kuralları](22-tarayici-ve-hesap-baglantisi.md) geçerlidir: ChatGPT dahili tarayıcısında hesap operasyonu yapılmaz; aynı bağlantı yuvasına ikinci aktif hesap sessizce eklenmez.

Bir entegrasyon hatasında ilk çözüm yeni kimlik sağlayıcısı veya yeni veri tabanı kurmak değildir. Önce uygulamanın mevcut kullanıcı, oturum, rol, hesap ve dış bağlantı sözleşmesi anlaşılmalıdır. Bu modül belirli bir ürünün mevcut mimarisini tarif etmez; inceleme ve değişiklik kuralları verir.

## 1. Kimlik zincirini çıkar

```text
oturum kanıtı
→ uygulama kullanıcısı
→ kuruluş/hesap üyeliği
→ rol ve işlem izni
→ bağlı dış hesap/mağaza
→ kaynak sahipliği
→ izinli dış işlem
```

İstemciden gelen kullanıcı veya mağaza kimliği zincirin kanıtı değildir. Sunucu güvenilir oturumdan başlayarak bağları doğrulamalıdır. Bir kaydın tahmin edilebilir kimliği olması ona erişim yetkisi vermez.

Mevcut auth katmanını, middleware'i, cookie/token doğrulamasını ve testleri okumadan yeni bir servis önerme. Teknik bir tercih ile kullanıcının açık “bu servisi kullanma” sınırını ayır. Yasaklanan servisi hızlı çözüm diye dolaylı bağımlılıkla da getirme.

## 2. Bağlı hesap durumu ayrı bir durum makinesidir

Kullanıcı uygulamada oturum açmış olabilir fakat dış mağaza bağlantısı kopmuş, scope eksik veya token süresi dolmuş olabilir. Bu haller aynı “giriş yap” hatasına indirgenmemelidir.

Örnek alanlar: `connection_owner`, `external_scope`, `granted_capabilities`, `connection_state`, `last_verified_at`, `credential_reference`. Anahtarın veya refresh tokenının kendisini istemciye döndürme.

| Durum | Kullanıcıya anlamlı eylem |
|---|---|
| Uygulama oturumu yok | Uygulama oturumunu yenile |
| Dış bağlantı yok | Hedef hesabı bağla |
| Bağlı hesap farklı | İşlemin hedefini kontrol et |
| Scope yetersiz | Gerekli izni belgeli akışla tamamla |
| Dış token geçersiz | Doğru bağlantıda yetkiyi yenile |
| Dış sonuç belirsiz | Bağlantı yenilemek yerine önce işlemi uzlaştır |

## 3. Token yenilemede yarış

Birden fazla işçi aynı anda token yenilerse özellikle dönen refresh tokenın değiştiği sistemlerde eski değer yeni değeri ezebilir. Güncelleme sahipliğini ve sürümünü koru. Sağlayıcının gerçekten desteklediği yenileme sözleşmesini uygula; bütün sağlayıcıların aynı şekilde davrandığını varsayma.

Yenileme başarısızsa sınırsız login veya token isteği oluşturma. Yetki sorunu ile geçici ağ sorununu ayır. Bir hesabın bağlantı hatası başka hesabın güvenli bağlantısını temizlememelidir.

## 4. Frontend ve backend birlikte değiştiğinde

UI yeni alan göndermeye başladığında backend'in eski sürümü hâlâ çalışıyor olabilir. Yeni backend geldiğinde eski açık sekmeler de var olabilir. API değişikliğinde bu geçiş penceresini düşün.

Zorunlu alan eklemek, enum değeri değiştirmek veya birim dönüşümünü düzeltmek; eski istemcileri sessizce yanlış fiyat/hesap göndermeye itmemelidir. Şema doğrulaması anlaşılır hata vermeli; tehlikeli varsayılanla eksik veriyi tamamlamamalıdır.

Örnek: malzeme bilgisi zorunlu hale geldiyse eksik girdiyi varsayılan pahalı veya ucuz malzemeye çevirmek yerine açıkça reddet. Uyumlu geçiş gerekiyorsa sürüm veya yetenek anlaşmasını planla.

## 5. Sınır hataları

- Giriş yapılmış ama başka hesaba ait kayda yazılıyor: sahiplik kontrolü işlemi engeller.
- İstemci eski teklif sürümü gönderiyor: sunucu sessizce güncel fiyatla tahsil etmez.
- Bağlantı tekrar kuruldu ama mağaza değişti: bekleyen iş yeni mağazaya otomatik taşınmaz.
- Bir servis migration yaptı, diğeri eski şemada: birlikte çalışma sözleşmesi veya kontrollü sıralama gerekir.
- Kimlik hatası UI'da ham anahtar parçasıyla görünüyor: kullanıcı mesajı ve log maskeleme düzeltilir.
- Yeni auth hizmeti kurulunca sorun kaybolmuş görünüyor: eski kullanıcı, rol ve erişim korunumu ayrıca kanıtlanmalıdır; gereksiz taşınma çözüm sayılmaz.

## Kabul kontrolleri

- [ ] Mevcut auth ve test yolu incelenmiş.
- [ ] Oturum, hesap, dış bağlantı ve kaynak sahipliği ayrı doğrulanıyor.
- [ ] Yenileme ve bağlantı güncellemesi hesap bazında korunuyor.
- [ ] Eski/yeni istemci geçişinde tehlikeli varsayılan yok.
- [ ] Bekleyen işin hedefi bağlantı değişiminde sessizce değişmiyor.
- [ ] Yeni sağlayıcı veya veri altyapısı kapsam dışı eklenmiyor.

## Dar görev metni

> Mevcut kimlik ve entegrasyon zincirini kaynak ve testlerden çıkar. Oturum varlığıyla kayıt yetkisini karıştırma. Hesap ve bağlantı sahipliğini sunucuda doğrula. Sorunu çözmek için gerekli en küçük değişikliği yap; yeni auth/veri sağlayıcısını mevcut sözleşmeyi anlamadan ekleme. Eski ve yeni istemcilerin geçiş penceresini test et.
