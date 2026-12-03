# YANSTD 输入参数中文手册

依据当前 `YANSTD.mq5` 的 204 个输入编写，表中为**源码默认值**。加载 `.set` 后，以 F7 输入及初始化日志为准。`points` 按品种 `_Point` 换算，`pip` 按 EA 品种换算逻辑，`R` 为初始风险距离倍数；UTC 加 8 小时为北京时间。回测和读图参见 [README 中文说明](README.zh-CN.md)。

## MSNR

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpMSNRScanBars` | `300` | M15 区域回看根数 |
| `InpMSNROTEFibMin` | `0.618` | 严格 OTE 回撤比例下界 |
| `InpMSNROTEFibMax` | `0.786` | 严格 OTE 回撤比例上界 |
| `InpRequireZoneOTE` | `true` | 要求区域位于严格 OTE 带，适用性随路径而异 |
| `InpSetupMode` | `SETUP_SMC_PRIMARY` | 2 为 SMC 主导并叠加 MSNR，3 为纯 SMC |

## King SNR

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpKingSNR_PrimaryTF` | `PERIOD_H4` | 高周期主参考及优先方向 |
| `InpKingSNR_SecondaryTF` | `PERIOD_H1` | 主周期无有效区域时的备用周期 |
| `InpKingSNR_LookbackBars` | `150` | 高周期回看根数 |
| `InpUseLayer2M15Gate` | `true` | 要求 MSNR 与 M15 SMC 的 OB/FVG 区重叠，纯 SMC 不扫描 MSNR |

## 系统执行

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpMagicNumber` | `888999` | 交易归属编号，隔离各实例订单与统计 |
| `InpSlippage` | `30` | 请求允许滑点，单位 points |
| `InpAutoTrading` | `true` | 自动交易开关，还需 MT5 全局及 EA 权限 |
| `InpTradeRetryAttempts` | `2` | 临时交易错误的额外重试次数，0 关闭重试 |
| `InpTradeRetryDelayMs` | `250` | 重试间隔，毫秒 |
| `InpEnablePushAlerts` | `false` | 启用关键提醒，需配置 MT5 推送 |

## 周期与结构

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `inp_htf_period` | `PERIOD_M15` | 方向周期，默认 M15 |
| `inp_mtf_period` | `PERIOD_M5` | 关注区周期，默认 M5 |
| `inp_ltf_period` | `PERIOD_M3` | 执行确认周期，默认 M3 |
| `InpUseM5Refinement` | `true` | 在 M3 确认前用 M5 细化区域 |
| `InpRequireM5ContainedInM15` | `true` | 指定类型需被 M15 区包含，QML 按重叠和 ATR 容差 |
| `inp_m15_depth` | `12` | M15 ZigZag 搜索深度 |
| `inp_m15_dev` | `5` | M15 ZigZag 偏差阈值 |
| `inp_m15_back` | `3` | M15 ZigZag 回退根数 |
| `inp_m5_depth` | `8` | M5 ZigZag 搜索深度 |
| `inp_m5_dev` | `3` | M5 ZigZag 偏差阈值 |
| `inp_m5_back` | `3` | M5 ZigZag 回退根数 |
| `inp_m3_depth` | `5` | M3 ZigZag 搜索深度 |
| `inp_m3_dev` | `2` | M3 ZigZag 偏差阈值 |
| `inp_m3_back` | `2` | M3 ZigZag 回退根数 |
| `InpStructureSwingWing` | `2` | QML 和 King SNR 摆点两侧所需根数 |
| `InpFVGSwingWingLTF` | `3` | 低周期及 H1 的 FVG 结构摆点翼宽 |
| `InpFVGSwingWingHTF` | `2` | H4 的 FVG 结构摆点翼宽 |
| `InpCHoCHTransitionMaxBars` | `12` | 从 CHoCH 等待确认 BOS 的 M15 根数上限 |

## 测试执行

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpLimitExpirationBars` | `30` | 限价单寿命，按执行周期计，0 为撤销前有效 |
| `InpTesterExecutionMode` | `TESTER_MATRIX_OFF` | 0 为变体采集，1 为严格复现单一最佳入场，2 为关闭矩阵的单一最佳入场 |
| `InpStrictValidationLearning` | `false` | 允许严格验证模式学习，关闭时默认只读 |

