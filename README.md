# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.13`

> Insi Code 0.6.13 改进了长任务恢复和多智能体协作。续做前会核对会话、工作区与检查点，减少重复执行和跨任务记录混用。团队任务支持隔离写入与独立复验，遇到编译或测试失败时，可结合调用关系定位问题并在限定范围内尝试修复。优化了自带模型的能力检查、任务进度和历史记录展示。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.13.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.13/Insi-Code-Setup-0.6.13.exe)（219.97 MB）
- **SHA-256**：`09646ef65ea20571d694a671fc000ac47dd01a4cc3d6bb87cd052ac04c2bd6fb`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
