# 09 — Öncelikli Aksiyon Planı (Basit Anlatım)

Bu dosya, bu kaynağı iyileştirirken **ilk hangi işleri yapman gerektiğini** sade bir dille 3 gruba ayırır:
- Hemen yapılacaklar
- İlk sürümden önce
- Yayından sonra

## 1) Hemen Yapılacaklar (1–10)

1. **Standart derleme ayarı belirle**  
   - `service.h` içindeki özelliklerden bir kombinasyonu “referans build” olarak seç.
2. **Kopma (disconnect) nedenlerini tek tip yaz**  
   - Neden koptu? (hatalı paket, zaman aşı mı, harita hatası mı?)  
   - Hepsini net bir koda ve log mesajına bağla.
3. **Paket tanımlarını kontrol et**  
   - `packet.h` ve `packet_info.cpp`’nin birbirini tuttuğundan emin ol.
4. **Aşamalar (phase) arası geçiş kurallarını yaz**  
   - Örneğin: login fazında iken sadece login paketlerini kabul et.
5. **Temel log formatını düzenle**  
   - Her log kaydında hangi oyuncu, hangi map, hangi işlem bilgisini bul.
6. **Temel metrikleri topla**  
   - Oyun döngüsünün ne kadar sürdüğü,
   - Saniyede gelen paket sayısı,
   - DB’ye gidiş–geliş süresi.
7. **Teleport ve kanal değiştirme için tek kontrol noktası ekle (v0)**  
   - Şimdilik sadece bu iki aksiyonu oradan geçir.
8. **Trade/refine/teleport için basit audit log başlat**  
   - Kim kime ne verdi, hangi eşyayı yükseltti gibi bilgiler kayda geçsin.
9. **Lua’da tehlikeli kütüphaneleri prod’da kapat**  
   - Örneğin `io`, `debug` gibi modülleri kapat.
10. **En sık görülen 3–5 crash sebebini bul ve düzelt**  
   - Log’lar üzerinden en çok tekrar eden hataları çıkar.

## 2) İlk Sürümden Önce Yapılacaklar (11–22)

11. **Paket flood (spam) sınırı koy**  
    - Aynı tip paketi saniyede kaç kez kabul edeceğini sınırla.
12. **Eşya kayıtlarını kritik işlemlerde sağlamlaştır**  
    - Özellikle trade, refine ve depo işlemlerinde.
13. **Gecikmeli eşya kayıt kuyruğunu izlemeye al**  
    - Çok dolarsa uyarı ver.
14. **Savaş hesapları için test aracı yaz**  
    - Farklı statlarla hasarın nasıl değiştiğini görebileceğin küçük bir araç.
15. **PvP ile PvE hasar kurallarını ayırmaya başla**  
    - İkisi için ayrı katsayılar kullan.
16. **Lua script’leri için zaman sınırı (watchdog)**  
    - Uzun süren script’leri tespit et ve logla.
17. **`input_main.cpp` için basit bir doküman hazırla**  
    - Hangi paket hangi fonksiyona gidiyor, kısa bir tablo çıkar.
18. **Eşya pozisyon/slot kontrollerini güçlendir**  
    - Yanlış `TItemPos` gelen istekleri net şekilde reddet.
19. **Teleport güvenliğini artır**  
    - Harita bulunamazsa oyuncuyu güvenli bir konuma al veya düzgün hata ver.
20. **GM/operasyon komutlarını gözden geçir**  
    - Kim, ne zaman, hangi komutu çalıştırdı logla.
21. **DB tarafı sağlık kontrolü ekle**  
    - Yeniden bağlanma, yavaş sorgu uyarıları.
22. **Sürüm yayımlama (release) sürecini yazılı hale getir**  
    - Nasıl derleniyor, nasıl yayına alınıyor, nasıl geri alınıyor (rollback).

## 3) Yayından Sonra Yapılacaklar (23–30)

23. **Gereksiz derleme ayarlarını azalt**  
    - Kullanılmayan veya çok az kullanılan feature flag’leri kapatmayı/değiştirmeyi planla.
24. **Hareket ve envanter mantığını parçalara ayır**  
    - Böylece `CHARACTER` sınıfı daha okunaklı olsun.
25. **Savaş mantığı için ayrı bir servis katmanı oluştur**  
    - Hasar/direnç hesapları tek yerde toplansın.
26. **Audit log’u genişlet**  
    - Ticaret ağını (kim kime ne vermiş) inceleyebilecek kadar bilgi topla.
27. **Hile tespiti için davranış analizleri ekle**  
    - Örneğin anormal hızda paket gönderen oyuncular.
28. **Ekonomi izleme panelleri kur**  
    - Gold üretim/hariacama hızını ve eşya değerlerini izlemek için.
29. **Düzenli yük testleri planla**  
    - Belirli aralıklarla otomatik test çalıştır.
30. **Paket sürümleme sistemine geç**  
    - Uzun vadede client–server protokolünü versiyonlu hale getir.

