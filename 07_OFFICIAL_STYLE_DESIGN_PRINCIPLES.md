# 07 — Official-Style PvP Tasarım Prensipleri

Bu doküman “mühendislik + oyun tasarımı” kesişiminde, resmi kalite PvP sunucu için prensipleri listeler. Uygulama detayları roadmap ve blueprint dokümanlarındadır.

## 1) PvP Denge Prensipleri

- **Şeffaf formüller**: Hasar/direnç/bonus kaynakları oyuncuya anlaşılır olmalı.
- **Counterplay**: Her güçlü build’in karşısında en az 1–2 makul counter olmalı.
- **Caps ve diminishing returns**: Aşırı stacking (atk speed, resist, steal) kontrollü sınırlandırılmalı.
- **Skill telegraph**: Ani ölüm hissini azaltmak için görsel/işitsel telegraph ve cooldown açıklığı.

## 2) Adil Progression

- **Yeni oyuncu eğrisi**: İlk 1–3 saat “sıkışmadan” PvP’ye giriş imkânı.
- **Gear gap kontrolü**: Yeni oyuncu ile veteran arası fark “oynanabilir” kalmalı (tier’lı arena, bracket).
- **Catch-up mekanikleri**: Sezonluk görevler, haftalık limitli reward’lar.

## 3) Sürdürülebilir Ekonomi

- **Enflasyon kontrolü**: Gold üretimi / sink dengesi ölçülür.
- **Trade güvenliği**: Audit log, anti-duplication, dolandırıcılık tespiti.
- **Pazar sağlığı**: Drop tabloları ve craft çıktıları ile arz dengesi.

## 4) Global Retention

- **Sezon döngüsü**: 8–12 haftalık sezonlar, reset/soft reset politikası.
- **Hedefler**: günlük/haftalık PvP hedefleri, klan/guild hedefleri.
- **Sosyal yapı**: guild savaşları, takım modları, rekabetçi lig.

## 5) Pay-to-win Önleme

- **Monetizasyon sınırı**: Güç satışı yerine kozmetik/konfor.
- **Şeffaf mağaza**: RNG satışlarında oran şeffaflığı; limit ve pity sistemi.
- **Anti-abuse**: multi-account farm tespiti; trade graph analizi.

## 6) Teknik prensipler (tasarımı destekleyen)

- **Server authoritative**: client manipülasyonuna tolerans yok.
- **Determinism**: combat/item/quest sonuçları loglanabilir ve yeniden üretilebilir olmalı.
- **Observability first**: dengeyi ölçemiyorsan düzeltemezsin.

## Analysis Required

- Bu kaynaktaki mevcut PvP modları/arenalar ve ödül sistemlerinin tamamı çıkarılmadan “resmi tarz” ilkelerin entegrasyon maliyeti netleşmez.

