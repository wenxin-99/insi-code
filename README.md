# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.43`

> Insi Code v0.6.43 优化流式回答丝滑跟随与滚动交互体验：1) 新增帧率无关指数阻尼 rAF 追帧引擎（streamScrollFollow.ts），60Hz/120Hz 屏幕跟随顺滑一致，自动遵守 prefers-reduced-motion；2) 通过 ResizeObserver 实时监听内容流高度变化，修复 useSmoothStreamReveal 逐行渐显、代码高亮、公式及步骤卡片展开期间漏跟问题；3) 精准区分 wheel / touchmove / mousedown / 键盘手势与程序滚动，上滑立刻脱离零拉扯、下滑回底自动重连，彻底杜绝代码块或长输出单帧增高误杀跟底；4) 流式结束后保留 650ms 空闲 / 2400ms 上限的单向下行缓冲窗口，顺滑跟完尾行且绝不因 CodexTurnProcessBlock 自动收口而把视口往上拉；5) 右停靠悬浮按钮在流式中显示「回到最新」并通过阻尼追帧动态回底，不再与原生滚动动画打架。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.43.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.43/Insi-Code-Setup-0.6.43.exe)（214.00 MB）
- **SHA-256**：`df0ae7e2c1c9c258d3ec21f3fa5cf7486d27e29d5847fae12141faad2da9d288`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
