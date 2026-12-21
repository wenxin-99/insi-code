# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.19`

> Insi Code 0.6.19 优化长链路桌面软件操控体验（针对 XTerminal 等多步 GUI/终端任务）：1）BuiltinNodeRuntime 单轮最大工具步数由 20 提升至 60，达上限时自动发起无工具收尾总结，不再误报“模型仅输出了过程说明，未返回最终回答”；2）新增 computer_wait 工具（支持中止并默认附带最新截屏），并为输入、快捷键、点击、控件操作、聚焦与窗口动作增加 wait_ms 与 capture_screenshot 参数，一步完成操作并观察画面；3）对话上下文仅保留最近 2 张桌面截屏并自动折叠更早截图，避免请求体膨胀拖慢长任务；4）修正活动摘要中桌面操控工具的中文标签（桌面截屏/键盘输入/查看窗口/等待刷新等，不再误标为“浏览器操作”）。此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.19.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.19/Insi-Code-Setup-0.6.19.exe)（220.12 MB）
- **SHA-256**：`50868713d669255d25e33f0a1ab439a11993d6f83ff27577c437b5b77ee3b85c`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
