# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.38`

> Insi Code v0.6.38 修复关闭主窗口后再次打开报 TypeError: Object has been destroyed 崩溃问题：1) 主窗口 closed 时立即清空 mainWindow 引用、销毁隐藏的电脑控制 HUD/屏幕引导浮层窗口并在 Windows/Linux 正常退出进程，杜绝后台僵尸残留；2) second-instance 与 activate 统一经安全生命周期控制器校验 isDestroyed/isQuitting，窗口已销毁时自动重建而不再崩溃；3) ComputerHudOverlay 销毁后增加防重入守卫，防止退出阶段重建隐藏窗口；4) 同步加固权限回调与右键菜单的 isDestroyed 检查并新增窗口生命周期回归测试。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.38.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.38/Insi-Code-Setup-0.6.38.exe)（213.95 MB）
- **SHA-256**：`9255ad71b2cc53c1db15e1242da0ccf7bcf9e41b5372e1a3a0cb1e7601bd1ce8`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
