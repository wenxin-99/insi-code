# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.29`

> 版本 0.5.29：彻底修复 Windows 客户端点击「重启并覆盖更新」退出后无后续的问题（改用 UTF-8 BOM PowerShell 独立更新守护进程与纯 ASCII Base64 派生启动，根治中文用户名路径下 cmd.exe chcp 65001 失效导致的路径乱码，新增父进程/文件锁等待、NSIS 原地覆盖参数 `/S --updated --force-run /D=`、自动重启兜底及失败回退图形向导，并落盘 updates/last-update.log 排障日志）；保留 v0.5.28 流式回复「逐行渐显」丝滑渲染与 Codex 内核免重启一键热更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.29.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.29/Insi-Code-Setup-0.5.29.exe)（214.93 MB）
- **SHA-256**：`5cc791d1ef946e5e3779778744c64e6c10ae28ab40672e3b4a1e16a36d8664fd`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
