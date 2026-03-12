# 02 — Klasör ve Dosya Sorumlulukları

Bu doküman, özellikle `ServerSource/hayaletdev-source` içinde **hangi klasör/dosya neyi kontrol ediyor** sorusuna pratik cevap verir. Amaç: yeni sistem eklerken doğru yere dokunmak ve regresyon riskini azaltmak.

## 1) Üst Düzey Klasör Haritası

> Not: Bu repo içinde client/pack içerikleri de olabilir; burada analiz odağı sunucu kaynaklarıdır.

- **`ServerSource/hayaletdev-source/game/src/`**
  - **Game server** ana kodu: ağ, packet dispatch, world simülasyonu, entity/sectree, karakter, item, combat, quest, guild/party, p2p, log, event.
- **`ServerSource/hayaletdev-source/db/src/`**
  - **DB server/cache daemon**: MySQL bağlantıları, cache yönetimi, game ile DB arasındaki protokol (GD/DG), boot data üretimi.
- **`ServerSource/hayaletdev-source/common/`**
  - Paylaşılan protokol ve veri modelleri: `length.h`, `tables.h`, `service.h` (feature flags).
- **`ServerSource/hayaletdev-source/libthecore/` (muhtemel)**
  - Event loop/IO: heartbeat/fdwatch/pulse; tüm server bu çekirdeğe oturur. (dosya konumları: **analysis required**)
- **`ServerSource/hayaletdev-source/liblua/`**
  - Lua VM ve quest script derleme/çalıştırma altyapısı.
- **Diğer lib’ler (`libsql`, `libgame`, `libpoly`, `libserverkey`)**
  - Ortak işlevler, SQL wrapper, polinom/skill, server key/crypto vb. (detay: **analysis required**)

## 2) `game/src` Kritik Dosyalar (Yüksek Etki Alanları)

### 2.1 Giriş noktası ve omurga

- **`game/src/main.cpp`**
  - Game server startup, core manager init, socket bind, thecore init, DB bağlantısı.
  - “Sunucu ayakta mı?” sorusunun cevabı burada başlar.

### 2.2 Network / packet / phase

- **`game/src/packet.h`**
  - CG/GC/GG header enum’ları ve struct paket tanımları.
  - Feature flag’lere bağlı layout değişimleri: client uyumluluğu açısından kritik.
- **`game/src/packet_info.h/.cpp`**
  - Header → packet length/name/sequence meta bilgisi (runtime parsing’in temel taşı).
- **`game/src/desc.h/.cpp`**
  - `DESC`: socket IO, encrypt/sequence, phase switch, output buffer, character binding.
- **`game/src/desc_manager.h/.cpp`**
  - Connection accept/destroy, handshake key üretimi, IP ban/max user, client package crypto info.
- **`game/src/input.h`**
  - `CInputProcessor` hiyerarşisi; fazlara göre packet Analyze.
- **`game/src/input.cpp`**
  - Ortak packet parsing döngüsü + sequence check + header unknown handling.
- **`game/src/input_main.cpp`**
  - Oyun içi CG paket dispatch. (Büyük switch-case; exploit yüzeyi yüksek.)
  - **Bug fix’lerin çoğu** oyuncu aksiyonlarında burada çıkar.
- **`game/src/input_db.cpp`**
  - DB’den gelen DG paketlerini işleyen dispatch (boot, player load, guild, event flag, award…).

### 2.3 Character / movement / state

- **`game/src/char.h`**
  - `CHARACTER` sınıfı: oyuncu+NPC davranışlarının merkezi, stat/combat/item/quest bağları.
- **`game/src/char.cpp`**
  - Çok büyük, çok sorumluluk. Öne çıkan gerçek akışlar:
    - `SaveReal()` → `HEADER_GD_PLAYER_SAVE` + quest/marriage save
    - `Disconnect()` → cleanup + flush + affect save + safebox/mall close
    - `ComputePoints()` → reset + item/affect reapply + `ComputeBattlePoints()`
    - `Move()/Sync()` → sectree + dungeon attr event’leri + entity insert
    - `IsHack()` → trade/warp/refine/safebox/mailbox time-window blokları
- **`game/src/char_battle.cpp`**
  - `CHARACTER` tarafı “saldırı başlatma/hasar alma” glue kodu (combat sistemiyle temas noktası).

### 2.4 Combat

