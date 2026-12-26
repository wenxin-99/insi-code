# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.50`

> Insi Code v0.6.50：完成 R1-R5 联合加固——修复录音暂停失败继续收音、恢复状态失真、填入输入框被提前终稿覆盖与 WebM 续段重复音频问题；新增原生 Win32 InsiTreeKill.exe 与三阶段中断/代际隔离机制保障进程树退出确定性；修复流式滚动回底/近底重连、模型厂商轮询并发上限与版本校验、同名目录行数统计与源码归档零测试残留。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.50.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.50/Insi-Code-Setup-0.6.50.exe)（214.11 MB）
- **SHA-256**：`b86dd5cc1e9ae2d6a7938857fc0fca36c987f0db5f9f0e20f5397eb1ae7ef295`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
