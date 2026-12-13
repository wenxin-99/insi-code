# Insi Code Releases

Insi Code 桌面端官方发布与自动更新仓库。

## 最新版本：`v0.6.3`

> 版本 0.6.3（真实受控云端执行与验收闭环里程碑）：全面消除云端默认假完成回执，接入授权工作区快照与真实受控只读核验/隔离沙箱测试执行器，文件缺失、内容不符、测试失败或产物缺失绝不误报完成；新增按需产物下载端点并要求桌面收回结果时逐份校验真实字节与 SHA-256；修复历史记录阻塞队列轮询（存储层状态过滤+稳定键集分页遍历 2,000+ 历史行并支持满额空位自动续排）；消除中文与长前缀节点产物路径碰撞，移除 32 件产物静默截断（上限升至 512 并显式回传总数与清单元数据）；新增事务化授权超时与崩溃 running 节点自动收尾（标记 uncertain 且推进栅栏令牌，拦截过期执行器 409 迟到回写）；修复服务端启动期数据库瞬时不可用导致后台 Worker 永不拉起问题（受控指数退避单实例自愈）。

### Windows x64 安装包

- **直接下载**：[Insi-Code-Setup-0.6.3.exe](https://github.com/wenxin-99/insi-code/releases/download/v0.6.3/Insi-Code-Setup-0.6.3.exe)（218.61 MB）
- **SHA-256**：`73e29bba69c8c73e9e2ecf2e664e94ccfd65595bdddc8cfee14dacd1d531cd57`
- **Codex 执行内核**（热更新包）：[codex-engine-0.172.0-win32-x64.tar.gz](https://github.com/wenxin-99/insi-code/releases/download/v0.5.27/codex-engine-0.172.0-win32-x64.tar.gz)（`4a42824ecc2324b47462284fd854b9bf43433ead599618612dc86e741d68dfb1`）

### 自动更新机制

Insi Code 客户端启动时及在「设置 → 通用 → 客户端与 Codex 内核更新」中点击「检查更新」，会自动从本仓库拉取 [release-manifest.json](https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json)（并自动镜像回退至 `main/release-manifest.json`），对安装包进行强 SHA-256 完整性校验后一键覆盖更新。

- **最新清单（Release CDN）**：`https://github.com/wenxin-99/insi-code/releases/latest/download/release-manifest.json`
- **最新清单（Main 分支）**：`https://raw.githubusercontent.com/wenxin-99/insi-code/main/release-manifest.json`
- **完整校验文件**：[SHA256SUMS.txt](./SHA256SUMS.txt)