## SMC 与精度

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `inp_fvg_min_multiplier` | `1.5` | FVG 最小价差相对点差的倍数 |
| `InpFibMatchTolerance` | `0.030` | 距指定 Fib 比例的最大偏差 |
| `InpEntryVariants` | `"ALL"` | 允许入场类型，ALL 或逗号分隔 OB_15、OB_45、FVG_50、FIB_618、FIB_705、FIB_790 |
| `InpVariantClusterMinATR` | `0.50` | 同一信号多个候选的最小间隔，单位 ATR |
| `inp_zone_max_bars` | `96` | M5 关注区最长有效根数，0 关闭年龄过期 |
| `InpPOIScanBars` | `1200` | 扫描历史 M5 OB/FVG 的根数 |
| `InpMinTradeGrade` | `"D"` | 允许交易的最低评级 |
| `inp_sl_buffer_pips` | `1.5` | 结构止损缓冲，单位 pip |
| `inp_max_spread` | `800` | 点差硬上限，单位 points |
| `InpMaxEntryDistanceATR` | `1.50` | 候选限价最多离现价多少倍 M5 ATR，0 关闭 |
| `InpMinSLPips` | `0.0` | 止损距离 pip 下限，0 关闭 |
| `InpUseATRStopBounds` | `true` | 将 ATR 距离用于止损边界 |
| `InpRejectOutOfBoundsSL` | `false` | 自然止损超出边界时拒绝候选 |
| `InpSLMinATRMult` | `0.35` | 止损距离的 ATR 下限倍数 |
| `InpSLMaxATRMult` | `2.50` | 止损距离的 ATR 上限倍数 |
| `InpMaxSLPips` | `0.0` | 止损距离 pip 上限，0 关闭 |
| `InpPOIInvalidationCloses` | `2` | 判定区域失效需要连续越界收盘的根数 |
| `InpPOIInvalidationBufferPips` | `8.0` | 判定区域越界的缓冲，单位 pip |

## 动态点差

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpUseDynamicSpread` | `true` | 允许滚动估算点差阈值，启用 ATR 点差时以 ATR 路径为先 |
| `InpDynamicSpreadSamples` | `200` | 滚动点差样本数 |
| `InpDynamicSpreadStdDevMult` | `3.0` | 滚动均值加多少倍标准差 |
| `InpDynamicSpreadFloor` | `15` | 滚动阈值下限，单位 points |

## 仓位与风险

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpMultiLayerEntry` | `false` | 允许同一品种逐步叠加交易机会 |
| `InpRiskPercent` | `1.5` | 比例仓位的基础风险百分比 |
| `InpUseDynamicRisk` | `true` | 证据充足的弱势分组可将比例仓位降至半倍 |
| `InpFixedLot` | `0.0` | 大于零使用固定手数，0 使用比例仓位 |
| `InpMaxLot` | `0.0` | 单笔绝对手数上限，0 关闭 |
| `InpAllowSingleExitFallback` | `true` | 手数不足以分批时允许用单一退出 |
| `InpScanAllPOIsWhenNoTrigger` | `true` | 无触发时扫描全部有效关注区，能否入场仍看所走路径 |
| `InpMaxActivePositions` | `1` | 并行持仓上限，执行路径也用它限制候选容量 |
| `InpMultiPosMinDistPips` | `40.0` | 独立交易机会的最小距离，单位 pip |
| `InpMaxAggregateRiskPct` | `5.0` | 持仓与挂单合计风险上限百分比，0 关闭 |
| `InpRejectBelowMinLot` | `false` | 低于券商最小手数时拒绝，关闭时允许按规则夹至最小手数 |

