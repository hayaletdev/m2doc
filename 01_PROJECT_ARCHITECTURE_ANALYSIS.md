# 01 — Proje Mimari Analizi (Sunucu Nasıl Çalışır?)

Bu doküman, `ServerSource/hayaletdev-source` içindeki Metin2 sunucu kaynaklarının **gerçek çalışma akışını** (startup → network → gameplay → DB) açıklamayı hedefler.

## 1) Bileşenler ve Sınırlar

- **`game` (Game Server)**: oyuncu oturumları, dünya simülasyonu, combat, item, quest, P2P, tüm gameplay.
- **`db` (DB Server / Cache Daemon)**: MySQL bağlantıları, cache/flush, game’den gelen istekleri işleme, boot datasını game’e besleme.
- **`common/`**: paylaşılan sabitler, enum/struct tabloları (`length.h`, `tables.h`).
- **Lib’ler**: `libthecore` (event loop + fdwatch), `liblua` (quest scripting), `libsql` (DB erişim), vb.

## 2) Çalışma Yaşam Döngüsü (Özet)

### 2.1 Game startup

1. **Konfigürasyon** yüklenir (dosya isimleri/format: **analysis required**; `config.h` kullanımı var).
2. `libthecore` üzerinden **event loop** başlatılır (heartbeat/IO loop).
3. TCP/UDP/P2P socket’ler bind edilir, `fdwatch`’a eklenir.
4. `DESC_MANAGER` acceptor olarak yeni client bağlantılarını kabul eder.
5. Game, DB’ye `db_clientdesc` ile bağlanır; DB’den **boot** datası (proto/tables/event flags vb.) gelir.

### 2.2 DB startup

1. `config.txt` okunur.
2. `CDBManager` birden fazla MySQL şemasına bağlanır (`SQL_PLAYER`, `SQL_ACCOUNT`, `SQL_COMMON`, `SQL_HOTBACKUP`).
3. `CClientManager::MainLoop()` DB tarafı “ana döngü”dür: game’den gelen paketleri işler, cache/flush yürütür.

## 3) Network / Packet / Phase Akışı

### 3.1 Descriptor modeli (`DESC`)

- Her bağlantı bir `DESC` ile temsil edilir.
- `DESC::SetPhase()` bağlantının **PHASE** durumuna göre aktif `CInputProcessor`’ı değiştirir.
- `ProcessInput()` raw byte stream’i okur → (varsa) şifre çözer → `CInputProcessor::Process()`’e verir.
- `ProcessOutput()` output buffer’dan sokete yazar.

### 3.2 Input processor modeli (`CInputProcessor`)

Temel akış:

1. `CInputProcessor::Process()` input buffer’dan header okur.
2. `CPacketInfo` ile **paket boyu** bulunur (CG/GG/UDP için ayrı info sınıfları).
3. Header bilinmiyorsa veya length tutarsızsa: bağlantı kapatılır (anti-crash/anti-fuzz davranışı).
4. PHASE’e göre `Analyze()` çağrılır (`CInputHandshake`, `CInputLogin`, `CInputMain`, `CInputDB`, `CInputP2P`, vb.).

### 3.3 Güvenlik katmanları (gözlenen)

- **Handshake** (zaman senkronu/validasyon)
- `__IMPROVED_PACKET_ENCRYPTION__`: key agreement + cipher
- `__SEND_SEQUENCE__`: sequence mismatch → disconnect (paket reorder/tamper önleme)
- IP ban / max user gating (`DESC_MANAGER::AcceptDesc`)

> Packet tasarımında header numarası çakışma riskine dair uyarı yorumları var; bu protokol borcu dokümanlarda ayrıca ele alınır.

## 4) Gameplay Omurgası: Character ↔ Item ↔ Combat ↔ Quest

### 4.1 `CHARACTER` (merkez sınıf)

`CHARACTER` oyuncu ve NPC’lerin çoğu davranışını taşıyan “dev” sınıftır:

- **Persist**: `CreatePlayerProto()` ile `TPlayerTable` üretir; `SaveReal()` ile `HEADER_GD_PLAYER_SAVE` paketini DB’ye yollar.
- **Logout/disconnect cleanup**: `Disconnect()` içinde shop/arena/party/guild/quest/marriage cleanup, delayed save flush, affect save, safebox/mall close yapılır.
- **Stat recompute**: `ComputePoints()` “reset → item/affect/buff reapply → battle points” akışıdır.
- **Movement**: `Move()` → `Sync()`; `Sync()` sectree kontrolü, dungeon attr in/out quest event’leri, entity insert gibi yan etkilere sahiptir.
- **Anti-exploit**: `IsHack()` içinde safebox/exchange/refine/mailbox/pencere durumlarına göre teleport/channel switch vb. engeller (pulse-based).

