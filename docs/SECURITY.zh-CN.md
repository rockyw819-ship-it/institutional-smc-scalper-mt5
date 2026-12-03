# Security Policy

# 安全策略

## Supported Versions

## 支持版本

| Version | Supported          |
| ------- | ------------------ |
| 4.52.x  | :white_check_mark: |
| < 4.50  | :x:                |

| 版本 | 支持状态 |
|---|---|
| 4.52.x | 支持 |
| < 4.50 | 不支持 |

## Zero-Credential Invariant

## 凭据管理约定

YANSTD EA executes purely locally inside MetaTrader 5 client terminal environments.
- The EA does **not** make unauthorized external web requests.
- No broker account credentials, investor passwords, API keys, or webhooks are compiled or hardcoded into the MQL5 code.
- Dynamic news filtering via `NewsFilter.mqh` utilizes standard public calendar HTTP APIs without credential storage.

YANSTD EA 在 MT5 客户端本地运行。
- EA 不发出未经授权的外部网页请求。
- 券商凭据、投资者密码、API 密钥和 Webhook 均未编译或硬编码进 MQL5。
- NewsFilter.mqh 使用标准公开日历 HTTP API，无须保存凭据。

## Reporting a Vulnerability

## 报告漏洞

If you discover a security vulnerability or critical trade-execution flaw:
1. Please do **NOT** open a public issue.
2. Submit your findings privately via GitHub Security Advisories or contact the maintainers directly.
3. Include clear reproduction steps, EA version, symbol, and MT5 build number.

发现安全漏洞或严重交易执行缺陷时，请遵循以下步骤。
1. 请勿提交公开问题。
2. 通过 GitHub Security Advisories 私下报告，或直接联系维护者。
3. 提供复现步骤、EA 版本、品种和 MT5 构建号。
