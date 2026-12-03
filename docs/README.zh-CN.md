# Smart Money Concepts (SMC) & ICT Trading Expert Advisor for MetaTrader 5 (MT5)

# MetaTrader 5（MT5）的聪明钱概念（SMC）与 ICT 自动交易 EA

[![MetaTrader 5](https://img.shields.io/badge/Platform-MetaTrader%205%20(MT5)-0078D7?logo=windows&logoColor=white)](https://www.metatrader5.com/)
[![MQL5](https://img.shields.io/badge/Language-MQL5%20%7C%20C%2B%2B%20Syntax-orange.svg)](https://www.mql5.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![Asset: Gold / XAUUSD](https://img.shields.io/badge/Pair-XAUUSD%20%7C%20Gold-ffd700.svg)](https://www.tradingview.com/symbols/XAUUSD/)
[![Trading Strategy](https://img.shields.io/badge/Strategy-Smart%20Money%20Concepts%20(ICT)%20%2B%20MSNR-blueviolet)](ARCHITECTURE.md)
[![Backtest Verified](https://img.shields.io/badge/Verified%20Backtest-100%25%20Real%20Ticks%20(PF%201.42)-success)](#-verified-backtest-performance--strategy-tester-results)

<div align="center">
  <img src="../images/social-preview.png" alt="YANSTD Institutional SMC Scalper MetaTrader 5 Expert Advisor" width="100%"/>
</div>

**YANSTD** is an open-source, institutional-grade **Smart Money Concepts (SMC)** and **Inner Circle Trader (ICT)** automated trading Expert Advisor (EA) built for **MetaTrader 5 (MT5)**. Engineered specifically for **Gold (XAUUSD)** intraday scalping, it combines algorithmic **Liquidity Sweeps**, **Order Blocks (OB)**, **Fair Value Gaps (FVG)**, and **Market Structure Support & Resistance (MSNR)** with zero martingale and strict mathematical risk management.

**YANSTD** 是为 **MetaTrader 5（MT5）** 开发的开源自动交易 EA，采用机构交易风格的**聪明钱概念（SMC）**和 **Inner Circle Trader（ICT）** 方法。它专为**黄金（XAUUSD）**日内剥头皮设计，结合算法识别的**流动性扫荡**、**订单块（OB）**、**公允价值缺口（FVG）**和**市场结构支撑与阻力（MSNR）**，采用严格的量化风险管理，不使用马丁格尔。

---

## 📈 Live Strategy Tester Equity Curve (2025–2026)

## 策略测试器净值曲线（2025–2026）

<div align="center">
  <img src="../images/equity-curve-2025-2026.png" alt="MetaTrader 5 Equity Curve & Deposit Load" width="850"/>
  <p><em>Figure 1: Verified MetaTrader 5 Strategy Tester Balance/Equity Curve ($10k to $17k+) and Deposit Load graph showing strictly controlled margin utilization (<0.6% load, zero martingale/grid).</em></p>
</div>

图 1。MT5 策略测试器的余额和净值曲线从 1 万美元升至 1.7 万美元以上，资金占用图显示保证金占用率低于 0.6%，且无马丁格尔或网格。

---

## 🖥️ Interactive On-Chart HUD & Terminal Dashboard

## 图表交互 HUD 与终端面板

YANSTD features a built-in, lightweight native GUI overlay built directly on top of MetaTrader 5's chart engine (`GUI/ControlPanel.mqh` and `GUI/StatsDashboard.mqh`). It provides institutional-grade telemetry, real-time risk budgeting, and manual intervention controls without external software.

YANSTD 将轻量级原生 GUI 直接叠加在 MetaTrader 5 图表引擎上（`GUI/ControlPanel.mqh` 和 `GUI/StatsDashboard.mqh`）。它无需外部软件即可提供细粒度运行数据、实时风险预算和人工干预控件。

<div align="center">
  <img src="../images/dashboard-hud-overview.png" alt="YANSTD MetaTrader 5 HUD Dashboard Overview" width="850"/>
  <p><em>Figure 2: Full On-Chart HUD Dashboard with real-time KPI metrics, on-chart equity curve, MTF Trend Meter, Signal Status scanner, and bottom execution dock.</em></p>
</div>

图 2。完整图表 HUD 包括实时指标、净值曲线、多周期趋势表、信号扫描和底部执行栏。

### Dashboard Capabilities & Modules

### 面板功能与模块

1. **Top KPI Metric Cards**: Live tracking of Closed Trades, Win Rate radial gauge, Profit Factor, Recovery Factor, and Balance/Equity Drawdown.
2. **Signal Status Monitor**: Real-time multi-timeframe cascade tracker (`SCANNING M15 > M5 > M3`), session killzone indicator (Asian/London/NY), and macroeconomic event status (`News: CLEAR`).
3. **Multi-Timeframe (MTF) Trend Meter**: Live momentum and structural alignment scoring across **M3, M5, M15, M30, H1, and H4** with directional confluence calculation and confidence rating.
4. **Execution & Risk Dock**: One-click risk allocation presets (`0.5%`, `1.0%`, `1.5%`, `2.0%`), automated lot sizing stepper, manual Limit/Cut/Delete actions, and an emergency `CLOSE ALL` circuit breaker.

1. **顶部指标卡**展示已平仓交易、环形胜率表、盈利因子、恢复因子及余额和净值回撤。
2. **信号状态**实时跟踪 M15 → M5 → M3 的多周期扫描、亚盘/伦敦/纽约的交易时段及宏观事件状态（如 `News: CLEAR`）。
3. **多周期趋势表**对 M3、M5、M15、M30、H1、H4 的动量和结构一致性实时评分，并计算方向一致度和置信评级。
4. **执行及风控栏**提供 0.5%、1.0%、1.5%、2.0% 一键风险档位、手数调节控件、手动挂限价单、减仓、删除，以及紧急全部平仓。

<div align="center">
  <img src="../images/dashboard-modals-calendar.png" alt="YANSTD Interactive Performance Calendar and Daily Summary" width="850"/>
  <p><em>Figure 3: Floating modal windows displaying the interactive Monthly Trading Calendar and Daily Performance Summary with radial win-rate & drawdown gauges.</em></p>
</div>

图 3。浮动窗口显示交互式月度交易日历、每日业绩摘要及环形胜率和回撤表。

5. **Floating Analytical Modals**:
   - **Performance Calendar**: Visual month-at-a-glance P&L calendar tracking daily closed trades, win rate percentage, and gross dollar profit.
   - **Daily Summary**: Detailed daily analytics breakdown with radial drawdown ring, total pips, executed volume, and starting vs. ending balance.

5. **浮动分析窗口**
   - **业绩日历**按月显示每日盈亏、已平仓交易数、胜率和美元毛收益。
   - **每日摘要**展示详细日度指标，包括环形回撤、总点数、成交手数、期初和期末余额。

---

## 📊 Verified Backtest Performance & Strategy Tester Results

## 已验证的历史回测与策略测试器结果

### 1. Multi-Year Benchmark (Real Ticks 2020–2026)

### 1. 多年基准（2020–2026 年真实 tick）

Tested on **XAUUSD.FXSPREAD** using 100% real tick data, execution spread emulation, and fixed lot sizing ($10,000 baseline):

在 **XAUUSD.FXSPREAD** 上使用 100% 真实 tick、模拟执行点差和固定手数测试，基准本金为 10,000 美元。

| Metric | L5 High-Precision Scalper (`L5_SCALPING_M2.set`) | G27B Core Champion (`G27B_CHAMPION_XAUUSD.set`) |
|---|---|---|
| **Timeframe** | **M3** | **M3** |
| **Testing Period** | **2020.01.01 – 2026.08.31 (6.5 Years)** | **2020.01.01 – 2026.08.31 (6.5 Years)** |
| **Initial Deposit** | $10,000.00 | $10,000.00 |
| **Total Net Profit** | **+$11,962.86** (+119.6%) | **+$9,196.81** (+91.9%) |
| **Profit Factor (PF)** | **1.42** | **1.34** |
| **Max Equity Drawdown** | **10.22%** | **11.81%** |
| **Total Closed Trades** | **1,353** | **1,309** |
| **Win Rate** | **62.1%** | **60.8%** |
| **Risk / Reward Ratio (RRR)** | Dynamic Structural (Avg 1:1.8) | Dynamic Structural (Avg 1:1.6) |
| **Lot Sizing Model** | 0.10 Fixed Lot (Non-Compounding) | 0.10 Fixed Lot (Non-Compounding) |

| 指标 | L5 高精度剥头皮（`L5_SCALPING_M2.set`） | G27B 核心优胜策略（`G27B_CHAMPION_XAUUSD.set`） |
|---|---|---|
| 周期 | M3 | M3 |
| 测试时段 | 2020.01.01–2026.08.31（原文记 6.5 年） | 2020.01.01–2026.08.31（原文记 6.5 年） |
| 初始入金 | $10,000.00 | $10,000.00 |
| 总净利润 | +$11,962.86（+119.6%） | +$9,196.81（+91.9%） |
| 盈利因子 | 1.42 | 1.34 |
| 最大净值回撤 | 10.22% | 11.81% |
| 已平仓交易总数 | 1,353 | 1,309 |
| 胜率 | 62.1% | 60.8% |
| 风险收益比 | 动态结构（平均 1:1.8） | 动态结构（平均 1:1.6） |
| 手数模型 | 固定 0.10 手（不复利） | 固定 0.10 手（不复利） |

---

### 2. Strategy Tester Statistical Audit (100% History Quality)

### 2. 策略测试器统计审核（历史质量 100%）

<div align="center">
  <img src="../images/strategy-tester-report.png" alt="MetaTrader 5 Strategy Tester Detailed Report" width="850"/>
  <p><em>Figure 4: Complete MetaTrader 5 Strategy Tester Report Breakdown with execution distribution, profit factor, drawdown metrics, and session trade heatmaps.</em></p>
</div>

图 4。完整 MT5 测试报告包括执行分布、盈利因子、回撤与交易时段热力图。

| Statistical Parameter | Value | Institutional Significance |
|---|---|---|
| **History Quality** | **100%** | Tested with **133,828,792 real ticks** across 196,096 bars. Zero bar synthetic extrapolation. |
| **Gross Profit / Loss** | **$31,456.99 / -$24,623.32** | Substantial positive gross expectancy over sample. |
| **Sharpe Ratio** | **8.50** | Exceptionally high risk-adjusted returns with low return variance. |
| **Recovery Factor** | **3.30** | Net profit is 3.3x greater than maximal dollar drawdown. |
| **Max Equity Drawdown** | **11.29% ($2,071.34)** | Low equity drawdown relative to capital growth. |
| **Total Trades / Deals** | **1,431 Trades / 2,385 Deals** | Large sample size demonstrating statistical significance ($p < 0.001$). |
| **Win Rate** | **50.17% (718 Wins / 713 Losses)** | Balanced win rate with asymmetrical payout. |
| **Asymmetric Payoff** | **$936.72 Largest Win vs. -$120.05 Largest Loss** | The strategy limits downside with hard structural stops while letting runners ride to structural POIs. |
| **Average Win / Loss** | **+$43.81 / -$34.53** | Positive payoff ratio ($1.27 : 1$) creates durable compounding edge. |
| **Peak Session Liquidity** | **Hours 12:00 – 14:00 UTC** | Confirms alignment with the London / New York overlap session killzones. |

| 统计量 | 数值 | 原文解读 |
|---|---|---|
| 历史质量 | 100% | 在 196,096 根 K 线上测试 133,828,792 个真实 tick，无合成 K 线外推。 |
| 毛利润 / 毛亏损 | $31,456.99 / -$24,623.32 | 样本期内有明显正向毛收益期望。 |
| 夏普比率 | 8.50 | 风险调整后收益很高，收益方差很低。 |
| 恢复因子 | 3.30 | 净利润为最大美元回撤的 3.3 倍。 |
| 最大净值回撤 | 11.29%（$2,071.34） | 相对资金增长，净值回撤较低。 |
| 交易 / 成交总数 | 1,431 笔交易 / 2,385 笔成交 | 原文称样本量足以体现统计显著性（$p < 0.001$）。 |
| 胜率 | 50.17%（718 赢 / 713 输） | 胜负相近，盈亏金额不对称。 |
| 非对称盈亏 | 最大盈利 $936.72 / 最大亏损 -$120.05 | 刚性结构止损控制亏损，剩余仓位持有至对侧结构关注区。 |
| 平均盈亏 | +$43.81 / -$34.53 | 原文认为 1.27:1 的盈亏金额比提供了长期复利优势。 |
| 流动性高峰 | 12:00–14:00 UTC | 与伦敦、纽约重叠活跃时段一致。 |

---

### 3. Strategy Tester Configuration & Input Environment

### 3. 策略测试器配置与输入环境

<div align="center">
  <img src="../images/strategy-tester-settings.png" alt="MetaTrader 5 Strategy Tester Configuration" width="850"/>
  <p><em>Figure 5: Real tick modeling setup on XAUUSD.FXSPREAD M3 timeframe with 1:2000 leverage.</em></p>
</div>

图 5。在 XAUUSD.FXSPREAD M3 上使用真实 tick 模型和 1:2000 杠杆。

<div align="center">
  <img src="../images/strategy-tester-inputs.png" alt="MetaTrader 5 Strategy Tester Input Parameters" width="850"/>
  <p><em>Figure 6: EA input parameters showing MSNR lookback, OTE Fibonacci 0.618–0.790 thresholds, King SNR HTF bias, and M15/M5/M3 ZigZag multi-timeframe engine.</em></p>
</div>

图 6。输入页显示 MSNR 回看范围、OTE 斐波那契 0.618–0.790、King SNR 高周期方向和 M15/M5/M3 ZigZag 引擎。

---

## 🧠 Algorithmic Architecture & Trading Mechanics

## 算法架构与交易机制

```
                       [ MULTI-TIMEFRAME PIPELINE ]

   Higher Timeframe Bias (H4 / H1)
   └── Unmitigated King SNR & Institutional Swing Trend
         │
   Intermediate Structure (M15)
   └── Order Block (OB) Identification via 3-Candle Displacement
   └── Fair Value Gap (FVG) Matrix (Detection, Overlap & Imbalance)
   └── Quasimodo Levels (QML) & Break of Structure (BOS)
         │
   Zone Refinement (M5)
   └── Nested Zone Containment Check (M5 Zone ⊆ M15 POI)
         │
   Execution Trigger (M3)
   └── Asian/London/NY Session Killzone Verification
   └── Liquidity Pool Sweep (High/Low of Previous Swings)
   └── Change of Character (CHoCH) Validation
   └── Quality Grader (Grades S/A/B Admitted, Grade D Rejected)
         │
   Order Execution & Trade Lifecycle
   ├── Limit Order placed at Consequent Encroachment (50% FVG) or OTE (0.786 FIB)
   ├── Hard Structural SL + Volatility Buffer
   └── Automated Multi-Stage Exit: 50% TP1 @ 1.5R -> Milestone BE Lock -> Opposing POI
```

---

## 🆚 Retail Grid EA vs. Institutional SMC EA

## 零售网格 EA 与机构风格 SMC EA 对照

| Feature | Typical Retail EA / Martingale | YANSTD SMC Algorithmic EA |
|---|---|---|
| **Stop Loss** | No Stop Loss or arbitrary wide SL | Hard structural SL on every order |
| **Position Sizing** | Exponential multiplier (Martingale) | Fixed fractional lot or fixed volume |
| **Deposit Load** | Escalates to 50%–100% during drawdown | Stays strictly under **0.6%** margin utilization |
| **Entry Logic** | Indicator crosses (RSI / MACD / Stoch) | Institutional liquidity sweeps & FVG mitigation |
| **Market Condition** | Only survives ranging/sideways markets | Trades with market structure across all market regimes |
| **Account Safety** | High catastrophic margin call risk | Controlled equity drawdown (Max <12%) |
| **Execution** | Market orders subject to slippage | Passive Limit Orders at optimal discount/premium |

| 功能 | 常见零售 EA / 马丁格尔 | YANSTD SMC 算法 EA |
|---|---|---|
| 止损 | 无止损或任意宽止损 | 每单使用刚性结构止损 |
| 仓位 | 指数倍增加（马丁格尔） | 固定风险比例或固定手数 |
| 保证金占用率 | 回撤时升至 50%–100% | 原文报告严格低于 0.6% |
| 入场 | 指标交叉（RSI / MACD / 随机指标） | 流动性扫荡与 FVG 缓解 |
| 市场环境 | 仅能在区间震荡市场维持 | 按市场结构应对各类市场环境 |
| 账户安全 | 有严重追缴保证金风险 | 原文报告最大净值回撤低于 12% |
| 执行 | 市价单受滑点影响 | 在目标折价或溢价位置挂被动限价单 |

---

## 🚀 Quick Start Guide (MetaTrader 5)

## 快速开始（MetaTrader 5）

### Prerequisites
- **MetaTrader 5 (MT5)** build 4000 or newer.
- **Broker**: Low-spread ECN or Raw Spread account (spread on XAUUSD <= 15-20 points).
- **Chart**: XAUUSD, Timeframe **M3** (or M5).

### 前置条件

- MT5 构建号 4000 或以上。
- 券商使用低点差 ECN 或 Raw Spread 账户，原文要求 XAUUSD 点差不超过 15–20 points。
- 图表使用 XAUUSD，M3 或 M5 周期。

### 1. Installation
1. Clone this repository or download the latest release:
   ```bash
   git clone https://github.com/yanstd888/institutional-smc-scalper-mt5.git
   ```
2. In MT5, click **File** -> **Open Data Folder**.
3. Navigate to `MQL5/Experts/` and copy the repository contents into a new directory named `YANSTD/`.
   - Resulting path: `MQL5/Experts/YANSTD/YANSTD.mq5`

### 1. 安装

1. 克隆仓库，使用上方命令，或者下载最新发布版。
2. 在 MT5 选择「文件 → 打开数据文件夹」。
3. 进入 `MQL5/Experts/`，将仓库内容复制到新建的 `YANSTD/` 目录。最终入口为 `MQL5/Experts/YANSTD/YANSTD.mq5`。

### 2. Compilation
1. Open **MetaEditor** (`F4` inside MT5).
2. In the Navigator, open `Experts/YANSTD/YANSTD.mq5`.
3. Click **Compile** (`F7`).
4. Ensure the output shows: `0 errors, 0 warnings`.

### 2. 编译

1. 在 MT5 按 F4 打开 MetaEditor。
2. 在导航器打开 `Experts/YANSTD/YANSTD.mq5`。
3. 点击「编译」或按 F7。
4. 确认输出 0 错误、0 警告。

### 3. Setup Preset & Launch
1. Open a **XAUUSD M3** chart.
2. Drag `YANSTD` from Navigator onto the chart.
3. In the **Common** tab, enable **Allow Algo Trading**.
4. In the **Inputs** tab, click **Load** and select:
   - `Presets/L5_SCALPING_M2.set` (Recommended: High-precision scalper)
   - `Presets/G27B_CHAMPION_XAUUSD.set` (Alternative: Core champion)
5. Click **OK**. The HUD on-chart diagnostic dashboard will initialize.

### 3. 加载预设并启动

1. 打开 XAUUSD M3 图表。
2. 从导航器拖动 YANSTD 到图表。
3. 在「常规」页启用「允许算法交易」。
4. 在「输入」页点击「加载」，选择 `Presets/L5_SCALPING_M2.set`（推荐的高精度剥头皮预设）或 `Presets/G27B_CHAMPION_XAUUSD.set`（核心基准备选）。
5. 点击「确定」，图表诊断面板将初始化。

---

## 🎛 Production Presets

## 生产预设

| Preset File | Primary Engine | Target Pair | Limit Expiry | Best Used For |
|---|---|---|---|---|
| **`L5_SCALPING_M2.set`** | Mode 2 (SMC + Soft MSNR) | XAUUSD M3 | 60 bars | Optimal profitability, lowest drawdown (10.2%), FVG 50% & Deep Fib entries. |
| **`G27B_CHAMPION_XAUUSD.set`** | Mode 2 (SMC + Soft MSNR) | XAUUSD M3 | 30 bars | Conservative baseline, tighter limit order expiration. |
| **`L0_BASELINE_CONTROL.set`** | Mode 2 (Benchmark) | XAUUSD M3 | 30 bars | Statistical control run for backtest comparison. |

| 预设 | 主引擎 | 目标品种 | 挂单寿命 | 适用场景 |
|---|---|---|---|---|
| `L5_SCALPING_M2.set` | 模式 2（SMC + MSNR 软辅助） | XAUUSD M3 | 60 根 | 原比较中盈利较优、回撤最低（10.2%），使用 FVG 50% 和深回撤 Fib 入场。 |
| `G27B_CHAMPION_XAUUSD.set` | 模式 2（SMC + MSNR 软辅助） | XAUUSD M3 | 30 根 | 较保守的基准，挂单寿命更短。 |
| `L0_BASELINE_CONTROL.set` | 模式 2（基准） | XAUUSD M3 | 30 根 | 回测统计对照。 |

---

## 📂 Repository Directory Structure

## 仓库目录结构

```text
├── YANSTD.mq5                 # Primary MetaTrader 5 Expert Advisor
├── images/                    # Verified Strategy Tester charts & equity graphs
│   ├── equity-curve-2025-2026.png
│   ├── strategy-tester-report.png
│   ├── strategy-tester-settings.png
│   └── strategy-tester-inputs.png
├── GUI/                       # Chart Interface & HUD
│   ├── ControlPanel.mqh       # Interactive chart buttons & manual overrides
│   └── StatsDashboard.mqh     # Real-time metrics HUD & session timer
├── Modules/                   # Modular algorithmic trading core
│   ├── Defines.mqh            # System-wide enums, constants, signal structs
│   ├── FVGValidator.mqh       # Fair Value Gap detection & mitigation tracking
│   ├── MSNREngine.mqh         # Market Structure Support & Resistance mapping
│   ├── MTFTrendMeter.mqh      # Multi-timeframe trend & momentum filter
│   ├── NewsFilter.mqh         # Automated macroeconomic news calendar filter
│   ├── OrderManager.mqh       # Robust execution handler & limit order retries
│   ├── PartialClose.mqh       # Milestone profit taking & lot split engine
│   ├── RiskCalculator.mqh     # Dynamic position sizing & risk per trade
│   ├── SessionManager.mqh     # Asian, London, and New York Killzone manager
│   ├── SignalDiagnostics.mqh # Setup rejection analytics & telemetry
│   ├── SignalEngine.mqh       # POI scoring, liquidity sweeps & entry gates
│   ├── SmartBrain.mqh         # Historical pattern confidence overlay
│   ├── SpreadMonitor.mqh      # Volatility circuit breaker & spread guard
│   ├── TrailingStop.mqh       # Structural trailing stops & BE lock
│   └── ZigZagEngine.mqh       # Non-repainting fractal swing pivot engine
├── Presets/                   # Audited .set files for Strategy Tester & Live
├── Tests/                     # Automated unit testing suite
├── Tools/                     # Python quantitative analysis tools
│   ├── mkpreset.py            # Strict CRLF UTF-8 BOM preset generator
│   ├── parse_report.py        # MT5 Strategy Tester HTML report parser
│   └── export_web_report.py   # Interactive HTML analytics generator
├── docs/                      # Technical manuals
│   ├── ARCHITECTURE.md        # 60+ section algorithmic specification
│   └── DEMO_GUIDE.md          # Multi-chart forward demo guide
├── CONTRIBUTING.md            # Guidelines for open-source contributors
├── SECURITY.md                # Security & zero-credential declaration
├── LICENSE                    # MIT Open Source License
└── README.md                  # This file
```

---

## ❓ Frequently Asked Questions (FAQ)

## 常见问题

### Can I run this EA on other currency pairs or crypto?
The mathematical models and price-action thresholds (ATR ratios, FVG minimum point heights) are calibrated and backtested specifically on **XAUUSD (Gold)**. Running on EURUSD, GBPUSD, or BTCUSD requires recalibrating symbol-specific parameters in the `Modules/Defines.mqh` configuration.

### 可以在其他货币对或加密资产上运行吗？

数学模型和价格行为门槛（ATR 比率、FVG 最小点数）针对黄金 XAUUSD 校准与回测。在 EURUSD、GBPUSD 或 BTCUSD 运行时，需要重新校准 `Modules/Defines.mqh` 中与品种有关的参数。

### Does this EA require a VPS?
Yes. For low latency limit order fills and accurate session killzone execution, a Windows VPS located in London (LD4) or New York (NY4) with low ping (<5ms) to your broker is strongly recommended.

### 该 EA 是否需要 VPS？

原文强烈建议使用伦敦 LD4 或纽约 NY4 的 Windows VPS，到券商的延迟低于 5 毫秒，以降低限价单执行延迟并准确按活跃时段执行。

### Is this EA compatible with MetaTrader 4 (MT4)?
No. YANSTD is written natively in **MQL5** utilizing MT5-exclusive features including millisecond order routing, native asynchronous orders, and real tick data multi-timeframe synchronization.

### 是否兼容 MetaTrader 4（MT4）？

不兼容。YANSTD 原生使用 MQL5，并依赖 MT5 的毫秒级订单路由、原生异步下单和多周期真实 tick 同步。

---

## 🛡 Security & Privacy

## 安全与隐私

- **100% Offline Execution**: All calculations, indicators, and trade commands run locally inside your MetaTrader 5 client terminal.
- **Zero Credentials**: No hardcoded API keys, investor passwords, account numbers, or webhooks exist in the codebase.
- **Audited Scripts**: All development and backtest utilities use generic environment variables (`$env:MT5_TERMINAL_PATH`, `$env:MT5_DATA_PATH`).

- **本地运行**。计算、指标和交易指令在 MetaTrader 5 客户端内处理。
- **无硬编码凭据**。仓库无硬编码 API 密钥、投资者密码、账号或 Webhook。
- **脚本审计**。开发和回测工具使用通用环境变量 `$env:MT5_TERMINAL_PATH`、`$env:MT5_DATA_PATH`。

---

## ⚠️ Disclaimer

## 免责声明

Past performance is not indicative of future results. Trading foreign exchange, precious metals, and financial derivatives carries significant risk of capital loss. Always perform forward testing on a demo account before trading with live capital. This software is released for educational and research purposes under the [MIT License](../LICENSE).

历史表现无法预示未来结果。交易外汇、贵金属和金融衍生品存在重大本金损失风险。投入真实资金前，应先在模拟账户进行前向测试。本软件按 [MIT 许可证](../LICENSE) 发布，用于教育和研究。

---

# 中文附录

## 面板风险百分比与保证金

面板的 0.5%、1.0%、1.5%、2.0% 是按风险计算手数时的基础档位。它们不设定止损价。在单层比例仓位路径中，EA 根据所选风险档和结构止损距离计算手数。多层路径可以使用 F7 的 `InpRiskPercent` 按有效仓位数分摊。固定手数 `InpFixedLot=0.01` 时，切换面板风险档不会把自动单的手数或止损距离调大。止损仍由结构、ATR 和止损边界决定。

`InpMaxAggregateRiskPct` 限制持仓与挂单的合计计划亏损。净值 375.39 美元、上限 3% 时，预算约 11.26 美元。单笔预计止损 19.78 美元不能通过这个限制。可用保证金是另一项检查，由券商保证金需求、资金缓冲及当前保证金水平决定。提高面板风险档不能增加可用保证金。

## 2 SMC 与 3 PURE

| 项目 | 2 SMC | 3 PURE |
| --- | --- | --- |
| F7 `InpSetupMode` | 2，`SETUP_SMC_PRIMARY` | 3，`SETUP_PURE_SMC` |
| 分析 | SMC 主导，MSNR 地图为相关路径提供结构和区域背景 | 用 F7 启动时禁用 MSNR 引擎并跳过地图扫描，走纯 SMC |
| 区域 | 用 SMC 的 OB/FVG，相关路径可结合 King SNR、QML、SBR/RBS 等 | 用 SMC 自身的区域和结构确认 |
| 共同限制 | 时段、新闻、点差、仓位及风险等检查 | 同样适用，具体入场确认依路径和设置 |

点击面板切换会尝试撤销该品种及 Magic 的挂单。当前实现只更新引擎模式枚举，MSNR 启用标志和扫描仍依赖初始化输入。做正式 A/B 测试时，在 F7 或策略测试器分别设 2、3 后重新初始化。切到 3 后的交易频率和绩效由同数据回测衡量。

## 在 MT5 回测零订单

1. 用 Ctrl+R 打开策略测试器，选单次测试，专家选 YANSTD，品种选 Exness 的 XAUUSDm，周期选 M3。
2. 模型选「基于真实点的每个点」，关闭优化。先用 2026-12-02 至 2026-12-04（包含 12 月 2–3 日服务器日期）的行情排查，结束日期按可用历史调整。若只想复现北京时间 22:02 至次日 08:00，已观察到券商服务器为 UTC，对应 14:02 至次日 00:00。用日志时间切片比较。
3. 「输入」加载 `YANSTD_XAUUSDm_M3_DEMO.set`。核对 Magic 494105、固定及上限 0.01、六种入场、严格测试执行模式 1，以及观察到的券商测试偏移。存款、杠杆和账户类型尽量与模拟账户一致。
4. 首轮打开可视化，由本地代理执行。用日志确认真实 tick 和实际覆盖区间。检查历史订单（已接受、取消、过期）、成交历史和报告；成交统计同时看独立入场及分批出场，避免把成交明细条数当入场次数。若零订单，检查测试结束诊断和下单错误。
5. A 使用原预设，B 只将 `InpMaxEntryDistanceATR` 从 2.25 提到 3.00，C 从 A 单独关闭 `InpUseLayer2M15Gate`。使用相同数据和执行设置。短区间定位限制，随后用数月覆盖不同波动和时段，记录零交易天数、每活跃日入场、挂单成交率、扣成本期望和最大净值回撤，并用未参与挑选参数的区间复核。回测新闻由合成日历决定，与现场新闻及报价状态可能不同。

[MT5 官方策略测试说明](https://www.metatrader5.com/en/terminal/help/algotrading/testing)

## 图表颜色与读法

| 默认参数颜色 | 当前源码作用 |
| --- | --- |
| Lime 亮绿 | M5 需求 OB，标签 DEMAND OB |
| Red 红 | M5 供给 OB，标签 SUPPLY OB |
| Aqua 青 | M5 看涨 FVG，标签 FVG [M5] |
| Orange 橙 | M5 看跌 FVG |
| Gold 金 | M15 摆动高低点和流动性虚线，本版实际用法比输入标签里的 BOS/CHoCH 更具体 |
| DarkGray 深灰 | M15 摆动区间 50% 均衡点线 |

相同颜色也可能来自独立图层。M3 OB 和 FVG 由 `InpShowM3Refine` 控制，使用硬编码的绿/红和青/橙。MSNR 地图的默认色包括紫 QML、蓝 RBS（阻力转支撑）、粉 SBR（支撑转阻力）、金色 King SNR，以及较暗的绿需求区和红供给区。Fib 0.618、0.705、0.786 使用绿、金、橙点线。M3/结构事件图层中的看跌 CHoCH 用兰紫， 看跌 BOS 用番茄红，看涨 CHoCH/BOS 分别用青色/亮绿。形状、标签和对象名称比颜色更可靠。

- 用 Ctrl+B 打开对象列表（需要时点「全部」），按对象名和标签确认所属图层。MSNR 地图以 `YANSTD_MAP_MSNR_` 开头，M3 细化以 `YANSTD_MAP_M3_` 开头，Fib 以 `YANSTD_MAP_FIB_` 开头。
- 先看 Trend Meter 和 M15 摆动结构。HH/HL 为更高的高点/低点，LH/LL 为更低的高点/低点。BOS 表示结构突破，CHoCH 表示结构性质改变的线索。M15 方向与 M3 结构可以暂时不同。
- 然后看价格是否回到对应供给或需求区。OB 是策略标记的订单块，FVG 是三根 K 线形成的价格缺口，EQ 是摆动区间中线。盒子表示关注区；入场还需看当前路径的确认、距离、新闻和风险。
- 成交以工具箱「历史」或测试器成交明细为准，用订单号、成交时间、Magic 或订单注释和图形对应。挂单在「交易」页可见，已发挂单仍可能过期。图上的结构框和事件文字本身只表示分析结果。

## 图表术语

| 缩写 | 英文全称 | 中文含义与读图方法 |
| --- | --- | --- |
| FVG | Fair Value Gap | 公允价值缺口。三根 K 线中首尾区间未重叠的价格带，按方向分看涨与看跌。策略观察价格回补该区的表现。 |
| OB | Order Block | 订单块。策略根据位移和结构识别的基础蜡烛区域，分需求和供给；区域由 K 线推导。 |
| FIB | Fibonacci Retracement | 斐波那契回撤。把一段摆动按比例划分，图上的 0.618、0.705、0.786 是参考回撤位置。 |
| RBS | Resistance Becomes Support | 阻力转支撑。原阻力被突破后，回踩时可能作为支撑；在 MSNR 地图通常用蓝色。 |
| QML | Quasimodo Level | Quasimodo 结构反转位。此 EA 用该结构的左肩构建候选区；标为 QML HEAD 的线是头部参考位。 |
| CHoCH | Change of Character | 结构性质发生变化。价格突破原有摆动结构的关键位，提示原走势可能转向。 |
| BOS | Break of Structure | 结构突破。价格突破确认的摆动高点或低点，用于识别方向延续或确认新结构。 |
