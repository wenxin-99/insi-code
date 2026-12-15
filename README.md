# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.9`

> 版本 0.6.9（语音采集初始化兜底与异步取消可靠性加固）：修复实时 PCM 采集初始化失败或零帧采样时误拦截已录制有效录音的问题，改为平滑走已录制的 HTTP WAV 兜底并保持二次近场门控（有效采样下的纯电视/环境背景音仍精准拦截）；修复 AudioContext.resume() 与 AudioWorklet.addModule() 异步等待期间被取消后迟到建节点与 null.connect 异常，并加固 ChatWorkspace 异步错误回调的序号/取消态/实例校验以防污染后续录音；完整保留 v0.6.8 边说边出字、近场防电视三档门限与麦克风切换功能。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.9.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.9/Insi-Code-Setup-0.6.9.exe)（218.74 MB）
- **SHA-256**：`e5f9b25bf8ddaef29c883b90fe0081195537dcff14685fb88b5edc9ff387a927`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
