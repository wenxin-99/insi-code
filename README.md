# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.25`

> Insi Code 0.6.25 全通道桌面能力升级与 48 题高复杂度基准扩展：1）浏览器控制（CDP 与应用内浏览器桥接）：browser_get_text 支持 include_elements/max_elements 返回可见可交互元素与 CSS 选择器，browser_type 支持原生 <select> 选项匹配与可选 press_enter 提交，新增 browser_scroll 与 browser_wait_for（严格保留只读工具 3 项不变量）；2）结构化 Office 纯 OOXML 引擎：新增 readAllXlsxSheetsPure / buildMultiSheetXlsxBufferPure 实现 .xlsx 写入时保留全簿工作表与公式，DOCX 写入与回读支持真实 <w:tbl> 表格块，新增零依赖 .pptx 演示文稿生成与 write_slides 操作；3）Windows 原生 UIA 自动化代理（InsiComputerAgent.exe）：补齐 IUIAutomationExpandCollapsePattern (10005) 与 IUIAutomationScrollItemPattern (10017)，支持 ScrollIntoView、ExpandCollapse 展开折叠以及 ComboBox 展开弹窗 ListItem 精确选择（ComboBoxSelect）；4）结构化 SSH 安全加固：新增拦截 curl/wget 管道执行脚本（| sh/bash/python/perl）及 chmod/chown -R 危险提权；5）跨软件标准化基准从 36 题扩展至 48 题（6 领域 × 8 题），新增多工作表保留、DOCX→PPTX、下拉+异步提交、多标签+深度滚动、多主机非零退出排障、ComboBox+子模态弹窗+右键菜单、鼠标拖拽滑块+可滚动 ListBox、解释器注入、符号链接逃逸及四通道联动综合题。说明：macOS 原生 swiftc 编译与 TCC 真机实测仍待 macOS 主机补验；此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.25.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.25/Insi-Code-Setup-0.6.25.exe)（220.21 MB）
- **SHA-256**：`b1c702c56253ff86133edfc00cc5d440a79d299f9109f823f9340156b173cb1e`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
