# YANSTD 输入参数中文手册

依据当前 `YANSTD.mq5` 的 204 个输入编写，表中为**源码默认值**。加载 `.set` 后，以 F7 输入及初始化日志为准。`points` 按品种 `_Point` 换算，`pip` 按 EA 品种换算逻辑，`R` 为初始风险距离倍数；UTC 加 8 小时为北京时间。回测和读图参见 [README 中文说明](README.zh-CN.md)。

## MSNR

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpMSNRScanBars` | `300` | M15 Lookback Bars for MSNR Zones | M15 区域回看根数 |
| `InpMSNROTEFibMin` | `0.618` | OTE Fibo Min Threshold | 严格 OTE 回撤比例下界 |
| `InpMSNROTEFibMax` | `0.786` | OTE Fibo max / deep-entry threshold (classic 0.786) | 严格 OTE 回撤比例上界 |
| `InpRequireZoneOTE` | `true` | Strict OTE: formation and primary gate require 0.618-0.786 location | 要求区域位于严格 OTE 带，适用性随路径而异 |
| `InpSetupMode` | `SETUP_SMC_PRIMARY` | 2=SMC_PRIMARY (MSNR soft overlay); 3=PURE_SMC (no MSNR) | 2 为 SMC 主导并叠加 MSNR，3 为纯 SMC |

## King SNR

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpKingSNR_PrimaryTF` | `PERIOD_H4` | King SNR primary TF (priority / dominant bias) | 高周期主参考及优先方向 |
| `InpKingSNR_SecondaryTF` | `PERIOD_H1` | King SNR secondary/fallback TF (used only if primary has no active zone) | 主周期无有效区域时的备用周期 |
| `InpKingSNR_LookbackBars` | `150` | King SNR HTF Candle Lookback | 高周期回看根数 |
| `InpUseLayer2M15Gate` | `true` | Require Layer1 MSNR map x Layer2 SMC OB/FVG M15 overlap | 要求 MSNR 与 M15 SMC 的 OB/FVG 区重叠，纯 SMC 不扫描 MSNR |

## 系统执行

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpMagicNumber` | `888999` | Magic Number | 交易归属编号，隔离各实例订单与统计 |
| `InpSlippage` | `30` | Max Slippage (Points) | 请求允许滑点，单位 points |
| `InpAutoTrading` | `true` | Auto Trading Mode (ON/OFF) | 自动交易开关，还需 MT5 全局及 EA 权限 |
| `InpTradeRetryAttempts` | `2` | Fix backlog#3: Extra retry attempts on transient trade errors (0 = disabled) | 临时交易错误的额外重试次数，0 关闭重试 |
| `InpTradeRetryDelayMs` | `250` | Fix backlog#3: Delay between retry attempts (ms) | 重试间隔，毫秒 |
| `InpEnablePushAlerts` | `false` | Push critical live alerts (configure terminal Notifications first) | 启用关键提醒，需配置 MT5 推送 |

## 周期与结构

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `inp_htf_period` | `PERIOD_M15` | HTF Bias Timeframe | 方向周期，默认 M15 |
| `inp_mtf_period` | `PERIOD_M5` | MTF POI Zone Timeframe | 关注区周期，默认 M5 |
| `inp_ltf_period` | `PERIOD_M3` | LTF Trigger Timeframe | 执行确认周期，默认 M3 |
| `InpUseM5Refinement` | `true` | Refine M15 MSNR/SMC zones on M5 before M3 confirmation | 在 M3 确认前用 M5 细化区域 |
| `InpRequireM5ContainedInM15` | `true` | Strict contain for V/A/OCL/SBR/RBS only; QML always overlap+ATR tolerance | 指定类型需被 M15 区包含，QML 按重叠和 ATR 容差 |
| `inp_m15_depth` | `12` | ZigZag M15 Depth | M15 ZigZag 搜索深度 |
| `inp_m15_dev` | `5` | ZigZag M15 Deviation | M15 ZigZag 偏差阈值 |
| `inp_m15_back` | `3` | ZigZag M15 Backstep | M15 ZigZag 回退根数 |
| `inp_m5_depth` | `8` | ZigZag M5 Depth | M5 ZigZag 搜索深度 |
| `inp_m5_dev` | `3` | ZigZag M5 Deviation | M5 ZigZag 偏差阈值 |
| `inp_m5_back` | `3` | ZigZag M5 Backstep | M5 ZigZag 回退根数 |
| `inp_m3_depth` | `5` | ZigZag M3 Depth | M3 ZigZag 搜索深度 |
| `inp_m3_dev` | `2` | ZigZag M3 Deviation | M3 ZigZag 偏差阈值 |
| `inp_m3_back` | `2` | ZigZag M3 Backstep | M3 ZigZag 回退根数 |
| `InpStructureSwingWing` | `2` | QML + King SNR fractal wing (not ZigZag halfD) | QML 和 King SNR 摆点两侧所需根数 |
| `InpFVGSwingWingLTF` | `3` | FVG structure wing on native TF and H1 | 低周期及 H1 的 FVG 结构摆点翼宽 |
| `InpFVGSwingWingHTF` | `2` | FVG structure wing on H4 | H4 的 FVG 结构摆点翼宽 |
| `InpCHoCHTransitionMaxBars` | `12` | M15 bars allowed for CHoCH -> confirming BOS | 从 CHoCH 等待确认 BOS 的 M15 根数上限 |

## 测试执行

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpLimitExpirationBars` | `30` | Limit lifetime in execution bars (0 = GTC; not recommended for scalping) | 限价单寿命，按执行周期计，0 为撤销前有效 |
| `InpTesterExecutionMode` | `TESTER_MATRIX_OFF` | Tester: single best variant by default; use COLLECTION only for explicit variant research | 0 为变体采集，1 为严格复现单一最佳入场，2 为关闭矩阵的单一最佳入场 |
| `InpStrictValidationLearning` | `false` | Strict tester validation is read-only by default (prevents in-sample leakage) | 允许严格验证模式学习，关闭时默认只读 |

