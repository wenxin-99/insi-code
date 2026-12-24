# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.45`

> Insi Code v0.6.45 重点优化四季与节日氛围引擎在低配硬件与高刷高分屏下的丝滑性能：1) 新增 high / balanced / eco 三档硬件自适应与运行时滞后升降档（依据 CPU 核心数、内存、Save-Data 与视口面积自动匹配上限 DPR 1.5/1.25/1.0、帧率上限 60/48/30fps 与粒子密度 1.0/0.78/0.55，连续 >=1500ms 慢帧平滑降档，连续 >=8000ms 快帧恢复且不超过硬件初始上限）；2) 移除每帧 ctx.shadowBlur，改用偏移柔和阴影与离屏积雪缓存（groundCache / inputCache，按档位 85/100/140ms 节流重绘并在主题切换时立即刷新）；3) 预渲染 glint / goldStar / firefly 离屏精灵消除每帧渐变分配，非旋转雪花跳过 save/restore，采用 resetParticle 原地复用减少 GC，光标排斥改用 distSq 避免逐粒子开方；4) pointermove 零布局/DOM 查询且过滤 <1.5px 微抖，MutationObserver 改为 200ms 防抖，Canvas 启用 contain: strict 与 will-change: transform，窗口失焦自动降至 12fps（eco 档直接暂停）。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.45.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.45/Insi-Code-Setup-0.6.45.exe)（214.01 MB）
- **SHA-256**：`26d0c1cc4b4fde1b91d4a4494f3ac8eab289136cdd284d9af7a5354e70ce6f09`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
