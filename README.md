# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.42`

> Insi Code v0.6.42 落地 Codex 极简交织式执行流界面并优化排版体验：1) 新增有序 timeline 片段与 turnDurationMs 记录（完全兼容历史消息），在对话流内按「用时 X分钟 Y秒 ⌄ → 过程短句与单行聚合工具行交替 → 终态结论与交付物常驻折叠外」呈现；2) 无边框单行聚合工具行与左侧细线缩进明细（如「已运行 25 条命令」「已编辑 1 个文件、执行 Blender 1 次、运行 1 条命令」），保持右侧文件一键预览与视频任务质检卡片常驻；3) 全面中文化 creative_* 创作工具标签并精简思考字数显示（如 68.3k 字）；4) 修复「回到底部」悬浮按钮压字问题（右停靠并增加滚动底部留白）。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.42.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.42/Insi-Code-Setup-0.6.42.exe)（214.00 MB）
- **SHA-256**：`bfa5259cdd815f65bc97172660a152c2edfe04e4eed3d2556fd56ae7c898d6a4`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
