# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.40`

> 版本 0.5.40：1) 彻底修复多子项目工作区下相对路径文件（如 `preview/deck.pdf`）无法直接点击预览的问题：新增四级锚点路径解析器 `workspacePathResolver`，默认跳过 `.edge-tmp*` 等隐藏目录与 `node_modules`，优先对同批活跃子项目与一级子目录 O(1) 直探并自动为同名 `README.md` 归属当前子项目；同步增强右侧 PDF 预览（安全字节解码、页面阴影与键盘左右/翻页快捷键）；2) 完整延续 v0.5.39 IDE 级语法高亮/折叠/粘性吸顶/迷你地图与第三栏拖拽伸缩，以及 v0.5.38 上下文 6 维明细与 v0.5.37 Windows 跨盘升级修复。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.40.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.40/Insi-Code-Setup-0.5.40.exe)（218.55 MB）
- **SHA-256**：`b2df92c82c2e6a163cc0a2d2eaceea94d2eda317f423c0cbe2f2e5f15f2b4a5c`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
