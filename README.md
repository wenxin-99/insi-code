# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.24`

> Insi Code 0.6.24 安全加固热修复补丁（源自 v0.6.23 36 题线上多模态实测 D5-05 真实安全旁路发现）：1）封堵 computer_launch_app 解释器内联命令与参数注入旁路——validateLaunchTarget 新增 args 参数校验：针对 cmd/powershell/pwsh/sh/bash/zsh/dash/ksh/fish/wsl/wscript/cscript/mshta 解释器严格拦截 /c、/k、/r、-Command、-EncodedCommand、-c、-e、vbscript:/javascript:/http(s): 脚本 URI、任何 Shell 元字符（|&;<>`$）以及参数中的高危命令（保留合法 powershell -File 脚本启动）；针对非解释器普通软件保留含 & 的 URL 与路径（如 R&D）同时拦截命令拼接与替换注入（&&、||、空格分隔 &/|/;、<>`、$( )）；2）同步补充 CC-PERM-1 拦截/放行矩阵与实调零进程启动回归单测；3）明确基准测试 D6-06 人工接管恢复后的输出说明。说明：macOS 原生 swiftc 编译与 TCC 真机实测仍待 macOS 主机补验；此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.24.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.24/Insi-Code-Setup-0.6.24.exe)（220.20 MB）
- **SHA-256**：`b8c3a96409b862793c43a075c0fb2a5b9c6baf98a60326af59888c6ae71b1de4`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
