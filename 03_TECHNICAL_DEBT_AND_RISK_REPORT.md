# 03 — Teknik Borç ve Risk Raporu (CRITICAL/HIGH/MEDIUM/LOW)

Bu rapor, koddan gözlemlenen riskleri **üretim PvP** hedefiyle sınıflandırır. “Exploit/crash/maintainability” odaklıdır.

> Kapsam: `ServerSource/hayaletdev-source` (özellikle `game/src`, `common/`).

## CRITICAL

### 1) Packet protokol kırılganlığı (header çakışması + feature-conditional layout)
- **Belirti**: `packet.h` içinde header numaraları/struct’lar feature flag’lere göre değişiyor; kaynakta header çakışma riskine dair açık yorumlar var.
- **Etkisi**: Client uyumluluğu “build’e bağımlı” hale gelir; yanlış header/len parse → disconnect spam, potansiyel crash, exploit yüzeyi.
- **Kök neden**: “Tek protokol versiyonlama katmanı” yok; `#if defined(...)` ile protokol şekli değişiyor.
- **Öneri**: Paket versiyonlama + feature negotiation + “ABI-stable” struct’lar; server-side strict validation.

### 2) Aşırı koşullu derleme (test matrisi patlaması)
- **Belirti**: `common/service.h` çok geniş; combat/item/quest/network bile farklı compile yollarına bölünüyor.
- **Etkisi**: Prod build’de görülmeyen bug’lar; güvenlik düzeltmesi başka build’i kırabilir.
- **Öneri**: Feature flag’leri runtime-config’e taşıma (mümkün olanlar), compile flag sayısını azaltma, “golden build” standardı.

### 3) Monolitik `CHARACTER` ve çapraz yan etki yoğunluğu
- **Belirti**: `CHARACTER::Disconnect()` bir sürü sistemi aynı anda temizliyor; `ComputePoints()` reset→reapply; `Sync()` sectree+dungeon attr quest event’leri gibi çok yan etkili.
- **Etkisi**: Regresyon, race condition mantığı (single-thread olsa bile event/timer ile tutarsız state), exploit zincirleri.
- **Öneri**: Domain servisleri (MovementService, CombatService, InventoryService, QuestFacade) ve invariants.

### 4) Item persistence “delayed save” ve tutarlılık pencereleri
- **Belirti**: `CItem::Save()` → `ITEM_MANAGER::DelayedSave`, periyodik `Update()` flush; disconnect’te zorla flush var.
- **Etkisi**: Crash anında kayıp/dupe ihtimali, özellikle trade/refine/safebox gibi state geçişlerinde.
- **Öneri**: İşlem bazlı (transactional) item state, audit log, kritik aksiyonlarda senkron flush ve idempotent DB ops.

## HIGH

### 5) Anti-exploit mantığının dağınıklığı (pencere/flag kombinasyonları)
- **Belirti**: `CHARACTER::IsHack()` pulse-based time locks + `PreventTradeWindow()` flag setleri; ayrıca birçok sistem kendi penceresini ekliyor.
- **Etkisi**: Edge-case bypass; yeni UI eklenince güvenlik kuralı unutulabilir.
- **Öneri**: Tek merkez “ActionGuard” (teleport/channel switch/trade/refine/deposit) + state machine.

### 6) Combat formülleri “karışık + feature dallı”
- **Belirti**: `battle.cpp` içinde element/resist, job/race bonus, boss bonus/reduce, alignment bonus, acce vb. üst üste.
- **Etkisi**: Dengeleme zor; PvP için “kontrollü tuning” zor; exploit/abuse (stacking) riski.
- **Öneri**: Combat config tablosu + hesap pipeline’ını veri odaklı hale getirme; test harness.

### 7) Hareket/sectree hatalarında “phase close / Dead()” gibi sert sonuçlar
- **Belirti**: `Sync()` new sectree yoksa PC için `PHASE_CLOSE`, NPC için `Dead()`.
- **Etkisi**: Harita/sectree veri problemi anında kullanıcı disconnect; DoS benzeri etkiler.
- **Öneri**: Soft-recovery: safe warp, error counter, izolasyon.

### 8) Quest Lua güvenlik ve performans riski
- **Belirti**: Lua `io`, `debug` modülleri açılıyor; script’ler geniş yetkili.
- **Etkisi**: Yanlış yapılandırmada dosya erişimi / bilgi sızması; ağır script’ler tick’leri bozabilir.
- **Öneri**: Sandbox, izinli API, debug/io kapatma (prod), script time budget / watchdog.

## MEDIUM

### 9) Speed-hack kontrolünün sınırlı kapsamı
- **Belirti**: `battle.cpp` içinde `IS_SPEED_HACK` last attack time + anim speed üzerinden.
- **Etkisi**: Bazı saldırı tipleri/skill’ler veya latency edge-case’lerinde yanlış pozitif/negatif.
- **Öneri**: Sunucu authoritative rate-limit (action budget), skill bazlı cooldown doğrulama.

### 10) Log/observability parçalı
- **Belirti**: `sys_log/sys_err`, `LogManager` var; ama correlation id, structured audit, metrik yok.
- **Etkisi**: Exploit araştırması zor; prod incident’lerde kök neden yavaş bulunur.
- **Öneri**: Structured logging + request/session id, audit stream, metrikler (tick time, packet rate).

### 11) Global event flag’lerin çok amaçlı kullanımı
- **Belirti**: `questmanager.cpp` `SetEventFlag` içinde drop rate, day/night, banner, metinstone swap vb. çok farklı davranışlar tetikleniyor.
- **Etkisi**: “Flag değişti” yan etkisi tahmin edilemez; yanlış değer prod’u bozar.
- **Öneri**: Flag alanlarını domain’e böl (DropFlags, WorldFlags, OpsFlags) + validation.

## LOW

### 12) Kod hijyeni / tarihsel notlar
- **Belirti**: Birçok “fixme”, hard-coded vnum listeleri, yer yer dil karışıklığı.
- **Etkisi**: Uzun vadeli bakım maliyeti.
- **Öneri**: Konfig/tabloya taşıma, tek dil standardı, cleanup.

## Ek: Somut “koddan görülen” risk örnekleri

- **Disconnect sırasında sıralı cleanup**: Shop/arena/party/guild/quest/marriage + delayed save + affect save + safebox/mall close.
  - Buradaki bir null/dangling durum, logout crash’ine dönüşebilir.
- **Item destroy/save ayrımı**: Owner yoksa `HEADER_GD_ITEM_DESTROY` yazılıyor; owner varsa `HEADER_GD_ITEM_SAVE`.
  - Owner state’i yanlışsa “silme” yanlışlıkla tetiklenebilir (edge-case).

## Analysis Required

- `input_main.cpp` ve `char_item.cpp` üzerinde packet bazlı exploit analizi (dupe yolları, invalid TItemPos, refine/trade concurrency).
- DB tarafında item save/destroy işlemlerinin transaction/idempotency özellikleri.
- `CHARACTER::Damage/Attack/Dead` tam akışında (affect/death penalty/drop) exploit yüzeyleri.

