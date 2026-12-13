# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.2`

> 版本 0.6.2（稳定性与一致性里程碑）：合入全部复核候选修复（修复长文件分段写入截断与暂存损坏自恢复、修复停止后覆盖与小文件取消保护、修复跨项目/跨线程误选、修复云端接管重复/超长节点 ID 拦截与多轮授权错配撤销）；三端同步升级授权绑定取消协议并补齐按 takeoverId 绑定的旧客户端过渡兼容；补齐真实云端后台 CloudTakeoverWorker 自动消费闭环并完成真实 Oracle MySQL 8.0.29 InnoDB 多进程并发验证；完整包含 AI 自主编排 MCP、极简顶部栏与隔离预览自愈验收（EXE 解包 272/272 文件与源码构建完全一致）。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.2.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.2/Insi-Code-Setup-0.6.2.exe)（218.61 MB）
- **SHA-256**：`82aede113069800f82c8fc819fdc16dae1abf8b8ee8f9c6b11b9e9a64cc7a795`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
