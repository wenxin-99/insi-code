# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.34`

> 1) 完全权限非敏感接管拦截与 UI 按钮修正：isGenuineSensitiveHandoffReason 拦截 photoshop_dialog_unresponsive / ui_stuck / click_failed / menu_closed 等非敏感接管，保留密码、验证码、2FA、登录、支付、UAC/UIPI；computer:handoff 按钮改为「取消」/「已完成，继续」，系统提权/受保护窗口独立标题。2) 物理点击/拖拽越界预警：CheckPointAgainstTargetWindow 取主窗/同进程模态弹窗/打开菜单并集边界，返回 [坐标越界警告] 并引导改用 coord_space="normalized" + frame_id；creative_ps_inspect 与规则 9 引导传 { hwnd } 或 { process_name: "Photoshop" }。3) 多级与 3 级深色自绘级联菜单专项加固（InsiComputerAgent.exe 93,184 B，OCR=ON）：ExtraMenuLoopDetector 全类名及无标题置顶弹出窗保活、2px 水平微移悬停触发、逐层最顶层优先 SoM 标注（menuLevel=0）、父窗 UIA 深度 10/260 兼容 WinForms ToolStripDropDownMenu、2x 反色对比度增强 OCR + 未识别行紧缩 4x 横向平铺批量救援找回 2 字中文短菜单项、整帧 normCenter 修正。4) SSE 纯心跳空转超时与断连自动重试：callChatCompletionStream 仅在收到有效内容/工具/usage/[DONE] 时重置空闲计时器（避免 : keepalive 挂死 5 分钟）；未产出内容前对瞬时 fetch failed 或超时自动退避重试。5) 沿用内置与热更新 Codex 内核 v0.179.0（复用 v0.6.28 tar.gz）。6) 验证：39 套回归 291/291 全通（0 失败 / 0 跳过，含 3 级深色自绘菜单 E2E、原生 WinForms 级联菜单 E2E、越界预警 E2E、非敏感接管门禁、纯心跳空转与 fetch failed 重试、模拟 Photoshop 曲线弹窗 E2E 及运行中 Photoshop 只读冒烟），协议哈希未变、0 真实密钥命中、0 测试残留进程。Windows x64 安装包未签名、可选更新；macOS 真机 TCC/swiftc 待补验。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.34.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.34/Insi-Code-Setup-0.6.34.exe)（213.84 MB）
- **SHA-256**：`236a0c2ecce22dab694df45c8867fcf4bf17316d0ae9afff9a114ba244535736`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
