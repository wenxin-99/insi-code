# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.33`

> Insi Code 0.6.33 打通可见 Photoshop / 专业创意软件键鼠实操闭环并修复同进程模态对话框截屏聚焦：1）可见界面实操规范：修正 computerControl 规则 0.⑤ 并新增规则 9，更新 Photoshop 档案（recommendedChannels 调整为 visual_gui 优先）与 buildCreativeSoftwareHabitsPrompt；只要用户已打开 Adobe Photoshop（或发了界面截图）并要求修图/美白/调色/教学演示，强制切到前台用键鼠与快捷键分步直观操作（Ctrl+J 复制图层 → Ctrl+M 曲线拖拽 / Ctrl+U 色相饱和度 / Ctrl+B 色彩平衡 / 顶部菜单栏），严禁私自把图片复制到磁盘写离线 Python/PIL 脚本交差；2）Photoshop 实时截图回传：creative_ps_inspect 与 creative_ps_edit（active_photoshop）自动附带实时窗口截图（imageBase64）、hwnd 与图层/色彩模式元数据，并显式提醒直接在前台分步操作；3）原生 InsiComputerAgent.exe（77,824 B，OCR=ON）修复同进程模态对话框（如 Photoshop「曲线」「色相/饱和度」「色彩平衡」、安装程序「选择文件夹」）聚焦、截屏、OCR、视觉指纹与 UIA 写值：通过 GetLastActivePopup/GW_OWNER/IsWindowEnabled 保持子对话框焦点、合并主窗与弹窗区域并跳过 PrintWindow 改用 screen_bitblt 连同对话框一并截屏标注、透出 activeChildDialog；HandleSetElementValue 补齐 FindUiaElementInOwnedPopups 兜底；4）沿用内置与热更新 Codex 内核 v0.179.0（复用 v0.6.28 tar.gz 资源）；验证：37 套回归 278/278 全通（0 失败 / 0 跳过，含真实 WinForms 模拟 Photoshop 同进程「曲线」模态对话框 E2E 及运行中 Photoshop 2026 只读活体冒烟），协议哈希未变、0 真实密钥命中、0 测试残留进程。说明：Windows x64 安装包未签名，为可选更新；macOS 原生构建与真机 TCC 仍待 macOS 主机补验。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.33.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.33/Insi-Code-Setup-0.6.33.exe)（213.83 MB）
- **SHA-256**：`4e4389a14a61735e1c77852699519b0388517ee5dfaf5e38dea3e8c598f35580`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
