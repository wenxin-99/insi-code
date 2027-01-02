# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.54`

> Insi Code v0.6.54：全面修复上下文超限不压缩与压缩过程不可见问题——① 统一 Codex 目录/App Server/exec、内置引擎与前端的自动压缩触发阈值为模型有效上下文窗口的 95%（20 万窗口 19 万、100 万窗口 95 万）；② 修复 Anthropic 流式 message_delta 漏采输入/缓存 Token 并在上游漏报 input_tokens=0 时启用本地估算兜底（标注「估算」徽标），消除误报 0.2% 导致不压缩；③ 内置引擎每步自动执行 95% 阈值压缩，Codex 完整接入 contextCompaction / thread/compacted / thread/compact/start 原生事件；④ 对话时间线新增可展开的「上下文压缩详情卡片」（压缩前后 Token、节省量、折叠条数与来源），顶栏/浮窗新增 95% 阈值线与一键「立即压缩上下文 (/compact)」入口，并保留 Codex v0.179.0 内核。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.54.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.54/Insi-Code-Setup-0.6.54.exe)（214.17 MB）
- **SHA-256**：`e03e414e28f37129a1ad07cf8b75290f8632255d8e135e303dd50b1ffd19de7c`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