- **`game/src/battle.cpp`**
  - Hasar hesabı (AR/ER, weapon min/max, bonus/resist, element), speed-hack check, attackability.
- **`game/src/battle.h`**
  - Combat API, sabitler ve function prototipleri. (Detay: **analysis required**)
- **`game/src/pvp.*`**
  - PvP kuralları ve CanAttack kararlarının bir kısmı. (Detay: **analysis required**)

### 2.5 Item sistemi

- **`game/src/item.h/.cpp`**
  - `CItem` yaşam döngüsü, packet encode/update, socket/attr apply, expire event’leri, equip/unequip.
- **`game/src/item_manager.h/.cpp`**
  - Prototype table init, item create/destroy, delayed save → DB packet’leri, drop tabloları, special item group/attr group.
- **`game/src/char_item.cpp`**
  - `CHARACTER` ile item etkileşimi (use/move/drop/refine vb.). (Detay: **analysis required**)
- **`game/src/item_attribute.cpp`, `item_addon.*`**
  - Attribute roll/addon logic, random apply tabloları (feature’e bağlı).

### 2.6 Quest sistemi (Lua)

- **`game/src/questmanager.h/.cpp`**
  - Quest event dispatch, event flag yönetimi, PC state yönetimi, script send.
- **`game/src/questlua.cpp`**
  - Lua fonksiyon tabloları ve dünya etkileşim fonksiyonları (spawn, warp, highscore query, flag set).
- **`game/src/questlua_*.cpp`**
  - Domain’e göre Lua binding’leri (item, pc, npc, guild, dungeon…). (Detay: **analysis required**)

## 3) `db/src` Kritik Dosyalar

- **`db/src/Main.cpp`**
  - DB server startup, config load, DB connect, main loop.
- **`db/src/DBManager.*`**
  - MySQL bağlantı havuzları (player/account/common/hotbackup).
- **`db/src/ClientManager.*`**
  - Game’den gelen istekleri işlemesi; cache/flush. (Detay: **analysis required**)

## 4) `common/` Kritik Dosyalar

- **`common/service.h`**
  - Feature flag merkezi. Build varyantlarını belirler; test/uyumluluk maliyeti çok yüksek.
- **`common/length.h`**
  - Slot/limit/enum sabitleri: inventory boyutları, point türleri, chat türleri, map index vb.
- **`common/tables.h`**
  - DB ↔ game tabloları ve GD/DG paketleri: `TPlayerTable`, `TPlayerItem`, `TMobTable`, `TSkillTable`, `TItemTable`…

## 5) “Yeni Sistem Nereye Eklenmeli?” (Pratik Kılavuz)

- **Yeni client aksiyonu / yeni packet**
  - `packet.h` + `packet_info.cpp` (size/name/seq) + `input_main.cpp` dispatch + ilgili gameplay modülü
  - DB gerekiyorsa: `common/tables.h` + DB tarafı handler (db/src) + `input_db.cpp`
- **Yeni item tipi/özelliği**
  - `item.cpp` (behavior), `item_manager.cpp` (create/init), `char_item.cpp` (use/equip glue), gerekiyorsa quest binding (`questlua_item.cpp`)
- **Yeni combat kuralı**
  - `battle.cpp` (formüller) + `char_battle.cpp`/`char.cpp` çağrı noktaları + PVP manager (kurallar)
- **Yeni quest event’i**
  - `questmanager.cpp` event map + dispatch + `questlua.cpp`/`questlua_*.cpp` Lua API

## 6) “Bug Fix Genelde Nerede Çıkar?”

- **Duplication / trade/refine/safebox**: `char.cpp` (`IsHack`, window gating) + `char_item.cpp` + DB save/flush (`ITEM_MANAGER`)
- **Packet crash / invalid header**: `input.cpp`, `packet_info.cpp`, phase transitions (`desc.cpp`)
- **Combat dengesizlikleri**: `battle.cpp` (bonus/resist ve element hesapları)
- **Quest gariplikleri**: `questmanager.cpp` (suspend state, script send) + Lua binding’leri

## 7) Analysis Required

- `input_main.cpp`, `input_db.cpp`, `char_item.cpp` gibi büyük dosyalarda “hangi packet → hangi handler” haritasını tam çıkarmak.
- DB tarafında `ClientManager` ve query handler’ların (QID_*) net sorumluluk listesi.
- `libthecore` içindeki pulse/heartbeat/fdwatch entegrasyonunun dosya bazlı referans haritası.

