# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.5`

> 版本 0.6.5（子智能体独立编辑器与双内核/Codex 原生多智能体全链路实装）：升级设置页子智能体为独立现代卡片编辑视图，新增本机用户/当前项目作用域隔离、8 色双目颜色徽标、模型绑定、5 档可用工具权限（含 9 组细粒度自定义工具勾选）与「注入 AGENTS.md」独立开关，内置预设支持保护身份前提下自定义参数与一键恢复默认；对话输入框 @ 补全自动按工作区过滤并展示颜色徽标与权限标签；运行期在 Codex 与 Builtin 双内核真实拦截禁用工具分组与 MCP 挂载、关闭 AGENTS.md 时同步下发 project_doc_max_bytes=0，并实时物化同步 <codexHome>/agents/<slug>.toml 注册至 Codex 0.172.0 原生多智能体引擎。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.5.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.5/Insi-Code-Setup-0.6.5.exe)（218.62 MB）
- **SHA-256**：`58695a65c222048689856bd6593e4cdbac2f9126c602f8407aa22cca09e9e26a`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
