# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.53`

> Insi Code v0.6.53：强化 Live 灵动岛置顶浮窗实时进度体验——① 增强最高置顶保活（2s screen-saver+moveTop、失焦与多屏分辨率变更自动重申）并与电脑操控急停条自动错位防重叠；② 新增工具中文人话步骤翻译与实时多步执行时间线（已完成/进行中/待确认/失败一目了然）；③ 胶囊收起态底部新增极细流光进度条并直显「步骤 N · 当前动作」，切到任意软件也能一眼看清执行到哪一步，并保留 Codex v0.179.0 内核。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.53.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.53/Insi-Code-Setup-0.6.53.exe)（214.16 MB）
- **SHA-256**：`a1c864542fdc1b207346333ee70c36716489a0923daf607532de3b4fab91faf3`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
