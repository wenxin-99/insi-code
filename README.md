# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.5.36`

> 版本 0.5.36（涵盖 v0.5.33–v0.5.36 全路线落地）：1) 统一编排与可靠恢复：桌面端与 Web 端共享统一 Run/Node/Effect/Error 协议，持久化节点检查点、租约 Fencing 防过期执行器、失败节点单跑与成功节点复用、GitHub Release/本地文件/Git 外部副作用只读核对、防删测试/弱断言守卫与断电崩溃恢复；2) 多智能体协作引擎：自动拆解并行只读审查与 Git Worktree 隔离修改 DAG、文件行级冲突检测与统一 Token/成本预算熔断；3) 深度流式成品验收：彻底突破 24 MiB 限制，支持 300+ MiB EXE/PE 流式校验、MP4/MOV 流式 Atom 时长与音轨检测、PPTX 空白页/溢出/遮挡检测、XLSX 公式错误检测、DOCX 媒体完整性、HTML 浏览器探活与可追溯 Markdown 验收报告；4) 结构化 7 维任务记忆与自治长跑：支持跨模型无缝继承、授权范围内云端接管与异常/预算/重复错误自动熔断。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.5.36.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.5.36/Insi-Code-Setup-0.5.36.exe)（218.53 MB）
- **SHA-256**：`1d5b70a67400a19c66d18901fc9b3545c5e3158367a03ba5bd203ce4ddb13733`


### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