## SmartBrain 与日志

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpUseSmartBrain` | `true` | 启用学习和仓位权重 |
| `InpMinAIConfidence` | `42.0` | 弱势分组信心低于此阈值时可限制至半倍仓位 |
| `InpAILearning` | `true` | 允许持续学习 |
| `InpTesterBrainSource` | `BRAIN_TEST_REALTICK` | 0 使用真实 tick 证据，1 使用 OHLC 证据，应与实际模型匹配 |
| `InpBrainInstrumentKey` | `"XAUUSD"` | 跨券商品种后缀统一用的数据库键 |
| `InpBrokerSpecificLiveBrain` | `true` | 按券商隔离实时学习 |
| `InpDataCollectionMode` | `false` | 历史测试探索模式，只在测试器启用 |
| `InpCollectionMaxPositions` | `8` | 探索模式并行持仓上限，需对冲账户 |
| `InpCollectionMaxPending` | `8` | 探索模式独立挂单上限 |
| `InpCollectionRiskPct` | `0.10` | 每个探索仓位的风险百分比 |
| `InpCollectionAllSessions` | `true` | 采集时是否覆盖通常禁入的时段 |
| `InpBrainDecayHalfLifeDays` | `1095.0` | 历史证据衰减半衰期，天 |
| `InpQAlpha` | `0.15` | Q 学习更新率 |
| `InpQGamma` | `0.90` | Q 学习折扣因子 |
| `InpQMinUpdates` | `8` | 允许 SKIP 影响仓位前所需的加权观测数 |
| `InpQRewardClip` | `2.0` | 限制奖励绝对值，单位 R |
| `InpBrainMinRewardRisk` | `1.00` | 诊断参考值，源码未用它阻断入场或限制仓位 |
| `InpBrainLiveWeight` | `1.00` | 实时证据权重 |
| `InpBrainRealTickWeight` | `0.70` | 真实 tick 证据权重 |
| `InpBrainOHLCWeight` | `0.30` | OHLC 证据权重 |
| `InpBrainEventJournal` | `true` | 记录 TAKE 与 SKIP 事件到分段日志 |
| `InpBrainEventJournalInTester` | `false` | 在非可视化测试器中写事件日志 |
| `InpBrainJournalSegmentMB` | `64` | 日志分段大小，MB |
| `InpDiagnosticIntervalMinutes` | `60` | 实时诊断间隔，分钟，0 仅退出汇总 |
| `InpLogLevel` | `LOG_LEVEL_INFO` | 0 错误、1 警告、2 信息、3 调试 |
| `InpOOSStart` | `0` | 样本外归因时间界线，0 不拆分 |

## 账户保护与新闻

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpFridayCloseEnabled` | `true` | 启用周五定时平仓 |
| `InpFridayCloseHour` | `20` | 周五平仓小时，UTC |
| `InpMaxDailyLossPct` | `10.0` | 当日亏损达到此百分比后禁开，0 关闭 |
| `InpMaxEquityDDPct` | `0.0` | 净值峰值回撤熔断百分比，0 关闭 |
| `InpMarginSafetyBufferPct` | `20.0` | 相对所需保证金预留的可用保证金百分比 |
| `InpMinMarginLevelPct` | `200.0` | 保证金水平低于此百分比禁开，0 关闭 |
| `InpUseNewsFilter` | `true` | 新闻窗口启用暂停开仓 |
| `InpNewsPreMinutes` | `30` | 事件发布前禁开分钟数 |
| `InpNewsPostMinutes` | `30` | 事件发布后禁开分钟数 |
| `InpNewsHighOnly` | `true` | 仅筛高影响事件 |
| `InpNewsTesterSimulate` | `true` | 在回测模拟 NFP、CPI、FOMC，和实时日历可能不同 |
| `InpFomcDatesOverride` | `""` | 手工覆盖 FOMC UTC 日期，逗号分隔 YYYY-MM-DD |
| `InpNewsLivePositionAction` | `NEWS_POSITION_PARTIAL_CLOSE` | 新闻发布时持仓动作，0 保留、1 减仓、2 平仓 |
| `InpNewsLivePartialPct` | `50.0` | 新闻减仓比例，仅动作 1 使用 |