## SMC 与精度

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `inp_fvg_min_multiplier` | `1.5` | FVG Gap (multiplier * Spread) | FVG 最小价差相对点差的倍数 |
| `InpFibMatchTolerance` | `0.030` | Max ratio distance from 0.618/0.705/0.786 | 距指定 Fib 比例的最大偏差 |
| `InpEntryVariants` | `"ALL"` | CSV/\| whitelist: OB_15,OB_45,FVG_50,FIB_618,FIB_705,FIB_790 | 允许入场类型，ALL 或逗号分隔 OB_15、OB_45、FVG_50、FIB_618、FIB_705、FIB_790 |
| `InpVariantClusterMinATR` | `0.50` | H2: minimum sibling distance within one signal, in ATR units | 同一信号多个候选的最小间隔，单位 ATR |
| `inp_zone_max_bars` | `96` | M6: M5 POI age limit (0 = disable age expiry; 96 = 8 hours) | M5 关注区最长有效根数，0 关闭年龄过期 |
| `InpPOIScanBars` | `1200` | M5 bars scanned for historical OB/FVG candidates | 扫描历史 M5 OB/FVG 的根数 |
| `InpMinTradeGrade` | `"D"` | Reject setups below this grade (S+,S,A+,A,B+,B,C+,C,D) | 允许交易的最低评级 |
| `inp_sl_buffer_pips` | `1.5` | Buffer Stop Loss (Pips) | 结构止损缓冲，单位 pip |
| `inp_max_spread` | `800` | Manual Hard-Cap Spread in Points (15 - 800 pts / 1.5 - 80.0 pips) | 点差硬上限，单位 points |
| `InpMaxEntryDistanceATR` | `1.50` | M5: do not park a limit farther than this x ATR(M5) from current price; 0 = disabled | 候选限价最多离现价多少倍 M5 ATR，0 关闭 |
| `InpMinSLPips` | `0.0` | Last-resort pip floor (0 = off; ATR bounds preferred) | 止损距离 pip 下限，0 关闭 |
| `InpUseATRStopBounds` | `true` | Bound SL with ATR instead of pip-only 25-70 | 将 ATR 距离用于止损边界 |
| `InpRejectOutOfBoundsSL` | `false` | Gen-6A: reject instead of fabricating an in-bound stop | 自然止损超出边界时拒绝候选 |
| `InpSLMinATRMult` | `0.35` | Widen SL if tighter than this x ATR | 止损距离的 ATR 下限倍数 |
| `InpSLMaxATRMult` | `2.50` | Cap SL if wider than this x ATR | 止损距离的 ATR 上限倍数 |
| `InpMaxSLPips` | `0.0` | Last-resort pip ceiling (0 = off; ATR bounds preferred) | 止损距离 pip 上限，0 关闭 |
| `InpPOIInvalidationCloses` | `2` | Consecutive LTF closes required to invalidate a POI | 判定区域失效需要连续越界收盘的根数 |
| `InpPOIInvalidationBufferPips` | `8.0` | Close buffer beyond POI before invalidation | 判定区域越界的缓冲，单位 pip |

