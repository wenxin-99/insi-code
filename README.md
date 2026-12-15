# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.11`

> 版本 0.6.11（全厂商模型拉取治理、能力自动识别与连通性加固）：远端 /models 拉取自动过滤 ASR/STT/TTS/声音复刻/音色设计/Embedding/Rerank/生图/生视频/纯OCR/审核等非对话模型（覆盖小米 MiMo、硅基流动、MiniMax、智谱、OpenAI、xAI、Google Gemini、阿里云百炼等），并支持就地补全已有模型规格与一键清理残留非对话模型；新增双层元数据提取与 2025-2026 主流模型规格知识表，自动识别并展示上下文长度（如 1M）、最大输出长度（如 输出 128K）、视觉与思考标签并透传至 5 协议执行链；更新 Xiaomi MiMo Token Plan、腾讯 TokenHub（广州/新加坡）、Kimi Code（国内/国际）、火山方舟、阶跃星辰、OpenRouter 等 35 家预设地址与协议联动，切换 API 格式自动同步推荐 Base URL（不覆盖私有反代）并对不匹配地址提供一键纠偏；Anthropic Messages 协议支持 401/403 自动 Bearer 回退与多候选同域 /models 探测，HTML 404 错误页清洗为可读指引，模型行新增一键删除图标与最大输出编辑。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.11.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.11/Insi-Code-Setup-0.6.11.exe)（218.78 MB）
- **SHA-256**：`8b9376de4d0bb5c6b6404fb32fe6823f364bff8e0bda2c5caab772ec5370aee4`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
