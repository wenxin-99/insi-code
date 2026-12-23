# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.40`

> Insi Code v0.6.40 完成两轮独立复核核心加固：1) 多智能体输入扫描覆盖完整性与跨节点实时复核（超 5,000 文件/64 MiB 预算/读取异常/扫描中途变更拒绝复用旧断点，取消跨节点陈旧扫描缓存）；2) 默认执行器持久化确认门禁与连续游标、完整参数稳定单元标识（read_file 区分行区间、接入 list_files、查询哈希不落盘敏感原文）及工具级/行级续跑文案分离；3) 恢复卡与调度器统一上游规范输入规格判定，新增 no_checkpoint 态，严格区分条目数与批次数并接入真实父组件核验流；4) Windows 中文路径默认 GBK 环境 FFmpeg 发现加固、临时成片时长容差/音轨/完整解码校验保护旧片、后台渲染保持 running 及导出溯源台账防止旧片重检误获新工程修订号与多项目并行隔离；5) 恢复 p2s* 权限与结算测试依赖并消除 v0635 测试进程自然退出挂起。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.40.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.40/Insi-Code-Setup-0.6.40.exe)（213.98 MB）
- **SHA-256**：`47b01cd4edc1ede50b930a3670cb8163c56aa08f3360bbc1a52fc572cbb28b6b`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
