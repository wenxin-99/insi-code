# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.32`

> Insi Code 0.6.32 升级按任务/交付域分轨验收、PrintWindow 离屏防遮挡与 UIPI 管理员隔离即时识别、单轮步数上限 120 及 4 项复杂 GUI 精细微操：1）按交付域分轨验收与 3D/设计产物真校验：纯 3D/设计/媒体/办公交付（及无工程清单伴生 creative_* 的驱动脚本）不再强塞 typecheck/test/build 未验证占位项，避免「待核实 / 从进度继续」假警报；混合与工程代码任务严格保留全部代码检查；artifactChecks 新增 .blend（BLENDER/gzip/zstd）、.glb、.gltf、.stl（二进制+ASCII）、.obj、.psd、.dxf、.svg 校验及 >24MiB 大文件流式头尾核验；turnDeliveryService 接通 creative_blender_exec/creative_ps_edit/creative_cad_exec 验收回执与明确输出文件捕获；2）通用安装向导与系统隔离升级：原生 InsiComputerAgent.exe 新增 PrintWindow(PW_RENDERFULLCONTENT) 离屏直捕绕过窗口遮挡（带非黑像素校验与 CopyFromScreen 回退）、OpenProcessToken/TokenElevation UIPI 管理员隔离探测与输入前立即返回 WINDOWS_UIPI_BLOCKED 止损，窗口列表标注 [管理员·受UIPI隔离]，提示词补充通用安装向导 GUI SOP（直接操界面，禁盲猜未公开静默参数）；默认 MAX_STEPS 由 60 提升至 120（联合修复保持 20），max_steps_reached 独立提示为「单轮执行步数达到上限，任务已暂停」；3）4 项通用复杂 GUI 精细微操（保持 23 工具不变）：computer_screenshot 新增 region_norm 局部无损放大精裁与 grid_overlay 0..1000 坐标网格；computer_mouse_click 新增 modifiers（ctrl/shift/alt）、hold_ms 长按与 hover_only 悬停；computer_mouse_drag 与 computer_mouse_scroll 新增 points 多点路径拖拽、modifiers（含 space 拖画布）与直返截屏/视觉差异校验；computer_inspect_ui 透出 [已勾选]/[未勾选]/[半选]/[已选中]/[已展开]/[已折叠] 与 range 值域；4）沿用内置与热更新 Codex 内核 v0.179.0（复用 v0.6.28 tar.gz 资源）；验证：36 套回归 275/275 全通（0 失败 / 0 跳过，含真实 WinForms 复杂状态/18x18 自绘小图标精裁/悬停+Alt 长按+Shift 多点曲线拖拽+Ctrl 滚轮+零粘滞键/PrintWindow/模拟安装向导 E2E），协议哈希未变、产物校验完整、0 真实密钥命中、0 测试残留进程。说明：Windows x64 安装包未签名，为可选更新；macOS 原生构建与真机 TCC 仍待 macOS 主机补验。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.32.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.32/Insi-Code-Setup-0.6.32.exe)（213.82 MB）
- **SHA-256**：`9742e0de308a3ac236871ba65c256d47fc6f1e2658454cd937bec3818e2ad3de`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
