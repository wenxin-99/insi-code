# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.49`

> Insi Code v0.6.49 优化界面精简度与自定义模型厂商在线状态可视性：1) 将界面语言切换从侧边栏底部移入「设置 → 常规」顶部并支持设置搜索直达，释放底部账号栏空间（登录页与设置中心均保持 10 语与跟随系统切换）；2) 为自定义模型厂商（直连）新增零 token 双阶段连通性轮询（优先 GET /models，不支持时自动回退 POST {} 端点探活，支持 Anthropic Bearer 与同域路径兜底）；3) 供应商卡片与模型切换下拉列表实时展示状态标识——成功连接后保持绿色常亮与毫秒延迟（后台 30s/60s 自动重检不闪烁），异常时精准区分限流、鉴权失败、超时、地址异常与连接异常，点击状态徽章或顶部刷新可立即复检，并同步适配 10 种界面语言。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.49.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.49/Insi-Code-Setup-0.6.49.exe)（214.10 MB）
- **SHA-256**：`d167b04eac305fc832229a420e6a75cc44e6b3219462f146d133a84d5b3b0c35`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
