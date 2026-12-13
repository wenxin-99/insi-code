# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.1`

> 版本 0.6.1（热修）：修复打开右侧「编排」工作台时因 OrchestrationHubPane 中 useEffect 位于条件早返回之后触发的 React Error #310（防黑屏报错拦截）问题，新增全量源码 React Rules of Hooks AST 静态审计测试与真实 Electron 界面交互冒烟校验；完整包含 v0.6.0 多智能体团队隔离协作、自主分段恢复、桌面↔Web 云端接管收回、隔离浏览器截图自愈验收与 v0.5.41 应用内浏览器全部能力。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.1.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.1/Insi-Code-Setup-0.6.1.exe)（218.60 MB）
- **SHA-256**：`25ea1403cb9792b836ff0093701a451e1961f18dd3bd149a5ecb3f64346fac56`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
