# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.23`

> Insi Code 0.6.23 稳定性与桌面操控体验打磨补丁（基于 v0.6.22 36 题线上多模态实测归因修复）：1）流式调用瞬态限流自动退避重试：在全部 5 种自带模型 API 协议（Chat Completions / Anthropic Messages / Responses / Gemini generateContent / Interactions）以及平台默认网关通道的流式建连前，新增 HTTP 429/502/503/504/529 指数退避与 Retry-After 响应头解析重试（最多 3 次，单次上限 15s，支持 AbortSignal 立即取消，严格仅在首字输出前触发且不重试 400/401/402/403/404/422/500 及流中断错误），连接测试同步支持单次快速重试；2）Windows 原生窗口可见性加固与自绘画布 OCR SoM 自动兜底：修复 FocusWindow 在特定非前台/隐藏窗口上调用 SW_SHOW/SwitchToThisWindow+模拟 Alt 键可能触发窗口不可见（WS_VISIBLE 丢失）且早退漏恢复的问题（改用 EnsureWindowVisible + SetWindowPos TopMost 脉冲并回传 isVisible/isForeground 诊断），并将 Set-of-Mark 的 OCR 兜底阈值从总标注数 <3 改为非标题栏客户区控件数 <2，使零子控件自绘画布自动生成可点击 [OCR] 编号标注；3）新增可选 onToolSettled 未截断输出诊断回调（不增大发往渲染进程的 1200 字预览上限），同步强化人工接管提示词引导并修正基准测试套件的 429 分类与 D3-02/D4-06/D5-03/D6-06 校验精度。说明：macOS 原生 swiftc 编译与 TCC 真机实测仍待 macOS 主机补验；此 Windows x64 安装包未签名，为可选更新。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.23.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.23/Insi-Code-Setup-0.6.23.exe)（220.20 MB）
- **SHA-256**：`73eb6c96bd05e6fcfd6b61b318948ce3f4ab547483763c6d6cf60b190162a812`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
