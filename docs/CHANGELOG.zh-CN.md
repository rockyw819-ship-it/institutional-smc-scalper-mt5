## 4.50.0 — Full 24h Session + V15 Champion Refinement (2026-09-18)

## 4.50.0 — 全天时段与 V15 优胜优化（2026-09-18）

**REFINE Gen-15: V9 SL2.0 → V15 24h Session:**

**Gen-15 优化。** 从 V9 的 SL2.0 到 V15 全天时段。

1. **24h trading session (Hypo 3) = champion baru.** V9 (time-filtered 07:00-19:00 UTC) → V15 (00:00-23:59 UTC)
   - V9 SL2.0: +$5,771, PF 1.29, DD 10.85%, 1,222 trades, exp +4.72
   - V15 24H: **+$6,021, PF 1.30, DD 10.42%, 1,245 trades, exp +4.84**
   - Δ = +$250 profit tambahan, trades naik 18, DD turun 0.43% — scalping volume + precision sekaligus.

1. **全天时段（假设 3）成为优胜方案。** V9 限制在 07:00–19:00 UTC，V15 扩至 00:00–23:59 UTC。
   - V9 净利 $5,771，PF 1.29，回撤 10.85%，1,222 笔，期望 4.72。
   - V15 净利 $6,021，PF 1.30，回撤 10.42%，1,245 笔，期望 4.84。
   - 净利增加 $250，原文记交易增加 18 笔，回撤下降约 0.43 个百分点。

2. **Session filter relaxation:** `InpStartHourUTC=7` → `0`, `InpEndHourUTC=19` → `23`, `InpFridayCutoffHour=15` → `23`. Asian session (00-07 UTC) kini terbuka penuh. DD tetap <20%.

2. **放宽时段。** 起始 UTC 小时 7→0，结束 19→23，周五停止新仓 15→23。开放 00–07 UTC 亚洲时段，回撤依旧低于 20%。

3. **Hypo 1 (M1 scalping) & Hypo 2 (HTF trigger) disimpan.** V15 champion bekas V9 frozen, hanya time-filter diperluas.

3. **保留假设 1（M1 剥头皮）及假设 2（高周期触发）。** V15 从冻结的 V9 出发，只扩展时段。

**Champion frozen:** `Candidates_Gen15/YANSTD_XAUUSD_M2_G16_V15_CHAMPION.set` (SL2.0 + 24h + BlockOverlap)

**冻结预设** `Candidates_Gen15/YANSTD_XAUUSD_M2_G16_V15_CHAMPION.set`（SL2.0、全天、限制重叠时段）。

## 4.52.0 — V17 Champion + BlockOverlap OFF (2026-09-18)

## 4.52.0 — V17 优胜并关闭重叠时段限制（2026-09-18）

**REFINE Gen-17: BlockOverlap OFF = new champion:**

**Gen-17 优化。** 关闭重叠时段限制成为优胜方案。

1. **BlockOverlap OFF = winner.** V15 (overlap ON) +$6.021 → V15 (overlap OFF) **+$7.090** (+$1,069, trades +139)
   - V15 overlap ON: +$6,021, PF 1.30, DD 10.42%, 1,245 trades
   - V17 overlap OFF: **+$7,090, PF 1.31, DD 10.29%, 1,384 trades**
   - BlockOverlap mengurangi entry opportunity — confluence filter terlalu ketat untuk 24h session

1. **关闭重叠时段限制后胜出。** 净利由 $6,021 升到 $7,090（+$1,069，+139 笔）。
   - V15 开启限制时 PF 1.30、回撤 10.42%、1,245 笔。
   - V17 关闭限制时 PF 1.31、回撤 10.29%、1,384 笔。
   - 原文认为重叠限制降低了全天交易方案的入场机会。

2. **SL 2.50 = tidak unggul.** Trade count turun 20% (1,032), profit turun ke +$5,838. SL 2.0 optimal.

2. **SL 2.50 未胜出。** 交易数降至 1,032，净利降至 $5,838。保留 SL 2.0。

3. **Champion final:** V15 SL2.0 + 24h + BlockOverlap OFF → **+$7,090**

3. **最终优胜。** V15 SL2.0、全天、关闭重叠限制，净利 $7,090。

**Champion frozen:** `Candidates_Gen18/YANSTD_XAUUSD_M2_G18_V15_NOCHAMP.set`

**冻结预设** `Candidates_Gen18/YANSTD_XAUUSD_M2_G18_V15_NOCHAMP.set`。

## 4.52.0 — V17 Champion Final + Gen-21 Micro-opts Null Result (2026-09-18)

## 4.52.0 — V17 最终优胜及 Gen-21 微调无效（2026-09-18）

**REFINE Gen-21: micro-optimization test — both kandidat identitcal V17:**

**Gen-21 微调测试。** 两个候选结果均与 V17 相同。

1. **Session 01-22 UTC (avoid rollover noise) = NO EFFECT.** A: session 01-22 UTC = +$7,090, PF 1.31, DD 10.29%, 1,384 trades — bit-for-bit identitcal V17.

1. **01–22 UTC 时段微调无影响。** 方案 A 为净利 $7,090、PF 1.31、回撤 10.29%、1,384 笔，与 V17 一致。

2. **FVG tolerance 0.020 (super precision) = NO EFFECT.** B: FVG 0.020 = +$7,090, PF 1.31, DD 10.29%, 1,384 trades — identitcal.

2. **FVG 容差 0.020 无影响。** 方案 B 的净利、PF、回撤与成交数也完全相同。

