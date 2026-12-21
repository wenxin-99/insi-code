# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.27`

> Insi Code 0.6.27 多子代理并发软件操作与 4 并发抗限流升级：1）统一并发锁与租约协调器（SoftwareConcurrencyCoordinator）：支持 office:file/office:com/browser:tab/desktop:gui_surface/desktop:clipboard 规范化资源键、字典序防死锁多锁获取、显式 ownerId 可重入租约与 AbortSignal 零泄漏；2）同软件并发安全：Office (.xlsx/.docx/.pptx/.csv) 按文件互斥 + 临时文件原子替换（writeFileAtomic）；Set-of-Mark 截屏帧按 sessionScopeId 彻底隔离；浏览器新增 browser_open_tab / browser_close_tab（保留 READONLY_BROWSER_TOOLS 3 项不变量）、PUT/Target.createTarget/GET 创建回退、域名白名单双向校验与按标签加锁，并修复 Edge 后台弹出 edge:// 页面导致的默认标签劫持；3）原生多子代理并发调度引擎 run_parallel_subagents：支持 parallel/phased + depends_on DAG（含环路检测）、最多 6 任务/4 并发、software_scope 最小权限收窄、禁递归 allowOrchestration=false、isolated_browser_tab 自动分配回收、exclusive_gui_lease 桌面独占租约、串行审批与 Token 汇总；4）4 并发抗限流优化：新增共享自适应 AIMD 限流协调器（LlmRateLimitPacer，回环端点零开销直通、遇 429/503/529 共享冷却与乘性降并发、连续成功加性恢复）、波次错峰启动及只读零副作用 429 单次安全重放；5）量化验证：22 套串行回归 138/138 全通（0 失败/0 跳过/零泄漏），70 题 Oracle 70/70（100%），deepseek-v4.1-flash-1214 线上实测 D7_multi_subagent 10/10（100%，45 次真实上游限流全部自愈，零泄密/零残留）。说明：macOS 原生 swiftc 编译与 TCC 真机实测仍待 macOS 主机补验；此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.27.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.27/Insi-Code-Setup-0.6.27.exe)（220.24 MB）
- **SHA-256**：`1e9bca483d148281149db117839a9bd5ac74cadf82999f1efcaba6db00c7de0f`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
