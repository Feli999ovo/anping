# 按平（AnPing）`v1.1.1` 品牌统一版发布说明

- **版本号**：`v1.1.1`（PE 文件版本 / 程序集版本：`1.1.1.0`）
- **开源仓库**：[https://github.com/Feli999ovo/anping](https://github.com/Feli999ovo/anping)（原 `can-i-delete` 地址永久自动重定向）
- **安全审计报告**：[`docs/security-audit-report.md`](https://github.com/Feli999ovo/anping/blob/main/docs/security-audit-report.md)
- **适用系统**：Windows 10 / Windows 11 x64（需系统自带 `.NET Framework 4.8` 及 `Microsoft Edge WebView2 Runtime`）
- **发行形态**：纯净绿色免安装便携包 `anping-v1.1.1-win-x64-portable.zip`

---

## 一、`v1.1.1` 核心更新（全线品牌统一 · 完整保留 `v1.1.0` 极速内核与四层安全加固）

在完整保留 `v1.1.0` 原生 Win32 极速扫描/删除引擎（`11.8k` 精简代码、64 位位掩码规则 `536 万次/秒`、单句柄 POSIX 闭环删除与 50 项四层安全加固）的基础上，本版本完成产品、开源仓库与工程文件的全线品牌统一：

1. **全线统一为 `AnPing` / `anping`**：
   - GitHub 开源仓库正式更名为 **`Feli999ovo/anping`**（英文简介与 Topics 保留 *"Can I delete this?"* 语义说明，旧地址 `Feli999ovo/can-i-delete` 自动永久重定向）。
   - 主程序可执行文件由 `can-i-delete.exe` 正式更名为 **`AnPing.exe`**，工程文件更名为 **`AnPing.csproj`**，与便携压缩包 `anping-v1.1.1-win-x64-portable.zip` 彻底一致。
2. **向后兼容与安全自排除保留**：
   - `Rules/CacheRuleRegistry.cs` 与便携数据目录检测同时保护新目录（`AnPing`）与历史目录（`CanIDelete` / `can-i-delete`），绝不误判自身数据。
   - 调试与测试环境变量支持 `ANPING_*` 新前缀，并向下兼容既有 `CANIDELETE_*`。
3. **升级提示（从旧版升级）**：
   - 由于主程序已更名为 `AnPing.exe`，建议将 `anping-v1.1.1-win-x64-portable.zip` 解压到新目录使用；若希望沿用原有提示音偏好与审计日志，将旧目录下的 `data\` 文件夹复制到新目录与 `AnPing.exe` 同级即可。

---

## 二、首次使用与 SHA-256 校验指引

1. **请先完整解压再运行**：将 `anping-v1.1.1-win-x64-portable.zip` 完整解压到普通文件夹，再双击 `anping-v1.1.1-win-x64-portable\AnPing.exe`（切勿直接在压缩包预览窗口内双击）。
2. **校验 SHA-256**：
   ```powershell
   Get-FileHash .\anping-v1.1.1-win-x64-portable.zip -Algorithm SHA256
   ```
   对照本页附带的 `SHA256SUMS.txt` 核验一致后运行；若首次遇到 Windows Defender SmartScreen 提示，点击「更多信息」→「仍要运行」即可。

---

## 三、自动化验证矩阵

- **编译与二进制加固**：`build.bat` 0 错误 0 警告（`AnPing.exe`，PE `1.1.1.0`、`AMD64`、`HighEntropyVA=True`、`DynamicBase=True`、`NXCompat=True`、`DefaultDllImportSearchPaths(System32)`，WebView2 DLL 构建期 SHA-256 校验通过）。
- **C# 安全与功能回归**：`LegacyRepro` **17/17 PASS**、`SelfTest`（Groups A–F，含 `F8a–F8d` 快速通道防篡改与转义回归）**295/295 PASS**、`AnPingExplanationTest` **PASS**。
- **前端与实机 WebView2 测试**：**10/10** `tests/anping-*.cjs` **PASS**（含真实 WebView2 + `.NET DirectorySecurity` 便携目录隔离契约测试）。
