# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.30`

> 版本 0.5.30：全面升级本地端排版与数学公式显示（内置离线 KaTeX 渲染块级/行内 LaTeX 公式、行列式/矩阵/分式/\boxed{}、悬停一键复制 LaTeX 与货币 $ 防误判；优化正文行距、独立加粗步骤小节层次、嵌套与任务复选框列表、GFM 表格列对齐、引用块卡片与行内代码样式，并清洗截断 Shell 命令行残留转义引号；流式逐行渐显同步保护多行与行内公式不被截断）。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.30.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.30/Insi-Code-Setup-0.5.30.exe)（216.86 MB）
- **SHA-256**：`f4edc0bd79585b5929f6e3c94814b16f97d8e9b2d299177e4641f0f1634c1ee5`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
