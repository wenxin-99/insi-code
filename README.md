# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.14`

> Insi Code 0.6.14 改进了跨文件联合修复。内置模型可通过工具选择两个模块的候选修改，在隔离环境中预验失败后重新选择。写入前核对文件和授权，写入后复验，发现冲突时保留人工修改并暂停。改进了长任务中断恢复。部分 Windows 环境下终端取消或验证可能超时，请确认进程已退出后再重试。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.14.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.14/Insi-Code-Setup-0.6.14.exe)（220.00 MB）
- **SHA-256**：`1cbde9145f7deb62e3a8255d4b7e4ef727bdd27db8b4b000ad5fdcdc6f5d32ee`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
