# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.18`

> Insi Code 0.6.18 全面补齐 Windows 桌面软件操控能力（双引擎 Builtin/BYOK 与 Codex 均已接入，共 15 个标准化工具）：1）新增启动本机应用/快捷方式/打开文件或 URL（computer_launch_app）、切换前置窗口（computer_focus_window）、窗口最大化/最小化/还原/移缩/温和关闭（computer_window_action）、UI Automation 控件树读取与控件级点击/设值（兼容 Win32 与 WinForms 自绘控件及密码框脱敏）、DPI 校准物理坐标点击/双击/拖拽/滚轮、Win32 Unicode SendInput 中英文与特殊符号输入（不污染剪贴板）、真实快捷键组合（computer_press_keys）及剪贴板读写；2）双屏 4K 超大图自动生成 ≤1920px JPEG 预览供视觉模型稳定看图，磁盘保留无损原图；3）新增环回审批桥接 ComputerMcpBridgeServer 与权限收紧后旧 MCP 会话自动回收，默认关闭且不随云同步开启，严格遵循只读拦截、询问弹窗确认与完全权限随时中止策略。此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.18.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.18/Insi-Code-Setup-0.6.18.exe)（220.12 MB）
- **SHA-256**：`fcf3c9f88d20f4a11311c57d3f5b86db98da5b420d0567c56b42c45a5cf73810`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
