# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.46`

> Insi Code v0.6.46 新增桌面端「录音模式」（记录整段对话，停止后自动总结分析）并加固长录音稳定性：1) 输入框空态发送槽位新增录音模式按钮，严格使用当前套餐已配置的 ASR 槽位与聊天模型，支持实时流式识别并在非流式模型或中途断连时无缝切换 60 秒分段 HTTP WAV 转写（最长 2 小时），彻底修复实时 WS 中途关闭静默丢流问题；2) 默认「双方对话」全向拾音（支持一键切回「近场本人」抗背景音），支持暂停/继续、实时滚动文稿折叠展开、>=10 秒取消二次确认、切账号与窗口关闭保护，并与短语音输入及 Live 通话互斥；3) 支持「填入输入框」与「停止并分析」双出口，分析回合采用分离展示气泡与只读安全执行（forceReadonly），绝不误改本地文件或执行副作用命令。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.46.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.46/Insi-Code-Setup-0.6.46.exe)（214.02 MB）
- **SHA-256**：`cf1ef60c2cf5369c576eb3608d0360f01fc26b0b00625a5f3a811f04c490a1e6`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
