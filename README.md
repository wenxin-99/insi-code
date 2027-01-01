# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.52`

> Insi Code v0.6.52：全新推出 Live 语音最高优先级置顶浮窗（样板 A · 灵动岛胶囊）——仅在启用 Live 时自动唤起，采用 screen-saver 最高置顶层与全屏应用上方可见，支持收起态顶部居中零抢焦点胶囊、高风险权限审批自动展开与结案自动收回、跨屏多 DPI 拖拽归位、原生截屏自排除防套娃以及异常关闭自动停机防误计费；同步精简设置页「电脑控制 → Insi Live 实时语音协同」冗余说明文案，并保留 Codex v0.179.0 内核。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.52.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.52/Insi-Code-Setup-0.6.52.exe)（214.16 MB）
- **SHA-256**：`cc63ca5013e75ec4f8968ad7cdc904471e2fa50a67cbd17b948ff5285acb13a1`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
