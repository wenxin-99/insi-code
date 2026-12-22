# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.35`

> 1) 无状态 GUI 工具去重修复：在 autonomousRunManager.ts 新增 INTERACTIVE_UI_STATELESS_TOOLS（涵盖 computer_type_text / computer_press_keys / computer_mouse_click / browser_click 等 17 项工具），改按 toolCallId 记账，解决同参数重复输入被幂等台账 skip_already_succeeded 静默跳过问题，同时保留租约失效拦截与 write_file 等文件写入幂等去重。2) 多步工具正文排版分段修复：builtinRuntime.ts 新增 computeStepTextBoundarySeparator + emitAssistantTextDelta 并在 SYSTEM_PROMPT 增加精炼准则（禁止在正文演算像素换算公式）；assistantOutputSplit.ts 补全跨 agent_item 分段分隔并保留上游显式单换行。3) 原子输入与批量填参：InsiComputerAgent.exe（95,232 B，OCR=ON）与 computerControl.ts 升级 computer_type_text 支持 click_x/click_y + select_all + text + press_tab/press_enter 及 entries 批量填写（单次最多 20 项，逐项密码框原子拦截）；精裁网格截图返回 [坐标快捷提示]。4) 局部视觉差分检测：HandleCaptureFingerprint 新增 240x120 局部块 localFingerprint 与 32x32 细节网格 detailFingerprint，配合 computeLocalizedDetailDiff 消除小输入框编辑误报防卡死。5) 收敛提醒与 Camera Raw / PS 实操指引：保持 MAX_STEPS=120 不变并新增 MAX_STEPS-12 收敛提醒；补充 Photoshop 10~20 步收敛目标及 Camera Raw 单击选中（clicks: 1）、press_tab 提交切项（勿按 Enter 提前关窗）、右侧面板滚轮坐标与 activeChildDialog 标注指引。6) 沿用内置与热更新 Codex 内核 v0.179.0（复用 v0.6.28 tar.gz）。7) 验证：41 套回归 298/298 全通（0 失败 / 0 跳过，含 v0635 真实深色多参数表单 E2E、v0634 三级深色自绘菜单 E2E、v0633 曲线弹窗 E2E 及 autonomousOrchestrationE2e），协议哈希未变、0 真实密钥命中、0 残留进程。Windows x64 安装包未签名、可选更新；macOS 真机 TCC/swiftc 待补验。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.35.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.35/Insi-Code-Setup-0.6.35.exe)（213.84 MB）
- **SHA-256**：`f747b4b28f5a3ff9d4b456aaaa07789b2bff6e11eb02ae7fef8e0e8177316592`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
