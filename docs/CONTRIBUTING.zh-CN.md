# Contributing to YANSTD MT5 EA

# 为 YANSTD MT5 EA 作贡献

Thank you for contributing to YANSTD! We welcome bug fixes, optimization hypotheses, and clean architectural improvements.

感谢为 YANSTD 作贡献！欢迎提交错误修复、优化假设，以及结构清晰的架构改进。

## Development Standards

## 开发标准

### 1. Compile Discipline
- Any changes to `YANSTD.mq5`, `Modules/*.mqh`, or `GUI/*.mqh` must compile in MetaEditor with **0 errors and 0 warnings**.
- Successful `.ex5` generation with compiler warnings is considered a test failure.

### 编译规范
- 修改 YANSTD.mq5、Modules/*.mqh 或 GUI/*.mqh 后，必须在 MetaEditor 中达到 0 错误、0 警告。
- 成功生成 EX5 后，任何编译警告依然算测试失败。

### 2. Schema Contract Invariant
- The EA input schema currently has **204 unique input parameters**.
- Do not add or remove `input` declarations lightly; doing so modifies the preset contract across all `.set` files.
- Prefer updating existing enums or using conditional logic before expanding the input schema.

### 输入结构契约
- EA 当前有 204 个唯一输入参数。
- 谨慎增删 input 声明，因为它会改变所有 SET 文件的预设契约。
- 扩展输入结构前优先考虑更新枚举或使用条件逻辑。

### 3. Backtest Verification
- Every proposed parameter change or algorithmic refinement must be backed by empirical evidence:
  - Minimum 5-year historical backtest on `XAUUSD` or target symbol with real ticks.
  - Verification of Profit Factor (PF >= 1.30), maximum equity drawdown (DD <= 15%), and minimum sample size (n >= 500 trades).
  - Walk-forward or out-of-sample validation.

### 回测验证
- 每一项参数变更或算法改进都必须有实证支持。
  - 对 XAUUSD 或目标品种至少进行五年真实 tick 历史回测。
  - 验证 PF ≥ 1.30、最大净值回撤 ≤ 15%、样本 ≥ 500 笔。
  - 执行滚动前推验证或样本外验证。

## Pull Request Process

## 提交拉取请求

1. Fork the repository and create your feature branch from `main`.
2. Ensure all MQL5 modules pass compilation.
3. If introducing a new `.set` preset, validate it using `python Tools/mkpreset.py`.
4. Open a PR with an evidence table (Net Profit, Profit Factor, Max Drawdown, Total Trades) comparing your branch against the baseline champion.

1. 派生仓库，从 main 创建功能分支。
2. 确保所有 MQL5 模块通过编译。
3. 新增 SET 预设时用 python Tools/mkpreset.py 验证。
4. 发起 PR，附基准与功能分支的净利润、PF、最大回撤、交易数证据对照表。
