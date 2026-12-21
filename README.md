# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.17`

> Insi Code 0.6.17 修复了独立复核发现的两项高优先级缺口：1）标准调度器（TeamRunManager / MultiAgentCoordinator）自动读取、校验并向执行器下发批次断点与连续性摘要，内置默认只读执行器自动落盘完成回执，并补齐篡改/参数不匹配/非 replaySafe 拒收提示；2）跨模块冲突预检补齐 tsconfig paths 与默认别名（@/、~/、#/）解析、barrel re-export 追踪、函数签名破坏性变更检测及整合工作树增量 TypeScript 诊断拦截（合入前失败自动回滚并保留各执行器工作树），跨模块接口重构默认要求类型检查证据。此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.17.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.17/Insi-Code-Setup-0.6.17.exe)（220.09 MB）
- **SHA-256**：`3a075d52d24c7578fd4d87d1aa2ec279abfe4fb70b5fcc170737b7dd3b7abb76`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