### 4.2 Item yaşam döngüsü (`CItem`, `ITEM_MANAGER`)

Gözlenen tasarım:

- `CItem::Save()` **hemen DB’ye yazmaz**; `ITEM_MANAGER::DelayedSave(this)` ile set’e ekler.
- `ITEM_MANAGER::Update()` belirli aralıklarla (tick) delayed set’i flush eder:
  - **Owner yoksa**: `HEADER_GD_ITEM_DESTROY` ile DB’ye “delete” yazar.
  - Owner varsa: `HEADER_GD_ITEM_SAVE` ile `TPlayerItem` yazar.
- `CHARACTER::FlushDelayedSaveItem()` disconnect sırasında tüm inventory/equipment/dragon-soul/belt item’larını `FlushDelayedSave()` ile zorla yazar.

Bu model, performans için iyi; ancak crash/consistency pencereleri ve dup/exploit yüzeyleri doğurabilir (bkz. risk raporu).

### 4.3 Combat hesapları (`battle.cpp`, `char_battle.cpp`)

`battle.cpp` içinde görülen gerçek hatlar:

- **Hedeflenebilirlik**: `battle_is_attackable()`:
  - dead/observer check
  - safezone (`ATTR_BANPK`) check
  - guild war / arena / castle / PvP manager kararları
- **Melee saldırı**: `battle_melee_attack()`:
  - distance valid + mob hit range/attack range türevleri
  - timed event cancel (recall vb.)
  - `battle_hit()` → `CalcMeleeDamage()` → victim `Damage()`
- **Damage pipeline**:
  - `CalcAttackRating()` (DX/level tabanlı AR/ER)
  - `CalcMeleeDamage()`:
    - weapon min/max + polymorph + refine bonus + party bonus + acce bonus + attacker bonus %’leri
    - `CalcAttBonus()` (race/job bonusları, element vs resist, boss bonus/reduce, alignment bonus)
    - defense çıkarımı → final `CalcBattleDamage()` (şu an “LV delta” kapalı gibi; doğrudan iDam döndürüyor)
  - `battle_hit()`:
    - `NormalAttackAffect()` (poison/bleeding/stun/slow)
    - weapon subtype resist uygulaması
    - `pkVictim->Damage(attacker, iDam, DAMAGE_TYPE_NORMAL)`

### 4.4 Quest sistemi (Lua, event bazlı)

`quest::CQuestManager`:

- Lua state açar (`InitializeLua`) ve modül tablolarını register eder (pc, npc, party, guild, dungeon, item vb.).
- Quest event türlerini string → enum map ile kurar (kill/login/logout/timer/click/use/pick…).
- `Kill/Login/Logout/UseItem/PickupItem/...` fonksiyonları “PC bağla → CheckQuestLoaded → NPC script dispatch” şeklinde çalışır.
- `questlua.cpp` içinde Lua fonksiyonlarıyla dünya etkileri üretilir (mob spawn, warp, flag set, highscore query vb.).

## 5) DB Etkileşimi: Paketleşmiş Cache Modeli

- Game → DB: `db_clientdesc->DBPacket(...)` ile `GD` header’ları (ör. `HEADER_GD_PLAYER_SAVE`, `HEADER_GD_ITEM_SAVE`, `HEADER_GD_SET_EVENT_FLAG`).
- DB → Game: `DG` header’ları ile boot ve runtime update’ler (**detay için** `input_db.cpp` / `tables.h` — bu dokümanın kapsamı özet).

## 6) “Sunucu nasıl çalışır” Akış Diyagramı (Metinsel)

1. Client bağlanır → `DESC` oluşur → `PHASE_HANDSHAKE`
2. Handshake + version + login → `PHASE_LOGIN/SELECT/LOADING`
3. Player load → `CHARACTER` bind → `PHASE_GAME`
4. Oyun içi packet’ler → `CInputMain::Analyze()` → gameplay sistemleri (combat/item/quest/move…)
5. Periyodik:
   - event loop tick
   - delayed item save flush (`ITEM_MANAGER::Update()`)
   - character save (zamanlama: **analysis required**)
6. Logout/disconnect:
   - `CHARACTER::Disconnect()` → cleanup + `SaveReal()` + item flush + affect save

## 7) Analysis Required (Boşluklar)

- Konfig yükleme dosyaları ve formatı (game + db tarafı) tam döküm.
- `CInputMain` switch-case ile hangi CG paketlerinin hangi fonksiyonlara bağlandığı (dosya büyük; ayrı hedefli analiz gerekir).
- `CHARACTER::Damage/Attack/Dead` fonksiyonlarının tam içeriği (dosya boyutu nedeniyle parça parça analiz).

