# 08 — Yeni Sistem Geliştirme Rehberi (Basit Anlatım)

Bu dosya, bu kaynak üzerine **yeni bir özellik eklerken** dikkat etmen gereken temel noktaları sade bir dille anlatır.

## 1) Yeni Bir İstemci Komutu (Paket) Eklerken

Örnek: Oyuncuya yeni bir tuş kombinasyonu ile özel bir hareket yaptırmak istiyorsun.

Adımlar (sunucu tarafı):
- `packet.h` içinde:
  - Yeni bir paket numarası ekle (`HEADER_CG_...` gibi),
  - Bu paketin içindeki alanları (örneğin: pozisyon, hedef id) tanımla.
- `packet_info.cpp` içinde:
  - Bu paketin kaç byte olduğunu ve adını kaydet.
- `input_main.cpp` içinde:
  - Yeni paket numarası için bir `case` ekle,
  - İlgili fonksiyonu çağır (örneğin: `HandleNewAction(ch, packet)`).

Dikkat:
- Paket içindeki sayıları ve id’leri mutlaka kontrol et:
  - Negatif olmamalı,
  - Mantıklı aralıklarda olmalı (örneğin harita sınırları).

## 2) Veritabanıyla Yeni Bir Bilgi Tutarak Çalışmak

Örnek: Karaktere “puan” eklemek istiyorsun ve bu puan kalıcı olsun.

Adımlar:
- `common/tables.h` içinde:
  - Gerekirse ilgili tabloya (örneğin `TPlayerTable`) yeni bir alan ekle.
- Game → DB:
  - Karakteri kaydederken (`SaveReal` gibi fonksiyonlarda) yeni alanı doldur.
- DB → Game:
  - Karakter yüklenirken bu alanı okuyup `CHARACTER`’da sakla.

Dikkat:
- Eski kayıtlar için bu alanın varsayılan değerini planla.
- Aynı işlemin tekrar gelmesi durumunda (örneğin istek iki kez gönderilirse) sistemin bozulmamasına çalış.

## 3) Yeni Bir Eşya Sistemi Eklerken

Örnek: Yeni bir özel yüzük sistemi.

Adımlar:
- `item.cpp` içinde:
  - Eşya takıldığında/çıkarıldığında ne olacağını yaz.
- `item_manager.cpp` içinde:
  - Bu eşyayı nasıl yaratacağını, hangi tablodan okuyacağını tanımla.
- `char_item.cpp` içinde:
  - Karakterin bu eşyayı nasıl kullanacağını, hareket ettireceğini ayarla.

Dikkat:
- Eşya hareketi ile ilgili paketlerde (use, move, drop) yeni sistemini desteklediğinden emin ol.
- Eşyanın doğru şekilde veritabanına yazılıp yazılmadığını kontrol et.

## 4) Görev (Quest) ile İçerik Eklemek

Örnek: Küçük bir event veya günlük görev.

Adımlar:
- Lua script tarafında:
  - Olaylara (mob öldürme, seviye atlama, konuşma, item kullanma vb.) göre script yaz.
- `questlua_*.cpp` içindeki fonksiyonları kullan:
  - Örneğin mob spawn, item verme, teleport gibi.

Dikkat:
- Script içinde çok ağır hesaplar yapma; kısa sürede bitmeyecek döngüler kurma.
- Güvenlik/paket tarafına dokunmuyorsan risk daha azdır; ama yine de loglamayı unutma.

## 5) Test Kontrol Listesi

Her yeni sistem için en azından şunları dene:

- Giriş → seçim → oyuna giriş → logout
- Eşya al/ver:
  - Envanterde taşı,
  - Depoya koy/çek,
  - Trade ile gönder/al.
- Savaş:
  - Normal saldırı,
  - Beceriler,
  - Yeni özelliğin savaşla etkileşimi varsa onları da dene.
- Hatalı kullanım denemeleri:
  - Çok hızlı aynı tuşa basmak (packet spam),
  - Yanlış pozisyon/slot göndermek,
  - Pencere açıkken teleport denemek gibi.

Amaç:
- Sadece “çalışıyor mu?” değil,
- “yanlış/abartılı kullanıldığında sunucuyu bozuyor mu?” sorusuna da bakmak.

## 6) Nereden Başlamalıyım?

- Kod tarafında yeniysen:
  - Önce sadece **quest/Lua** tarafında içerik denemeleri yap.
  - Sonra `item` ve `char_item` gibi daha “lokal” dosyalara ufak eklemeler yap.
  - En son `packet.h` ve `input_main.cpp` gibi daha kritik yerlere dokun.