## 动态点差

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpUseDynamicSpread` | `true` | Auto-detect broker spread baseline (adaptive threshold) | 允许滚动估算点差阈值，启用 ATR 点差时以 ATR 路径为先 |
| `InpDynamicSpreadSamples` | `200` | Rolling Tick Sample Size for Broker Spread Baseline | 滚动点差样本数 |
| `InpDynamicSpreadStdDevMult` | `3.0` | Threshold = Mean + N x StdDev of Recent Spread | 滚动均值加多少倍标准差 |
| `InpDynamicSpreadFloor` | `15` | Minimum Adaptive Threshold (Points), never tighter than this | 滚动阈值下限，单位 points |

## 仓位与风险

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpMultiLayerEntry` | `false` | Sequential multi-layer entries (off = one thesis per setup) | 允许同一品种逐步叠加交易机会 |
| `InpRiskPercent` | `1.5` | Base Risk Per Trade (%) (when Multi-Layer disabled) | 比例仓位的基础风险百分比 |
| `InpUseDynamicRisk` | `true` | Enable 0.50x Brain risk reduction for sufficiently evidenced negative buckets; never blocks entry | 证据充足的弱势分组可将比例仓位降至半倍 |
| `InpFixedLot` | `0.0` | Fixed Lot (0 = use Risk %) | 大于零使用固定手数，0 使用比例仓位 |
| `InpMaxLot` | `0.0` | Absolute max lot per order (0 = disabled; enforced BEFORE broker max) | 单笔绝对手数上限，0 关闭 |
| `InpAllowSingleExitFallback` | `true` | Trade as one exit when lot is too small for the 50/25/25 split | 手数不足以分批时允许用单一退出 |
| `InpScanAllPOIsWhenNoTrigger` | `true` | Direct-zone mode: scan valid POIs without an M3 trigger; M3 sweep/CHoCH remains a quality bonus | 无触发时扫描全部有效关注区，能否入场仍看所走路径 |
| `InpMaxActivePositions` | `1` | Max concurrent positions (1 = single thesis) | 并行持仓上限，执行路径也用它限制候选容量 |
| `InpMultiPosMinDistPips` | `40.0` | Min Distance for Independent Signals (Pips) | 独立交易机会的最小距离，单位 pip |
| `InpMaxAggregateRiskPct` | `5.0` | Combined open+pending risk cap (0=off). Grade multiplier now tops out at 2.0x | 持仓与挂单合计风险上限百分比，0 关闭 |
| `InpRejectBelowMinLot` | `false` | true = reject entry instead of clamping below broker min lot | 低于券商最小手数时拒绝，关闭时允许按规则夹至最小手数 |

