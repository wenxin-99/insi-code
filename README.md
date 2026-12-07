# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.27`

> 版本 0.5.27：内置 GitHub Releases 直连自动更新通道（wenxin-99/insi-code），各本地端无需登录或依赖中转服务器即可自动检测、SHA-256 强校验下载并静默覆盖升级，同时保留 Insi 服务器自动回退；并包含 0.5.26 流式思考与回复全阶段状态优化、0.5.25 Web 同款动态问候语及 0.5.24 实时预览与子智能体全量修复。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.27.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/Insi-Code-Setup-0.5.27.exe)（214.93 MB）
- **SHA-256**：`59b9af5e2f98e52994f7f1577c61f297b6020fd9c9af2a774a390fdc99bca1c4`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
