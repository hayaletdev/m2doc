# 10 — Feature Idea Backlog (PvP Sunucu)

Bu backlog, bu kaynakla uygulanabilir PvP özellik fikirlerini önceliklendirir ve teknik fizibilite notu düşer.

## Must Have

- **Ranked PvP / Ladder**
  - **Fizibilite**: Orta (highscore/quest/arena altyapıları var izlenimi).
  - **Not**: Audit + anti-wintrade şart.
- **Dengeli Arena Modları (1v1, 3v3)**
  - **Fizibilite**: Orta-Yüksek (arena/castle/pvp kararları mevcut).
  - **Not**: Combat configleştirme ile birlikte.
- **Anti-exploit paket doğrulama + ActionGuard**
  - **Fizibilite**: Yüksek (mevcut `IsHack` mantığı temel).
- **Gelişmiş Log/Audit Paneli**
  - **Fizibilite**: Orta (log altyapısı var; structured’a taşınmalı).
- **Sezon sistemi**
  - **Fizibilite**: Orta (event flag + quest ile yapılabilir).
  - **Not**: Data model & ödül tablosu tasarımı gerekir.

## Should Have

- **Matchmaking**
  - **Fizibilite**: Orta (server-side ek servis gerektirir).
- **Build şablonları / loadout**
  - **Fizibilite**: Orta (item/equipment state serialize gerektirir).
- **Replay / death recap**
  - **Fizibilite**: Düşük-Orta (combat event capture gerekir).
- **Guild savaş sezonu**
  - **Fizibilite**: Orta (guild sistemi mevcut).

## Nice To Have

- **Spectator / shoutcaster araçları**
  - **Fizibilite**: Orta (observer mode var; UI ve packet gerekir).
- **Cross-channel event hub**
  - **Fizibilite**: Orta (P2P altyapısı var).
- **Dinamik event scripting**
  - **Fizibilite**: Orta (quest/lua güçlü ama sandbox şart).

## Değerlendirme Kriterleri (Bu kaynak için)

- **Protokol etkisi**: `packet.h` ve `packet_info` değişiyorsa client uyumluluğu riski artar.
- **DB etkisi**: `tables.h` / db handler değişiyorsa migration ve idempotency gerekir.
- **Exploit riski**: trade/refine/safebox/teleport ile birleşen her özellik ActionGuard’a bağlanmalı.

## Analysis Required

- Mevcut arena/battle arena/ladder/score sistemlerinin repo içindeki gerçek kapsamı ve DB tabloları.

