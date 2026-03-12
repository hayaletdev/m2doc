# 04 — Refactor Stratejisi (Güvenli Dönüşüm Planı)

Bu strateji, mevcut kaynağı “global official-style PvP” hedefi için **minimum riskle** modernize etmeyi amaçlar. Öncelik: **stabilizasyon → güvenlik → modülerlik → hız**.

## 0) İlkeler

- **Davranış koruma**: İlk fazlarda “aynı gameplay” korunur; sadece crash/exploit/observability iyileştirilir.
- **Tek golden build**: Compile-time feature seti daraltılır; prod için tek standart build hedeflenir.
- **Ölçmeden değiştirme yok**: Paket oranı, tick time, DB flush gecikmesi, disconnect nedenleri ölçülür.

## 1) Faz 1 — Stabilizasyon (0–3 hafta)

### Hedefler
- Prod crash’leri ve “kapanan bağlantı” (PHASE_CLOSE) kaynaklarını görünür kılmak.
- Paket parse ve state geçişlerinde invariants eklemek.

### Teknik işler
- **Packet validation katmanı**
  - Header→size doğrulamasını genişlet (varsa already) ve “unknown header” için rate-limit/log sampling ekle.
  - `packet.h` / `packet_info.cpp` tutarlılık kontrolü (build-time assert + CI aracı).
- **State machine doğrulaması**
  - `DESC::SetPhase` geçiş kurallarını tanımla (hangi phase’ten hangisine).
  - `CInputMain` kritik packet’lerde “phase/state precondition” kontrolü.
- **Observability**
  - Disconnect reason standartlaştırma (`Disconnect("...")`): enum + analytics.
  - Tick time, delayed item save kuyruğu boyutu, DB round-trip ölçümü.

## 2) Faz 2 — Güvenlik Hardening (3–8 hafta)

### Hedefler
- Duplication/exploit yüzeyini azaltmak.
- Quest Lua ve admin/ops komutlarını prod güvenli hale getirmek.

### Teknik işler
- **ActionGuard (tek kapı)**
  - Teleport/channel switch/trade/refine/safebox/mall gibi aksiyonlar için tek “guard” API.
  - `CHARACTER::IsHack` ve `PreventTradeWindow` mantığını bu katmanda merkezileştir.
- **Item persistence güçlendirme**
  - Kritik aksiyonlarda (trade/refine/safebox) “transaction-like” idempotent DB ops tasarla.
  - `ITEM_MANAGER::DelayedSave` için “flush reason” ve “ownership invariants” ekle.
- **Lua sandbox**
  - Prod’da `io`/`debug` kapatma; whitelist API.
  - Script execution time budget (watchdog) ve yoğun script loglama.

## 3) Faz 3 — Modülerleştirme (8–16 hafta)

### Hedefler
- `CHARACTER` monolitini azaltmak.
- Combat ve item davranışlarını daha test edilebilir hale getirmek.

### Teknik işler
- **Domain servisleri**
  - `InventoryService`, `EquipmentService`, `MovementService`, `CombatService`, `QuestFacade` gibi sınırlı API’ler.
  - `CHARACTER` içinde sadece “entity state + façade” bırakma.
- **Combat pipeline ayrıştırma**
  - `battle.cpp` hesaplarını “data-driven” hale getirme: katsayı tabloları/config.
  - PvP/PvE kural ayrımı netleştirme.
- **Packet handler izolasyonu**
  - `input_main.cpp` içindeki handler’ları “use-case” fonksiyonlarına böl; her handler için doğrulama şablonu.

## 4) Faz 4 — Teknik Borç Temizliği ve Performans (16+ hafta)

- Compile-time feature flag sayısını azaltma; runtime config standardı.
- Hot path profil: combat (damage), movement sync, item flush, quest dispatch.
- DB query optimizasyonu ve cache flush stratejisi (db server).

## 5) Minimal-risk İyileştirmeler (Hemen yapılabilir)

- `ComputePoints()` ve item `ModifyPoints()` çağrı yollarında “double-apply” risklerine karşı assert/log.
- `Sync()` sectree bulunamadığında soft fallback (safe warp) değerlendirmesi.
- `ITEM_MANAGER::SaveSingleItem()` owner/window kararlarının audit log’u.

## 6) “Yüksek Etki / Yüksek Risk” Değişiklikler (Sonra)

- Packet protokol versiyonlama ve struct layout stabilizasyonu (client uyumluluğu kırabilir).
- Quest sistemini tamamen ayrı process/service yapma (çok büyük mimari değişim).

## Analysis Required

- Mevcut build varyantlarının listesi ve prod’da hangilerinin aktif olduğu.
- `input_main.cpp` handler matrisi (packet→handler→domain) çıkarılmadan büyük modülerleşme yapılmamalı.

