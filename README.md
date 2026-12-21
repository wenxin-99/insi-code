# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.20`

> Insi Code 0.6.20 完成电脑控制第一阶段核心升级（迈向第一梯队体验）：1）新增常驻原生 Windows 助手 InsiComputerAgent.exe（~60KB，MTA COM CUIAutomation8 + 超时保护），窗口枚举热延迟从 ~600ms 降至 ~1.6ms 并支持深层无障碍控件树；2）截屏默认支持 Set-of-Mark（SoM）可交互元素编号框与 frame_id，新增 computer_click_mark 按编号零偏移点击，鼠标点击/拖拽/滚动支持 coord_space=physical/normalized/preview 自动 DPI 映射；3）新增 computer_find_text（Windows 原生 Windows.Media.Ocr，零外部依赖，支持中文 zh-Hans-CN 与英文 en-US）；4）新增操作前后视觉指纹校验（Visual Diff）、置顶不抢焦点透明状态胶囊（HUD，win.setContentProtection 截屏隐身无黑块）与全局紧急停止热键（Ctrl+Alt+Esc 或鼠标左上角 0.4s 保险）；5）新增 password 焦点/控件盲输拦截与 computer_request_human_input 人工接管（即使完全权限模式也强制等待用户确认），双通道（Builtin + Codex insi_computer MCP）全量贯通。此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.20.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.20/Insi-Code-Setup-0.6.20.exe)（220.16 MB）
- **SHA-256**：`c00a1dda869871e649fd11e99c0da27727635cfcb1ff5f9ece8c8e870055df33`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
