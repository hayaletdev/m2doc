# Metin2 Sunucu Kaynak Analizi — Master Index

Bu klasör, `ServerSource/hayaletdev-source` altındaki **game/db** sunucu kaynaklarının tersine mühendislik odaklı teknik analizini ve “global official-style PvP” hedefi için dönüşüm stratejisini içerir.

## Executive Summary (Kısa Yönetici Özeti)

- **Kaynak kalitesi (gerçekçi değerlendirme)**: Kod tabanı *özellik zengini* fakat **yüksek ölçüde makro-flag ile parçalanmış** ve “monolitik manager + dev sınıflar” (özellikle `CHARACTER`) tasarımına sahip. Bu, davranışların izlenmesini zorlaştırıyor ve regresyon riskini artırıyor.
- **Kullanılabilirlik / viabilite**: Bu kaynak, “global resmi kalite” PvP sunucu için **baz** olabilir; ancak **güvenlik, paket stabilitesi, veri tutarlılığı, izlenebilirlik ve modülerlik** tarafında ciddi bir stabilizasyon/hardening fazı olmadan doğrudan ölçekli üretim için güvenli değil.
- **En büyük teknik problemler**
  - **Aşırı koşullu derleme** (`common/service.h`): aynı davranışın farklı build’lerde farklı çalışması; test matrisi patlıyor.
  - **Packet protokol borcu**: `packet.h` içinde header çakışma riski ve feature-conditional struct layout’lar; client uyumluluğu kırılgan.
  - **Dev sınıflar / çapraz bağımlılık**: `CHARACTER`, `ITEM_MANAGER`, `quest::CQuestManager` birbirine çok sıkı bağlı; “yan etkiler” çok.
  - **Exploit yüzeyi**: trade/warp/refine/safebox zaman kilitleri gibi anti-duplication önlemleri var ama “tek noktadan güvenli state machine” yok; çok sayıda UI pencere/flag kombinasyonu var.
  - **Gözlemlenebilirlik**: log’lar var ama “olay korelasyonu, audit, metrik, izleme” üretim seviyesinde değil.
- **En güvenli dönüşüm yolu**
  - Önce **stabilizasyon + güvenlik hardening**: paket doğrulama, state/phase invariants, DB-write bütünlüğü, audit log, rate-limit.
  - Sonra **modülerleştirme**: combat, item, quest, movement gibi alanları sınırları net servis/modüllere ayırma; `CHARACTER` sorumluluklarını azaltma.
  - En sonda **PvP tasarım & ekonomi**: dengeleme framework’ü, anti-exploit ve operasyonel gözlemlenebilirlik ile birlikte.

> Not: Bu dokümanlar “koddan görülen” gerçek akışa dayanır. Kodu doğrudan inceleyemediğimiz veya repo içinde bulunmayan konular **analysis required** olarak işaretlenmiştir.

## Doküman Haritası

- `01_PROJECT_ARCHITECTURE_ANALYSIS.md`
- `02_FOLDER_AND_FILE_RESPONSIBILITIES.md`
- `03_TECHNICAL_DEBT_AND_RISK_REPORT.md`
- `04_REFACTOR_STRATEGY.md`
- `05_CLEAN_INFRASTRUCTURE_BLUEPRINT.md`
- `06_GLOBAL_OFFICIAL_PVP_SERVER_ROADMAP.md`
- `07_OFFICIAL_STYLE_DESIGN_PRINCIPLES.md`
- `08_SYSTEM_DEVELOPMENT_GUIDE.md`
- `09_PRIORITY_ACTION_PLAN.md`
- `10_FEATURE_IDEA_BACKLOG.md`

## Okuma Sırası (Öneri)

1. `01_...` (mimari + yaşam döngüsü)
2. `03_...` (risk/borç; neyin acil olduğu)
3. `04_...` + `05_...` (refactor planı + hedef mimari)
4. `06_...` (yol haritası)
5. `08_...` (günlük geliştirme kılavuzu)

