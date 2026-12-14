# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.4`

> 版本 0.6.4（结构化验收契约、受控多框架测试与大规模产物分页验真里程碑）：合入 v0.6.3 独立复核全部 3 项候选修复（短语/否定/文件-条件精确绑定、禁止测试退化为语法检查、产物清单完整哈希与下载后二次授权复核）；新增双端共享结构化验收契约（file_exists/contains/not_contains/regex/sha256/syntax_check/run_node_test/run_npm_test/run_vitest/run_pytest/artifact_present）并输出逐条可追溯证据；完善受控白名单 npm test、本地 Vitest 与 pytest 沙箱执行器（严禁任意 Shell 注入，缺运行环境诚实报未执行）；新增超 512 件大规模产物清单原子持久化与桌面端自动分页取回全量 SHA-256 校验；内置 codex.exe 启动统一关闭 check_for_update_on_startup，彻底消除离线测试与运行期未授权 github.com 外联。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.4.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.4/Insi-Code-Setup-0.6.4.exe)（218.61 MB）
- **SHA-256**：`91aca6248a01a3d617116e785dfa92b58bbe13b7b4ac3fd2770444099a3edbf8`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
