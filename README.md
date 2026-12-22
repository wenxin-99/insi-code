# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.31`

> Insi Code 0.6.31 重构 Insi Live 右侧第三栏语音面板并升级 Blender 免配置可见实时视口直控：1）全新 Insi Live 右侧第三栏语音面板：与 Diff / 产物同级可拖拽调宽（默认 380px，独立记忆宽度）、遵循浅色/深色双主题，彻底移除中栏顶部深色横条；收起面板不中断通话并自动变为顶栏「Live 通话中 · MM:SS」胶囊；全面清理协议模式名与生硬缩写（改为「正在听你说」「回复中」「已静音」「看一眼屏幕」「发送」等自然中文）；新增音频响应动态声波、多轮流式去重对话气泡、仅运行中显示的任务进度卡、挂断结算卡及内嵌高风险人工确认卡；2）Blender 免配置可见实时视口直控升级：creative_blender_exec(mode="auto" / "live_bridge") 检测到本机 Blender 后会自动选择空闲回环端口并打开可见 Blender GUI 窗口接通认证实时桥（免手动装插件），支持 3~5 步可见分阶段建模、reset_scene（不掉桥）、viewport_shading（默认 MATERIAL）、focus_object + viewport_angle 局部拉近聚焦修复、interaction_mode 切换、每步 Ctrl+Z 撤销点、redraw_timer 即时刷新、render.opengl 高速实时视口截图、同一活体窗口直接保存/导出 .blend/.glb/.stl/.obj；新增工作区沙箱 script_path（避免 exec(open(...)) 误拦截）、修复中文版 Blender BSDF_PRINCIPLED 节点按 type 查找兼容，并升级提示词禁止多余 where blender / 后台反复盲跑 / 冗余 creative_ps_inspect / RenderEngine.__subclasses__()；3）沿用内置与热更新 Codex 内核 v0.179.0（复用 v0.6.28 tar.gz 资源）；验证：33 套串行回归 199/199 全通（0 失败/0 跳过），协议哈希未变、产物标记 10/10、密钥扫描 0 命中，真实微软商店版 Blender 5.3.1 可见实时视口双阶段实测通过（首步自动弹窗建模 6.47s，第二步同窗口聚焦改材质 0.625s）。说明：Windows x64 安装包未签名，为可选更新；macOS 原生构建与真机 TCC 仍待 macOS 主机补验。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.31.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.31/Insi-Code-Setup-0.6.31.exe)（213.81 MB）
- **SHA-256**：`a48a8784ad6bb13e9b8075161d9d2f0d99a3b65b46d763917707b52d1ac8b920`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
