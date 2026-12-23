# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.41`

> Insi Code v0.6.41 完成多轮独立复核闭环加固与体验优化：1) 聊天附件选择器默认显示所有文件（保留分类筛选）；2) 视频工程历史与交付全面加固（隔离同目录/复制/移走副本版本父链防串档、统一重复版本正文冲突检测、强制 irBodyDigestVersion=2 摘要校验、拦截歧义旧共享历史回退、快照提交前完整回读与未提交快照标记隔离及轮换配额保护、工程缺失或损坏时禁止旧成片误标可交付）；3) 默认只读执行器跨重启断点完整性闭环（派发前持久登记阻断无记录执行、保留尾项缺口、node_finalize 落盘核验与回读恢复、支持全量重读复核清除不确定标记并在部分重读/输入漂移/中途崩溃时保持锁定）；4) 并发窗口测试与回归套件稳定性加固。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.41.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.41/Insi-Code-Setup-0.6.41.exe)（214.00 MB）
- **SHA-256**：`c194306ca2b088a1f88d0f54d6da903a90ad45a081ea0b107a8bff75b4024a79`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