## SmartBrain 与日志

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpUseSmartBrain` | `true` | Enable SmartBrain learning and lot weighting (never entry gating) | 启用学习和仓位权重 |
| `InpMinAIConfidence` | `42.0` | Proven weak bucket below this caps lot at 0.50x | 弱势分组信心低于此阈值时可限制至半倍仓位 |
| `InpAILearning` | `true` | Continuous Reinforcement Learning | 允许持续学习 |
| `InpTesterBrainSource` | `BRAIN_TEST_REALTICK` | Select the actual tester tick model | 0 使用真实 tick 证据，1 使用 OHLC 证据，应与实际模型匹配 |
| `InpBrainInstrumentKey` | `"XAUUSD"` | Portable normalized database key across broker symbol suffixes | 跨券商品种后缀统一用的数据库键 |
| `InpBrokerSpecificLiveBrain` | `true` | Separate LIVE calibration per broker; RT/OHLC baseline stays portable | 按券商隔离实时学习 |
| `InpDataCollectionMode` | `false` | Historical tester exploration only; ignored for real demo/live orders | 历史测试探索模式，只在测试器启用 |
| `InpCollectionMaxPositions` | `8` | Hedging-only concurrent positions while collecting samples | 探索模式并行持仓上限，需对冲账户 |
| `InpCollectionMaxPending` | `8` | Maximum independent pending POIs while collecting samples | 探索模式独立挂单上限 |
| `InpCollectionRiskPct` | `0.10` | Small risk per exploration position | 每个探索仓位的风险百分比 |
| `InpCollectionAllSessions` | `true` | Collect session buckets outside normal trade hours | 采集时是否覆盖通常禁入的时段 |
| `InpBrainDecayHalfLifeDays` | `1095.0` | Bucket confidence half-life (days); 1095 = 3 years | 历史证据衰减半衰期，天 |
| `InpQAlpha` | `0.15` | Tabular Q-learning rate alpha (0-1) | Q 学习更新率 |
| `InpQGamma` | `0.90` | Q-learning discount gamma (terminal trades bootstrap to zero) | Q 学习折扣因子 |
| `InpQMinUpdates` | `8` | Min weighted Q observations before SKIP may reduce lot | 允许 SKIP 影响仓位前所需的加权观测数 |
| `InpQRewardClip` | `2.0` | Clamp reward in R units to prevent outlier domination | 限制奖励绝对值，单位 R |
| `InpBrainMinRewardRisk` | `1.00` | AUDIT (#9): diagnostic-only floor -- logged via bucket avgMFER, NOT enforced anywhere; does not cap sizing or block entries | 诊断参考值，源码未用它阻断入场或限制仓位 |
| `InpBrainLiveWeight` | `1.00` | LIVE evidence weight in forward/live fusion | 实时证据权重 |
| `InpBrainRealTickWeight` | `0.70` | Real-tick baseline weight in forward/live fusion | 真实 tick 证据权重 |
| `InpBrainOHLCWeight` | `0.30` | OHLC baseline weight in forward/live fusion | OHLC 证据权重 |
| `InpBrainEventJournal` | `true` | Append every TAKE/SKIP result to segmented raw-event storage | 记录 TAKE 与 SKIP 事件到分段日志 |
| `InpBrainEventJournalInTester` | `false` | Allow event journal in non-visual tester (off keeps protocol runs light) | 在非可视化测试器中写事件日志 |
| `InpBrainJournalSegmentMB` | `64` | Maximum event segment size before automatic rotation | 日志分段大小，MB |
| `InpDiagnosticIntervalMinutes` | `60` | Live rejection-funnel summary interval (0=deinit only) | 实时诊断间隔，分钟，0 仅退出汇总 |
| `InpLogLevel` | `LOG_LEVEL_INFO` | L5: ERROR/WARN/INFO/DEBUG | 0 错误、1 警告、2 信息、3 调试 |
| `InpOOSStart` | `0` | L3: UTC/server timestamp boundary for OOS attribution (0 = no split) | 样本外归因时间界线，0 不拆分 |

## 账户保护与新闻

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpFridayCloseEnabled` | `true` | Close All on Friday Night | 启用周五定时平仓 |
| `InpFridayCloseHour` | `20` | Friday Auto-Close Hour (UTC) | 周五平仓小时，UTC |
| `InpMaxDailyLossPct` | `10.0` | Daily Max Loss Limit % (0 = Disabled; blocks new entries until UTC day rollover) | 当日亏损达到此百分比后禁开，0 关闭 |
| `InpMaxEquityDDPct` | `0.0` | L2: peak-equity drawdown circuit breaker (0 = Disabled for research) | 净值峰值回撤熔断百分比，0 关闭 |
| `InpMarginSafetyBufferPct` | `20.0` | Fix R1: Required free-margin cushion above OrderCalcMargin (%) | 相对所需保证金预留的可用保证金百分比 |
| `InpMinMarginLevelPct` | `200.0` | Fix R1: Block NEW entries below this Margin Level % (0 = Disabled) | 保证金水平低于此百分比禁开，0 关闭 |
| `InpUseNewsFilter` | `true` | Enable News Auto-Pause | 新闻窗口启用暂停开仓 |
| `InpNewsPreMinutes` | `30` | Block Minutes Before News | 事件发布前禁开分钟数 |
| `InpNewsPostMinutes` | `30` | Block Minutes After News | 事件发布后禁开分钟数 |
| `InpNewsHighOnly` | `true` | Only High-Impact Events | 仅筛高影响事件 |
| `InpNewsTesterSimulate` | `true` | M4: build a synthetic NFP/CPI/FOMC calendar in the tester (false = old always-CLEAR bypass) | 在回测模拟 NFP、CPI、FOMC，和实时日历可能不同 |
| `InpFomcDatesOverride` | `""` | Optional exact UTC dates: YYYY-MM-DD,YYYY-MM-DD | 手工覆盖 FOMC UTC 日期，逗号分隔 YYYY-MM-DD |
| `InpNewsLivePositionAction` | `NEWS_POSITION_PARTIAL_CLOSE` | M4: reduce open exposure during NEWS_LIVE | 新闻发布时持仓动作，0 保留、1 减仓、2 平仓 |
| `InpNewsLivePartialPct` | `50.0` | Position volume closed when action=PARTIAL_CLOSE | 新闻减仓比例，仅动作 1 使用 |

