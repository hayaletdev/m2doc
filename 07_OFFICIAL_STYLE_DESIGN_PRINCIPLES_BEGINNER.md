# 07 — Resmi Tarz PvP Tasarım İlkeleri (Basit Anlatım)

Bu dosya, **“resmi bir Metin2 PvP sunucusu gibi hissettiren”** deneyim için izlemen gereken temel oyun tasarım ilkelerini sade bir dille anlatır.

## 1) PvP Dengesi

- **Aşırı güçlü tek bir build olmamalı**  
  - Her güçlü stilin (örneğin full saldırı) karşısında en az bir-iki mantıklı karşı stil olmalı.
- **Savaş sonuçları anlaşılır olmalı**  
  - Oyuncu “neden öldüğünü” kabaca anlayabilmeli (görsel, hasar hissi, süre).
- **Tavan değerler**  
  - Saldırı hızı, direnç gibi değerler sonsuza kadar artmamalı; belli bir noktadan sonra yavaşlamalı veya sınır olmalı.

## 2) Adil İlerleyiş (Progression)

- Yeni oyuncu:
  - İlk birkaç saat içinde PvP’ye en azından **deneyebilecek** seviyeye gelmeli.
- Eski oyuncu:
  - Avantajı olabilir, ama fark **oynanamaz** seviyeye gelmemeli.
- Geri kalanı yakalama mekanikleri:
  - Sezonluk görevler,
  - Haftalık limitli ödüller
  gibi sistemler ile desteklenebilir.

## 3) Sağlıklı Ekonomi

- Gold üretimi (drop, görev, event) ile gold harcama (refine, onarım, özel hizmetler) dengeli olmalı.
- Oyuncuların:
  - Eşya takası,
  - Pazar kullanımı
  sırasında dolandırılmasını veya sistem açığını kullanmasını zorlaştırmak için log ve kontroller olmalı.

## 4) Global Oyuncu Tutma (Retention)

- **Sezon mantığı**:
  - 8–12 haftalık dönemler,
  - Her sezonun kendi hedefleri ve ödülleri.
- **Günlük/haftalık hedefler**:
  - “Bugün 5 arena maçı kazan”, “Bu hafta şu etkinliğe katıl” gibi görevler.
- **Sosyal bağlar**:
  - Guild sistemi, takım modları, sıralamalar → oyuncuların arkadaşlarıyla oynamasını teşvik eder.

## 5) Pay-to-win’den Kaçınma

- Ödeme, mümkün olduğunca:
  - Güç yerine **görsel** (kostüm, efekt),
  - Rahatlık (ek depo, renkli nick) gibi konulara odaklanmalı.
- Eğer şans (RNG) içeren kutular varsa:
  - Oranlar net olmalı,
  - Oyuncuyu “sınırsız harcama”ya zorlamamalı.

## 6) Teknik Tarafta Destekleyen İlkeler

- **Sunucu karar verir**  
  - İstemci sadece istek gönderir; sonuç her zaman sunucunun mantığına göre belirlenir.
- **Kayıtlı ve ölçülebilir**  
  - Kritik her işlem loglanmalı; böylece:
    - Hile araştırılabilir,
    - Denge sorunları geri dönük incelenebilir.

Bu ilkeler, sonraki teknik adımlara (refactor, roadmap vb.) rehberlik eder.  
Her yeni özellik eklerken “bu ilkelere uyuyor mu?” sorusunu sormak, projenin uzun vadede sağlıklı kalmasını sağlar.

