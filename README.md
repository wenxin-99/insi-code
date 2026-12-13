# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.0`

> 版本 0.6.0：Insi Code 多智能体编排与可靠交付大版本正式发布：1) 多智能体团队协作（Git Worktree 隔离并行修改 + 整合区独立验收 + 验收锚定防篡改合并 + 并发切分支与未复核提交阻断）；2) 自主执行与断点恢复闭环（持久化台账与单写者 Fencing Token、生产工具分发层超限分段续写：write_file 16 KiB / apply_patch 128 KiB / 截断 JSON 拦截 / 磁盘 SHA-256 防漂移续写）；3) 桌面↔Web 双向接管与重连收回（共享库事务认领与防伪执行令牌、作用域隔离执行、桌面重启重连对账并同步云端成果回本地台账）；4) 隔离浏览器实拍截图与「验收→截图→修复→复验」自动闭环（独立分区 insi-verify-isolated 零污染个人登录态、防删测试护栏、审批门禁默认拒绝）；5) 多项目同名文件精准消歧与低扫描预览、固定 Tailwind 扫描范围、以及三文件同提交原子 GitHub 发布流水线；6) 完整保留 v0.5.41 应用内浏览器与可视化批注体验。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.0.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.0/Insi-Code-Setup-0.6.0.exe)（218.60 MB）
- **SHA-256**：`4399b26c529ae5b17edb80d3303ad67b579457cdb019b09488c973f2ab3183ae`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
