# 05 — Clean Infrastructure Blueprint (Hedef Mimari)

Bu blueprint, mevcut kaynak üstüne “uzun ömürlü, güvenli, sürdürülebilir” bir PvP sunucu altyapısı kurmak için önerilen hedef yapıyı tarif eder.

## 1) Hedef Prensipler

- **Sunucu otoriter**: Client sadece istek gönderir; server state/kuralları authoritative.
- **Tek protokol sözleşmesi**: Paketler versioned + ABI-stable; feature flag’ler protokole dokunmaz.
- **Domain sınırları**: Combat/Item/Quest/Movement gibi alanlar net API’lere sahip modüller.
- **Audit + Observability**: Her kritik aksiyon (trade/refine/teleport/drop) audit event üretir.

## 2) Önerilen Modüler Yapı (game tarafı)

Örnek hedef dizilim (mantıksal):

- `game/src/net/`
  - `Descriptor`, `PhaseMachine`, `PacketRouter`, `PacketValidator`
- `game/src/domain/character/`
  - Entity state + façade
- `game/src/domain/combat/`
  - Damage pipeline, hit logic, PvP rules, resist/element
- `game/src/domain/items/`
  - Inventory/equipment, item ops, refine, drop, persistence façade
- `game/src/domain/quest/`
  - QuestFacade + Lua sandbox wrapper
- `game/src/platform/`
  - logging, metrics, config, time/pulse adapter

> Bu bir refactor hedefidir; mevcut repo yapısı “tek `game/src`” altında da korunabilir ama **modül sınırları** kod içinde kurulmalı.

## 3) Paket Versiyonlama ve Uyumluluk

- **Packet registry**: Header→size→handler mapping tek yerden üretilir.
- **Versiyon alanı**: Login/handshake sırasında “protocol version” sabitlenir.
- **Feature negotiation**: Client yetenekleri “bitset” ile bildirilir; server bu bitset’e göre UI/opsiyon açar.
- **Kural**: `#if defined(FEATURE)` paket struct layout’unu değiştirmez; sadece handler davranışını etkiler.

## 4) Güvenlik Modeli

### 4.1 ActionGuard

Tek API: `CanPerform(action, context)` → allow/deny + reason.

- Actions: `Teleport`, `ChangeChannel`, `TradeOpen`, `TradeAccept`, `Refine`, `SafeboxOpen`, `DropItem`, `ShopOpen`…
- Context: pulse time, open windows, combat state, map attr, cooldowns, account restrictions.

### 4.2 Audit Log

Kritik olaylar:
- Item hareketleri (move/split/merge/equip/unequip/drop/pickup)
- Trade/exchange lifecycle
- Refine/cube/craft sonuçları
- Teleport/channel switch
- GM komutları / admin işlemleri

Alanlar:
- `account_id`, `player_id`, `ip`, `device_hash` (**analysis required**), `map`, `pos`, `action`, `before/after`, `correlation_id`.

## 5) Konfigürasyon Sistemi

- **Tek kaynak**: YAML/JSON/TOML fark etmez, ama schema doğrulamalı.
- **Sıcak reload**: event flag benzeri operasyonel ayarlar güvenli reload.
- **Domain config**:
  - Combat katsayıları
  - Drop oranları
  - Anti-exploit time locks
  - Rate limits (packet/action)

## 6) Logging / Metrics / Debugging

- **Structured logging** (JSON): `event`, `player_id`, `map`, `phase`, `packet_header`, `latency_ms`.
- **Metrics**:
  - Tick time p95/p99
  - Packet in/out rate
  - Delayed-save queue length ve flush latency
  - Disconnect reason dağılımı
- **Debug toggles**: test_server benzeri ama prod’da kontrollü.

## 7) DB Layer (db tarafı)

Hedef:
- Idempotent write ops
- Batch flush + backpressure
- Kritik ops’larda transaction veya “write-ahead log” yaklaşımı

Öneri:
- `ItemWriteService`: `upsert_item_state(item_id, owner_id, window, pos, sockets, attrs, version)`
- `CharacterWriteService`: `save_player_table(player_id, ...)`
- `EventFlagService`: domain’e ayrılmış flag set/get

## 8) Kod Standartları ve Güvenli Pointer Kullanımı

- Raw pointer yerine mümkünse `std::unique_ptr` / `std::shared_ptr` (mevcut mimari izin veriyorsa).
- Entity referanslarında “VID/PID tabanlı lookup” (dangling pointer riskini azaltır).
- Assertion’lar: “release safe” olacak şekilde log + soft fail.

## Analysis Required

- Mevcut build/CI altyapısı ve hangi C++ standardı kullanıldığı.
- DB şema sürümleme/migration mekanizması (var mı?).
- Client tarafı protocol version/feature set mekanizması (server ile nasıl eşleşiyor?).

