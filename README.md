# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.41`

> 版本 0.5.41：全新上线 GPT/Codex 风格「应用内浏览器」右侧工作台面板（Ctrl+Shift+B）：1) 支持嵌入式多标签真实 Chromium 浏览与独立持久化登录态分区（Ctrl+1..9 快捷切页、Ctrl+T 新标签、左侧边框平滑拖拽调宽、切去 Diff/产物面板保活不重载）；2) 支持「可视化批注模式」：单击定位真实 DOM 元素或拖拽框选网页任意区域，自动截取高清局部截图并提取元素选择器与页面地址，一键添加到对话或直发 AI；3) 支持从本机 Chrome / Edge 一键导入书签及导入标准 Cookie 文件（JSON / Netscape cookies.txt）；4) 打通 `insi_browser` MCP 认证环回桥接与对话流内联卡片：AI 操作网页时实时展开右侧浏览器并同步显示「正在使用应用内浏览器」卡片，点击对话内 http/https 链接直接于应用内浏览器打开；5) 完整延续 v0.5.40 多级路径预览与 PDF 增强及 v0.5.37–v0.5.39 全部改进。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.41.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.41/Insi-Code-Setup-0.5.41.exe)（218.57 MB）
- **SHA-256**：`ecd2797b67f7d77a12c8778a6117d6df227ffbf420861741e44020dfefec8df9`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
