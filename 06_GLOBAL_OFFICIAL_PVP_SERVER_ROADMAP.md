# 06 — Global Official PvP Sunucu Roadmap’i

Bu roadmap, mevcut kaynağı “global resmi kalite” PvP sunucuya dönüştürmek için fazlı bir mühendislik planıdır.

## Faz 1 — Source Stabilization

- **Amaçlar**
  - Crash oranını düşürmek, disconnect nedenlerini görünür kılmak.
  - Golden build + release pipeline oluşturmak.
- **Teknik görevler**
  - Structured log + disconnect reason standardı
  - Packet parse ve phase invariants
  - Tick time / delayed-save / DB RTT metrikleri
  - Minimal fuzz test: header/length/sequence (offline)
- **Bağımlılıklar**
  - `packet_info` ve input pipeline anlaşılmış olmalı
- **Riskler**
  - Feature flag kombinasyonları nedeniyle regressions
- **Çıktılar**
  - “Stabil baseline build”, ölçülebilir SLO’lar (tick p99, crash-free hours)

## Faz 2 — Security Hardening

- **Amaçlar**
  - Dup/exploit yüzeyini azaltmak, auditability sağlamak.
- **Teknik görevler**
  - ActionGuard merkezi (teleport/trade/refine/safebox)
  - Audit log altyapısı (item hareketleri, trade, refine)
  - Lua sandbox (io/debug kapalı, whitelist API, time budget)
  - Rate limit: packet/action
- **Bağımlılıklar**
  - Stabilizasyon + ölçüm katmanı
- **Riskler**
  - Yanlış pozitif bloklar (oyuncu şikâyeti) → iyi telemetry şart
- **Çıktılar**
  - Audit event stream, exploit araştırılabilirlik, güvenli ops kontrolü

## Faz 3 — Core Gameplay Stabilization

- **Amaçlar**
  - Movement/combat/item/quest davranışlarını deterministik ve debug edilebilir yapmak.
- **Teknik görevler**
  - `ComputePoints`/`ModifyPoints` double-apply testleri
  - `Sync` sectree failover stratejisi
  - Item persistence kritik aksiyonlarda idempotent yazımlar
  - Quest event dispatch performans ölçümü
- **Bağımlılıklar**
  - ActionGuard + audit
- **Riskler**
  - Legacy edge-case’leri kırma
- **Çıktılar**
  - Daha az “random bug”, daha öngörülebilir gameplay

## Faz 4 — PvP Balance Framework

- **Amaçlar**
  - Combat formüllerini kontrollü tune edilebilir hale getirmek.
- **Teknik görevler**
  - Combat katsayılarını config tablosuna taşıma (data-driven)
  - PvP/PvE kural ayrımı
  - Hit/damage pipeline test harness (simülasyon)
  - Element/resist ve job/race bonuslarının audit edilebilir açıklaması
- **Bağımlılıklar**
  - Combat pipeline ayrıştırması
- **Riskler**
  - Meta değişimleri; oyuncu algısı
- **Çıktılar**
  - Patch-by-patch dengeleme, A/B test altyapısı (opsiyonel)

## Faz 5 — Economy Design

- **Amaçlar**
  - Enflasyon kontrolü, item/gold sink’leri, marketplace güvenliği.
- **Teknik görevler**
  - Drop rate ve event flag’lerin domain’e ayrılması
  - Auction/shop logları + fraud tespit
  - Sink kaynakları (refine fee, repair, cosmetic, seasonal)
- **Bağımlılıklar**
  - Audit log + monitoring
- **Riskler**
  - Yanlış sink → oyuncu kaybı
- **Çıktılar**
  - Ekonomi dashboard’ları

## Faz 6 — Progression Design

- **Amaçlar**
  - PvP odaklı adil progression; pay-to-win algısını azaltmak.
- **Teknik görevler**
  - EXP/level curve config
  - Gear progression ve caps
  - Yeni oyuncu onboarding görevleri (quest)
- **Bağımlılıklar**
  - Quest güvenliği + data-driven config
- **Riskler**
  - Eski sistemlerle çakışma (feature flags)
- **Çıktılar**
  - Denge ve retention artışı

## Faz 7 — Content Systems

- **Amaçlar**
  - Sezonluk içerik, PvP modları, event sistemleri.
- **Teknik görevler**
  - In-game event manager standardizasyonu
  - Dungeon/arena sistemlerinde izole kurallar
  - Reward tabloları ve abuse önlemleri
- **Bağımlılıklar**
  - ActionGuard + audit
- **Riskler**
  - Exploit ile reward abuse
- **Çıktılar**
  - Sezon planı + içerik pipeline

## Faz 8 — Anti-cheat / Anti-exploit

- **Amaçlar**
  - Server authoritative aksiyon doğrulama, abuse tespiti.
- **Teknik görevler**
  - Davranışsal anomali tespiti (packet/action rate, trade graph)
  - Speedhack check genişletme (action budget)
  - Client package crypto mekanizmalarının devreye alınması/yenilenmesi (**analysis required**)
- **Bağımlılıklar**
  - Telemetry + audit
- **Riskler**
  - False positive ban
- **Çıktılar**
  - Ban pipeline + appeal süreci

## Faz 9 — Monitoring and Operations

- **Amaçlar**
  - 7/24 operasyon, hızlı incident müdahalesi.
- **Teknik görevler**
  - Metrics/alerting (tick p99, DB lag, disconnect spikes)
  - Log aggregation + correlation id
  - Canary deploy ve rollback
- **Bağımlılıklar**
  - Structured log/metrics
- **Riskler**
  - Ops borcu birikimi
- **Çıktılar**
  - NOC dashboard, runbook’lar

## Faz 10 — Global Launch Preparation

- **Amaçlar**
  - Bölgesel konfig, ölçek, güvenlik, stres test.
- **Teknik görevler**
  - Load test (concurrency, packet flood)
  - DB failover/backup test
  - Region shard/channel stratejisi (P2P) (**analysis required**)
- **Bağımlılıklar**
  - Stabil + secure baseline
- **Riskler**
  - Launch-day overload
- **Çıktılar**
  - Global release checklist + readiness review

