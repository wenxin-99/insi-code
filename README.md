# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.44`

> Insi Code v0.6.44 新增四季与主要节日定时氛围引擎及趣味交互：1) 纯本地公/农历与节气自动调度（2000–2099），节日到来自动开启对应氛围（除夕烟花、春节、元宵、情人节、清明/谷雨、端午、七夕、中秋、圣诞、跨年/元旦），无节日按当前季节自动替换并按时区修正南北半球；2) 写实冬雪/圣诞 5 种离屏预渲染雪花精灵、4 层景深与多谐波阵风，深色模式冰霜白提亮，对话态两侧丰盈飘雪、正文列柔和降噪；3) 支持雪花在输入框上沿与底角渐进堆积，中慢速左右滑动推雪滚雪球并升级为迷你雪人（圣诞雪人带红白圣诞帽），快扫扬雪震散，聚焦打字暖气融雪，双击上沿抖落；4) 其他四季与节日均配备轻量非侵入式微互动（樱花簇、落叶堆、萤火聚拢、福饰/烟花、天灯、露珠涟漪、竹叶粽子船、星轨流星、桂花玉兔、香槟气泡）；5) Canvas 严格隔离在聊天主区域内（pointer-events: none、React.lazy 按需分包），支持 prefers-reduced-motion、后台暂停与低帧率自动降密，可在「设置 → 外观 → 季节与节日氛围」切换自动/仅主要节日/关闭。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.44.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.44/Insi-Code-Setup-0.6.44.exe)（214.01 MB）
- **SHA-256**：`e59c7052425227ffa05be260b8bb0cb0b8b464ece7622dbbd76ef3a3febac798`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
