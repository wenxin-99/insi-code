# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.10`

> 版本 0.6.10（对话轮次定位条 + 多厂商 BYOK 模型直连与 5 协议引擎）：新增消息区左侧鱼眼伸缩「轮次对话定位条」与悬停摘要浮卡（支持长对话轨道独立防挤扁滚动、单次可见锚点追踪、键盘焦点离开/Esc 关闭、复合 Emoji 无损截断及 pending/aborted 精准状态展示）；「设置 → 模型设置」新增 35+ 主流国内外厂商预设目录（智谱/Kimi/MiniMax/DeepSeek/阿里云百炼/Xiaomi MiMo/腾讯 TokenHub/火山方舟/阶跃星辰/OpenAI/Anthropic/xAI/Google Gemini/硅基流动/OpenRouter/OpenCode Go & Zen 及自定义供应商），API Key 经系统 safeStorage 本地加密存储且不参与云同步；完整支持 Anthropic Messages、Chat Completions、Responses、Google Interactions、Google generateContent 5 种协议的流式正文/思考/工具调用、单模型测通、远端模型拉取、未登录直连执行、HTTP 200 内嵌与纯文本错误帧拦截、空闲超时先 reject 后取消及截断工具批次扣留。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.10.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.10/Insi-Code-Setup-0.6.10.exe)（218.76 MB）
- **SHA-256**：`809796cb15100044964c5d23013aeb061002842f1b4df2581b3b06111fdfd54a`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
