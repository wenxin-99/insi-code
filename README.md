# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.36`

> Insi Code v0.6.36 新增通用长程视频剪辑编排引擎（insi_video 4 工具）：支持 FFmpeg 自动探测/雪碧图/切点/静音/节拍分析、多后端语音转写（Insi 云端分片 ASR / OpenAI 兼容自动分片 / 本地 Whisper / SRT 导入）与中英文口癖及 NG 重录自动剔除文稿粗剪、字幕精确重映射、运镜关键帧、多层画中画/B-roll 与章节卡/字幕条渲染、自动黑场/冻结/音量/工程交叉质检，以及一键导出 FCPXML v1.10 / CMX 3600 EDL / SRT·ASS·VTT / 剪映草稿（含画中画缩放位置）/ DaVinci Resolve Python / Premiere Pro ES3 ExtendScript。同步补齐主轨快定位与静图支持、前端活动卡中文标签、交付抽屉多文件提取及保留 MCP 名称护栏。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.36.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.36/Insi-Code-Setup-0.6.36.exe)（213.94 MB）
- **SHA-256**：`4ba271e6894a6aa6d0bbdce16240ae0fb5773859e3afd0c4acee5bc86d77f26e`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
