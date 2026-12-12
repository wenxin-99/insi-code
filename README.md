# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.31`

> 右侧「文件」「产物」支持本地查看 PPTX、PDF、DOCX、XLSX、HTML、Markdown 和音视频。修复二进制文件误报为空，支持按页查看和展开。工具参数超限后可在原线程从进度继续，自动分段需要配套网关。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.31.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.31/Insi-Code-Setup-0.5.31.exe)（297.99 MiB）
- **SHA-256**：`44e7b9808b930a42677e3eab02b288836dd9be0f7b2da72720cab112953fab47`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
