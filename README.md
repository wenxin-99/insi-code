# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.37`

> Insi Code v0.6.37 完成第一梯队编排器 6 项核心调优：1) 意图感知能力路由与动态工具/提示词瘦身（纯编程上下文体积立减 81.1%，支持 activate_capability_domain 按需激活且保持系统前缀不可变，兼容直接调用自动激活）；2) Anthropic 全协议 Prompt Caching（system/tools/user 自动 ephemeral 断点 + 400/422 不兼容代理自动无感回退）；3) 只读工具安全批量并发执行（最多 6 路并发并严格保序回填，写操作保持串行）；4) 长程历史工具观察滚动摘要压缩（保留最新 8 条原文，早期超长输出压至 ≤480 字并保持配对完整）；5) 通用死循环与 GUI 无进展熔断（连续同参失败 3 次纠偏/6 次干净熔断，GUI 连续无变化 4 次纠偏/8 次熔断）；6) 多子代理新增 creative / video 最小权限域、6 项创意/视频只读重试白名单及 timeline.json 工程级并发互斥锁。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.37.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.37/Insi-Code-Setup-0.6.37.exe)（213.95 MB）
- **SHA-256**：`84582d408a7a50640649b9bd6939ed667e3cd645fa0a1e440f3034964f13c798`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
