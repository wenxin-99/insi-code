# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.15`

> Insi Code 0.6.15 改进了只读模式、本地工作区和完全权限的切换与多窗口同步。长任务中断后可核查工作区、归档或创建只读复核任务，减少重复执行。修复 Windows 上停止任务后仍可能写入迟到补丁的问题。高负载时外部进程可能延迟退出，如提示停止未确认，请先核实工作区再重试。此 Windows x64 安装包未签名。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.15.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.15/Insi-Code-Setup-0.6.15.exe)（220.07 MB）
- **SHA-256**：`09783574edf30d49a75931a7e1d1cfeb9edf0cfd6ad9836143a1fa24b5dbf16e`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
