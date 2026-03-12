# 08 — Sistem Geliştirme Kılavuzu (Güvenli Yeni Özellik Ekleme)

Bu kılavuz, bu kaynak üzerinde yeni sistem eklerken “client uyumluluğu + DB + güvenlik + test” ekseninde bir kontrol listesi sağlar.

## 1) Yeni Client→Server Packet Eklemek

- **Sunucu protokolü**
  - `game/src/packet.h`: yeni `HEADER_CG_*` ve struct
  - `game/src/packet_info.cpp`: header→size/name/sequence kaydı
- **Dispatch**
  - `game/src/input_main.cpp`: `switch(bHeader)` içine handler ekle
- **Doğrulama**
  - Phase precondition: sadece `PHASE_GAME` gibi uygun fazlarda kabul et
  - Length ve alan doğrulaması (range check, enum check)
  - Rate limit (action budget)
- **Güvenlik**
  - Trade/refine/warp gibi kritik alanlara dokunuyorsa ActionGuard entegrasyonu
  - Audit event üret

## 2) Yeni DB Etkileşimi Eklemek

- **Ortak model**
  - `common/tables.h`: yeni GD/DG header ve struct (gerekiyorsa)
- **Game→DB**
  - `db_clientdesc->DBPacket(...)` çağrısı ve payload
- **DB→Game**
  - `game/src/input_db.cpp` DG handler
  - `db/src` tarafında request handler (dosya/yer: **analysis required**)
- **Şema**
  - MySQL migration süreci (var mı?) **analysis required**
- **Idempotency**
  - Tekrar gelen istekler aynı sonucu üretmeli (crash/retry senaryoları)

## 3) Yeni Item/Sistem Eklemek

- **Item davranışı**
  - `item.cpp`: equip/unequip/use/expire/modify points
  - `item_manager.cpp`: create/init ve special group bağları
  - `char_item.cpp`: karakter üstünden kullanım/move/drop/refine glue
- **Persist**
  - `CItem::Save()` delayed-save modelini unutma
  - Kritik aksiyonlarda flush veya “transaction-like” yazım kuralı (roadmap)
- **Client uyumluluğu**
  - Packet’ler ve UI gereksinimleri client tarafında da değişir (**analysis required**)

## 4) Quest / Lua ile Yeni İçerik

- **Event tipi**: `questmanager.cpp` event map’e yeni event eklemek
- **Lua API**: `questlua.cpp` ve `questlua_*.cpp` içine güvenli fonksiyon eklemek
- **Güvenlik**
  - Prod’da `io/debug` kapalı; whitelist
  - Script time budget

## 5) Test Planı (Minimum)

- **Packet fuzz**: unknown header/len/sequence
- **Regression**: login→select→loading→game; warp; trade; refine; safebox; logout
- **Exploit senaryoları**
  - Trade sırasında channel switch denemesi
  - Safebox aç-kapa + teleport spam
  - Refine → teleport → reconnect
  - Item move ile invalid `TItemPos` denemeleri (server reject)
- **Load test**
  - Packet rate + tick time
  - DB flush gecikmesi

## 6) “Nereye Dokunmalıyım?” Kısa Harita

- Packet/dispatch: `packet.h`, `packet_info.cpp`, `input_main.cpp`
- DB protokol: `tables.h`, `input_db.cpp`, `db/src/*`
- Combat: `battle.cpp`, `char_battle.cpp`
- Item: `item.cpp`, `item_manager.cpp`, `char_item.cpp`
- Quest: `questmanager.cpp`, `questlua.cpp`

## Analysis Required

- Bu repoda client kaynakları ve patch pipeline mevcutsa, paket değişikliklerinin client-side etkileri belgelenmeli.
- DB migration mekanizması ve prod ops workflow tanımlanmalı.

