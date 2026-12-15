# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.12`

> 版本 0.6.12（BYOK 分能力门禁与真实思考档位自适应）：使用自带模型 API（BYOK）且未登录 Insi 账号或鱼币余额不足时，在界面、3 个语音 IPC 入口、内置运行时与媒体 MCP 全链路禁用语音合成/识别、图片、视频、3D、音乐、世界、向量与重排模型能力；已登录且有余额时按图片/视频/ASR/TTS 各自能力与单价（imageCost/videoCost/asrCost/ttsCost）挑选匹配且可负担的 Insi 套餐（首项过贵自动顺延下一项，无匹配或不足仅禁用对应项并提示原因），杜绝向 Insi 发送空 ID 或 BYOK 标识；远端模型拉取新增 3D/世界/音乐模型过滤；思考档位选择器、设置页与 5 种 API 协议（Chat Completions / Anthropic Messages / Responses / Google generateContent / Google Interactions）全面按真实模型参数开放对应档位（缺 mediaCaps 的 Insi 套餐保守仅开放极速/均衡，显式多档模型如 [low,medium] 优先按真实档位下发 low，单档与非思考模型零参数并支持 400/422 优雅降级）；模型行内编辑支持无损保留非标准思考档位（如 [low,high]/[low,medium]/[max]）与精确上下文/最大输出 token 上限。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.12.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.12/Insi-Code-Setup-0.6.12.exe)（218.80 MB）
- **SHA-256**：`761cbc7b3ccbd64cd023ee885a623d16770c4ce3adb18d612343b133aeccc36c`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