## 交易时段

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpUseTimeFilter` | `true` | Enable Session Time Filter | 启用交易时段过滤 |
| `InpRequireKillzone` | `true` | Require ICT Killzone (London 07-10 UTC / NY 12-14 UTC) for entry | 要求伦敦或纽约 Killzone，按策略 UTC 定义 |
| `InpBlockOverlapSession` | `false` | Block entries during London+NY Overlap (13-17 UTC) | 禁止伦敦纽约重叠时段开仓 |
| `InpTimeFilterMode` | `TIME_FILTER_ROLLOVER_HOLE` | default all 3 modes: block 20-23 UTC | 0 使用允许窗口，1 使用禁开窗口 |
| `InpStartHourUTC` | `7` | WINDOW: trade start hour UTC | 允许窗口起点，UTC 小时 |
| `InpEndHourUTC` | `19` | WINDOW: trade end hour UTC | 允许窗口终点，UTC 小时 |
| `InpRolloverBlockStartUTC` | `20` | HOLE: block from this UTC hour (03:00 WIB) | 禁开窗口起点，UTC 小时 |
| `InpRolloverBlockEndUTC` | `23` | HOLE: block until this UTC hour (06:00 WIB) | 禁开窗口终点，UTC 小时 |
| `InpFridayCutoffHour` | `15` | Friday No New Entries After Hour (UTC) | 周五停止新入场的 UTC 小时 |
| `InpPauseBarsAfterUnexpectedGap` | `4` | M3 bars with no new entry after unexpected gap (0=off) | 异常报价缺口后暂停的 M3 根数，0 关闭 |
| `InpBlockSundayOpen` | `true` | M2: block new entries during the Sunday re-open gap | 周日复开时暂停开仓 |
| `InpSundayOpenBlockHours` | `2` | M2: UTC hours after Sunday open with no new entries | 周日复开后暂停小时数 |
| `InpTesterUTCOffsetWinter` | `0` | Tester Broker UTC Offset (Winter) | 测试器券商冬季时钟相对 UTC 的偏移 |
| `InpTesterUseEuropeanDST` | `false` | Tester Broker Uses EU DST (+1 Summer) | 夏季是否按欧洲夏令时加一小时 |

## 市场质量与离场

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpUseADXGuard` | `true` | Use M15 ADX as a soft quality feature (never a standalone veto) | 启用 M15 ADX 软评分 |
| `InpADXHardGateOnMode0` | `false` | deprecated: was HYBRID-only (mode 0 removed); inert, kept for preset schema | 已废弃的模式 0 硬限制，保留兼容旧预设 |
| `InpADXPeriod` | `14` | M15 ADX period | M15 ADX 周期 |
| `InpMinADX` | `20.0` | Minimum M15 ADX | 低于此 ADX 值触发软扣分 |
| `InpADXSoftPenalty` | `10.0` | Maximum soft-score penalty below Min ADX | ADX 最大扣分 |
| `InpUseATRSpreadGate` | `true` | Spread must be <= configured fraction of M5 ATR | 用 M5 ATR 计算允许点差 |
| `InpATRSpreadPeriod` | `14` | M5 ATR period used by spread gate | 点差门槛使用的 M5 ATR 周期 |
| `InpUseMinimumRRRGate` | `true` | SMC+MSNR+SMC decides entry; also enforce minimum structural RR if ON | 启用最低结构盈亏比检查，作用范围按入口和退出模式 |
| `InpMinimumStructuralRRR` | `1.10` | Kept for legacy STAGED/FIXED_RR only; ignored when gate is off | 结构目标与风险距离比的阈值，需结合路径及日志 |
| `InpUseTimeInvalidation` | `true` | Close stagnant positions after configured M5 bars | 持仓迟迟未产生有效位移时提前退出 |
| `InpTimeInvalidationBarsM5` | `16` | Maximum M5 bars without meaningful displacement | 时间失效的 M5 根数 |
| `InpTimeInvalidationMinRR` | `0.7` | Do not invalidate after position has reached this R | 曾达到该 R 后跳过时间失效处理 |
| `InpDisplacementATRFrac` | `0.35` | Meaningful favorable displacement = fraction of M5 ATR | 有效顺向位移相对于 M5 ATR 的比例 |
| `InpUseM3StructureTrailAt1R` | `false` | RR structure-trail; off when using structural POI exits | 启用 R 驱动的 M3 结构追踪保护 |
| `InpStructureTrailStartRR` | `1.2` | R2d: structure trail starts after TP1 (1.5->1.2 to match lowered TP1RR); 1R only protects BE+spread | 实际结构追踪开始所需 R 倍数 |
| `InpStructureTrailBufferATR` | `0.75` | R3a: breathing room below M3 pivot = ATR(TrailSwingTF,14) * this (0 = old glued-to-pivot behavior; higher = runner survives deeper pullbacks toward its 1.69R avg MFE) | 摆点外追踪缓冲的 ATR 倍数 |
| `InpUseSecondaryBOSScaleIn` | `true` | Position #2+ requires protected Position #1 and fresh M3 BOS | 第 2 笔及以后要求首笔已受保护并出现新 M3 BOS |

