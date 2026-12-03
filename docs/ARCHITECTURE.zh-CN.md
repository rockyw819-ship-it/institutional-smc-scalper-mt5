# YANSTD EA — System Architecture & Development Conventions

# YANSTD EA 系统架构与开发约定

本文保留英语、印尼语原文及原编号，中文译文紧跟对应内容。审计和预设章节记录当时的版本约定，后续修订见相应章节。

> **Tujuan dokumen ini:** menjadi "peta" tunggal untuk YANSTD EA (MetaTrader 5) supaya
> siapapun/vendor AI apapun (Claude, GPT, Gemini, dll.) yang melanjutkan development bisa
> langsung mengikuti pola yang sudah ada — **tanpa** menebak ulang arsitektur atau
> menciptakan konvensi baru yang bertabrakan dengan kode lama. Tempelkan file ini di awal
> setiap sesi/prompt ketika berpindah vendor AI.

**文档目的。** 为 YANSTD EA（MetaTrader 5）维护统一的架构参考。无论何人或哪个 AI（Claude、GPT、Gemini 等）继续开发，都可以沿用已有模式，避免重新猜测架构或引入与旧代码冲突的约定。切换 AI 时，把本文放在会话或提示词开头。
>
> Dokumen ini berisi **aturan dan pola yang berlaku sekarang**, bukan riwayat perubahan.
> Jejak audit ("apa yang salah dan kenapa diperbaiki") ada di [CHANGELOG.md](CHANGELOG.md).
> Source hanya menyimpan rationale desain yang masih dipakai maintainer.

本文记录当前规则和模式。关于曾有什么问题及修复原因的审计历史，见 [CHANGELOG.md](../CHANGELOG.md)。源码保留维护者仍在使用的设计依据。
>
> **Identitas rilis aktif:** `#property version` **4.52** / `YANSTD_VERSION` **`4.52.0`** (2026-09-18). Champion berjalan: **G27B** (TP1RR 1.5, MaxPos 3, +$9,196, PF 1.34, 1,309 trade, 2020.01–2026.08) — lihat `FINAL.md` dan §63. V17 (+$7,090) adalah juara Gen-17, sudah dilampaui. Titik
> identitas disinkronkan oleh `Tools/sync_version.py` dari `YANSTD_VERSION`. Exit/SL/grade: §33. Holdout/recovery/throttle: §34. Setup mode: §10 overlay + `InpSetupMode`. v4.46 jam/SL/log/mode: `CHANGELOG.md`. v4.47 audit CRITICAL+HIGH: §37. Audit lanjutan H/M/L: §40. OTE 0.786 + QML close: §41. Audit 4.47.4 (freshness Mode 2, FVG fill, desync hard-stop): §42. Audit 4.47.5 (ADX fail-closed, OnTimer mark, alert cap, lot reject): §43. Mode 2 grade D palsu: §44. Visual HH/HL/LH/LL + BOS/CHoCH: §45. Preset .set: §46. Kontrak sizing grade maksimum 2.00x (koreksi H-2): §47. FVG wajib pada OB M5+, opsional pada M3 (H3-FVG): §48. FVG lifecycle: satu aturan CE 50%, hapus grace 80% (koreksi §42): §49. ATR historis per-shift untuk klasifikasi zona (H1): §50. Target STAGED/FIXED_RR tidak pulih setelah restart (H4): §51. Tooling: §26. GUI: §10 + §27. 24h Session V15 Champion: §60. V17 BlockOverlap OFF: §62. G27B champion: §63. Filter Overlap + whitelist variant MSNR: §59.

**当前版本标识。** 2026-09-18 的属性版本为 4.52，内部版本为 4.52.0。当前优胜预设是 G27B（TP1RR 1.5、最大持仓 3、净利 9,196 美元、PF 1.34、1,309 笔，2020.01–2026.08），见 FINAL.md 和第 63 节。V17 净利 7,090 美元，是已被超越的 Gen-17 优胜预设。Tools/sync_version.py 从 YANSTD_VERSION 同步版本。退出、止损和评级见第 33 节，留出验证、恢复和节流见第 34 节。设置模式见第 10 节图层及 InpSetupMode。v4.46 时段、止损、日志和模式见 CHANGELOG。v4.47 关键与高级审计见第 37 节，后续高、中、低审计见第 40 节。第 41 至 51 节依次记录 OTE 0.786 与 QML 收盘确认、4.47.4 审计、4.47.5 审计、模式 2 的评级 D、结构显示、预设、等级手数上限 2 倍、分周期 OB 的 FVG 要求、50% CE 生命周期、按历史 shift 取 ATR、重启后的目标恢复。操作工具见第 26 节，GUI 见第 10、27 节，全天 V15、关闭重叠限制的 V17 和 G27B 分见第 60、62、63 节。时段重叠过滤和 MSNR 变体白名单见原文指向的第 59 节。

---

## 1. Ringkasan Sistem

## 1. 系统概述


YANSTD adalah Expert Advisor (EA) MT5 auto-trading dengan strategi hybrid MSNR + SMC (Simplified):

YANSTD 是在 MT5 上运行的自动交易 EA，采用简化的 MSNR 与 SMC 混合策略。


- **[Bias Arah] King SNR (default H4/H1, v4.34 — lihat §17.7 + §23):** King SNR yang belum termitigasi menentukan arah (Buy/Sell) yang diizinkan untuk dicari entry-nya. Bukan lagi tempat entry presisi, melainkan filter bias arah HTF dengan invalidasi buffer dan zona yang diskalakan secara dinamis oleh ATR. TF-nya genuinely configurable lewat `InpKingSNR_PrimaryTF`/`InpKingSNR_SecondaryTF` (default **H4 primary / H1 fallback**, sesuai rumus-teknis Tahap 0: H4 menang jika keduanya aktif).

**方向偏向。** 默认用 H4/H1 的 King SNR（v4.34，见第 17.7、23 节）。未缓解的 King SNR 决定允许寻找多单还是空单，充当高周期方向过滤。失效缓冲和区域随 ATR 调整。两个周期可通过 `InpKingSNR_PrimaryTF` 和 `InpKingSNR_SecondaryTF` 配置，默认 H4 优先、H1 备用，两者同时有效时采用 H4。

- **[Zona Kandidat / Layer 1 MSNR]:**
  - Peta primer: A-level, V-level, OCL/gap, SBR/RBS, dan QML. King SNR tetap filter cerita HTF, bukan zona entry.
  - OB / FVG M15 adalah Layer 2 (eksekusi/konfirmasi), bukan pengganti peta MSNR.
  - QML memakai pita shoulder `0.10 × ATR(M15,14)` dan menyimpan harga head untuk SL. Sejak v4.47.3, tembus first high/low QML wajib dikonfirmasi **close** (bukan wick pivot ke-4) — lihat §41.
  - Default OTE ketat: `InpRequireZoneOTE=true`, window midpoint **0.618–0.786** (`InpMSNROTEFibMin` / `InpMSNROTEFibMax`; v4.47.3). Token varian deep tetap `FIB_790`.

**候选区与第一层 MSNR。** 主地图包括 A、V、OCL／缺口、SBR／RBS 和 QML。King SNR 仍负责高周期方向。M15 OB／FVG 属于第二层执行确认，MSNR 地图独立保留。QML 左肩区域宽度按 `0.10 × ATR(M15,14)`，同时保存头部价格供止损参考。自 v4.47.3 起，QML 首个高低点的突破以收盘确认，见第 41 节。默认严格 OTE，区域中点窗口为 0.618–0.786，由 `InpMSNROTEFibMin` 和 `InpMSNROTEFibMax` 控制，深回撤变体标识仍为 `FIB_790`。

- **[Overlap Logic Gate]:**
  - Setiap zona peta Layer 1 yang bisa di-entry wajib beririsan dengan OB/FVG M15 jika `InpUseLayer2M15Gate=true`.
  - Key level tipis memakai overlap vs kotak M5; QML lebar tetap bisa memakai containment.

**重叠检查。** 启用 `InpUseLayer2M15Gate` 时，可交易的第一层地图区域必须与 M15 OB 或 FVG 有交集。窄关键价位与 M5 框做重叠检查，宽 QML 区也可走包含判断。

- **[Refinement] M5 Refinement (Layer 3):** Mempersempit zona M15 yang sudah qualified ke ukuran OB M5 yang belum termitigasi. Sejak v4.34 default-nya **containment ketat** `Zona_OB_M5 ⊆ Zona_M15` (`InpRequireM5ContainedInM15=true`); `false` mengembalikan overlap + toleransi ATR.

**第三层 M5 细化。** 将合格的 M15 区域缩小至未缓解的 M5 OB。自 v4.34 起，默认要求 M5 OB 完全位于 M15 区域。将 `InpRequireM5ContainedInM15` 关闭可按重叠与 ATR 容差处理。

- **[Trigger] M3 Confirmation Trigger (Layer 4):** Sweep M3 dan CHoCH M3 memberi konteks kualitas tertinggi di dalam Zona_Final. Jika `InpScanAllPOIsWhenNoTrigger=true` (default), ketiadaan trigger itu tidak membatalkan retest: EA tetap boleh memasang limit pada OB/FVG parent yang masih valid. Set `false` untuk membuat sweep+CHoCH menjadi gerbang wajib. `InpRequireM3Sweep=true` tetap mengatur trigger M3 ketika trigger itu dipakai; set `false` untuk CHoCH-only.

**第四层 M3 确认。** M3 扫荡和 CHoCH 是最终区的高质量信号。默认开启 `InpScanAllPOIsWhenNoTrigger` 时，即使没有该触发，也可在仍有效的上级 OB 或 FVG 回测位置挂限价单。关闭后，扫荡与 CHoCH 成为强制条件。走 M3 触发路径时由 `InpRequireM3Sweep` 决定是否要求扫荡，关闭则只需 CHoCH。

- **[SL / TP] v4.46 `EXIT_STRUCTURAL_POI`:** SL = struktur zone + buffer ATR, lalu batas volatilitas **0,35–2,50 × ATR M15** (`InpUseATRStopBounds`). `InpMinSLPips` / `InpMaxSLPips` default **0 = off** (bukan 25–70). Isi angka pip hanya jika ingin pagar cadangan di atas ATR. TP broker = target MSNR lawan M15 (`GetStructuralTarget`). Di **+80 pip** tutup sampai sisa **0,01**, SL ke BE; runner 0,01 ke target atau TP terbuka jika target tidak ada. TP RR 0.9/1.6/4R, trail-setelah-TP2, dan milestone RR **mati**.

**止损和止盈。** v4.46 的 `EXIT_STRUCTURAL_POI` 用区域结构与 ATR 缓冲计算止损，使用 M15 ATR 的 0.35–2.50 倍边界。pip 上下限参数默认 0，填入正值可在 ATR 边界之外提供附加约束。券商止盈采用 M15 对侧 MSNR 目标（`GetStructuralTarget`）。浮盈 80 pip 时减到 0.01 手并移动止损到保本。剩余仓位持有到目标，无目标时保持开放。0.9/1.6/4R 止盈、TP2 后追踪及 R 里程碑逻辑在此模式下不执行。

- **[AI/Adaptive layer] SmartBrain:** hanya dapat mengurangi risk menjadi **0,50×** pada bucket negatif ber-evidence cukup. Tidak menolak entry. **Setup grade** memakai empat kelompok sizing: S/A 2,00×, B 1,00×, C 0,50×, D/D+ ditolak. Tanda `+` tidak membuat rung lot tambahan. Sesi Asia/EU/NY **tidak** mengubah lot.

**SmartBrain。** 只有证据达到要求的负表现分组才能把风险降到 0.50 倍，入场由策略条件决定。原文在本节列出四档，S/A 为 2.00 倍、B 为 1.00 倍、C 为 0.50 倍、D/D+ 拒绝。加号不产生额外档位，亚欧美时段不改变手数。


Alur singkatnya: **King SNR H4/H1 = cerita arah → Layer 1 MSNR memetakan → Layer 2 OB/FVG overlap → M5 refine → limit retest OB/FVG, M3 sebagai kualitas → grade C–S+ menentukan lot, D/D+ ditolak → SL struktural + batas ATR 0,35–2,50× (pagar pip off jika min/max = 0) → TP M15 / step 80 pip sisa 0,01 → OrderManager. SmartBrain hanya overlay 0,50×.**

简要流程为 H4/H1 King SNR 给出方向，第一层 MSNR 绘制地图，第二层检查 OB/FVG 重叠，再用 M5 细化，挂限价单等回测，M3 用于质量判断。C 至 S+ 决定手数，D/D+ 跳过；按结构与 0.35–2.50 倍 ATR 定止损，pip 上下限为 0 时关闭。M15 目标或 80 pip 分批后留 0.01 手，由 OrderManager 执行。SmartBrain 仅提供 0.50 倍辅助调整。


Yang **memutuskan** sebuah trade dibuka adalah SMC + MSNR, bukan SmartBrain — lihat aturan mengikat di §15.1. Pola yang belum terbukti diperlakukan **netral**, bukan ditolak. Sejak **V13**, ini berlaku identik di **kedua** jalur skoring kandidat (`YANSTD.mq5` auto-entry **dan** `Modules/SignalEngine.mqh`) — keduanya tidak lagi punya cabang veto atau blend confidence yang berbeda satu sama lain.

第 15.1 节规定由 SMC 与 MSNR 决定开仓。未验证的模式按中性处理。自 V13 起，YANSTD.mq5 自动入场与 Modules/SignalEngine.mqh 两条评分路径采用一致逻辑，统一了否决和置信度混合行为。


---

## 2. Alur Eksekusi (Execution Pipeline)

## 2. 执行管线

```
OnInit()
 ├─ ValidateInputs()                → gagal = INIT_PARAMETERS_INCORRECT (fail-safe)
 ├─ CheckAndPreloadHistoricalData() → gagal = INIT_FAILED (tester); live = warn & lanjut
 ├─ Init semua subsistem (session, news, risk, spread, orders, partial, trail, mtf, brain)
 ├─ g_signal.Init(...) + g_signal.SetRequireM3Sweep(InpRequireM3Sweep)
 ├─ g_msnr.Init(...) + g_msnr.SetRequireM5Contained(InpRequireM5ContainedInM15)
 │   + SetMSNREngine() menggabungkan keduanya
 ├─ Push parameter yang tidak terlihat modul (SetMinRewardRisk, SetMaxAggregateRiskPct,
 │  SetATRParams, SetZoneATRParams, SetRequireM3Sweep,
 │  SetRequireM5Contained, …) — modul tidak bisa membaca `input` EA, jadi semuanya
 │  WAJIB di-push dari OnInit
 ├─ Init dashboard (hanya kalau bukan tester ATAU visual mode)
 └─ EventSetTimer(1)                → OnTimer khusus untuk render GUI

OnTick()  — SEMUA logic trading & manajemen posisi jalan di sini
 1. Refresh news calendar (throttled 1 jam)
 2. Sample spread + hitung threshold dinamis → g_signal.SetMaxSpreadPoints()
 3. Diagnostic periodik (live) / heartbeat bulanan (tester)
 4. IsNewBar(M15) → OnNewHTFBar() (Phase 1 bias)
 5. IsNewBar(M5/M15 refinement) → OnNewMTFBar() (Phase 2 POI)
 6. Tester GUI sync (visual mode only, throttled 1 detik)
 7. UpdatePositionState()
 8. Friday auto-close guard
10. Loop posisi terbuka (iterasi MUNDUR), mode struktural: hit +80 pip →
    tutup sampai sisa 0,01 + SL ke BE → runner ke TP broker (target M15) atau
    tetap terbuka. TP2 / milestone / trail RR **tidak** dijalankan di `EXIT_STRUCTURAL_POI`.
11. Daily Max Loss Guard → block entry baru, TIDAK menutup posisi berjalan
12. Margin Level Circuit Breaker → sama seperti Daily Loss Guard, non-destruktif
13. News filter guard
14. AUTO_ON → TryAutoEntry() / ManageAutoLimitOrders() (atau Historical Matrix explorer
    di tester)

OnTimer()  — render GUI (tiap 1 detik). Boleh GenerateSignal non-mutating untuk
              tampilan dashboard, lalu MarkGenerateSignalRan(); tidak boleh entry/exit

OnTradeTransaction() — sinkronisasi state track setelah broker eksekusi (partial fill,
    SL/TP hit, dsb.); pakai HistorySelectByPosition, bukan scan seluruh akun

OnDeinit() — cleanup: kill timer, shutdown brain, release indicator handle, hapus objek
    chart (prefix "YANSTD_", "POI_", "MACRO_")
```

**执行流程（中文）**

- **`OnInit()`**：调用 `ValidateInputs()`，校验失败返回 `INIT_PARAMETERS_INCORRECT`。随后调用 `CheckAndPreloadHistoricalData()`，失败时测试器返回 `INIT_FAILED`，实盘记录警告后继续。初始化时段、新闻、风险、点差、订单、分批、追踪、多周期与 Brain 模块。设置 M3 扫荡和 M5 包含规则，并用 `SetMSNREngine()` 连接信号与 MSNR。由于模块无法读取 EA 的 `input`，最低盈亏比、总风险、ATR、区域 ATR 与扫荡、包含选项等都必须从 `OnInit()` 通过设置方法下发。实时与可视化测试初始化面板，`EventSetTimer(1)` 启用 GUI 渲染计时。
- **`OnTick()`**：执行交易与持仓管理。按原编号依次处理：1）新闻日历每小时限频刷新；2）采样点差并用 `g_signal.SetMaxSpreadPoints()` 更新阈值；3）实盘定期诊断、测试器每月心跳；4）新 M15 棒调用 `OnNewHTFBar()` 以更新方向；5）细化周期 M5/M15 出现新棒时调用 `OnNewMTFBar()` 以更新 POI；6）可视测试界面每秒最多同步一次；7）更新持仓状态；8）检查周五自动平仓；10）倒序管理持仓，结构模式浮盈达到 80 pip 时减至 0.01 手并移止损到保本，余仓持有至 M15 对应的服务器止盈目标，或继续保持持仓。结构模式跳过 TP2、里程碑和 R 追踪；11）日亏损上限阻止新开仓；12）保证金水平限制同样只阻止新开仓；13）检查新闻；14）开启 AUTO 时运行 `TryAutoEntry()` 和 `ManageAutoLimitOrders()`，测试器可运行历史矩阵探索。
- **`OnTimer()`**：每秒渲染界面，可运行不修改状态的 `GenerateSignal`，随后调用 `MarkGenerateSignalRan()`。计时器不发开仓或平仓请求。
- **`OnTradeTransaction()`**：在券商执行部分成交、触发 SL/TP 等动作后同步跟踪状态，用 `HistorySelectByPosition` 核对对应仓位的成交。
- **`OnDeinit()`**：终止计时器及 Brain，释放指标句柄，移除前缀为 `YANSTD_`、`POI_`、`MACRO_` 的图表对象。

**Aturan penting:**

- Keputusan entry/exit **hanya** boleh ada di `OnTick()` (atau fungsi yang dipanggil dari situ).
  `OnTimer()` redraw dashboard. Sejak v4.47.5 pemanggilan `GenerateSignal(..., mutateState=false)`
  di timer **wajib** diikuti `MarkGenerateSignalRan()` agar Layer 1–4 tidak dihitung ulang
  di `OnTick` untuk bar/POI yang sama. Jangan menaruh `OpenBuy`/`PlaceBuyLimit`/close di timer
  supaya tester non-visual (tanpa timer) dan live tetap identik.
- Loop manajemen posisi **wajib iterasi mundur** (`for(int p = openCount-1; p >= 0; p--)`)
  karena partial-close bisa menutup posisi penuh di tengah loop.
- Gate entry memakai `g_orders.CountOpenPositions()` **live**, bukan `openCount` yang
  di-capture sebelum loop manajemen.
- Semua keputusan "hari ini" (sesi, kill zone, Asian range, Friday close, reset stats harian,
  Daily Loss Guard) memakai `g_session.GetSimulatedUTC()` / `ConvertServerToUTC()` — **jangan**
  campur `TimeCurrent()` untuk boundary hari, boundary-nya akan beda jauh di broker dengan
  offset UTC besar.

---

**关键规则（中文）**

- 入场和退出由 `OnTick()` 或它调用的函数决定。`OnTimer()` 重绘面板。自 v4.47.5 起，计时器以 `mutateState=false` 调用 `GenerateSignal` 后，必须调用 `MarkGenerateSignalRan()`，避免同一 K 线或关注区在 `OnTick()` 再次计算第 1–4 层。计时器不放开仓、挂限价单或平仓操作，以保持非可视测试与实时运行一致。
- 仓位管理必须倒序遍历，因为分批平仓时可能完全关闭一个仓位。
- 入场判断用 `g_orders.CountOpenPositions()` 实时读取，避免使用管理循环开始前缓存的数量。
- 时段、Killzone、亚洲盘范围、周五平仓、每日统计重置及日亏损限制用模拟 UTC 或服务器时间换算后的 UTC。直接使用 `TimeCurrent()` 作为日界线，会因券商时差改变统计边界。

## 3. Peta Modul

### 中文 · 3. 模块分工

| File | Class | Tanggung Jawab |
|---|---|---|
| `YANSTD.mq5` | — (main) | Input declarations, event handlers, orkestrasi antar modul |
| `Modules/Defines.mqh` | — | Struct/enum bersama, util (format, pip factor, base36, `GetCachedATR` + `ReleaseCachedATRHandles`, retcode transient, helper log `LogMsg`/`LogThrottled`/`LogTradeError`/`LogSystemError`/`LogSystemWarning`) — **semua module lain include ini** |
| `Modules/SessionManager.mqh` | `CSessionManager` | Deteksi sesi (Asia/London/NY), simulasi UTC + DST (EU & US) |
| `Modules/NewsFilter.mqh` | `CNewsFilter` | Kalender ekonomi, pre/post news block |
| `Modules/RiskCalculator.mqh` | `CRiskCalculator` | Lot sizing dari risk % (`OrderCalcProfit`, fallback tick value). Lot di bawah minimum broker di-clamp, atau ditolak/0 jika `InpRejectBelowMinLot=true` |
| `Modules/SpreadMonitor.mqh` | `CSpreadMonitor` | Rolling mean/stddev spread → threshold adaptif |
| `Modules/ZigZagEngine.mqh` | `CZigZagEngine` | Deteksi swing high/low non-repainting (fractal based) |
| `Modules/FVGValidator.mqh` | — (fungsi) | `IsFVGValid` / `IsFVGValidWithStructure` + overlap level/zona (§25) |
| `Modules/SMCLayerM15.mqh` | (Layer 2) | Order Block & FVG di M15 |
| `Modules/MSNREngine.mqh` | `CMSNREngine` | King SNR, Fresh SnD, QML, Overlap Logic gate (Layer 1, primary) |
| `Modules/SignalEngine.mqh` | `CSignalEngine` | Orkestrasi Phase 1 (HTF bias) → Phase 2 (POI) → Phase 3 (M3 trigger) → `GenerateSignal()` |
| `Modules/MTFTrendMeter.mqh` | `CMTFTrendMeter` | Skor tren multi-timeframe (M3–H4) → confluence 0–100 dipakai dashboard **dan** dimensi bucket key SmartBrain. Diinstansiasi sebagai `g_mtf` di `OnInit()`, di-refresh tiap bar M3 baru di `OnTick()` (lihat §21.1 — sebelumnya dead code) |
| `Modules/SmartBrain.mqh` | `CSmartBrain` | Q-learning confidence bucket, bloom-filter dedup, persistence; mesin shadow legacy dihapus total di audit 2026-09-09 (§31) |
| `Modules/OrderManager.mqh` | `COrderManager` | **Satu-satunya** titik kirim order ke broker (`CTrade`), tracking posisi (`SPosTrack`), persistence file biner |
| `Modules/PartialClose.mqh` | `CPartialClose` | Early BEP, TP1 partial, milestone lock, TP2 |
| `Modules/TrailingStop.mqh` | `CTrailingStop` | Trailing runner pasca-TP2 berbasis swing terkonfirmasi |
| `Modules/SignalDiagnostics.mqh` | `CSignalDiagnostics` | Funnel rejection telemetry (lihat §8) |
| `GUI/StatsDashboard.mqh` | `CStatsDashboard` | **GUI v3** — Stats Dashboard (performa dari history, kalender, daily summary, dark/light). Lihat §10 |
| `GUI/ControlPanel.mqh` | — (konstanta `BTN_*` saja) | Hanya nama tombol manual yang dipakai `OnChartEvent`; tombol digambar oleh `CStatsDashboard::DrawControls()`. Sejak audit 2026-09-07 file ini **hanya berisi `#define`** — implementasi render (`GUI_DrawControlPanel`/`_CP_Btn`/`_CP_Rect`) yang tidak pernah dipanggil sudah dihapus (§20.2) |
| `GUI/Dashboard.mqh`, `HeaderBar.mqh`, `StatsPanel.mqh`, `TrendMeter.mqh` | `CDashboard` (lama) | **Deprecated** sejak GUI v3 — tidak di-include; disimpan untuk rujukan |

| 文件 | 类 | 职责 |
|---|---|---|
| `YANSTD.mq5` | 主程序 | 声明输入、处理事件、协调模块 |
| `Modules/Defines.mqh` | 公共定义 | 共享结构、枚举及工具，包括格式化、pip 换算、Base36、ATR 缓存和句柄释放、临时错误码及日志函数。其余模块都包含此文件 |
| `Modules/SessionManager.mqh` | `CSessionManager` | 识别亚盘、伦敦和纽约时段，模拟 UTC 及欧美夏令时 |
| `Modules/NewsFilter.mqh` | `CNewsFilter` | 经济日历和新闻前后禁入窗口 |
| `Modules/RiskCalculator.mqh` | `CRiskCalculator` | 按风险百分比计算手数，优先用 `OrderCalcProfit`，回退到 tick value。低于券商最小手数时提高到下限，若 `InpRejectBelowMinLot=true` 则拒绝并返回 0 |
| `Modules/SpreadMonitor.mqh` | `CSpreadMonitor` | 用点差滚动均值和标准差计算自适应阈值 |
| `Modules/ZigZagEngine.mqh` | `CZigZagEngine` | 用分形识别不重绘的摆动高低点 |
| `Modules/FVGValidator.mqh` | 函数 | `IsFVGValid`、`IsFVGValidWithStructure` 及价位、区域重叠验证（第 25 节） |
| `Modules/SMCLayerM15.mqh` | 第 2 层 | 识别 M15 订单块及 FVG |
| `Modules/MSNREngine.mqh` | `CMSNREngine` | 第 1 层主地图，处理 King SNR、新鲜供需区、QML 和重叠检查 |
| `Modules/SignalEngine.mqh` | `CSignalEngine` | 协调高周期方向、关注区、M3 触发和 `GenerateSignal()` |
| `Modules/MTFTrendMeter.mqh` | `CMTFTrendMeter` | M3 至 H4 趋势评分。0–100 的一致度用于面板及 SmartBrain 分组键。由 `OnInit()` 创建 `g_mtf`，`OnTick()` 在每根新 M3 K 线刷新，见第 21.1 节 |
| `Modules/SmartBrain.mqh` | `CSmartBrain` | Q 学习置信分组、布隆过滤去重和持久化。旧影子引擎在 2026-09-09 审计中删除，见第 31 节 |
| `Modules/OrderManager.mqh` | `COrderManager` | 统一通过 `CTrade` 向券商发单，跟踪 `SPosTrack` 并持久化到二进制文件 |
| `Modules/PartialClose.mqh` | `CPartialClose` | 提前保本、TP1 分批、里程碑锁盈和 TP2 |
| `Modules/TrailingStop.mqh` | `CTrailingStop` | TP2 后按已确认摆动点追踪剩余仓位 |
| `Modules/SignalDiagnostics.mqh` | `CSignalDiagnostics` | 记录各阶段拦截原因，见第 8 节 |
| `GUI/StatsDashboard.mqh` | `CStatsDashboard` | GUI v3 历史业绩、日历、日度汇总、深浅主题，见第 10 节 |
| `GUI/ControlPanel.mqh` | `BTN_*` 常量 | 保存 `OnChartEvent` 使用的按钮名称，按钮由 `CStatsDashboard::DrawControls()` 绘制。2026-09-07 审计移除了从未调用的旧绘制函数，文件只保留 `#define`，见第 20.2 节 |
| `GUI/Dashboard.mqh`、`HeaderBar.mqh`、`StatsPanel.mqh`、`TrendMeter.mqh` | 旧 `CDashboard` | GUI v3 起已弃用，保留供参考，无包含关系 |

**Aturan penting:** `COrderManager` adalah **satu-satunya** class yang boleh memanggil
`CTrade`/`OrderSend`/`PositionModify` langsung ke broker. Module lain (SignalEngine,
PartialClose, TrailingStop) **tidak pernah** memanggil broker API secara langsung — selalu
lewat method `g_orders.*`. Ini menjaga semua safety check (margin, stops-level, retry
transient, filling mode) tetap terpusat di satu tempat.

**重要规则。** 只有 `COrderManager` 可以通过 `CTrade`、`OrderSend`、`PositionModify` 直接向券商发请求。SignalEngine、PartialClose、TrailingStop 等模块统一通过 `g_orders.*`，由订单管理器集中检查保证金、止损最小距离、临时错误重试及成交模式。

---

## 4. Struktur Data Inti (`Defines.mqh`)

### 中文 · 4. 核心数据结构（`Defines.mqh`）

- **`SSignal`** — hasil `GenerateSignal()`: entry/SL/TP, confidence, zoneIndex,
  brainBucketIdx, setupEventId, dsb. Diteruskan ke `ExecuteBuy()`/`ExecuteSell()`.
- **`SPositionInfo`** — snapshot posisi terbuka (dipakai loop manajemen di `OnTick`).
- **`SPosTrack`** (di `OrderManager.mqh`) — state persisten per-ticket: TP1/TP2 level,
  scale-out plan, milestone/BEP flags, brain bucket & evidence weight. **Ini yang
  di-serialize ke file biner**, bukan `SPositionInfo`.
- **`SStats`** — statistik untuk guard Daily Max Loss (bukan untuk GUI v3).
- **`SMC_Zone`, `SMC_SwingPoint`** — representasi OB/FVG/POI dan swing pivot.
- **`SBrainBucketView`** (di `SmartBrain.mqh`) — satu-satunya cara membaca atribut bucket
  (lihat §9).
- **Enum reject reason** (`ENUM_REJECT_REASON`) — lihat §8, wajib ditambah **sebelum**
  sentinel `SIGNAL_REJECT_REASON_COUNT`.

- **`SSignal`** 是 `GenerateSignal()` 的产物，含入场、SL、TP、置信度、`zoneIndex`、`brainBucketIdx` 和 `setupEventId` 等，供 `ExecuteBuy()` 或 `ExecuteSell()` 使用。
- **`SPositionInfo`** 是当前持仓的快照，供 `OnTick` 的管理循环使用。
- **`SPosTrack`** 定义于 `OrderManager.mqh`，按 ticket 持久化 TP1、TP2、分批计划、里程碑及保本状态、Brain 分组和证据权重。二进制文件序列化的是这一结构。
- **`SStats`** 用于日亏损检查，GUI v3 有独立统计。
- **`SMC_Zone`、`SMC_SwingPoint`** 分别表示 OB/FVG/POI 区域及摆动枢轴。
- **`SBrainBucketView`** 定义于 `SmartBrain.mqh`，是读取分组属性的唯一入口，见第 9 节。
- **拒绝原因枚举**见第 8 节。新增值必须放在哨兵值 `SIGNAL_REJECT_REASON_COUNT` 之前。

---

## 5. Konvensi Penamaan (WAJIB DIPERTAHANKAN)

### 中文 · 5. 必须保留的命名约定

| Elemen | Pola | Contoh |
|---|---|---|
| Class | `C` + PascalCase | `CSignalEngine`, `COrderManager` |
| Struct | `S` + PascalCase | `SSignal`, `SPosTrack` |
| Enum | `ENUM_` + UPPER_SNAKE | `ENUM_NEWS_STATUS` |
| Enum value | UPPER_SNAKE | `REJECT_DAILY_LOSS` |
| Global instance | `g_` + camelCase | `g_orders`, `g_signal`, `g_stats` |
| Include guard | `YANSTD_<NAMA>_MQH` | `YANSTD_ORDERMANAGER_MQH` |

| 元素 | 命名规则 | 示例 |
|---|---|---|
| 类 | `C` 加 PascalCase | `CSignalEngine`、`COrderManager` |
| 结构 | `S` 加 PascalCase | `SSignal`、`SPosTrack` |
| 枚举 | `ENUM_` 加大写下划线命名 | `ENUM_NEWS_STATUS` |
| 枚举值 | 大写下划线命名 | `REJECT_DAILY_LOSS` |
| 全局实例 | `g_` 加 camelCase | `g_orders`、`g_signal`、`g_stats` |
| 头文件保护宏 | `YANSTD_<名称>_MQH` | `YANSTD_ORDERMANAGER_MQH` |

**Catatan penting soal input parameter (jangan "dibersihkan"/diseragamkan tanpa diminta):**
Codebase ini punya **dua gaya penamaan input yang hidup berdampingan**:

- Mayoritas: `InpPascalCase` (mis. `InpMagicNumber`, `InpRiskPercent`, `InpMinMarginLevelPct`)
- Sebagian kecil — terutama parameter ZigZag/timeframe lama: `inp_snake_case` (mis.
  `inp_htf_period`, `inp_m15_depth`, `inp_max_spread`, `inp_sl_buffer_pips`)

**输入参数命名应保持兼容。** 大部分输入使用 `InpPascalCase`，例如 `InpMagicNumber`、`InpRiskPercent`、`InpMinMarginLevelPct`。旧 ZigZag 和周期参数多用 `inp_snake_case`，例如 `inp_htf_period`、`inp_m15_depth`、`inp_max_spread` 和 `inp_sl_buffer_pips`。

Ini **bukan bug**, tapi historical inconsistency yang sudah tertanam di banyak signature
fungsi (`g_signal.Init(...)`, dsb.). **Jangan** merapikan ini dengan rename massal —
resikonya breaking change di puluhan call-site tanpa manfaat fungsional. Kalau ingin
dirapikan, lakukan sebagai task terpisah yang eksplisit diminta.

两套写法因历史原因已进入 `g_signal.Init(...)` 等多个函数签名。批量改名可能破坏数十处调用，且没有功能收益。若需统一命名，应明确提出并单独处理。

**Template file header** (pertahankan format ini di file baru):

```
//+------------------------------------------------------------------+
//|                                                <NamaFile.mqh>    |
//|                      YANSTD EA — <deskripsi singkat>             |
//|                                    v<X.X>  |  <YYYY-MM-DD>       |
//+------------------------------------------------------------------+
#ifndef YANSTD_<NAMA>_MQH
#define YANSTD_<NAMA>_MQH
#include "Defines.mqh"
...
#endif // YANSTD_<NAMA>_MQH
```

Naikkan nomor versi + tanggal setiap kali ada perubahan struktural pada file tersebut
(bukan untuk typo fix kecil).

新文件使用上面的文件头模板。文件发生结构性修改时更新版本号和日期。小型拼写修正不需要更新。

---

## 6. Lifecycle Posisi & Skema Comment Order

### 中文 · 6. 持仓生命周期与订单注释格式

Setiap posisi yang dibuka diberi comment dengan format:

每笔新开持仓均使用以下注释格式。

```
SMC_T<entryType>G<setupGrade>_B<bucketIdx36>_E<setupEventId36>[_M]   (suffix _M hanya untuk matrix-mode backtest)
```

后缀 `_M` 仅在矩阵模式回测中出现。

`bucketIdx` dan `setupEventId` di-encode **base36** (0-9A-Z, via `EncodeBase36()` /
`EncodeBase36Signed()` di `Defines.mqh`) — bukan desimal. `entryType` dan `setupGrade`
tetap desimal satu digit. `FormatEntryComment()` adalah satu-satunya penulis dan
`ParseEntryComment()` adalah satu-satunya parser aktif untuk rekonsiliasi/recovery di
`YANSTD.mq5`. Komentar legacy, manual, atau rusak menghasilkan sentinel unknown dan
caller memakai fallback price-only yang eksplisit; jangan menambahkan parser parsial lain.

`bucketIdx` 和 `setupEventId` 使用 **36 进制**（0–9、A–Z），由 `Defines.mqh` 中的 `EncodeBase36()` 或 `EncodeBase36Signed()` 编码。`entryType` 和 `setupGrade` 保持单个十进制数字。`FormatEntryComment()` 是唯一的写入入口，`ParseEntryComment()` 是 `YANSTD.mq5` 中订单核对和恢复的唯一活动解析器。遇到旧版、手工或损坏的注释时返回未知哨兵值，再由调用者明确按价格回退。避免添加其他只解析部分字段的实现。

> **Kalau menambah field baru ke skema comment ini:** hitung worst-case (nilai maksimum
> semua field + delimiter) dan pastikan masih jauh di bawah **31 karakter** (limit comment
> broker). Base36 dipilih justru karena worst-case desimal hanya menyisakan margin ~4 char;
> sekarang margin ~9 char. Prioritaskan menyimpan data non-kritikal-untuk-recovery di file
> track (`SaveTracks()`/`LoadTracks()`), bukan di comment.

> **添加注释字段时**，计算最坏情况下所有字段最大值和分隔符的总长度，确保明显低于券商的 **31 字符**限制。十进制编码最坏情况下只剩约 4 字符，36 进制编码留出约 9 字符。恢复所不需要的数据优先通过 `SaveTracks()` 和 `LoadTracks()` 存放在跟踪文件中。

**Urutan stage manajemen posisi (fixed, lihat §2 poin 10):**
`BEP protection → Opposing POI guard → TP1 partial → milestone lock → TP2 partial →
trailing runner`. Setiap stage punya guard `if(pos.xDone)`/`if(!pos.xDone)` yang
bergantung pada state stage sebelumnya — jangan reorder tanpa audit dependency-nya.

**持仓管理使用固定顺序，见第 2 节第 10 步。** 依次执行保本保护、对侧关注区检查、TP1 分批平仓、里程碑锁盈、TP2 分批平仓、剩余仓位追踪。各阶段通过 `if(pos.xDone)` 或 `if(!pos.xDone)` 依赖前序状态。改动顺序前须审查依赖关系。

Posisi orphan (ada di broker, tidak ada di track) tetap dikelola fail-safe tapi
R-based management-nya nonaktif karena initial risk tidak diketahui; kondisi ini
di-log dengan warning throttled, bukan senyap.

对券商端存在、但跟踪记录缺失的孤立仓位，继续执行故障保护。由于初始风险未知，停用按 R 的管理，并以节流警告记录此状态。

---

## 7. Pola Risk & Safety Guard

### 中文 · 7. 风险管理与保护检查

Semua guard proteksi (Daily Loss, Margin Level, News, Friday Close, dst.) mengikuti pola
yang sama di `OnTick()`:

每日亏损、保证金水平、新闻和周五平仓等保护检查，在 `OnTick()` 中采用以下模式。

```mql5
if(<kondisi breach>)
  {
   g_diagnostics.Record(REJECT_<ALASAN>, (long)iTime(Symbol(), inp_ltf_period, 0));
   g_orders.DeleteAllPendingByMagic();
   g_signal.ClearAllPOIPendingLimits();
   return;   // hanya block ENTRY BARU, posisi berjalan tetap dikelola normal
  }
```

触发限制时记录拒绝原因，取消对应 Magic 的挂单并清除 POI 挂单锁，然后退出本轮新入场流程。现有持仓后续继续按常规逻辑管理。

Kalau menambah guard baru, ikuti pola ini persis: (1) hanya delete pending & clear POI
lock, **jangan** otomatis menutup posisi berjalan kecuali memang itu tujuannya secara
eksplisit; (2) selalu catat lewat `g_diagnostics.Record()` dengan reason baru (§8);
(3) taruh sebagai numbered step baru di komentar `OnTick()`, ikuti penomoran yang sudah
ada (mis. "7b." untuk sisipan setelah step 7).

新增保护检查时遵循这一模式。第一步仅撤销挂单并清除 POI 锁，只有检查明确承担平仓职责时才自动关闭持仓。第二步通过 `g_diagnostics.Record()` 记录新增原因，见第 8 节。第三步在 `OnTick()` 的步骤注释中加入编号并延续原编号，例如在第 7 步之后使用 `7b.`。

Guard yang sudah ada: Friday Close, Daily Max Loss, Margin Safety per-order + Margin Level
circuit breaker, News Filter, ADX/ATR market-quality gate, Time Invalidation, Spread dinamis.

已有保护包括周五平仓、日亏损上限、逐单保证金安全、保证金水平熔断、新闻过滤、ADX/ATR 市场质量门槛、时间失效及动态点差。

**Rantai sizing v4.41 (urutannya WAJIB seperti ini):**

**v4.41 的仓位计算必须遵循下列顺序。**

```
effRisk dasar → setup grade (S/A 2.0x; B 1.0x; C 0.5x; D+/D reject)
              → clamp InpMaxAggregateRiskPct
              → CalcLotSize() → NormalizeLotToBrokerLimits() / EnforceBrokerMinLot()
                (clamp minimum broker, atau reject bila InpRejectBelowMinLot=true)
              → CanAddAggregateRisk()
```

从基础 `effRisk` 出发，按评级调整（S/A 2.0 倍、B 1.0 倍、C 0.5 倍、D+/D 拒绝），再按 `InpMaxAggregateRiskPct` 限制。随后调用 `CalcLotSize()` 并用 `NormalizeLotToBrokerLimits()` 或 `EnforceBrokerMinLot()` 对齐券商手数限制。低于券商最小手数时按输入决定夹到最小值或拒绝，最后检查 `CanAddAggregateRisk()`。

`BrainLotMultiplier(winWeight)` **tidak dipakai** untuk lot live. SmartBrain hanya
mencatat hasil. Kalau menambah pengali risiko baru, taruh di rantai ini dan **jangan**
mengalikan `InpRiskPercent` mentah. Setiap pengali wajib di-clamp ke
`InpMaxAggregateRiskPct`. Clamp aktif mencetak `[YANSTD LOT LADDER]`.

实时手数计算不使用 `BrainLotMultiplier(winWeight)`，这一历史版本的 SmartBrain 只记录结果。新增风险乘数时，把它加入上述计算链，避免直接乘原始 `InpRiskPercent`。所有乘数都受 `InpMaxAggregateRiskPct` 限制，触发限制时打印 `[YANSTD LOT LADDER]`。

Catatan yang sudah diketahui dan **sengaja dibiarkan**: `RoundLotToStep()`/`CalcLotSize()`
meng-clamp ke `VOLUME_MAX` tanpa suara — dua rung teratas bisa menghasilkan lot identik. Pantau
lewat jurnal kalau ukuran akun besar.

原文记录了保留的行为。`RoundLotToStep()` 和 `CalcLotSize()` 会直接限制到 `VOLUME_MAX`，最高两档可能得到相同手数。大账户应通过日志观察这一情况。

> **PERUBAHAN 2026-09-09 — lantai keras 0,01 lot, tanpa cabang reject.**
> Kalau entry sudah lolos filter strategi dan `CalcLotSize()` menghasilkan volume di bawah
> minimum broker, lot **selalu** di-overwrite ke minimum legal. Di akun ini minimum itu
> `0,01`. Dua input kompatibilitas lama sudah dihapus pada v4.45. Runtime **tidak**
> boleh mengembalikan `0.0` atau menolak entry hanya karena risiko riil 0,01 lot
> melebihi % risk yang diminta. Journal: `LOT_CLAMP` / `LOT_FALLBACK`.
>
> Custom symbol (ticks Dukascopy) yang `SYMBOL_VOLUME_MIN` / `SYMBOL_VOLUME_STEP`-nya `0`
> memakai fallback `YANSTD_HARD_MIN_LOT = 0.01`. Helper: `EffectiveBrokerMinLot()`,
> `EffectiveBrokerLotStep()`, `NormalizeLotToBrokerLimits()` (alias `EnforceBrokerMinLot()`) di `Defines.mqh` — clamp min, max, dan step. Dipakai di
> `RiskCalculator`, `SignalEngine`, jalur market/limit `YANSTD.mq5`, dan
> `OpenBuy`/`OpenSell`/`PlaceBuyLimit`/`PlaceSellLimit`.
>
> ```
> rawLot < minLot && InpRejectBelowMinLot=false -> lot = broker min (LOT_CLAMP), warning Journal
> rawLot < minLot && InpRejectBelowMinLot=true  -> lot = 0 (LOT_STATUS_INVALID), entry ditolak
> rawLot >= minLot -> lot di-round ke step broker seperti biasa
> ```
> Default tetap clamp: risiko aktual pada posisi min-lot bisa lebih besar dari `InpRiskPercent`.
> Operator akun kecil yang tidak mau melebihi risk % menyalakan `InpRejectBelowMinLot`.
> `CheckMarginSafety()` tetap memblokir jika free margin tidak cukup. Helper sizing:
> `NormalizeLotForRisk()` / alias `RoundLotToStep()`.

> **2026-09-09 历史变更。** 当时采用 0.01 手硬下限，并取消按最小手数拒绝的分支。已通过策略过滤但计算手数低于券商最小量时，提高到合法最小值。该账户的最小值为 0.01 手。v4.45 移除了两个旧兼容输入。当时约定，即使最低手数的实际风险超出请求百分比，也不应仅据此返回 0 或拒绝入场。日志标签为 `LOT_CLAMP` 和 `LOT_FALLBACK`。
>
> 若 Dukascopy tick 自定义品种的 `SYMBOL_VOLUME_MIN` 或 `SYMBOL_VOLUME_STEP` 为 0，回退到 `YANSTD_HARD_MIN_LOT = 0.01`。位于 `Defines.mqh` 的 `EffectiveBrokerMinLot()`、`EffectiveBrokerLotStep()`、`NormalizeLotToBrokerLimits()`（别名 `EnforceBrokerMinLot()`）限制最小值、最大值和步长。RiskCalculator、SignalEngine、主程序的市价和限价路径，以及四个开单和挂单入口都使用这些函数。
>
> 原文随后列出可配置的分支：
>
> - `rawLot < minLot` 且 `InpRejectBelowMinLot=false`，使用券商最小手数，日志记录 `LOT_CLAMP`。
> - `rawLot < minLot` 且 `InpRejectBelowMinLot=true`，手数为 0，状态为 `LOT_STATUS_INVALID`，拒绝入场。
> - `rawLot >= minLot`，正常按券商手数步长取整。
>
> 默认提高到最小值，因此最小仓位的实际风险可能超过 `InpRiskPercent`。希望严格遵守风险百分比的小账户可以开启 `InpRejectBelowMinLot`。可用保证金不足时，`CheckMarginSafety()` 仍会阻止下单。仓位计算辅助函数为 `NormalizeLotForRisk()`，其别名为 `RoundLotToStep()`。

---

## 8. Pola Ekstensi Diagnostics (Reject Reason)

### 中文 · 8. 扩展信号拒绝原因

`ENUM_SIGNAL_REJECT_REASON` di `Defines.mqh` **wajib** ditambah *sebelum* baris
`SIGNAL_REJECT_REASON_COUNT` (sentinel ini menentukan ukuran array `m_counts[]` di
`SignalDiagnostics.mqh` — jangan pernah hardcode angka sebagai gantinya). Setelah
menambah enum value, tambahkan juga satu `case` baru di
`CSignalDiagnostics::Label()`. Dua langkah ini **selalu berpasangan** — enum
tanpa case akan jatuh ke `"UNKNOWN"` di log.

在 `Defines.mqh` 的 `ENUM_SIGNAL_REJECT_REASON` 中，必须在 `SIGNAL_REJECT_REASON_COUNT` 前新增值。该哨兵决定 `SignalDiagnostics.mqh` 中 `m_counts[]` 的大小，应避免写死数组长度。同时在 `CSignalDiagnostics::Label()` 新增对应的 `case`，否则日志会显示 `UNKNOWN`。

`REJECT_SWEEP_NOT_CONFIRMED` (label funnel `M3_SWEEP_NOT_CONFIRMED`) dan
`REJECT_CHOCH_NOT_CONFIRMED` berlaku untuk jalur trigger M3/market-context. Jika
`InpScanAllPOIsWhenNoTrigger=true`, keduanya tidak menghapus POI parent; jalur direct-zone
tetap dapat memasang pending limit dari OB/FVG parent yang aktif pada scan M3 berikutnya.

`REJECT_SWEEP_NOT_CONFIRMED`（漏斗标签 `M3_SWEEP_NOT_CONFIRMED`）和 `REJECT_CHOCH_NOT_CONFIRMED` 用于 M3 触发及市价判断路径。开启 `InpScanAllPOIsWhenNoTrigger` 时，两种拒绝都不删除父级 POI。下次 M3 扫描时，直接区域路径仍可在有效的父级 OB/FVG 上挂限价单。

Sejak v4.35:
- `REJECT_OB_NO_FVG` (`M3_OB_MISSING_DISPLACEMENT_FVG`) — candle base M3 tidak lolos
  definisi OB (tidak ada FVG displacement **dan** tidak ada FVG fallback).
- `REJECT_M3_OUTSIDE_PARENT_ZONE` (`M3_OUTSIDE_PARENT_M5`) — refined M3 OB/FVG
  menonjol keluar dari POI M5 induk melebihi `0.05×ATR(M3,14)`.

自 v4.35 起：
- `REJECT_OB_NO_FVG`（`M3_OB_MISSING_DISPLACEMENT_FVG`）：M3 基础 K 线既无位移 FVG，也无回退 FVG，因此不符合 OB 定义。
- `REJECT_M3_OUTSIDE_PARENT_ZONE`（`M3_OUTSIDE_PARENT_M5`）：细化后的 M3 OB/FVG 超出父级 M5 POI，且超出范围大于 `0.05×ATR(M3,14)`。

> **Jebakan membaca funnel:** `SignalDiagnostics` punya `if(m_counts[i] <= 0) continue;`
> sehingga kategori bernilai nol **tidak diprint**. Nol punya dua arti yang sangat berbeda:
> "gerbang itu tidak pernah memicu" **atau** "gerbang itu tidak pernah tercapai karena ada
> `return`/`continue` di hulunya". Selalu cek urutan gerbang di fungsi scan sebelum
> menyimpulkan sebuah gate aman.

> **解读漏斗日志。** `SignalDiagnostics` 通过 `if(m_counts[i] <= 0) continue;` 跳过计数为零的原因。零次可能表示该门槛从未触发，也可能表示流程已在上游 `return` 或 `continue`。判断某个门槛是否起作用前，先检查扫描函数内的执行次序。

---

## 9. Integrasi SmartBrain (Q-learning)

### 中文 · 9. SmartBrain 集成（Q 学习）

- Setiap setup punya `brainBucketIdx` (hasil hashing pola: sesi, arah, tipe POI, mitigation
  profile, fib, ukuran zona **dalam unit ATR**, trend — lihat `GetBucketIndex()`,
  `DecodePatternIndices()`/`GetHierarchyIndices()`). Ruang bucket **3.456**
  (= 4 sesi × 2 arah × 2 POI × 3 OB × 2 FVG × 4 fib × 3 zona × 3 trend; sumbu day-of-week
  sudah dihapus, stride per-sesi = 864). Hierarki: EXACT → CORE → MITIGATION → PROFILE.
- **Setiap perubahan skema bucket WAJIB bump ketiganya:** `AI_FILE_VERSION`,
  `AI_STRATEGY_FINGERPRINT`, `AI_STRATEGY_NAMESPACE`. Identitas aktif sekarang:
  **`1370` / `2096183460` / `HYBRID_MSNRSMC_QRL_V17_OB15_OB45`**. Namespace masuk ke nama file & folder
  journal, jadi bump = dataset baru otomatis; data lama tidak dihapus, hanya tidak dibaca.
- **Dataset legacy 43.200 bucket = REJECT eksplisit** (`RejectLegacyDataset()`), jangan
  pernah dibikin migrasi indeks-ke-indeks: skema zona (pip vs ATR) dan ada/tidaknya sumbu
  hari membuat indeks lama salah label — memaksa merge akan meracuni memori baru.
- `evidenceWeight` matrix memakai `1/N`, dengan `N` jumlah sibling order yang benar-benar
  berhasil ditempatkan untuk `setupEventId` yang sama. Bobot sibling satu setup berjumlah 1.
- Entry variant aktif sekarang enam ID: `OB_15`, `OB_45`, `FVG_50`, `FIB_618`,
  `FIB_705`, `FIB_790`. Entry OB memakai OB15 untuk SL 10–40 pip dan OB45 untuk
  SL 41–70 pip. Slot FVG 75/99 dan alias Fib lama dihapus karena
  backtest operator selalu dimulai dari nol.
- **Brain = OVERLAY, bukan gerbang wajib** — aturan mengikat, detail di §15.1.
- **`IsSetupApproved()` sudah dihapus.** Kedua jalur skoring kandidat (`YANSTD.mq5` dan
  `Modules/SignalEngine.mqh`) membaca Brain hanya lewat `GetBucketView()`. Tidak ada API
  atau cabang veto Brain yang tersisa. **[Diperbarui audit 2026-09-09, lihat §29]:**
  `GetSizingMultiplier()` sendiri sudah dihapus total di v4.42 sebagai dead code — lot sizing
  live sekarang murni `SetupGradeLotMultiplier()` (`Defines.mqh`). Pengali sesi Asia
  (`GetSessionSizeMultiplier` / `InpAsiaSessionSizeMult`) **sudah dihapus v4.46**. `BrainLotMultiplier(winWeight)` tetap ada di
  `SmartBrain.mqh` tapi hanya untuk laporan diagnostik `LogEvidenceDensity()`, tidak pernah
  memengaruhi lot live.
- **V13 — `finalScore`/`qualityScore` murni SMC+MSNR di semua jalur.** Blend lama
  `conf * 0.70 + smcScore * 0.30` (aktif saat `realEvidence >= AI_MIN_VETO_SAMPLE`) di
  `SignalEngine.mqh` sudah dihapus — itu adalah veto lewat pintu belakang di gate
  `SOFT_SCORE` yang sama persis dengan yang sudah diperbaiki aturan (c) di bawah, hanya saja
  belum ikut diperbaiki saat itu. `finalScore = smcScore`, titik, sama seperti
  `YANSTD.mq5`.
- **V13 — Sesi Asia dipisah dari Brain.** `DynamicThresholdForBucket()` dulu mengembalikan
  `m_asiaThreshold` (75%) untuk bucket sesi Asia dan `m_overlapThreshold` (65%) untuk sesi
  Overlap — artinya kebijakan waktu-sesi murni (Asia = likuiditas rendah) tertanam di dalam
  sistem confidence AI dan tidak bisa diubah/diuji terpisah darinya. Sekarang fungsi itu
  selalu mengembalikan `m_minConfidence` untuk semua sesi (session-agnostic), dan aturan Asia
  sempat dipindah ke `CSessionManager::GetSessionSizeMultiplier()` / `InpAsiaSessionSizeMult`.
  **v4.46:** input dan setter itu dihapus; sesi tidak mengubah lot. **Update audit 2026-09-05:** `InpBrainAsiaThreshold` /
  `InpBrainOverlapThreshold` yang tadinya hanya dipertahankan untuk kompatibilitas `.set` lama
  sekarang **sudah dihapus total** dari declaration, `ValidateInputs()`, dan signature
  `CSmartBrain::Init()` — dikonfirmasi eksplisit tidak punya backing member variable dan nol
  efek di gate manapun sebelum dihapus. `.set` lama yang masih menulis dua key ini akan
  di-ignore diam-diam oleh MT5 saat load (perilaku normal untuk unknown key), tidak
  memengaruhi setting lain di file. Lihat §17 untuk daftar lengkap input yang dihapus di pass
  ini.
- **Dua ambang sampel yang berbeda dan tidak boleh disatukan:**
  `AI_MIN_DECISION_SAMPLE` (=1) membuat bucket boleh dibaca; `AI_MIN_SIZING_EVIDENCE`
  (=6 bukti nyata ter-decay) memberi Brain hak mengubah ukuran lot. Sebelum ambang sizing
  tercapai, multiplier selalu netral `1.0`. Brain tidak punya hak menolak entry.
- **Ambang confidence sekarang seragam untuk semua sesi (V13).** `DynamicThresholdForBucket()`
  selalu mengembalikan `m_minConfidence` — lihat catatan V13 di atas untuk sejarah bug
  literal `10800` (pre-V13) dan kenapa levernya sekarang dipindah keluar dari fungsi ini
  sama sekali, bukan sekadar diperbaiki divisornya.
- **Satu getter untuk semua atribut bucket:** `GetBucketView()` → `SBrainBucketView`
  (confidence, sample, `winWeight`, `realEvidence`, `avgNetR`, `avgMFER`, `isBanned`,
  `level`). `GetConfidence()` dan `GetBucketSampleSize()` masing-masing menjalankan
  **ulang** fusion 3-sumber, jadi jangan memanggil beberapa getter untuk kandidat yang
  sama di dalam loop POI.
- **Decay bukti:** `DecayWeight = 0.5^(umurHari / 90)`. Bukti berumur > ~1 tahun praktis
  mati (365 hari ⇒ ~6 %, 970 hari ⇒ ~0,09 %). Ini penting saat menafsirkan run OOS.
- **Leakage guard** (sidecar `<dataset>.range.bin`, magic `YRNG`) hanya menolak **memuat**
  dataset kalau clock tester ≤ max-learned time; ia **tidak pernah** memblokir entry.
  Protokol validasi jujur: latih (matrix) periode A → validasi (strict) periode B setelah A.
- File brain persistent per broker/instrument (`InpBrainInstrumentKey`,
  `InpBrokerSpecificLiveBrain`) — jangan hardcode nama file, ikuti parameter yang sudah ada
  supaya data historis broker A tidak tercampur ke broker B.

- 每个交易机会都有 `brainBucketIdx`。它由时段、方向、POI 类型、缓解特征、Fib、**按 ATR 度量的区域大小**和趋势生成。见 `GetBucketIndex()`、`DecodePatternIndices()` 和 `GetHierarchyIndices()`。共有 **3,456** 个分组，即 4 时段 × 2 方向 × 2 POI × 3 OB × 2 FVG × 4 Fib × 3 区域 × 3 趋势。星期维度已移除，每个时段跨度为 864。分组逐级回退为 EXACT → CORE → MITIGATION → PROFILE。
- **每次修改分组结构，都要同时更新** `AI_FILE_VERSION`、`AI_STRATEGY_FINGERPRINT` 和 `AI_STRATEGY_NAMESPACE`。本节记录的标识为 `1370`、`2096183460`、`HYBRID_MSNRSMC_QRL_V17_OB15_OB45`。命名空间进入文件名和日志目录名，因此更新后会自动生成新数据集。旧数据保留但不加载。
- **明确拒绝含 43,200 个分组的旧数据集**（`RejectLegacyDataset()`）。旧区间以 pip、现区间以 ATR 度量，星期维度也有变化，相同索引的含义已不同，直接迁移或合并会污染新数据。
- 矩阵模式的 `evidenceWeight` 为 `1/N`。`N` 是同一 `setupEventId` 下实际成功挂出的同组订单数。一个机会下所有同组订单的权重之和为 1。
- 活跃的六个入场变体为 `OB_15`、`OB_45`、`FVG_50`、`FIB_618`、`FIB_705` 和 `FIB_790`。OB 入场在止损 10–40 pip 时用 OB15，41–70 pip 时用 OB45。因为操作员每次都从零开始回测，删除了 FVG 75/99 档和旧 Fib 别名。
- **Brain 只提供辅助信息。** 强制约定见第 15.1 节。
- **`IsSetupApproved()` 已删除。** `YANSTD.mq5` 和 `Modules/SignalEngine.mqh` 的候选评分只通过 `GetBucketView()` 读取 Brain。其 API 和分支都已移除否决功能。**2026-09-09 审计更新，见第 29 节。** v4.42 已删除无调用的 `GetSizingMultiplier()`，实盘手数只使用 `Defines.mqh` 的 `SetupGradeLotMultiplier()`。v4.46 删除亚盘系数 `GetSessionSizeMultiplier` 和 `InpAsiaSessionSizeMult`。`SmartBrain.mqh` 保留 `BrainLotMultiplier(winWeight)`，仅用于诊断报告 `LogEvidenceDensity()`，不影响实盘手数。
- **V13 起，所有路径的 `finalScore` 和 `qualityScore` 只使用 SMC 与 MSNR。** `SignalEngine.mqh` 删除在 `realEvidence >= AI_MIN_VETO_SAMPLE` 时计算 `conf * 0.70 + smcScore * 0.30` 的旧分支。该分支会通过 `SOFT_SCORE` 间接否决，和下文规则 (c) 修复的是同类问题。现在与 `YANSTD.mq5` 一样直接令 `finalScore = smcScore`。
- **V13 将亚盘时段规则从 Brain 中移出。** 旧 `DynamicThresholdForBucket()` 对亚盘返回 `m_asiaThreshold`（75%），对伦敦与纽约重叠时段返回 `m_overlapThreshold`（65%）。这把亚盘流动性较低的时段规则嵌入了 AI 置信度系统，无法单独调整或测试。修改后，函数对所有时段返回 `m_minConfidence`。亚盘规则曾移至 `CSessionManager::GetSessionSizeMultiplier()` 和 `InpAsiaSessionSizeMult`。v4.46 删除这组输入和设置方法，时段不再调整手数。**2026-09-05 审计更新。** 原为旧 `.set` 兼容保留的 `InpBrainAsiaThreshold` 和 `InpBrainOverlapThreshold` 已从声明、`ValidateInputs()` 和 `CSmartBrain::Init()` 签名彻底删除。删除前已确认两项没有对应成员变量，对各门槛均无影响。MT5 读取旧预设时会忽略未知字段，其余设置仍可加载。此次删除清单见第 17 节。
- **两个样本阈值需要分别保留。** `AI_MIN_DECISION_SAMPLE=1` 允许读取分组。`AI_MIN_SIZING_EVIDENCE=6` 要求达到 6 份经衰减的真实证据，才允许调整手数。在达到仓位阈值前，乘数始终为中性值 `1.0`。Brain 无权拒绝入场。
- **V13 的置信度门槛对所有时段一致。** `DynamicThresholdForBucket()` 总是返回 `m_minConfidence`。有关 V13 前的 `10800` 常量问题，以及把时段规则移出函数的原因，见上文 V13 说明。
- **通过同一个读取方法获得分组属性。** `GetBucketView()` 返回 `SBrainBucketView`，含置信度、样本、`winWeight`、`realEvidence`、`avgNetR`、`avgMFER`、`isBanned` 和 `level`。`GetConfidence()` 与 `GetBucketSampleSize()` 每次都会重新融合三个来源，因此在 POI 循环内避免对同一候选重复调用多个读取方法。
- **证据衰减。** `DecayWeight = 0.5^(证据年龄天数 / 90)`。365 天前的证据剩约 6%，970 天前剩约 0.09%。解读样本外结果时需要考虑这一点。
- **防止未来数据泄露。** 辅助文件 `<dataset>.range.bin` 的文件标识为 `YRNG`。当测试器时间早于或等于最后学习时间时，拒绝加载数据集，入场流程仍可继续。验证流程是在 A 区间用矩阵模式训练，再在晚于 A 的 B 区间用严格模式验证。
- Brain 持久化文件按券商和品种区分。使用 `InpBrainInstrumentKey` 和 `InpBrokerSpecificLiveBrain`，避免写死文件名或混用不同券商的历史数据。

---

## 10. Pola GUI Dashboard (v3 — Stats Dashboard)

### 中文 · 10. GUI 统计面板（v3）

**Prinsip:** dashboard = tampilan performa dari history akun (deal difilter magic EA) **plus** dua kartu
strategi read-only (Signal Status, MTF Trend Meter). Evaluasi sinyal untuk display **throttled**
(≤ 1× per 5 s / bar M3 baru) dan read-only (`invalidatePOI=false, mutateState=false`).
GUI tidak pernah mengubah state strategi.

**设计原则。** 面板展示从账户历史中按 EA 的 Magic 筛选的成交绩效，并提供「信号状态」和「多周期趋势」两张只读策略卡。供显示使用的信号评估限频（每 5 秒最多一次，或随新 M3 K 线触发），并设置 `invalidatePOI=false, mutateState=false`，以免改动策略状态。

File: `GUI\StatsDashboard.mqh` (`CStatsDashboard`). File lama `Dashboard.mqh`, `HeaderBar.mqh`,
`StatsPanel.mqh`, `TrendMeter.mqh` **tidak di-include lagi** (deprecated, disimpan untuk rujukan).
`ControlPanel.mqh` masih di-include hanya untuk **konstanta nama tombol** (`BTN_*`, `LBL_LOT_DISPLAY`)
yang dipakai `OnChartEvent` — tombol manual digambar ulang oleh `DrawControls()` sebagai strip kompak.

实现位于 `GUI\StatsDashboard.mqh` 的 `CStatsDashboard`。旧的 `Dashboard.mqh`、`HeaderBar.mqh`、`StatsPanel.mqh` 和 `TrendMeter.mqh` 已弃用，保留供参考。`ControlPanel.mqh` 只提供 `OnChartEvent` 使用的按钮名称常量（`BTN_*`、`LBL_LOT_DISPLAY`）。手动操作按钮由 `DrawControls()` 绘制成紧凑操作栏。

### Struktur (layout "rail + tiles + wide curve")

#### 中文 · 布局（左侧栏、指标卡、宽幅曲线）

| Blok | Isi | Klik |
|---|---|---|
| Title bar (44 px) | brand `YANSTD` + sub "YANSTD · MSNR + SMC", status `ACTIVE/PAUSE`, mode akun + login + broker, baris live (jam, float, open, pending) | `◷ periode`, `◔` DD, `▦` kalender, `◉/○` layer SMC, `☀/☾` tema, `—` minimize |
| **Rail kiri** (150×317) | `◆ PROFIT` % + net, blok accent **Balance / Equity**, Balance Start, Commission/Swap/Lots/Avg duration, `◆ SYMBOLS` | checkbox ALL (`✓`) & NONE (`×`); checkbox per simbol |
| **4 tile** kanan-atas (102×92) | Trades/Wins · Profit Factor/Recovery · donut Win Rate · donut DD | klik donut DD → toggle DD |
| **Equity curve** lebar (434×217) | canvas gradien, garis gold, area gradient, zero-line, label tanggal | — |
| **Signal Status** (372×104) | arah setup, entry/SL/TP, market line (spread · session · margin · Brain %), news + toast `Notify()` | — |
| **MTF Trend Meter** (204×104) | 6 TF (M3/M5/M15 · M30/H1/H4) bar `■□` + %, confluence, bintang, bias label | — |
| Control strip | risk · lot · TP1 · Limit · Cut 50% · Hapus · BUY · SELL · AUTO · CLOSE ALL | handler `OnChartEvent` |
| Popup Calendar / Daily Summary | kalender bulanan & ringkasan harian | `‹ ›`, sel hari, `✕` |

| 区域 | 内容 | 操作 |
|---|---|---|
| 标题栏（44 px） | YANSTD 标识和副标题，运行／暂停状态、账户模式、登录账号、券商，以及时间、浮动盈亏、持仓和挂单 | 周期、回撤、日历、SMC 图层、主题、最小化 |
| 左栏（150×317） | 收益率及净利、余额和净值、期初余额、佣金、掉期、手数、平均持仓时间和品种列表 | 全选、全不选或逐个勾选品种 |
| 右上四张卡（102×92） | 交易数与盈利笔数、盈利因子与恢复因子、胜率环、回撤环 | 点击回撤环切换回撤显示 |
| 宽幅净值曲线（434×217） | 渐变画布、金色曲线、渐变填充、零线及日期 | — |
| 信号状态（372×104） | 信号方向、入场价、SL、TP、点差、时段、保证金、Brain 百分比、新闻和 `Notify()` 提示 | — |
| 多周期趋势（204×104） | M3、M5、M15、M30、H1、H4 的进度条和百分比，以及共振度、星级与方向 | — |
| 操作栏 | 风险、手数、TP1、限价、减仓 50%、删除、买入、卖出、自动、全部平仓 | 由 `OnChartEvent` 处理 |
| 日历及日度摘要弹窗 | 月度日历与每日摘要 | 上一页、下一页、日期单元格、关闭 |

**Depth (anti-flat):** latar rounded dilukis ke **canvas** (`M_CV_BG`, `CAL_CVBG`, `DAY_CVBG`),
bukan objek rect: shell r=12, band judul, spine gold, hairline, lalu tiap kartu via `CvCard`
(shadow 2 lapis → slab stripe → body gradien r=8 → highlight). `OBJ_BUTTON` tetap kotak (batas MT5).
Font terpusat di `SD_F_*` (`Trebuchet MS` brand, `Segoe UI` judul, `Arial` angka).

**视觉层次。** 圆角背景绘制在画布上（`M_CV_BG`、`CAL_CVBG`、`DAY_CVBG`）。外壳圆角半径为 12，包含标题带、金色侧边线和细边线。每张卡由 `CvCard` 绘制两层阴影、色条、半径为 8 的渐变主体及高光。受 MT5 限制，`OBJ_BUTTON` 保持矩形。字体由 `SD_F_*` 统一定义，品牌用 Trebuchet MS、标题用 Segoe UI、数字用 Arial。

**Aturan urutan gambar (WAJIB):** MT5 melukis objek **berdasarkan urutan pembuatan**,
`OBJPROP_ZORDER` hanya prioritas klik. Karena itu `RebuildAll()` menghapus **juga** tombol legacy
`YANSTD_BTN_*` + `LBL_LOT_DISPLAY` sebelum menggambar ulang, dan canvas latar dibuat **pertama**;
shadow rect canvas dibuat **sebelum** `CreateBitmapLabel`. Bug "tombol hilang setelah
minimize/rebuild" berasal dari aturan ini.

**绘制顺序约定。** MT5 按对象创建顺序绘制，`OBJPROP_ZORDER` 控制点击优先级。`RebuildAll()` 重绘前也删除旧 `YANSTD_BTN_*` 和 `LBL_LOT_DISPLAY`，然后先建立背景画布。阴影矩形要在 `CreateBitmapLabel` 之前创建。最小化或重建后按钮消失的问题源于这项顺序规则。

**Aturan prioritas klik (WAJIB):** klik diterima objek dengan `OBJPROP_ZORDER` **tertinggi** di bawah
kursor. Latar popup memakai z 20–23, karena itu `Btn()` memberi semua tombol **z = 50** — jangan
pernah membuat rect/label dengan z ≥ 50, atau klik tombol akan ditelan latar.

**点击优先级约定。** 光标下 `OBJPROP_ZORDER` 最高的对象接收点击。弹窗背景的层级为 20–23，故 `Btn()` 将按钮层级设为 50。矩形或标签的层级应低于 50，以免挡住按钮。

**Jebakan nama:** `<Canvas\Canvas.mqh>` mendefinisikan macro `ARGB`, `XRGB`, `GETRGB*`,
`COLOR2RGB`, `RGB2COLOR`, `TRGB`. Jangan pakai nama itu untuk fungsi/variabel di modul yang
meng-include Canvas (helper internal dinamai `ToARGB`).

**命名限制。** `<Canvas\Canvas.mqh>` 定义了 `ARGB`、`XRGB`、`GETRGB*`、`COLOR2RGB`、`RGB2COLOR` 和 `TRGB` 宏。引用 Canvas 的模块应避开这些函数名或变量名。内部辅助函数命名为 `ToARGB`。

### Mesin data (`RefreshHistory`)

#### 中文 · 数据引擎（`RefreshHistory`）

- `HistorySelect(0, now)` **hanya** saat: deal count berubah, `MarkDataDirty()` dari
  `OnTradeTransaction(DEAL_ADD)`, atau fallback 60 s. Filter/periode/tema **tidak** membaca ulang history.
- Trade = agregasi per `DEAL_POSITION_ID` (IN/OUT/INOUT/OUT_BY), net = profit+komisi+swap, pips =
  avg-exit vs avg-open berbobot volume; posisi yang masih terbuka dikeluarkan.
- **Ledger** = semua deal akun (termasuk deposit/withdraw) → `BalanceAt(t)` = balance sekarang − Σ delta
  deal ≥ t (binary search + suffix-sum). Untuk "All History", Balance Start di-anchor ke saldo tepat
  sebelum trade pertama di set terfilter (bukan saldo sebelum deposit, yang = 0).
- Balance DD = max drawdown kurva `balanceStart + kumulatif net` dalam set terfilter.

- 只有成交数变化、`OnTradeTransaction(DEAL_ADD)` 调用 `MarkDataDirty()`，或触发 60 秒回退刷新时，才调用 `HistorySelect(0, now)`。更换筛选条件、统计周期或主题时不重新读取历史。
- 按 `DEAL_POSITION_ID` 聚合成交类型 IN、OUT、INOUT 和 OUT_BY。净额为利润、佣金、掉期之和。点数按成交量加权的平均退出价和平均入场价计算。尚未平仓的持仓不纳入。
- 账本包括账户全部成交及入金、出金。用二分查找与后缀和计算 `BalanceAt(t)`，即当前余额减去时间不早于 `t` 的全部余额变动。「全部历史」的期初余额采用筛选后首笔交易前的实际余额，避免以入金前的零余额为锚点。
- 余额回撤按筛选后「期初余额 + 累计净额」曲线计算。

### Kontrak efisiensi

#### 中文 · 效率约定

- Layout statis di-rebuild **hanya** saat `m_dirty` (data/tema/periode/filter/popup). Tick 1 s cuma
  update label live (~6 `SetText`) + warna tombol control strip.
- Canvas (2 donut + kurva) digambar ulang hanya saat rebuild; donut Equity DD saja yang live.
- Objek panel berprefix `YANSTD_UI_` (`SD_PFX`). Tombol trading tetap `YANSTD_BTN_*`.
  `OnDeinit` menghapus `YANSTD_UI_` / `OKX_UI_` lalu `YANSTD_` / `POI_` / `MACRO_`. `Destroy()` melepas canvas.
- Tester non-visual: GUI tidak dibuat.

- 仅在 `m_dirty` 为真时重建静态布局，触发项包括数据、主题、周期、筛选和弹窗。每秒更新只刷新实时标签（约六次 `SetText`）和操作栏按钮颜色。
- 两个环图和曲线的画布通常只在重建时重绘，净值回撤环实时刷新。
- 面板对象使用前缀 `YANSTD_UI_`（`SD_PFX`），交易按钮继续用 `YANSTD_BTN_*`。`OnDeinit` 先删除 `YANSTD_UI_` 和 `OKX_UI_`，再删除 `YANSTD_`、`POI_` 和 `MACRO_`。`Destroy()` 释放画布。
- 非可视化回测不创建 GUI。

### Overlay peta chart (v4.46 map)

#### 中文 · 图表地图叠加（v4.46）

`RenderAllSMCVisuals()` di `YANSTD.mq5` (bukan dashboard). Tester non-visual tetap skip.

此功能由 `YANSTD.mq5` 中的 `RenderAllSMCVisuals()` 绘制，非可视化回测跳过。

| Flag | Default | Objek |
|---|---|---|
| `InpShowZoneBoxes` | true | Kotak OB POI M5 aktif + label |
| `InpShowFVGBoxes` | true | Kotak FVG yang menempel POI aktif |
| `InpShowStructureLines` | true | Swing M15, event BOS/CHoCH terakhir, EQ 50% |
| `InpShowMSNRMap` | true | Zona Layer-1 aktif: King / A / V / OCL / QML / SBR / RBS + garis QML HEAD / key SBR-RBS |
| `InpShowFibLevels` | true | `FIB 0.618 / 0.705 / 0.786` dari `fiboSwingHigh/Low` zona MSNR (rumus OTE engine) |
| `InpShowM3Refine` | true | Kotak `M3 OB` / `M3 FVG` terakhir yang lolos gate parent di `SMC_Zone.visM3*` |

| 开关 | 默认值 | 绘制对象 |
|---|---|---|
| `InpShowZoneBoxes` | true | 活跃 M5 POI 的 OB 框和标签 |
| `InpShowFVGBoxes` | true | 与活跃 POI 关联的 FVG 框 |
| `InpShowStructureLines` | true | M15 摆动点、最近一次 BOS/CHoCH 及 50% 均衡线 |
| `InpShowMSNRMap` | true | 活跃的一层区域 King、A、V、OCL、QML、SBR、RBS，以及 QML 头部线和 SBR/RBS 关键线 |
| `InpShowFibLevels` | true | 按 OTE 引擎公式，用 MSNR 区域摆动高低点绘制 0.618、0.705、0.786 回撤位 |
| `InpShowM3Refine` | true | 最近通过父区门槛并记录于 `SMC_Zone.visM3*` 的 M3 OB 或 FVG 框 |

Prefix objek peta: `YANSTD_MAP_`. Tidak digambar: Fib mandiri di luar swing zona, scan M3 yang belum diterima engine, zona mitigated/expired. QML/SBR/RBS adalah tipe `ENUM_MSNR_ZONE_TYPE`, bukan objek terpisah dari peta MSNR.

地图对象使用 `YANSTD_MAP_` 前缀。区域摆动范围之外的独立 Fib、引擎未接受的 M3 扫描结果、已缓解或过期区域都不绘制。QML、SBR 和 RBS 是 `ENUM_MSNR_ZONE_TYPE` 的取值，统一归入 MSNR 地图。

### Setup mode (v4.46)

#### 中文 · 入场配置模式（v4.46 历史说明）

`InpSetupMode` (`Defines.mqh` `ENUM_SETUP_MODE`):

模式由 `Defines.mqh` 的 `ENUM_SETUP_MODE` 定义，通过 `InpSetupMode` 选择。

| Nilai | Gerbang | Entry/SL | Grade | Soft score |
|---|---|---|---|---|
| `SETUP_HYBRID` (0) | MSNR+OTE+M3 seperti tes 01–08 | mid M3 | `ClassifySetupGrade` | 45 / counter 75 |
| `SETUP_MSNR_PRIMARY` (1) | Map MSNR + OTE + sentuh/dekat key | B2 key / QML shoulder / mid; SL tepi MSNR | M1-β | 55 / counter 75 |
| `SETUP_SMC_PRIMARY` (2) | Rantai POI SMC + M3 | mid M3 | M2-β (tanpa map + !OTE = D) | 45 / counter 75 |

| 模式 | 入场门槛 | 入场价／止损 | 评级 | 软评分 |
|---|---|---|---|---|
| `SETUP_HYBRID`（0） | 按测试 01–08 使用 MSNR、OTE、M3 | M3 中点 | `ClassifySetupGrade` | 45，逆向 75 |
| `SETUP_MSNR_PRIMARY`（1） | MSNR 地图、OTE、触及或接近关键价位 | B2 关键位、QML 肩部或中点，SL 取 MSNR 边缘 | M1-β | 55，逆向 75 |
| `SETUP_SMC_PRIMARY`（2） | SMC POI 链及 M3 | M3 中点 | M2-β（无地图且不在 OTE 时为 D） | 45，逆向 75 |

ADX: default soft (`InpUseADXGuard`). Hard veto hanya jika `InpADXHardGateOnMode0=true`, mode HYBRID, dan ADX < `InpMinADX`. Mode 1/2 tetap soft. +DI/−DI dibaca sebagai bonus/penalti soft ±5, bukan gate baru. Funnel: hard = `REJECT_ADX_GUARD` (`ADX_M15_HARD_GATE`); soft = `REJECT_ADX_SOFT_PENALTY` (`ADX_M15_SOFT_PENALTY`). Jangan campur keduanya saat membaca statistik reject.

`InpUseADXGuard` 默认将 ADX 用于软评分。仅当 `InpADXHardGateOnMode0=true`、模式为 HYBRID 且 ADX 低于 `InpMinADX` 时才直接拒绝。模式 1 和 2 仍用软评分。+DI 和 −DI 用于加减 5 分。漏斗中的硬拒绝为 `REJECT_ADX_GUARD`（`ADX_M15_HARD_GATE`），软扣分为 `REJECT_ADX_SOFT_PENALTY`（`ADX_M15_SOFT_PENALTY`），解读统计时分别看待。

Preset eksperimen: `Presets/YANSTD_EXP_MODE1_MSNR_PRIMARY.set` (8889701), `YANSTD_EXP_MODE2_SMC_PRIMARY.set` (8889702). Live/RT tetap HYBRID. File Brain terpisah.

实验预设为 `Presets/YANSTD_EXP_MODE1_MSNR_PRIMARY.set`（8889701）和 `YANSTD_EXP_MODE2_SMC_PRIMARY.set`（8889702）。当时 Live 和 RT 仍用 HYBRID，Brain 文件相互独立。

Wiring: `YANSTD.mq5` `g_signal.SetSetupMode(InpSetupMode)`. Mode 1 tidak memakai loop POI `GenerateSignal`. Mode 2 memakai loop POI yang sama dengan HYBRID, tanpa evict `lostPrimaryAlignment`.

`YANSTD.mq5` 通过 `g_signal.SetSetupMode(InpSetupMode)` 应用模式。模式 1 不走 `GenerateSignal` 的 POI 循环。模式 2 沿用 HYBRID 的 POI 循环，但不会以 `lostPrimaryAlignment` 淘汰区域。

Dashboard: `0 HYB` / `1 MSNR` / `2 SMC` di control strip. Klik → `SetSetupMode` + hapus pending. Reload EA kembali ke `InpSetupMode` di `.set`.

当时操作栏显示 `0 HYB`、`1 MSNR`、`2 SMC`。点击后调用 `SetSetupMode` 并清除挂单。重新加载 EA 后，恢复 `.set` 中的 `InpSetupMode`。

Jam default (live, LIVE_BT, EXP 1/2, RT_01–08, input mq5): `InpTimeFilterMode=TIME_FILTER_ROLLOVER_HOLE`, blok 20–23 UTC. Soft mode 1 = 55. Cap POI mode 2 = 2.5×ATR.

当时实盘、LIVE_BT、EXP 1/2、RT_01–08 和 mq5 输入默认使用 `InpTimeFilterMode=TIME_FILTER_ROLLOVER_HOLE`，禁止在 UTC 20–23 时入场。模式 1 的软评分门槛为 55，模式 2 的 POI 上限为 2.5 倍 ATR。

Tipe order (bukan semua limit):

各路径的订单类型如下。

| Jalur | Order |
|---|---|
| Auto HYBRID / SMC_PRIMARY | Limit `ManageAutoLimitOrders` |
| Auto MSNR_PRIMARY, entry masih di depan harga | Limit `PlaceMSNRPrimaryLimit` |
| Auto MSNR_PRIMARY, entry sudah lewat (P1-B) | Market `ExecuteBuy` / `ExecuteSell` |
| Tombol dashboard BUY/SELL | Market |
| Tombol LMT | Limit |

| 路径 | 订单类型 |
|---|---|
| HYBRID 或 SMC_PRIMARY 自动路径 | 由 `ManageAutoLimitOrders` 下限价单 |
| MSNR_PRIMARY 自动路径，市场尚未越过入场位 | 由 `PlaceMSNRPrimaryLimit` 下限价单 |
| MSNR_PRIMARY 自动路径，市场已越过入场位（P1-B） | 由 `ExecuteBuy` 或 `ExecuteSell` 下市价单 |
| 面板 BUY/SELL | 市价单 |
| 面板 LMT | 限价单 |

Tidak ada buy stop / sell stop.

这套路径没有 Buy Stop 或 Sell Stop。

Grade mode 1 (`ClassifySetupGradeMSNRPrimary`): S = QML/SBR/RBS + virgin + King OK; A = A/V/OCL + virgin/single + King OK; B = premium/key selain itu.

模式 1 评级函数为 `ClassifySetupGradeMSNRPrimary`。S 对应未触及的 QML、SBR 或 RBS，且方向符合 King SNR。A 对应未触及或仅触及一次的 A/V/OCL，且方向符合 King SNR。其他高级区或关键区评级为 B。

Grade mode 2 (`ClassifySetupGradeSMCPrimary`): premium+inOTE+King OK + VIRGIN = **S+**, + SINGLE_TOUCH = **S** — keduanya lot **2.00x** (tanda `+` cuma menandai kualitas VIRGIN, bukan rung lot baru; sempat 2.25x di v4.47.4–v4.47.7, dikoreksi v4.47.8 §47); key+inOTE+King OK + VIRGIN = **A+**, + SINGLE_TOUCH = **A** — keduanya lot **2.00x**; B = ada map tapi PARTIAL / tidak inOTE / King lawan; C = tidak ada map tapi POI inOTE; D = tidak ada map dan !inOTE. Sejak v4.47.6: tidak ada map ≠ mitigated; `primaryMSNRZoneIdx` diisi overlap geometris saja (bukan `EvaluatePrimaryGate`); jalur limit wajib `bestPoiInOTE`. Detail §44.

模式 2 评级函数为 `ClassifySetupGradeSMCPrimary`。高级区位于 OTE 且符合 King SNR 时，未触及（VIRGIN）为 **S+**，仅触及一次（SINGLE_TOUCH）为 **S**。关键区在同等条件下分别为 **A+** 和 **A**。四者手数系数均为 **2.00 倍**。加号只标识未触及质量，v4.47.4 至 v4.47.7 曾用 2.25 倍，v4.47.8 已纠正，见第 47 节。存在地图匹配但区域部分缓解、未处于 OTE 或与 King SNR 相反时为 B。没有地图匹配但 POI 位于 OTE 时为 C，两项均缺失时为 D。v4.47.6 起，缺少地图匹配与已缓解状态分开处理，`primaryMSNRZoneIdx` 仅按几何重叠赋值，无需走 `EvaluatePrimaryGate`。限价路径要求 `bestPoiInOTE`，详见第 44 节。

### Konvensi kalau menambah elemen

#### 中文 · 新增面板元素的约定

1. Nama objek: `SD_PFX + "M_..."` (panel utama) agar ikut terhapus di `RebuildAll()`; popup pakai
   prefix popup-nya.
2. Elemen yang bisa diklik: tambahkan cabang di `HandleClick()` **sebelum** `return true` terakhir;
   set `m_dirty = true` bila mengubah state yang memengaruhi layout.
3. Kartu strategi hanya **read-only**; jangan tambahkan aksi yang mengubah state pipeline dari GUI.
4. Tema OKX: dark pitch-black + lime `#C5F82A`, light clean + charcoal/green.
   Semua warna token di `GUI/ControlPanel.mqh` dan `ApplyTheme()`. `InpDashboardDark` default true.
5. Jangan spam Journal dari `HandleClick`. Toast operator lewat `Notify()`.
6. Aksi yang ditolak jangan diam: pakai `Notify(msg)` (toast 6 s di baris L2 Signal card).
   Catatan produk: tombol BUY/SELL **bukan** market order buta — ia mengeksekusi sinyal engine
   saat itu, jadi kalau tidak ada setup valid tombol memang "tidak melakukan apa-apa" + toast.

1. 主面板对象用 `SD_PFX + "M_..."` 命名，使 `RebuildAll()` 一并删除。弹窗使用自己的前缀。
2. 在 `HandleClick()` 最后的 `return true` 前加入可点击元素的分支。若交互影响布局，设 `m_dirty = true`。
3. 策略卡仅供读取，界面操作不得改变策略流程的状态。
4. OKX 深色主题用纯黑和青柠绿 `#C5F82A`，浅色主题用清爽底色和炭灰、绿色。颜色由 `GUI/ControlPanel.mqh` 和 `ApplyTheme()` 统一维护。默认 `InpDashboardDark=true`。
5. 操作提示用 `Notify()`，避免 `HandleClick` 反复写入 Journal。
6. 操作被拒绝时用 `Notify(msg)`，在信号卡第二行提示 6 秒。BUY/SELL 执行引擎当前有效的入场信号。没有有效信号时不下单，并显示提示。

---

## 11. Persistence (File Biner Track)

### 中文 · 11. 持仓跟踪数据持久化

`COrderManager` menyimpan state posisi (`SPosTrack[]`) ke file biner dengan skema:

`COrderManager` 按下方结构将 `SPosTrack[]` 写入二进制文件。

```
[int version][int count][SPosTrack array...]
```

Nama file: `YANSTD_PosTrack_<server>_<login>_<symbol>_<magic>.bin` (karakter `/ \ :`
di-sanitize). Kalau menambah field baru ke `SPosTrack`, **wajib naikkan `version`**
(saat ini `500`) supaya file lama dengan layout berbeda tidak salah baca — `LoadTracks()`
memvalidasi `version == 500` sebelum membaca array.

文件名为 `YANSTD_PosTrack_<server>_<login>_<symbol>_<magic>.bin`，其中 `/`、`\` 和 `:` 会做安全字符处理。给 `SPosTrack` 添加字段时必须递增 `version`（此处记录的版本为 `500`），防止错误读取布局不同的旧文件。`LoadTracks()` 读取数组前校验 `version == 500`。

Tidak dipakai di mode tester (`MQLInfoInteger(MQL_TESTER)` → skip load/save), by design.

测试器模式下主动跳过读写，通过 `MQLInfoInteger(MQL_TESTER)` 判断。

Track array **dinamis** — `EnsureTrackCapacity()` grow `m_tracks` (reserve 64,
doubling) bila perlu; tidak ada fixed slot. `Init` sekarang (audit 2026-09-07)
me-reset array ke baseline 64 lalu `LoadTracks()` re-grow sesuai kebutuhan
persistensi (sebelumnya array tumbuh monotonik tanpa shrink lintas re-Init di
live). Counter `m_trackCount` di-decrement saat track di-remove.

跟踪数组动态扩容，没有固定槽位。`EnsureTrackCapacity()` 按需扩展 `m_tracks`，初始容量为 64，之后按倍数增长。2026-09-07 审计后，`Init` 将数组重置为 64，再由 `LoadTracks()` 根据持久化数据按需扩容。此前实时环境多次初始化时数组只增不减。删除跟踪记录时递减 `m_trackCount`。

---

## 12. Mode Testing & Safety Switch

### 中文 · 12. 测试模式与保护开关

- `MQLInfoInteger(MQL_TESTER)` — jalan di Strategy Tester.
- `MQLInfoInteger(MQL_VISUAL_MODE)` — tester visual (GUI & timer aktif).
- `MQLInfoInteger(MQL_FORWARD)` — segmen forward-test.
- **Historical Matrix Test** (`InpTesterExecutionMode=0`): eksplorasi hingga 6 kandidat aktif
  sekaligus (3 Fib + 2 OB + 1 FVG CE), pending cap = 6 — hasil PF/DD di tester adalah
  statistik **eksplorasi**, bukan performa strategi final. SmartBrain tidak memveto entry.
- **Live Strict Validation** (`InpTesterExecutionMode=1`): satu kandidat **terbaik per slot**
  per setup dan overlay risiko SmartBrain dapat aktif. SmartBrain tetap tidak memveto entry;
  setup-grade sizing aktif dan independen dari dataset Brain. Mode ini merepresentasikan
  perilaku live. Jumlah trade-nya **memang** jauh di bawah matrix; itu by design, bukan bug.
  - **Update kebijakan audit 2026-09-05:** pending cap **tidak lagi hardcoded ke `1`**.
    Sebelumnya `TryAutoEntry()` dan `ManageAutoLimitOrders()` memaksa `maxPending = 1` secara
    independen dari `InpMaxActivePositions`/`InpMultiLayerEntry`, sehingga seluruh pipeline
    evaluasi sinyal hanya bisa memegang satu kandidat sekaligus terlepas dari bagaimana input
    concurrency dikonfigurasi. Ini sekarang dianggap **keputusan produk yang disengaja**
    (bukan revert): `maxPendingSlots = g_multiLayerAllowed ? max(1, g_effectiveMaxPositions -
    openCount) : 1` — konsisten dengan ceiling hedging/netting-aware yang sudah dipakai untuk
    open position (§2 tabel `g_effectiveMaxPositions`). Konsekuensinya: akun **netting** atau
    `InpMultiLayerEntry=false` tetap berperilaku sama seperti sebelumnya (cap = 1, tidak ada
    perubahan). Akun **hedging** dengan `InpMultiLayerEntry=true` dan `InpMaxActivePositions>1`
    sekarang benar-benar bisa memegang beberapa kandidat/posisi independen sekaligus di STRICT —
    kalau Anda tidak menginginkan ini, set `InpMaxActivePositions=1` secara eksplisit di preset
    live/strict (§12 tabel Preset `.set` tidak berubah nilainya secara default, tapi levernya
    sekarang benar-benar hidup, jadi menaikkannya berdampak nyata). Detail lihat §17.
- `InpDataCollectionMode` hanya aktif kalau `historicalTester` true — **selalu diabaikan**
  di real/forward execution demi keamanan (lihat log `[YANSTD SAFETY]`).

- `MQLInfoInteger(MQL_TESTER)` 表示在策略测试器中运行。
- `MQLInfoInteger(MQL_VISUAL_MODE)` 表示可视化测试，启用 GUI 和计时器。
- `MQLInfoInteger(MQL_FORWARD)` 表示前向测试区间。
- **历史矩阵测试**（`InpTesterExecutionMode=0`）同时探索最多六个候选，包括三个 Fib、两个 OB 和一个 FVG 中点，挂单上限为六。测试器输出的盈利因子与回撤属于探索统计。SmartBrain 无权否决入场。
- **实盘严格验证**（`InpTesterExecutionMode=1`）每个交易机会的每个槽位仅选取最佳候选，允许 SmartBrain 参与风险调整。它仍无权否决入场，且按机会评级确定仓位的机制可独立于 Brain 数据集运行。此模式模拟实盘行为，交易数通常明显低于矩阵模式。
  - **2026-09-05 审计更新。** 以前 `TryAutoEntry()` 和 `ManageAutoLimitOrders()` 各自把 `maxPending` 固定为 1，导致 `InpMaxActivePositions` 和 `InpMultiLayerEntry` 的并发设置无法改变候选数量。现采用 `maxPendingSlots = g_multiLayerAllowed ? max(1, g_effectiveMaxPositions - openCount) : 1`，与第 2 节按对冲或净额账户决定的持仓上限一致。净额账户或关闭多层入场时，上限仍为 1。对冲账户启用多层入场且 `InpMaxActivePositions>1` 时，STRICT 可同时管理多个独立候选或仓位。希望仅保留一个槽位时，在实盘或严格预设中显式设为 1。默认预设值没有改变，调高后会实际影响并发，详见第 17 节。
- `InpDataCollectionMode` 仅在 `historicalTester` 为真时生效。真实执行和前向执行均忽略该设置，见 `[YANSTD SAFETY]` 日志。

Jangan ubah semantik dua mode ini tanpa memahami bahwa keduanya dipakai untuk tujuan analisis
yang berbeda (riset variasi vs. validasi realistis).

修改模式语义前，先确认两种模式各自服务的分析目的。矩阵模式研究不同变体，严格模式验证更接近实盘的表现。

### Urutan run untuk riset Brain: MATRIX dulu, baru STRICT

#### 中文 · Brain 研究顺序：先 MATRIX，后 STRICT

Di STRICT, `InpStrictValidationLearning=false` membuat Brain read-only. Dataset kosong tetap
menghasilkan baseline SMC+MSNR yang sah: setup-grade sizing tetap aktif, sedangkan SmartBrain
netral dan tidak memblokir entry. Jalankan MATRIX/learning terlebih dahulu hanya bila tujuan
run berikutnya memang mengukur overlay risiko Brain yang telah memiliki evidence.

STRICT 下，`InpStrictValidationLearning=false` 会令 Brain 只读。空数据集仍能形成有效的 SMC+MSNR 基线，评级仓位有效，Brain 保持中性并允许策略自行决定入场。只有下一次测试要衡量已有证据的 Brain 风险调整时，才需要先运行 MATRIX 学习。

Urutan riset Brain yang disarankan:

建议的 Brain 验证流程如下。

1. Run **MATRIX** (`InpDataCollectionMode=true`, learning ON) untuk memanen bukti.
2. Simpan/biarkan dataset Brain hasil run itu.
3. Run **STRICT** di atas Brain yang sudah terlatih tadi.

1. 运行 **MATRIX**，启用 `InpDataCollectionMode=true` 和学习，采集证据。
2. 保存该轮生成的 Brain 数据集，或将其留在运行环境中。
3. 用已训练的 Brain 数据集运行 **STRICT**。

EA sekarang mendeteksi kombinasi berbahaya ini sendiri dan mencetak `[YANSTD TEST VALIDITY]` tiga baris
di `OnInit`. Peringatan saja, bukan `INIT_FAILED` — baseline SMC+MSNR-only tetap sah kalau memang itu
yang diinginkan.

EA 会在 `OnInit` 检测上述设置组合，并打印三行 `[YANSTD TEST VALIDITY]` 提示。提示不会触发 `INIT_FAILED`，纯 SMC+MSNR 基线仍可按预期运行。

### Membaca `[YANSTD BRAIN DENSITY]`

#### 中文 · 解读 `[YANSTD BRAIN DENSITY]`

Dicetak dua kali per run (`INIT` dan `DEINIT`). Isinya kepadatan bukti Brain: jumlah bucket yang punya
bukti nyata, total unit bukti (mentah vs. setelah decay), rata-rata dan maksimum per bucket, jumlah
bucket yang dapat dibaca / dapat mengubah sizing / berstatus quarantine, dan populasi tiap rung lot.

每次运行分别在 `INIT` 和 `DEINIT` 输出密度信息，包括有真实证据的分组数量、原始和衰减后的证据总数、每组证据的均值与最大值、有权限读取或调整仓位的分组数、处于隔离状态的分组数，以及各手数档的数量。

Baris utama adalah **`sizing-capable`**. Nilai nol berarti semua bucket masih memakai multiplier
netral `1.0x`; PF/DD run itu berasal dari SMC+MSNR dan sizing dasar. Record matrix masuk dengan bobot
`1/ENTRY_VARIANT_COUNT` (=1/6) karena enam sibling dari satu setup saling berkorelasi dan bersama-sama
mewakili satu unit bukti. Record live masuk dengan bobot 1.0.

最关键的是 `sizing-capable`。值为零表示所有分组仍使用中性的 `1.0x`，当轮 PF 和 DD 来自 SMC+MSNR 与基础仓位机制。本段记录的矩阵权重为 `1/ENTRY_VARIANT_COUNT`（1/6），因为同一个机会产生的六个变体相互关联，合计代表一份证据。实盘记录权重为 1.0。

### Preset `.set`

#### 中文 · `.set` 预设

| File | Mode | Kunci pembeda |
|---|---|---|
| `YANSTD_16_Backtest_Very_High_Risk.set` | Backtest bebas breaker DD | Risk 5%; daily/equity DD cap 0; push alert OFF |
| `YANSTD_17_High_Risk.set` | Live high risk | Risk 3%; daily loss 6%; equity DD 20% |
| `YANSTD_18_Medium_Risk.set` | Live medium risk | Risk 1.5%; daily loss 4%; equity DD 12% |
| `YANSTD_19_Low_Risk.set` | Live low risk | Risk 0.5%; daily loss 2%; equity DD 8% |

| 文件 | 模式 | 主要差异 |
|---|---|---|
| `YANSTD_16_Backtest_Very_High_Risk.set` | 不启用回撤熔断的回测 | 风险 5%，日亏损与净值回撤上限为 0，关闭推送 |
| `YANSTD_17_High_Risk.set` | 实盘高风险 | 风险 3%，日亏损 6%，净值回撤 20% |
| `YANSTD_18_Medium_Risk.set` | 实盘中风险 | 风险 1.5%，日亏损 4%，净值回撤 12% |
| `YANSTD_19_Low_Risk.set` | 实盘低风险 | 风险 0.5%，日亏损 2%，净值回撤 8% |

Preset aktif v4.46 adalah peta lengkap satu-ke-satu dari seluruh input sumber (saat ini **190**). Nilai kosong
`InpFomcDatesOverride=` berarti kalender FOMC tester memakai fallback ordinal.
| `YANSTD_XAUUSD_LIVE_MATRIX.set` | Live / Demo — **forward exploration / training** | `InpTesterExecutionMode=0`, `InpDataCollectionMode=true`, `InpMultiLayerEntry=true`, `InpMaxActivePositions=8`, `InpMaxAggregateRiskPct=0`, `InpUseDynamicRisk=false`, dashboard ON, visual ON |
| `Presets/YANSTD_v441_VeryHighRisk.set` | Live / tester — Very High Risk | lihat §28 |
| `Presets/YANSTD_v441_HighRisk.set` | Live / tester — High Risk | lihat §28 |
| `Presets/YANSTD_v441_MediumRisk.set` | Live / tester — Medium Risk | lihat §28 |
| `Presets/YANSTD_v441_LowRisk.set` | Live / tester — Low Risk | lihat §28 |
| `YANSTD_XAUUSD_LIVE_STRICT.set` | Legacy strict | Jangan dipakai sebagai default 4.41; diganti paket `Presets/` |

v4.46 当时启用的预设与源码的 190 项输入一一对应。`InpFomcDatesOverride=` 为空时，测试器的 FOMC 日历回退到按序号推算日期。

| 文件 | 模式 | 主要差异 |
|---|---|---|
| `YANSTD_XAUUSD_LIVE_MATRIX.set` | 实盘或模拟账户前向探索／训练 | 执行模式 0，开启数据采集和多层入场，最多 8 个活跃持仓，总风险上限设为 0，关闭动态风险，开启面板与可视化 |
| `Presets/YANSTD_v441_VeryHighRisk.set` | 实盘或回测，极高风险 | 见第 28 节 |
| `Presets/YANSTD_v441_HighRisk.set` | 实盘或回测，高风险 | 见第 28 节 |
| `Presets/YANSTD_v441_MediumRisk.set` | 实盘或回测，中风险 | 见第 28 节 |
| `Presets/YANSTD_v441_LowRisk.set` | 实盘或回测，低风险 | 见第 28 节 |
| `YANSTD_XAUUSD_LIVE_STRICT.set` | 旧严格预设 | v4.41 默认改用 `Presets/` 中的预设组 |

#### Preset legacy 2026-09-06 (diarsipkan; jangan dipakai untuk konfigurasi baru)

##### 中文 · 2026-09-06 旧预设（已归档）

Empat preset ini dibuat untuk skalping dengan target multi-entry per sesi. **Semua circuit
breaker drawdown dimatikan dan kapasitas posisi dimaksimalkan** sesuai permintaan operator —
artinya `InpRiskPercent` adalah **satu-satunya** pengendali risiko yang masih hidup.

这四份预设用于每个时段多次入场的剥头皮测试。按当时的操作要求关闭所有回撤熔断并放大仓位容量，只保留 `InpRiskPercent` 作为风险约束。

| File | Tujuan | `InpRiskPercent` | Band SL (pip) | `MinSoftScore` / `MinRRR` | `ScanAllPOIs` |
|---|---|---|---|---|---|
| `YANSTD_01_High_Risk.set` | Agresif, multi-entry | 3.0 | 8 – 150 | 40 / 1.00 | `true` |
| `YANSTD_02_Medium_Risk.set` | Keseimbangan (dianjurkan sebagai baseline) | 1.5 | 10 – 120 | 45 / 1.10 | `true` |
| `YANSTD_03_Strict.set` | Paling selektif, hanya setup bermutu tinggi | 0.5 | 15 – 90 | 55 / 1.50 | `false` |
| `YANSTD_04_Test_Mode.set` | Riset / panen statistik matrix (maks. 6 kandidat) | 0.10 (`InpCollectionRiskPct`) | 8 – 150 | 35 / 1.00 | `true` |

| 文件 | 用途 | `InpRiskPercent` | SL 范围（pip） | `MinSoftScore` / `MinRRR` | `ScanAllPOIs` |
|---|---|---|---|---|---|
| `YANSTD_01_High_Risk.set` | 激进、多次入场 | 3.0 | 8–150 | 40 / 1.00 | `true` |
| `YANSTD_02_Medium_Risk.set` | 平衡，当时推荐作为基线 | 1.5 | 10–120 | 45 / 1.10 | `true` |
| `YANSTD_03_Strict.set` | 筛选最严格，只接受高质量机会 | 0.5 | 15–90 | 55 / 1.50 | `false` |
| `YANSTD_04_Test_Mode.set` | 矩阵研究及采集统计，最多六个候选 | 0.10（`InpCollectionRiskPct`） | 8–150 | 35 / 1.00 | `true` |

Keempatnya berbagi nilai ini:

四份预设共用下列设置。

```
InpMaxDailyLossPct      = 0     ; daily-loss halt   OFF
InpMaxEquityDDPct       = 0     ; equity-DD halt    OFF  (tanpa ini: halt PERMANEN seumur run)
InpMinMarginLevelPct    = 0     ; margin-level halt OFF
InpMaxAggregateRiskPct  = 0     ; cap agregat OFF — kalau dihidupkan ia menjadi
                                ; limitasi posisi de-facto
InpMaxActivePositions   = 8     ; tidak ada cap posisi efektif
InpMultiLayerEntry      = true
InpAllowSingleExitFallback = true
```

前三项依次关闭日亏损暂停、净值回撤暂停和保证金水平暂停。按原注释，净值回撤限制一旦触发会暂停该轮余下的运行。总风险上限为 0 时关闭，否则它会成为实际仓位限制。该组也把活跃仓位上限放宽至 8，并允许多层入场及单次退出回退。

> ⚠️ **Peringatan.** Konfigurasi ini sengaja menanggalkan jaring pengaman. Sebelum akun
> berdana sungguhan, hidupkan kembali minimal `InpMaxEquityDDPct` (20–30) dan
> `InpMaxActivePositions` (2–4). Tanpa keduanya, satu rangkaian loss panjang tidak memiliki
> rem apa pun selain ukuran lot per trade.

> **原文警告。** 这组配置主动取消了保护措施。用于真实资金账户前，原文要求至少重新启用 `InpMaxEquityDDPct`（20–30）并收紧 `InpMaxActivePositions`（2–4）。缺少这两个约束时，连续亏损只能由单笔手数限制。

`03_Strict` mematikan `InpScanAllPOIsWhenNoTrigger` — jadi ia mempertahankan perilaku lama
yang mewajibkan CHoCH M3 sebelum limit dipasang. Itu membuatnya berguna sebagai baseline A/B
untuk mengukur kontribusi perbaikan frekuensi entry (§18.2).

`03_Strict` 关闭 `InpScanAllPOIsWhenNoTrigger`，沿用挂限价单前必须检测到 M3 CHoCH 的旧行为。因此可用作 A/B 测试基线，衡量入场频率改动的贡献，见第 18.2 节。

Catatan preset yang mudah bikin salah tafsir:

下列历史预设细节容易误读。

- Tangga lot SPEC-C **hanya hidup kalau `InpUseDynamicRisk=true`**. Kalau menyalin preset lama
  yang masih `false`, tangga itu mati total tanpa pesan error apa pun.
- Cap agregat **3,0 %** dipilih supaya dua posisi rung teratas (2 × 0,50 % × 2,50x = 2,50 %) masih
  lolos. Menurunkannya ke 1,0 % akan mematikan dua rung teratas secara senyap.
- MATRIX sengaja `InpUseDynamicRisk=false`: risiko flat menjaga bukti yang dipanen tidak bias sizing.
- Jam tester (`InpTesterUTCOffsetWinter` / `InpTesterUseEuropeanDST`) **wajib** sama dengan timezone
  export data QDM: broker EEST = 2/true, broker UTC = 0/false.
- `InpSLATRMult=0.50` (preset yang masih 0.20 adalah preset lama).
- **Audit 2026-09-05:** `InpMaxActivePositions=1` di kedua preset STRICT/LIVE di atas tetap
  nilai default yang dianjurkan, tapi sejak pending-cap dinamis (§12, §17) angka ini sekarang
  **benar-benar mengontrol concurrency di STRICT/LIVE**, bukan cuma di MATRIX. Menaikkannya di
  akun hedging akan langsung membuka beberapa slot kandidat/posisi independen sekaligus di
  produksi — treat sebagai keputusan risiko baru, bukan sekadar tuning angka.

- 只有 `InpUseDynamicRisk=true` 时，SPEC-C 手数分档才生效。复制仍设为 `false` 的旧预设会禁用这套分档，且无报错。
- 选择 3.0% 的总风险上限，是为了允许两个最高档仓位同时存在（2 × 0.50% × 2.50 = 2.50%）。降至 1.0% 会使最高两档无法通过，且无提示。
- MATRIX 刻意关闭动态风险，使用固定风险以免采集证据受仓位差异影响。
- 测试器时间设置 `InpTesterUTCOffsetWinter` 和 `InpTesterUseEuropeanDST` 必须与 QDM 导出时区一致。EEST 券商为 2/`true`，UTC 券商为 0/`false`。
- 当时 `InpSLATRMult=0.50`，仍为 0.20 的是旧预设。
- **2026-09-05 审计。** 上述 STRICT 和 LIVE 预设仍建议默认 `InpMaxActivePositions=1`。挂单上限改为动态计算后（见第 12、17 节），这个值同时决定 STRICT、LIVE 和 MATRIX 的并发。在对冲账户调高它，会开放多个独立候选和仓位槽位，原文要求把它当作风险决策。

#### Preset audit-fixed 2026-09-06

##### 中文 · 2026-09-06 审计修订预设

Gunakan tiga file baru di folder `Presets`. Ketiganya memakai acceptance band stop
struktural **10–70 pip** (XAUUSD: kira-kira $1–$7), `InpMinimumStructuralRRR=1.60`,
dan circuit breaker aktif. Dengan TP1/TP2 aktif, EA juga memerlukan ruang struktural
minimal sampai TP2 (`1.6R`), bukan hanya nilai baseline yang lebih rendah.

使用 `Presets` 目录中的三份新文件。三者允许的结构止损区间为 10–70 pip（XAUUSD 价格约变动 1–7 美元），`InpMinimumStructuralRRR=1.60`，并开启熔断。启用 TP1、TP2 时，EA 还要求结构空间至少能到 TP2（1.6R）。

| File | Tujuan | Risiko per setup | Batas eksposur | Mode eksekusi |
|---|---|---:|---|---|
| `YANSTD_05_High_Risk.set` | Live/demo agresif namun dibatasi | 1.5% | 4 posisi, 4% agregat, daily loss 4%, DD 10% | strict, kandidat terbaik |
| `YANSTD_06_Low_Risk.set` | Live/demo konservatif | 0.5% | 2 posisi, 1% agregat, daily loss 2%, DD 4% | strict, kandidat terbaik |
| `YANSTD_07_Backtest.set` | Eksplorasi Strategy Tester tanpa breaker | 0.10% per cluster | hingga 8 posisi/pending koleksi, aggregate/daily/DD/margin breaker OFF | matrix collection |

| 文件 | 用途 | 每个机会的风险 | 风险敞口 | 执行模式 |
|---|---|---|---|---|
| `YANSTD_05_High_Risk.set` | 受限的激进实盘或模拟交易 | 1.5% | 4 个仓位、总风险 4%、日亏损 4%、回撤 10% | 严格，最佳候选 |
| `YANSTD_06_Low_Risk.set` | 保守实盘或模拟交易 | 0.5% | 2 个仓位、总风险 1%、日亏损 2%、回撤 4% | 严格，最佳候选 |
| `YANSTD_07_Backtest.set` | 无熔断的策略测试器探索 | 每簇 0.10% | 最多 8 个采集仓位或挂单，关闭总风险、日亏损、回撤和保证金熔断 | 矩阵采集 |

Preset Backtest sengaja mengaktifkan collection mode dan menonaktifkan breaker risiko agar
seluruh funnel entry dapat diukur. Hasilnya adalah statistik eksplorasi, bukan performa live;
gunakan tick nyata, spread/komisi broker, dan preset strict terpisah untuk out-of-sample.

回测预设启用采集模式并关闭风险熔断，以测量完整的入场筛选漏斗。结果用于探索。样本外验证应使用真实 tick、券商点差和佣金，以及独立的严格预设。

---

## 13. Konvensi Bahasa & Logging

### 中文 · 13. 语言与日志约定

Codebase ini **sengaja bilingual**:

源码按用途使用两种语言。

- Komentar kode & nama identifier → **Inggris**.
- Sebagian `Print()`/`Alert()` user-facing → **Indonesia** (mis. pesan validasi data
  historis, warning safety tertentu), sebagian lain Inggris dengan prefix `[YANSTD ...]`.

- 代码注释和标识符使用英语。
- 部分面向用户的 `Print()` 或 `Alert()` 使用印尼语，例如历史数据校验信息及特定安全警告。其他消息使用带 `[YANSTD ...]` 前缀的英语。

Ini bukan inkonsistensi yang perlu "diperbaiki" — pertahankan bahasa yang sudah dipakai
di sekitar baris yang diedit. Kalau menambah log baru, ikuti gaya prefix yang sudah ada:
`Print("YANSTD SMC: ...")`, `Print("⚠️ [YANSTD SAFETY] ...")`, `Print("[YANSTD TEST MODE] ...")`.
Peringatan yang bisa berulang tanpa arah baru (reject gate, risk cap, fallback sizing)
wajib lewat `LogThrottled(tag, minIntervalSec, msg, level)` di `Defines.mqh` — bukan
`Print()` mentah — supaya mode Matrix/Collection tidak membengkakkan journal.

保持编辑位置周围使用的语言。新增日志沿用现有前缀，例如 `Print("YANSTD SMC: ...")`、`Print("⚠️ [YANSTD SAFETY] ...")`、`Print("[YANSTD TEST MODE] ...")`。可能在情况未变化时反复出现的警告，包括门槛拒绝、风险上限和仓位回退，都须通过 `Defines.mqh` 的 `LogThrottled(tag, minIntervalSec, msg, level)` 写入，避免 Matrix 或 Collection 记录过多。

---

## 14. Checklist Saat Menambah Fitur Baru

### 中文 · 14. 新增功能检查清单

1. Baca bagian relevan dokumen ini dulu (§5–§12, dan §15.1 kalau menyentuh SmartBrain).
2. Tambah input baru? → taruh di `input group` yang paling relevan, ikuti gaya penamaan
   sekitar grup itu (`InpPascalCase` untuk grup baru; JANGAN buat `inp_snake_case` baru
   kecuali menyambung ke fungsi lama yang sudah pakai gaya itu).
3. Tambah validasi input baru → di `ValidateInputs()`, dekat input yang secara tematik
   terkait, ikuti pola `else if(...) reason = "...";`.
4. Input baru yang dibaca modul → **wajib** di-push dari `OnInit()` lewat setter; modul
   tidak bisa melihat `input` EA.
5. Trading action baru (kirim/modif/tutup order) → **harus** lewat method baru/existing
   di `COrderManager`, jangan panggil `CTrade` di file lain.
6. Reject reason baru → enum + switch-case sekaligus (§8).
7. Ubah struktur dashboard → ikuti checklist §10.
8. Ubah `SPosTrack`/format file track → bump `version` (§11).
9. Ubah skema bucket Brain → bump `AI_FILE_VERSION` + `AI_STRATEGY_FINGERPRINT` +
   `AI_STRATEGY_NAMESPACE` (§9).
10. Selesai edit → cek balance kurung kurawal/biasa/siku per file yang diubah sebelum
    menyerahkan hasil (indikasi cepat ada baris ketinggalan/kepotong), lalu compile di
    MetaEditor dan pastikan 0 error / 0 warning.
11. Update versi + tanggal di header file yang diubah signifikan (§5 template).
    Perubahan rilis EA: sinkronkan seluruh field dari `YANSTD_VERSION` melalui
    `Tools/sync_version.py` atau `Tools/Sync-Version.ps1`; identitas aktif selalu
    tercantum di pembuka dokumen.
12. Update tabel di §15.3 kalau menambah/mengubah lever tunable, dan §15.4 kalau item
    backlog selesai. Alignment spek Tahap 0/3/4 = §23.

1. 先读本文相关内容（第 5–12 节）。涉及 SmartBrain 时再读第 15.1 节。
2. 新输入归入最相关的 `input group`，沿用所在分组的风格。新组用 `InpPascalCase`，只有对接沿用旧风格的既有函数时才新增 `inp_snake_case`。
3. 在 `ValidateInputs()` 中靠近相关输入的位置补校验，遵循 `else if(...) reason = "...";` 形式。
4. 模块无法直接读取 EA 的 `input`，应从 `OnInit()` 调用设置方法显式传入。
5. 新增交易动作（下单、改单、平仓）须通过 `COrderManager` 的新方法或现有方法执行。其他文件不可直接调用 `CTrade`。
6. 增加拒绝原因时，同时更新枚举和 `switch case`（第 8 节）。
7. 修改面板结构时按第 10 节检查。
8. 修改 `SPosTrack` 或其文件格式时递增 `version`（第 11 节）。
9. 修改 Brain 分组结构时，一并更新 `AI_FILE_VERSION`、`AI_STRATEGY_FINGERPRINT` 和 `AI_STRATEGY_NAMESPACE`（第 9 节）。
10. 编辑完成后检查改动文件的花括号、圆括号和方括号是否配对，以发现遗漏或截断。随后在 MetaEditor 编译，确认零错误、零警告。
11. 对有显著改动的文件更新文件头版本和日期（第 5 节模板）。EA 发版时，用 `Tools/sync_version.py` 或 `Tools/Sync-Version.ps1` 从 `YANSTD_VERSION` 同步各处版本字段。当前版本标识应写在文档开头。
12. 新增或改变调节参数时更新第 15.3 节表格。完成待办时更新第 15.4 节。阶段 0、3、4 的规格对应见第 23 节。

---

## 15. Aturan Mengikat, Lever Tunable & Backlog

### 中文 · 15. 强制约定、可调参数与待办事项

### 15.1 Aturan yang tidak boleh dilanggar

#### 中文 · 15.1 必须遵守的约定

Enam aturan di bawah ini pernah dilanggar dan setiap kali menghasilkan kerusakan nyata.
Kalau sebuah perubahan menyentuh salah satunya, uji ulang terhadap aturannya.

下列六项约定过去都曾被违反，并造成实际问题。改动涉及其中任何一项时，应针对该约定重新验证。

**(a) SmartBrain adalah OVERLAY sizing, bukan prasyarat entry.**
Yang memutuskan sebuah trade dibuka adalah aturan **SMC + MSNR**. **[Diperbarui audit
2026-09-09]** Brain historically adjusted lot via `GetSizingMultiplier()`, tapi fungsi itu
sudah dihapus total sebagai dead code di v4.42 (§29) — lot sizing live sekarang murni
`SetupGradeLotMultiplier()` berbasis setup grade (lihat tabel di bawah), independen dari
Brain. Bucket yang belum memiliki
`AI_MIN_SIZING_EVIDENCE` bukti nyata ter-decay selalu netral (`1.0x`). Pola buruk yang sudah
memiliki cukup bukti dibatasi ke paling besar `0.50x`; ia tetap tidak membatalkan setup.

**（a）SmartBrain 只辅助仓位计算，入场由 SMC 和 MSNR 规则决定。** 2026-09-09 审计更新记录，Brain 曾通过 `GetSizingMultiplier()` 调整手数，但 v4.42 已删除这段无效代码，见第 29 节。该版本的实盘仓位由 `SetupGradeLotMultiplier()` 按评级计算，独立于 Brain。经衰减的真实证据未达到 `AI_MIN_SIZING_EVIDENCE` 时，分组保持 `1.0x`。原文同时保留旧辅助规则的约束：负面模式积累足够证据后，仓位系数最多为 `0.50x`，仍不撤销交易机会。

Jangan menambahkan kembali API atau cabang `IsSetupApproved()` ke pipeline. Perubahan Brain
baru harus tetap menghasilkan multiplier sizing dan tidak boleh melakukan `continue` /
`return false` pada kandidat entry. Aturan ini mencegah deadlock saat Brain belum mempunyai
bukti TAKE.

避免在执行流程中重新引入 `IsSetupApproved()` API 或分支。Brain 的新逻辑应输出仓位乘数，不能在候选入场路径中执行 `continue` 或 `return false`。这样可防止 Brain 尚无 TAKE 证据时，系统无法通过新交易积累证据。

**(b) "Boleh dibaca" dan "boleh mengubah sizing" adalah dua ambang berbeda.**
`AI_MIN_DECISION_SAMPLE` (=1) untuk membaca bucket; `AI_MIN_SIZING_EVIDENCE` (=6 bukti nyata
ter-decay) untuk mengubah multiplier lot. Menyatukannya kembali akan membuat satu hasil awal
mengubah risiko secara berlebihan.

**（b）读取分组和调整仓位分别使用独立阈值。** `AI_MIN_DECISION_SAMPLE=1` 控制能否读取分组，`AI_MIN_SIZING_EVIDENCE=6` 要求至少六份经衰减的真实证据才可调整手数乘数。合并两个阈值会让单次早期结果过度影响风险。

Satu "sample" = satu unit bukti **penuh**. `EffectiveBucketSample` memakai `MathFloor` murni, jadi
`AI_MIN_DECISION_SAMPLE = 1` berarti 1 trade live atau seluruh sibling matrix dari satu setup
yang bobot `1/N`-nya sudah berjumlah satu unit.
Jangan kembalikan pembulatan `MathFloor(x + 0.5)`: dengan pembulatan itu setengah unit (5 setup
matrix) sudah dilaporkan sebagai "sample 1", sehingga bucket EXACT setipis itu terpilih dan
mengalahkan bucket PROFILE yang memegang 27 unit — fallback EXACT → CORE → MITIGATION → PROFILE
justru dilewati tepat di titik yang paling butuh fallback. Itu overfitting pada ~3.456 bucket
dengan bukti yang jauh lebih sedikit, bukan pembacaan yang lebih sensitif.

一个样本等于一份完整证据。`EffectiveBucketSample` 直接用 `MathFloor` 向下取整。因此一个样本可以是一笔实盘交易，也可以是同一交易机会的一组矩阵变体，其 `1/N` 权重相加必须为 1。避免恢复 `MathFloor(x + 0.5)`：原文举例，半份证据（五个矩阵机会）会被报成一个样本。这样一来，即使 PROFILE 持有 27 份证据，证据稀薄的 EXACT 也可能抢先入选，令 EXACT → CORE → MITIGATION → PROFILE 的回退在最需要时失效。在约 3,456 个分组上，这会放大过拟合。

**(c) `finalScore`/`qualityScore` tidak pernah di-blend dengan Brain confidence — V13.**
Sampai V12 ada blend bertingkat (`realEvidence >= AI_MIN_VETO_SAMPLE` ⇒ 70/30 (AI/SMC),
`>= 2.0` ⇒ 30/70) yang dimaksudkan sebagai kompromi, tapi itu sendiri masih **veto lewat
pintu belakang** di gate `SOFT_SCORE`: bucket berisi bukti nyata sesedikit 2 sampel saja
sudah bisa menarik `finalScore` turun cukup untuk gagal di ambang. V13 menghapus blend ini
sepenuhnya di kedua jalur (`YANSTD.mq5` dan `Modules/SignalEngine.mqh`): `finalScore =
smcScore` **selalu**, tanpa syarat evidence apa pun. `EffectiveBucketSample` (yang
digelembungkan bobot Q shadow-SKIP) tidak lagi relevan di sini karena tidak ada blend yang
bisa di-key ke situ.

**（c）V13 起，`finalScore` 和 `qualityScore` 不再混入 Brain 置信度。** V12 及之前分档融合：当 `realEvidence >= AI_MIN_VETO_SAMPLE` 时 AI/SMC 权重为 70/30，当 `realEvidence >= 2.0` 时为 30/70。即使只有两个真实样本，融合分数也可能跌破 `SOFT_SCORE`，让 Brain 间接否决候选。V13 在 `YANSTD.mq5` 和 `Modules/SignalEngine.mqh` 两路均移除融合，始终令 `finalScore = smcScore`。因此，曾被 Q 学习影子 SKIP 权重抬高的 `EffectiveBucketSample` 不再影响该评分。

**(d) `DynamicThresholdForBucket()` sekarang session-agnostic — V13.**
Sampai V12 fungsi ini membagi `bucketIdx` dengan `AI_TOTAL_BUCKETS / 4` untuk mendapatkan
`sessionIdx`, lalu mengembalikan `m_asiaThreshold` (sesi Asia) atau `m_overlapThreshold`
(sesi Overlap) — dan literal `10800` yang pernah tertinggal dari layout 43.200 bucket
membuat `sessionIdx` permanen 0 (semua sesi dinilai dengan ambang Asia, `InpMinAIConfidence` +
`InpBrainOverlapThreshold` jadi dead code). V13 menghapus cabang session ini sepenuhnya:
fungsi selalu mengembalikan `m_minConfidence` untuk **semua** bucket, sesi apa pun. Kelas
bug "divisor literal yang desync dari `AI_TOTAL_BUCKETS`" jadi tidak mungkin terjadi lagi di
titik ini karena tidak ada lagi pembagian sama sekali — bukan karena diperbaiki, tapi karena
levernya sudah dipindah keluar dari Brain (lihat §9). Pengali sesi itu sendiri
dihapus di v4.46; sesi tidak mengubah lot.
`InpBrainAsiaThreshold` / `InpBrainOverlapThreshold` dipertahankan hanya untuk kompatibilitas
`.set` lama.

**（d）V13 起，`DynamicThresholdForBucket()` 对各时段使用统一阈值。** V12 及之前以 `bucketIdx / (AI_TOTAL_BUCKETS / 4)` 计算 `sessionIdx`，再为亚盘或重叠时段返回 `m_asiaThreshold` 或 `m_overlapThreshold`。旧 43,200 分组结构遗留的常量 `10800` 曾导致 `sessionIdx` 恒为 0，所有时段误用亚盘阈值，使 `InpMinAIConfidence` 与 `InpBrainOverlapThreshold` 失效。V13 移除该除法和时段分支，始终返回 `m_minConfidence`。时段调整从 Brain 中移出，见第 9 节。v4.46 又删除时段乘数，时段不再调整手数。本段记载 `InpBrainAsiaThreshold` 和 `InpBrainOverlapThreshold` 仅为兼容旧 `.set` 保留，第 9 节另有后续移除记录。

**(e) Shadow SKIP tidak boleh menyegarkan jam decay bucket. [SEBAGIAN MOOT sejak
audit 2026-09-09 — lihat §31, koreksi lebih lanjut di bawah]**
`lastUpdateTime` adalah satu-satunya input umur untuk `DecayWeight`, dan berlaku untuk **seluruh**
bucket. Kalau shadow ikut menstempelnya, satu counterfactual membuat semua bukti di bucket itu
"segar" lagi — termasuk bukti nyata yang seharusnya melemah. Dan karena setiap veto melahirkan satu
shadow, bucket yang terus di-veto justru jam decay-nya terus di-reset, jadi **veto tidak pernah
kedaluwarsa** dan niat MED-G ("verdict basi kehilangan wewenang veto") tidak pernah benar-benar
berlaku. Aturan ini dulu ditegakkan di **dua** tempat — `ProcessShadowTrades()` dan jalur replay
journal. **Status sekarang (dikoreksi):** `ProcessShadowTrades()`/`RegisterShadowTrade()`/
`struct SShadowTrade` sudah dihapus total di audit 2026-09-09 (dead code — `shadowEnabled` selalu
`false`, tidak pernah dipanggil dari `YANSTD.mq5`), jadi **tidak ada lagi jalan untuk membuat
record SKIP (`action==0`) baru**. Tapi `ReplayJournal()` (masih ada, tidak disentuh audit ini)
tetap bisa memutar ulang segmen journal biner lama dari disk yang berisi record `action==0` —
baik dari sebelum fix ini, atau dari versi codebase yang lebih tua di mana `shadowEnabled` pernah
default `true`. Guard yang sama (`if(action == 1 || BucketEvidence(...) <= 0.0)
lastUpdateTime = ...`) masih ada persis di `ReplayJournal()` dan **masih wajib dipertahankan** —
jangan hapus atau longgarkan guard itu meski subsistem live-nya sudah tidak ada, karena journal
lama yang masih dipakai operator bisa saja masih berisi record SKIP.

**（e）影子 SKIP 不得重置分组的衰减时间。** `lastUpdateTime` 是 `DecayWeight` 的唯一时间输入，对整个分组生效。若影子交易更新它，一条反事实记录就会让包括真实证据在内的全组证据恢复为新证据。旧逻辑每次否决都会生成一条影子记录，持续否决便会反复重置时间，破坏 MED-G 所要求的「陈旧判断失去否决权限」。过去 `ProcessShadowTrades()` 和日志回放都执行此约束。2026-09-09 审计删除了 `ProcessShadowTrades()`、`RegisterShadowTrade()` 和 `SShadowTrade`，因为 `shadowEnabled` 始终为 `false`，主程序从未调用。现在不会新增 `action==0` 的 SKIP 记录，但 `ReplayJournal()` 仍能加载修复前或影子模式曾默认开启的版本写入的旧记录。因此必须保留回放中的 `if(action == 1 || BucketEvidence(...) <= 0.0) lastUpdateTime = ...` 检查。详见第 31 节。

**(f) Kunci tangga lot SPEC-C adalah `winWeight` yang sudah di-decay.**
`GetBucketView` dulu menyerahkan `winWeight` mentah sementara `realEvidence` di baris sebelahnya
sudah di-decay — dua standar berbeda untuk data yang sama, berjarak satu baris. Efeknya: bucket tua
dengan `winWeight = 20` menghasilkan `realEvidence ≈ 0,02` (benar: tidak punya wewenang veto) tapi
**tetap** menarik rung 2,50x, jadi risiko 2,5x per trade dari bukti yang sistemnya sendiri anggap
kedaluwarsa — dan karena cap agregat 3,0 %, clamp tidak pernah aktif sehingga tidak ada warning
apa pun di log. Rung harus **diraih ulang**, bukan diwarisi selamanya.

**（f）SPEC-C 的手数档位依据衰减后的 `winWeight`。** 旧 `GetBucketView` 曾返回原始 `winWeight`，却对同一分组的 `realEvidence` 做衰减。结果是某个老分组的 `winWeight=20`、`realEvidence≈0.02`，后者已不足以否决，却仍可触发 `2.50x` 档位。由于 3.0% 总风险上限未被触发，日志也没有告警。高档位需要由当前有效证据重新达到。

Ditambah aturan struktural yang sudah ada di bagiannya sendiri: hanya `COrderManager` yang
menyentuh broker (§3), rantai sizing tidak boleh dipotong (§7), enum reject selalu berpasangan
dengan `case` (§8), bump identitas dataset saat skema bucket berubah (§9), bump `version` saat
`SPosTrack` berubah (§11).

同时遵守各节的结构约定。券商交互统一经 `COrderManager`（第 3 节），仓位计算链不能截断（第 7 节），拒绝原因枚举和 `case` 必须一起更新（第 8 节），修改分组结构时更新数据集标识（第 9 节），修改 `SPosTrack` 时更新 `version`（第 11 节）。

### 15.2 Spesifikasi entry & sizing yang berlaku

#### 中文 · 15.2 入场与仓位规格

**Entry** = kombinasi **SMC + MSNR**, titik — MSNR+SMC memutuskan sendiri kelayakan entry
tanpa syarat apa pun dari Brain. Sejak v4.34 trigger market default adalah **syarat
gabungan Tahap 4**: Liquidity Sweep M3 terkonfirmasi **dan** CHoCH M3 terkonfirmasi
di dalam Zona_Final (`InpRequireM3Sweep=true`). M5 refinement default-nya **subset**
zona M15 (`InpRequireM5ContainedInM15=true`). Kedua lever bisa di-revert tanpa
menyentuh kode. "Reward > risk" (RR > 1,0) dijamin struktural oleh
`InpMinimumStructuralRRR=1.10`, independen dari Brain. Brain Bucket **tidak** menambah syarat
entry apa pun di atas itu. **[Diperbarui audit 2026-09-09, lihat §9 & §29]** Riwayat lama
menyebut `avgMFER = totalMFER / BucketEvidence` yang jatuh di bawah `InpBrainMinRewardRisk`
sebagai salah satu dari beberapa kondisi yang menurunkan pengali lot ke rung 0,50x lewat
`GetSizingMultiplier()` — fungsi itu sekarang sudah dihapus total (bukan sekadar dinetralkan
ke 1.0), dan audit ini juga mengonfirmasi `InpBrainMinRewardRisk`/`avgMFER`/`isBanned` tidak
pernah benar-benar ditegakkan di jalur eksekusi manapun bahkan sebelum fungsi itu dihapus:
`bestView` (`YANSTD.mq5`, `TryAutoLimitFallback`) diisi lalu tidak pernah dibaca lagi. Nilai
`InpBrainMinRewardRisk` sekarang murni diagnostik/telemetry, tidak menyentuh lot sama sekali.

**入场由 SMC 和 MSNR 联合判断。** 自 v4.34 起，默认市价触发要求在 `Zona_Final` 内同时确认 M3 流动性扫荡和 M3 CHoCH（`InpRequireM3Sweep=true`）。M5 细化区默认必须完全包含在 M15 区域中（`InpRequireM5ContainedInM15=true`）。两项都可通过配置调整。结构盈亏比由 `InpMinimumStructuralRRR=1.10` 约束，Brain 不额外增加入场门槛。**2026-09-09 审计更新（第 9、29 节）。** 早期文档曾指 `avgMFER = totalMFER / BucketEvidence` 低于 `InpBrainMinRewardRisk` 时，可通过 `GetSizingMultiplier()` 把手数系数降低到 `0.50x`。该函数已彻底删除。审计也确认 `InpBrainMinRewardRisk`、`avgMFER`、`isBanned` 在删除前就没有在任何执行路径强制生效。例如 `TryAutoLimitFallback` 为 `bestView` 赋值后未再读取。此处的 `InpBrainMinRewardRisk` 仅供诊断采集。

**Tidak ada aturan minimal 8 trade.** Histori tetap dicatat akumulatif global untuk deteksi
kemiripan pola.

没有最低八笔交易的门槛。历史数据持续全局累计，用于查找相似模式。

**Dynamic Lot Sizing — empat kelompok setup grade, bukan winWeight:**

**动态手数由交易机会评级决定。** 下表列出四个非零仓位档位及拒绝档。

| Grade | Multiplier | Syarat ringkas |
|---|---|---|
| S+ / S | 2.00x | QML/SBR/RBS; `+` = kualitas ekstra (Mode 0: `healthyR`; Mode 2: VIRGIN), **bukan** rung lot baru. Rung tertinggi tunggal (§56) |
| A+ / A | 1.50x | A/V/OCL; `+` = kualitas ekstra (Mode 0: `healthyR`/`usableR`; Mode 2: VIRGIN), **bukan** rung lot baru. Turun dari 2.00x per bukti Gen-6 (§56) |
| B+ / B | 1.00x | M3 ada, tetapi King lawan / OTE longgar / partial / kualitas sedang |
| C+ / C | 0.50x | limit tanpa CHoCH |
| D+ / D | 0 (tolak) | tidak ada peta / tidak ada overlap Layer 2 |

| 评级 | 乘数 | 条件摘要 |
|---|---|---|
| S+ / S | 2.00x | QML、SBR 或 RBS。加号表示额外质量（模式 0 为 `healthyR`，模式 2 为 VIRGIN），两者同为最高档（第 56 节） |
| A+ / A | 1.50x | A、V 或 OCL。加号表示额外质量（模式 0 为 `healthyR` 或 `usableR`，模式 2 为 VIRGIN）。根据 Gen-6 证据由 2.00x 降至 1.50x（第 56 节） |
| B+ / B | 1.00x | 已有 M3 确认，但 King SNR 逆向、OTE 较松、部分缓解或质量一般 |
| C+ / C | 0.50x | 无 CHoCH 的限价入场 |
| D+ / D | 0（拒绝） | 无地图或不与第 2 层重叠 |

> **Kontrak final (v4.48.0, §56) — tabel di atas adalah satu-satunya source of truth.**
> `Modules/Defines.mqh::SetupGradeLotMultiplier()` wajib sinkron persis dengan tabel ini
> untuk seluruh 10 nilai `ENUM_SETUP_GRADE` (diverifikasi `Tests/Test_SetupGradeLotMultiplier.mq5`).
> S+/A+ sempat memakai 2.25x di v4.47.4–v4.47.7 — angka itu sudah dikoreksi kembali ke 2.00x
> di sini; riwayat keputusan lama tetap ada di `CHANGELOG.md` 4.47.4 dan 4.47.8.

> **v4.48.0 的最终约定（第 56 节）。** `Modules/Defines.mqh::SetupGradeLotMultiplier()` 的十种 `ENUM_SETUP_GRADE` 取值必须与上表一致，由 `Tests/Test_SetupGradeLotMultiplier.mq5` 验证。v4.47.4 至 v4.47.7 的 S+/A+ 曾为 `2.25x`，本引用段记载后来调回 `2.00x`。历史决定保留在 `CHANGELOG.md` 的 4.47.4 和 4.47.8。此处 A+ 数值与上表的 `1.50x` 不同。

**[Diperbarui audit 2026-09-09]** `GetSizingMultiplier()` sudah dihapus total sejak v4.42
(bukan sekadar mengembalikan 1.0) — lot sizing live sekarang murni dari Grade dan tidak
melewati Brain sama sekali. Grade dihitung di
`ClassifySetupGrade()` / `EvaluateSetupGrade()`, lalu dikalikan ke `effRisk`.
`InpUseDynamicRisk` tidak lagi menjadi sumber tangga. Exploration/collection mode tidak
mengalikan grade (risk koleksi tetap kecil).

**2026-09-09 审计更新。** v4.42 已彻底删除 `GetSizingMultiplier()`。该处描述的实盘手数仅经过评级机制。`ClassifySetupGrade()` 或 `EvaluateSetupGrade()` 计算评级，评级乘数应用到 `effRisk`。`InpUseDynamicRisk` 不再决定评级档位。探索或采集模式不应用评级乘数，维持较小的采集风险。

> **Basisnya `winWeight`, BUKAN `wins` mentah.** `bucket.wins` naik `+1` per varian entry
> (satu setup lengkap dapat menghasilkan `+6` di matrix), sedangkan `winWeight` naik `evidenceWeight`
> (= `1/ENTRY_VARIANT_COUNT` ≈ 0,1667) sehingga satu setup lengkap menang = `+1,0`. Selain itu `wins`
> tidak pernah di-decay dan di jalur fusion `MergeWeighted` dibulatkan `MathRound` (bisa jadi 0),
> sedangkan `winWeight` konsisten di semua jalur. Kalau tangga membaca `wins`, satu setup menang
> langsung melompat ke rung 2,00x.
>
> **Dan `winWeight` yang dibaca tangga sudah di-decay** (§15.1 (f)) — rung harus diraih ulang,
> tidak diwarisi dari bukti yang sudah kedaluwarsa.

> **旧证据分档采用 `winWeight`。** 每个入场变体会给 `bucket.wins` 加 1，矩阵中同一机会最多加 6。`winWeight` 按 `evidenceWeight` 增加，即每个变体约 `1/ENTRY_VARIANT_COUNT ≈ 0.1667`，完整机会的变体全赢时合计加 1。`wins` 无时间衰减，融合时还可能经 `MergeWeighted` 的 `MathRound` 被舍入为 0。`winWeight` 在各路径含义一致。若旧分档读取未经加权的 `wins`，一次机会全赢即可跳到 `2.00x`。
>
> 分档读取的 `winWeight` 已经过衰减，见第 15.1 节 (f)。高档须由有效证据重新达到。

**V13 historis — pengali sesi Asia.** Sejak v4.46 input `InpAsiaSessionSizeMult` dan
`GetSessionSizeMultiplier()` dihapus. Lot live = risk% × grade (± overlay Brain 0,50×).
Sesi tidak mengalikan lot.

**V13 历史记录：亚盘系数。** v4.46 移除 `InpAsiaSessionSizeMult` 和 `GetSessionSizeMultiplier()`。这里记录的实时手数为风险百分比乘评级系数，老版本可另应用 Brain 的 0.50 倍修正。时段本身不调整手数。

Konsekuensi yang sekarang berlaku: bucket Brain yang belum memiliki bukti sizing minimum tetap
neutral di **1,00x**; ia tidak memperoleh haircut global hanya karena belum pernah dilihat. Cek
`[YANSTD BRAIN DENSITY]` dan ringkasan akhir untuk memisahkan bukti nyata dari bucket yang belum
terbaca.

未积累足够仓位证据的 Brain 分组保持 `1.00x`。从未遇到过的模式也维持中性。结合 `[YANSTD BRAIN DENSITY]` 和最终摘要，可区分已有真实证据的分组和仍未达到读取阈值的分组。

### 15.3 Lever tunable & cara revert

#### 中文 · 15.3 可调参数及恢复方法

Semua di bawah ini adalah **parameter**, bukan koreksi wajib. Ubah **satu lever per run** supaya
efeknya terukur.

下列值属于可调参数。每次运行只改一项，便于量化影响。

| Input | Nilai sekarang | Fungsinya | Revert / range |
|---|---|---|---|
| `InpSpreadCapFloorPips` | `3.5` | Lantai cap spread dalam **pip** (XAU 3,5 pip = $0,35). Cap efektif memakai ATR ketika `InpUseATRSpreadGate=true`; bila gate itu mati, `InpUseDynamicSpread=true` memakai ambang rolling monitor; selain itu memakai cap manual. Semua mode dibatasi floor dan `inp_max_spread`. | Per broker: raw-spread ECN ≈ 2,5 · standard ≈ 4–5. Floor harus ≥ spread normal broker |
| `InpMinRunnerInitialLot` | `0.04` | Batas lot minimum agar scale-out 50/25/25 aktif. 0.04 adalah batas **matematis** (leg 25 % → 0,01 di step 0,01) | Menaikkannya mematikan seluruh desain scale-out secara senyap (fallback = full-close di TP1) |
| `InpTP1RR` | `0.9` | Ambil partial 50 % di dalam impuls yang terbukti, sebelum retrace-ke-BE menghapusnya | Naikkan hanya dengan bukti; `InpTP2RR=1.6` default |
| `InpMilestoneTriggerR` / `InpMilestoneLockR` | `1.5` / `0.5` | Milestone relatif terhadap risiko struktural | Set masing-masing `0` untuk fallback pip legacy |
| `InpStructureTrailStartRR` | `1.2` | Disamakan dengan TP1 baru | Revert `1.5` (harus ikut `InpTP1RR`) |
| `InpStructureTrailBufferATR` | `0.75` | Napas volatilitas di bawah/atas pivot M3 supaya hanya **break struktur nyata** yang mengakhiri runner. Trail = `pivot ∓ spread ∓ buffer·ATR(TrailSwingTF,14)` | **Revert = `0`** (persis perilaku lama). Range uji wajar 0,5–1,5 |
| `InpUseDynamicRisk` | `true` (strict/live) | Menghidupkan tangga lot §15.2 | `false` = semua trade risiko flat, tanpa menyentuh kode |
| `InpBrainMinRewardRisk` | `1.00` (strict/live), `0.00` (matrix) | **[Dikoreksi audit 2026-09-09, §9]** Diagnostik-only — divalidasi 0–10 di `OnInit`, dipetakan ke `avgMFER` per-bucket, tapi tidak pernah dibaca untuk mengubah sizing atau kelayakan entry manapun | Aman diabaikan/di-set berapa pun; tidak ada efek pada lot atau entry saat ini |
| `InpMaxAggregateRiskPct` | `3.0` (strict/live) | Cap risiko agregat | `1.0` mematikan dua rung teratas (§12) |
| `InpEntryVariants` | `ALL` | Whitelist varian (`OB_15,OB_45,FVG_50,FIB_618,FIB_705,FIB_790`) | Enam varian aktif |
| `InpBlockSundayOpen` / `InpSundayOpenBlockHours` | `true` / `2` | Blokir entry baru pada gap pembukaan Minggu | `false` untuk reproduksi run lama |
| `InpVariantClusterMinATR` | `0.50` | Jarak minimum antar pending sibling dalam satu cluster | `0` = nonaktif; jangan gunakan fan-out rapat sebagai risiko independen |
| `InpMaxEntryDistanceATR` | `1.50` | Tolak limit yang lebih jauh dari harga sekarang daripada batas ATR(M5) | `0` = nonaktif; batas ini mengurangi pending expiry/churn |
| `InpRequireM3Sweep` | `true` | Sweep + CHoCH wajib untuk trigger M3 ber-konteks | `false` = CHoCH-only; direct-zone tetap diatur oleh `InpScanAllPOIsWhenNoTrigger` |
| `InpKingSNR_PrimaryTF` / `InpKingSNR_SecondaryTF` | `PERIOD_H4` / `PERIOD_H1` | Filter bias HTF; primary menang jika keduanya aktif | M30/H1 adalah default pre-4.34; dua TF wajib berbeda |
| `InpRequireM5ContainedInM15` | `true` | M5 harus subset M15 (`⊆`) | `false` = overlap + toleransi ATR (perilaku pre-4.34) |
| `InpMinFVG_ATR_Mult` | `0.30` | Lebar minimum FVG = ATR(TF,14)×ini | Satu-satunya input minimum gap FVG di seluruh layer |
| `InpMaxFVGBarAge` | `36` | Usia maksimum FVG (bar di TF-nya) | Naikkan untuk menjaga FVG lama |
| `InpFVGImpulseBodyRatio` | `0.70` | Body/range candle-2 FVG | `0.60` = perilaku impulse M5 lama |
| `InpRequireFVGStructureOverlap` | `true` | FVG entry wajib potong swing / SBR-RBS / HTF / psych | `false` = mekanis saja |
| `InpMaxEquityDDPct` | `20.0` | Peak-equity circuit breaker untuk entry baru; `0` = disabled | Existing positions tetap dikelola |
| `InpNewsTesterSimulate` | `true` | Synthetic NFP/CPI/FOMC calendar in tester | `false` hanya untuk reproduksi run lama |
| `InpLogLevel` | `INFO` | Controls ERROR/WARN/INFO/DEBUG log volume. Sejak audit 2026-09-07 gate ini **juga diberlakukan** pada `LogTradeError`/`LogSystemError`/`LogSystemWarning` (sebelumnya ketiganya bypass gate → penyebab utama file log 50GB saat retry `SafeModifySL` di-throttle broker). `DEBUG` only for focused diagnosis | — |
| `InpOOSStart` | `0` | UTC/server timestamp separating IS and OOS attribution in the final report | `0` disables the split |
| `InpMilestoneTriggerR` / `InpMilestoneLockR` | `1.50` / `0.50` | Milestone lock berbasis initial R | Set `TriggerR=0` atau `LockR=0` untuk fallback pip legacy |
| `AI_MIN_DECISION_SAMPLE` | `1` | Ambang baca bucket, dalam unit bukti **penuh** (§15.1 (b)) | Menaikkan ke 8 mengembalikan aturan min-8 trade yang sudah dihapus dari spec |
| `InpPOIScanBars` | `1200` | Kedalaman maksimum scan POI M5. Saat `InpZoneMaxBars>0`, EA memuat konteks tambahan untuk struktur/RVOL tetapi hanya mengevaluasi kandidat yang basis OB-nya masih berada dalam umur zona. Default 96 tidak lagi mengevaluasi kandidat yang pasti ditolak oleh age gate. | Set `ZoneMaxBars=0` untuk mengizinkan kedalaman penuh; turunkan `InpPOIScanBars` bila memang tidak memerlukan sejarah panjang. |
| Lot minimum broker | `0.01` | `CalcLotSize()` menaikkan hasil valid ke minimum legal (`LOT_CLAMP`) atau fallback metadata (`LOT_FALLBACK`) | Bukan penolak entry |
| `InpAllowSingleExitFallback` | `true` | **(baru)** Lot yang tidak bisa split 50/25/25 tetap ditradingkan dengan single exit | `false` = reject di pintu masuk seperti H4 semula |
| `InpScanAllPOIsWhenNoTrigger` | `true` | **(baru)** Tanpa CHoCH M3, tetap pindai semua POI untuk limit | `false` = perilaku lama (limit butuh konfirmasi market-execution) |
| `InpMinSLPips` / `InpMaxSLPips` | `0.0` / `0.0` | `0` = pagar pip mati; SL mengikuti struktur + ATR | Isi >0 hanya untuk lantai/atap pip cadangan. `Init` tidak boleh mengubah 0 menjadi 30/60. |
| `InpMinRunnerInitialLot` | `0.04` | Volume awal minimum agar split 50/25/25 menghasilkan tiga volume legal pada broker dengan langkah 0.01 lot | Posisi yang lebih kecil memakai `InpAllowSingleExitFallback=true` dan keluar sebagai satu volume |
| `InpMultiPosMinDistPips` | `40.0` | **(diubah)** Jarak minimum antar sinyal independen | 120 (= $12 di XAUUSD) membatasi EA ke ~1 posisi per sesi saat multi-layer OFF |
| `InpAsiaSessionSizeMult` | dihapus v4.46 | Sesi tidak mengubah lot | Input dan setter SessionManager dihapus |
| `InpBrainEventJournal` | `true` | Tulis raw-event journal biner per TAKE/SKIP resolve. Sejak audit 2026-09-07 **di-suppress otomatis di tester non-visual** (tidak ada operator yang replay; in-memory learning tetap). Live/forward/visual-tester tetap menulis. | `false` = mati total |
| `InpBrainJournalSegmentMB` | `64` | Ukuran maksimum satu segmen journal sebelum rotasi. Sejak audit 2026-09-07 jumlah segmen dibatasi `AI_JOURNAL_MAX_SEGMENTS=12`; segmen tertua dihapus saat rotasi (sebelumnya tumbuh tanpa batas → kontributor 50GB). | 1–2048, divalidasi di `OnInit` |

| 参数 | 本节记录值 | 功能 | 恢复方式或范围 |
|---|---|---|---|
| `InpSpreadCapFloorPips` | `3.5` | 点差上限的下限，以 pip 表示。黄金 3.5 pip 等于 0.35 美元。启用 ATR 点差门槛时按 ATR 计算，未启用但开启动态点差时用滚动阈值，其余情况用手动上限。三种方式都受该下限和 `inp_max_spread` 限制。 | 原始点差 ECN 约 2.5，标准账户约 4–5，下限应覆盖券商正常点差。 |
| `InpMinRunnerInitialLot` | `0.04` | 启用 50/25/25 分批退出的最低初始手数。步长为 0.01 时，0.04 手的 25% 恰为合法的 0.01 手。 | 提高此值可使分批不生效，回退为 TP1 全部平仓。 |
| `InpTP1RR` | `0.9` | 在已验证的推动行情中先平 50%，避免回撤到保本时丢掉该部分收益。 | 有证据支持才提高；`InpTP2RR` 默认 1.6。 |
| `InpMilestoneTriggerR` / `InpMilestoneLockR` | `1.5` / `0.5` | 按结构性初始风险定义锁盈里程碑。 | 各自设为 0 时回退到旧 pip 计算。 |
| `InpStructureTrailStartRR` | `1.2` | 与新版 TP1 对齐。 | 恢复到 1.5 时应随 `InpTP1RR` 调整。 |
| `InpStructureTrailBufferATR` | `0.75` | 在 M3 枢轴上下留出波动空间，让剩余仓位在发生真实结构破坏时退出。追踪价为 `pivot ∓ spread ∓ buffer·ATR(TrailSwingTF,14)`。 | 0 精确恢复旧行为，合理测试范围为 0.5–1.5。 |
| `InpUseDynamicRisk` | `true`（严格／实盘） | 启用第 15.2 节所述仓位分档。 | 设为 false 时使用固定风险，无需修改代码。 |
| `InpBrainMinRewardRisk` | `1.00`（严格／实盘）, `0.00`（矩阵） | 2026-09-09 审计纠正：仅用于诊断。`OnInit` 校验范围 0–10，映射到分组 `avgMFER`，不会改变仓位或入场资格。 | 在允许范围内调整不影响手数或入场。 |
| `InpMaxAggregateRiskPct` | `3.0`（严格／实盘） | 总风险上限。 | 1.0 会使最高两档无法通过（第 12 节）。 |
| `InpEntryVariants` | `ALL` | 入场白名单为 OB_15、OB_45、FVG_50、FIB_618、FIB_705、FIB_790。 | 共六种活跃变体。 |
| `InpBlockSundayOpen` / `InpSundayOpenBlockHours` | `true` / `2` | 周日开盘跳空窗口内禁开新仓。 | 设为 false 可重现旧测试。 |
| `InpVariantClusterMinATR` | `0.50` | 同簇挂单之间的最小距离。 | 0 关闭。密集拆出的挂单应视为相关敞口。 |
| `InpMaxEntryDistanceATR` | `1.50` | 拒绝离现价超过 M5 ATR 上限的限价单。 | 0 关闭。该限制减少挂单过期和频繁更换。 |
| `InpRequireM3Sweep` | `true` | M3 上下文触发要求扫荡和 CHoCH。 | false 时仅需 CHoCH。直接区域路径仍由 `InpScanAllPOIsWhenNoTrigger` 控制。 |
| `InpKingSNR_PrimaryTF` / `InpKingSNR_SecondaryTF` | `PERIOD_H4` / `PERIOD_H1` | 过滤高周期方向，两者都有效时主周期优先。 | v4.34 之前默认 M30/H1。两周期必须不同。 |
| `InpRequireM5ContainedInM15` | `true` | M5 区域须包含在 M15 内。 | false 回退到旧版的重叠加 ATR 容差。 |
| `InpMinFVG_ATR_Mult` | `0.30` | FVG 最小宽度为 ATR(TF,14) 乘该值。 | 所有层共用同一个最小缺口参数。 |
| `InpMaxFVGBarAge` | `36` | FVG 最长存续时间，以所在周期的 K 线根数计。 | 提高数值可保留更早的 FVG。 |
| `InpFVGImpulseBodyRatio` | `0.70` | FVG 第二根 K 线的实体与振幅之比。 | 0.60 为旧 M5 推动力条件。 |
| `InpRequireFVGStructureOverlap` | `true` | 入场 FVG 必须与摆动结构、SBR/RBS、高周期结构或心理价位有交集。 | false 时只做机械检查。 |
| `InpMaxEquityDDPct` | `20.0` | 达到峰值净值回撤阈值时禁止新入场，0 禁用。 | 现有仓位仍照常管理。 |
| `InpNewsTesterSimulate` | `true` | 测试器使用合成 NFP、CPI 和 FOMC 日历。 | 仅重现旧测试时使用 false。 |
| `InpLogLevel` | `INFO` | 控制 ERROR、WARN、INFO、DEBUG 日志。2026-09-07 起也限制三种交易及系统日志函数，旧版绕过级别控制，券商限制 `SafeModifySL` 重试时造成约 50 GB 日志。 | DEBUG 只用于定向诊断。 |
| `InpOOSStart` | `0` | 最终报告中区分样本内和样本外归因的 UTC／服务器时间戳。 | 0 关闭分割。 |
| `InpMilestoneTriggerR` / `InpMilestoneLockR` | `1.50` / `0.50` | 从初始 R 计算锁盈里程碑。 | 将 TriggerR 或 LockR 设为 0，分别回退到旧 pip 计算。 |
| `AI_MIN_DECISION_SAMPLE` | `1` | 按完整证据单位计算的分组读取阈值，见第 15.1 节 (b)。 | 提高到 8 会恢复已经删除的至少八笔交易条件。 |
| `InpPOIScanBars` | `1200` | M5 POI 最大扫描深度。开启 `InpZoneMaxBars` 时可加载额外结构和 RVOL 上下文，但只评估基础 OB 未超龄的候选。默认 96 根，跳过必超龄的候选。 | 将 ZoneMaxBars 设为 0 可允许完整深度，无需长历史时可降低扫描深度。 |
| 券商最小手数 | `0.01` | `CalcLotSize()` 将有效结果提高至券商最小量（LOT_CLAMP），或在元数据缺失时回退（LOT_FALLBACK）。 | 这项处理本身不拒绝入场。 |
| `InpAllowSingleExitFallback` | `true` | 无法按 50/25/25 拆分时仍允许单次退出。 | false 恢复原 H4 的入场拒绝行为。 |
| `InpScanAllPOIsWhenNoTrigger` | `true` | 没有 M3 CHoCH 时仍扫描全部 POI 以挂限价单。 | false 恢复限价单也需要市价执行确认的旧行为。 |
| `InpMinSLPips` / `InpMaxSLPips` | `0.0` / `0.0` | 0 关闭 pip 边界，止损按结构和 ATR 计算。 | 正值只作为备用 pip 下限或上限，Init 不得将 0 改为 30/60。 |
| `InpMinRunnerInitialLot` | `0.04` | 券商手数步长为 0.01 时，足以拆成 50/25/25 三个合法手数的最低初始量。 | 更小仓位通过 `InpAllowSingleExitFallback=true` 一次退出。 |
| `InpMultiPosMinDistPips` | `40.0` | 独立信号之间的最小距离。 | 120 pip 在 XAUUSD 相当于 12 美元。关闭多层入场时，此值约限制为每时段一个仓位。 |
| `InpAsiaSessionSizeMult` | v4.46 已删除 | 时段不调整手数。 | 输入及 SessionManager 的设置方法已移除。 |
| `InpBrainEventJournal` | `true` | 每次 TAKE/SKIP 结算写入二进制原始事件日志。2026-09-07 起非可视回测自动停写，仍在内存学习。实盘、前向及可视回测继续写。 | false 完全关闭。 |
| `InpBrainJournalSegmentMB` | `64` | 日志分段轮换前的最大大小。2026-09-07 起由 `AI_JOURNAL_MAX_SEGMENTS=12` 限制段数，轮换时删最旧段，避免无限增长。 | 范围 1–2048，由 `OnInit` 验证。 |

Jarak SL alami berasal dari **struktur + buffer eksekusi**. Jika hasilnya 10–70 pip, jarak tersebut dipakai apa adanya. Jika lebih dari 70 pip, setup tetap entry dan SL akhir menjadi 70 pip. Telemetry tetap merekam jarak alami sebelum cap.

自然止损距离由结构加执行缓冲确定。结果处于 10–70 pip 时采用原值，超过 70 pip 仍可入场，但最终止损距离截到 70 pip。遥测仍保存截断前的自然距离。

### 15.4 Backlog terbuka

#### 中文 · 15.4 待办与审计记录

| Item | Isi | Kenapa belum |
|---|---|---|
| **R4b — SELESAI V11** | Strict tester read-only sekarang memakai resolver fusion yang sama dengan live. Historical strict menggabungkan RT+OHLC masing-masing satu kali; forward/demo/live menggabungkan LIVE+RT+OHLC. Matrix learning tetap source-isolated. | Diverifikasi melalui cabang `m_useFallback` dan `sourceIsLive` di `SmartBrain.mqh` |
| Beban rebuild Brain | `RebuildHierarchyFor()` menyapu seluruh 3.456 bucket per trade yang dipelajari. Shadow processor sudah dihapus total di audit 2026-09-09 (sebelumnya sudah tidak dipanggil karena Brain tidak memveto entry dan tidak ada sinyal SKIP untuk diregistrasikan). | Rebuild incremental hanya diperlukan bila profiling masih menunjukkan bottleneck |
| **Dua formula skor — SELESAI V13** | `YANSTD.mq5` dan `SignalEngine.mqh` dulu punya formula skor kandidat berbeda: `SignalEngine.mqh` masih memanggil `IsSetupApproved()` (veto dead-code) dan mem-blend confidence ke `finalScore`, `YANSTD.mq5` sudah tidak. Sekarang keduanya identik: tidak ada veto, `finalScore = smcScore` murni, sizing lewat `GetSizingMultiplier()` yang sama. | Diverifikasi lewat kedua blok BUY/SELL di `SignalEngine.mqh` dan blok sizing bersama di `YANSTD.mq5` |
| News di tester | **SELESAI M4** — `InpNewsTesterSimulate=true` membangun kalender sintetis NFP/CPI/FOMC; NFP/CPI near-exact, FOMC approximate | Set false hanya untuk reproduksi run legacy |
| Phase-2 M5 rescan | **SELESAI audit:** dengan age limit aktif, konteks scan dibatasi, lalu kandidat dengan basis OB di luar `InpZoneMaxBars` tidak dievaluasi. POI tidak dihapus hanya karena retrace; invalidasi struktur memerlukan `InpPOIInvalidationCloses` close M3 berturut-turut di luar sisi jauh + `InpPOIInvalidationBufferPips`. Wick saja tidak membatalkan zona. Pending order terkait direkonsiliasi saat invalidasi M3. | Tidak ada perubahan definisi retest parsial. |
| Exit ladder unit | `TP1ProfitLock=25`, `Milestone 120/60`, `EarlyBEP=50` masih pip sementara TP pakai R | Perubahan semantik input user-facing; perlu keputusan produk (input mode "pip vs R") |
| **R2c** | Jadikan swing-trail M5 sebagai manajer runner sejak **TP1** (bukan TP2) dan matikan override trail M3 | Butuh field `tp1Time` + ubah 2 modul. Simpan sebagai varian kalau buffer §15.3 belum cukup |
| **Pilihan B** | Filter regime ADX/volatilitas untuk melewati tahun regime ekstrem | Ekspektansi terbesar **tapi risiko overfit tertinggi** — jangan dikerjakan sebelum lever lain habis |
| Guard tambahan | Max consecutive losses / weekly drawdown | Ide, belum diprioritaskan |
| **Kosmetik — SELESAI (line ending) 2026-09-05** | Line ending campuran CRLF/LF (`SmartBrain.mqh`, `SignalEngine.mqh`, `YANSTD.mq5`, `ZigZagEngine.mqh`) dinormalisasi ke LF di seluruh source. Tidak ada perubahan fungsional. | Cukup diff-noise fix, tidak butuh keputusan produk |
| Kosmetik (masih terbuka) | ZigZag `dev` no-op di gold; session-classifier inline di `UpdateStatsFromHistory` belum ikut US DST (statistik tampilan saja) | Input spread dinamis sudah dihubungkan ke pemilihan cap efektif pada audit ini. |
| Proyek terpisah | Sparse bucket storage · model slippage limit-fill di tester · harness walk-forward | Bukan fix, butuh perencanaan sendiri |
| **Leak file 50GB & handle leak — SELESAI audit 2026-09-07** | (a) `LogTradeError`/`LogSystemError`/`LogSystemWarning` kini di-gate `g_logLevel` (sebelumnya bypass → penyebab utama file log 50GB saat retry `SafeModifySL` di-throttle broker); (b) log retry `SafeModifySL`/`ClosePosition`/`PartialClose` di-throttle per (ticket,retcode) per 60s; (c) journal raw-event + snapshot periodik di-suppress di tester non-visual, segmen dibatasi `AI_JOURNAL_MAX_SEGMENTS=12`; (d) handle ATR static `GetCachedATR` di-release di `OnDeinit` lewat `ReleaseCachedATRHandles()`; (e) `m_tracks` di-shrink di `Init`. Detail lengkap §19. Tidak ada perubahan logika trading. | Murni resource/telemetri hygiene; verifikasi compile + run backtest untuk konfirmasi volume file turun dari puluhan GB ke beberapa MB |
| **Win Rate reset tidak persisten — SELESAI audit 2026-09-07** | Tombol `BTN_CLEAR_WR` menulis `lastDayReset`/`lastSessionReset` yang tidak pernah dibaca; `UpdateStatsFromHistory()` menghitung ulang total all-time tanpa baseline, jadi statistik "kembali" begitu ada deal/hari/sesi/posisi baru. Diganti satu field `resetEpoch` yang benar-benar dikonsumsi (filter di akumulasi daily + finalisasi posisi selesai), plus handler tombol memaksa rebuild segera lewat `g_statsHistoryDirty=true`. Detail §20.1. | — |
| **`GetPosition()` O(n²) & dead-code `ControlPanel.mqh` — SELESAI audit 2026-09-07** | `GetPosition(index,...)` di-cache per-ticket (rebuild hanya saat `PositionsTotal()` berubah) alih-alih re-scan `PositionsTotal()` akun-wide tiap panggilan; `GUI_DrawControlPanel`/`_CP_Btn`/`_CP_Rect` (dead code, tidak pernah dipanggil) dihapus dari `ControlPanel.mqh`. Nomor versi (`4.31`/`4.12`/`"4.0-HYBRID"`) disatukan ke `4.32`. `PointsToPips`/`SafeObjName`/`FormatMoneyWithPips`/`YANSTD_MAGIC` (tidak terpakai) dihapus. Detail §20.2–§20.5. | — |
| **`CMTFTrendMeter` dead code + `SMTFResult()` bare default — SELESAI audit 2026-09-08** | `SMTFResult()` dipanggil sebagai struct temporer default (bukan hasil live) di 3 titik, termasuk sebagai dimensi bucket key `g_brain.GetBucketIndex()` — BUY selalu `bullPct=0.0`, SELL selalu `100.0`, jadi setiap setup jatuh ke sudut tetap yang sama di sumbu MTF-confluence, dan Trend Card dashboard selalu kosong/netral. `CMTFTrendMeter` (`Modules/MTFTrendMeter.mqh`) sudah lengkap tapi tidak pernah diinstansiasi. Diperbaiki: instance global `g_mtf`, `g_mtf.Init()` + `g_mtf.Calculate()` sekali di `OnInit()`, `g_mtf.Calculate()` di-refresh tiap bar M3 baru (cadence tercepat dari 6 TF yang dikonsumsi) di `OnTick()`, ketiga situs `SMTFResult()` diganti `g_mtf.GetResult()`. Detail §21.1. | — |
| **`effectiveRefinementTF` dihitung ulang identik di 4 titik — SELESAI audit 2026-09-08** | Ekspresi ternary `InpUseM5Refinement ? inp_mtf_period : inp_htf_period` diduplikasi di `OnInit()`, `OnTick()`, dan dua helper — nilainya konstan sepanjang run. Di-cache satu kali ke global `g_effectiveRefinementTF` di awal `OnInit()`, keempat situs pemakaian diarahkan ke global itu. Murni dedup, tidak ada perubahan perilaku. Detail §21.2. | — |
| **Log spam RISK GUARD + FIFO POI O(n) — SELESAI audit 2026-09-08 (v4.33)** | `LogThrottled()` generik per-tag; FIFO POI jadi circular buffer O(1); compact expire satu pass O(n); cache SymbolInfo/ATR di loop kandidat; dead `OnTimer` lastMTF dihapus; properti visual statis hanya di-set saat create. Detail §22. | — |
| Scan MSNR incremental penuh | `Scan()`/`ScanQML()`/`ScanKingSNRTF()` masih rebuild lookback penuh tiap bar HTF baru. Sudah ada skip same-bar. Incremental (proses hanya bar baru + revalidasi window aktif) adalah perubahan arsitektural. | Kerjakan hanya jika profiling backtest multi-tahun menunjukkan ini bottleneck nyata |
| **Sweep M3 opsional vs spek joint-gate — SELESAI v4.34** | Spek Tahap 4: sweep **dan** CHoCH wajib. Kode hanya memakai CHoCH sebagai veto, sweep sebagai booster. Ditambah `InpRequireM3Sweep=true` yang men-AND-kan `m3SweepConfirmed` ke `isBullReversal`/`isBearReversal`, reject `REJECT_SWEEP_NOT_CONFIRMED`. Detail §23.1. | Revert: `InpRequireM3Sweep=false` |
| **Default King SNR M30/H1 vs spek H4/H1 — SELESAI v4.34** | Default input + komentar stale dikembalikan ke H4 primary / H1 fallback. Logic scan tidak diubah. Detail §23.2. | Set M30/H1 untuk reproduksi run pre-4.34 |
| **M5 vs M15 overlap vs ⊆ — SELESAI v4.34** | `EvaluatePrimaryGate` default containment ketat (`InpRequireM5ContainedInM15=true`). Overlap+ATR tetap tersedia. Detail §23.3. | `false` untuk reproduksi overlap |
| **Definisi OB M3 + containment M3⊆M5 — diperbarui v4.47.9** | OB M3 dapat valid tanpa FVG selama syarat refinement/trigger M3 terpenuhi. FVG valid menambah profil/confluence `OB_FVG`, bukan gerbang wajib untuk `OB_45`. Refined M3 harus di dalam parent M5. Detail §24 dan §48. | Tidak ada input revert; ini kontrak aktif |

| 项目 | 内容 | 状态或约束 |
|---|---|---|
| R4b（V11 已完成） | 严格测试器只读模式与实盘共用融合解析。历史严格模式各融合 RT、OHLC 一次，前向、模拟与实盘融合 LIVE、RT、OHLC。矩阵学习仍隔离数据源。 | 从 SmartBrain.mqh 的 m_useFallback 和 sourceIsLive 分支验证。 |
| Brain 重建负担 | RebuildHierarchyFor 每学习一笔交易遍历 3,456 个分组。2026-09-09 已移除影子处理器，此前也未被调用，因为 Brain 不否决入场且无 SKIP 信号可注册。 | 仅在性能分析仍查明瓶颈时做增量重建。 |
| 两套评分公式（V13 已完成） | SignalEngine.mqh 曾保留无效的 IsSetupApproved 否决及置信度融合，主程序已移除。两路随后统一为无否决、finalScore = smcScore，原条目记载当时共用 GetSizingMultiplier。 | 通过 SignalEngine.mqh 的 BUY/SELL 和 YANSTD.mq5 的共用仓位段验证。 |
| 测试器新闻（M4 已完成） | 开启 InpNewsTesterSimulate 后生成 NFP、CPI 和 FOMC 合成日历。NFP/CPI 接近真实日期，FOMC 为近似。 | 仅重现旧版时关闭。 |
| 第二阶段 M5 重扫（已完成） | 启用年龄限制后保留所需扫描上下文，跳过 OB 基础已超 InpZoneMaxBars 的候选。回踩不会直接删除 POI，结构失效须有连续 InpPOIInvalidationCloses 根 M3 在远侧加 InpPOIInvalidationBufferPips 之外收盘。影线不触发失效，M3 失效时同步相关挂单。 | 部分回踩定义无变化。 |
| 退出档位单位 | TP1ProfitLock=25、Milestone 120/60 和 EarlyBEP=50 仍用 pip，TP 使用 R。 | 更改用户输入语义须先决定使用 pip 还是 R。 |
| R2c | 从 TP1 起用 M5 摆动追踪管理剩余仓位，关闭 M3 追踪覆盖。 | 需增加 tp1Time 并改两个模块，第 15.3 节缓冲不足时再考虑该变体。 |
| 方案 B | 用 ADX 或波动率过滤极端市场状态。 | 潜在收益最大，过拟合风险也最高，先验证其他参数。 |
| 附加保护 | 连续亏损上限、周回撤。 | 尚未排入优先计划。 |
| 格式（2026-09-05 已完成） | SmartBrain.mqh、SignalEngine.mqh、YANSTD.mq5、ZigZagEngine.mqh 等源码统一为 LF。 | 仅减少 diff 噪声，无行为变化。 |
| 格式及小问题（开放） | ZigZag 的 dev 在黄金上无作用。UpdateStatsFromHistory 内联时段识别未随美国夏令时调整，仅影响显示统计。 | 审计已将动态点差参数接入有效上限选择。 |
| 独立项目 | 稀疏分组存储、测试器限价成交滑点模型、滚动前推测试框架。 | 需要独立规划。 |
| 50 GB 日志及句柄泄漏（2026-09-07 已完成） | 三类日志受 g_logLevel 控制。SafeModifySL、ClosePosition、PartialClose 按 ticket 和 retcode 每 60 秒节流。非可视测试停写原始事件、快照，分段上限 12。OnDeinit 释放 GetCachedATR 的静态 ATR 句柄，Init 缩减 m_tracks。见第 19 节。 | 仅涉及资源和日志。通过编译及回测确认日志从数十 GB 降至数 MB。 |
| 胜率重置不持久（2026-09-07 已完成） | BTN_CLEAR_WR 曾写入无人读取的日／时段重置字段，全历史重算会使统计在新成交、日期、时段或仓位出现后恢复。改用 resetEpoch 过滤日度累计和结算持仓，按钮通过 g_statsHistoryDirty=true 立即重建。见第 20.1 节。 | — |
| GetPosition O(n²) 及 ControlPanel.mqh 死代码（2026-09-07 已完成） | 按 ticket 缓存持仓，仅在 PositionsTotal() 变化时重建，避免每次扫描整个账户。删除 GUI_DrawControlPanel、_CP_Btn、_CP_Rect 及未使用的格式函数与常量，版本标识统一到 4.32。见第 20.2–20.5 节。 | — |
| 多周期趋势表无实例及默认结果（2026-09-08 已完成） | 三处直接用 SMTFResult()，包括 Brain 分组键，BUY 的 bullPct 恒为 0、SELL 恒为 100，趋势卡始终空白或中性。增加全局 g_mtf，初始化时计算一次，随后每根新 M3 更新，三处改用 g_mtf.GetResult()。见第 21.1 节。 | — |
| 细化周期重复计算（2026-09-08 已完成） | 原有三元表达式在 OnInit、OnTick 和两个辅助函数重复。现初始化时缓存到 g_effectiveRefinementTF，四处统一读取。见第 21.2 节。 | 仅去重，无行为变化。 |
| RISK GUARD 刷屏及 POI FIFO O(n)（2026-09-08，v4.33 已完成） | 按标签节流，POI 改用 O(1) 环形缓冲，过期项单次 O(n) 压缩。候选循环缓存 SymbolInfo/ATR，删除无效的 OnTimer lastMTF，静态图形属性仅在创建时设置。见第 22 节。 | — |
| MSNR 完整增量扫描 | Scan、ScanQML、ScanKingSNRTF 每根 HTF 新棒仍全窗口重建，同棒已跳过。只扫新棒再校验活动窗口需要修改架构。 | 仅在多年回测分析确认瓶颈时实施。 |
| M3 扫荡与联合门槛（v4.34 已完成） | 阶段 4 规范要求扫荡与 CHoCH 联合确认。旧版仅以 CHoCH 否决，扫荡只加分。InpRequireM3Sweep=true 后将 m3SweepConfirmed 与反转条件合取，不通过记录 REJECT_SWEEP_NOT_CONFIRMED。见第 23.1 节。 | 设为 false 可恢复。 |
| King SNR 默认周期（v4.34 已完成） | 把 M30/H1 恢复到规格规定的 H4 主周期、H1 回退，修订过时注释，扫描逻辑不变。见第 23.2 节。 | 用 M30/H1 重现更早运行。 |
| M5 与 M15 区域包含（v4.34 已完成） | EvaluatePrimaryGate 默认严格包含，InpRequireM5ContainedInM15=true，仍支持重叠加 ATR。见第 23.3 节。 | false 复现重叠策略。 |
| M3 OB 与父 M5 包含关系（v4.47.9 更新） | 满足 M3 细化和触发时，无 FVG 的 M3 OB 也可有效。有效 FVG 提供 OB_FVG 特征与共振，OB_45 无需强制配 FVG。细化区须位于 M5 父区中。见第 24、48 节。 | 无恢复开关，这是当时有效的约定。 |

Yang **sengaja tidak** dikerjakan (keputusan, bukan kelalaian): invalidasi zona MSNR berbasis
**close** (wick ≠ invalidasi) — mengubahnya ke intrabar menaikkan false-invalidation; RVOL tetap
`OR` karena leg OB tetap wajib body ≥ 0,60 di baris berikutnya; footprint memori SmartBrain
fixed-size (bukan leak); clamp senyap `RoundLotToStep` **ke arah `VOLUME_MAX`** (§7 — arah
`minLot` memakai lantai keras 0,01; lihat §32).

明确保留的设计包括按收盘价判定 MSNR 区域失效，避免盘中影线触发过多误判。RVOL 继续使用 OR，因为下一行仍要求 OB 实体比例至少为 0.60。SmartBrain 使用固定大小内存。`RoundLotToStep` 仍静默钳制到 `VOLUME_MAX`，见第 7 节；最小手数沿用 0.01 硬下限，见第 32 节。

### 15.5 Jebakan saat menafsirkan hasil backtest

#### 中文 · 15.5 解读回测结果时容易踩的坑

Baca ini **sebelum** menyimpulkan sesuatu dari run tester.

在根据测试器结果下结论前，先核对以下各项。

1. **Strict mode membekukan Brain.** `strictHistoricalValidation = MQL_TESTER && !MQL_FORWARD &&
   InpTesterExecutionMode == TESTER_LIVE_STRICT`, dan `effectiveBrainLearning = InpAILearning &&
   (!strictHistoricalValidation || InpStrictValidationLearning)`. Keempat preset mengirim
   `InpStrictValidationLearning=false` ⇒ di strict, brain **read-only**
   (log `[YANSTD TEST SAFETY] SmartBrain learning is READ-ONLY during strict validation`).
   Artinya brain fresh **tidak akan pernah** menumpuk `winWeight` di strict, jadi multiplier tetap
   netral 1,0x dan `[YANSTD LOT LADDER]` tidak pernah muncul. **Urutan yang benar:** jalankan
   MATRIX (learning ON) untuk melatih → simpan brain → jalankan STRICT memakai brain itu.
   EA sekarang mencetak `[YANSTD TEST VALIDITY]` kalau kombinasi ini terdeteksi (§12).
2. **Brain FRESH vs TERLATIH.** Leakage guard hanya memicu bila `TimeCurrent() <= learnedMax`,
   jadi pada OOS murni brain lama **tetap dimuat lengkap dengan `isBanned`-nya**. Untuk run
   "bersih", hapus dulu file di `Common\Files\YANSTD\SmartBrain\REALTICK\`. Untuk menguji nilai
   overlay-nya, biarkan file-nya.
3. **Win-rate di layar tester menyesatkan.** Tiap partial TP1/TP2 dihitung sebagai satu "profit
   deal", jadi layar bisa menunjukkan ~56 % padahal WR **per posisi** ~41 %. Pakai angka
   per-posisi dari log `Learned closed position`.
4. **Counter funnel bernilai 0 bisa berarti "tidak pernah tercapai"** — lihat catatan di §8.
5. **Decay 0,5^(umur/90)** membuat bukti latih yang berjarak > 1 tahun dari periode uji praktis
   tidak berpengaruh. Jangan simpulkan "brain tidak bekerja" tanpa mengecek umur buktinya.
6. **Sebaran bukti.** ~1.000 trade dibagi 3.456 bucket = ~0,29 sampel/bucket, jadi mayoritas
   keputusan datang dari level hierarki kasar (CORE/MITIGATION/PROFILE), bukan EXACT. Hanya
   state EXACT tetap tipis. Jangan menebak angkanya — baca
   `[YANSTD BRAIN DENSITY]` di awal dan akhir run (§12).
7. **Reason string sizing yang menandai desain bekerja (bukan error):** bucket dengan bukti
   kurang dari `AI_MIN_SIZING_EVIDENCE` tetap 1,0x. **[Dikoreksi audit 2026-09-09, lihat §9 &
   §31]:** klaim sebelumnya bahwa "`reward potential … < required …R` menurunkan sizing pola
   yang sudah memiliki bukti cukup" **tidak akurat** — tidak ada reason string semacam itu di
   kode saat ini (dicek lewat grep, nihil), dan `InpBrainMinRewardRisk`/`avgMFER`/`isBanned`
   terkonfirmasi diagnostik-only: `bestView` di `YANSTD.mq5` diisi lalu tidak pernah dibaca
   untuk sizing. Kalau melihat lot berkurang di log, penyebabnya adalah `SetupGradeLotMultiplier()`
   (grade) atau overlay Brain 0,50×, bukan reward-potential dan bukan pengali sesi (sudah dihapus).
8. **Jangan tafsirkan run 0-trade sebagai "filter kelewat ketat"** sebelum memastikan gerbang
   terminal dan reject counter. Brain 4.39 tidak dapat mengurangi jumlah entry.
9. **`sizing-capable = 0` berarti Brain masih netral di run itu.** Tidak ada bucket yang lolos
   `AI_MIN_SIZING_EVIDENCE`, sehingga hasil mengukur SMC+MSNR dengan sizing dasar.
10. **Hasil sebelum dan sesudah batch fix HIGH tidak sebanding.** Empat fix mengubah perilaku
    Brain (semantik sampel jadi unit penuh, `winWeight` untuk tangga lot kini ikut decay, veto
    Q-SKIP sekarang wajib punya bukti nyata, shadow tidak lagi mereset jam decay — subsistem
    shadow itu sendiri sudah dihapus total di audit 2026-09-09, lihat §15.1(e) & §31). Fix lainnya
    murni kecepatan/kebersihan dan tidak mengubah keputusan. Jadi kalau angka berubah setelah
    batch ini, itu **memang harusnya berubah** — bukan regresi.

1. **严格模式冻结 Brain。** 当 `MQL_TESTER && !MQL_FORWARD && InpTesterExecutionMode == TESTER_LIVE_STRICT` 成立时进入历史严格验证。学习需要 `InpAILearning`，且须非历史严格验证或显式启用 `InpStrictValidationLearning`。四份预设均将后者关闭，日志标记只读。新 Brain 因此无法在严格测试积累 `winWeight`，保持 1.0 倍且无 `[YANSTD LOT LADDER]`。要测训练效果，先用 MATRIX 学习并保存，再用 STRICT 验证。EA 会打印 `[YANSTD TEST VALIDITY]`（第 12 节）。
2. **区分新 Brain 和已训练 Brain。** 只有 `TimeCurrent() <= learnedMax` 才触发防泄漏限制。纯样本外期间，旧 Brain 连同 `isBanned` 仍会加载。原文的干净测试做法是先清空 `Common\Files\YANSTD\SmartBrain\REALTICK\`，测试风险叠加时保留数据。
3. **注意胜率口径。** TP1、TP2 部分平仓各可能计为盈利成交，因此测试器可显示约 56%，而按仓位约为 41%。按仓位分析应读取 `Learned closed position` 日志。
4. **拒绝原因计数为零也可能意味着从未到达该关卡。** 见第 8 节。
5. **检查证据时间衰减。** 按 `0.5^(年龄/90)`，训练证据距测试期超过一年时影响已很小。评估 Brain 前先核对证据年龄。
6. **检查证据分布。** 约 1,000 笔分到 3,456 个分组，平均约 0.29 个样本。大部分判断来自较粗的 CORE、MITIGATION 或 PROFILE，EXACT 较稀疏。应以启动和结束时的 `[YANSTD BRAIN DENSITY]` 为准（第 12 节）。
7. **仓位理由字符串。** 证据少于 `AI_MIN_SIZING_EVIDENCE` 的分组维持 1.0 倍。2026-09-09 审计纠正了旧说法，源码中未找到 `reward potential … < required …R`。确认 `InpBrainMinRewardRisk`、`avgMFER` 和 `isBanned` 仅用于诊断，`bestView` 赋值后未用于计算仓位。日志中的降手数来自评级或 Brain 的 0.50 倍叠加，时段乘数已删除。见第 9、31 节。
8. **零成交时先检查终端开关和拒绝计数。** Brain 4.39 无法减少入场次数。
9. **`sizing-capable = 0` 表示 Brain 在该轮保持中性。** 没有分组达到仓位证据阈值，因此结果只测量 SMC+MSNR 和基础仓位。
10. **HIGH 修复前后结果不宜直接比较。** 四项修复会改变 Brain 行为：样本改按完整证据单位计，仓位分档的 `winWeight` 加入衰减，Q-SKIP 否决必须有真实证据，影子记录不再重置衰减时间。影子子系统后来在 2026-09-09 审计中删除，见第 15.1 节 (e) 和第 31 节。其他修复只优化性能或清理代码，数字因这批行为变更而改变属于预期。

### 15.6 Status Pembaruan Sistem (Rumus Teknis MSNR-SMC ATR & SmartBrain)

#### 中文 · 15.6 系统更新状态（MSNR-SMC ATR 与 SmartBrain 技术公式）

Pembaruan arsitektur sistem MSNR + SMC Simplified (berdasarkan `Changelog-Sistem-MSNR-SMC.md` dan `Rumus-Teknis-MSNR-SMC-ATR.md`):

以下 MSNR 与简化 SMC 架构更新依据 `Changelog-Sistem-MSNR-SMC.md` 和 `Rumus-Teknis-MSNR-SMC-ATR.md`。

1. **Tahap 0 — King SNR H4 & H1 Dual Scan (Filter Bias Arah):**
   - Pemindaian independen pada `InpKingSNR_PrimaryTF` / `InpKingSNR_SecondaryTF` (default `PERIOD_H4` lalu `PERIOD_H1`, `lookback = InpKingSNR_LookbackBars`).
   - Invalidation Buffer = `0.10 × ATR(TF, 14)`.
     - King Support gugur jika: `Close < Low[2] - Buffer`.
     - King Resistance gugur jika: `Close > High[2] + Buffer`.
   - Validasi Sweep:
     - King Support: `Close[2] > Low[1]`.
     - King Resistance: `Close[2] < High[1]`.
   - Hierarki Bias: Prioritas **H4**. Jika H4 netral / unmitigated habis, fallback ke King SNR H1. King SNR bukan zona entry presisi, melainkan filter arah izin trade.

1. **阶段 0：H4 与 H1 双周期扫描 King SNR，过滤交易方向**
   - 分别扫描 `InpKingSNR_PrimaryTF` 和 `InpKingSNR_SecondaryTF`，默认依次为 `PERIOD_H4`、`PERIOD_H1`，回看根数取 `InpKingSNR_LookbackBars`。
   - 失效缓冲为 `0.10 × ATR(TF, 14)`。King 支撑在 `Close < Low[2] - Buffer` 时失效，King 阻力在 `Close > High[2] + Buffer` 时失效。
   - 扫荡确认：King 支撑要求 `Close[2] > Low[1]`，King 阻力要求 `Close[2] < High[1]`。
   - 方向优先取 H4。H4 中性或未缓解的区域用尽时，回退到 H1。King SNR 决定允许交易的方向，具体入场价由后续区域和触发逻辑确定。

2. **Tahap 1A & 1B — M15 Order Flow OB & FVG (Zona Kandidat Utama):**
   - **M15/M5 FVG Gap**: Lebar minimum gap imbalance = `InpMinFVG_ATR_Mult × ATR(TF,14)` (default `0.30`; satu input konsisten di semua layer).
   - **M15 Order Flow OB**:
     - Warna candle basis bebas (candle sebelum displacement).
     - Wajib dikonfirmasi oleh candle displacement yang menghasilkan FVG valid.
     - Batas zona memakai seluruh range wick candle OB: `[Low, High]` untuk Demand maupun Supply. Warna candle tidak menentukan arah OB.

2. **阶段 1A 和 1B：以 M15 订单流 OB 与 FVG 为主要候选区**
   - M15/M5 的 FVG 最小缺口宽度为 `InpMinFVG_ATR_Mult × ATR(TF,14)`，默认系数为 `0.30`，各层共用该输入。
   - M15 订单流 OB 的基础 K 线是位移 K 线前一根，涨跌颜色不限。后续位移 K 线必须形成有效 FVG。
   - 需求区和供给区均取 OB K 线含影线的完整 `[Low, High]`，方向不取决于基础 K 线颜色。

3. **Tahap 1C — M15 QML Tolerance Band:**
   - Deteksi pola 4-titik (H-L-LL-HH untuk Buy, L-H-HH-LL untuk Sell).
   - Toleransi zona Left Shoulder = `0.10 × ATR(M15, 14)`.
   - Zona Entry: `[LL1 - Tol, LL1 + Tol]` (Buy QML) atau `[HH1 - Tol, HH1 + Tol]` (Sell QML).
   - **Konfirmasi breakout (v4.47.3):** candle di antara swing `j+2` dan `j+3` harus **close** menembus first high (BUY: `close > firstHigh + sigDist`) atau first low (SELL: `close < firstLow - sigDist`). Wick pivot ke-4 saja tidak cukup.
   - Wajib overlap dengan OB/FVG M15 (Overlap Gate).

3. **阶段 1C：M15 QML 容差带**
   - 识别四点结构：多头为 H-L-LL-HH，空头为 L-H-HH-LL。
   - 左肩区域容差为 `0.10 × ATR(M15, 14)`。多头入场区为 `[LL1 - Tol, LL1 + Tol]`，空头为 `[HH1 - Tol, HH1 + Tol]`。
   - v4.47.3 起，摆动点 `j+2` 到 `j+3` 之间须有 K 线收盘突破首个高点或低点。多头满足 `close > firstHigh + sigDist`，空头满足 `close < firstLow - sigDist`。第四个枢轴的影线单独越界不足以确认。
   - 候选区还须通过与 M15 OB/FVG 的重叠检查。

4. **Tahap 2 — Dealing Range Fibo OTE:**
   - Default berlaku sekarang: `InpRequireZoneOTE=true`, midpoint di band **0.618–0.786** (`InpMSNROTEFibMin=0.618`, `InpMSNROTEFibMax=0.786`). Sebelum v4.47.3 far ratio tertulis 0.790.
   - Preset Very High Risk boleh mematikan OTE untuk frekuensi. `false` = mode v4.39 (OTE hanya bonus skor).

4. **阶段 2：交易区间的斐波那契 OTE**
   - 本节记录的默认设置为 `InpRequireZoneOTE=true`，区域中点须落在 **0.618–0.786** 之间，由 `InpMSNROTEFibMin=0.618` 和 `InpMSNROTEFibMax=0.786` 控制。v4.47.3 以前，远端比例写作 0.790。
   - 极高风险预设可关闭 OTE 门槛来增加机会。设为 `false` 时恢复 v4.39 行为，OTE 仅用于加分。

5. **Tahap 3 — M5 Refinement OB Width Cap + containment:**
   - Mempersempit POI M15 ke OB M5 yang belum termitigasi.
   - Default v4.34: `Zona_OB_M5 ⊆ Zona_M15` (`InpRequireM5ContainedInM15=true`, slack 1 point untuk rounding). `false` mengembalikan overlap + toleransi ATR.
   - Lebar zona OB M5 dibatasi: `(Top - Bottom) <= 1.5 × ATR(M5, 14)`. OB yang melebihi batas ini di-reject.

5. **阶段 3：M5 OB 细化、宽度上限与包含要求**
   - 将 M15 POI 缩小为其中尚未缓解的 M5 OB。
   - v4.34 默认要求 `Zona_OB_M5 ⊆ Zona_M15`。开启 `InpRequireM5ContainedInM15` 时允许 1 point 的取整误差。设为 `false` 则恢复重叠加 ATR 容差。
   - M5 OB 须满足 `(Top - Bottom) <= 1.5 × ATR(M5, 14)`，超宽候选会被拒绝。

6. **Tahap 4 — M3 Trigger Tunggal (Sweep **dan** CHoCH):**
   - **Liquidity Sweep**: Buffer penembusan level swing = `0.05 × ATR(M3, 14)`.
   - **CHoCH Confirmation**:
     - Buy: `Close[1] > SwingHigh + 0.05 × ATR(M3, 14)` dengan validasi `Close[2] <= SwingHigh`.
     - Sell: `Close[1] < SwingLow - 0.05 × ATR(M3, 14)` dengan validasi `Close[2] >= SwingLow`.
   - **Syarat gabungan untuk trigger M3:** sweep terkonfirmasi **lalu** CHoCH. Gagal sweep → `REJECT_SWEEP_NOT_CONFIRMED`. Gagal CHoCH → `REJECT_CHOCH_NOT_CONFIRMED`. `InpRequireM3Sweep=false` mengembalikan CHoCH-only; `InpUseLiquiditySweep` tetap hanya bonus skor. Bila direct-zone aktif, kegagalan trigger hanya berarti tidak ada refinement M3; POI parent tetap dipindai untuk pending limit.
   - Waktu konfirmasi disinkronkan dengan bar open time (`m3Rates[1].time >= anchorTime`). Anchor memakai `m3SweepTime` jika sweep sudah ada, selain itu `firstTouchTime`.
   - **Definisi OB M3 (v4.35):** `ENTRY_TYPE_OB_45` hanya jika candle `m3Rates[2]` (base sebelum CHoCH) **sendiri** melakukan sweep (`0.05×ATR M3`) **dan** candle displacement `m3Rates[1]` meninggalkan FVG 3-candle vs `m3Rates[3]`. Tanpa itu, fallback `ENTRY_TYPE_FVG_50` jika FVG valid; jika keduanya gagal → `REJECT_OB_NO_FVG`. `m3SweepConfirmed` (window 3 bar) **bukan** syarat label OB.
   - **Containment M3 ⊆ M5 (v4.35):** refined OB/FVG M3 harus berada di dalam POI M5 induk, slack `0.05×ATR(M3,14)`. Gagal → `REJECT_M3_OUTSIDE_PARENT_ZONE`.
   - 10 varian entry dan Layer 6 ICT Booster Score telah dibersihkan secara tuntas dari sistem.

6. **阶段 4：M3 单一触发（扫荡与 CHoCH）**
   - 流动性扫荡突破摆动价位的缓冲为 `0.05 × ATR(M3, 14)`。
   - 多头 CHoCH 要求 `Close[1] > SwingHigh + 0.05 × ATR(M3, 14)`，且 `Close[2] <= SwingHigh`。空头要求 `Close[1] < SwingLow - 0.05 × ATR(M3, 14)`，且 `Close[2] >= SwingLow`。
   - 联合触发要求先确认扫荡，再确认 CHoCH。扫荡未确认记录 `REJECT_SWEEP_NOT_CONFIRMED`，CHoCH 未确认记录 `REJECT_CHOCH_NOT_CONFIRMED`。`InpRequireM3Sweep=false` 恢复仅需 CHoCH 的行为，`InpUseLiquiditySweep` 仍只用于加分。开启直接区域路径时，触发失败只代表没有 M3 细化区，父级 POI 仍可参加限价挂单扫描。
   - 确认时间按 K 线开盘时间对齐（`m3Rates[1].time >= anchorTime`）。有扫荡则用 `m3SweepTime` 为锚，否则用 `firstTouchTime`。
   - v4.35 的 M3 OB 定义要求 CHoCH 前的基础 K 线 `m3Rates[2]` 本身完成扫荡，缓冲为 M3 ATR 的 0.05 倍。同时位移 K 线 `m3Rates[1]` 与 `m3Rates[3]` 之间须留下三根 K 线构成的 FVG，才可标记 `ENTRY_TYPE_OB_45`。若不能标记，尝试用有效的 FVG 回退至 `ENTRY_TYPE_FVG_50`。两者均失败时记录 `REJECT_OB_NO_FVG`。三根 K 线窗口的 `m3SweepConfirmed` 不用于判定 OB 标签。
   - v4.35 要求细化后的 M3 OB/FVG 位于父级 M5 POI 内，允许 `0.05×ATR(M3,14)` 的误差。不满足时记录 `REJECT_M3_OUTSIDE_PARENT_ZONE`。
   - 系统已删除原有的 10 种入场变体和第 6 层 ICT 加分机制。

7. **Harmonisasi dengan SmartBrain (AI Q-Learning 3.456 State):**
   - **Zone Width Bucket (`zIdx`)**: Skala diskretisasi zona Brain (`<0.5*ATR`, `0.5-1.0*ATR`, `>=1.0*ATR`) secara native selaras dengan batasan ATR M15 & M5 baru.
   - **POI Profile (`poiProfile`)**: Berlaku untuk M5, M15, H1, H4 dan lebih tinggi — semua OB yang valid di timeframe itu berpasangan dengan FVG, sehingga secara konsisten terklasifikasi sebagai `POI_PROFILE_OB_FVG` (lihat §48, H3). **Pengecualian: M3.** OB M3 boleh valid tanpa FVG (refinement/trigger), sehingga `POI_PROFILE_OB_ONLY` hanya bisa muncul dari jalur M3.
   - **Fibonacci Confluence (`fibLevel`)**: Area Dealing Range OTE memetakan fitur diskon/premium ke tabel Q-learning tanpa merusak struktur memori.
   - **Single Trigger Weight**: Sinyal CHoCH tunggal memberikan bobot observasi bersih (`1.0`) ke update reward Q-learning.

7. **与 SmartBrain 对齐（3,456 个 Q 学习状态）**
   - 区域宽度分组 `zIdx` 的区间为 `<0.5*ATR`、`0.5-1.0*ATR`、`>=1.0*ATR`，与 M15、M5 的 ATR 限制使用相同尺度。
   - POI 类型 `poiProfile` 对 M5、M15、H1、H4 及更高周期的有效 OB 要求存在配套 FVG，因此统一归为 `POI_PROFILE_OB_FVG`，见第 48 节 H3。M3 是例外：细化或触发使用的 M3 OB 可无 FVG，所以只有 M3 路径可产生 `POI_PROFILE_OB_ONLY`。
   - 斐波那契共振特征 `fibLevel` 将交易区间 OTE 的折价或溢价特征映射到 Q 学习表，保持原有记忆结构。
   - 单次 CHoCH 触发在更新 Q 学习奖励时赋予一份观测权重（`1.0`）。

8. **SL / TP Sistem Existing:** Tetap dipertahankan (SL swing/ATR, TP1 0.9 RR partial close + BEP, TP2 1.6 RR, runner trailing).

8. **继续沿用现有止损与止盈。** 止损按摆动点或 ATR 计算，TP1 在 0.9R 分批平仓并执行保本，TP2 为 1.6R，剩余仓位继续追踪。

**Status Kompilasi:** 0 errors, 0 warnings dikompilasi via MetaEditor 64-bit (X64 Regular).

**原文编译记录。** 使用 MetaEditor 64 位（X64 Regular）编译，0 个错误，0 个警告。

File yang paling sering disentuh: `YANSTD.mq5`, `Modules/MSNREngine.mqh`, `Modules/SMCLayerM15.mqh`, `Modules/SignalEngine.mqh`, `Modules/Defines.mqh`, `Modules/SmartBrain.mqh`, dan keempat file `.set`.

改动最频繁的文件包括 `YANSTD.mq5`、`Modules/MSNREngine.mqh`、`Modules/SMCLayerM15.mqh`、`Modules/SignalEngine.mqh`、`Modules/Defines.mqh`、`Modules/SmartBrain.mqh` 和四份 `.set` 文件。

---

## 16. Cara Pakai Dokumen Ini di Sesi Baru / Vendor AI Lain

### 中文 · 16. 在新会话或其他 AI 服务中使用本文

Saat mulai sesi baru (apalagi di vendor AI berbeda), lampirkan file ini bersama source
code, lalu instruksikan singkat, misalnya:

开启新会话时，尤其是换用其他 AI 服务时，把本文和源码一并附上，并给出简短说明。

> "Ini EA MT5 saya (SMC + MSNR hybrid). Ikuti `YANSTD_EA_SYSTEM_GUIDE.md` untuk konvensi
> arsitektur, penamaan, dan pola yang sudah ada — jangan refactor pola yang sudah
> berjalan kecuali diminta eksplisit. Baca §15.1 sebelum menyentuh SmartBrain."

> 这是我的 MT5 EA，采用 SMC 与 MSNR 的混合策略。请按 `YANSTD_EA_SYSTEM_GUIDE.md` 中的架构、命名和既有实现约定工作。只有明确提出时才重构已在运行的模式。修改 SmartBrain 前先读第 15.1 节。

Ini membantu AI manapun langsung "nyambung" dengan struktur project tanpa menebak dari nol,
dan menjaga hasil kerja antar-vendor tetap konsisten. Kalau sebuah aturan di dokumen ini
ternyata sudah tidak benar, **perbaiki dokumennya** — file ini adalah sumber kebenaran tunggal,
jadi dokumen yang basi lebih berbahaya daripada dokumen yang pendek.

这样可让不同 AI 服务从已有项目结构接着工作，避免各自猜测并给出彼此不一致的改动。发现文档约定与实现不符时，应修正文档。原文将此文件作为项目约定的依据，过时条款可能比篇幅简短带来更多误导。

---

## 17. Changelog — Audit 2026-09-05

### 中文 · 17. 2026-09-05 审计变更记录

> **Implementation update — audit fixes applied (2026-09-06)**
>
> The following behaviour is now enforced in the source. Sections 05 (backtest
> advice) and 06 (personal advice) of the audit remain intentionally out of scope.
>
> - **H1 — variable SL (diperbarui v4.46).** Bound aktif = ATR 0,35–2,50× pada market dan limit. `InpMinSLPips`/`InpMaxSLPips` default 0 = off. `InpNarrowSLPolicy` / `InpWideSLPolicy` legacy, tidak dibaca.
> - **H2 — variant whitelist and cluster separation.** `InpEntryVariants` accepts CSV or pipe-separated names (`OB_15`, `OB_45`, `FVG_50`, `FIB_618`, `FIB_705`, `FIB_790`; `ALL` means all six active IDs). Sibling pending prices must be at least `InpVariantClusterMinATR × ATR(M5)` apart.
> - **H3 — managed time invalidation.** Stagnant-position closes use an idempotent request state machine: one initial request per ticket, a five-second escalation, then an explicit unmanaged error. Repeated per-tick close spam is suppressed and counted.
> - **H4 — staged exits are an entry contract.** When TP1/TP2 is enabled, a lot is rejected unless the broker can express the configured staged split. The late fallback is explicit (`HOLD_FULL` in the EA) and is counted as an integrity event rather than silently presented as a valid runner.
> - **H5 — risk is normalized.** In explicit matrix/collection mode the configured collection risk is treated as a signal-cluster budget and divided across the allowed variants before lot calculation. Strict/live mode places one selected candidate.
> - **H6 — reachable exits.** Defaults are TP1 `0.9R` and TP2 `1.6R`. When staged TP1/TP2 exits are enabled, the effective structural requirement is `1.6R`, so the runner is not deliberately targeted through opposing structure. Milestone trigger/lock are R-relative (`InpMilestoneTriggerR=1.5`, `InpMilestoneLockR=0.5`) with legacy pip inputs only as an explicit fallback.
> - **H7 — SL/TP ordering invariant.** Protective SL modifications are rejected before send when they would cross the position TP; failed protection is logged as an error and counted.
> - **H8 — safe tester mode.** `InpTesterExecutionMode=TESTER_MATRIX_OFF` is the default. `TESTER_MATRIX_COLLECTION` is explicit research mode; `TESTER_LIVE_STRICT` remains single-candidate validation.
> - **M4 — tester news parity.** `InpNewsTesterSimulate=true` builds a rule-generated synthetic NFP/CPI/FOMC calendar in the Strategy Tester. NFP/CPI are near-exact; FOMC dates are approximate within a few days. Setting it false intentionally restores the bypass.
> - **M2 — weekend boundaries.** Friday close is logged with UTC timestamp and requested-position count. `InpBlockSundayOpen=true` blocks new entries during the first `InpSundayOpenBlockHours` simulated-UTC hours after Sunday open. Both use `CSessionManager`'s configured broker-offset/DST conversion.
> - **M5/M8 — attribution telemetry.** Pending placements, fills, expirations and cancellations are captured from trade transactions. Completed positions are attributed by variant, direction, session, year and optional IS/OOS segment independently of Brain learning, so strict/read-only runs still produce directional diagnostics.
> - **M6 — POI age.** The default age limit is now 96 M5 bars; `0` disables age expiry.
> - **L2/L4/L5/L6 — run telemetry and protection.** `InpMaxEquityDDPct=20` adds a peak-equity drawdown breaker for new entries. `InpOOSStart` enables direct IS/OOS attribution. `PrintFinalSummary()` includes integrity counters, pending lifecycle, equity drawdown, detected intraday data gaps, per-variant, per-session, per-direction and per-year confidence intervals.

> **实现更新（2026-09-06）。** 以下修复已应用到源码。审计的第 05 节（回测建议）和第 06 节（个人建议）明确留在本轮范围之外。
>
> - **H1：可变止损（v4.46 更新）。** 市价和限价路径的有效边界为 0.35–2.50 倍 ATR。`InpMinSLPips` 和 `InpMaxSLPips` 默认为 0，表示关闭。旧的 `InpNarrowSLPolicy` 和 `InpWideSLPolicy` 已不读取。
> - **H2：入场变体白名单和同簇间距。** `InpEntryVariants` 接受逗号或竖线分隔的名称：`OB_15`、`OB_45`、`FVG_50`、`FIB_618`、`FIB_705`、`FIB_790`。`ALL` 允许六种活跃变体。同组挂单至少相隔 `InpVariantClusterMinATR × ATR(M5)`。
> - **H3：时间失效的平仓请求管理。** 对停滞仓位使用幂等状态机。每个 ticket 只发一次初始请求，五秒后升级处理，再失败则明确记录为未受管理的错误。逐 tick 重复发平仓请求会被抑制并计数。
> - **H4：分段退出属于入场约定。** 启用 TP1/TP2 时，若券商手数步长无法表达预设拆分，就拒绝该手数。后置回退明确标为 `HOLD_FULL`，计入完整性事件，避免把它误计为有效的剩余追踪仓位。
> - **H5：风险归一化。** 显式矩阵或采集模式以一个信号簇为风险预算单位，先按允许的变体分摊，再计算手数。本条记录的严格及实盘路径只挂所选候选。
> - **H6：退出目标可达。** 默认 TP1 为 `0.9R`，TP2 为 `1.6R`。开启分段退出时，实际结构要求为 `1.6R`，避免设置必须越过对向结构才能到达的剩余仓位目标。里程碑按 R 定义（`InpMilestoneTriggerR=1.5`、`InpMilestoneLockR=0.5`），旧 pip 输入只用于显式回退。
> - **H7：保持 SL/TP 顺序。** 若保护性止损修改会越过仓位 TP，发送前即拒绝，并将保护失败记录为错误、累加计数。
> - **H8：测试器安全默认值。** 默认 `TESTER_MATRIX_OFF`。`TESTER_MATRIX_COLLECTION` 是显式研究模式，`TESTER_LIVE_STRICT` 仍用于单候选验证。
> - **M4：回测新闻行为。** `InpNewsTesterSimulate=true` 时，测试器按规则生成合成 NFP、CPI 和 FOMC 日历。NFP 和 CPI 近似准确，FOMC 日期可能相差数天。设为 false 可恢复跳过新闻过滤。
> - **M2：周末边界。** 周五平仓打印 UTC 时间和请求平仓的持仓数量。`InpBlockSundayOpen=true` 时，在模拟 UTC 周日开盘后的前 `InpSundayOpenBlockHours` 小时禁止新入场。两者均使用 `CSessionManager` 配置的券商偏移及夏令时换算。
> - **M5/M8：归因遥测。** 从交易事务提取挂单提交、成交、过期及撤销事件。已结束仓位按变体、方向、时段、年份及可选的样本内外区间归因，独立于 Brain 学习，严格只读运行也会生成方向诊断。
> - **M6：POI 年龄。** 默认上限为 96 根 M5 K 线，0 禁用按年龄失效。
> - **L2/L4/L5/L6：运行遥测及保护。** `InpMaxEquityDDPct=20` 为新入场添加从净值峰值计算的回撤熔断。`InpOOSStart` 支持直接按样本内外归因。`PrintFinalSummary()` 输出完整性计数、挂单生命周期、净值回撤、检测到的日内数据缺口，以及按变体、时段、方向和年份计算的置信区间。

### 17.1 Current implementation notes

#### 中文 · 17.1 实现说明

All stop, sizing and exit documentation below this point must be read with the update above: the old statements that the matrix always clamps SL, that fresh Brain buckets are globally sized at 0.50x, and that tester news is always bypassed are obsolete.

下文涉及止损、仓位和退出的条款，应结合上方更新理解。旧文中关于矩阵模式必定截断止损、新 Brain 分组一律使用 0.50 倍以及回测一律绕过新闻的说法已经过时。

Dokumen ini sengaja bukan riwayat perubahan (lihat catatan pembuka), tapi pass ini mengubah
**dua keputusan produk** yang sebelumnya didokumentasikan eksplisit di §9/§12/§15.4, jadi
dicatat di sini sebagai satu-satunya pengecualian — supaya sesi berikutnya tidak menganggap
§12 versi lama masih berlaku. Tabel/paragraf terkait di §9, §12, dan §15.4 sudah diupdate
langsung; bagian ini hanya rangkuman kenapa.

本文通常不记录变更历史，见开头说明。本轮修改了此前在第 9、12、15.4 节明确记载的两项产品决策，因此在此破例说明，避免后续会话误用旧版第 12 节。对应的表格及段落已直接更新，本节解释变更缘由。

### 17.1 Kebijakan baru — pending-order capacity ikut `InpMaxActivePositions` di STRICT/LIVE
- **File:** `YANSTD.mq5` (`TryAutoEntry()`, `ManageAutoLimitOrders()`)
- **Sebelumnya (didokumentasikan §12 versi lama):** pending cap hardcoded `1` di eksekusi
  live/strict, terlepas dari `InpMaxActivePositions`/`InpMultiLayerEntry` — dianggap "by
  design" karena STRICT dimaksudkan hanya memegang satu kandidat berkonviksi tertinggi.
- **Sekarang:** `maxPendingSlots = g_multiLayerAllowed ? max(1, g_effectiveMaxPositions -
  openCount) : 1`, sama seperti ceiling yang sudah dipakai untuk open position (§2). Ini
  **keputusan yang disengaja untuk diterima sebagai kebijakan baru**, bukan revert ke versi
  lama. Efek: akun netting atau `InpMultiLayerEntry=false` tidak berubah (tetap cap = 1). Akun
  hedging dengan `InpMultiLayerEntry=true` + `InpMaxActivePositions>1` sekarang bisa memegang
  beberapa kandidat/posisi independen sekaligus di STRICT/LIVE — bukan cuma di MATRIX seperti
  sebelumnya. Kalau Anda ingin kembali ke perilaku single-slot-only tanpa syarat, set
  `InpMaxActivePositions=1` di preset live/strict (§12).

#### 中文 · 17.1 STRICT/LIVE 的挂单容量随 `InpMaxActivePositions` 变化

- 涉及 `YANSTD.mq5` 的 `TryAutoEntry()` 和 `ManageAutoLimitOrders()`。
- 旧版第 12 节记载，实盘或严格执行的挂单上限写死为 1，和 `InpMaxActivePositions`、`InpMultiLayerEntry` 无关。当时的设计意图是 STRICT 只保留置信度最高的候选。
- 新行为为 `maxPendingSlots = g_multiLayerAllowed ? max(1, g_effectiveMaxPositions - openCount) : 1`，与第 2 节的持仓上限一致。这是本轮采用的新策略。净额账户或关闭多层入场时，上限仍为 1。对冲账户同时启用 `InpMultiLayerEntry=true` 且 `InpMaxActivePositions>1` 时，STRICT/LIVE 也可持有多个独立候选或仓位。需要始终只保留一个槽位时，在相应预设中设 `InpMaxActivePositions=1`，见第 12 节。

### 17.2 Enam input retired dihapus total (bukan sekadar ditandai deprecated)
- Konvensi umum proyek (§15.4) tetap: input dead **default**-nya ditandai `[DEPRECATED]` di
  komentar, bukan dihapus, demi kompatibilitas `.set` lama. Enam input di bawah ini adalah
  **pengecualian yang disengaja** terhadap konvensi itu, karena masing-masing sudah dikonfirmasi
  eksplisit **nol efek** di gate manapun (bukan sekadar dugaan):
  - `InpMultiPosMinConf` (V12 — Brain tidak pernah memblokir scale-in)
  - `InpBrainProbeEveryNRejects`, `InpBrainProbeRiskPct` (V13 — tidak ada veto/probe entry Brain)
  - `InpBrainAsiaThreshold`, `InpBrainOverlapThreshold` (V13 — threshold sesi di Brain dihapus;
    `InpAsiaSessionSizeMult` kemudian juga dihapus v4.46 — lihat §9)
  - `InpMaxSpreadATRFrac` (R1b — digantikan `InpMaxSpreadATRMult` + `InpSpreadCapFloorPips`)
- Dihapus dari declaration, `ValidateInputs()`, dan signature `CSmartBrain::Init()` (4 parameter
  lebih sedikit; satu call-site di `YANSTD.mq5` ikut diupdate). `.set` lama yang masih menulis
  key ini akan di-*ignore* diam-diam oleh MT5 saat load — perilaku normal untuk unknown key,
  tidak memengaruhi setting lain di file.
- **Item backlog `InpUseDynamicSpread*` (§15.4) TIDAK termasuk** dalam pengecualian ini — masih
  ikut konvensi default (tandai deprecated, jangan hapus) sampai ada audit terpisah yang
  mengonfirmasi nol efeknya.

#### 中文 · 17.2 完全移除六个已退役的输入

- 第 15.4 节的一般兼容约定是给失效输入加 `[DEPRECATED]` 注释。下列六项是明确例外，均已核实在各门槛中不起作用：
  - `InpMultiPosMinConf`：V12，Brain 从未阻止加仓。
  - `InpBrainProbeEveryNRejects`、`InpBrainProbeRiskPct`：V13，Brain 不再否决或发起探测入场。
  - `InpBrainAsiaThreshold`、`InpBrainOverlapThreshold`：V13 移除了 Brain 时段阈值。随后 v4.46 也移除了 `InpAsiaSessionSizeMult`，见第 9 节。
  - `InpMaxSpreadATRFrac`：R1b，由 `InpMaxSpreadATRMult` 与 `InpSpreadCapFloorPips` 取代。
- 清理涵盖输入声明、`ValidateInputs()` 及相关初始化签名。`CSmartBrain::Init()` 少了四个参数，`YANSTD.mq5` 中的一处调用同步更新。加载旧 `.set` 时 MT5 会忽略这些未知字段，其余设置照常读取。
- 第 15.4 节的 `InpUseDynamicSpread*` 不在本次清理范围。按此处的历史记录，仍遵循保留并标记弃用的常规约定，直至单独审计确认其不起作用。

### 17.3 Ditambahkan — `OnTester()` (kriteria optimasi kustom)
Sebelumnya tidak ada `OnTester()` sama sekali, sehingga Strategy Tester report selalu
menunjukkan "OnTester result: 0" dan genetic optimization tidak punya sinyal fitness custom.
Formula yang ditambahkan:

#### 中文 · 17.3 新增自定义优化指标 `OnTester()`

以前没有 `OnTester()`，策略测试器报告恒显示 `OnTester result: 0`，遗传优化也无法使用自定义适应度。新增公式见下方。

```
score = NetProfit × max(0, RecoveryFactor) × sqrt(TotalTrades) × min(1, TotalTrades / 30)
```

Menghargai profit hanya kalau didukung Recovery Factor (drawdown-adjusted) yang sehat **dan**
sample trade yang cukup besar untuk bermakna statistik. Run di bawah 30 trade diskalakan turun,
bukan di-exclude keras, supaya genetic optimization tetap dapat gradien, bukan tebing. Sesuaikan
konstanta lantai sample `30` kalau dataset/timeframe Anda mengubah definisi "sample bermakna".

该指标同时衡量净利润、考虑回撤的恢复因子，以及交易样本是否足够大。少于 30 笔的运行会降低权重，避免硬性剔除令遗传优化失去梯度。如果数据集或周期改变了对有意义样本量的定义，可调整公式中的 `30`。

### 17.5 Kebijakan baru — `InpMaxSpreadATRMult` dinaikkan 0.15 → 0.25
- **File:** `YANSTD.mq5` (input declaration saja, tidak ada logic yang berubah)
- **Alasan:** funnel diagnostics kumulatif 15 tahun (2007-2021, run realtick/matrix) menunjukkan
  `SPREAD_GT_ATR_CAP` adalah kategori penolakan **terbesar**: 38,33% dari seluruh
  category-minute occurrence (3.478.175 dari 9.075.459), bahkan sempat 53-58% di
  bulan-bulan awal 2007. Ini gate tunggal paling restriktif di seluruh funnel.
- **Caveat yang belum diverifikasi:** kualitas data spread historis broker untuk tahun
  2007-2012 belum dicek — MT5 kadang merekonstruksi spread lama secara tidak akurat untuk
  data setua itu (History Quality 100% cuma menjamin fidelity **harga**, bukan spread).
  Kalau setelah 0.25 funnel `SPREAD_GT_ATR_CAP` masih dominan di tahun-tahun awal secara
  tidak wajar, curigai data spread-nya dulu sebelum menaikkan mult lagi.
- **Lever terkait (§15.3):** `InpSpreadCapFloorPips=3.5` tidak diubah di pass ini.

#### 中文 · 17.5 将 `InpMaxSpreadATRMult` 从 0.15 提高到 0.25

- 只修改 `YANSTD.mq5` 的输入默认值，逻辑未变。
- 对 2007–2021 年真实 tick 矩阵运行的累计诊断显示，`SPREAD_GT_ATR_CAP` 是最大的单项拦截原因，占计数事件的 38.33%（3,478,175 / 9,075,459）。2007 年最初几个月一度达 53%–58%。
- 尚未核实该券商 2007–2012 年的历史点差质量。按原审计记录，MT5 重建旧点差时可能出现误差，报告的 100% 历史质量不能在此作为点差准确性的证据。若设为 0.25 后早期年份仍出现异常高的点差拒绝，先核查点差数据，再决定是否继续提高乘数。
- 第 15.3 节的相关参数 `InpSpreadCapFloorPips=3.5` 本轮未改。

### 17.6 Kebijakan OTE Fibo — opsional secara menyeluruh, strict mode opt-in
- **File:** `YANSTD.mq5` (input baru), `Modules/MSNREngine.mqh` (`AddZone()`, `Init()`)
- **Input:** `InpRequireZoneOTE` (default **`true`**), `InpMSNROTEFibMin=0.618`, `InpMSNROTEFibMax=0.786` (v4.47.3; sebelumnya far 0.790). Very High Risk preset = `InpRequireZoneOTE=false`.
- **Sebelumnya:** `AddZone()` di `MSNREngine.mqh` punya hard gate — `if(!formationOTE)
  return false;` — zona yang midpoint-nya di luar band Fibo 61.8%-86.6% **tidak pernah
  dibuat sama sekali**. Ini kontributor langsung ke `NO_ACTIVE_POI` (18,21%) dan
  `PRICE_NOT_IN_POI` (16,46%) di funnel — hampir 35% dari seluruh occurrence adalah
  "tidak ada zona untuk dievaluasi".
- **Sekarang (OR mode, default):** gate formation menjadi `if(m_requireOTE && !formationOTE) return false;` — ketika `InpRequireZoneOTE=false`, zona di luar OTE tetap terbentuk dan `isInOTE` disimpan sebagai nilai asli. Zona OTE tetap mendapat bonus +15 melalui `InpUseOTEFilter`; OTE juga tidak lagi memblokir QML overlap, primary gate, atau fallback.
- **Set `InpRequireZoneOTE=true`** untuk strict hard-AND pada formation, QML overlap OTE, primary gate, dan fallback.
- **Kebijakan final (v4.41):** default kode `InpRequireZoneOTE=true`. Set `false` hanya lewat preset Very High Risk atau A/B sadar. Layer 1 tetap wajib overlap OB/FVG M15 jika `InpUseLayer2M15Gate=true`. `InpUseOTEFilter` hanya bonus skor.

#### 中文 · 17.6 斐波那契 OTE 开关与严格模式

- 涉及 `YANSTD.mq5` 的新增输入，以及 `Modules/MSNREngine.mqh` 的 `AddZone()` 和 `Init()`。
- 输入为 `InpRequireZoneOTE`、`InpMSNROTEFibMin=0.618`、`InpMSNROTEFibMax=0.786`。v4.47.3 前远端为 0.790。极高风险预设关闭 `InpRequireZoneOTE`。
- 旧版 `AddZone()` 以 `if(!formationOTE) return false;` 强制过滤，区域中点不在 61.8%–86.6% 内便不会创建。原文将 `NO_ACTIVE_POI`（18.21%）和 `PRICE_NOT_IN_POI`（16.46%）的部分问题归因于此，两类合计约占日志计数的 35%。
- OR 模式改为 `if(m_requireOTE && !formationOTE) return false;`。当 `InpRequireZoneOTE=false` 时，OTE 之外的候选仍会形成，`isInOTE` 保持真实值。开启 `InpUseOTEFilter` 时，符合 OTE 的区域仍加 15 分。此模式下 OTE 不会卡住 QML 重叠检查、主门槛或回退路径。
- 设为 true 时，区域形成、QML 重叠中的 OTE 条件、主门槛及回退都严格要求 OTE。
- v4.41 最终规定源码默认 `InpRequireZoneOTE=true`，仅极高风险预设或有意开展的 A/B 测试才设为 false。若 `InpUseLayer2M15Gate=true`，第一层仍必须与 M15 OB/FVG 重叠。`InpUseOTEFilter` 仅用于加分。原文中 OR 模式段落的“默认”与这一最终条款不同。

### 17.7 Perbaikan + kebijakan baru — King SNR HTF: `InpKingSNR_HTF` dead code, diganti dua input yang benar-benar terpakai (default kini H4/H1, lihat §23.2)
- **File:** `YANSTD.mq5` (input, `ValidateInputs()`, call site), `Modules/MSNREngine.mqh`
  (`ScanKingSNR()`, `GetKingSNRBias()`, `Init()`)
- **Temuan sebelum fix:** `InpKingSNR_HTF` (dulu `input ENUM_TIMEFRAMES ... = PERIOD_H1`)
  **tidak pernah benar-benar mengontrol apa pun**. `ScanKingSNR()` hardcode memanggil
  `ScanKingSNRTF(PERIOD_H4, ...)` lalu `ScanKingSNRTF(PERIOD_H1, ...)` tanpa syarat, dan
  `GetKingSNRBias()` hardcode membaca `kingSourceTF == PERIOD_H4` lalu fallback
  `PERIOD_H1` — keduanya mengabaikan total nilai input. `m_kingTF` di-set di `Init()` tapi
  tidak pernah dibaca di tempat lain. `ValidateInputs()` sebelumnya memvalidasi input yang
  dead ini seolah-olah berlaku (`"King SNR must use H1 or H4..."`) — validasi yang valid
  untuk parameter yang tidak berpengaruh.
- **Fix + kebijakan baru sekaligus:** diganti dua input yang genuinely wired —
  `InpKingSNR_PrimaryTF` dan `InpKingSNR_SecondaryTF`. Keduanya dipakai di
  `ScanKingSNR()` dan `GetKingSNRBias()` (prioritas primary, fallback secondary).
  `Init()` menjaga kedua TF berbeda.
- **Riwayat default:** hardcoded H4/H1 → percobaan M30/H1 (pre-4.34) →
  **factory default aktif sejak v4.34: `PERIOD_H4` primary / `PERIOD_H1` fallback**
  sesuai Rumus-Teknis Tahap 0. Logic scan tidak berubah; hanya nilai default +
  komentar member/audit yang diselaraskan.
- **Caveat (historis, 2026-09-05):** M30/H1 mengurangi bias yang self-referential
  dibanding M30/M15, tetapi dapat menaikkan `M15_DIRECTION_BIAS` reject.
  Reproduksi run lama: set input kembali ke M30/H1. Validasi pakai
  expectancy/PF/DD, bukan jumlah entry.
Seluruh file `.mq5`/`.mqh` yang tadinya campuran CRLF/LF dinormalisasi ke LF, untuk menghindari
diff noise di version control. Tidak ada perubahan fungsional.

#### 中文 · 17.7 用两个实际生效的输入替换旧 King SNR 周期参数

- 涉及 `YANSTD.mq5` 的输入、`ValidateInputs()`、调用处，以及 `Modules/MSNREngine.mqh` 的 `ScanKingSNR()`、`GetKingSNRBias()` 和 `Init()`。
- 旧 `InpKingSNR_HTF` 默认 H1，但扫描写死先 H4 后 H1，方向读取也写死 H4 优先、H1 回退。初始化写入的 `m_kingTF` 无其他读者，输入校验曾检查一个无实际效果的参数。
- 改用 `InpKingSNR_PrimaryTF` 和 `InpKingSNR_SecondaryTF`。扫描和方向函数均读取两项，主周期优先，备用周期回退。`Init()` 要求两个周期不同。
- 默认值历经写死 H4/H1、v4.34 前试用 M30/H1，最后自 v4.34 起按阶段 0 规格设为 H4 主周期、H1 回退。扫描算法保持不变，调整的是默认值和成员及审计注释，见第 23.2 节。
- 2026-09-05 的历史观察是，相比 M30/M15，M30/H1 能减轻方向判断的自我引用，但可能增加 `M15_DIRECTION_BIAS` 拒绝。复现旧测试时设回 M30/H1，验证应比较期望收益、PF 和回撤，而非仅看入场数量。

将混用 CRLF 和 LF 的 `.mq5`、`.mqh` 文件统一为 LF，以减少版本控制中的无关差异。此项不改变功能。

### Tidak diubah di pass ini
- Arsitektur confluence-gate serial (King SNR × Layer2 geometric overlap × optional OTE condition × ADX × RRR × spread × time filter) tetap dipertahankan; OTE hanya menjadi hard gate saat `InpRequireZoneOTE=true`.
- `InpLimitExpirationBars` (default 30) dibiarkan di nilai lamanya; §17.1 menandai ini sebagai
  kandidat untuk direvisit sekarang beberapa slot pending konkuren sudah memungkinkan.
- Input `InpUseDynamicSpread*` sekarang memilih cap spread rolling bila gate ATR dimatikan;
  ia bukan lagi input tanpa efek.

#### 中文 · 本轮保留的行为及补充说明

- 继续串联使用 King SNR、第二层几何重叠、可选 OTE、ADX、盈亏比、点差和时段检查。只有 `InpRequireZoneOTE=true` 时，OTE 才是硬门槛。
- `InpLimitExpirationBars` 保持原默认 30。第 17.1 节允许多个挂单槽位后，可重新评估这一参数。
- 关闭 ATR 门槛时，`InpUseDynamicSpread*` 现用于选择滚动点差上限。该输入会影响结果。

---

## 18. Riwayat perubahan

### 中文 · 18. 变更历史

Riwayat audit dan alasan perbaikan telah dipindahkan ke [CHANGELOG.md](CHANGELOG.md). Source hanya menyimpan komentar yang menjelaskan kontrak dan rumus aktif.

审计历史和修复原因已移至 [CHANGELOG.md](../CHANGELOG.md)。源码只保留说明现行约定与公式的注释。

## 26. Tooling operator (v4.39)

### 中文 · 26. 操作工具（v4.39）

| Item | Lokasi | Kontrak aktif |
|---|---|---|
| Riwayat audit | `CHANGELOG.md` | Bukan di badan fungsi |
| Push alert | `InpEnablePushAlerts` + `SendCriticalAlert` | Unprotected position, daily-loss / equity-DD halt, `NEWS_ERROR`. Tabel throttle maks 64 key, evict `sentAt` tertua (v4.47.5) |
| Sinkron versi | `Tools/sync_version.py`, `Tools/Sync-Version.ps1` | Baca `YANSTD_VERSION`, validasi/tulis 3 literal di `YANSTD.mq5` |
| Unit test | `Tests/RunUnitTests.mq5` | Script chart kosong; Print PASS/FAIL |
| Paket real-tick | `Presets/YANSTD_20`–`YANSTD_25` + `REAL_TICK_BACKTEST_SEQUENCE.md` | Train 2010–2018, validation 2019–2022, final holdout 2023–2026, lalu stress 500 ms |
| Cache FVG | `FVGCollectCachedFractalSwings` | Kunci `(symbol, tf, bar TF dari formationTime, lookback, wing)` |
| FOMC override | `InpFomcDatesOverride` | CSV `YYYY-MM-DD`; jika suatu tahun punya override, daftar tahun itu dianggap lengkap dan menggantikan ordinal otomatis |
| Snapshot Brain | `RotateDatedSnapshot` | `.bak` + rotasi `.snapshotN_YYYYMMDD` tiap `AI_ARCHIVE_INTERVAL_DAYS` |
| Ringkasan OnInit | `[YANSTD CONFIG]` | Mode, collection/matrix, spread cap, max positions, lot, risk, flags |
| Bahasa operator | Journal / dashboard | Inggris. Istilah rumus-teknis tetap di komentar |
| DST FOMC | `FomcStatementUTCHour` | Satu pemanggilan; tidak perlu umpan `MakeUTC(...,18,0)` |

| 项目 | 位置 | 本版行为 |
|---|---|---|
| 审计历史 | `CHANGELOG.md` | 集中记录，函数体内不重复保存 |
| 推送提醒 | `InpEnablePushAlerts` 与 `SendCriticalAlert` | 通知无保护仓位、日亏损或净值回撤停机、`NEWS_ERROR`。节流表最多 64 个键，淘汰 `sentAt` 最早的项（v4.47.5） |
| 同步版本 | `Tools/sync_version.py`、`Tools/Sync-Version.ps1` | 读取 `YANSTD_VERSION`，校验并写入 `YANSTD.mq5` 的三个字面值 |
| 单元测试 | `Tests/RunUnitTests.mq5` | 在空白图表运行脚本，打印 PASS/FAIL |
| 真实 tick 预设包 | `Presets/YANSTD_20` 至 `YANSTD_25`，及 `REAL_TICK_BACKTEST_SEQUENCE.md` | 2010–2018 训练，2019–2022 验证，2023–2026 最终留出，随后进行 500 ms 延迟压力测试 |
| FVG 缓存 | `FVGCollectCachedFractalSwings` | 键为品种、周期、`formationTime` 所在周期的 K 线、回看长度和两侧确认根数 |
| FOMC 覆盖日历 | `InpFomcDatesOverride` | 输入 CSV 格式的 `YYYY-MM-DD` 列表。某年存在覆盖项时，视为该年完整日历，取代自动序号规则 |
| Brain 快照 | `RotateDatedSnapshot` | 写入 `.bak`，每隔 `AI_ARCHIVE_INTERVAL_DAYS` 天轮换 `.snapshotN_YYYYMMDD` |
| 初始化摘要 | `[YANSTD CONFIG]` | 记录模式、采集／矩阵状态、点差上限、持仓数上限、手数、风险和标志 |
| 操作界面语言 | Journal 和面板 | 使用英语，技术公式术语保留在注释中 |
| FOMC 夏令时 | `FomcStatementUTCHour` | 调用一次即可，无需传入 `MakeUTC(...,18,0)` |

## 27. GUI theme (v4.39 tokens, branding v4.44)

### 中文 · 27. GUI 主题（v4.39 样式与 v4.44 品牌）

Hanya `GUI/ControlPanel.mqh`, `GUI/StatsDashboard.mqh`, dan hook UI di `YANSTD.mq5`
(`OnInit` dashboard, `OnDeinit` cleanup, `OnTimer` layer toggle, `OnChartEvent` klik).
Modul strategi **read-only**.

改动范围为 `GUI/ControlPanel.mqh`、`GUI/StatsDashboard.mqh`，以及 `YANSTD.mq5` 的界面钩子：`OnInit` 初始化、`OnDeinit` 清理、`OnTimer` 切换图层、`OnChartEvent` 处理点击。界面对策略模块只读。

- Title: brand `YANSTD`, subtitle `YANSTD · MSNR + SMC` (bukan OKX).
- Prefix objek panel: `YANSTD_UI_` (OnDeinit juga hapus sisa `OKX_UI_`). Tombol eksekusi tetap `YANSTD_BTN_*`.
- Theme toggle `☀/☾`. Layer SMC toggle `◉/○` — `OnTimer` tidak memanggil
  `RenderAllSMCVisuals()` saat layer off, lalu menghapus `POI_` / `MACRO_`.
- Anti-flicker: rebuild penuh hanya jika `m_dirty`; tick 1 detik `SetText` live.

- 标题品牌为 `YANSTD`，副标题为 `YANSTD · MSNR + SMC`。
- 面板对象前缀为 `YANSTD_UI_`。`OnDeinit` 也清理残留的 `OKX_UI_`。执行按钮仍使用 `YANSTD_BTN_*`。
- 用 ☀/☾ 切换主题，用 ◉/○ 切换 SMC 图层。图层关闭时，`OnTimer` 不调用 `RenderAllSMCVisuals()`，并清理 `POI_` 和 `MACRO_` 对象。
- 为减少闪烁，仅当 `m_dirty` 时完整重建，每秒用 `SetText` 更新实时文本。

---

## 28. v4.41 — Setup grade + paket risk preset

### 中文 · 28. v4.41 交易机会评级及风险预设包

Lot live = `InpRiskPercent × SetupGradeLotMultiplier × sessionMult`, lalu di-clamp
`InpMaxAggregateRiskPct`. D+/D tidak dikirim ke broker (jalur live). Sejak v4.42,
Data Collection/Matrix exploration mode **tidak** ikut kena reject D+/D ini — lihat
CHANGELOG 4.42 dan §29 di bawah.

该历史版本的实盘手数公式为 `InpRiskPercent × SetupGradeLotMultiplier × sessionMult`，再由 `InpMaxAggregateRiskPct` 限制。实盘路径不会向券商发送 D+/D 评级的信号。v4.42 起，数据采集或矩阵探索不受此项拒绝限制，见变更日志 4.42 及第 29 节。

Empat preset risk v4.41 adalah arsip. Paket aktif v4.46 memakai peta lengkap input sumber (saat ini **190**).
Bedanya hanya tuas risiko + seberapa longgar C-grade / OTE / counter-trend.
Peta MSNR + overlap Layer 2 + 1 posisi tetap hidup di keempatnya.

四份 v4.41 风险预设现为归档。v4.46 的有效预设与当时源码的 190 项输入逐一对应。四份预设的差别在于风险设置，以及对 C 级、OTE 和逆势交易的放宽程度。它们都保留 MSNR 地图、第二层重叠及单仓限制。

| File | Base risk | Cap agregat | Daily loss | Equity DD | OTE ketat | Limit tanpa CHoCH | Counter-trend |
|---|---|---|---|---|---|---|---|
| `YANSTD_v441_VeryHighRisk.set` | 2.50% | 8.0% | 8.0% | 40% | OFF | ON | ON (skor 60) |
| `YANSTD_v441_HighRisk.set` | 1.50% | 5.0% | 4.5% | 25% | ON | ON | ON (skor 75) |
| `YANSTD_v441_MediumRisk.set` | 1.00% | 3.0% | 3.0% | 18% | ON | OFF | ON (skor 75) |
| `YANSTD_v441_LowRisk.set` | 0.40% | 1.2% | 1.5% | 10% | ON | OFF | OFF |

| 文件 | 基础风险 | 总风险上限 | 日亏损 | 净值回撤 | 严格 OTE | 无 CHoCH 可挂限价单 | 逆势 |
|---|---|---|---|---|---|---|---|
| `YANSTD_v441_VeryHighRisk.set` | 2.50% | 8.0% | 8.0% | 40% | 关闭 | 开启 | 开启（评分 60） |
| `YANSTD_v441_HighRisk.set` | 1.50% | 5.0% | 4.5% | 25% | 开启 | 开启 | 开启（评分 75） |
| `YANSTD_v441_MediumRisk.set` | 1.00% | 3.0% | 3.0% | 18% | 开启 | 关闭 | 开启（评分 75） |
| `YANSTD_v441_LowRisk.set` | 0.40% | 1.2% | 1.5% | 10% | 开启 | 关闭 | 关闭 |

Detail operator: `Presets/PRESETS.md`.
Magic number unik per preset agar histori tidak tercampur.

操作细节见 `Presets/PRESETS.md`。各预设使用独立的 Magic Number，以免混入同一交易历史。

---

## 29. v4.42 — Audit fix: exploration mode & dead sizing code

### 中文 · 29. v4.42 审计修复：探索模式和仓位计算死代码

- **`REJECT_SETUP_GRADE` scope diperjelas.** Reject grade D+/D sekarang murni
  jalur live (`!explorationMode` / `!m_brainExplorationMode`) di tiga tempat:
  `YANSTD.mq5` (`ExecuteBestLimit`) serta cabang BUY dan SELL di
  `CSignalEngine::GenerateSignal()`. Sebelum v4.42, reject ini juga menembak
  Data Collection/Matrix exploration mode meski `gradeMult` sudah tidak
  dipakai untuk sizing di mode itu — akibatnya exploration mode kehilangan
  contoh negatif (setup kelas C/D) untuk pelatihan SmartBrain. Sizing
  exploration tetap memakai `InpCollectionRiskPct` seperti biasa, tidak
  berubah.
- **`CSmartBrain::GetSizingMultiplier()` dihapus** (dead code peninggalan
  perubahan kebijakan sizing v4.41 — lihat §28 dan CHANGELOG 4.41).
  `BrainLotMultiplier(winWeight)` tetap ada, hanya dipakai untuk laporan
  diagnostik `LogEvidenceDensity()`.

- **明确 `REJECT_SETUP_GRADE` 的适用范围。** D+/D 评级拒绝仅用于实盘路径，在 `YANSTD.mq5` 的 `ExecuteBestLimit` 和 `CSignalEngine::GenerateSignal()` 的 BUY、SELL 分支分别检查 `!explorationMode` 或 `!m_brainExplorationMode`。v4.42 前，虽然采集和矩阵探索已不用 `gradeMult` 计算手数，D+/D 拒绝仍会生效，导致 Brain 训练缺失 C/D 类负面样本。探索模式继续使用 `InpCollectionRiskPct`。
- **移除 `CSmartBrain::GetSizingMultiplier()`。** 它是 v4.41 仓位策略变更后遗留的死代码，见第 28 节及变更日志 4.41。`BrainLotMultiplier(winWeight)` 保留，仅供 `LogEvidenceDensity()` 输出诊断。

Tidak ada input baru, tidak ada perubahan pada jalur live/real-money.
Detail penuh: CHANGELOG.md § 4.42.

本轮未增加输入，实盘及真实资金路径的行为维持原样。完整记录见 `CHANGELOG.md` 的 4.42 节。

---

## 30. v4.43 — Deep-audit fixes: symmetric trend score, ticket-safe position loop, DST edge case

### 中文 · 30. v4.43 深度审计：趋势评分、按 ticket 管理仓位及夏令时边界

- **`CMTFTrendMeter::ScoreTF()` (`Modules/MTFTrendMeter.mqh`) dibuat simetris
  di sekitar 50.** Formula lama mulai dari base 10 dan hanya PERNAH menambah
  skor untuk bukti bullish (momentum/struktur/posisi), tanpa pengurangan
  setara untuk bukti bearish — tape yang benar-benar netral/choppy bisa
  turun jauh di bawah 50 (titik yang dipakai `GetBias()`/`GetBiasLabel()`
  sebagai NEUTRAL), membuat skor konfluensi MTF bias ke SELL saat sideways.
  Tiap komponen sekarang memberi swing +/- simetris untuk kondisi
  berlawanan; endpoint (100 full bullish, 0 full bearish) tidak berubah.
  **Lakukan backtest ulang untuk frekuensi entry yang di-gate MTF** karena
  klasifikasi zona netral bergeser.
- **Position management loop di `OnTick()` (`YANSTD.mq5`) sekarang berbasis
  ticket, bukan index.** Ditambah `COrderManager::GetPositionByTicket()`
  (dibangun dari `FillPositionByTicket()` yang dipakai bersama
  `GetPosition()` lama). Loop mengambil snapshot semua ticket di awal tick,
  lalu memproses tiap ticket satu-satu — kalau ada posisi yang tertutup
  penuh di tengah loop (mis. TP1 undersized), posisi lain yang belum
  diproses di tick yang sama tidak lagi ter-skip akibat reindex cache.
- **`CSmartBrain::DynamicThresholdForBucket()` dihapus** — dikonfirmasi dead
  code, tidak dipanggil dari mana pun di codebase; fungsi ini hanya
  mengembalikan `m_minConfidence` dan menyiratkan perilaku dinamis yang
  sebetulnya tidak pernah ada.
- **`NewsFilter::FromUTC()` — DST edge case diperbaiki.** Sebelumnya verdict
  DST diturunkan langsung dari timestamp UTC yang sedang dikonversi, padahal
  `IsEuropeanSummer()`/`TesterOffsetHours()` seharusnya dievaluasi terhadap
  nilai waktu *server*. Ditambah refinement satu langkah (estimasi waktu
  server dulu, baru re-derive offset DST dari estimasi itu) untuk
  menghilangkan potensi salah beberapa jam tepat di sekitar 2 hari transisi
  DST per tahun.
- **`ZigZagEngine::ScanLoaded()` — `backstep` didokumentasikan, bukan
  diubah.** Komentar baru menjelaskan bahwa `backstep` di sini hanya dipakai
  sebagai jumlah bar konfirmasi, bukan filter jarak-minimum-antar-pivot ala
  ZigZag klasik. Ini simplifikasi yang disengaja, supaya tidak "diperbaiki"
  jadi perubahan perilaku tak sengaja oleh developer berikutnya.
- **Tidak diubah (dievaluasi, sengaja dibiarkan):** duplikasi pemanggilan
  `GenerateSignal()` antara jalur live `OnTick()` dan jalur dashboard
  `OnTimer()`. Menyatukan keduanya berarti menghubungkan keputusan eksekusi
  order live dengan pembacaan display-only — risiko: perubahan timing
  dashboard bisa memengaruhi entry live, untuk penghematan CPU marginal
  (refresh kartu sinyal dashboard 1 detik/bar M3, `mutateState=false`,
  terpisah dari throttle auto-entry). Tetap dua
  panggilan independen; revisit hanya jika profiling menunjukkan ini benar-
  benar berdampak.

- **多周期趋势评分以 50 为中心对称。** `Modules/MTFTrendMeter.mqh` 的 `CMTFTrendMeter::ScoreTF()` 旧公式从 10 分起，只为多头动能、结构及位置加分，缺少对空头证据的对称扣分。真正中性的震荡行情也可能远低于 `GetBias()` 和 `GetBiasLabel()` 使用的中性值 50，令多周期共振偏向 SELL。现在对立条件的加减幅度对称，端点仍为完全看多 100、完全看空 0。中性区分类已变，受 MTF 门槛影响的入场频率应重新回测。
- **`OnTick()` 按 ticket 遍历仓位。** 新增 `COrderManager::GetPositionByTicket()`，与旧 `GetPosition()` 共用 `FillPositionByTicket()`。每个 tick 开始时先快照全部 ticket，再逐笔处理。即使某仓位处理中完全退出，例如手数过小的 TP1 平仓，也不会因索引重排跳过同 tick 的其他仓位。
- **删除 `CSmartBrain::DynamicThresholdForBucket()`。** 核实代码库无调用处。该函数仅返回 `m_minConfidence`，名称暗示的动态行为并不存在。
- **修复 `NewsFilter::FromUTC()` 的夏令时边界。** 旧实现以正在转换的 UTC 时间判断夏令时，但 `IsEuropeanSummer()` 和 `TesterOffsetHours()` 应按服务器时间判断。新增一轮校正，先估算服务器时间，再据此重新计算夏令时偏移，避免每年两次切换日期附近出现数小时的误差。
- **补充 `ZigZagEngine::ScanLoaded()` 的 `backstep` 说明。** 这里的 `backstep` 仅用于确认所需 K 线根数。经典 ZigZag 中的枢轴最小间距过滤不在此处执行。这是有意简化，防止维护者误改算法。
- **保留两条独立的 `GenerateSignal()` 调用路径。** 实盘 `OnTick()` 和面板 `OnTimer()` 若合并，显示时序的变化可能影响实盘入场，CPU 收益有限。面板信号卡每秒或每根 M3 刷新，使用 `mutateState=false`，与自动入场节流分开。只有性能分析确认这项重复有实际影响才重新评估。

Tidak ada input baru, tidak ada perubahan pada jalur live/real-money selain
fix #2 (ticket-safe loop, murni perbaikan robustness eksekusi yang sudah
ada). Detail penuh: CHANGELOG.md § 4.43.

没有增加输入。实盘及真实资金路径只改了第 2 项，即按 ticket 遍历以提高既有执行的可靠性。详细记录见 `CHANGELOG.md` 的 4.43 节。

---

## 31. v4.43 — Second-pass audit fixes: TP2 override, CPI/DST calendar, dead code

### 中文 · 31. v4.43 第二轮审计：覆盖 TP2、CPI 与夏令时日历、死代码

Audit lanjutan pada codebase 4.43 yang sama (lihat §30 untuk pass pertama).

对同一份 4.43 源码开展第二轮审计，第一轮见第 30 节。

**Bug fungsional (mempengaruhi perilaku trading nyata):**

**影响实际交易的功能缺陷。**

- **`RegisterNewTrack()` (`OrderManager.mqh`) tidak lagi menimpa TP struktural.**
  Sebelumnya fungsi ini mengganti `tp1Level`/`tp2Level` dengan `actualOpen +
  actualRisk * RR` secara tanpa syarat di hampir setiap entry, sehingga TP2
  hasil `SignalEngine.mqh` dari zona MSNR lawan terdekat tidak pernah benar-
  benar dipakai manajemen posisi live. Sekarang fallback RR hanya berlaku
  kalau caller memang mengirim `tp1Level`/`tp2Level` `<= 0` (kasus restart-
  reconstruction di `Init()`).
- **CPI calendar off-by-one diperbaiki** (`NewsFilter::BuildSyntheticCalendar()`):
  roll Minggu→Senin sekarang `cpiDay = 14`, bukan `15`.
- **Dua implementasi DST disatukan.** `CSessionManager::IsEuropeanDST()`
  (hour-aware) sekarang public dan dipakai oleh `CNewsFilter` lewat
  `SetSessionManager()`, menggantikan implementasi day-only `NewsFilter`
  sendiri.
- **Label sesi di Signal Card (`StatsDashboard.mqh`) tidak lagi dihitung dari
  `TimeGMT()` mentah** — implementasi sesi ke-3 yang salah di backtest/visual
  mode dan tidak sinkron dengan sesi yang dipakai untuk sizing. `Render()`
  sekarang menerima `sessionLabel` dari `SessionManager::GetCurrentSession()`.

- **`OrderManager.mqh` 的 `RegisterNewTrack()` 不再覆盖结构止盈。** 以前几乎每次入场都无条件把 `tp1Level` 和 `tp2Level` 改成 `actualOpen + actualRisk * RR`，令 `SignalEngine.mqh` 按最近对向 MSNR 区域算出的 TP2 无法用于实盘仓位管理。现在仅当调用方传入的止盈值小于等于 0 时才按 R 倍数回退，例如 `Init()` 重启重建时。
- **修复 CPI 日历偏移一天。** `NewsFilter::BuildSyntheticCalendar()` 将星期日顺延到星期一时，`cpiDay` 取 14，旧值为 15。
- **统一夏令时实现。** 公开能精确到小时的 `CSessionManager::IsEuropeanDST()`，并由 `CNewsFilter` 通过 `SetSessionManager()` 使用，取代 NewsFilter 仅精确到日的旧实现。
- **信号卡时段标签复用交易时段。** `StatsDashboard.mqh` 原先直接从 `TimeGMT()` 另算一套时段，在回测和可视模式中不准确，也与仓位计算所用时段不一致。现在 `Render()` 接收由 `SessionManager::GetCurrentSession()` 提供的 `sessionLabel`。

**Dead code / cabang tak terjangkau:**

**死代码和不可达分支。**

- `MSNREngine::ScanQML()` — deteksi FVG confluence QML diperbaiki, sekarang
  memakai `m_smcM15.FindOverlap()` + `FVGRangeOverlapsZone()` yang sebelumnya
  sudah ada tapi tidak pernah dipanggil, menggantikan pencarian
  `MSNR_FRESH_DEMAND`/dst yang tidak pernah diisi zona manapun.
- `ClassifySetupGrade()` fallback `GRADE_D_PLUS` didokumentasikan sebagai
  unreachable-by-construction (tidak dihapus, demi keamanan defensif).
- `MSNREngine::IsKingDirectionAllowed()` dihapus — gate King SNR pra-v4.40
  yang sudah digantikan soft gate v4.40, tidak dipanggil dari mana pun.
- Subsistem "shadow trade" (counterfactual SKIP learning) di `SmartBrain.mqh`
  dihapus total — tidak pernah aktif (`shadowEnabled` selalu `false` di
  `Init()`), tidak pernah dipanggil dari `YANSTD.mq5`. **Catatan:**
  `ReplayJournal()` (tidak disentuh) tetap bisa memutar ulang record SKIP
  lama dari journal biner di disk; guard `action==1 ||
  BucketEvidence(...)<=0.0` di situ tetap wajib dipertahankan — lihat
  §15.1(e).
- `InpBrainMinRewardRisk`/`m_minRewardRisk`/`isBanned` dikonfirmasi
  diagnostik-only, tidak pernah ditegakkan di sizing manapun — tooltip dan
  komentar kode diperjelas, input dipertahankan (dipakai 4 file preset).
- `LoadV3Dataset()`/`LoadV4Dataset()` dihapus — wrapper mati di sekitar
  `RejectLegacyDataset()` yang selalu `return false`; caller sekarang
  memanggil `RejectLegacyDataset()` langsung.
- 11 getter publik tak terpakai di `SignalDiagnostics.mqh` dihapus (counter
  internalnya tetap aktif, dibaca langsung oleh `PrintSummary()`).
- Dokumentasi ini sendiri (`YANSTD_EA_SYSTEM_GUIDE.md`) dikoreksi di enam
  tempat yang ternyata masih menggambarkan mekanisme yang sudah dihapus/tidak
  pernah aktif seolah masih berlaku: §9 dan dua spot di §15.1(a) (masih
  menyebut `GetSizingMultiplier()` seolah aktif, padahal dihapus total di
  v4.42/§29); §15.1(e) (aturan shadow-SKIP masih mengacu ke
  `ProcessShadowTrades()` sebagai fungsi hidup, padahal baru dihapus di pass
  ini); §15.3 tabel lever dan §15.5 butir 7 (dua-duanya mengklaim
  `InpBrainMinRewardRisk`/`avgMFER` benar-benar men-gate/menurunkan sizing,
  bertentangan dengan temuan di atas bahwa nilai itu diagnostik-only); serta
  tabel modul (baris `SmartBrain.mqh`) dan §15.4 backlog yang masih bilang
  "shadow tidak diaktifkan" padahal sekarang dihapus total.

- **修复 `MSNREngine::ScanQML()` 的 QML/FVG 共振检测。** 改用已有但先前未调用的 `m_smcM15.FindOverlap()` 和 `FVGRangeOverlapsZone()`，取代查找从未填充的 `MSNR_FRESH_DEMAND` 等区域。
- 为 `ClassifySetupGrade()` 的 `GRADE_D_PLUS` 回退标注按现有逻辑不可达，仍作为防御性回退保留。
- 删除 `MSNREngine::IsKingDirectionAllowed()`。v4.40 已用软门槛替换旧 King SNR 检查，无调用者。
- 完全移除 `SmartBrain.mqh` 的影子交易子系统，即假设跳过交易的 SKIP 学习。初始化时 `shadowEnabled` 恒为 `false`，主程序从未调用。仍可由未改动的 `ReplayJournal()` 回放磁盘二进制日志中的旧 SKIP 记录，因此必须保留 `action==1 || BucketEvidence(...)<=0.0` 检查，见第 15.1 节 (e)。
- 确认 `InpBrainMinRewardRisk`、`m_minRewardRisk` 和 `isBanned` 只用于诊断，所有仓位路径均不以其作为门槛。澄清提示和注释，保留四份预设仍引用的输入。
- 删除 `LoadV3Dataset()` 和 `LoadV4Dataset()`。它们仅包装总是返回 `false` 的 `RejectLegacyDataset()`，现在由调用方直接调用后者。
- 删除 `SignalDiagnostics.mqh` 中 11 个未使用的公开读取方法，内部计数器继续由 `PrintSummary()` 直接读取。
- 修正 `YANSTD_EA_SYSTEM_GUIDE.md` 中将已删除或未启用的机制描述为有效的条款。第 9 节和第 15.1 节 (a) 两处仍引用 v4.42 已删除的 `GetSizingMultiplier()`。第 15.1 节 (e) 将本轮已删的 `ProcessShadowTrades()` 写成现行函数。第 15.3 节参数表和第 15.5 节第 7 项把诊断字段 `InpBrainMinRewardRisk`、`avgMFER` 写成真实仓位限制。模块表的 SmartBrain 行和第 15.4 节也将已彻底删除的影子功能写成仅未启用。

**Minor/cosmetic:** `RefreshHistory()`'s pemicu rebuild berbasis
`HistoryDealsTotal()` global didokumentasikan (bukan diubah) — ledger
sengaja mencatat semua deal akun (deposit/withdrawal/EA lain), jadi tidak
bisa diganti jadi dirty-flag-only tanpa membuat ledger basi. Ternary
`tp1Enabled ? "TP1" : "TP1"` dikonfirmasi konsisten dengan pola tombol
toggle lain (CUT50, HAPUS) — bukan bug.

**小项与界面细节。** 本轮只说明 `RefreshHistory()` 依赖全账户 `HistoryDealsTotal()` 触发重建的原因。账本明确记录入金、出金及其他 EA 等所有成交。如果只依据脏标记，账本可能过时。`tp1Enabled ? "TP1" : "TP1"` 符合 CUT50、HAPUS 等切换按钮的固定文字做法。

Tidak ada input baru selain klarifikasi tooltip `InpBrainMinRewardRisk`,
tidak ada perubahan pada urutan/jumlah parameter publik kecuali
`CStatsDashboard::Render()`/`DrawSignalCard()` (tambah `sessionLabel`) dan
`CSmartBrain::Init()` (hapus parameter `shadowEnabled` yang tidak pernah
dipakai — satu-satunya call site di `YANSTD.mq5` sudah disesuaikan). Detail
penuh: CHANGELOG.md § 4.43 (Second-pass audit fixes).

输入方面只澄清了 `InpBrainMinRewardRisk` 的提示。公开参数签名只有两组改动：`CStatsDashboard::Render()` 和 `DrawSignalCard()` 增加 `sessionLabel`，`CSmartBrain::Init()` 删除无效的 `shadowEnabled`。后者在 `YANSTD.mq5` 中的唯一调用处已更新。详见 `CHANGELOG.md` 的 4.43 第二轮审计。

---

## 32. v4.43 — Lantai lot broker 0,01 (custom symbol Dukascopy / Exness)

## 32. v4.43 — 券商最小手数 0.01（Dukascopy 自定义品种／Exness）

Entry yang sudah lolos filter **tidak boleh gagal** hanya karena risk calculator
menghasilkan lot di bawah minimum broker.

已通过筛选的入场机会，不应仅因风险计算器算出的手数低于券商最小值而失败。

- Lantai keras: `YANSTD_HARD_MIN_LOT = 0.01`.
- `NormalizeLotToBrokerLimits()` (alias `EnforceBrokerMinLot()`) menaikkan lot positif yang `< 0,01` menjadi `0,01`
  dan memotong ke `SYMBOL_VOLUME_MAX` bila terlampaui (snap ke `SYMBOL_VOLUME_STEP`; jika step/min symbol = 0, fallback 0,01).
- Titik penegakan: `CalcLotSize()` / `RoundLotToStep()`, assignment `sig.lotSize`
  di `SignalEngine`, resize market fill + pending limit di `YANSTD.mq5`, dan
  keempat send di `OrderManager`.
- Lot di bawah minimum broker selalu di-clamp ke `0,01` (`LOT_CLAMP`).
- Metadata sizing hilang memakai fallback `0,01` (`LOT_FALLBACK`).
- Posisi 0,01 di mode struktural tidak di-split; di +80 pip hanya SL ke BE.
- `CheckMarginSafety()` tetap bisa memblokir jika margin tidak cukup.

- 硬下限为 `YANSTD_HARD_MIN_LOT = 0.01`。
- `NormalizeLotToBrokerLimits()`（别名 `EnforceBrokerMinLot()`）将小于 0.01 的正手数提高至 0.01，超过 `SYMBOL_VOLUME_MAX` 的部分截到上限。手数按 `SYMBOL_VOLUME_STEP` 对齐，品种步长或最小值为零时回退至 0.01。
- 该规则在 `CalcLotSize()`、`RoundLotToStep()`、SignalEngine 写入 `sig.lotSize`、主程序调整市价及限价手数，以及 OrderManager 四个发送入口实施。
- 低于券商最小手数时夹至 0.01，记录 `LOT_CLAMP`。
- 仓位计算元数据缺失时回退到 0.01，记录 `LOT_FALLBACK`。
- 结构退出模式的 0.01 手不拆分，原版本在盈利达到 80 pip 时仅把止损移至保本。
- 保证金不足时，`CheckMarginSafety()` 仍可拦截。

Versi Journal aktif: `4.45-HYBRID`. Lihat §33–§34.

当时日志显示的版本为 `4.45-HYBRID`。参见第 33–34 节。

## 33. v4.44 — Exit struktural, SL 25–70, grade, preset rolling

## 33. v4.44 — 结构退出、25–70 pip 止损、交易评级和滚动预设

Kontrak yang harus diikuti maintainer (selaras `CHANGELOG.md` § 4.44, diperbarui §34):

维护者应遵循以下约定，与变更记录 4.44 一致，并由第 34 节更新。

| Item | Perilaku |
|---|---|
| Mode exit | `EXIT_STRUCTURAL_POI` |
| Target TP | `GetStructuralTarget` = MSNR lawan M15, fallback swing M15, lalu emergency 4R |
| Step 80 pip | Tutup sampai sisa 0,01 + SL BE; runner ke target atau emergency TP |
| Tanpa target M15 | Tetap entry; step 80 + emergency 4R; tidak mengubah grade |
| SL | v4.44 historis: 25–70 pip. v4.46 aktif: ATR 0,35–2,50×; pagar pip 0 = off |
| RRR gate | Default OFF. Di `EXIT_STRUCTURAL_POI` input ini diabaikan meski di-set true |
| Sesi → lot | Tidak dipakai |
| Grade | C–S+ mengubah lot; D/D+ ditolak |
| Brain | Overlay 0,50× saja |
| Preset | `Presets/YANSTD_RT_01` … `_08` + `REAL_TICK_BACKTEST_V444.md` |
| Dashboard | Subtitle `YANSTD · MSNR + SMC`, prefix `YANSTD_UI_` |

| 项目 | 行为 |
|---|---|
| 退出模式 | `EXIT_STRUCTURAL_POI` |
| 目标止盈 | `GetStructuralTarget` 优先使用 M15 对侧 MSNR，回退到 M15 摆动点，最后使用应急 4R |
| 80 pip 阶段 | 减至 0.01 手，止损移到保本。剩余仓位持有至结构目标或应急止盈 |
| 无 M15 目标 | 仍允许入场，应用 80 pip 阶段和应急 4R，评级不变 |
| 止损 | v4.44 历史范围为 25–70 pip。v4.46 使用 0.35–2.50 倍 ATR，pip 边界为 0 时关闭 |
| 盈亏比门槛 | 默认关闭。该历史条款下，结构退出模式忽略此输入 |
| 时段与手数 | 不按时段改变手数 |
| 评级 | C 至 S+ 影响手数，D/D+ 拒绝 |
| Brain | 仅提供 0.50 倍辅助调整 |
| 预设 | `Presets/YANSTD_RT_01` 至 `_08`，配套 `REAL_TICK_BACKTEST_V444.md` |
| 面板 | 副标题 `YANSTD · MSNR + SMC`，前缀 `YANSTD_UI_` |

Compile sampai Journal menulis `version=4.46-HYBRID` dan `exit=EXIT_STRUCTURAL_POI`.
Holdout v4.43 2023–2026 tidak berlaku. Holdout v4.45 adalah 2025–2026.08.

编译后确认日志打印 `version=4.46-HYBRID` 和 `exit=EXIT_STRUCTURAL_POI`。v4.43 的 2023–2026 留出区间已停用，v4.45 的留出区间为 2025 年至 2026 年 8 月。

## 34. v4.45 — Holdout independen, recovery target, throttle sinyal

### 中文 · 34. v4.45 独立留出集、重启后恢复目标及信号限频

Kontrak maintainer yang berlaku sekarang (selaras `CHANGELOG.md` § 4.45):

以下为当时的维护约定，与 `CHANGELOG.md` 的 4.45 节对应。

- Runbook serial: `Presets/BACKTEST_RUNBOOK.md`. Protokol backtest aktif 8 tahap (`Presets/YANSTD_RT_01`–`08`, rincian `Presets/REAL_TICK_BACKTEST_V444.md`):
  `01_SMOKE_2022Q4` → `02_TRAIN_DEV_2010_2022` → `03_VALIDATE_BASELINE_2023_2024` → `04_VALIDATE_BRAIN_2023_2024` → `05_TRAIN_FINAL_2010_2024` → `06_HOLDOUT_BASELINE_2025_2026` → `07_HOLDOUT_BRAIN_2025_2026` → `08_STRESS_BRAIN_2025_2026`.
  `.set` hanya input EA. Tester manual: XAUUSD.FXSPREAD M3, every tick based on real ticks, deposit 10000, leverage 1:2000, delay 0 kecuali tahap 8 = 500 ms. Daily/equity breaker 0. Risk 1%, aggregate 3%, exit struktural. Antar tahap hanya magic + Brain/Learn/Strict yang berubah. Tidak ada file deployment terpisah.
- Recovery target setelah restart/terminal, urutan wajib: TP broker/track valid arahnya (`PERSISTED`) → opposing MSNR terbaru (`RECALCULATED_MSNR`) → swing M15 terkonfirmasi (`M15_SWING`) → emergency 4R (`EMERGENCY_RR`). Journal: `TARGET_SOURCE=...`.
- Label source pada entry market dan fill pending harus sama dengan hasil `PlanStructuralTP` saat itu. Jangan hardcode `RECALCULATED_MSNR`.
- `GenerateSignal()` jalur auto-entry: tester nonvisual sekali per bar M3; live maksimal 1 Hz; segera jika bar M3, revisi POI, atau pending berubah. Kartu sinyal dashboard boleh refresh 1 detik / bar M3 dengan `mutateState=false` dan tidak boleh memanggil `MarkGenerateSignalRan()`.
- `InpUseMinimumRRRGate` default OFF. Di `EXIT_STRUCTURAL_POI` gate ini inert (bukan penolak entry). Structural RR Mode 0 menaikkan status S→S+ / A→A+ (kualitas saja); lot tetap 2.00x — sempat naik ke 2.25x di v4.47.4–v4.47.7, dikoreksi kembali ke 2.00x di v4.47.8 (§47).
- Data gap: `UNEXPECTED_DATA_GAP` vs `NORMAL_SESSION_BREAK` vs `WEEKEND_OR_HOLIDAY` lewat `SymbolInfoSessionTrade()`.
- Setelah fill, risk awal, jarak target, partial, dan atribusi Brain dihitung ulang dari harga aktual (`RecalcTrackFromFill`).
- Audit preset menghitung input dari source (saat ini dihitung dari source), bukan angka 184/185 yang di-hardcode.
- `Tests/CheckGraphifyFreshness.ps1` menandai peta Graphify stale; panggil dari `compile_mt5.cmd`.
- Test unit: simetri geometri BUY/SELL, `ClassifyFibLevel` demand dan supply, emergency 4R, classifier data-gap.

- 依 `Presets/BACKTEST_RUNBOOK.md` 串行执行八阶段回测。预设为 `Presets/YANSTD_RT_01` 至 `08`，细节见 `Presets/REAL_TICK_BACKTEST_V444.md`。依次进行 2022Q4 冒烟测试、2010–2022 开发训练、2023–2024 基线验证、同期 Brain 验证、2010–2024 最终训练、2025–2026 留出基线、同期留出 Brain、同期 Brain 压力测试。
  `.set` 仅保存 EA 输入。测试器手动选 XAUUSD.FXSPREAD M3、真实 tick、入金 10000、杠杆 1:2000。第八阶段延迟 500 ms，其余为 0。日亏损和净值熔断设为 0，单笔风险 1%，总风险 3%，使用结构退出。各阶段只调整 Magic 和 Brain/Learn/Strict，无独立部署文件。
- 重启 EA 或终端后，按顺序恢复目标：方向有效的券商或跟踪 TP（`PERSISTED`）、最新对向 MSNR（`RECALCULATED_MSNR`）、已确认的 M15 摆动点（`M15_SWING`）、应急 4R（`EMERGENCY_RR`）。日志记录 `TARGET_SOURCE=...`。
- 市价入场及挂单成交均须使用当时 `PlanStructuralTP` 返回的目标来源，避免写死为 `RECALCULATED_MSNR`。
- 自动入场的 `GenerateSignal()` 在非可视测试器中每根 M3 运行一次，实盘最多每秒一次。出现新 M3、POI 修订或挂单变化时可立即运行。面板信号卡每秒或每根 M3 可用 `mutateState=false` 刷新，不调用 `MarkGenerateSignalRan()`。
- `InpUseMinimumRRRGate` 默认关闭，在 `EXIT_STRUCTURAL_POI` 模式下不作为入场拒绝条件。模式 0 的结构盈亏比仅把评级从 S 或 A 提升至 S+ 或 A+，手数保持 2.00 倍。v4.47.4 至 v4.47.7 曾提高至 2.25 倍，v4.47.8 恢复 2.00 倍，见第 47 节。
- 使用 `SymbolInfoSessionTrade()` 区分意外数据缺口（`UNEXPECTED_DATA_GAP`）、正常休市（`NORMAL_SESSION_BREAK`）、周末或节假日（`WEEKEND_OR_HOLIDAY`）。
- 成交后由 `RecalcTrackFromFill` 用实际成交价重算初始风险、目标距离、分批退出及 Brain 归因。
- 预设审计从源码统计输入项，避免写死为 184 或 185。
- `Tests/CheckGraphifyFreshness.ps1` 检测 Graphify 地图是否过时，由 `compile_mt5.cmd` 调用。
- 单元测试覆盖 BUY/SELL 几何对称、需求和供给区的 `ClassifyFibLevel`、应急 4R 及数据缺口分类。

## 35. v4.46 — Perbaikan setelah audit 8 tahap

### 中文 · 35. v4.46 八阶段审计后的修复

- Filter jam: default **baru** (live / LIVE_BT / EXP mode 1–2 / input `YANSTD.mq5`) = `TIME_FILTER_ROLLOVER_HOLE` blok **20–23 UTC** (03:00–06:00 WIB). `YANSTD_RT_01`–`08` sekarang juga HOLE 20–23 UTC (sama live/EXP). Tes 01–08 yang sudah jalan dulu memakai WINDOW. Jumat cutoff 15 UTC dan block 2 jam buka Minggu tetap.
- SL: `InpUseATRStopBounds` memakai ATR min/max (0,35–2,50×) pada market dan limit. `InpMinSLPips`/`InpMaxSLPips` default **0 = off**; `SignalEngine::Init` tidak mengubah 0 menjadi 30/60. Semua `.set` aktif 0/0 + ATR on.
- `RoundLotToStep(<=0)` = `0.0`. `LastSundayOfMonth` / `IsUSDST` di `Defines.mqh` (dipakai NewsFilter + SessionManager). Parser comment bucket: `_B` lalu `SMC_B`. Komentar `OnTick`: `GAP_PAUSE` menahan entry.
- `InpAsiaSessionSizeMult` dihapus. `InpNarrowSLPolicy` / `InpWideSLPolicy` legacy tidak dibaca. Dashboard sinyal memakai `ShouldRunGenerateSignal()` tanpa `MarkGenerateSignalRan()`.
- Unexpected gap: `InpPauseBarsAfterUnexpectedGap` (default 4 bar M3) menahan entry baru. Weekend/session break tidak pause.
- Time-invalidation di kode dan `.set` v4.46: 16 bar M5 / 0.7R / 0.35 ATR.
- Brain overlay 0.50x hanya evidence >= 10 dan ExpR < -0.10.
- Event journal tester: `InpBrainEventJournalInTester` (default off; jangan nyala di train panjang).
- FINAL: varian + grade dari track + comment `SMC_T…G…` di depan. Jeda gap funnel = `GAP_PAUSE`, bukan `TIME_FILTER`.
- Journal dijaga: Friday close tidak print tiap tick; `TIME_INV` max 60 detik/tiket; `redundant_modify` tidak di-print, counter per bar M3.
- Semua `.set` aktif = **190+ input** (`InpSetupMode` ikut). `YANSTD_RT_01`–`08`: jam HOLE 20–23 UTC, mode HYBRID. Live / LIVE_BT / EXP_MODE1 / EXP_MODE2: jam HOLE 20–23 UTC. `YANSTD_EXP_HOURS_ROLLOVER.set` tetap file eksperimen hole lama (magic 8889460).
- Komentar entry memakai parameter `isMatrix`; fill pending dikenali lewat `setupFromComment`. Keduanya wajib tetap compile-safe karena dipakai untuk atribusi varian/grade/Brain.
- Gap intraday Jumat tidak otomatis dianggap weekend. `SymbolSessionOpenAt()` memeriksa sesi hari aktif serta bagian overnight dari hari sebelumnya. Pause 4 berarti empat bar M3 penuh setelah gap.
- Structural RR memakai `abs(target-entry)/abs(entry-SL aktual)` dan hanya telemetry. ATR SL wajib memenuhi `0 < min multiplier < max multiplier`.
- Recovery memilih target sekali dengan urutan §34; server TP dan partial +80 pip diturunkan dari target final yang sama.
- Rebuild dashboard/history memakai binary search untuk position identifier terurut dan fallback linear untuk history broker nonmonoton.
- `Tests/CheckGraphifyFreshness.ps1` memeriksa hash source dan fingerprint review `GRAPH_REPORT.md`. Unit test gap mencakup input invalid, intraday Jumat, weekend, dan penutupan multi-hari.

- 实盘、LIVE_BT、EXP 模式 1–2 和 `YANSTD.mq5` 输入采用新的默认时段过滤 `TIME_FILTER_ROLLOVER_HOLE`，屏蔽 UTC 20:00–23:00（印度尼西亚西部时间 03:00–06:00）。`YANSTD_RT_01` 至 `08` 也改为同一 HOLE。此前已经完成的 01–08 使用 WINDOW。周五 UTC 15:00 截止及周日开盘两小时禁入维持原设定。
- 启用 `InpUseATRStopBounds` 时，市价与限价路径的止损使用 0.35–2.50 倍 ATR。`InpMinSLPips` 和 `InpMaxSLPips` 默认 0，表示关闭 pip 边界。`SignalEngine::Init` 不把 0 改成 30/60。所有当时有效的预设均为 0/0 且开启 ATR 边界。
- `RoundLotToStep(<=0)` 返回 `0.0`。NewsFilter 和 SessionManager 共用 `Defines.mqh` 中的 `LastSundayOfMonth` 及 `IsUSDST`。分组注释解析先找 `_B`，再找 `SMC_B`。`OnTick` 注释明确 `GAP_PAUSE` 会暂停入场。
- 已删除 `InpAsiaSessionSizeMult`，不再读取旧 `InpNarrowSLPolicy` 和 `InpWideSLPolicy`。信号面板使用 `ShouldRunGenerateSignal()`，不调用 `MarkGenerateSignalRan()`。
- 意外缺口后，`InpPauseBarsAfterUnexpectedGap` 暂停新入场，默认四根 M3。周末及常规休市不触发暂停。
- v4.46 源码和预设的时间失效采用 16 根 M5、0.7R 和 0.35 ATR。
- Brain 的 0.50 倍风险调整只在证据达到 10 且 ExpR 低于 −0.10 时应用。
- 测试器的事件日志使用 `InpBrainEventJournalInTester`，默认关闭。原文要求长期训练时不要打开。
- 最终总结从跟踪数据及注释开头的 `SMC_T…G…` 取得变体和评级。缺口暂停在漏斗中标为 `GAP_PAUSE`。
- 控制日志量。周五平仓避免逐 tick 打印，`TIME_INV` 每个 ticket 最多每 60 秒打印一次。`redundant_modify` 不逐条打印，按 M3 K 线计数。
- 所有有效预设为 190 项以上输入，含 `InpSetupMode`。`YANSTD_RT_01` 至 `08` 均使用 UTC 20:00–23:00 禁入窗口及 HYBRID 模式。实盘、LIVE_BT、EXP_MODE1/2 也用同一禁入窗口。`YANSTD_EXP_HOURS_ROLLOVER.set` 保留为 Magic 8889460 的旧实验文件。
- 入场注释使用 `isMatrix` 参数，挂单成交通过 `setupFromComment` 识别。两者用于变体、评级和 Brain 归因，修改后须保证能够编译。
- 周五日内缺口不直接归为周末。`SymbolSessionOpenAt()` 检查当日交易时段及前一天跨夜时段。暂停 4 根指缺口后的四根完整 M3。
- 结构盈亏比按 `abs(target-entry)/abs(entry-实际SL)` 计算，仅用于遥测。ATR 止损必须满足 `0 < 最小乘数 < 最大乘数`。
- 恢复只按第 34 节顺序选一次目标，服务器 TP 与盈利 80 pip 的分批退出均从同一最终目标推导。
- 重建面板或历史时，对有序仓位标识使用二分搜索，对非单调的券商历史回退线性搜索。
- `Tests/CheckGraphifyFreshness.ps1` 核查源码哈希及 `GRAPH_REPORT.md` 的审查指纹。缺口单测涵盖无效输入、周五日内缺口、周末和跨多日休市。

## 36. v4.46 — Minor cleanup pasca-review

### 中文 · 36. v4.46 审查后的清理

Tiga temuan non-blocking, tidak mengubah perilaku runtime:

三项非阻塞问题，均不改变运行行为。

- Deinit `YANSTD.mq5`: dead call `ObjectsDeleteAll(0, "OKX_UI_")` dihapus (literal tidak pernah match — makro `OKX_UI_PREFIX` di `GUI/ControlPanel.mqh` sudah bernilai `"YANSTD_UI_"`, sisa rebranding tema lama). Cleanup objek tetap berjalan lewat baris `"YANSTD_UI_"` yang sudah ada.
- `YANSTD.mq5` sekitar baris 573: cast magic number disamakan ke pola dominan `PositionGetInteger(POSITION_MAGIC) != (long)InpMagicNumber` (sebelumnya satu titik memakai `(ulong)PositionGetInteger(...) != InpMagicNumber`). Konsistensi gaya saja, tidak ada perubahan hasil.
- `Modules/OrderManager.mqh::ClosePositionWithRetry`: ditambah komentar pada pengecekan `TradeResultOK()` ganda setelah `PositionClose()` — menjelaskan bahwa ini menangani edge-case retcode OK meski `PositionClose()` return `false` (diverifikasi ulang via `PositionSelectByTicket`), bukan duplikasi yang bisa disederhanakan.

- 删除 `YANSTD.mq5` 反初始化中的无效调用 `ObjectsDeleteAll(0, "OKX_UI_")`。主题更名后，`GUI/ControlPanel.mqh` 的 `OKX_UI_PREFIX` 已改为 `YANSTD_UI_`，旧前缀不再匹配对象。现有 `YANSTD_UI_` 清理仍生效。
- 主程序约第 573 行统一用 `PositionGetInteger(POSITION_MAGIC) != (long)InpMagicNumber` 比较 Magic，替换个别无符号转换，行为相同。
- 在 `ClosePositionWithRetry` 的双重 `TradeResultOK()` 检查旁补充注释。`PositionClose()` 返回 false 时，结果码仍可能是 OK，须再用 `PositionSelectByTicket` 核对，因此保留检查。

## 37. v4.47 — Structured code audit: CRITICAL + HIGH + MEDIUM + LOW fixes & Compile Verification (2026-09-11)

### 中文 · 37. v4.47 分级源码审计与编译验证（2026-09-11）

Audit 6-subagen paralel terhadap 19 berkas sumber. 20 temuan (3 Critical / 7 High / 3 Medium / 6 Low + pembersihan dead code) tuntas diperbaiki dan lolos kompilasi bersih (0 errors, 0 warnings). Detail per item ada di `CHANGELOG.md` v4.47.

六个代理并行审计了 19 份源码。共完成 20 项，包括 3 项严重、7 项高、3 项中、6 项低以及死代码清理，编译为 0 错误、0 警告。逐项记录见 `CHANGELOG.md` 的 v4.47。

### Perubahan konvensi/arsitektur yang perlu diikuti maintainer:

#### 中文 · 维护约定

1. **Destruktor POI wajib cleanup objek chart.** `~CSignalEngine()` kini iterasi `m_poiCount` dan menghapus 4 objek per slot (`objName`, `objName+"_LBL"`, `fvgObjName`, `fvgObjName+"_LBL"`). Pola ini **wajib dipertahankan** jika menambah jenis objek chart baru di `AddPOI`.

1. **POI 析构须清理图表对象。** `~CSignalEngine()` 遍历 `m_poiCount`，每槽删除 `objName`、`objName+"_LBL"`、`fvgObjName`、`fvgObjName+"_LBL"`。在 `AddPOI` 增加对象类型时要同步清理。

2. **`SPositionInfo` inisialisasi wajib total.** `FillPositionByTicket` kini menjamin semua field ter-assign: `info.type = info.posType` (alias backward-compat), `info.entryType = ENTRY_TYPE_OB_15`, `info.setupGrade = GRADE_D` (default konservatif pada jalur untracked). **Jangan tambah field ke `SPositionInfo` tanpa menambahkan inisialisasi di kedua jalur** (tracked path baris ~1645 dan untracked path baris ~1718).

2. **完整初始化 `SPositionInfo`。** `FillPositionByTicket` 为每个字段赋值，包括兼容别名 `info.type = info.posType`，未跟踪路径保守回退为 `info.entryType = ENTRY_TYPE_OB_15`、`info.setupGrade = GRADE_D`。新增字段须覆盖约 1645 行的已跟踪路径及约 1718 行的未跟踪路径。

3. **`CheckAndExecuteTP1` kini memvalidasi remainder.** Logika: jika `pos.lots - closeLot < minLot`, lakukan full close alih-alih partial (mirror persis `CheckAndExecuteTP2` baris 133). **Konvensi: setiap partial close baru wajib memeriksa remainder vs `SYMBOL_VOLUME_MIN`.**

3. **TP1 检查剩余手数。** `pos.lots - closeLot < minLot` 时全部平仓，与约第 133 行的 `CheckAndExecuteTP2` 一致。新增分批退出必须用 `SYMBOL_VOLUME_MIN` 检查剩余量。

4. **`ApplyServerTP` kini memakai retry loop.** Sama dengan `SafeModifySL`: `m_maxRetryAttempts` + `RetryBackoff` + `IsTransientTradeRetcode`. **Konvensi: setiap method baru yang memanggil `PositionModify` atau `OrderSend` wajib memakai pola retry yang sama.**

4. **`ApplyServerTP` 增加重试。** 与 `SafeModifySL` 同用 `m_maxRetryAttempts`、`RetryBackoff` 和 `IsTransientTradeRetcode`。调用 `PositionModify` 或 `OrderSend` 的新方法应沿用。

5. **Milestone lock kini memakai broker distance check.** `CheckMilestoneLock` menghitung `brokerDist = MathMax(stopsLvl, freezeLvl) * point + spread + 2 * tickSize` dan clamp `newSL` agar tidak terlalu dekat dengan harga, persis seperti `ExecuteBEP`. **Konvensi: setiap SL modification wajib memperhitungkan broker stops/freeze level.**

5. **里程碑锁盈检查券商距离。** `CheckMilestoneLock` 与 `ExecuteBEP` 一样计算 `brokerDist = MathMax(stopsLvl, freezeLvl) * point + spread + 2 * tickSize`，并限制 `newSL`。所有止损修改都须考虑 stops/freeze level。

6. **POI object naming memakai monotonic counter.** `m_poiObjSeq` (member `long`, init 0) menggantikan `m_poiCount` dalam `uniqueId` objek chart. `m_poiCount` berfluktuasi karena eviction; `m_poiObjSeq` hanya naik. **Jangan gunakan `m_poiCount` untuk penamaan objek.**

6. **用单调序号命名 POI 图形。** 初始为 0 的 `long` 成员 `m_poiObjSeq` 替代 `m_poiCount` 生成 `uniqueId`，因为后者随淘汰波动。

7. **M3 FVG decoupled dari OB_45 gate.** `displacementCreatesFVG` dihapus dari syarat wajib `OB_45` (BUY baris ~1778, SELL baris ~2113). FVG tetap ada sebagai enhancement opsional yang menghasilkan `ENTRY_TYPE_FVG_50` jika valid. **Perubahan ini meningkatkan jumlah entry OB_45 — wajib divalidasi via backtest.**

7. **M3 的 `OB_45` 不再强制位移 FVG。** 从 BUY（约 1778 行）与 SELL（约 2113 行）中移除 `displacementCreatesFVG` 条件。有效 FVG 仍可生成 `ENTRY_TYPE_FVG_50`。需通过回测验证新增的 OB_45 入场。

8. **`LOT_STATUS_CLAMP` kini cek `rawLot` bukan `rounded`.** `rounded` selalu `>= minLot` karena `EnforceBrokerMinLot` di dalam `RoundLotToStep`. Warning sekarang aktif saat risiko yang dihitung lebih kecil dari minimum broker.

8. **`LOT_STATUS_CLAMP` 改查 `rawLot`。** `RoundLotToStep` 内的 `EnforceBrokerMinLot` 保证 `rounded >= minLot`，只有检查原值才能在算出手数低于券商下限时警告。

9. **ArrayResize `reserve_size = 512`** di `UpdateStatsFromHistory` untuk 9 array paralel. Konvensi: selalu pakai `reserve_size` pada `ArrayResize` di dalam loop yang ukurannya tidak diketahui di muka.

9. **为九个并行数组预留空间。** `UpdateStatsFromHistory` 的 `ArrayResize` 使用 `reserve_size = 512`。循环中若未知最终大小，调用 `ArrayResize` 应指定预留容量。

10. **`StatsDashboard.mqh` compile fix:** redefinisi `int rx` dihapus. Variabel cukup di-reassign tanpa deklarasi ulang.

10. **修复面板编译。** `StatsDashboard.mqh` 重复声明 `int rx` 的位置改为仅赋值。

11. **`MSNREngine.mqh` early exit buffer full:** ditambahkan pemeriksaan `if(m_count >= 200) break;` pada semua loop pembentukan zona (`CommitKeyLevel`, `ScanKeyLevels`, `ScanQML`, `ScanKingSNRTF`). Menghilangkan overhead O(N) yang sia-sia saat kapasitas zona sudah penuh tanpa mengubah determinisme per-bar M15.

11. **区域缓冲满后提前结束。** `CommitKeyLevel`、`ScanKeyLevels`、`ScanQML`、`ScanKingSNRTF` 的区域生成循环增加 `if(m_count >= 200) break;`，省去无效的 O(N) 遍历，保持 M15 每根 K 线的确定性。

12. **`OrderManager.mqh` state delta check:** `UpdateTrackState()` kini membandingkan seluruh field signifikan posisi (`stateChanged`) sebelum memanggil `SaveTracks()`. Mencegah penulisan file biner ke disk secara berulang pada tick yang tidak mengalami perubahan state.

12. **持仓状态改变才写盘。** `UpdateTrackState()` 先比较全部关键字段，用 `stateChanged` 决定是否调用 `SaveTracks()`，避免无变化的 tick 重复写二进制文件。

13. **`TrailingStop.mqh` swing equality relaxation:** perbandingan pivot swing low/high dilonggarkan ke `>` dan `<` (strictly greater/less). Mengakui candle kembar / double bottom / double top sebagai titik pivot terkonfirmasi untuk trailing stop runner.

13. **追踪止损承认相等枢轴。** `TrailingStop.mqh` 用严格的 `>` 和 `<` 比较，使同价 K 线、双底或双顶可成为已确认的追踪枢轴。

14. **`NewsFilter.mqh` hour-aware DST fallback:** fallback transisi DST Eropa saat `m_session == NULL` kini memeriksa jam transisi, selaras penuh dengan `SessionManager`.

14. **新闻夏令时回退精确到小时。** `m_session == NULL` 时，`NewsFilter.mqh` 也核对欧洲夏令时切换小时，与 `SessionManager` 一致。

15. **`FVGValidator.mqh` default `maxBarAge`:** nilai `<= 0` kini mengembalikan default 36 bukannya dipaksa menjadi 1 bar.

15. **FVG 默认最大年龄。** `FVGValidator.mqh` 的 `maxBarAge <= 0` 时取默认 36，旧行为强制为 1 根。

16. **`YANSTD.mq5` input & parsing hygiene:** input legacy `InpNarrowSLPolicy` / `InpWideSLPolicy` dibersihkan dari deklarasi EA dan validasi parameter. Parsing komentar entry `ParseEntryComment` modular tanpa coupling `else if`.

16. **整理输入和注释解析。** 从 `YANSTD.mq5` 的输入声明及校验删除旧 `InpNarrowSLPolicy` 和 `InpWideSLPolicy`。将入场注释解析集中到 `ParseEntryComment`，解除 `else if` 耦合。

17. **`ApplyM3StructureProtection` pivot symmetry:** perbandingan pivot dilonggarkan ke `>` dan `<` agar double bottom/top diakui sebagai struktur valid.

17. **M3 结构保护对称识别枢轴。** `ApplyM3StructureProtection` 使用 `>` 和 `<`，承认双底与双顶。

18. **`MSNREngine.mqh` public `GetKingSNRBias()`:** method dipindahkan ke section `public:` agar dapat diakses langsung oleh modul eksternal seperti `CSignalEngine` (`SignalEngine.mqh:1462`) tanpa compiler error hak akses.

18. **公开 `GetKingSNRBias()`。** 移到 `MSNREngine.mqh` 的 `public:` 区，允许 `CSignalEngine` 等外部模块直接调用，原文定位为 `SignalEngine.mqh:1462`。

### Status Audit:
- Seluruh temuan yang dapat diperbaiki (3 Critical, 7 High, 3 Medium, 6 Low) dan pembersihan dead code internal telah **100% selesai**.
- Public getter API di `SignalEngine` dan `MSNREngine` tetap dipertahankan untuk integritas antarmuka modul.
- **Kompilasi MetaEditor64 terverifikasi bersih:** 0 errors, 0 warnings, biner `YANSTD.ex5` (593 KB) berhasil digenerate.
- **Preset Full:** 12 file di `Presets/`: `YANSTD_HYBRID_*`, `YANSTD_SMC_SOFTMSNR_*`, `YANSTD_MSNR_SOFTSMC_*` × LIVE/BT × MEDIUM/HIGH. Input EA **195** setelah audit lanjutan (§38).

#### 中文 · 审计状态

- 严重、高、中、低级问题及内部死代码均已处理。
- `SignalEngine` 和 `MSNREngine` 的公开读取 API 保留，以维持模块接口。
- MetaEditor64 编译为 0 错误、0 警告，生成 593 KB 的 `YANSTD.ex5`。
- `Presets/` 有 12 个完整预设，由 HYBRID、SMC_SOFTMSNR、MSNR_SOFTSMC 三组分别组合 LIVE/BT 与 MEDIUM/HIGH。第 38 节后共有 195 项输入。

## 38. v4.47 — Audit lanjutan laporan SMC/MSNR

### 中文 · 38. v4.47 SMC/MSNR 后续审计

Diterapkan dari list H/M/L laporan audit (bukan scope “belum diaudit”). Detail baris: `CHANGELOG.md` bagian *Audit lanjutan laporan SMC/MSNR*.

由审计报告 H/M/L 清单落实。具体改动位置见 `CHANGELOG.md` 的 SMC/MSNR 后续审计。

| Item | Perilaku di kode |
|---|---|
| Impulse FVG = Layer-2 OB | `InpFVGImpulseBodyRatio` ke `CSMCLayerM15`. Clamp 0.50–0.95. |
| Umur OB | `InpMaxOBBarAge=0` = tanpa batas. `>0` = cap bar M15 di `AddZone` untuk OB saja. FVG tetap `InpMaxFVGBarAge`. |
| ADX | Soft default. Hard Mode 0 hanya `InpADXHardGateOnMode0`. +DI/−DI soft ±5. |
| OTE dealing range | Satu leg (`PairFormationSwingLeg`). Tanpa pasangan valid → OTE zona `false`. |
| King SNR | Sweep hanya jika level swing/equal tervalidasi. |
| OB base color | `InpOBRequireOppositeColor=false` (klasik opposite color opt-in). |
| Prior structure OB | Window 12 bar mulai `i+3` (base candle tidak ikut). |
| Fractal | `IsFractalPivot` di `Defines.mqh`. |
| OrderSend | `OpenBuy`/`OpenSell` menolak SL/TP salah sisi. |
| Skor 0.705 | `msnrScore` naik jika midpoint zona dekat 0.705 di dalam band OTE. |

| 项目 | 实现 |
|---|---|
| 第二层 OB 的 FVG 推动条件 | 将 `InpFVGImpulseBodyRatio` 传入 `CSMCLayerM15`，限制为 0.50–0.95 |
| OB 年龄 | `InpMaxOBBarAge=0` 无上限，正值仅对 `AddZone` 的 OB 限制 M15 根数，FVG 仍用 `InpMaxFVGBarAge` |
| ADX | 默认软评分，模式 0 的硬限制须启用 `InpADXHardGateOnMode0`，+DI/−DI 软调整 ±5 |
| OTE 交易区间 | 用 `PairFormationSwingLeg` 选择单个推动段，无法配对时区域 OTE 为 false |
| King SNR | 仅在摆动或等价位得到验证时检查扫荡 |
| OB 基础 K 线颜色 | 默认 `InpOBRequireOppositeColor=false`，可选择传统反色要求 |
| OB 前置结构 | 从 `i+3` 回看 12 根，不包括基础 K 线 |
| 分形 | `Defines.mqh` 的 `IsFractalPivot` |
| 发单 | `OpenBuy` 和 `OpenSell` 拒绝位置方向错误的 SL/TP |
| 0.705 加分 | OTE 内中点接近 0.705 时提高 `msnrScore` |

Input baru (default tidak mengubah backtest lama): `InpADXHardGateOnMode0=false`, `InpMaxOBBarAge=0`, `InpOBRequireOppositeColor=false`.

新输入默认值为 `InpADXHardGateOnMode0=false`、`InpMaxOBBarAge=0` 和 `InpOBRequireOppositeColor=false`，维持旧回测默认行为。

## 39. v4.47.1 — Freshness/touch-count diselaraskan dengan retest manual MSNR & SMC

### 中文 · 39. v4.47.1 使新鲜度和触碰计数符合 MSNR/SMC 回踩口径

Dari audit eksternal terpisah (bukan bagian dari 6-subagen §37/§38 di atas). Hanya item ini yang sudah ditambal dari laporan audit tersebut — item H1/H2/H3/H4/M3/M5/L1/L2 dari laporan yang sama ditambal di §40 (v4.47.2). M1 (far OTE = 0.786) dan M2 (QML breakout close-based) ditambal di §41 (v4.47.3).

这一项来自独立外部审计。该报告的 H1/H2/H3/H4/M3/M5/L1/L2 在第 40 节修复，M1（OTE 远端 0.786）和 M2（QML 收盘突破）见第 41 节。

**Masalah lama:** status Freshness (`MSNR_VIRGIN` → `MSNR_SINGLE_TOUCH` → `MSNR_PARTIAL`) dan `touchCount` Layer-2 SMC (OB/FVG) dihitung dari sekadar wick candle yang overlap dengan zona (`inside && !wasInside`), tanpa peduli bagaimana candle itu close. Candle yang wick masuk lalu ditolak (close kembali keluar) dihitung sama dengan candle yang benar-benar menembus — padahal secara praktik trading manual, keduanya punya arti berbeda: yang pertama adalah retest yang valid (level "dihormati"), yang kedua adalah percobaan break (biasanya sudah berujung mitigasi lewat counter invalidasi terpisah).

**旧问题。** MSNR 新鲜度 `MSNR_VIRGIN → MSNR_SINGLE_TOUCH → MSNR_PARTIAL`、第二层 OB/FVG 的 `touchCount` 只查影线与区域是否首次重叠（`inside && !wasInside`），忽略收盘。影线入区又被拒回属于守位回踩，而实际跌破或涨破是突破尝试，通常由另一套失效计数处理。

**Perbaikan:** fungsi baru `IsZoneHeldTouch(isDemand, candle, zTop, zBot)` di `Defines.mqh` — touch hanya dihitung kalau `close` candle kembali di sisi yang menghormati level (`close >= zBot` untuk demand/support, `close <= zTop` untuk supply/resistance).

**修复。** `Defines.mqh` 增加 `IsZoneHeldTouch(isDemand, candle, zTop, zBot)`。只有收盘仍守住区域边界才累计触碰。需求或支撑要求 `close >= zBot`，供给或阻力要求 `close <= zTop`。

| Modul | Titik yang diubah |
|---|---|
| `MSNREngine.mqh` | `CommitKeyLevel` (level normal + level ter-flip SBR/RBS), `ScanQML` (QML_BUY & QML_SELL), King SNR (King Support & King Resistance) — 6 titik `touches`/`flipTouches` |
| `SMCLayerM15.mqh` | FVG Bullish, OB Demand, FVG Bearish, OB Supply — 4 titik `touches`/`obTouches` |

| 模块 | 改动位置 |
|---|---|
| `MSNREngine.mqh` | `CommitKeyLevel` 的普通价位及 SBR/RBS 翻转价位、`ScanQML` 多空区域、King 支撑与阻力，共六处 `touches`/`flipTouches` |
| `SMCLayerM15.mqh` | 多头 FVG、需求 OB、空头 FVG、供给 OB，共四处 `touches`/`obTouches` |

Logika mitigasi/invalidasi penuh (`ZoneInvalidatedByClosedBars`, consecutive-close invalidation, FVG full-fill) **tidak diubah** — perubahan ini murni pada penghitungan touch untuk status Freshness/`touchCount`, bukan pada keputusan zona hidup/mati atau flip SBR/RBS.

完整缓解或失效检查仍由 `ZoneInvalidatedByClosedBars`、连续收盘及 FVG 完全回补逻辑负责。此次只影响新鲜度与 `touchCount`，不改变区域存续或 SBR/RBS 翻转。

## 40. v4.47.2 — Audit master list (H1–H4, M3, M5, L1, L2)

### 中文 · 40. v4.47.2 审计总表（H1–H4、M3、M5、L1、L2）

Patch di atas 4.47.1. Default input baru = nilai hardcoded lama, jadi backtest lama tidak bergeser hanya karena input baru muncul.

补丁基于 v4.47.1。新输入的默认值等于旧硬编码值，仅增加输入不会改变旧回测。

### 40.1 Definisi swing antar-layer (H2)

#### 中文 · 40.1 不同层的摆动定义（H2）

Ketiga layer **tidak** memakai satu angka wing yang sama, dan itu disengaja:

各层按用途分别设置枢轴两侧确认根数。

| Layer | Fungsi | Wing / depth | Input |
|---|---|---|---|
| QML + King SNR validasi pivot | `MSNREngine::ScanQML`, `IsSwingHigh/LowValidated` | default **2** | `InpStructureSwingWing` |
| FVG structure overlap | `FVGValidator` native TF + H1 | default **3** | `InpFVGSwingWingLTF` |
| FVG structure overlap H4 | `FVGValidator` H4 | default **2** | `InpFVGSwingWingHTF` |
| ZigZag BOS/CHoCH | `CZigZagEngine` `halfD = max(2, depth/2)` | M15 depth 12 → 6; M5 8 → 4; M3 5 → 2 | `inp_m15_depth` / `inp_m5_depth` / `inp_m3_depth` |

| 层 | 函数 | 翼宽或深度 | 输入 |
|---|---|---|---|
| QML 与 King SNR 枢轴验证 | `MSNREngine::ScanQML`、`IsSwingHigh/LowValidated` | 默认 2 | `InpStructureSwingWing` |
| FVG 结构重叠 | `FVGValidator` 原周期及 H1 | 默认 3 | `InpFVGSwingWingLTF` |
| H4 FVG 结构重叠 | `FVGValidator` H4 | 默认 2 | `InpFVGSwingWingHTF` |
| ZigZag BOS/CHoCH | `CZigZagEngine` 的 `halfD = max(2, depth/2)` | M15 12→6、M5 8→4、M3 5→2 | `inp_m15_depth`、`inp_m5_depth`、`inp_m3_depth` |

ZigZag mengukur *skala struktur* per TF. QML butuh pivot lebih sensitif (shoulder kiri). FVG LTF memakai wing 3 supaya overlap struktur tidak terlalu berisik di M15. Jangan mengganti `halfD` ZigZag dengan `InpStructureSwingWing` tanpa keputusan desain terpisah.

ZigZag 按周期刻画不同尺度。QML 左肩需要较灵敏的枢轴。低周期 FVG 用 3 根以减少 M15 上的噪声。若要用 `InpStructureSwingWing` 替换 ZigZag 的 `halfD`，应作为单独的设计变更。

### 40.2 Overlap vs containment di `EvaluatePrimaryGate` (L2)

#### 中文 · 40.2 `EvaluatePrimaryGate` 的重叠与包含（L2）

`InpRequireM5ContainedInM15` **tidak** berlaku seragam ke semua jenis zona Layer-1.

`InpRequireM5ContainedInM15` 对不同类型的第一层区域采用不同规则。

Kode (`MSNREngine.mqh::EvaluatePrimaryGate`):

具体判断在 `MSNREngine.mqh::EvaluatePrimaryGate`。

- Jika `m_requireM5Contained && !zone.isKeyLevel` → **containment**: kotak area (M5/POI) harus `⊆` zona MSNR (slack 1 point untuk rounding). Ini jalur QML yang lebar.
- Selain itu (key level tipis A/V/OCL/SBR/RBS, atau toggle `false`) → **overlap** + toleransi `max(tolerancePips, DynamicProximityPips())`.

- 满足 `m_requireM5Contained && !zone.isKeyLevel` 时要求 M5/POI 框完整包含于 MSNR 区域，允许 1 point 取整误差，宽 QML 走此路径。
- A/V/OCL/SBR/RBS 等窄价位或开关关闭时，仅要求重叠，容差取 `max(tolerancePips, DynamicProximityPips())`。

Alasan: band A/V/OCL/SBR/RBS sering hanya beberapa pip. Memaksa containment membuat hampir semua OB M5 gagal gate. QML shoulder `±0.10 ATR` cukup lebar untuk menampung OB M5 di dalamnya, jadi containment masuk akal.

A/V/OCL/SBR/RBS 往往仅有几个 pip，完全包含会淘汰绝大多数 M5 OB。QML 肩部的 `±0.10 ATR` 足以容纳部分 M5 OB。

King SNR dilewati di loop ini (`isKingSNR continue`) — King tetap filter bias, bukan zona entry primary gate.

循环通过 `isKingSNR continue` 跳过 King SNR，由它单独过滤交易方向。

### 40.3 Guard eksekusi & fail-closed OTE

#### 中文 · 40.3 执行保护与 OTE 无效时拒绝

- `IsInOTEZone`: swing invalid (`high <= low`) = **bukan** di dalam OTE.
- `IsFractalPivot`: sayap kiri tidak boleh berakhir di bar 0.
- Entry baru ditolak (bukan di-shift) jika SL/TP < `max(StopsLevel, FreezeLevel) * point + spread`.

- `IsInOTEZone` 在摆动无效（`high <= low`）时返回不在 OTE。
- `IsFractalPivot` 的左翼不得终止于第 0 根。
- 新入场的 SL/TP 距离低于 `max(StopsLevel, FreezeLevel) * point + spread` 时直接拒绝，不平移价格。

## 41. v4.47.3 — M1 OTE 0.786 + M2 QML close confirmation

### 中文 · 41. v4.47.3：M1 OTE 0.786 与 M2 QML 收盘确认

Keputusan desain dari audit master list (maintainer pilih opsi 2 untuk keduanya). Ini aturan yang berlaku sekarang, bukan catatan sejarah saja.

维护者对审计总表中两项均选择方案 2，作为该版本的有效约定。

### M1 — far OTE = 0.786

#### 中文 · M1：OTE 远端为 0.786

| Item | Nilai berlaku |
|---|---|
| Window OTE ketat | midpoint zona di **0.618–0.786** jika `InpRequireZoneOTE=true` |
| Input | `InpMSNROTEFibMin=0.618`, `InpMSNROTEFibMax=0.786` |
| Klasifikasi Fib POI | jarak terdekat ke 0.618 / 0.705 / **0.786** (`FIB_LEVEL_790` = rasio 0.786) |
| Entry deep | `ENTRY_TYPE_FIB_790` diparkir di 0.786 dari dealing range |
| Chart | label `FIB 0.786` |
| Preset | semua `.set` `InpMSNROTEFibMax=0.786` |

| 项目 | 有效设置 |
|---|---|
| 严格 OTE 窗口 | 启用 `InpRequireZoneOTE=true` 时，区域中点位于 0.618–0.786 |
| 输入 | `InpMSNROTEFibMin=0.618`、`InpMSNROTEFibMax=0.786` |
| POI Fib 分类 | 选择最近的 0.618、0.705 或 0.786，`FIB_LEVEL_790` 代表 0.786 |
| 深回撤入场 | `ENTRY_TYPE_FIB_790` 挂在交易区间的 0.786 |
| 图表 | 标签为 `FIB 0.786` |
| 预设 | 所有 `.set` 设 `InpMSNROTEFibMax=0.786` |

Jangan rename token `FIB_790` / `ENTRY_TYPE_FIB_790` / whitelist `FIB_790` tanpa migrasi komentar order + brain bucket.

如需改名 `FIB_790`、`ENTRY_TYPE_FIB_790` 或白名单中的 `FIB_790`，须同时迁移订单注释及 Brain 分组。

File: `YANSTD.mq5`, `Modules/SignalEngine.mqh`, `Modules/MSNREngine.mqh`, `Modules/Defines.mqh`, `Presets/*.set`.

涉及 `YANSTD.mq5`、`Modules/SignalEngine.mqh`、`Modules/MSNREngine.mqh`、`Modules/Defines.mqh` 和 `Presets/*.set`。

### M2 — QML breakout close-based

#### 中文 · M2：QML 以收盘突破确认

`MSNREngine.mqh::ScanQML` (BUY dan SELL):

`MSNREngine.mqh::ScanQML` 的 BUY 和 SELL 均按以下流程。

1. Kumpulkan fractal pivot dengan `InpStructureSwingWing` (default 2).
2. Bentuk 4-titik tetap: BUY `LL → H → lower LL → swing high`; SELL `HH → L → higher HH → swing low`.
3. Shoulder vs ekstrem kedua tetap diuji dari **harga pivot** + `sigDist`.
4. Tembus first high/low **wajib close** pada bar `swingBars[j+2] - 1` … `swingBars[j+3]`:
   - BUY: `rates[cb].close > firstHigh + sigDist`
   - SELL: `rates[cb].close < firstLow - sigDist`
5. Zona tetap pita left shoulder `± 0.10 × ATR(M15,14)`.

1. 用 `InpStructureSwingWing` 收集分形枢轴，默认 2。
2. 多头按 `LL → H → 更低的 LL → 摆动高点`，空头按 `HH → L → 更高的 HH → 摆动低点`。
3. 肩部与第二个极点仍按枢轴价格及 `sigDist` 校验。
4. 在 `swingBars[j+2] - 1` 至 `swingBars[j+3]` 间查找收盘突破。BUY 要求 `rates[cb].close > firstHigh + sigDist`，SELL 要求 `rates[cb].close < firstLow - sigDist`。
5. 区域仍为左肩价 `± 0.10 × ATR(M15,14)`。

Wick pivot ke-4 yang menembus tanpa ada close di sisi itu **bukan** QML sah sejak v4.47.3. Ini menyamakan standar konfirmasi QML dengan BOS/CHoCH close-based di `SignalEngine.mqh`.

v4.47.3 起，仅第四个枢轴的影线越界、没有收盘确认时，QML 无效。这与 `SignalEngine.mqh` 的 BOS/CHoCH 收盘标准一致。

Mitigasi/touch setelah formasi QML (v4.47.4): jangan loop inline mundur dari bar 1. Pakai `ZoneInvalidatedByClosedBars` + `CountHeldTouchesAfter` (arah sama, tertua → terbaru, skip `time <= confirmTime`).

v4.47.4 起，QML 形成后的缓解与触碰不再从 bar 1 手写倒序扫描。改用 `ZoneInvalidatedByClosedBars` 和 `CountHeldTouchesAfter`，保持同一方向、从旧到新，并跳过 `time <= confirmTime`。

## 42. v4.47.4 — Freshness Mode 2, FVG fill, guard init

### 中文 · 42. v4.47.4 模式 2 新鲜度、FVG 回补与初始化保护

Aturan yang berlaku sekarang setelah audit ronde v4.47.3. Riwayat item: `CHANGELOG.md` 4.47.4. **H-2 = opsi 1 (saat itu):** S+/A+ lot 2.25x, S/A lot 2.00x (bukan pelaporan saja). Modul eksekusi yang belum diaudit (`OrderManager.mqh`, `SmartBrain.mqh`, `NewsFilter.mqh`, `PartialClose.mqh`) tidak diubah di rilis ini.

本节记录 v4.47.3 审计后的约定，详见 `CHANGELOG.md` 4.47.4。当时 H-2 采纳方案 1，S+/A+ 实际用 2.25 倍，S/A 用 2.00 倍。此次未改动尚未审计的 OrderManager、SmartBrain、NewsFilter 和 PartialClose 执行模块。

> **Dikoreksi di §47 (v4.47.8):** angka 2.25x untuk S+/A+ di bagian ini adalah riwayat v4.47.4–v4.47.7,
> **bukan** kontrak yang berlaku sekarang. Plafon final adalah 2.00x, sama dengan S/A — lihat tabel
> source-of-truth di §15.2 dan §47.

> **第 47 节修订（v4.47.8）。** 2.25 倍只在 v4.47.4–v4.47.7 使用。修订后的 S+/A+ 与 S/A 同为 2.00 倍上限，参见第 15.2、47 节。

### Grade & sizing

#### 中文 · 评级与仓位

| Item | Aturan berlaku |
|---|---|
| Mode 2 S+ | map premium + inOTE + King OK + `VIRGIN` → lot 2.00x *(sempat 2.25x, lihat catatan di atas)* |
| Mode 2 S | map premium + inOTE + King OK + `SINGLE_TOUCH` → lot 2.00x |
| Mode 2 A+ | map key + inOTE + King OK + `VIRGIN` → lot 2.00x *(sempat 2.25x, lihat catatan di atas)* |
| Mode 2 A | map key + inOTE + King OK + `SINGLE_TOUCH` → lot 2.00x |
| Mode 2 B | ada map tapi PARTIAL / tidak inOTE / King lawan → 1.00x |
| Mode 2 C / D | tidak ada map: C jika POI inOTE (0.50x), D jika tidak (tolak) |
| Mode 0 `+` | S+/A+ dari structural RR (`healthyR` ≥ 1.50 / `usableR` ≥ 1.20) — status saja, lot tetap 2.00x *(sempat 2.25x, lihat catatan di atas)* |
| B+ / C+ | lot sama dengan B / C (B+ = jalur terdegradasi Mode 0, bukan size-up) |
| Mode 1 | tetap S/A/B/D tanpa `+`; kontrak `hasMap` ⇒ premium/key |

| 项目 | 规则 |
|---|---|
| 模式 2 S+ | 高级地图区、处于 OTE、King SNR 同向且未触碰 → 2.00 倍（曾为 2.25） |
| 模式 2 S | 高级地图区、OTE、同向且仅触碰一次 → 2.00 倍 |
| 模式 2 A+ | 关键地图区、OTE、同向且未触碰 → 2.00 倍（曾为 2.25） |
| 模式 2 A | 关键地图区、OTE、同向且仅触碰一次 → 2.00 倍 |
| 模式 2 B | 有地图，但为部分缓解、不在 OTE 或 King SNR 逆向 → 1.00 倍 |
| 模式 2 C/D | 无地图时，POI 在 OTE 为 C（0.50 倍），否则为 D 并拒绝 |
| 模式 0 加号 | 结构盈亏比达到 healthyR ≥ 1.50 或 usableR ≥ 1.20 时为 S+/A+，只改变评级，手数仍 2.00 倍（曾为 2.25） |
| B+/C+ | 与 B/C 同手数，B+ 是模式 0 的降级路径 |
| 模式 1 | 仍用 S/A/B/D。hasMap 指高级区或关键区 |

`EvaluateSetupGrade()` wajib meneruskan `map.freshStatus` ke `ClassifySetupGradeSMCPrimary`.

`EvaluateSetupGrade()` 必须把 `map.freshStatus` 传给 `ClassifySetupGradeSMCPrimary`。

### FVG Layer-2 / validator

#### 中文 · 第二层 FVG 与验证器

> **Dikoreksi di §49 (v4.47.10):** baris "Soft filter: `fillRatio >= 0.80`" di bawah ini adalah
> riwayat v4.47.4–v4.47.9, **bukan** kontrak yang berlaku sekarang. Gerbang final adalah
> `fillRatio >= 0.50` (CE) di `FVGValidator.mqh` **dan** `SMCLayerM15.mqh` — lihat §49.

> **第 49 节修订（v4.47.10）。** `fillRatio >= 0.80` 只用于 v4.47.4–v4.47.9。最终 `FVGValidator.mqh` 和 `SMCLayerM15.mqh` 均以 CE 50%（`fillRatio >= 0.50`）为门槛。

- `FVGFillRatio`: 0 = belum masuk gap, 0.50 = CE, 1.0 = full fill. Bull diukur dari top gap ke bawah; bear dari bottom ke atas. Hanya closed bar setelah C3.
- Full fill (`>= 1.0`) tetap hard reject (zona tidak masuk buffer) — tapi sejak §49 tidak pernah tercapai lewat gerbang ini karena CE 50% sudah menutup lebih dulu.
- ~~Soft filter: `fillRatio >= 0.80` tidak lolos `CSMCLayerM15` dan `IsFVGValidFromRates`.~~ Digantikan `fillRatio >= 0.50` di §49.
- `SSMCM15_Zone.status`: `ZONE_FRESH` jika fill 0, `ZONE_PARTIAL` jika `0 < fill < 0.50` (zona dengan fill `>= 0.50` sekarang tidak pernah dibuat).
- `FindOverlap`: skor = `touchCount * 1000 + fillRatio * 200 + jarak pip` (FVG yang lebih termakan kalah dari yang lebih fresh) — tetap berlaku untuk kandidat yang lolos gerbang 0.50.

- `FVGFillRatio` 为 0 表示未入缺口，0.50 为 CE，1.0 为完全回补。多头从上缘向下计量，空头从下缘向上计量，只读取 C3 之后已收盘的 K 线。
- 完全回补仍属硬拒绝，区域不会进缓冲。第 49 节起已在 CE 50% 先拦截。
- 旧版 `CSMCLayerM15` 和 `IsFVGValidFromRates` 的 80% 软筛选已被 50% 门槛取代。
- `SSMCM15_Zone.status` 在回补为 0 时为 `ZONE_FRESH`，介于 0 和 0.50 时为 `ZONE_PARTIAL`。达到 0.50 后不创建区域。
- 对通过门槛的候选，`FindOverlap` 仍按 `touchCount * 1000 + fillRatio * 200 + pip 距离` 排序，更深回补的 FVG 排在更新鲜的区域后面。

### Init, buffer, lot, diagnostik

#### 中文 · 初始化、缓冲、仓位和诊断

- Desync `g_fvgVal.impulseBodyRatio` vs `g_msnr.GetLayer2MinDispBodyRatio()` (`> 0.0001`) → `OnInit` `INIT_PARAMETERS_INCORRECT`. Jangan lanjut trading.
- Kapasitas Layer-1 MSNR: `MSNR_MAX_ZONES` (200) di `Defines.mqh`. Jangan tulis literal `200` lagi di `MSNREngine.mqh`.
- Eviction `FindWorstZoneIndex` (SMC + MSNR): tidak ada cabang `isMitigated`. Scan membangun ulang buffer dari zona hidup saja.
- Lot: `NormalizeLotToBrokerLimits()` clamp min + max + step; `EnforceBrokerMinLot()` alias kompatibilitas.
- ADX funnel: lihat overlay `InpSetupMode` di atas. Soft penalty tidak menaikkan `REJECT_ADX_GUARD`.
- Eviction Layer-2: `FindWorstZoneIndex` = touch count → fill depth → oldest.
- ATR dinamis: `GetCachedATR` mengembalikan `0.0` bila handle/buffer gagal; caller memakai pip. Journal `⚠️ [YANSTD] ATR fallback active` sekali per bar TF sampai ATR hidup. Karakter sinyal bisa beda selama fallback.
- Lot-sizing end-to-end (`RiskCalculator.mqh`, `OrderManager.mqh`, `PartialClose.mqh`, `SmartBrain.mqh`, `ManageAutoLimitOrders` / `ResizeLotForMarketFill`) **belum** diaudit di v4.47.4 — ronde terpisah. Item lot clamp vs reject (`InpRejectBelowMinLot`) ditambah di §43 tanpa audit end-to-end penuh.

- `g_fvgVal.impulseBodyRatio` 和 `g_msnr.GetLayer2MinDispBodyRatio()` 相差大于 0.0001 时，`OnInit` 返回 `INIT_PARAMETERS_INCORRECT` 并停止交易。
- 第一层 MSNR 容量使用 `Defines.mqh` 的 `MSNR_MAX_ZONES`（200），避免在 `MSNREngine.mqh` 写死。
- SMC/MSNR 的 `FindWorstZoneIndex` 不设 `isMitigated` 分支，扫描仅用有效区重建缓冲。
- `NormalizeLotToBrokerLimits()` 处理最小值、最大值及步长，`EnforceBrokerMinLot()` 为兼容别名。
- ADX 漏斗按上文 `InpSetupMode` 规则，软扣分不增加 `REJECT_ADX_GUARD`。
- 第二层淘汰依次比较触碰次数、回补深度和区域年龄。
- `GetCachedATR` 在句柄或缓冲失败时返回 0，调用方回退至 pip。ATR 恢复前每根对应周期 K 线打印一次回退告警，期间信号特征可能不同。
- v4.47.4 未对 RiskCalculator、OrderManager、PartialClose、SmartBrain、`ManageAutoLimitOrders` 和 `ResizeLotForMarketFill` 做端到端仓位审计。第 43 节补充最小手数修正或拒绝开关，范围仍限于该项。

## 43. v4.47.5 — Audit listing v4.47.4 (fail-closed ADX, timer, alert, lot)

### 中文 · 43. v4.47.5：ADX 读取失败、计时器、提醒与手数

Aturan yang berlaku sekarang setelah menerapkan laporan audit `YANSTD_v4.47.4_Audit_Report.md`. Riwayat item: `CHANGELOG.md` 4.47.5.

本节是落实 `YANSTD_v4.47.4_Audit_Report.md` 后的约定，历史见 `CHANGELOG.md` 4.47.5。

File yang berubah di ronde ini: `YANSTD.mq5`, `Modules/Defines.mqh`, `Modules/RiskCalculator.mqh`, `Modules/FVGValidator.mqh`, `Modules/PartialClose.mqh`, `Modules/OrderManager.mqh`, `CHANGELOG.md`, `YANSTD_EA_SYSTEM_GUIDE.md`.

本轮改动了 `YANSTD.mq5`、Defines、RiskCalculator、FVGValidator、PartialClose、OrderManager，以及变更日志和系统指南。

| Item | Aturan berlaku |
|---|---|
| Baca indikator | `ReadIndicatorValueSafe(handle, buffer, shift, ok)` — `ok=false` = gagal handle/`CopyBuffer`, bukan nilai 0.0. `ReadIndicatorValue()` tetap wrapper lama (gagal → 0.0) untuk ATR/jalur lain |
| ADX hard gate | Mode 0 + `InpADXHardGateOnMode0`: gagal baca = `REJECT_ADX_GUARD` (fail-closed). Cache bar tidak maju sampai baca sukses |
| ADX soft | Gagal baca di-log sekali per bar lewat `WarnIndicatorReadFailed`. Bukan "tren kuat" diam-diam |
| OnTimer sinyal | Setelah `GenerateSignal(..., mutateState=false)` wajib `MarkGenerateSignalRan()` |
| Push alert table | `YANSTD_ALERT_TABLE_MAX` = 64; evict slot `sentAt` tertua |
| Lot < broker min | Default clamp (`InpRejectBelowMinLot=false`). `true` → lot 0 / `LOT_STATUS_INVALID` |
| Lot helper | `NormalizeLotForRisk()` = clamp penuh; `RoundLotToStep()` alias |
| Journal event | PartialClose / ExitPlan track memakai `LogMsg`, bukan `Print` mentah |
| FVG init warn | "Uninitialized config" maksimal sekali per 60 detik |

| 项目 | 规则 |
|---|---|
| 读取指标 | ReadIndicatorValueSafe(handle, buffer, shift, ok) 的 ok=false 表示句柄或 CopyBuffer 失败。旧 ReadIndicatorValue 在失败时仍返回 0.0，供 ATR 等旧路径使用 |
| ADX 硬门槛 | 模式 0 开启 InpADXHardGateOnMode0 时，读取失败记录 REJECT_ADX_GUARD。读成功才推进 K 线缓存 |
| ADX 软评分 | 每根 K 线通过 WarnIndicatorReadFailed 记录一次读取失败，避免误判为强趋势 |
| 计时器信号 | GenerateSignal(..., mutateState=false) 后必须调用 MarkGenerateSignalRan() |
| 推送表 | YANSTD_ALERT_TABLE_MAX 为 64，淘汰 sentAt 最早的槽 |
| 低于券商最小手数 | InpRejectBelowMinLot=false 时默认提高到下限，true 时返回 0 和 LOT_STATUS_INVALID |
| 仓位函数 | NormalizeLotForRisk() 完整限制，RoundLotToStep() 为别名 |
| 日志事件 | PartialClose 和 ExitPlan 跟踪路径用 LogMsg |
| FVG 初始化警告 | Uninitialized config 每 60 秒最多一次 |

## 44. v4.47.6 — Mode 2 SMC primary, MSNR soft overlay

### 中文 · 44. v4.47.6：模式 2 以 SMC 为主，MSNR 软叠加

Hanya `SETUP_SMC_PRIMARY`. Jangan terapkan ke Hybrid atau `SETUP_MSNR_PRIMARY`. Riwayat: `CHANGELOG.md` 4.47.6.

只适用于 `SETUP_SMC_PRIMARY`，不应用于 Hybrid 或 `SETUP_MSNR_PRIMARY`。历史见变更日志 4.47.6。

| Item | Aturan berlaku |
|---|---|
| Lahir POI | OB/FVG SMC tetap masuk buffer tanpa overlap MSNR |
| Bind map | `FindBestOverlappingMapZone` — overlap geometris, tanpa OTE / Layer-2. Gagal → index `-1`, POI tetap hidup |
| Bukan bind | Jangan panggil `EvaluatePrimaryGate` sebagai syarat Mode 2 (itu gerbang Hybrid) |
| Grade tanpa map | `mitigated=false`. C jika `poi.isOTE`, D jika bukan OTE |
| Grade dengan map | S+/S/A+/A/B dari `ClassifySetupGradeSMCPrimary` seperti semula |
| Limit | `EvaluateSetupGrade(..., bestPoiInOTE)` wajib |

| 项目 | 规则 |
|---|---|
| 创建 POI | SMC OB/FVG 即使与 MSNR 不重叠也进入缓冲 |
| 绑定地图 | FindBestOverlappingMapZone 仅检查几何重叠，不要求 OTE 或第二层。找不到时索引为 −1，POI 仍有效 |
| 隔离门槛 | EvaluatePrimaryGate 属 Hybrid，模式 2 不以它为条件 |
| 无地图评级 | mitigated=false，处于 OTE 为 C，否则 D |
| 有地图评级 | ClassifySetupGradeSMCPrimary 仍产生 S+/S/A+/A/B |
| 限价路径 | 必须调用 EvaluateSetupGrade(..., bestPoiInOTE) |

## 45. v4.47.7 — Overlay struktur di chart

### 中文 · 45. v4.47.7：图表结构叠加

`InpShowStructureLines=true` (default). Tidak memengaruhi sinyal.

`InpShowStructureLines=true` 为默认值，只影响显示。

| Objek | Isi |
|---|---|
| `YANSTD_STR_M15_*` | Pivot ZigZag M15: `HH`/`LH`/`HL`/`LL` di waktu candle swing |
| `YANSTD_STR_M3_*` | Pivot ZigZag M3, label sama |
| `YANSTD_M15_STRUCTURE_EVENT` | Event makro terakhir: BOS atau CHoCH di level break |
| `YANSTD_M15_SWING_H/L` | Garis likuiditas (sudah ada) |
| `YANSTD_M15_EQ` | Equilibrium 50% |

| 对象 | 内容 |
|---|---|
| YANSTD_STR_M15_* | M15 ZigZag 摆动 K 线上的 HH/LH/HL/LL 标签 |
| YANSTD_STR_M3_* | M3 ZigZag 枢轴，标签同上 |
| YANSTD_M15_STRUCTURE_EVENT | 在突破价位标注最近一次宏观 BOS 或 CHoCH |
| YANSTD_M15_SWING_H/L | 既有流动性线 |
| YANSTD_M15_EQ | 50% 均衡线 |

QML/SBR/RBS tetap di `YANSTD_MAP_MSNR_*` (`InpShowMSNRMap`).

QML/SBR/RBS 仍用 `YANSTD_MAP_MSNR_*`，由 `InpShowMSNRMap` 控制。

## 46. Preset v4.47.7

### 中文 · 46. v4.47.7 预设

File di `Presets/` di-generate ulang 2026-09-12. Load lewat Tester/Inputs.

`Presets/` 内文件于 2026-09-12 重新生成，从测试器的 Inputs 页加载。

| Mode | File utama |
|---|---|
| 0 Hybrid | `YANSTD_HYBRID_{BT,LIVE}_{MEDIUM,HIGH}.set` |
| 1 MSNR + soft SMC | `YANSTD_MSNR_SOFTSMC_{BT,LIVE}_{MEDIUM,HIGH}.set` |
| 2 SMC + soft MSNR | `YANSTD_SMC_SOFTMSNR_{BT,LIVE}_{MEDIUM,HIGH}.set` |

| 模式 | 主要文件 |
|---|---|
| 0 Hybrid | YANSTD_HYBRID_{BT,LIVE}_{MEDIUM,HIGH}.set |
| 1 MSNR 加 SMC 软叠加 | YANSTD_MSNR_SOFTSMC_{BT,LIVE}_{MEDIUM,HIGH}.set |
| 2 SMC 加 MSNR 软叠加 | YANSTD_SMC_SOFTMSNR_{BT,LIVE}_{MEDIUM,HIGH}.set |

MEDIUM: 1% / 5% daily. HIGH: 2% / 10% daily. Mode 1 `InpMinimumSoftScore=55`. Mode 2 `InpMaxEntryDistanceATR=2.50`.

MEDIUM 基础风险 1%、日风险 5%。HIGH 为 2% 和 10%。模式 1 设 `InpMinimumSoftScore=55`，模式 2 设 `InpMaxEntryDistanceATR=2.50`。

## 47. v4.47.8 — Kontrak sizing grade maksimum 2.00x (koreksi H-2)

### 中文 · 47. v4.47.8：评级仓位上限 2.00 倍（H-2 修正）

Perbaikan risiko wajib + dokumentasi tidak konsisten. Hybrid dan `SETUP_SMC_PRIMARY` paling
terdampak; `SETUP_MSNR_PRIMARY` tidak pernah menghasilkan rung `+` jadi tidak berubah. Riwayat:
`CHANGELOG.md` 4.47.8. Identitas: `YANSTD_VERSION = "4.47.8-HYBRID"`.

本轮修正强制风险约定及文档不一致。主要影响 Hybrid 和 `SETUP_SMC_PRIMARY`。`SETUP_MSNR_PRIMARY` 不产生带加号的评级，因此无变化。版本标识为 `YANSTD_VERSION = "4.47.8-HYBRID"`，详见变更日志 4.47.8。

**Masalah.** `Modules/Defines.mqh::SetupGradeLotMultiplier()` mengembalikan 2.25x untuk
`GRADE_S_PLUS`/`GRADE_A_PLUS` — 12.5% lebih tinggi dari kontrak S/A 2.00x yang sudah dinyatakan di
§1 (ringkasan sistem). Pada base risk 2%, S+/A+ jadi 4.5% sebelum cap agregat/overlay lain. §15.2,
§34, dan §42 ikut menyebut 2.25x, sehingga dokumen ini kontradiksi dengan dirinya sendiri.

**问题。** `SetupGradeLotMultiplier()` 对 `GRADE_S_PLUS`/`GRADE_A_PLUS` 返回 2.25 倍，比第 1 节所述 S/A 2.00 倍高 12.5%。基础风险 2% 时，应用总风险上限或 Brain 调整前，S+/A+ 风险可达 4.5%。第 15.2、34、42 节也曾写 2.25 倍，造成文档内部不一致。

**Kontrak final (menggantikan 2.25x yang sempat berlaku v4.47.4–v4.47.7):**

**最终约定取代 v4.47.4–v4.47.7 的 2.25 倍。**

| Grade | Multiplier |
|---|---|
| S+ / S / A+ / A | 2.00x |
| B+ / B | 1.00x |
| C+ / C | 0.50x |
| D+ / D | 0 (tolak) |

| 评级 | 乘数 |
|---|---|
| S+ / S / A+ / A | 2.00 倍 |
| B+ / B | 1.00 倍 |
| C+ / C | 0.50 倍 |
| D+ / D | 0（拒绝） |

Tanda `+` (Mode 0: `healthyR`/`usableR`; Mode 2: `VIRGIN` vs `SINGLE_TOUCH`) hanya menyimpan
kualitas/statistik setup — tidak pernah membentuk rung lot sendiri. Tabel §15.2 adalah source of
truth tunggal; `SetupGradeLotMultiplier()` wajib sinkron dengannya untuk seluruh 10 nilai
`ENUM_SETUP_GRADE`.

加号仅记录机会质量或统计信息。模式 0 来自 `healthyR` 或 `usableR`，模式 2 来自 `VIRGIN` 与 `SINGLE_TOUCH` 的差别。它不新增手数档。`SetupGradeLotMultiplier()` 的十种 `ENUM_SETUP_GRADE` 取值应与第 15.2 节表格一致；该节后续又记录 v4.48.0 的不同档位。

| Item | Aturan berlaku |
|---|---|
| `SetupGradeLotMultiplier()` | `GRADE_S_PLUS` dan `GRADE_A_PLUS` = 2.00 (turun dari 2.25) |
| `MaxSetupGradeLotMultiplier()` (baru) | Iterasi 10 enum grade, kembalikan multiplier maksimum — dipakai log startup, bukan angka hardcode terpisah |
| Startup log | `YANSTD.mq5::OnInit()` mencetak `[YANSTD SIZING]`: base risk (`InpRiskPercent`), grade multiplier maksimum, dan risk maksimum efektif per posisi sebelum cap agregat/Brain overlay |
| Unit test | `Tests/Test_SetupGradeLotMultiplier.mq5` (script baru) memeriksa seluruh 10 enum grade terhadap tabel di atas + `SetupGradeRejects()` |
| Preset | `Presets/SET - CLAUDE SONNET 5 HIGH/README.md`: baris `InpRiskPercent` / `InpMaxAggregateRiskPct` diperbarui dari "≈2.25%" ke "2.00%" |

| 项目 | 规则 |
|---|---|
| SetupGradeLotMultiplier() | GRADE_S_PLUS 和 GRADE_A_PLUS 由 2.25 降至 2.00 |
| 新增 MaxSetupGradeLotMultiplier() | 遍历十个枚举值取得最大乘数，启动日志共用该结果 |
| 启动日志 | OnInit 打印 [YANSTD SIZING]，含 InpRiskPercent、最大评级乘数及应用总上限或 Brain 之前的单仓最大风险 |
| 单元测试 | Tests/Test_SetupGradeLotMultiplier.mq5 覆盖十个枚举值及 SetupGradeRejects() |
| 预设说明 | Presets/SET - CLAUDE SONNET 5 HIGH/README.md 中 InpRiskPercent 和 InpMaxAggregateRiskPct 相关值由约 2.25% 改为 2.00% |

§1, §15.2, §34, dan §42 diselaraskan ke kontrak ini. §34 dan §42 tetap menyimpan catatan bahwa
2.25x pernah berlaku sah di v4.47.4 (keputusan maintainer saat itu) sampai dikoreksi di sini —
riwayat lengkap ada di `CHANGELOG.md` 4.47.4 dan 4.47.8. Modul eksekusi lot end-to-end
(`OrderManager.mqh`, `SmartBrain.mqh`, `NewsFilter.mqh`, `PartialClose.mqh`, `RiskCalculator.mqh`)
tidak diaudit ulang di rilis ini — perubahan terbatas ke tabel multiplier, komentar, log startup,
dan dokumentasi.

第 1、15.2、34、42 节按当时规则对齐。第 34、42 节仍保留 v4.47.4 曾有效采用 2.25 倍的历史说明，见变更日志 4.47.4 和 4.47.8。此版没有重审 OrderManager、SmartBrain、NewsFilter、PartialClose 和 RiskCalculator 的端到端仓位执行，范围限于乘数表、注释、启动日志及文档。

## 48. v4.47.9 — FVG wajib pada OB M5+, opsional pada M3 (H3-FVG)

### 中文 · 48. v4.47.9：M5 及以上 OB 必须配 FVG，M3 可选（H3-FVG）

Kontradiksi dokumentasi/kode + satu jalur kode yang bisa mendemosi OB M5 menjadi
`POI_PROFILE_OB_ONLY` diam-diam. `SETUP_SMC_PRIMARY` dan Hybrid paling terdampak. Riwayat:
`CHANGELOG.md` 4.47.9. Identitas: `YANSTD_VERSION = "4.47.9-HYBRID"`.

文档与代码矛盾，且 M5 有一条路径会不作提示地把 OB 降为 `POI_PROFILE_OB_ONLY`。主要影响 `SETUP_SMC_PRIMARY` 及 Hybrid，见变更日志 4.47.9。标识 `YANSTD_VERSION = "4.47.9-HYBRID"`。

File: `Modules/SignalEngine.mqh` (rebuild M5 POI), `Modules/SMCLayerM15.mqh` (scan Layer-2),
`Modules/Defines.mqh` (`POI_PROFILE_OB_ONLY`), `YANSTD.mq5` (identitas versi), plus dokumen ini
dan `CHANGELOG.md`.

涉及 SignalEngine 的 M5 POI 重建、SMCLayerM15 的第二层扫描、Defines 的 `POI_PROFILE_OB_ONLY`、主程序版本标识、本文件和变更日志。

**Masalah.** Komentar di atas blok rebuild M5 (`SignalEngine.mqh`) menyatakan *"FVG is confluence;
it is not mandatory for an OB"*, padahal scanner M5/M15 memakai gerbang AND
(`bullishLeg && bullishFVG` / `bearishLeg && bearishFVG`) yang justru sudah sesuai keputusan final.
Yang salah bukan gerbang AND itu sendiri, tapi:

**问题。** M5 重建注释将 FVG 写为可选共振项，但 M5/M15 扫描器已用 `bullishLeg && bullishFVG` 或 `bearishLeg && bearishFVG`，符合最终决定。问题在下列几处。

1. Komentar/dokumentasi yang menyebut FVG optional/confluence untuk OB M5+.
2. Satu jalur nyata di dalam gerbang AND itu sendiri: setelah lolos gerbang gap ATR
   (`bullishFVG`/`bearishFVG`), kode lama menjalankan validasi struktur yang lebih dalam
   (`IsFVGValidWithStructureFromRates`) — dan jika validasi itu **gagal**, `fvgTop/fvgBot/fvgMid`
   di-nol-kan tapi `AddPOI(...)` tetap dipanggil. Hasilnya: zona Supply/Demand M5 tetap terdaftar
   sebagai OB valid dengan `hasFVG=false`, yaitu `POI_PROFILE_OB_ONLY` — persis kontradiksi yang
   mestinya tidak boleh terjadi di M5+.
3. `SMCLayerM15.mqh` Layer-2 ternyata sudah benar: `AddZone(SMCM15_OB_DEMAND/...SUPPLY, ...)`
   memang bersarang di dalam `if(hasBullFVG)` / `if(hasBearFVG)`, jadi FVG memang sudah menjadi
   syarat untuk OB M15. Hanya belum terdokumentasi eksplisit sebagai kontrak yang tidak boleh
   diubah oleh maintainer berikutnya.
4. M3 refinement (`SignalEngine.mqh`, blok `haveValidM3OB`/`haveValidM3FVG` ~baris 1830) sudah
   benar sejak audit "FVG decoupled dari OB_45 gate" (lihat §40 riwayat) — FVG tetap opsional di
   M3, tidak diubah oleh fix ini.

1. 注释把 M5 及以上 OB 的 FVG 写为可选项或共振项。
2. 旧代码通过 ATR 缺口门槛后继续调用 `IsFVGValidWithStructureFromRates`。若结构验证失败，虽然清零 `fvgTop/fvgBot/fvgMid`，仍调用 `AddPOI(...)`。于是供给区或需求区带着 `hasFVG=false` 注册成有效的 `POI_PROFILE_OB_ONLY`，违反 M5 及更高周期约定。
3. M15 第二层原已正确：`AddZone(SMCM15_OB_DEMAND/...SUPPLY, ...)` 位于 `if(hasBullFVG)` 或 `if(hasBearFVG)` 内。缺的是明确的维护约定。
4. M3 细化约第 1830 行的 `haveValidM3OB` 和 `haveValidM3FVG` 本就遵循 OB_45 与 FVG 解耦的审计结果（见原文第 40 节引用）。本轮保留 M3 的可选规则。

**Keputusan final.**

**最终决定。**

- M5, M15, H1, H4, dan timeframe lebih tinggi: Supply/Demand + displacement **harus** diikuti FVG
  impulsif (gap ATR **dan** `IsFVGValidWithStructureFromRates`) agar diklasifikasikan sebagai OB
  berkualitas/valid. FVG bukan bonus skor di level ini — ia bagian dari validasi OB itu sendiri.
- M3: FVG tetap **tidak wajib**. OB M3 boleh dipakai sebagai refinement/trigger selama syarat
  struktur M3 lainnya (sweep + CHoCH, lihat §40/§15.5) terpenuhi — tidak berubah oleh fix ini.
- `POI_PROFILE_OB_ONLY` (`Modules/Defines.mqh`) sekarang hanya bisa tercapai lewat jalur refinement
  M3; setiap zona yang dibangun oleh rebuild M5 (`SignalEngine.mqh`) atau scan Layer-2 M15
  (`SMCLayerM15.mqh`) wajib membawa `hasFVG=true`, jadi selalu `POI_PROFILE_OB_FVG`.

- M5、M15、H1、H4 和更高周期，供需基础结构和位移必须形成推动性 FVG，并通过 ATR 缺口及 `IsFVGValidWithStructureFromRates`。FVG 是该层 OB 的有效性条件。
- M3 的 FVG 可选。满足扫荡与 CHoCH 等其他 M3 条件时，仍可用 M3 OB 细化或触发，见第 40、15.5 节。
- `POI_PROFILE_OB_ONLY` 只允许由 M3 细化产生。M5 重建和 M15 第二层扫描所建区域必须带 `hasFVG=true`，因此归为 `POI_PROFILE_OB_FVG`。

**Perubahan kode.**

**代码变更。**

- **`Modules/SignalEngine.mqh`** — kedua sisi (demand & supply) di blok rebuild M5: baris yang
  dulu menjadi
  ```
  if(!obMitigatedPrior)
  {
     if(fvgMitigatedPrior || !IsFVGValidWithStructureFromRates(...))
        { fvgTop = 0; fvgBot = 0; fvgMid = 0; }
     AddPOI(ZONE_DEMAND/ZONE_SUPPLY, ...);
  }
  ```
  sekarang menjadi
  ```
  if(!obMitigatedPrior && !fvgMitigatedPrior && IsFVGValidWithStructureFromRates(...))
     AddPOI(ZONE_DEMAND/ZONE_SUPPLY, ...);
  ```
  — kandidat yang gagal validasi FVG tidak lagi didaftarkan sebagai OB (bukan lagi didemosi jadi
  OB tanpa FVG). Komentar yang menyebut "FVG is confluence; it is not mandatory" diganti dengan
  rujukan eksplisit ke keputusan H3 ini.
- **`Modules/SMCLayerM15.mqh`** — tidak ada perubahan perilaku (gerbang sudah benar); ditambahkan
  komentar di atas `Scan()` yang menandai bahwa `AddZone(SMCM15_OB_DEMAND/...SUPPLY, ...)`
  **harus** tetap bersarang di dalam `if(hasBullFVG)`/`if(hasBearFVG)` — jangan diangkat keluar
  jadi `if` sejajar di audit berikutnya.
- **`Modules/Defines.mqh`** — komentar di atas `enum ENUM_POI_PROFILE` menandai bahwa
  `POI_PROFILE_OB_ONLY` hanya sah dari jalur M3; kemunculannya dari jalur M5+ adalah bug, bukan
  varian sah.

- SignalEngine 的 M5 供需重建，原先在 OB 未缓解时，即使 FVG 已缓解或结构校验失败仍清零 FVG 后注册 POI。现在须 OB 未缓解、FVG 未缓解、且结构校验成功才调用 `AddPOI`。校验失败时不再降级注册。旧的可选共振注释换成 H3 约定。
- SMCLayerM15 的行为原已符合约定，只在 `Scan()` 上添加注释：供需 OB 的 `AddZone` 必须保留在对应有效 FVG 的判断中，不能提升为并列 `if`。
- Defines 在 `ENUM_POI_PROFILE` 上说明 `POI_PROFILE_OB_ONLY` 仅适用于 M3。M5 及更高周期产生该值视为缺陷。

**Dampak populasi trade.** Fix ini bisa **mengurangi** jumlah OB M5/M15 yang lolos dibanding
v4.47.8, karena kandidat yang sebelumnya lolos sebagai `POI_PROFILE_OB_ONLY` (FVG gagal validasi
struktur) sekarang ditolak sepenuhnya alih-alih didaftarkan tanpa FVG. Bandingkan populasi
trade sebelum/sesudah per mode (`SETUP_SMC_PRIMARY`, Hybrid) sebelum menambah filter pengganti —
lihat §15.1 butir 10 untuk pola perbandingan serupa dari audit sebelumnya.

**交易样本影响。** 相比 v4.47.8，通过的 M5/M15 OB 可能减少。原先 FVG 结构失败的候选可降为 `POI_PROFILE_OB_ONLY`，现在直接淘汰。添加替代筛选前，按 `SETUP_SMC_PRIMARY` 和 Hybrid 分别比较改动前后的样本。原文引用第 15.1 节第 10 项的比较方法。

**Diagnostik.** `REJECT_OB_NO_FVG` (`M3_OB_MISSING_DISPLACEMENT_FVG`, §15.5 butir 6) tetap khusus
M3 dan tidak berubah. Untuk M5+, kandidat yang gagal validasi FVG sekarang tidak menghasilkan POI
sama sekali (tidak lewat `AddPOI`), sehingga secara statistik tidak muncul sebagai
`POI_PROFILE_OB_ONLY` di `ClassifyPattern()` — setiap POI M5+ yang tercatat otomatis
`POI_PROFILE_OB_FVG`, sementara M3 tetap bisa menghasilkan keduanya (`POI_PROFILE_OB_ONLY` /
`POI_PROFILE_OB_FVG`) tergantung `haveValidM3FVG`.

**诊断。** `REJECT_OB_NO_FVG`（`M3_OB_MISSING_DISPLACEMENT_FVG`，原文引用第 15.5 节第 6 条）仍专用于 M3。M5 及以上的失败候选不经过 `AddPOI`，因此不会在 `ClassifyPattern()` 中被统计为纯 OB。已登记的 M5+ 均为 OB_FVG，M3 则按 `haveValidM3FVG` 可生成两类。

Catatan §15.6 butir 7 ("Semua OB yang valid berpasangan dengan FVG, sehingga secara konsisten
terklasifikasi sebagai `POI_PROFILE_OB_FVG`") berlaku untuk M5+; ditambahkan pengecualian M3 di
sana — lihat pembaruan pada §15.6.

第 15.6 节第 7 项关于有效 OB 均与 FVG 配对的条款，适用于 M5 及以上。该节已注明 M3 例外。

## 49. v4.47.10 — FVG lifecycle: satu aturan CE 50%, hapus grace 80%

### 中文 · 49. v4.47.10：FVG 生命周期统一按 CE 50%，取消 80% 宽限

Kontrak tidak konsisten: tiga modul memakai tiga aturan lifecycle FVG berbeda pada titik yang sama
(mitigasi/eligibility di CE). `SETUP_SMC_PRIMARY`, Hybrid, dan `SETUP_MSNR_PRIMARY` (lewat Layer-2
M15) semuanya terdampak. Riwayat: `CHANGELOG.md` 4.47.10. Identitas:
`YANSTD_VERSION = "4.47.10-HYBRID"`.

三个模块对同一个 CE 缓解与入场资格采用了不同约定。`SETUP_SMC_PRIMARY`、Hybrid 和通过 M15 第二层的 `SETUP_MSNR_PRIMARY` 均受影响。见变更日志 4.47.10，标识为 `4.47.10-HYBRID`。

File: `Modules/FVGValidator.mqh` (gerbang eligibility), `Modules/SMCLayerM15.mqh` (scan Layer-2),
`Modules/SignalEngine.mqh` (komentar saja — logika M5 sudah benar), `Modules/Defines.mqh`,
`YANSTD.mq5` (identitas versi), plus dokumen ini dan `CHANGELOG.md`.

修改涉及 FVGValidator 的资格门槛、SMCLayerM15 的第二层扫描、SignalEngine 的注释（M5 行为原已正确）、Defines、主程序版本及文档。

**Masalah.** `FVGFillRatio()` (`Defines.mqh`) sudah punya kontrak yang jelas: `0.0` = belum masuk
gap, `0.50` = CE (consequent encroachment), `1.0` = full fill — diukur dari closed bar setelah C3
memakai wick (`low`/`high`), bukan `close`. Tiga konsumen memakainya secara tidak konsisten:

**问题。** `Defines.mqh` 的 `FVGFillRatio()` 用 C3 之后已收盘 K 线的影线计算回补，0 为未进入缺口、0.50 为 CE、1.0 为完全回补。三个使用方对结果的判定不一致。

1. **`SignalEngine.mqh`, rebuild M5 POI** (`fvgMitigatedPrior`) — benar sejak awal. Begitu closed
   bar M5 menyentuh `fvgMid` (CE 50%), FVG dianggap termitigasi dan kandidat OB+FVG itu tidak lagi
   didaftarkan lewat `AddPOI()` (lihat §48/H3 untuk kenapa gagal FVG = kandidat OB gugur total di
   M5+, bukan didemosi jadi OB tanpa FVG).
2. **`FVGValidator.mqh::IsFVGValidFromRates`** — salah. Full fill (`fillRatio >= 1.0`) memang hard
   reject, tapi ada jendela toleransi tambahan: FVG masih dianggap eligible sampai
   `fillRatio >= 0.80`. Artinya FVG yang sudah lewat CE (50%–80% consumed) masih bisa lolos sebagai
   entry POI baru lewat validator ini.
3. **`SMCLayerM15.mqh` scan Layer-2** — salah dengan cara yang sama: `AddZone(SMCM15_FVG_BULL/BEAR,
   ...)` memakai gerbang `fillRatio < 0.80`, bukan `< 0.50`.

1. SignalEngine 的 M5 POI 重建通过 `fvgMitigatedPrior` 正确判断：已收盘 M5 触及 `fvgMid`（CE 50%）后，FVG 已缓解，OB+FVG 不再经 `AddPOI()` 注册。M5+ 的 FVG 失败会淘汰 OB 候选，详见第 48 节 H3。
2. `FVGValidator.mqh::IsFVGValidFromRates` 拒绝完全回补，但额外允许未达 80% 的 FVG。因此已经回补 50%–80% 的缺口仍可成为新入场 POI。
3. SMCLayerM15 的第二层扫描创建多头或空头 FVG 时，也使用 `fillRatio < 0.80`。

Efeknya: pada candle/tick yang sama, `SignalEngine.mqh` M5 sudah menolak sebuah FVG (CE tersentuh),
sementara `FVGValidator.mqh` dan `SMCLayerM15.mqh` masih bisa menerimanya sebagai valid selama fill
belum mencapai 80% — tiga sumber kebenaran untuk satu keputusan yang seharusnya tunggal. Dashboard,
diagnostik, dan Brain feature encoding (`SmartBrain.mqh` bucket index) semuanya membaca `hasFVG` /
status zona yang dihasilkan modul-modul ini, jadi ketidaksepakatan itu ikut menjalar ke sana tanpa
logika tambahan di lapisan mereka sendiri.

因此在同一根 K 线或 tick，M5 可因触及 CE 拒绝，而另两个模块仍接受未达 80% 的缺口。面板、诊断和 Brain 分组编码直接读取这些模块的 `hasFVG` 或区域状态，分歧随之传递。

**Keputusan final.**

**最终决定。**

1. CE 50% tetap menjadi titik entry FVG (`ENTRY_TYPE_FVG_50` / `FVG_MITIGATION_50` di
   `SignalEngine.mqh` tidak berubah).
2. Begitu harga pertama kali mencapai/melewati CE 50%, FVG berubah menjadi selesai/termitigasi dan
   **tidak boleh** menghasilkan entry FVG baru — berlaku sama di validator, Layer-2, dan M5.
3. Eligibility sampai 80% dihapus dari `FVGValidator.mqh` dan `SMCLayerM15.mqh`. Gerbang keduanya
   sekarang `fillRatio >= 0.50 → reject`, sama seperti aturan CE yang sudah dipakai M5.
4. Full fill (`fillRatio >= 1.0`) tetap boleh dicatat sebagai informasi/invalidation penuh — di
   `SMCLayerM15.mqh` variabel `fvgMitigated` dipertahankan sebagai penanda eksplisit — tapi status
   entry sudah nonaktif sejak CE 50%, bukan sejak full fill. Secara struktural cabang full-fill
   sekarang tidak pernah tercapai lewat gerbang 0.50 karena CE sudah menutup lebih dulu; ini bukan
   kode mati yang perlu dihapus, melainkan dokumentasi eksplisit bahwa full fill masih berarti
   sesuatu bagi konsumen yang membaca `fillRatio` mentah, bukan hasil gerbang gate saja.
5. Sentuhan CE diukur pakai harga yang causal dan seragam: closed-bar wick untuk historical
   rebuild, bukan `close` di satu modul dan tick intrabar di modul lain tanpa label berbeda.
   `FVGFillRatio()` sudah menegakkan ini (parameter `rates[]` closed-bar, `low`/`high`, dipanggil
   identik dari `FVGValidator.mqh` dan `SMCLayerM15.mqh`); `SignalEngine.mqh` M5 memakai pola yang
   sama (`m5Rates[k].low`/`high`, closed bar, mundur dari bar tertutup terakhir). Pemakaian
   `curAsk`/`curBid` (tick) di `SignalEngine.mqh` untuk memicu entry pada POI yang **sudah**
   terdaftar (live touch trigger) adalah lapisan yang berbeda — bukan bagian dari keputusan
   eligibility-saat-rebuild ini — dan sudah dilabeli implisit lewat nama variabel (`curAsk`/`curBid`
   vs `rates[]`), jadi tidak diubah di sini.

1. CE 50% 仍是 FVG 入场位。SignalEngine 的 `ENTRY_TYPE_FVG_50` 与 `FVG_MITIGATION_50` 不变。
2. 已第一次达到或越过 CE 的 FVG 视为缓解完成，验证器、第二层和 M5 均不得为它产生新 FVG 入场。
3. 移除 FVGValidator 和 SMCLayerM15 的 80% 宽限，用 `fillRatio >= 0.50` 拒绝，与 M5 一致。
4. `fillRatio >= 1.0` 仍可作为完整回补或完整失效的信息，SMCLayerM15 保留 `fvgMitigated` 标志。虽然 CE 门槛会先结束入场资格，完整回补对读取原始比率而非门槛结果的消费者仍有独立含义。
5. 历史重建统一用已收盘影线做符合因果顺序的判断。FVGValidator 和 SMCLayerM15 同样调用 `FVGFillRatio()`，传入已收盘的 `rates[]` 并读取 `low/high`。M5 从最近已收盘 K 线向过去检查 `m5Rates[k].low/high`。SignalEngine 通过 `curAsk/curBid` 触发已登记 POI 的实时入场，属于另一个阶段，本轮没有修改。

**Perubahan kode.**

**代码变更。**

- **`Modules/FVGValidator.mqh`** (`IsFVGValidFromRates`) — dua baris terpisah
  (`if(fillRatio >= 1.0) return false;` lalu `if(fillRatio >= 0.80) return false;`) disatukan jadi
  satu gerbang: `if(fillRatio >= 0.50) return false;`. Komentar di atasnya diganti untuk
  menjelaskan CE sebagai satu-satunya titik keputusan.
- **`Modules/SMCLayerM15.mqh`** — kedua sisi (`SMCM15_FVG_BULL` dan `SMCM15_FVG_BEAR`):
  `fillRatio < 0.80` menjadi `fillRatio < 0.50`. `fvgMitigated` (`fillRatio >= 1.0`) tidak dihapus,
  hanya jadi kondisi yang secara struktural tidak pernah lagi tercapai lewat gerbang ini (lihat
  butir 4 di atas).
- **`Modules/SignalEngine.mqh`** — tidak ada perubahan perilaku. Ditambahkan komentar di kedua sisi
  (`fvgMitigatedPrior`, demand & supply) yang menandai logika CE 50% closed-bar wick di sini
  sebagai referensi kontrak yang diikuti `FVGValidator.mqh` dan `SMCLayerM15.mqh`.
- **`Modules/Defines.mqh`** / **`YANSTD.mq5`** — `YANSTD_VERSION` naik ke `4.47.10-HYBRID`; header
  `Version` comment dan `#property copyright` diselaraskan (`#property version` tetap `"4.47"`,
  major.minor saja — lihat `Tools/sync_version.py`).

- FVGValidator 把 `fillRatio >= 1.0` 和 `fillRatio >= 0.80` 两条拒绝合并为 `if(fillRatio >= 0.50) return false;`。注释明确 CE 是唯一资格判定点。
- SMCLayerM15 多空 FVG 均从 `fillRatio < 0.80` 改为 `fillRatio < 0.50`，保留完整回补变量。
- SignalEngine 不改行为，仅补充供需两路 `fvgMitigatedPrior` 注释，标明 M5 已收盘影线触碰 CE 50% 的逻辑是另外两处的参照。
- Defines 与主程序同步 `YANSTD_VERSION` 为 `4.47.10-HYBRID`，同步头部 Version 注释和版权属性。`#property version` 仍为仅含主次版本的 `4.47`，见 `Tools/sync_version.py`。

**Dampak populasi trade.** Berpotensi **mengurangi** jumlah FVG entry POI yang lolos dari
`FVGValidator.mqh` dan Layer-2 M15 dibanding v4.47.9: kandidat dengan `fillRatio` di rentang
0.50–0.80 yang sebelumnya masih lolos sekarang ditolak sejak CE. Karena `SMCM15_OB_DEMAND`/
`SMCM15_OB_SUPPLY` di `SMCLayerM15.mqh` tetap bersarang di dalam `if(hasBullFVG)`/`if(hasBearFVG)`
(kontrak §48), OB M15 yang FVG pasangannya jatuh di rentang 0.50–0.80 tadi ikut tidak terbentuk
meski gerbang OB itu sendiri tidak diubah. M5 (`SignalEngine.mqh`) tidak berubah karena sudah
memakai CE 50% sejak awal. Bandingkan populasi trade sebelum/sesudah per mode
(`SETUP_SMC_PRIMARY`, Hybrid, `SETUP_MSNR_PRIMARY`) sebelum menambah filter pengganti.

**交易样本影响。** v4.47.9 中 50%–80% 回补仍通过的 FVG，现在会被 FVGValidator 和 M15 第二层提前拒绝。根据第 48 节，M15 OB 仍在有效 FVG 分支内，因此对应的供需 OB 也不会生成，尽管 OB 门槛本身没改。M5 原先已用 50%，行为不变。添加替代筛选前，按三个模式分别比较样本。

**Diagnostik.** Tidak ada reject code baru. FVG yang gagal gerbang 0.50 di `FVGValidator.mqh` atau
`SMCLayerM15.mqh` berhenti di `IsFVGValidFromRates`/`IsFVGValidWithStructureFromRates` seperti FVG
lain yang gagal validasi struktur — tercermin sebagai kandidat yang tidak pernah menjadi
`SMCM15_FVG_BULL`/`SMCM15_FVG_BEAR` atau tidak pernah membuat `hasFVG=true` pada POI, bukan lewat
reject code tersendiri. Kriteria lulus: pada candle/tick yang sama, `FVGValidator.mqh`,
`SMCLayerM15.mqh`, `SignalEngine.mqh` (M5), dashboard, diagnostik, dan Brain feature encoding
sekarang semuanya menyatakan status eligibility yang sama untuk satu FVG — CE 50% ke atas = tidak
eligible untuk entry baru — karena ketiganya membaca `hasFVG`/status zona yang dihasilkan dari
gerbang tunggal ini, bukan tiga gerbang terpisah.

**诊断。** 没有新增拒绝码。失败的 FVG 在 `IsFVGValidFromRates` 或 `IsFVGValidWithStructureFromRates` 停止，因此不会形成多头或空头 FVG，也不会让 POI 的 `hasFVG=true`。验收标准是在同一根 K 线或 tick，对于同一个 FVG，三个模块、面板、诊断和 Brain 编码据同一规则给出一致资格。达到 CE 50% 后均不再有新入场资格。

## 50. v4.47.11 — ATR historis per-shift, bukan ATR "sekarang", untuk klasifikasi zona (H1)

### 中文 · 50. v4.47.11：区域分类使用形成时的历史 ATR（H1）

> **Snapshot v4.47.11; proximity pada pembangunan zona di bawah disupersede oleh §53/v4.47.14.**
> `EvaluatePhase2_M5POIs()` dan `AddPOI()` sekarang menyimpan zona secara causal tanpa ATR/harga live.
> `InpMaxEntryDistanceATR` hanya diterapkan saat pemilihan/penempatan limit.

> **v4.47.11 历史快照。** 建区时的实时接近度逻辑后来由第 53 节的 v4.47.14 替换。`EvaluatePhase2_M5POIs()` 和 `AddPOI()` 现按因果顺序保存区域，不依赖实时 ATR 或价格。`InpMaxEntryDistanceATR` 只用于选取及提交限价单。

Bug causal/validitas backtest: `GetCachedATR()` (`Defines.mqh`) selalu membaca ATR candle tertutup
terbaru (shift=1). Beberapa scanner memakai satu nilai itu untuk seluruh kandidat historis di dalam
satu pemindaian, padahal tiap kandidat terbentuk pada shift yang berbeda-beda. Riwayat:
`CHANGELOG.md` 4.47.11. Identitas: `YANSTD_VERSION = "4.47.11-HYBRID"`.

`GetCachedATR()` 总是读取最近已收盘 K 线的 ATR（shift=1）。多个扫描器曾在一次扫描中用该值判断不同时间形成的全部历史候选，破坏回测因果性。见变更日志 4.47.11，版本标识 `4.47.11-HYBRID`。

File: `Modules/Defines.mqh` (`ReadATRAtShift()` baru), `Modules/FVGValidator.mqh`
(`IsFVGValidFromRates`), `Modules/SMCLayerM15.mqh` (`Scan()`), `Modules/MSNREngine.mqh`
(`ScanKeyLevels`, `ScanQML`, `ScanKingSNRTF`), `Modules/SignalEngine.mqh`
(`EvaluatePhase2_M5POIs`), plus dokumen ini dan `CHANGELOG.md`.

涉及新增 `ReadATRAtShift()` 的 Defines、FVGValidator、SMCLayerM15 的 `Scan()`、MSNREngine 的 `ScanKeyLevels`、`ScanQML`、`ScanKingSNRTF`，以及 SignalEngine 的 `EvaluatePhase2_M5POIs` 和文档。

**Masalah.** Semua fungsi di atas memindai riwayat closed-bar dengan sebuah loop `for(int i = ...)`
di mana `i`/`shift` menunjuk ke candle formasi kandidat yang berbeda-beda (lama ke baru). Sebelum
perbaikan ini, ATR yang dipakai untuk menghitung ambang lebar FVG/OB/SNR (`minFVGWidth`, `minGap`,
`kingBuffer`, `minZoneWidth`, `sigDist`, `qmlTol`, dst.) dibaca **sekali** lewat `GetCachedATR()` di
luar loop, artinya candle volatilitas *hari ini* dipakai untuk menilai kandidat yang terbentuk
berminggu-minggu lalu. Akibatnya:

**问题。** 这些函数用循环扫描历史已收盘 K 线，`i` 或 `shift` 指向不同时刻形成的候选。旧代码在循环外调用一次 `GetCachedATR()`，用当前波动率评估数周前的区域宽度、FVG 缺口、King 缓冲、QML 容差等。

- Rekonstruksi historis tidak stabil — menjalankan ulang scan yang sama pada waktu berbeda (dengan
  ATR "sekarang" yang sudah berubah) bisa menghasilkan set zona lama yang berbeda meski candle
  pembentuknya identik dan tidak berubah.
- Isi POI (FVG/OB M15, key level, QML, King SNR, M5 POI) bisa berubah tanpa ada bar baru yang
  relevan terbentuk.
- Backtest tidak sepenuhnya causal: keputusan tentang bar `t` bisa dipengaruhi oleh data yang baru
  tersedia setelah `t`.
- Perbandingan mode/periode berpotensi bias karena dua rerun pada rentang historis yang sama tidak
  dijamin memberi populasi zona yang sama.

- 同样的形成 K 线可能在不同重扫时间得到不同的区域集合。
- 即使没有任何相关新 K 线，M15 OB/FVG、关键位、QML、King SNR、M5 POI 也可能变化。
- 对时间 `t` 的判断可受到 `t` 后才出现的数据影响。
- 同历史区间重跑不保证得到同一批区域，可能使模式或周期对比产生偏差。

**Keputusan final.**

**最终决定。**

1. `Modules/Defines.mqh` mendapat `ReadATRAtShift(symbol, tf, period, shift)` baru: fungsi ini
   men-cache satu buffer ATR kontinu per `(symbol, tf, period)` sehingga sebuah scan yang menyentuh
   banyak kandidat tetap hanya memicu satu `CopyBuffer()` per rentang yang dibutuhkan, bukan satu
   panggilan per kandidat. Cache hanya tumbuh (tidak pernah dipotong) dalam satu bar dan disegarkan
   ulang saat bar baru terbentuk.
2. Setiap scanner sekarang membaca ATR pada shift candle pembentukan/displacement zona yang
   bersangkutan (didefinisikan oleh rumus masing-masing jenis zona), bukan `GetCachedATR()`
   (shift=1/"sekarang"), untuk keputusan **validitas formasi**:
   - `FVGValidator.mqh::IsFVGValidFromRates` — ATR di `shift+1` (candle displacement C2).
   - `SMCLayerM15.mqh::Scan()` — `minFVGWidth` dan ambang lebar OB dihitung ulang per kandidat `i`
     dari ATR di `i+1` (displacement) / kandidat base `i+2`, di dalam loop, bukan sekali di atasnya.
   - `MSNREngine.mqh::ScanKeyLevels` — ATR per kandidat pada shift `i` (candle c2).
   - `MSNREngine.mqh::ScanQML` — `sigDist`/`qmlTol` per kombinasi swing dari ATR pada shift bahu
     kiri (`swingBars[j]`).
   - `MSNREngine.mqh::ScanKingSNRTF` — `kingBuffer`/`minZoneWidth` per kandidat pada shift `i`
     (candle c2, King SNR).
   - `SignalEngine.mqh::EvaluatePhase2_M5POIs` — `minGap` dan ambang lebar OB M5 (`1.5*ATR`) per
     kandidat `i` dari ATR di `i+1` (displacement).
3. ATR "sekarang" (`GetCachedATR()`, shift=1) **tetap** dipakai untuk semua yang memang menilai
   kondisi saat ini, bukan validitas formasi historis: proximity harga-sekarang-ke-zona di
   `EvaluatePhase2_M5POIs`/`AddPOI` (`pxNow`/`SYMBOL_BID`), `DynamicProximityPips()` (toleransi
   sentuh/mitigasi live di `MSNREngine.mqh`), `TrailingStop.mqh`, `SpreadMonitor`-adjacent bound di
   `ComputeStopBoundPips`/`GetDynamicSLBuffer` (`SignalEngine.mqh`), dan `SmartBrain.mqh`. Tidak ada
   perubahan pada jalur-jalur ini.
4. Nilai ATR historis per shift **deterministik**: karena candle tertutup tidak pernah berubah,
   `ReadATRAtShift(symbol, tf, period, shift)` mengembalikan angka yang sama setiap kali dipanggil
   untuk shift yang sama, tanpa perlu menyimpan `formationATR` terpisah di dalam struct zona —
   cache di `Defines.mqh` sudah menjamin hasil identik pada rerun mana pun selama history candle
   tidak berubah, tanpa menambah field baru ke `SMSNRZone`/`SSMCM15_Zone`/POI array yang dipakai
   lintas modul (GUI, diagnostics, Brain) dan berisiko pecah kompatibilitas.

1. `ReadATRAtShift(symbol, tf, period, shift)` 按品种、周期、ATR 长度缓存连续缓冲。多个候选只需对所需区间 `CopyBuffer()`，无需逐个复制。单根 K 线内缓存只增不缩，遇到新 K 线刷新。
2. 形成资格按候选自身形成或位移的 shift 读取 ATR：
   - FVGValidator 为 `shift+1`（位移 C2）。
   - SMCLayerM15 在循环内按候选 `i`，由 `i+1` 位移及相应 `i+2` 基础 K 线计算 FVG 和 OB 宽度阈值。
   - ScanKeyLevels 用 `i` 对应的 c2。
   - ScanQML 用左肩 `swingBars[j]` 计算 `sigDist` 和 `qmlTol`。
   - ScanKingSNRTF 用 King 候选的 c2（`i`）计算缓冲与最小区宽。
   - EvaluatePhase2_M5POIs 用 `i+1` 位移的 ATR 计算 `minGap` 及 1.5 倍 ATR 的 OB 宽度阈值。
3. 本版仍用 shift=1 评估当前状态，包括 M5 建区或提交时的当前价距离、MSNR 动态触碰容差、追踪止损、动态止损约束及 Brain。前两项的后续变化见第 53 节。
4. 历史 K 线不变且指向同一形成 K 线时，ATR 判定可复现。不必把 `formationATR` 加入 `SMSNRZone`、`SSMCM15_Zone` 或 POI 数组，避免影响 GUI、诊断及 Brain 等共享结构的兼容性。

**Perubahan kode.**

**代码变更。**

- **`Modules/Defines.mqh`** — `ReadATRAtShift()` baru (struct cache `SATRShiftCache` +
  `g_atrShiftCache[]`), dipanggil `ReleaseCachedATRHandles()` juga membersihkannya di `OnDeinit`.
  `GetCachedATR()` tidak diubah — tetap dipakai apa adanya oleh semua konsumen live/eksekusi.
- **`Modules/FVGValidator.mqh`** — `GetCachedATR(symbol, tf, ...)` diganti
  `ReadATRAtShift(symbol, tf, ..., shift + 1)`.
- **`Modules/SMCLayerM15.mqh`** — `atrM15`/`minFVGWidth` dipindah dari sekali-di-atas-loop menjadi
  `atrFormation`/`minFVGWidth` dihitung ulang per kandidat `i` di dalam loop; kedua ambang lebar OB
  (`0.05*atrM15` → `0.05*atrFormation`) ikut disesuaikan.
- **`Modules/MSNREngine.mqh`** — `ScanKeyLevels`: `atr`/`band`/`invBuf`/`minBody`/`minGap` dipindah
  ke dalam loop per `i`. `ScanQML`: `atrQ`/`sigDist`/`qmlTol` dipindah ke dalam loop per `j`, dari
  shift `swingBars[j]`. `ScanKingSNRTF`: `atrKing`/`kingBuffer`/`minZoneWidth` dipindah ke dalam
  loop per `i`. `DynamicProximityPips()` (live) tidak diubah.
- **`Modules/SignalEngine.mqh`** — `EvaluatePhase2_M5POIs`: ATR "sekarang" dipecah jadi dua
  variabel — `atrM5Live` (dari `GetCachedATR()`, dipakai murni untuk filter proximity harga-sekarang
  `pxNow`) dan `atrM5` per kandidat (dari `ReadATRAtShift(..., i + 1)`, dipakai untuk `minGap` dan
  ambang lebar OB `1.5*ATR`). `AddPOI()` (proximity harga-sekarang saat commit) tidak diubah.
- **`Modules/Defines.mqh`** / **`YANSTD.mq5`** — `YANSTD_VERSION` naik ke `4.47.11-HYBRID`; header
  `Version` comment dan `#property copyright` diselaraskan (`#property version` tetap `"4.47"`,
  major.minor saja — lihat `Tools/sync_version.py`).

- Defines 新增 `SATRShiftCache` 和 `g_atrShiftCache[]`，反初始化时由 `ReleaseCachedATRHandles()` 清理。既有 `GetCachedATR()` 保持原样。
- FVGValidator 把调用换为 `ReadATRAtShift(symbol, tf, ..., shift + 1)`。
- SMCLayerM15 将 `atrFormation` 和 `minFVGWidth` 移至候选循环，两个 OB 阈值也从 `0.05*atrM15` 改为 `0.05*atrFormation`。
- MSNREngine 的 ScanKeyLevels 将 `atr/band/invBuf/minBody/minGap` 改按 `i` 计算；ScanQML 按 `swingBars[j]` 计算 `atrQ/sigDist/qmlTol`；ScanKingSNRTF 按 `i` 计算 `atrKing/kingBuffer/minZoneWidth`。实时 `DynamicProximityPips()` 保持原样。
- SignalEngine 此版把 `atrM5Live` 用于 `pxNow` 距离，把候选 `atrM5` 用于缺口和 1.5 倍 ATR 宽度；当时 `AddPOI()` 的当前价距离未改。
- Defines 和主程序同步版本标识、头部 Version 与版权属性。仅含主次版本的 `#property version` 仍为 4.47。

**Dampak populasi trade.** Kandidat FVG/OB/key-level/QML/King SNR historis yang ambang lebarnya
sebelumnya lolos/gugur karena ATR "sekarang" kebetulan lebih longgar/ketat dari ATR saat formasi
kini dinilai konsisten terhadap ATR pembentukannya sendiri. Pada periode volatilitas yang stabil
dari awal sampai akhir backtest, dampak populasi trade minimal. Pada periode dengan lonjakan
volatilitas (mis. rilis berita besar di tengah rentang test), populasi zona historis di sekitar dan
setelah lonjakan tersebut dapat berbeda dari v4.47.10 karena sekarang dinilai terhadap ATR saat
masing-masing candle terbentuk, bukan ATR akhir rentang. Bandingkan populasi trade sebelum/sesudah
pada rentang dengan volatilitas tidak stabil sebelum menambah filter pengganti.

**样本影响。** 候选现在按形成时的波动率判断，稳定波动期间影响较小。新闻等突发波动前后，相比 v4.47.10 的区域数可能变化，因为旧版使用区间末端的 ATR。追加替代过滤前应先比较波动不稳定区间的样本。

**Diagnostik.** Tidak ada reject code baru. Kandidat yang gagal ambang ATR per-shift berhenti di
tempat yang sama seperti sebelumnya (`IsFVGValidFromRates`, `Scan()`, `ScanKeyLevels`, `ScanQML`,
`ScanKingSNRTF`, `EvaluatePhase2_M5POIs`) — hanya nilai ATR yang dipakai untuk ambang itu yang
berubah. Kriteria lulus: menjalankan ulang scan pada history yang sama beberapa bar kemudian
memberi hasil validitas identik untuk kandidat lama; mengubah volatilitas setelah formasi tidak
mengubah status pembentukan zona lama; test yang membandingkan dua rangkaian candle dengan riwayat
formasi identik tapi volatilitas masa depan berbeda menghasilkan status formasi yang sama.

**诊断和验收。** 拒绝码与拦截位置保持原样，只有阈值所用 ATR 改变。隔数根 K 线重扫相同历史时，同一个旧候选的形成有效性应一致。两个序列的形成历史相同、此后波动不同，也应得出相同结论。

## 51. v4.47.12 — Target STAGED/FIXED_RR tidak pulih dengan benar setelah restart (H4)

### 中文 · 51. v4.47.12：重启后恢复 STAGED/FIXED_RR 目标（H4）

Bug proteksi/manajemen posisi. Mode exit terdampak: `STAGED` dan `FIXED_RR` (`STRUCTURAL` tidak
berubah). Riwayat: `CHANGELOG.md` 4.47.12. Identitas: `YANSTD_VERSION = "4.47.12-HYBRID"`.

这是持仓保护和管理缺陷，影响 STAGED、FIXED_RR。STRUCTURAL 不变。见变更日志 4.47.12，标识 `4.47.12-HYBRID`。

File: `Modules/OrderManager.mqh` (`RegisterNewTrack()`), `YANSTD.mq5`
(`RecoverOpenPositionTargets()`).

涉及 OrderManager 的 `RegisterNewTrack()` 和主程序的 `RecoverOpenPositionTargets()`。

**Kenapa STAGED/FIXED_RR rapuh terhadap restart tapi STRUCTURAL tidak.** `STRUCTURAL` selalu
memasang TP di broker (`ApplyServerTP()`), jadi `POSITION_TP` bertahan lintas restart terlepas dari
state track lokal. `STAGED` dan `FIXED_RR` tidak pernah memasang TP broker — lihat pemanggilan
`RegisterNewTrack()` di jalur fill (`YANSTD.mq5`, sekitar deal `DEAL_ENTRY_IN`): `serverTPFill`
hanya diisi untuk `IsStructuralExitMode()`. Kedua mode ini murni mengandalkan `SPosTrack.tp1Level`/
`tp2Level` yang dicek tiap tick oleh `CPartialClose` (`IsTP1Hit`/`IsTP2Hit`). Kalau field itu 0.0,
tidak ada apa pun yang menutup posisi berdasarkan target — posisi jadi liar sampai ditutup manual
atau oleh trailing stop.

**重启为何影响 STAGED/FIXED_RR。** STRUCTURAL 通过 `ApplyServerTP()` 设置服务器 TP，重启时 `POSITION_TP` 独立于本地 track 保留。挂单或市价入场的 `DEAL_ENTRY_IN` 成交路径，仅在 `IsStructuralExitMode()` 时设置 `serverTPFill`。另外两种模式随 tick 由 `CPartialClose` 的 `IsTP1Hit`/`IsTP2Hit` 检查本地 `SPosTrack.tp1Level/tp2Level`。字段为 0 时无法按目标退出，只能等待人工或追踪止损。

**Bug 1 — gerbang terbalik di `RegisterNewTrack()`.** Fallback price-level
(`open ± actualRisk × m_defaultTP1RR/TP2RR`) sudah dilindungi per-field
(`if(tp1Level <= 0.0) ...`) supaya tidak menimpa target valid yang sudah dihitung caller (mis. TP2
zona berlawanan MSNR dari `SignalEngine`). Tapi guard tambahan `&& !reconstructed` membuat fallback
itu justru berhenti persis saat `reconstructed == true` — yaitu satu-satunya jalur yang memang
membutuhkannya: rekonstruksi posisi terbuka di `COrderManager::Init()` ketika track file lama
diabaikan (mis. setelah upgrade format). Fix: hapus `&& !reconstructed`; guard per-field yang sudah
ada cukup untuk melindungi target valid, terlepas dari asal panggilan.

**缺陷 1：`RegisterNewTrack()` 的重建判断写反。** 当字段小于等于 0 时，可用 `open ± actualRisk × m_defaultTP1RR/TP2RR` 回退，以免覆盖调用方算出的对向 MSNR 等有效目标。额外的 `&& !reconstructed` 却让 `reconstructed == true` 时无法回退，而格式升级后旧文件被忽略、由 `COrderManager::Init()` 重建持仓正需要此逻辑。删除该额外条件，保留字段级保护。

**Bug 2 — `RecoverOpenPositionTargets()` tidak menangani mode non-struktural sama sekali.**
Fungsi lama langsung `return` kalau `InpExitMode != EXIT_STRUCTURAL_POI`. Dipecah jadi dispatcher +
tiga fungsi per mode (dipanggil sekali di `OnInit()`, setelah `g_orders.Init()` — sama seperti
sebelumnya):

**缺陷 2：`RecoverOpenPositionTargets()` 原先只处理结构模式。** 旧函数在 `InpExitMode != EXIT_STRUCTURAL_POI` 时直接返回。现拆为分派器与三个模式函数，仍在 `OnInit()` 中 `g_orders.Init()` 之后调用一次。

- `RecoverStructuralTargets()` — logika lama dipindah apa adanya: persisted TP → opposing MSNR →
  M15 swing → emergency RR, lewat `ApplyServerTP()` + `UpdateTrackTarget()`.
- `RecoverFixedRRTargets()` — validitas dicek pada `tp2Level` (field yang dipakai `IsTP2Hit()` untuk
  full close; `tp1Level` tidak relevan karena `g_tp1Enabled` selalu `false` di `FIXED_RR`). Kalau
  tidak valid, satu target dihitung ulang dari `open ± initialRiskPrice × InpFixedRR` dan ditulis ke
  `tp1Level`+`tp2Level` (disamakan) lewat `UpdateTrackState()`.
- `RecoverStagedTargets()` — `tp1Level` dan `tp2Level` dicek dan dihitung ulang **independen**, dari
  `open ± initialRiskPrice × InpTP1RR`/`InpTP2RR`, hanya untuk sisi yang tidak valid.

- `RecoverStructuralTargets()` 保留原恢复顺序：持久化 TP、对向 MSNR、M15 摆动点、应急 R 倍数。由 `ApplyServerTP()` 与 `UpdateTrackTarget()` 应用。
- `RecoverFixedRRTargets()` 校验 `IsTP2Hit()` 用于全平的 `tp2Level`。FIXED_RR 的 `g_tp1Enabled` 恒为 false。目标失效时以 `open ± initialRiskPrice × InpFixedRR` 重算，并由 `UpdateTrackState()` 将两个字段设为同价。
- `RecoverStagedTargets()` 分别检查 TP1 与 TP2，仅用对应的 `InpTP1RR` 或 `InpTP2RR` 重算无效字段。

`initialRiskPrice` diambil dari track (`SPositionInfo.initialRiskPrice`, yang untuk track yang
sudah ada sejak sebelum restart bernilai benar); kalau nol, di-fallback ke jarak SL server saat itu
(`SPositionInfo.sl`, sudah diisi `FillPositionByTicket()`) — sama seperti pola fallback initial-risk
yang sudah dipakai di jalur "untracked/orphan position" di `OrderManager.mqh`.

初始风险优先取重启前保存的 `SPositionInfo.initialRiskPrice`；为零时回退到 `FillPositionByTicket()` 已读取的服务器 SL 距离，与 OrderManager 的未跟踪仓位回退一致。

Persentase/volume close (`tp1CloseLots`/`tp2CloseLots`/`runnerLots`, dari
`m_defaultTP1ClosePct`/`TP2ClosePct` lewat `BuildScaleOutPlan()`) **tidak** ikut rusak oleh bug ini
— nilai itu sudah benar sejak `RegisterNewTrack()` dipanggil di jalur restart-reconstruction
`COrderManager::Init()`, karena parameter itu diteruskan langsung, tidak melalui gerbang
`!reconstructed` yang salah. Jadi §51 hanya memperbaiki harga target (`tp1Level`/`tp2Level`), bukan
ukuran partial.

`BuildScaleOutPlan()` 从默认退出百分比产生的 `tp1CloseLots`、`tp2CloseLots` 和 `runnerLots` 未受影响。重建时这些值直接传递，未经过错误的 `!reconstructed` 门槛。第 51 节只修目标价。

**Tidak menimpa target valid.** Ketiga fungsi recovery hanya menghitung ulang saat
`TargetPriceValid()` gagal (target `<= 0.0` atau arahnya salah relatif entry) — target yang sudah
valid, baik dari broker (`STRUCTURAL`) maupun dari track lokal (`STAGED`/`FIXED_RR`), tidak pernah
ditimpa.

**保护有效目标。** 三种恢复函数仅在 `TargetPriceValid()` 不通过时重算，即目标小于等于 0 或方向与入场价不符。已有效的服务器或本地目标保留。

**Kriteria lulus.** Test restart BUY dan SELL pada ketiga mode exit. TP server yang valid sebelum
restart tidak berubah tanpa alasan. Track setelah restart punya `initialRiskPrice`, target
(`tp1Level`/`tp2Level`, atau `serverTP` untuk `STRUCTURAL`), atribusi (`entryVariant`/`setupGrade`),
dan partial state (`tp1Done`/`tp2Done`/`scaleOutEnabled`) yang benar.

**验收。** 三种退出模式均须验证多空仓位重启。有效服务器 TP 不得无故变化，重启后应正确恢复初始风险、目标、`entryVariant/setupGrade` 归因，以及 `tp1Done/tp2Done/scaleOutEnabled`。

---

## 52. v4.47.13 — Parser pending order disatukan ke ParseEntryComment() (M2)

### 中文 · 52. v4.47.13：挂单解析统一用 ParseEntryComment()（M2）

Bug parser/deduplikasi. Mode setup terdampak: ketiganya. Riwayat: `CHANGELOG.md` 4.47.13.
Identitas: `YANSTD_VERSION = "4.47.13-HYBRID"`.

三个策略模式均受解析和去重缺陷影响。见变更日志 4.47.13，标识 `4.47.13-HYBRID`。

File: `YANSTD.mq5` (`ReconcilePOIPendingFlags()`, `HasEquivalentPendingOrder()`,
`ParseEntryComment()`).

涉及主程序的 `ReconcilePOIPendingFlags()`、`HasEquivalentPendingOrder()` 和 `ParseEntryComment()`。

**Satu penulis, dulu tiga pembaca.** `FormatEntryComment()` adalah satu-satunya fungsi yang menulis
komentar order, dengan format tetap: `SMC_T<variant>G<grade>_B<bucket36>_E<event36>`, ditambah
sufiks `_M` untuk order matrix/eksplorasi (lihat §6 untuk skema comment order secara umum).
Sebelum perbaikan ini, tiga fungsi berbeda membaca format itu dengan cara yang berbeda-beda:
`ParseEntryComment()` sendiri (jalur "resmi", dipakai `OnTradeTransaction` untuk atribusi deal), plus
`ReconcilePOIPendingFlags()` dan `HasEquivalentPendingOrder()` yang masing-masing punya pencarian
literal `"_T"` sendiri. `ParseEntryComment()` juga masih menyimpan cabang fallback untuk format lama
(`"_T"`/`"_G"` tanpa prefiks `SMC_`, dan `"SMC_B"` terpisah dari `"_B"`) yang tidak lagi ditulis oleh
`FormatEntryComment()` mana pun.

**一个写入端曾有三个读取端。** `FormatEntryComment()` 独自输出 `SMC_T<variant>G<grade>_B<bucket36>_E<event36>`，矩阵或探索挂单加 `_M`，见第 6 节。交易事务归因走官方解析函数，另两处分别查找 `_T`。官方函数还保留缺少 `SMC_` 的 `_T`/`_G` 和单独 `SMC_B` 的旧回退，现有写入端已不生成这些格式。

**Kenapa ini berbahaya meski tampak "biasanya jalan".** Selama komentar berformat aktif dan tidak
ada perubahan lanjutan, kebetulan substring `"_T"` di dalam `"SMC_T"` bisa saja masih memberi hasil
yang tampak benar. Tapi tiga jalur baca yang independen untuk satu format berarti kalau
`FormatEntryComment()` berubah lagi (mis. prefiks baru, delimiter baru), hanya `ParseEntryComment()`
yang perlu disentuh secara desain — tapi dua pembaca lain yang tidak memakainya akan diam-diam
berbeda perilaku tanpa ada yang mendeteksi saat kompilasi. Kelas bug ini (parser paralel untuk satu
format) adalah yang paling mahal untuk diauditulang, karena "benar secara kebetulan" tidak sama
dengan "benar by construction".

**风险。** 当前格式内恰好含 `_T`，可能看似正常。若写入端换前缀或分隔符，按设计只需更新正式解析函数，另两个读法却会悄悄分歧，编译无法发现。三个解析器共享格式会显著增加复审成本。

**Solusi — satu jalur baca, pakai di semua tempat.**

**修复为单一读取入口。**

1. `ParseEntryComment()` disederhanakan: hanya mengenali `SMC_T<variant>G<grade>_B<bucket36>
   _E<event36>`. Fallback parser format lama dihapus sepenuhnya, bukan dipertahankan berdampingan
   dengan jalur baru (menjaga dua parser untuk satu format hanya memindahkan risiko divergensi ke
   dalam satu fungsi, bukan menghilangkannya). Kalau komentar tidak diawali `SMC_T` — order manual,
   sisa order dari versi lama, atau string yang korup — semua output dikembalikan ke sentinel
   "tidak diketahui" (`bucket=-1, variant=-1, grade=-1, eventId=0`) dan satu warning ter-throttle
   per menit dicatat lewat `LogThrottled("PARSE_ENTRY_COMMENT", 60, ...)` (pola throttle yang sama
   dipakai `PassEntryMarketQuality()`/`ManageAutoLimitOrders()`, lihat §13) — supaya jurnal tidak
   dibanjiri saat banyak order lama diproses sekaligus, tapi kegagalan parse tetap terlihat, bukan
   diam-diam ditelan.
2. `ReconcilePOIPendingFlags()` dan `HasEquivalentPendingOrder()` tidak lagi mem-parsing komentar
   sendiri. Keduanya memanggil `ParseEntryComment()` dan memakai hasilnya persis seperti variabel
   lokal yang tadinya diisi manual — logika pencocokan sesudahnya (event ID exact match → layer by
   variant+price → price-only last resort di `ReconcilePOIPendingFlags()`; variant-gate + toleransi
   harga di `HasEquivalentPendingOrder()`) tidak berubah.

1. `ParseEntryComment()` 只识别现行固定格式，彻底删除旧解析分支。手工单、旧单、损坏字符串等不以 `SMC_T` 开头的注释，返回未知哨兵 `bucket=-1, variant=-1, grade=-1, eventId=0`。经 `LogThrottled("PARSE_ENTRY_COMMENT", 60, ...)` 每分钟最多警告一次，避免集中处理旧单时刷屏，保留可见诊断。节流模式与市场质量和自动限价函数相同，见第 13 节。
2. 两个匹配函数统一调用正式解析，沿用后续条件。`ReconcilePOIPendingFlags()` 先精确匹配事件 ID，再按变体和价格匹配层，最后才仅按价格回退。`HasEquivalentPendingOrder()` 仍按变体门槛及价格容差。

**Efek ke deduplikasi pending order.** Sebelumnya, kalau variant gagal terbaca (`-1`) karena jalur
parser yang berbeda-beda, kedua fungsi ini jatuh ke pencocokan price-only — dua variant berbeda
(mis. OB15 vs FVG50) pada harga yang sama bisa dianggap ekuivalen: `HasEquivalentPendingOrder()`
akan melaporkan "sudah ada" padahal setup-nya berbeda, atau `ReconcilePOIPendingFlags()` mencocokkan
pending ke POI yang salah. Dengan satu parser yang konsisten, `variant` (dan `eventId`) terbaca
benar dari komentar berformat valid, sehingga dua variant pada harga berbeda — atau bahkan pada
harga yang sama — tidak lagi saling memblokir atau saling menimpa status pending secara keliru.

**去重影响。** 旧分歧导致变体为 −1 时只能按价格匹配，同价的 OB15 和 FVG50 可能被当成重复挂单，也可能把状态归给错误 POI。合法格式现在统一得到变体及事件 ID，不同变体即使同价也不会误互斥或覆盖。

**Kriteria lulus.**

**验收条件。**

- Round-trip `FormatEntryComment()` → `ParseEntryComment()` mengembalikan `bucket`/`variant`/
  `grade`/`eventId` yang identik dengan nilai yang di-encode — termasuk `bucket` negatif (lihat
  `EncodeBase36Signed()`/`DecodeBase36Signed()`) dan komentar bersufiks `_M`.
- `ReconcilePOIPendingFlags()` menemukan `variant`, `grade`, `bucket`, dan event ID yang benar dari
  komentar order pending yang aktif, bukan jatuh ke `-1`/price-only untuk komentar berformat valid.
- Dua variant pada harga berbeda (dan pada harga yang sama) tidak saling memblokir atau saling
  menimpa status pending secara salah di `HasEquivalentPendingOrder()`/
  `ReconcilePOIPendingFlags()`.

- `FormatEntryComment()` 写入再解析应还原 bucket、variant、grade 和 eventId，包括经有符号 36 进制编码的负 bucket 及 `_M` 后缀。
- 活跃挂单原注释合法时，`ReconcilePOIPendingFlags()` 应找到正确的四字段，不回退到 −1 或仅按价格。
- 不同变体无论同价还是异价，均不得在两处匹配中误阻塞或覆盖。

---

## 53. v4.47.14 — Validitas zona SMC Primary dipisah dari jarak ke harga sekarang (M6)

### 中文 · 53. v4.47.14：SMC 主模式区域有效性与现价距离分离（M6）

Bug desain state/scan. Mode setup terdampak: SMC Primary. Riwayat: `CHANGELOG.md` 4.47.14.
Identitas: `YANSTD_VERSION = "4.47.14-HYBRID"`.

状态和扫描设计缺陷，影响 SMC Primary。见 `CHANGELOG.md` 4.47.14，版本标识 `4.47.14-HYBRID`。

File: `Modules/SignalEngine.mqh` (`EvaluatePhase2_M5POIs()`, `AddPOI()`).

改动位于 `Modules/SignalEngine.mqh` 的 `EvaluatePhase2_M5POIs()` 和 `AddPOI()`。

**Dua gerbang jarak-ke-harga yang keliru tempat.** Sebelum perbaikan ini, mode `SETUP_SMC_PRIMARY`
punya dua tempat yang menolak sebuah kandidat/zona kalau midpoint-nya lebih jauh dari
`2.5 × ATR(M5)` terbaru terhadap harga saat ini:

**两处距离过滤放错了阶段。** 旧 `SETUP_SMC_PRIMARY` 在区域中点离当前价格超过最新 `2.5 × ATR(M5)` 时，可从两处剔除候选。

- Di loop scan `EvaluatePhase2_M5POIs()`, sebuah `continue` melewatkan kandidat sepenuhnya —
  sebelum satu pun cek struktural (displacement, FVG, lebar OB, mitigasi prior) dijalankan.
- Di dalam `AddPOI()`, sebuah `return` menolak zona yang **sudah lolos** semua cek struktural itu,
  tepat sebelum baris yang menyimpannya ke `m_poiStore`.

- `EvaluatePhase2_M5POIs()` 循环在位移、FVG、OB 宽度或先前缓解等结构检查之前用 `continue` 跳过整个候选。
- `AddPOI()` 在结构检查已通过后，用 `return` 阻止区域写入 `m_poiStore`。

Keduanya memakai konstanta `2.5` yang di-hardcode, terpisah dari `InpMaxEntryDistanceATR` (default
`1.50`, lihat tabel parameter) yang memang dirancang sebagai gerbang jarak-ke-harga — tapi
`InpMaxEntryDistanceATR` sudah benar diterapkan di tempat lain: `YANSTD.mq5::ManageAutoLimitOrders()`,
tepat saat memilih harga limit untuk ditempatkan (`curAsk - limitP` / `limitP - curBid`, lihat
REJECT_ENTRY_TOO_FAR di `Defines.mqh`). Dua gerbang di `SignalEngine.mqh` ini adalah filter kedua
yang tidak terkoordinasi, dan diterapkan di tempat yang salah: saat *membangun* daftar zona, bukan
saat *memilih* entry darinya.

两处都写死 `2.5`。配置项 `InpMaxEntryDistanceATR` 默认 1.50，原已在 `YANSTD.mq5::ManageAutoLimitOrders()` 的正确位置按 `curAsk - limitP` 或 `limitP - curBid` 检查限价，与 `REJECT_ENTRY_TOO_FAR` 对应。SignalEngine 的额外检查却放在构建区域列表时，导致两套门槛互不协调。

**Kenapa ini membuat POI berkedip.** `m_poiStore` bersifat persisten lintas panggilan
`EvaluatePhase2_M5POIs()` — `m_poiCount` hanya di-reset di konstruktor, dan `CompactExpiredPOIs()`
membuang zona berdasarkan umur bar, bukan jarak ke harga. Karena harga bergerak di antara satu
rebuild dan rebuild berikutnya, kandidat yang gagal salah satu gerbang jarak itu tidak pernah sampai
tersimpan pada rebuild tersebut — padahal formasinya (displacement/FVG/OB) tidak berubah sama
sekali. Begitu harga mendekat lagi, kandidat yang sama akhirnya lolos dan tersimpan. Kalau harga
tidak sempat mendekat sebelum kandidat itu keluar dari jendela scan (`m_zoneMaxBars`/
`candidateLimit`, lihat `EvaluatePhase2_M5POIs()`), zona itu tidak pernah tersimpan sama sekali —
sebuah POI yang struktural valid bisa lenyap permanen semata karena kebetulan jarak harga saat
jendela scan-nya masih terbuka.

**POI 为何时有时无。** `m_poiStore` 跨重建调用保留，`m_poiCount` 只在构造时重置，`CompactExpiredPOIs()` 按 K 线年龄淘汰。价格会在重建之间变动，故结构相同的候选有时被距离门槛挡在存储前，有时等价格接近才记录。如果价格在候选退出 `m_zoneMaxBars` 或 `candidateLimit` 扫描窗口前始终未接近，该有效区域可能永久漏记。

**Solusi — pisahkan "apakah zona ada" dari "apakah entry masih layak dari sini".**

**修复：把区域是否成立与当前是否适合挂单分开。**

1. `EvaluatePhase2_M5POIs()` — blok pengecekan jarak (`if(m_setupMode == SETUP_SMC_PRIMARY &&
   atrM5Live > 0.0 && pxNow > 0.0) { ... continue }`) dihapus dari loop scan, beserta variabel
   `atrM5Live`/`pxNow` yang cuma dipakai di situ. Setiap kandidat sekarang selalu dievaluasi murni
   dari rate formasinya sendiri, tanpa melihat harga sekarang.
2. `AddPOI()` — blok `if(m_setupMode == SETUP_SMC_PRIMARY) { ... return; }` (gerbang
   `MathAbs(px - mid) > 2.5 * atr`) dihapus. Zona yang lolos filter lebar (`widthPips`) dan gerbang
   MSNR/dedup di bawahnya sekarang selalu tersimpan — penyimpanan sepenuhnya causal (ditentukan oleh
   riwayat rate yang membentuknya), tidak lagi bergantung posisi harga saat panggilan terjadi.
3. `InpMaxEntryDistanceATR` tidak disentuh dan tetap satu-satunya gerbang jarak-ke-harga yang aktif
   di sistem, diterapkan hanya di jalur penempatan limit order (`ManageAutoLimitOrders()`) — persis
   seperti sebelum perbaikan ini.

1. 删除 `EvaluatePhase2_M5POIs()` 中 SMC 主模式的当前距离判断及仅在此使用的 `atrM5Live` 和 `pxNow`。候选只按形成它的行情评估。
2. 删除 `AddPOI()` 内 `MathAbs(px - mid) > 2.5 * atr` 的提前退出。通过宽度、MSNR 要求及去重的区域均进入存储，其有效性只依形成行情。
3. 保留 `ManageAutoLimitOrders()` 的 `InpMaxEntryDistanceATR`，作为唯一活动的入场距离门槛。

**Prinsip pemisahan yang dipertahankan ke depan.** Optimasi scan boleh menghentikan evaluasi atau
rendering yang mahal (mis. melewati kandidat yang jelas tidak akan lolos filter lebar/umur), tapi
tidak boleh mengubah status validitas permanen sebuah zona berdasarkan kondisi harga sesaat.
Kalau di masa depan diperlukan optimasi CPU tambahan pada `EvaluatePhase2_M5POIs()`, syaratnya:
hasil akhir *penyimpanan* zona untuk kandidat yang sama harus identik terlepas dari harga saat
optimasi itu dievaluasi — kalau tidak, itu adalah filter validitas yang menyamar sebagai optimasi,
persis bug yang diperbaiki §53 ini.

**维护原则。** 扫描优化可跳过明确不满足宽度或年龄要求的昂贵评估或渲染。若未来继续优化 CPU，同一候选在不同评估现价下，最终存储结果须相同。否则会把优化变成隐藏的有效性过滤。

**Cakupan yang tidak berubah.** Kriteria struktural (lebar OB, mandatory FVG H3-FVG §48, aturan
mitigasi 2-close, CE 50% §49, ATR formasi per-kandidat §50) tidak disentuh. Gerbang
`InpMaxEntryDistanceATR` di jalur penempatan entry — nilai default, mode di mana ia aktif, dan cara
kerjanya menolak limit yang terlalu jauh — tidak berubah.

OB 宽度、M5+ 强制 FVG、连续两次收盘的缓解规则、第 49 节 CE 50%、第 50 节形成 ATR 均未改。`InpMaxEntryDistanceATR` 的默认值、适用模式及限价距离拒绝方式也未改。

**Kriteria lulus.**

**验收条件。**

- Zona SMC Primary yang lolos semua cek struktural tersimpan di `m_poiStore` terlepas dari seberapa
  jauh midpoint-nya dari harga saat rebuild terjadi.
- Rebuild ulang pada riwayat rate yang sama dengan harga simulasi berbeda-beda tidak mengubah hasil
  penyimpanan zona (POI tidak hilang/muncul hanya karena harga berbeda antar rebuild).
- Penolakan penempatan limit order yang terlalu jauh dari harga tetap terjadi seperti sebelumnya,
  hanya lewat `InpMaxEntryDistanceATR` di jalur penempatan entry, bukan di jalur pembangunan zona.

- 通过结构检查的 SMC Primary 区域在任何现价下都存入 `m_poiStore`。
- 相同历史数据在不同模拟现价下重建，存储结果一致，POI 不因现价变化而闪现或消失。
- 过远限价仍由发单路径的 `InpMaxEntryDistanceATR` 拒绝。

---

## 54. v4.47.15 — Rebuild statistik history dari O(N²) jadi incremental per-deal (M4)

### 中文 · 54. v4.47.15：历史统计从 O(N²) 全量重建改为逐成交更新（M4）

Bottleneck, terutama pada backtest panjang. Riwayat: `CHANGELOG.md` 4.47.15. Identitas:
`YANSTD_VERSION = "4.47.15-HYBRID"`.

此性能问题在长回测中最显著。见 `CHANGELOG.md` 4.47.15，版本标识 `4.47.15-HYBRID`。

File: `YANSTD.mq5` (`UpdateStatsFromHistory()`, `OnTradeTransaction()`, dan fungsi-fungsi baru
`ApplyStatsDeal()`, `TryFinalizeStatsPosition()`, `FindOrCreateStatsPos()`,
`RollDailySessionWindows()`, `AddTodayCompletedTrade()`, `ResetStatsHistoryState()`,
`RebuildStatsHistoryFull()`, `OnStatsDealArrived()`).

改动位于 `YANSTD.mq5`，涉及 `UpdateStatsFromHistory()`、`OnTradeTransaction()` 及 `ApplyStatsDeal()`、`TryFinalizeStatsPosition()`、`FindOrCreateStatsPos()`、`RollDailySessionWindows()`、`AddTodayCompletedTrade()`、`ResetStatsHistoryState()`、`RebuildStatsHistoryFull()` 和 `OnStatsDealArrived()`。

**Masalah.** `UpdateStatsFromHistory()` punya guard `g_statsHistoryDirty` (H9, lihat §-nya sendiri)
yang mencegah pemanggilan berulang dari OnTimer/OnNewHTFBar/tester-visual-sync memicu kerja berat
kalau tidak ada deal baru. Tapi guard itu hanya menunda kapan kerja berat dijalankan — begitu ada
satu deal baru (entry atau exit) untuk EA ini, `OnTradeTransaction()` men-set dirty flag lalu
langsung memanggil `UpdateStatsFromHistory()`, yang menjalankan `HistorySelect(0, now)` diikuti loop
penuh atas **seluruh** `HistoryDealsTotal()` untuk membangun ulang agregat per-posisi dari nol. Pada
backtest dengan N deal, ini terjadi kira-kira sekali per deal, sehingga total kerja sepanjang test
adalah 1+2+3+...+N ≈ O(N²). Tester yang menghasilkan ribuan deal jadi terasa melambat drastis
mendekati akhir riwayat panjang, persis gejala yang dilaporkan di M4.

**问题。** `g_statsHistoryDirty` 原能避免计时器、高周期新 K 线及可视同步在无新成交时重复重算。但每次 EA 入场或退出成交，`OnTradeTransaction()` 都置脏并立即调用 `UpdateStatsFromHistory()`。它执行 `HistorySelect(0, now)`，再扫描所有 `HistoryDealsTotal()`，从零重建分仓统计。N 笔成交需处理约 1+2+…+N 次，复杂度为 O(N²)，长回测末段显著变慢。

**Solusi — pisahkan hot path dari fallback penuh.**

**修复：分离逐成交路径与全量回退。**

1. **State per-posisi jadi persisten**, bukan array lokal yang dibangun ulang tiap panggilan:
   `g_statsPosIds[]`, `g_statsPosProfit[]`, `g_statsPosCloseTime[]`, `g_statsPosHasExit[]`,
   `g_statsPosCounted[]`, `g_statsPosType[]`, dan pasangan `*PxVolSum[]`/`*Vol[]` untuk rata-rata
   harga entry/exit berbobot volume (dipakai untuk pip TP1/TP2/runner). Semuanya hidup selama
   EA/test berjalan dan tumbuh dengan `ArrayResize(..., n, 512)` (pre-alokasi chunk, konsisten
   dengan pola AUDIT FIX yang sudah ada di kode lama).
2. **`ApplyStatsDeal(ticket, startOfDayUTC, currentSess)`** — satu fungsi yang menerapkan efek SATU
   deal ke state persisten di atas (akumulasi profit harian, cari/buat slot posisi via
   `FindOrCreateStatsPos()`, update entry/exit volume-weighted sum, update cursor
   `g_statsLastDealTime`/`g_statsLastDealTicket`), lalu memanggil `TryFinalizeStatsPosition()`.
   Dipakai oleh KEDUA jalur (hot path dan fallback penuh) supaya keduanya tidak pernah punya logika
   yang berbeda.
3. **`TryFinalizeStatsPosition(idx, ...)`** — begitu deal exit terakhir sebuah posisi mendarat (tidak
   ada lagi ticket terbuka dengan `POSITION_IDENTIFIER` yang sama), posisi itu dilipat SEKALI ke
   `g_stats.totalTrades/totalWins/totalProfit/totalPips`, dan kalau trade itu ditutup hari ini, juga
   ke `g_stats.dailyPips` dan (kalau sesi cocok) `sessionWins/sessionLosses`. Flag
   `g_statsPosCounted[idx]` mencegah posisi yang sama terhitung dua kali.
4. **`OnStatsDealArrived(dealTicket)`** — hot path baru yang dipanggil `OnTradeTransaction()` untuk
   setiap deal `DEAL_ENTRY_*` milik EA ini (magic+symbol sudah difilter sebelum dipanggil). Fungsi
   ini TIDAK PERNAH memanggil `HistorySelect(0, now)` atau melakukan loop atas deal lama — ia hanya
   menggulirkan jendela hari/sesi (`RollDailySessionWindows()`, O(1) kecuali saat sesi berubah, lihat
   poin 5) lalu memanggil `ApplyStatsDeal()` untuk deal yang baru saja masuk. Biaya per deal sekarang
   O(1) teramortisasi, bukan O(total deal sejauh ini).
5. **`RollDailySessionWindows(startOfDayUTC, currentSess)`** — pergantian hari me-nol-kan
   `dailyProfit`/`dailyPips`/`sessionWins`/`sessionLosses` dan daftar `g_statsTodaySess[]`/
   `g_statsTodayWin[]` (trade yang sudah selesai hari ini, dipakai untuk `AddTodayCompletedTrade()`).
   Pergantian sesi TANPA deal baru (mis. EA idle waktu jam sesi berganti) menghitung ulang
   `sessionWins/sessionLosses` hanya dari daftar `g_statsTodaySess[]`/`g_statsTodayWin[]` — dibatasi
   jumlah trade per hari, bukan seluruh riwayat deal — sehingga tetap O(trade hari ini), bukan
   O(total history).
6. **`RebuildStatsHistoryFull()`** — SATU-SATUNYA fungsi yang masih memanggil `HistorySelect(0, now)`
   plus loop penuh atas semua deal (`ResetStatsHistoryState()` lalu `ApplyStatsDeal()` untuk tiap deal
   secara berurutan). Dipertahankan sebagai fallback/verifikasi, dipanggil HANYA di tiga tempat:
   startup (`g_statsHistoryBuilt == false` pertama kali dari `UpdateStatsFromHistory()`/
   `OnStatsDealArrived()`), recovery (kondisi yang sama setelah terminal/tester restart), dan reset
   manual (`BTN_CLEAR_WR`, lihat poin 7) — bukan lagi hot path per-deal.
7. **`OnChartEvent()` — tombol `BTN_CLEAR_WR`**: sebelumnya hanya men-set `g_statsHistoryDirty = true`
   dan menunggu panggilan `UpdateStatsFromHistory()` berikutnya untuk membangun ulang secara lazy.
   Sekarang memanggil `RebuildStatsHistoryFull()` langsung di tempat, supaya dashboard langsung
   mencerminkan reset dan supaya akumulator persisten per-posisi (yang menyimpan profit dari SEBELUM
   `resetEpoch` baru) tidak tertinggal stale di dalamnya.
8. **`UpdateStatsFromHistory()`** sekarang ringan: kalau `g_statsHistoryBuilt` masih `false` atau
   `g_statsHistoryDirty` sedang `true` (hanya terjadi di startup/reset), panggil
   `RebuildStatsHistoryFull()`; selain itu hanya menggulirkan jendela hari/sesi dan menghitung ulang
   `dailyProfitPct` dari `AccountInfoDouble(ACCOUNT_BALANCE)` — keduanya O(1), tidak bergantung
   ukuran history. Semua titik panggilnya yang lama (OnInit, cek pergantian hari, sinkronisasi
   tester-visual, timer dashboard 60 detik, `OnNewHTFBar()`) tidak berubah tempat/frekuensi
   panggilnya, hanya jadi jauh lebih murah untuk dipanggil sesering itu.

1. **按持仓保留会话内状态。** 持仓 ID、利润、平仓时间、退出标记、已统计标记、方向及入场和退出的价量积与成交量数组跨调用保留。后两者用于计算 TP1/TP2/剩余仓位的加权点数。沿用 `ArrayResize(..., n, 512)` 分块预分配。
2. **`ApplyStatsDeal(ticket, startOfDayUTC, currentSess)` 应用一笔成交。** 累计当日利润，通过 `FindOrCreateStatsPos()` 查建槽位，更新加权入场和退出，并推进 `g_statsLastDealTime`、`g_statsLastDealTicket`，随后调用 `TryFinalizeStatsPosition()`。增量和全量路径共用此函数。
3. **`TryFinalizeStatsPosition(idx, ...)` 只结算一次。** 最后一笔退出成交到达且没有相同 `POSITION_IDENTIFIER` 的持仓时，累加总笔数、胜笔、利润和点数。当日已关闭交易还更新当日点数、匹配时段的胜负数。`g_statsPosCounted[idx]` 去重。
4. **`OnStatsDealArrived(dealTicket)` 处理逐成交路径。** `OnTradeTransaction()` 先按 Magic 和品种过滤 `DEAL_ENTRY_*`，该函数只滚动日期或时段窗口并应用新成交，不全量选择或遍历历史。按原设计记载，每笔摊销成本为 O(1)，时段变化另见下一项。
5. **`RollDailySessionWindows` 处理日和时段变化。** 换日清零每日利润和点数、时段胜负，并清空由 `AddTodayCompletedTrade()` 使用的当日已结算交易数组。无成交但时段变化时，只根据该日已结算交易重算时段胜负，成本取决于当日交易数量。
6. **`RebuildStatsHistoryFull()` 保留唯一全量扫描。** 选择全部历史、重置状态、按序对每笔调用 `ApplyStatsDeal()`。仅用于首次启动、终端或测试器重启恢复以及 `BTN_CLEAR_WR` 手动重置。
7. **`BTN_CLEAR_WR` 立即重建。** `OnChartEvent()` 直接调用全量重建，面板马上反映重置，旧 `resetEpoch` 前积累的每仓数据不会残留。
8. **`UpdateStatsFromHistory()` 改为轻量入口。** 未构建或在启动、重置时置脏才全量重建。其余只滚动日／时段窗口，并从 `AccountInfoDouble(ACCOUNT_BALANCE)` 计算 `dailyProfitPct`。OnInit、换日、可视测试同步、面板 60 秒计时和高周期新棒等调用位置及频率不变。

**Kenapa hasil akhirnya tetap sama.** `ApplyStatsDeal()` menerapkan urutan logika yang identik
dengan loop lama (filter magic/symbol di pemanggil, akumulasi profit harian dengan gerbang
`resetEpoch`, pencarian/pembuatan slot posisi, akumulasi volume-weighted price untuk pip, deteksi
exit) — bedanya hanya WAKTU logika itu dijalankan (satu deal saat itu juga, bukan seluruh riwayat
tiap kali ada satu deal baru) dan DI MANA hasilnya disimpan (state persisten, bukan array lokal yang
dibuang tiap panggilan). `TryFinalizeStatsPosition()` mereplikasi pengecekan "masih ada posisi
terbuka dengan `POSITION_IDENTIFIER` ini?" yang sama seperti loop finalisasi lama — bedanya
dijalankan tepat saat deal exit terakhir mendarat, bukan menyisir ulang seluruh `posCount` di setiap
panggilan.

**统计为何一致。** `ApplyStatsDeal()` 沿用旧顺序：调用方按 Magic 和品种过滤，按 `resetEpoch` 累积日利润，查建仓位槽，累积加权价格并识别退出。差别在于成交发生时立即处理，结果存入跨调用状态。最后一次退出时检查同一 `POSITION_IDENTIFIER` 是否还有持仓，取代每次反复扫描所有仓位。

**Cakupan yang tidak berubah.** Definisi "trade selesai" (semua leg tertutup, `posCloseTime` setelah
`resetEpoch`), perhitungan pip berbobot volume untuk TP1/TP2/runner, filter magic+symbol, dan semua
titik panggil `UpdateStatsFromHistory()` yang sudah ada tidak diubah.

保留结算定义（全部退出且 `posCloseTime` 晚于 `resetEpoch`）、TP1/TP2/剩余仓位的加权点数计算、Magic 和品种过滤，以及既有的 `UpdateStatsFromHistory()` 调用点。

**Kriteria lulus.** Waktu proses per 10.000 deal tidak tumbuh linear terhadap seluruh history pada
setiap close — biaya per deal baru konstan, tidak bergantung berapa banyak deal yang sudah ada
sebelumnya. Nilai akhir `g_stats` (totalTrades, totalWins, totalProfit, totalPips, dailyProfit,
dailyPips, sessionWins, sessionLosses) identik dengan hasil `HistorySelect(0, now)` penuh atas
riwayat yang sama, baik lewat jalur incremental maupun lewat `RebuildStatsHistoryFull()`.

**验收。** 每增加 10,000 笔成交，单笔新成交处理成本不应随全部历史线性增长。相同历史下，增量和 `RebuildStatsHistoryFull()` 的 `g_stats` 总交易、胜笔、总利润、总点数、日利润、日点数及当前时段胜负应一致。

---

## 55. v4.47.16 — Konversi UTC live memakai offset broker "sekarang" untuk timestamp lama (M5)

### 中文 · 55. v4.47.16：修复历史时间戳误用当前券商 UTC 偏移（M5）

Bug atribusi waktu. Mode terdampak: live/demo dan rebuild statistik. Riwayat: `CHANGELOG.md`
4.47.16. Identitas: `YANSTD_VERSION = "4.47.16-HYBRID"`.

时间归因缺陷，影响实盘、模拟账户及统计重建。见变更日志 4.47.16，版本标识 `4.47.16-HYBRID`。

File: `Modules/SessionManager.mqh` (`ConvertServerToUTC()`), `YANSTD.mq5` (pemanggil tidak berubah,
tapi diuntungkan langsung: `RebuildStatsHistoryFull()`/`ApplyStatsDeal()` §54, dan atribusi sesi
Brain di `OnTradeTransaction()`).

修复在 `Modules/SessionManager.mqh` 的 `ConvertServerToUTC()`。主程序调用方无需更改，受益位置包括第 54 节统计重建与逐成交应用，以及 `OnTradeTransaction()` 的 Brain 时段归因。

**Masalah.** Di jalur live/demo (`!MQLInfoInteger(MQL_TESTER)`), `ConvertServerToUTC(serverTime)`
mengukur `TimeTradeServer() - TimeGMT()` — offset broker-ke-GMT **saat fungsi dipanggil** — lalu
memakai angka itu untuk mengonversi `serverTime` APA PUN, termasuk timestamp deal yang jauh di masa
lalu. Ini benar selama `serverTime` dekat dengan "sekarang" (mis. `GetSimulatedUTC()` untuk deteksi
sesi/hari berjalan), tapi salah satu jam penuh untuk deal historis yang berada di sisi DST yang
berbeda dari hari EA dijalankan — misalnya EA di-restart bulan Januari (winter, tanpa DST) lalu
`RebuildStatsHistoryFull()` (§54) memproses deal dari bulan Juli (summer, DST aktif) memakai offset
Januari, sehingga `dailyProfit`/atribusi sesi hari itu bergeser satu jam. Cabang tester sudah benar
sejak awal: `GetConfiguredTesterOffsetHours(serverTime)` memakai kalender DST (`IsEuropeanDST()`)
yang dievaluasi untuk `serverTime` itu sendiri, bukan untuk hari test berjalan — jadi bug ini murni
di cabang live.

**问题。** 实盘模拟路径以调用当刻的 `TimeTradeServer() - TimeGMT()` 转换任何服务器时间。检测当前交易日和时段时这一偏移正常；历史成交与今天的夏令时状态不同时会错一小时。例：一月重启后全量处理七月成交，错误套用冬季偏移，日利润或时段归因会错位。测试器的 `GetConfiguredTesterOffsetHours(serverTime)` 原已按待转换的时间戳评估 `IsEuropeanDST()`。

**Solusi.** Cabang live tidak lagi memakai bacaan `TimeTradeServer() - TimeGMT()` langsung sebagai
offset historis universal. Sebagai gantinya:

**修复。** 实盘读取的当前偏移用来推算冬季基准，再按历史时间的夏令时状态换算。

1. Bacaan live itu (`liveOffsetSeconds`) dilucuti dulu ke baseline musim dingin (non-DST) broker,
   dengan menguji `IsEuropeanDST(brokerNow)` — kalender DST konfigurasi yang sama persis dipakai
   cabang tester, bukan bacaan ad-hoc baru.
2. Baseline musim dingin itu lalu di-DST-adjust ULANG khusus untuk `serverTime` yang sedang
   dikonversi (`IsEuropeanDST(serverTime)`), bukan untuk `brokerNow`.
3. Hasil akhirnya: `serverTime - (winterOffsetSeconds + (IsEuropeanDST(serverTime) ? 3600 : 0))`.

1. 以与测试器相同的夏令时日历计算 `IsEuropeanDST(brokerNow)`，从 `liveOffsetSeconds` 去掉当前夏令时，取得券商冬季基准。
2. 针对传入的 `serverTime` 重新执行 `IsEuropeanDST(serverTime)`，必要时加回一小时。
3. 返回 `serverTime - (winterOffsetSeconds + (IsEuropeanDST(serverTime) ? 3600 : 0))`。

**Kenapa "sekarang" tidak berubah perilakunya.** Untuk pemanggilan yang paling umum —
`GetSimulatedUTC()` (dipakai deteksi sesi, pergantian hari/sesi §54, filter jam trading) —
`serverTime` yang dikonversi ADALAH `TimeCurrent()`, sehingga `IsEuropeanDST(serverTime)` dan
`IsEuropeanDST(brokerNow)` mengevaluasi tanggal yang (hampir) sama dan saling meniadakan: hasilnya
identik dengan bacaan live lama. Selisih hanya muncul persis saat `serverTime` adalah timestamp
historis yang beda status DST-nya dari hari ini — target bug yang diperbaiki.

**当前时刻如何维持原结果。** 交易时段、换日和时间过滤常调用的 `GetSimulatedUTC()` 转换 `TimeCurrent()`。它与 `brokerNow` 基本在同一日历状态，减去与加回的夏令时抵消。修正作用于历史时间与当前夏令时状态不同的情况。

**Cakupan yang tidak berubah.** Cabang tester (`GetConfiguredTesterOffsetHours()`) tidak disentuh
sama sekali — sudah historically-correct sejak awal. `GetSessionAtUTC()`/`NYShift()`/`IsUSDST()`
(pergeseran batas sesi NY musim dingin AS) tidak disentuh — itu perhitungan terpisah dari offset
broker-ke-GMT. Tidak ada pemanggil di `YANSTD.mq5` yang perlu diubah; semuanya otomatis memakai
konversi yang sudah benar begitu `ConvertServerToUTC()` diperbaiki di satu tempat ini.

测试器偏移及美国纽约时段计算的 `GetSessionAtUTC()`、`NYShift()`、`IsUSDST()` 独立于券商 GMT 偏移，均沿用原逻辑。`YANSTD.mq5` 的调用自动使用修正后的转换。

**Kriteria lulus.** Konversi `ConvertServerToUTC(historicalTime)` di live/demo tepat baik untuk
timestamp tepat sebelum maupun sesudah transisi DST, untuk tahun yang berbeda dari tahun EA sedang
berjalan — tidak lagi bergeser satu jam hanya karena status DST hari ini berbeda dari status DST
pada `historicalTime` tersebut.

**验收。** 实盘或模拟账户转换其他年份历史时间时，应正确处理夏令时切换前及切换后的时间戳，不因当前的夏令时状态不同而偏移一小时。


## 56. v4.48.0 — Kalibrasi Tangga Lot GRADE Berbasis Bukti Gen-6C..6H + Unblock Mode 0

### 中文 · 56. v4.48.0：依据 Gen-6C 至 6H 校准评级手数档并放开模式 0

### Latar Belakang & Bukti Nyata

#### 中文 · 背景与实证

Sebelum v4.48.0, tangga lot setup grade menempatkan `S`, `S+`, `A`, dan `A+` seluruhnya
di pengali maksimum **2.00x**. Data atribusi lintas-generasi Gen-6C hingga Gen-6H
(periode patokan inti 2020 s.d. 2026-08-31) menunjukkan bahwa klasifikasi grade
belum menghasilkan pemisahan monoton pada pengali tersebut:

v4.48.0 前，S、S+、A、A+ 均用最大乘数 2.00 倍。Gen-6C 至 Gen-6H 跨代归因（核心样本 2020 年至 2026-08-31）显示，各级在此档位下未形成单调的表现分层。

- **Mode 1 (MSNR Primary, Soft SMC):**
  - **Grade S:** n = 16.773, Net = +$22.846, Expectancy = **+$1.36 / trade**, WinRate = 45.4% (edge positif solid)
  - **Grade A:** n = 25.183, Net = -$17.433, Expectancy = **-$0.69 / trade**, WinRate = 37.9% (**bucket rugi terbesar**)
  - **Grade B:** n = 16.262, Net = -$22.990, Expectancy = **-$1.41 / trade**, WinRate = 34.6% (rugi)

- **模式 1（MSNR 主导、SMC 软辅助）**
  - S：16,773 笔，净利 +22,846 美元，单笔期望 +1.36 美元，胜率 45.4%，正向优势明显。
  - A：25,183 笔，净利 −17,433 美元，单笔期望 −0.69 美元，胜率 37.9%，原文标为最大的亏损组。
  - B：16,262 笔，净利 −22,990 美元，单笔期望 −1.41 美元，胜率 34.6%。

Memberi pengali 2.00x (risiko maksimum) pada Grade A yang ber-expectancy negatif
memperbesar drawdown sistem secara sistematis saat mode dynamic risk / %risk aktif.

在动态风险或按百分比计算手数时，给期望为负的 A 级赋予 2.00 倍最高风险，会系统性放大回撤。

### Tangga Lot Baru (v4.48.0)

#### 中文 · v4.48.0 新手数档

| Grade | Multiplier | Peran |
|---|---|---|
| **S+ / S** | **2.00x** | Tertinggi tunggal — edge positif terbukti |
| **A+ / A** | **1.50x** | Tertinggi kedua — diturunkan dari 2.00x agar tidak menyentuh plafon risiko |
| **B+ / B** | **1.00x** | Tidak terlalu tinggi (baseline lot 1.0) |
| **C+ / C** | **0.50x** | Low quality |
| **D+ / D** | **0.00x** | Harus dilewatkan (reject otomatis via `SetupGradeRejects()`) |

| 评级 | 乘数 | 用途 |
|---|---|---|
| S+ / S | 2.00 倍 | 唯一最高档，样本有正向优势 |
| A+ / A | 1.50 倍 | 次高档，从 2.00 倍下调以免触及最高风险 |
| B+ / B | 1.00 倍 | 基础手数 |
| C+ / C | 0.50 倍 | 较低质量 |
| D+ / D | 0.00 倍 | 由 `SetupGradeRejects()` 自动拒绝 |

Source of truth kode: `Modules/Defines.mqh::SetupGradeLotMultiplier()`.
Unit test: `Tests/Test_SetupGradeLotMultiplier.mq5`.

实现以 `Modules/Defines.mqh::SetupGradeLotMultiplier()` 为准，单测为 `Tests/Test_SetupGradeLotMultiplier.mq5`。

### Unblock Mode 0 (Hybrid MSNR + SMC)

#### 中文 · 放开模式 0（MSNR 与 SMC 混合）

Di `Modules/SignalEngine.mqh`, Mode 0 sebelumnya dikenai hard gate `EvaluatePrimaryGate()`
yang membuang 55% POI (`NO_ACTIVE_POI`), menyisakan hanya 114 trade dalam 7 tahun.
Mulai v4.48.0, hard gate ini dikhususkan hanya untuk Mode 1 (`SETUP_MSNR_PRIMARY`).
Untuk Mode 0 dan Mode 2, MSNR berfungsi sebagai **soft scoring overlay** via
`FindBestOverlappingMapZone()` tanpa membatalkan pembentukan POI.

`Modules/SignalEngine.mqh` 原先给模式 0 加了 `EvaluatePrimaryGate()` 硬门槛，产生 `NO_ACTIVE_POI` 并淘汰约 55% 的 POI，七年仅 114 笔。v4.48.0 起，该硬门槛只用于模式 1（`SETUP_MSNR_PRIMARY`）。模式 0 和 2 通过 `FindBestOverlappingMapZone()` 软评分，不阻止 POI 创建。

## 57. v4.48.1 — Perbaikan Defect Keras Sizing Jalur Market (2026-09-17)

### 中文 · 57. v4.48.1 市价路径仓位计算重大修复（2026-09-17）

Audit 60 run Gen-7 Full menemukan tiga defect yang saling memperkuat, semuanya hanya muncul di
Mode 1 (`SETUP_MSNR_PRIMARY`) dengan sizing risk-% dinamis:

审计 60 次 Gen-7 Full 运行时，发现三个相互放大的缺陷，只出现在模式 1 的动态风险百分比仓位路径。

1. **`SSignal.riskPct` tidak pernah di-assign di `GenerateSignalMSNRPrimary()`.** Kedua jalur SMC
   (`GenerateSignal`, blok BUY dan SELL) menulis `sig.riskPct = effRisk`, tetapi jalur MSNR tidak.
   `ResizeLotForMarketFill()` men-size ulang fill **market** dari `sig.riskPct`; struct lokal MQL5
   tidak di-zero-init, jadi lot dihitung dari nilai tak terdefinisi lalu di-clamp ke
   `SYMBOL_VOLUME_MAX` (200). Akibat: 125–131 entri @200.00 lot di Y2007–Y2008 (≈ −$45.260).
   **Aturan:** setiap jalur yang membuat `SSignal` untuk eksekusi **market** WAJIB menulis
   `sig.riskPct`; `ResizeLotForMarketFill()` bergantung padanya.
2. **`ExecuteBuy()`/`ExecuteSell()` tidak pernah memanggil `CanAddAggregateRisk()`.** Guard agregat
   hanya ada di jalur manual dan jalur limit. Sekarang keduanya memanggil guard yang sama
   (`REJECT_AGGREGATE_RISK` + log `RISK_GUARD`).
3. **Tidak ada plafon lot absolut.** Input baru `InpMaxLot` (0 = nonaktif) ditegakkan di
   `NormalizeLotToBrokerLimits()` **sebelum** clamp broker, dan clamp broker-max kini dihitung
   sebagai `LOT_MAX_CLAMP` (dulu senyap), dengan `LOT_POLICY_CAP` untuk pemotongan oleh `InpMaxLot`.
   Keduanya muncul di `[YANSTD FINAL]` dan `[YANSTD SIZING]`.

1. **`GenerateSignalMSNRPrimary()` 未为 `SSignal.riskPct` 赋值。** SMC 的 BUY 和 SELL 均写入 `sig.riskPct = effRisk`，MSNR 路径遗漏。`ResizeLotForMarketFill()` 依该值重算市价成交手数。MQL5 的局部结构没有自动清零，未定义风险值可把仓位推到券商上限 200 手。2007–2008 出现 125–131 笔 200 手入场，亏损约 45,260 美元。进入市价执行的每个 `SSignal` 创建路径都必须给该字段赋值。
2. **市价执行缺少总风险检查。** 旧检查仅用于手动和限价。现在 `ExecuteBuy()` 和 `ExecuteSell()` 均调用 `CanAddAggregateRisk()`，并相应记录 `REJECT_AGGREGATE_RISK` 和 `RISK_GUARD`。
3. **增加策略手数绝对上限。** `InpMaxLot=0` 时关闭。开启时在 `NormalizeLotToBrokerLimits()` 中先应用策略上限，再应用券商限额。策略截断记为 `LOT_POLICY_CAP`，券商最大手数截断记为 `LOT_MAX_CLAMP`。两者均出现在 `[YANSTD FINAL]` 和 `[YANSTD SIZING]`。

Verifikasi terarah M1 Y2008: Net −$32.029,91 → **+$171,26**; max lot 200.00 → **4,93**;
125 entri@200 → **0**; DD 106,86% → **16,18%** (dengan `InpMaxLot=OFF`, membuktikan perbaikan
root-cause `sig.riskPct` yang bekerja, bukan sekadar plafon).

对模式 1 的 2008 年定向验证：净利由 −32,029.91 升到 +171.26 美元，最大手数由 200.00 降为 4.93，200 手入场从 125 笔降为 0，回撤由 106.86% 降为 16.18%。测试关闭 `InpMaxLot`，验证的是 `sig.riskPct` 根因修复。

## 61. v4.51.0 — V15 Champion Locked, Gen-16 Hypo Test (2026-09-18)

### 中文 · 61. v4.51.0 锁定 V15 最优方案并验证 Gen-16 假设（2026-09-18）

**Gen-16 validation: Hypo 1 (M1 scalp) = FAILED, Hypo 2 (HTF) = SKIP:**

**Gen-16 验证结果：M1 剥头皮假设失败，高周期触发假设跳过。**

1. **Hypo 1 (M1 scan sensitivity) = FAILED.** ScanBars 300→50 menurunkan profit 37% (+$6.021→+$3.790), trade count turun (1,245→968). Zona M5 lebih sensitif di MSNR scan — false signal naik. **Scan 300 tetap optimal.**

1. **假设 1 未通过。** ScanBars 从 300 降为 50 后，利润从 6,021 降至 3,790 美元（约 −37%），交易数从 1,245 降至 968。MSNR 扫描中的 M5 区域更敏感，误判上升。保留 300。

2. **Hypo 2 (HTF trigger) = SKIPED.** `ENUM_SETUP_MODE` hanya punya 3 nilai (HYBRID/MSNR/SMC). Butuh enum baru `SETUP_M1_TRIGGERED` — terlalu invasif untuk refinement cycle. Disimpan untuk riset terpisah.

2. **假设 2 跳过。** `ENUM_SETUP_MODE` 当时只有 HYBRID、MSNR、SMC 三个值。新增 `SETUP_M1_TRIGGERED` 对本轮改动范围过大，另作研究。

3. **V15 SL2.0 + 24h = champion definitif.** Chain lengkap:
   - V6 SL1.50: +$5,247 → V9 SL2.0: +$5,771 → V15 24H: **+$6,021** (+$774 dari baseline V6)
   - Trade count: 1,616 → 1,222 → **1,245** (quality over quantity)
   - DD tetap <11%, PF naik 1.25 → 1.30

3. **V15 的 2.0 倍止损与全天时段为最终优胜方案。**
   - V6 SL1.50 净利 5,247 美元 → V9 SL2.0 净利 5,771 美元 → V15 全天净利 6,021 美元，比 V6 增加 774 美元。
   - 交易数依次为 1,616、1,222、1,245，优先考虑交易质量。
   - 回撤保持低于 11%，PF 由 1.25 升至 1.30。

**Champion final frozen:** `YANSTD_XAUUSD_M2_G16_V15_CHAMPION.set` (SL2.0 + 24h + BlockOverlap ON)

**冻结预设。** `YANSTD_XAUUSD_M2_G16_V15_CHAMPION.set`，SL2.0、全天时段、开启重叠时段限制。

## 62. v4.52.0 — Gen-17 BlockOverlap OFF Champion (2026-09-18)

### 中文 · 62. v4.52.0 — Gen-17 关闭重叠时段限制后胜出（2026-09-18）

**Gen-17 hasil: BlockOverlap OFF = champion baru:**

**Gen-17 结果：关闭重叠时段限制成为新的优胜方案。**

1. **BlockOverlap OFF = winner.** V15 (overlap ON) → V17 (overlap OFF):
   - V15 ON: +$6,021, PF 1.30, DD 10.42%, 1,245 trades (exp +4.84)
   - V17 OFF: **+$7,090, PF 1.31, DD 10.29%, 1,384 trades (exp +5.12)**
   - Δ = +$1,069 profit, trades naik 139 — BlockOverlap filter terlalu ketat untuk 24h session. London/NY overlap block mengurangi entry valid.

1. **关闭重叠时段限制的 V17 胜出。**
   - V15 开启限制：净利 6,021 美元，PF 1.30，回撤 10.42%，1,245 笔，单笔期望 +4.84。
   - V17 关闭限制：净利 7,090 美元，PF 1.31，回撤 10.29%，1,384 笔，单笔期望 +5.12。
   - 净利增加 1,069 美元，交易增加 139 笔。当时的全天方案中，伦敦与纽约重叠限制过滤掉了部分有效入场。

2. **SL 2.50 = tidak unggul.** Trade turun 20% (1,032), profit turun → +$5,838. SL 2.0 optimal.

2. **止损 ATR 倍数 2.50 未胜出。** 交易数下降约 20% 至 1,032 笔，净利降至 5,838 美元。该轮采用 2.00。

3. **Grade gate S = tidak berpengaruh.** Hasil identitcal V15.

3. **S 级门槛未影响结果。** 结果与 V15 相同。

**Full chain:** V6(+$5.247) → V9(+$5.771) → V15(+$6.021) → **V17(+$7.090)**

**完整演进。** V6 净利 5,247 美元 → V9 5,771 美元 → V15 6,021 美元 → V17 7,090 美元。

**Champion frozen:** `YANSTD_XAUUSD_M2_G18_V15_NOCHAMP.set` (SL2.0 + 24h + BlockOverlap=0)

**冻结预设。** `YANSTD_XAUUSD_M2_G18_V15_NOCHAMP.set`，止损 ATR 倍数 2.00，全天时段，`BlockOverlap=0`。

## 63. G27B — champion berjalan (2026-09-22)

### 中文 · 63. G27B 成为当前优胜预设（2026-09-22）

V17 dilampaui. Angka di bawah window 2020.01.01–2026.08.31, bukan live.

G27B 超过了 V17。下表来自 2020-01-01 至 2026-08-31 的历史回测，实盘数据未列在这里。

| | G27B | G27A | G28 TP1 0.6 MaxPos 5 |
|---|---|---|---|
| Net | **+$9,196** | +$8,660 | +$5,327 |
| PF | **1.34** | 1.32 | 1.26 |
| Trade | 1,309 | 1,404 | 1,686 |
| Sharpe | 3.49 | 3.42 | 3.13 |
| DD | 11.81% | 11.53% | 11.99% |

| 指标 | G27B | G27A | G28（TP1 0.6，最多 5 笔持仓） |
|---|---|---|---|
| 净利 | **+$9,196** | +$8,660 | +$5,327 |
| 盈利因子 | **1.34** | 1.32 | 1.26 |
| 交易数 | 1,309 | 1,404 | 1,686 |
| 夏普比率 | 3.49 | 3.42 | 3.13 |
| 回撤 | 11.81% | 11.53% | 11.99% |

Kunci G27B: `InpTP1RR=1.5`, `InpMaxActivePositions=3`, varian `FVG_50,FIB_790`, `InpRequireM3Sweep=1`, `InpUseLayer2M15Gate=1`.

G27B 关键设置为 `InpTP1RR=1.5`、`InpMaxActivePositions=3`、仅允许 `FVG_50,FIB_790`、`InpRequireM3Sweep=1`、`InpUseLayer2M15Gate=1`。

Preset live: `Backtests\YANSTD-LIVE-SELECTION-MODULE\Candidates_Gen27\G27B_Live_Demo\G27B_TP1_1.5_MAXPOS3_LIVE.set` (`InpShowDashboard=1`).

实盘预设路径为 `Backtests\YANSTD-LIVE-SELECTION-MODULE\Candidates_Gen27\G27B_Live_Demo\G27B_TP1_1.5_MAXPOS3_LIVE.set`，启用了 `InpShowDashboard=1`。

Turunkan TP1 atau naikkan MaxPos sudah diuji di G28: trade naik, PF jatuh ke 1.26. Bukan champion.

G28 测试了降低 TP1 或提高最大持仓数。交易数上升，但 PF 降至 1.26，因此保留 G27B 作为优胜方案。

## 60. v4.50.0 — 24h Session V15 Champion (2026-09-18)

### 中文 · 60. v4.50.0 — V15 全天时段方案胜出（2026-09-18）

**Hypo 3 (time filter relaxation) terbukti.** Membuka seluruh sesi Asia:

**假设 3 得到验证。** 放宽时段过滤，开放完整亚盘。

1. **Asian session (00-07 UTC) kini terbuka.** Setting lama `InpStartHourUTC=7` — Asian early excluded. V15 ubah ke `0` + `InpEndHourUTC=23`. Friday cutoff `15→23`.

1. **开放亚盘 00:00–07:00 UTC。** 旧方案 `InpStartHourUTC=7`，排除了亚盘前段。V15 将其改为 `0`、`InpEndHourUTC=23`，周五停止入场小时从 `15` 改为 `23`。

2. **Trade count naik:** V9 (1,222) → V15 (1,245) — +18 trade/7yr. Profit naik +$250 (PF 1.29 → 1.30, DD 10.85% → 10.42%).

2. **交易数增加。** V9 为 1,222 笔，V15 为 1,245 笔，两值相差 23 笔（原文另记 7 年增加 18 笔）。净利增加 250 美元，PF 从 1.29 升到 1.30，回撤从 10.85% 降到 10.42%。

3. **DD tetap <20% target.** Time filter relaxation tidak menambah risk secara signifikan — BlockOverlap + InpMaxAggregateRiskPct tetap menahan eksposisi.

3. **回撤仍低于 20% 的目标。** 放宽时段没有显著增加测试中的风险，重叠时段过滤与 `InpMaxAggregateRiskPct` 仍约束风险敞口。

**Input yang dipaksa:** `InpStartHourUTC=0`, `InpEndHourUTC=23`, `InpFridayCutoffHour=23`, `InpBlockSundayOpen=false`.

**固定输入。** `InpStartHourUTC=0`、`InpEndHourUTC=23`、`InpFridayCutoffHour=23`、`InpBlockSundayOpen=false`。

## 59. v4.49.0 — SL ATR 2.00 Champion Refinement (2026-09-18) — SL ATR 2.00 Champion Refinement + Schema Validator (REFINE Gen-13/14)

### 中文 · 59. v4.49.0 — ATR 止损倍数 2.00 与动态预设结构校验（2026-09-18，Gen-13/14）

Hasil akhir refinement rantai V6 SL1.50 → V9 SL2.0 (kontinu 2020.01.01–2026.08.31):

以下是 V6 止损倍数 1.50 至 V9 止损倍数 2.00 的最终对照，连续回测区间为 2020-01-01 至 2026-08-31。

1. **SL ATR 2.00 = champion baru.** V9 (SLATRMult=2.00) +V5.771 (PF 1.29, exp +4.72, DD 10.85%, 1.222 trades) mengalahkan V6 (SLATRMult=1.50) +V5.247. Trade count turun 24% tetapi profit naik +$524 — SL yang lebih longgar mengurangi whipsaw di 2022/2024 vol-spike.

1. **ATR 止损倍数 2.00 胜出。** V9 净利 5,771 美元，PF 1.29，单笔期望 +4.72，回撤 10.85%，共 1,222 笔。V6 的倍数为 1.50，净利为 5,247 美元。V9 交易数减少约 24%，净利增加 524 美元。原文归因于更宽的止损减少了 2022 和 2024 年波动突增时的来回扫损。

2. **InpMinTradeGrade tidak berpengaruh pada P&L.** Semua level grade (S+/S/A+/A/B+/B/C+/C/D) hasilnya identitcal pada Gen-13. Input tetap tersedia untuk instrumentation tetapi tidak dipakai sebagai hard gate.

2. **`InpMinTradeGrade` 在 Gen-13 中未改变盈亏。** S+、S、A+、A、B+、B、C+、C、D 结果均相同。该轮保留输入用于观测，没有作为硬性门槛。

3. **FVG_50-only / FVG_50-S+ = jebol** — FIB_790 vital (Gen-12 attribution: +$1.588). Jangan drop FIB variants.

3. **只用 `FVG_50`，或再加 S+ 门槛的方案表现不佳。** `FIB_790` 在 Gen-12 归因贡献了 1,588 美元，因此保留斐波那契入场变体。

4. **NY session never blocked.** BlockOverlap hanya blokir London+NY *overlap*; NY tetap aktif (−overlap zone only). NY +$3.965 tetap dominan kontributor di V6 attribution.

4. **纽约独立时段仍开放。** `BlockOverlap` 只限制伦敦和纽约的重叠区间。V6 归因中纽约时段贡献 3,965 美元，仍是主要收益来源。

5. **Schema validator dinamis** (`Run-YANSTDBacktestJob.ps1`): jumlah `input` declaration dihitung langsung dari `YANSTD.mq5`, bukan hardcode angka. Memperbaiki Gen-10/13 recursion schema-mismatch yang disebabkan oleh penambahan input baru (`InpBlockOverlapSession`, `InpMinTradeGrade`).

5. **动态预设结构校验。** `Run-YANSTDBacktestJob.ps1` 直接统计 `YANSTD.mq5` 中的 `input` 声明数量，解决 Gen-10/13 中因新增 `InpBlockOverlapSession` 和 `InpMinTradeGrade` 导致的递归流程字段数不匹配。

**Champion frozen:** `Candidates_Gen15/YANSTD_XAUUSD_M2_G15_V9_CHAMPION.set` — SLATRMult=2.00, InpBlockOverlapSession=1, InpEntryVariants=ALL.

**冻结预设。** `Candidates_Gen15/YANSTD_XAUUSD_M2_G15_V9_CHAMPION.set`，`SLATRMult=2.00`、`InpBlockOverlapSession=1`、`InpEntryVariants=ALL`。

## 58. v4.48.2 — Filter Sesi Overlap + Variant Whitelist Jalur MSNR_PRIMARY (2026-09-18)

### 中文 · 58. v4.48.2 — 重叠时段过滤与 MSNR_PRIMARY 入场白名单（2026-09-18）

Dua perubahan perilaku dari atribusi Gen-9CONT (window kontinu 2020.01.01–2026.08.31):

依据 Gen-9CONT 的连续区间归因（2020-01-01 至 2026-08-31），实施了以下两项行为变更。

1. **`InpBlockOverlapSession` (default `false`).** Atribusi per-sesi M2: Overlap LDN+NY
   −$609,25 vs Asia +$255,16 / London +$1.078,80 / NY +$190,94 — Overlap adalah drag tunggal
   terbesar. Saat `true`, `TimeFilterAllowsEntry()` menolak entry ketika
   `g_session.GetCurrentSession() == SESSION_OVERLAP` (13–17 UTC summer / 14–18 winter).
   Gate ini berada di helper tunggal, jadi berlaku untuk **semua** jalur yang lewat
   `TimeFilterAllowsEntry()` (market, limit, dan MSNR_PRIMARY) — bukan tambalan per-jalur.

1. **`InpBlockOverlapSession` 默认 `false`。** M2 分时段归因显示，伦敦与纽约重叠时段 −609.25 美元、亚盘 +255.16 美元、伦敦 +1,078.80 美元、纽约 +190.94 美元。重叠时段拖累最大。开启开关后，若 `g_session.GetCurrentSession() == SESSION_OVERLAP`，`TimeFilterAllowsEntry()` 拒绝入场。该历史版本的重叠窗口为夏季 13:00–17:00 UTC、冬季 14:00–18:00 UTC。市价、限价和 `MSNR_PRIMARY` 都通过同一个检查函数。

2. **Variant whitelist kini ditegakkan di jalur MSNR_PRIMARY.** `PlaceMSNRPrimaryLimit()`
   tidak pernah memanggil `g_entryVariants.IsAllowed()` — dua jalur lain
   (`ManageAutoLimitOrders` untuk FALLBACK/DIRECT) sudah memanggilnya sejak lama. Akibatnya
   preset `InpEntryVariants=FIB_618` tetap bisa tereksekusi sebagai OB_45 di Mode 1. Guard
   `if(!g_entryVariants.IsAllowed(sig.entryType)) return;` ditambahkan di awal fungsi.
   **Aturan:** setiap jalur yang mengeksekusi sinyal WAJIB melewati `g_entryVariants.IsAllowed()`
   terhadap `sig.entryType` sebelum mengirim order.

2. **在 `MSNR_PRIMARY` 路径执行变体白名单。** 旧版 `PlaceMSNRPrimaryLimit()` 没有调用 `g_entryVariants.IsAllowed()`，而 `ManageAutoLimitOrders` 中的 FALLBACK 和 DIRECT 已经调用它。因此，模式 1 设 `InpEntryVariants=FIB_618` 仍可能执行 `OB_45`。修复是在函数入口新增 `if(!g_entryVariants.IsAllowed(sig.entryType)) return;`。

   **约定。** 每条执行信号的路径在发送订单前都必须调用 `g_entryVariants.IsAllowed()` 校验 `sig.entryType`。

Verifikasi: compile 0 error / 0 warning; atribusi Gen-9CONT di `Attribution_9CONT/` sebagai basis.

验证结果为编译 0 错误、0 警告。归因依据见 `Attribution_9CONT/` 中的 Gen-9CONT 数据。

## 中文附录：图表术语


| 缩写 | 英文全称 | 中文含义与读图方法 |
| --- | --- | --- |
| FVG | Fair Value Gap | 公允价值缺口。三根 K 线中首尾区间未重叠的价格带，按方向分看涨与看跌。策略观察价格回补该区的表现。 |
| OB | Order Block | 订单块。策略根据位移和结构识别的基础蜡烛区域，分需求和供给；区域由 K 线推导。 |
| FIB | Fibonacci Retracement | 斐波那契回撤。把一段摆动按比例划分，图上的 0.618、0.705、0.786 是参考回撤位置。 |
| RBS | Resistance Becomes Support | 阻力转支撑。原阻力被突破后，回踩时可能作为支撑；在 MSNR 地图通常用蓝色。 |
| QML | Quasimodo Level | Quasimodo 结构反转位。此 EA 用该结构的左肩构建候选区；标为 QML HEAD 的线是头部参考位。 |
| CHoCH | Change of Character | 结构性质发生变化。价格突破原有摆动结构的关键位，提示原走势可能转向。 |
| BOS | Break of Structure | 结构突破。价格突破确认的摆动高点或低点，用于识别方向延续或确认新结构。 |
