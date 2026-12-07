# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.28`

> 版本 0.5.28：全面升级流式回复「逐行渐显」丝滑渲染体验（正文与代码块按自然视觉行柔和淡入微上浮，严格保护加粗/行内代码/链接不撕裂，突发输出自适应追帧、历史消息零动画、支持系统减少动效设置），并将流式状态提示升级为三竖条柔光律动信号；延续 GitHub Releases 直连自动更新通道与既有全量稳定性修复。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.28.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.28/Insi-Code-Setup-0.5.28.exe)（214.93 MB）
- **SHA-256**：`33d4aea393d58480840d78f5e3aaa88cc2c8fb3bc435e070d0e515bff2d0d0f8`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