## 止盈与追踪

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpExitMode` | `EXIT_STRUCTURAL_POI` | STRUCTURAL=TP at M15 opposing POI; optional 50% at +80 pips | 0 分批、1 固定 R、2 对侧结构关注区 |
| `InpFixedRR` | `2.0` | Full-position TP in R when InpExitMode=FIXED_RR (unused in STRUCTURAL) | 固定 R 模式的全仓止盈倍数 |
| `InpUseEarlyBEP` | `false` | Stage 1: Enable early BEP protection | 启用提前保本 |
| `InpEarlyBEPPips` | `50.0` | Stage 1: Early BEP trigger distance | 提前保本的浮盈触发距离，pip |
| `InpEarlyBEPBuffer` | `5` | Stage 1: Early BEP buffer | 保本止损额外缓冲，pip |
| `InpUseTP1` | `true` | STRUCTURAL: at +80 pips close down to 0.01 runner | 启用第一档退出，结构模式走独立分批规则 |
| `InpTP1RR` | `0.9` | Legacy STAGED only | 分批模式第一档触发 R |
| `InpTP1ClosePct` | `50.0` | Legacy STAGED only; STRUCTURAL leaves 0.01 runner | 分批模式第一档平仓比例 |
| `InpTP2RR` | `1.6` | Legacy STAGED only | 分批模式第二档触发 R |
| `InpTP2ClosePct` | `25.0` | Legacy STAGED only | 分批模式第二档平仓比例 |
| `InpEmergencyServerTPRR` | `0.0` | Disabled in STRUCTURAL (broker TP = POI target) | 应急服务器 TP 的 R 倍数，结构模式走 POI 目标 |
| `InpPoiPartialPips` | `80.0` | At this distance close all but 0.01; runner keeps target or stays open | 结构模式分批触发距离，pip |
| `InpMinRunnerInitialLot` | `0.04` | Below this / 0.01 lot: no partial, full TP to POI target | 达到结构分批所需的初始最小手数 |
| `InpTP1ProfitLockPips` | `0` | After 80-pip partial: SL to break-even (0 = exact BE) | 结构分批后锁盈距离，0 为入场保本 |
| `InpAutoRoundLot` | `true` | Round staged volumes to broker step | 按券商手数步长调整分批量 |
| `InpUseTrailing` | `false` | Off in STRUCTURAL â€” remainder runs to POI target | 启用常规追踪，结合止盈模式生效 |
| `InpTrailSwingTF` | `PERIOD_M5` | Runner swing timeframe | 追踪参考的摆点周期 |
| `InpTrailSwingLeftBars` | `2` | Closed candles left of pivot | 摆点左边需多少根已收棒 |
| `InpTrailSwingRightBars` | `2` | Closed candles right of pivot | 摆点右边需多少根已收棒 |
| `InpTrailSwingBufferPips` | `10.0` | XAU: 10 pips = 1.0 price buffer | 摆点之外的追踪缓冲，pip |

## 止损缓冲与锁盈

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpUseDynamicSLBuffer` | `true` | Point 1: Volatility-Adaptive Stop Loss Buffer (ATR) | 启用随 ATR 变化的止损缓冲 |
| `InpSLATRMult` | `0.50` | SL buffer beyond structural swing = ATR(14) * this (ATR Engine) | 结构摆点以外的 ATR 缓冲倍数 |
| `InpUseMilestoneLock` | `false` | RR milestone lock; off when using structural POI exits | 启用里程碑锁盈，按退出模式生效 |
| `InpMilestoneTriggerR` | `1.50` | H6: trigger milestone by initial-risk multiple, not fixed pips | 锁盈触发 R 倍数 |
| `InpMilestoneLockR` | `0.50` | H6: lock this many R beyond entry | 锁住多少 R |
| `InpMilestoneTriggerPips` | `120.0` | Legacy fallback only when InpMilestoneTriggerR <= 0 | R 触发值不大于零时的旧 pip 触发距离 |
| `InpMilestoneLockPips` | `60` | Legacy fallback only when InpMilestoneLockR <= 0 | R 锁盈值不大于零时的旧 pip 锁盈距离 |
| `InpUseOpposingPOIExit` | `false` | Point 3: Exit / Partial Early on Opposing Order Block | 启用遇到反向 OB 时提前退出或减仓 |
| `InpOpposingMinProfitPips` | `20.0` | Point 3: Opposing Exit Min Profit Threshold (Pips) | 反向关注区退出所需的最低浮盈，pip |