## 交易时段

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpUseTimeFilter` | `true` | 启用交易时段过滤 |
| `InpRequireKillzone` | `true` | 要求伦敦或纽约 Killzone，按策略 UTC 定义 |
| `InpBlockOverlapSession` | `false` | 禁止伦敦纽约重叠时段开仓 |
| `InpTimeFilterMode` | `TIME_FILTER_ROLLOVER_HOLE` | 0 使用允许窗口，1 使用禁开窗口 |
| `InpStartHourUTC` | `7` | 允许窗口起点，UTC 小时 |
| `InpEndHourUTC` | `19` | 允许窗口终点，UTC 小时 |
| `InpRolloverBlockStartUTC` | `20` | 禁开窗口起点，UTC 小时 |
| `InpRolloverBlockEndUTC` | `23` | 禁开窗口终点，UTC 小时 |
| `InpFridayCutoffHour` | `15` | 周五停止新入场的 UTC 小时 |
| `InpPauseBarsAfterUnexpectedGap` | `4` | 异常报价缺口后暂停的 M3 根数，0 关闭 |
| `InpBlockSundayOpen` | `true` | 周日复开时暂停开仓 |
| `InpSundayOpenBlockHours` | `2` | 周日复开后暂停小时数 |
| `InpTesterUTCOffsetWinter` | `0` | 测试器券商冬季时钟相对 UTC 的偏移 |
| `InpTesterUseEuropeanDST` | `false` | 夏季是否按欧洲夏令时加一小时 |

## 市场质量与离场

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpUseADXGuard` | `true` | 启用 M15 ADX 软评分 |
| `InpADXHardGateOnMode0` | `false` | 已废弃的模式 0 硬限制，保留兼容旧预设 |
| `InpADXPeriod` | `14` | M15 ADX 周期 |
| `InpMinADX` | `20.0` | 低于此 ADX 值触发软扣分 |
| `InpADXSoftPenalty` | `10.0` | ADX 最大扣分 |
| `InpUseATRSpreadGate` | `true` | 用 M5 ATR 计算允许点差 |
| `InpATRSpreadPeriod` | `14` | 点差门槛使用的 M5 ATR 周期 |
| `InpUseMinimumRRRGate` | `true` | 启用最低结构盈亏比检查，作用范围按入口和退出模式 |
| `InpMinimumStructuralRRR` | `1.10` | 结构目标与风险距离比的阈值，需结合路径及日志 |
| `InpUseTimeInvalidation` | `true` | 持仓迟迟未产生有效位移时提前退出 |
| `InpTimeInvalidationBarsM5` | `16` | 时间失效的 M5 根数 |
| `InpTimeInvalidationMinRR` | `0.7` | 曾达到该 R 后跳过时间失效处理 |
| `InpDisplacementATRFrac` | `0.35` | 有效顺向位移相对于 M5 ATR 的比例 |
| `InpUseM3StructureTrailAt1R` | `false` | 启用 R 驱动的 M3 结构追踪保护 |
| `InpStructureTrailStartRR` | `1.2` | 实际结构追踪开始所需 R 倍数 |
| `InpStructureTrailBufferATR` | `0.75` | 摆点外追踪缓冲的 ATR 倍数 |
| `InpUseSecondaryBOSScaleIn` | `true` | 第 2 笔及以后要求首笔已受保护并出现新 M3 BOS |

## 止盈与追踪

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpExitMode` | `EXIT_STRUCTURAL_POI` | 0 分批、1 固定 R、2 对侧结构关注区 |
| `InpFixedRR` | `2.0` | 固定 R 模式的全仓止盈倍数 |
| `InpUseEarlyBEP` | `false` | 启用提前保本 |
| `InpEarlyBEPPips` | `50.0` | 提前保本的浮盈触发距离，pip |
| `InpEarlyBEPBuffer` | `5` | 保本止损额外缓冲，pip |
| `InpUseTP1` | `true` | 启用第一档退出，结构模式走独立分批规则 |
| `InpTP1RR` | `0.9` | 分批模式第一档触发 R |
| `InpTP1ClosePct` | `50.0` | 分批模式第一档平仓比例 |
| `InpTP2RR` | `1.6` | 分批模式第二档触发 R |
| `InpTP2ClosePct` | `25.0` | 分批模式第二档平仓比例 |
| `InpEmergencyServerTPRR` | `0.0` | 应急服务器 TP 的 R 倍数，结构模式走 POI 目标 |
| `InpPoiPartialPips` | `80.0` | 结构模式分批触发距离，pip |
| `InpMinRunnerInitialLot` | `0.04` | 达到结构分批所需的初始最小手数 |
| `InpTP1ProfitLockPips` | `0` | 结构分批后锁盈距离，0 为入场保本 |
| `InpAutoRoundLot` | `true` | 按券商手数步长调整分批量 |
| `InpUseTrailing` | `false` | 启用常规追踪，结合止盈模式生效 |
| `InpTrailSwingTF` | `PERIOD_M5` | 追踪参考的摆点周期 |
| `InpTrailSwingLeftBars` | `2` | 摆点左边需多少根已收棒 |
| `InpTrailSwingRightBars` | `2` | 摆点右边需多少根已收棒 |
| `InpTrailSwingBufferPips` | `10.0` | 摆点之外的追踪缓冲，pip |

## 止损缓冲与锁盈

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpUseDynamicSLBuffer` | `true` | 启用随 ATR 变化的止损缓冲 |
| `InpSLATRMult` | `0.50` | 结构摆点以外的 ATR 缓冲倍数 |
| `InpUseMilestoneLock` | `false` | 启用里程碑锁盈，按退出模式生效 |
| `InpMilestoneTriggerR` | `1.50` | 锁盈触发 R 倍数 |
| `InpMilestoneLockR` | `0.50` | 锁住多少 R |
| `InpMilestoneTriggerPips` | `120.0` | R 触发值不大于零时的旧 pip 触发距离 |
| `InpMilestoneLockPips` | `60` | R 锁盈值不大于零时的旧 pip 锁盈距离 |
| `InpUseOpposingPOIExit` | `false` | 启用遇到反向 OB 时提前退出或减仓 |
| `InpOpposingMinProfitPips` | `20.0` | 反向关注区退出所需的最低浮盈，pip |

