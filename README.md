# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.32`

> 中断后区分成功、待核实和需重新审批的操作。支持在原线程从检查点继续，按轮次查看进度，并检查 PPTX 页数、表格错误和其他常见成品的文件结构。Web 远程续做需要配套平台更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.32.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.32/Insi-Code-Setup-0.5.32.exe)（298.00 MiB）
- **SHA-256**：`1a8c59bb0002a562e0a0c1c24959945eb048a042e41c7f46c4528924f0e18c22`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
