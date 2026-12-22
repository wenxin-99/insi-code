# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.30`

> Insi Code 0.6.30 新增阶段一（Live 视觉游戏教练 / 实时查攻略陪聊 / 单机回合制闭环）与阶段二（insi_creative 专业创意/PS/3D/CAD 协议直控引擎），并完成微软商店版 Blender 5.3.1 真实 3D 建模实测修复：1）阶段一 Live 视觉游戏教练：新增只看不点教练模式（多屏归一化指向标、低频可选看屏巡检与感知指纹防重帧、实时联网查攻略陪聊、Ctrl+Shift+G 全局快捷键）、受保护竞技/反作弊游戏硬护栏（自动拦截输入并降级为只读教练）及单机回合制视觉闭环自动操作（卡死连招护栏与敏感存档/付费弹窗暂停）；2）阶段二 insi_creative 协议直控引擎：新增 8 工具（4 只读 + 4 写）与 14 套主流软件画像，覆盖 Adobe Photoshop（COM+JSX suspendHistory 单步撤销与离线 Python PIL/PSD 管线）、Blender（live_bridge 实时桥 / headless / python_mesh 与 5.x STL/GLB/OBJ 导出及四视角渲染）、AutoCAD（COM UndoMark 与离线 DXF R12+蓝图渲染），全链路工作区 realpath 沙箱与静态安全校验，双运行时 Builtin + Codex MCP 统一接入；3）真实 Blender 5.3.1 实测回修：原生识别微软商店 WindowsApps\blender-launcher.exe 执行别名（lstatSync）、分离式启动原子哨兵 JSON 轮询、跨版本 bpy.ops.wm.stl_export 优先导出、四视角自动取景忽略 Studio_Floor* 地板、支持 open_in_blender 实时打开，以及收紧安全正则避免误杀 3D 术语 socket；4）沿用内置与热更新 Codex 内核 v0.179.0（复用 v0.6.28 tar.gz 资源）；验证：31 套串行回归 192/192 全通（0 失败/0 跳过），零残留进程、协议哈希未变、main.cjs 标记 9/9、密钥扫描 0 命中。说明：Windows x64 安装包未签名，为可选更新；macOS 原生构建与真机 TCC 仍待 macOS 主机补验。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.30.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.30/Insi-Code-Setup-0.6.30.exe)（213.80 MB）
- **SHA-256**：`2b5efc5614e14ad77c1b71570182ef41a2e7c00ac3cf1dc63e5571043fc9b975`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
