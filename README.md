# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.51`

> Insi Code v0.6.51：完成 R6-R8 联合加固——新增独占非继承 Windows Job Object 启动器 InsiJobLauncher.exe 与 --job 进程树终止/只读复核，消除提前退出中间进程后的后台漏写与无归属误确认；修复并发复核等待预算互扰、ChildExitReaper 诊断异常与同 ID 替换错算；加固双端录音切换账号、非用户意图自动分析与旧录音器迟到错误隔离，并保留 Codex v0.179.0 内核。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.51.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.51/Insi-Code-Setup-0.6.51.exe)（214.13 MB）
- **SHA-256**：`e21bb09126121cdf62c391eb115ece0fd222dce4275ed847e68bfcf290d153c9`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
