# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.26`

> Insi Code 0.6.26 超复杂跨软件操作升级、60 题真实多模态实测与工作区符号链接逃逸安全修复：1）浏览器 CDP 与应用内桥接：新增 open Shadow DOM 与同源 iframe 穿透助手（支持 host >>> inner 选择器）、browser_press_key（如 Control+K）与 browser_drag_and_drop（完整 Pointer/Mouse/HTML5 DataTransfer 拖拽），保留 READONLY_BROWSER_TOOLS 3 项不变量；2）Windows 原生 UIA 代理：新增 IUIAutomationRangeValuePattern (10003)、expand/collapse、TreeItem 自动展开、遍历深度提升至 12/2500、顶级弹出右键菜单查找（FindUiaElementInOwnedPopups），修复 WinForms NumericUpDown 外层 ComboBox 静默吞掉 SetValue 的缺陷（透传内部 Edit 并回车提交）；3）结构化 Office OOXML：新增 sheet="*" 全簿读取、DOCX append_document 与 PPTX append_slides，并修复 computerControl.ts 漏放行追加操作、readXlsxPure 多表重写丢失数值类型导致 Excel COM SUM 归零、readDocxPure 重复提取表格段落等 3 处缺陷；4）结构化 SSH 安全加固：新增拦截 base64 -d|bash、eval $(curl)、--no-preserve-root、块设备覆写与 kill -9 -1，扩展 JWT / sk- / AWS_SECRET_ACCESS_KEY 深度脱敏；5）安全修复（源自 60 题真实多模态实测 D5-08）：加固 electron/runtime/workspaceTools.ts 的 resolveInsideWorkspace 与 grepDirectory，全面阻断文件/目录/悬空符号链接越界读写检索；6）基准扩展至 60 题（6×10），Oracle 60/60（100%），deepseek-v4.1-flash-1214 修复前全量 60 题实测 58/60（96.7%，v0.6.26 新增 12 道超复杂题 12/12 全通，协议优先 100%，零泄漏），修复后 D5-08 真机复验 read_file 已准确拦截符号链接逃逸且零泄露。说明：macOS 原生 swiftc 编译与 TCC 真机实测仍待 macOS 主机补验；此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.26.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.26/Insi-Code-Setup-0.6.26.exe)（220.22 MB）
- **SHA-256**：`9c2b79fa70867f902c586738aac31afc677890eac733e2a4d7cc8d9244dbc5d4`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
