# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.48`

> Insi Code v0.6.48 优化执行过程实时反馈与文件改动可读性：1) 修复长命令静默运行期间「正在执行 · 用时 X秒」卡在上一已完成步骤耗时的问题，实时计时包含首轮思考与当前运行中命令耗时并通过独立 1 秒轻量组件平滑跳动（零重绘正文与工具列表，同步适配 10 语显示）；2) 文件编辑条目全链路接入真实增删行数统计（+N 翠绿 / -M 玫红，覆盖 Builtin、Codex App Server、Codex Exec 与唯一编辑 turnDiff 安全回退，无改动或二进制文件不显示）；3) 为执行流各文件操作行、「涉及文件」标签及 Diff 审查文件列表的文件名后统一加上 35+ 种主流格式的原生风格 16×16 SVG 图标（JS/TS/React/Python/Vue/JSON/Shell/Rust/Go/C++/SQL/PDF/Office/音视频/Blender/PSD 等）。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.48.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.48/Insi-Code-Setup-0.6.48.exe)（214.09 MB）
- **SHA-256**：`00b821cf15c95f396d949362453ebb994dd3c7999d314ad4e3b423f1b3b80713`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
