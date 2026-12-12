# 安全政策（Security Policy）

## 支持的版本

当前仅对最新的 **`v1.1.x`** 系列提供安全修复与规则加固更新：

| 版本 | 支持状态 |
| --- | --- |
| `1.1.x` | 持续维护与安全更新 |
| `< 1.1.0` | 建议升级至最新 `1.1.x` |

## 已完成的全栈安全审计

本项目已针对四层架构（Host 宿主与提权边界、Engine 扫描与删除引擎、Rules 规则与内容证据校验、WebView2 前端与工具链）完成全量安全审计、修复与双轮独立复审（共 50 项分层 / 47 项去重问题，100% 闭环并纳入 `SelfTest` Group F 自动化回归）：

- 完整审计与修复矩阵：[`docs/security-audit-report.md`](docs/security-audit-report.md)

## 如何报告安全漏洞或误删风险

**请勿通过公开 Issue 直接披露尚未修复的安全漏洞或可绕过防误删守卫的利用细节。**

请优先通过以下私密渠道提交：
1. **GitHub Security Advisories（推荐）**：访问 [Security Advisories](https://github.com/Feli999ovo/anping/security/advisories/new) 私密提交报告。
2. 报告中建议包含：
   - 复现步骤、触发路径（请将真实用户名或隐私目录脱敏）与按平版本号；
   - 涉及的规则编号（如 `TMP-SYSTEMP`、`TMP-CHATCACHE`）或模块（`Host/`、`Engine/`、`Rules/`、`ui/`）；
   - 预期安全边界与实际行为对比。

我们会在收到报告后尽快核实复现，优先在隔离沙盒内补齐回归测试用例并发布修复版本。
