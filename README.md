# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.28`

> Insi Code 0.6.28 修复 Codex 内核更新停留在 v0.172.0 的问题，并同步内置与热更新至官方 @openai/codex v0.179.0：1）升级随包内置 @openai/codex 至 v0.179.0，并同步发布独立精简热更新包 codex-engine-0.179.0-win32-x64.tar.gz（162.20 MB，免重启热切换，老版本客户端可一键升级）；2）新增官方 @openai/codex npm 通道自动发现机制：当仓库清单落后于官方稳定版时自动探测并仅接收正式稳定版（拒绝预发布版），强制要求官方 tarball 域名与 SHA-512 SRI 完整性校验，支持 package/vendor/<triple> 布局安全解包；3）加固 Windows 实机热更新稳定性：针对刚执行 400MB+ 新内核 --version 冒烟测试后可能出现的杀软/句柄 EPERM/EBUSY 瞬态锁增加退避重试，并修复发版脚本 SHA256SUMS.txt 的 .blockmap 校验和遗漏；4）设置面板不再硬编码 0.172.0 兜底文案，清晰标注官方通道与 SHA-512 校验状态；5）验证：25 套串行回归 153/153 全通（0 失败/0 跳过/零泄漏），真实 0.179.0 App Server 握手、子智能体 --strict-config 及真实 tar.gz 热更新冒烟 E2E 全通，安装包 7z 审计 MARKERS_FOUND=10/10、REAL_SECRET_HITS=0。说明：macOS 原生 swiftc 编译与 TCC 真机实测仍待 macOS 主机补验；此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.28.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/Insi-Code-Setup-0.6.28.exe)（213.63 MB）
- **SHA-256**：`8edc6bf8ab48d5bb6d232f06a61778402a9a474f3fb2eb37efc9c32c4cbb7bb8`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
