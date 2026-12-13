# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.37`

> 版本 0.5.37：1) 彻底修复 Windows 跨盘升级卡死故障（旧版装在 D:/E: 盘且系统 %TEMP% 在 C: 盘时，原 NSIS un.atomicRMDir 跨卷 Rename 触发 error 2 并误报“Insi Code 无法关闭”的问题），新增 NSIS 同盘临时目录桥接与同盘原子卸载逻辑，兼容从 0.5.30–0.5.36 无痛原地覆盖升级；2) 完整包含 v0.5.33–v0.5.36 全路线编排能力：统一 Run/Node/Effect/Error 协议与跨进程租约台账、Git Worktree 隔离多智能体协作与冲突检测、突破 24 MiB 限制的流式成品验收（EXE/MP4/PPTX/XLSX/DOCX/HTML）与 7 维任务记忆自治运行。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.37.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.37/Insi-Code-Setup-0.5.37.exe)（218.53 MB）
- **SHA-256**：`6177f30d366c58c4316af17bedac2e51c813278d50f7329f6f7179d82c80c1af`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
