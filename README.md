# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.21`

> Insi Code 0.6.21 完成电脑控制第二阶段升级（协议优先结构化通道 + macOS 原生后端代码）：1）BuiltinNodeRuntime（BYOK/自定义模型）原生打通 browser_* 浏览器协议工具（与 Codex insi_browser 对等，含只读/审批/子智能体门禁与异常隔离）；2）新增结构化 OpenSSH 远程通道（computer_ssh_list_hosts / computer_ssh_exec，强制 BatchMode=yes 免密密钥、主机/用户名正则校验、危险命令拦截、敏感输出自动脱敏、AbortSignal 中止）；3）新增结构化 Office/表格/文档通道（computer_office_read / computer_office_write，零新增依赖纯 Node.js OOXML 读写 .csv/.tsv/.xlsx/.docx/.pptx，Windows 已安装 Excel 时支持 COM 公式求值与活动文档附着，消除双点 COM 泄漏并按 PID 兜底确保零后台 EXCEL.EXE 残留）；4）注入五级「协议优先、GUI 兜底」智能路由提示词，电脑控制工具扩充至 23 项（8 只读 / 15 主动）；5）新增 macOS 原生 Swift 助手源码 InsiComputerAgentMac.swift（AXUIElement + AXSecureTextField 密码防护 + Vision OCR + CoreGraphics SoM）与零编译 AppleScript/screencapture 兜底及 TCC 授权引导（说明：当前构建验证在 Windows 11 主机完成，macOS 端已通过 Mock NDJSON 协议 E2E、兜底适配器单测与 Swift 静态契约扫描，swiftc 原生编译与 TCC 真机实测待 macOS 环境补验）。此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.21.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.21/Insi-Code-Setup-0.6.21.exe)（220.20 MB）
- **SHA-256**：`a25ae3a5ba41fb588da9d1e92474b740cdf9ad7b51dd6e626b208e1591fc31d1`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