**Conclusion:** V17 (SL2.0 + 24h + BlockOverlap OFF) = champion definitif. Trade chain final: V6(+$5,247) → V9(+$5,771) → V15(+$6,021) → **V17(+$7,090)** — +$1,843 improvement. Tidak ada ruang refine tambahan.

**结论。** V17（SL2.0、全天、关闭重叠限制）胜出。净利从 V6 的 $5,247 到 V9 的 $5,771，再到 V15 的 $6,021 及 V17 的 $7,090，累计增加 $1,843。原文认为没有进一步微调空间。

**Champion final:** `YANSTD_XAUUSD_M2_G18_V15_NOCHAMP.set` (SLATRMult=2.00, BlockOverlap OFF, 24h session)

**最终预设** `YANSTD_XAUUSD_M2_G18_V15_NOCHAMP.set`（SL ATR 倍数 2.00、关闭重叠限制、全天时段）。

## 4.54.0 — Gen-25 Multi-Entry Trade Count Optimization (2026-09-18)

## 4.54.0 — Gen-25 多入场交易数优化（2026-09-18）

**REFINE Gen-25: Naik trade count via early TP1 + multi-layer (no code change):**

**Gen-25 优化。** 使用提前 TP1 及多层入场增加交易数，无需修改代码。

| Kandidat | MultiLayer | TP1 RR | Profit | PF | DD | Trades | Exp | vs V17 |
|---|---|---|---|---|---|---|---|---|
| V17 champion | 1 | 0.9 | **+$7,090** | 1.31 | 10.29% | 1,384 | 5.12 | — |
| G25A: ML2 dist15 | 2 | 0.9 | +$7,022 | 1.28 | 11.36% | 1,500 | 4.68 | −$68, +116 trades |
| G25B: TP1 0.6 | 1 | 0.6 | +$6,197 | 1.25 | 11.53% | **1,944** | 3.19 | −$893, **+560 trades** |

| 候选 | 多层 | TP1 R | 净利 | PF | 回撤 | 交易数 | 期望 | 相对 V17 |
|---|---|---|---|---|---|---|---|---|
| V17 基准 | 1 | 0.9 | $7,090 | 1.31 | 10.29% | 1,384 | 5.12 | — |
| G25A：两层、距离 15 | 2 | 0.9 | $7,022 | 1.28 | 11.36% | 1,500 | 4.68 | −$68，+116 笔 |
| G25B：TP1 0.6 | 1 | 0.6 | $6,197 | 1.25 | 11.53% | 1,944 | 3.19 | −$893，+560 笔 |

**Findings:**
- **G25B breakout:** TP1 RR 0.9→0.6 = position recycle lebih cepat → 1,944 trades (+40%)
- Profit sacrificed −$893, exp 5.12→3.19 — quality tradeoff
- **G25A balanced:** ML2 dist15 piplining = 1,500 trades, profit −$68 (minimal)

**发现。**

- G25B 将 TP1 从 0.9R 改为 0.6R，加快仓位周转，达到 1,944 笔（+40%）。
- 净利减少 $893，期望由 5.12 降至 3.19，存在质量取舍。
- G25A 以两层、间隔 15 的方案达到 1,500 笔，净利仅减 $68。

**Trade count progression:** V17(1,384) → G25A(1,500) → **G25B(1,944)**

**交易数变化。** V17 1,384 → G25A 1,500 → G25B 1,944。

**Next step:** 2,000+ trades butuh multi-TF parallel entry (code change). V17 tetap profit champion.

**下一步。** 超过 2,000 笔需要改代码实现多周期并行入场；V17 保持净利优胜。

**Champion final (saat itu):** `YANSTD_XAUUSD_M2_G18_V15_NOCHAMP.set` (profit: +$7,090) | volume: `G25B` (1,944 trades). Dilampaui G27B — entri berikutnya.

**当时优胜。** V17 预设净利 $7,090；交易数优胜为 G25B，共 1,944 笔。后续被 G27B 超越。

## 4.52.0 — G27B champion berjalan (2026-09-22)

## 4.52.0 — 当前优胜预设 G27B（2026-09-22）

Bukan rilis kode baru. `YANSTD_VERSION` tetap `4.52.0`. Gen-26 multi-entry loop sudah dihapus dari source.

这是预设变更，`YANSTD_VERSION` 仍是 `4.52.0`。Gen-26 多入场循环已从源码移除。

| | Net | PF | Trade | Sharpe | DD |
|---|---|---|---|---|---|
| G27B TP1 1.5 MaxPos 3 | **+$9,196** | **1.34** | 1,309 | 3.49 | 11.81% |
| G27A TP1 1.2 MaxPos 2 | +$8,660 | 1.32 | 1,404 | 3.42 | 11.53% |
| G28 TP1 0.6 MaxPos 5 = MaxPos 6 | +$5,327 | 1.26 | 1,686 | 3.13 | 11.99% |

| 变体 | 净利 | PF | 交易数 | 夏普 | 回撤 |
|---|---|---|---|---|---|---|
| G27B TP1 1.5 最大仓位 3 | $9,196 | 1.34 | 1,309 | 3.49 | 11.81% |
| G27A TP1 1.2 最大仓位 2 | $8,660 | 1.32 | 1,404 | 3.42 | 11.53% |
| G28 TP1 0.6 最大仓位 5 或 6 | $5,327 | 1.26 | 1,686 | 3.13 | 11.99% |

**Champion:** `G27B_TP1_1.5_MAXPOS3_LIVE.set`. V17 dan G25B bukan champion lagi. MaxPos 5 dan 6 menghasilkan angka yang sama.

**优胜预设** `G27B_TP1_1.5_MAXPOS3_LIVE.set`。G27B 超过 V17 与 G25B，最大仓位 5 和 6 的结果相同。
