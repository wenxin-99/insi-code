# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.22`

> Insi Code 0.6.22 稳定性与防死锁热修复补丁：1）修复 BuiltinNodeRuntime 的 run_command 在 Windows 下触发超时或 AbortSignal 时仅杀死外层 Shell、未先清理孙进程树导致管道占用永久死锁的真实缺陷（改为先 taskkill /T /F 遍历杀灭孙进程树，结束后再兜底 child.kill()，并增加 1.5s 强关 stdout/stderr 管道兜底；新增 BENCH-UNIT-5 回归单测验证零死锁零孤儿）；2）强化电脑控制提示词护栏：明确禁止通过 run_command 手写 PowerShell Excel.Application COM 脚本（须直接调用 computer_office_write(use_com=true) 以防弹窗卡死与孤立 EXCEL.EXE），并强化 Set-of-Mark computer_click_mark 优先点击与 computer_request_human_input 必须实际调用工具触发接管（勿仅纯文本提示）的指引；3）完整源码包附带第三阶段 36 题跨软件量化基准套件（benchmarks/desktopComputerUse/，含 Windows 真实夹具 36/36 Oracle 可解性自检与线上多模态 --mode live 评测运行器，硬拦截本地推理端点）。说明：macOS 原生 swiftc 编译与 TCC 真机实测仍待 macOS 主机补验；此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.22.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.22/Insi-Code-Setup-0.6.22.exe)（220.20 MB）
- **SHA-256**：`86dcbb4a8f3d23ee29296560ed69bc053d7e182a0482fb78191af4a3ea45082c`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
