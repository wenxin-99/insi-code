# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.16`

> Insi Code 0.6.16 改进了高负载下外部执行器进程树退出确定性（Windows taskkill 并发限流与后台确认回收）、多小时跨会话断点续扫与休眠空档隔离，以及多智能体跨模块语义契约冲突检测与可视化逐文件冲突裁决闭环（支持保留选定版本待验收、串行重排与保留现场归档）。此 Windows x64 安装包未签名。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.16.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.16/Insi-Code-Setup-0.6.16.exe)（220.08 MB）
- **SHA-256**：`b3f23f7c11b1eec5f496ed5acf28c4c711d0918fb787cc924f5b3ec0f8add9d1`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
