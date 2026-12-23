# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.39`

> Insi Code v0.6.39 完成独立复核三阶段全量加固：1) 主窗口与 HUD 生命周期并发/关闭竞态及多轮连续无视觉变化熔断加固；2) 多智能体真实输入指纹校验、紧凑工具输出保留退出码与首个关键报错、FFmpeg 能力探测与临时文件原子校验替换保护旧成片及孤立中断检测；3) 语音实时计费保序与结算终态不可变（迟到 tick 不覆盖、断线待核实、重复结算幂等）；4) Codex 内核热更新强制校验包元数据与实测版本一致、超时/目录占用/指针失败自动回滚及四版本可核对面板；5) 陌生 Monorepo 工作区自动识别与共享契约单写入者依赖排序、权限回归测试工厂恢复及 Builtin/Codex/BYOK 三路径权限矩阵验证；6) 恢复卡、视频 6 态交付卡（仅验证成片开放打开成片）、语音预估/待结算/已结算/退款与更新面板可核对体验升级。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.39.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.39/Insi-Code-Setup-0.6.39.exe)（213.97 MB）
- **SHA-256**：`92ebcc0e7d49b413799aca37edb09415ad976fe905f2463439882a034a3c9f02`
- **Codex 执行内核**（热更新包）：[codex-engine-0.179.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.6.28/codex-engine-0.179.0-win32-x64.tar.gz)（`67400ac300b41a731d36ef65f74fce162e519a7575ec8584318dfc058f177996`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