## ATR 引擎

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpATRPeriod` | `14` | ATR period for all dynamic distance calculations | 动态距离参考的 ATR 周期 |
| `InpMinFVG_ATR_Mult` | `0.30` | FVG min gap = ATR(TF,14) * this (mechanical gate) | FVG 最小缺口的 ATR 倍数 |
| `InpMaxFVGBarAge` | `36` | FVG older than this many bars on its TF is invalid | FVG 在所属周期上的最大年龄，单位根数 |
| `InpMaxOBBarAge` | `0` | Layer-2 OB age cap in M15 bars; 0 = unlimited (classic SMC) | M15 二层 OB 最大年龄，0 不限 |
| `InpOBRequireOppositeColor` | `false` | true = OB base candle must be opposite the displacement color | 要求 OB 基础 K 线与位移蜡烛反色 |
| `InpFVGImpulseBodyRatio` | `0.70` | Candle-2 body / range minimum (impulse filter) | FVG 中间 K 线最小实体占比 |
| `InpRequireFVGStructureOverlap` | `true` | Entry FVG must overlap swing / SBR-RBS / HTF or psych level | 要求入场 FVG 与结构或关键价位重叠 |
| `InpProximityATRMult` | `0.25` | MSNR zone touch/mitigation tolerance = ATR(14) * this | MSNR 触及或缓解的 ATR 容差倍数 |
| `InpTrailBEATRMult` | `1.00` | Break-even trigger: activate when profit >= ATR(14) * this | 达到多少倍 ATR 浮盈后启用保本 |
| `InpTrailDistATRMult` | `1.50` | Runner trailing distance behind price/swing = ATR(14) * this | 追踪距离的 ATR 倍数 |
| `InpMaxSpreadATRMult` | `0.25` | Max spread = ATR(M5,14) * this, clamped [floor, hard cap] (0 = disable) | M5 ATR 点差倍率，结果受上下限钳制，0 关闭该倍率 |
| `InpSpreadCapFloorPips` | `3.5` | Spread cap never tighter than this (pips; XAU 3.5 pip = $0.35) â€” broker's normal spread must fit | ATR 点差阈值下限，单位 pip |

## 结构确认

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpUseLiquiditySweep` | `true` | Enable confirmed liquidity-sweep confidence boost | 已确认的流动性扫荡可加分 |
| `InpRequireM3Sweep` | `true` | Tahap 4: M3 sweep AND CHoCH are a joint gate (false = CHoCH-only, sweep is score boost) | 相关入口要求 M3 扫荡和 CHoCH 联合确认，关闭后扫荡仍可加分 |
| `InpUseOTEFilter` | `true` | Enable expanded OTE (61.8% - 86.6%) zone boost | 使用扩展 OTE 61.8%–86.6% 加分 |
| `InpMinimumSoftScore` | `45.0` | Minimum combined score for normal-bias scalp | 顺方向机会最低合成评分 |
| `InpAllowCounterBias` | `true` | Evaluate opposite side after M15 structure stagnates | M15 结构停滞后允许评估逆方向 |
| `InpCounterBiasStagnationBars` | `16` | M15 bars unchanged before counter-bias evaluation | 结构方向未变多久后可评估逆向，单位 M15 根数 |
| `InpCounterBiasMinScore` | `75.0` | Stricter score required for opposite-bias scalp | 逆向机会的更高评分门槛 |

