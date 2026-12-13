# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.38`

> 版本 0.5.38：1) 上下文容量浮窗全面升级：新增 6 维上下文组成占比明细（消息 / 系统工具 / 其他 / MCP 工具 / 技能 / 系统提示词，按占比降序蓝色渐变圆点 + 分段蓝色进度条 + 精确 100.0% 占比与 Token 悬停提示），同时保留平均缓存命中率与累计输入/缓存/输出统计；2) 全任务文件直达右侧第三栏预览：修复子目录生成文件（如 build_deck.py、render_preview.py、preview/deck.pdf、README.md）在正文回复、工具步骤行、媒体卡片与附件中无法直接预览的问题，支持浅层子目录自动解析、相对链接识别、点击直开右侧第三栏预览、行号高亮定位、文件上下切换、源码行号与深浅色主题适配及一键复制；3) 延续 v0.5.37 Windows 跨盘升级修复与 v0.5.33–v0.5.36 全路线编排能力。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.38.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.38/Insi-Code-Setup-0.5.38.exe)（218.54 MB）
- **SHA-256**：`716a8ba1503ca4e8c1efd8586b063604334da2ac83b0682e374ebee08483b4af`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
