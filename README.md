# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.29`

> Insi Code 0.6.29 新增 Insi Live 全双工实时语音协同与平台按秒计费中继对接，并升级极速启动与抗外放音效干扰能力：1）新增 Insi Live 悬浮协同条（Qwen-Audio-3.1-Live Client 模式），默认走平台零解码透明 WS 计费中继（/api/code-desktop/live-voice/ws，🐟币滚动预占与实时计费条，支持切换 BYOK，平台 SK 永不下发客户端），挂断自动同步余额；2）语音链路加固：无会话自动新建/绑定线程并支持中文「新建对话」意图、ASR 原话专有名词确定性纠偏、后台真实结果摘要口播、重复派发 5s 去重与运行中自动转向、以及 computer_launch_app 后 4.5s 自动屏蔽开屏欢迎音效（如「哈喽酷狗」）；3）原生桌面操控升级：InsiComputerAgent.exe 优先匹配桌面/公共桌面快捷方式与最短名、新增防整盘慢扫极速启动策略及完成免多余截屏规则、WDA_EXCLUDEFROMCAPTURE 只标不点屏幕指引 HUD 与物理鼠标急停；4）极速模式针对 DeepSeek-V4/V4.1 BYOK 直传零思考参数（effort: "none" / thinking: disabled）；5）沿用内置与热更新 Codex 内核 v0.179.0；验证：26 套回归 165/165 全通（0 失败/0 跳过），主进程标记 7/7、零密钥泄露，配套 Web 增量包 Web-V10.4-live-billing（16 文件零重叠、零数据库迁移）。说明：Windows x64 安装包未签名，为可选更新；macOS 原生构建与真机 TCC 仍待 macOS 主机补验。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.29.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.29/Insi-Code-Setup-0.6.29.exe)（213.70 MB）
- **SHA-256**：`0c702e8ace41c815bc37db88c48cb42ec392c930c66fd9b367cb30449532bc62`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