## 图表与面板

| Input | Source default | English source description | 中文说明 |
| --- | --- | --- | --- |
| `InpShowZoneBoxes` | `true` | Draw Order Block (OB) Boxes on Chart | 显示 M5 OB 区 |
| `InpShowFVGBoxes` | `true` | Draw Fair Value Gap (FVG) Boxes on Chart | 显示 M5 FVG 区 |
| `InpShowStructureLines` | `true` | Draw HH/HL/LH/LL + BOS/CHoCH + Equilibrium | 显示结构线、摆点与均衡线 |
| `InpShowMSNRMap` | `true` | Draw MSNR HTF map (King/A/V/OCL/QML/SBR/RBS) | 显示高周期 MSNR 地图 |
| `InpShowFibLevels` | `true` | Draw formation Fib 0.618 / 0.705 / 0.786 | 画 0.618、0.705、0.786 形成回撤线 |
| `InpShowM3Refine` | `true` | Draw last accepted M3 OB/FVG refinement | 显示保存的 M3 OB/FVG 细化区 |
| `InpDemandColor` | `clrLime` | Fresh Demand Zone Color | M5 需求 OB 的可配置颜色 |
| `InpSupplyColor` | `clrRed` | Fresh Supply Zone Color | M5 供给 OB 的可配置颜色 |
| `InpFVGBullColor` | `clrAqua` | Bullish FVG Color | M5 看涨 FVG 的可配置颜色 |
| `InpFVGBearColor` | `clrOrange` | Bearish FVG Color | M5 看跌 FVG 的可配置颜色 |
| `InpBOSColor` | `clrGold` | BOS / CHoCH Structure Line Color | 源码用于 M15 摆动高低点流动性虚线及标签 |
| `InpEQColor` | `clrDarkGray` | 50% Equilibrium Line Color | M15 50% 均衡点线与标签 |
| `InpShowDashboard` | `true` | Show Stats Dashboard | 显示统计面板 |
| `InpDashboardX` | `10` | Dashboard X Position | 面板横向偏移，像素 |
| `InpDashboardY` | `25` | Dashboard Y Position | 面板纵向偏移，像素 |
| `InpDashboardDark` | `true` | Dashboard Theme: Dark (false = Light) | 启用深色面板 |
