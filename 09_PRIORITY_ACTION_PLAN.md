# 09 — Öncelikli Aksiyon Planı (İlk 30 Mühendislik Görevi)

Bu liste “global PvP” hedefiyle **ilk 30** somut işi sıralar. Üç dilim: **Immediate**, **First release öncesi**, **After launch**.

## Immediate (1–10)

1. **Golden build tanımı**: `common/service.h` flag setini dondur, prod build standardı çıkar.
2. **Disconnect reason standardı**: tek enum + log alanları + dashboard.
3. **Packet registry doğrulaması**: `packet_info.cpp` ile `packet.h` tutarlılık kontrol script’i/CI.
4. **Phase invariant kontrolleri**: `DESC::SetPhase` geçiş kuralları ve kritik packet’lerde precondition.
5. **Structured logging temeli**: JSON log + correlation id (account/player/session).
6. **Metrics temel seti**: tick p95/p99, packet rate, DB RTT, delayed-save queue.
7. **ActionGuard v0**: teleport/channel switch için merkezi guard (mevcut `IsHack` ile paralel).
8. **Audit log v0**: trade/refine/teleport için minimal audit event.
9. **Lua prod güvenliği**: `io/debug` modüllerini prod’da kapatacak config/compile gate.
10. **Crash triage**: en sık sys_err kaynaklarını topla; top-5’i düzeltme sprint’i.

## Before first release (11–22)

11. **Packet rate-limit**: spam packet’ler için global + handler bazlı limit.
12. **Item persistence hardening**: trade/refine/safebox işlemlerinde idempotent DB yazım tasarımı.
13. **Delayed-save backpressure**: queue büyürse throttle + alarm.
14. **Combat pipeline test harness**: `CalcMeleeDamage/CalcAttBonus` simülasyon testleri.
15. **PvP/PvE ayrımı**: `battle.cpp` içinde kural ayrıştırma; configleştirme başlangıcı.
16. **Quest time budget**: Lua script execution watchdog + slow script log.
17. **`input_main.cpp` handler haritası**: packet→handler→domain envanteri (dokümantasyon + güvenlik review).
18. **Inventory/ItemPos doğrulama**: tüm item hareket paketlerinde range/type check standardı.
19. **Teleport güvenliği**: map attr/sectree failover; safe warp politikası.
20. **Ops komutları sertleştirme**: GM seviyeleri, komut audit’i, rate-limit.
21. **DB health checks**: reconnect/backoff, slow query log standardı.
22. **Release pipeline**: canary + rollback; config drift önleme.

## After launch (23–30)

23. **Feature flag azaltma**: compile-time flag’leri runtime config’e taşıma planı.
24. **Modülerleştirme 1**: MovementService + InventoryService çıkarımı (CHARACTER sorumluluğu azaltma).
25. **Modülerleştirme 2**: CombatService + PvPRules modülü.
26. **Audit genişletme**: item graph/trade graph analizi, fraud detection.
27. **Anti-cheat davranış analitiği**: action budget anomaly, speedhack genişletme.
28. **Economy dashboard**: gold üretim/sink, drop rate, refine tüketimi.
29. **Load/stress test otomasyonu**: nightly scenario run.
30. **Protocol versioning rollout**: client uyumluluğu kırmadan versiyonlama geçişi (kademeli).

## Analysis Required

- “En sık exploit” ve “en sık crash” gerçek prod loglarına göre sıralama yapıldığında bu liste yeniden optimize edilmeli.

