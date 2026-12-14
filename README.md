# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.7`

> 版本 0.6.7（桌面实时流式同步合批节流与 429 退避加固）：将流式事件推送间隔由 140ms 调优为 450ms，新增 tool_output_delta / tool_update / status / token_usage_updated 相邻事件合并与 64 条缓冲上限保护，移除 tool_update 立即刷网以显著降低并发请求数；新增 HTTP 429 Retry-After 自动退避与终态关键事件（turn_start / approval_required / turn_complete / turn_error）保活补发，避免长思考或工具高频输出触发网关限流中断。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.7.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.7/Insi-Code-Setup-0.6.7.exe)（218.73 MB）
- **SHA-256**：`9dedd2e916dabc8bbea3971c26d7c1045436ac8f0a901a9201ec0db52c9c84b4`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
