# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.8`

> 版本 0.6.8（输入框实时「边说边出字」与抗旁边电视/远场人声误识别升级）：新增桌面端 16kHz PCM 实时流式语音采集与 Socket.IO /socket.io 边说边出字打字机原位插入（非流式套餐自动平滑降级为 Gated HTTP WAV）；默认关闭 autoGainControl 并接入 110Hz 高通滤波、自适应近场人声门限与 180ms 前滚缓冲强力抑制旁边电视与远场人声，拦截纯杂音不上送不扣费，并在麦克风旁新增「近场人声（默认）/ 强效防电视 / 轻声高敏」档位与设备切换浮层；同步保留 450ms 流式合批节流与 429 退避加固。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.8.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.8/Insi-Code-Setup-0.6.8.exe)（218.74 MB）
- **SHA-256**：`b6e918767cbc5525890df5543bfbc60ba256b6d29f0d75df08338ee1c0ce387b`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
