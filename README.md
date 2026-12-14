# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.6`

> 版本 0.6.6（活动发币高定卡片桌面实时弹窗、会话级关闭重弹与异步生图/本地参考图修复）：桌面端正式合入活动发币黑曜金/极光晶/朱红丝三主题高定领取卡片，修复 React 19 批处理导致 SSE 推送不重拉、登录/重连后未补拉活动及缓存未禁用问题，并在登录后/重连/窗口回焦/60s 轮询全链路自动拉取并支持关闭后刷新重弹（未领取且有余量时）；MCP 生图升级为异步提交与幂等轮询（防 30s 超时与重复扣费，兼容旧同步服务端）并新增桌面端本地参考图文件读取（扩展名/15MB/魔数安全校验）。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.6.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.6/Insi-Code-Setup-0.6.6.exe)（218.73 MB）
- **SHA-256**：`7d3edd474108756a7b486b29d8630379b057ceb18f6dd97dc3fbd959adf327e4`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
