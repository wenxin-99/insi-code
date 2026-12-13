# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.39`

> 版本 0.5.39：1) 右侧第三栏代码预览全面升级为 VS Code / IDE 级阅读体验：内置 Light+ / Dark+ 语法高亮（含 `#RRGGBB` 颜色字面量内联色块）、垂直缩进参考线、代码块交互折叠（gutter 折叠箭头与折叠行计数）、Sticky Scroll 粘性作用域吸顶（深层滚动固定显示所属 function/class/def 声明并支持点击直达）、右侧高分屏语法着色迷你地图（支持点击与拖拽滑块定位）、`Ctrl+F` 实时查找跳转与自动换行切换，并改为全高无缝铺满布局；2) 右侧第三栏（任务产物预览 / 变更审查 Diff / 回合交付抽屉）全部支持左边界拖拽自由左右伸缩宽度、双击分隔条一键还原与宽度持久化记忆；3) 完整延续 v0.5.38 上下文 6 维组成明细、全任务文件点击预览与 v0.5.37 Windows 跨盘升级修复。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.39.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.39/Insi-Code-Setup-0.5.39.exe)（218.55 MB）
- **SHA-256**：`ea32a5a8c27f35056e81812c31970a88c302c1f5437f6a569e75de77e67dc240`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
