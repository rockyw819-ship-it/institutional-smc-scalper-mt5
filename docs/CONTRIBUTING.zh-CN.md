# YANSTD 中文贡献指南

对应 [原贡献指南](../CONTRIBUTING.md)。

- 修改 EA、Modules 或 GUI 源码，要求 MetaEditor 编译 0 错误、0 警告。
- 输入 schema 是各预设和工具的兼容契约。变更前核对实际源码、预设和解析器。原指南的 204 是历史数字，当前数量见 [输入参数手册](INPUT_PARAMETERS.zh-CN.md)。
- 策略或参数改动按原指南要求提供至少五年真实 tick 回测、PF ≥ 1.30、最大净值回撤 ≤ 15%、至少 500 笔，以及样本外或滚动验证。短期排障回放用于定位成交管线。
- 从 main 创建功能分支，验证编译；新增预设检查 Tools/mkpreset.py；PR 附净利润、PF、回撤和成交量与基准的对照。