## ATR 引擎

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpATRPeriod` | `14` | 动态距离参考的 ATR 周期 |
| `InpMinFVG_ATR_Mult` | `0.30` | FVG 最小缺口的 ATR 倍数 |
| `InpMaxFVGBarAge` | `36` | FVG 在所属周期上的最大年龄，单位根数 |
| `InpMaxOBBarAge` | `0` | M15 二层 OB 最大年龄，0 不限 |
| `InpOBRequireOppositeColor` | `false` | 要求 OB 基础 K 线与位移蜡烛反色 |
| `InpFVGImpulseBodyRatio` | `0.70` | FVG 中间 K 线最小实体占比 |
| `InpRequireFVGStructureOverlap` | `true` | 要求入场 FVG 与结构或关键价位重叠 |
| `InpProximityATRMult` | `0.25` | MSNR 触及或缓解的 ATR 容差倍数 |
| `InpTrailBEATRMult` | `1.00` | 达到多少倍 ATR 浮盈后启用保本 |
| `InpTrailDistATRMult` | `1.50` | 追踪距离的 ATR 倍数 |
| `InpMaxSpreadATRMult` | `0.25` | M5 ATR 点差倍率，结果受上下限钳制，0 关闭该倍率 |
| `InpSpreadCapFloorPips` | `3.5` | ATR 点差阈值下限，单位 pip |

## 结构确认

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpUseLiquiditySweep` | `true` | 已确认的流动性扫荡可加分 |
| `InpRequireM3Sweep` | `true` | 相关入口要求 M3 扫荡和 CHoCH 联合确认，关闭后扫荡仍可加分 |
| `InpUseOTEFilter` | `true` | 使用扩展 OTE 61.8%–86.6% 加分 |
| `InpMinimumSoftScore` | `45.0` | 顺方向机会最低合成评分 |
| `InpAllowCounterBias` | `true` | M15 结构停滞后允许评估逆方向 |
| `InpCounterBiasStagnationBars` | `16` | 结构方向未变多久后可评估逆向，单位 M15 根数 |
| `InpCounterBiasMinScore` | `75.0` | 逆向机会的更高评分门槛 |

## 图表与面板

| 参数 | 源码默认值 | 中文说明 |
| --- | --- | --- |
| `InpShowZoneBoxes` | `true` | 显示 M5 OB 区 |
| `InpShowFVGBoxes` | `true` | 显示 M5 FVG 区 |
| `InpShowStructureLines` | `true` | 显示结构线、摆点与均衡线 |
| `InpShowMSNRMap` | `true` | 显示高周期 MSNR 地图 |
| `InpShowFibLevels` | `true` | 画 0.618、0.705、0.786 形成回撤线 |
| `InpShowM3Refine` | `true` | 显示保存的 M3 OB/FVG 细化区 |
| `InpDemandColor` | `clrLime` | M5 需求 OB 的可配置颜色 |
| `InpSupplyColor` | `clrRed` | M5 供给 OB 的可配置颜色 |
| `InpFVGBullColor` | `clrAqua` | M5 看涨 FVG 的可配置颜色 |
| `InpFVGBearColor` | `clrOrange` | M5 看跌 FVG 的可配置颜色 |
| `InpBOSColor` | `clrGold` | 源码用于 M15 摆动高低点流动性虚线及标签 |
| `InpEQColor` | `clrDarkGray` | M15 50% 均衡点线与标签 |
| `InpShowDashboard` | `true` | 显示统计面板 |
| `InpDashboardX` | `10` | 面板横向偏移，像素 |
| `InpDashboardY` | `25` | 面板纵向偏移，像素 |
| `InpDashboardDark` | `true` | 启用深色面板 |
