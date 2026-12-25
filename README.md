# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.47`

> Insi Code v0.6.47 新增主流 10 语言国际化适配（跟随系统 + 简体中文 / 繁體中文 / English / 日本語 / 한국어 / Español / Français / Deutsch / Português / Tiếng Việt）：1) 登录弹窗、侧边栏底部栏与设置外观页提供一键热切换（免重启），支持云端偏好同步与首屏防闪同步；2) 9 个非简体中文词典采用按需分块懒加载（简体中文零额外开销），严格屏蔽 Markdown 正文、用户消息、代码、Diff、终端与录音实时转写区防误译；3) Electron 原生编辑/右键菜单、系统文件与提示弹窗、桌面完成通知、欢迎语、日期时间格式、语音/录音模式识别语言、录音只读分析提示词及 AI 默认回复语言均全面联动当前界面语言。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.47.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.47/Insi-Code-Setup-0.6.47.exe)（214.09 MB）
- **SHA-256**：`72e134d2a87afb8861f799ee7a7f6927993e5b60ade4dbbc7f83765249ebbf43`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
