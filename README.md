# 🎋 竹络 ChronLink · 公开议题与署名仓库

本仓库承载 ChronLink 启动器的**公开议题跟踪**与**许可署名归档**，不存放启动器源码，也不存放安装包二进制。

## 更新目录与公告（权威源）

更新检查目录 `cloud/catalog.json` 与公告 `cloud/announcements.json` 的权威副本位于主仓库 `MaoKeDei/ChronLink` 的 `cloud/` 目录，每次发版流水线都会重建并提交；更新服务（update worker）与客户端均回源主仓库，本仓库内的 `cloud/` 文件仅为历史归档镜像，**以主仓库为准**。

| 路径 | 说明 |
| --- | --- |
| `cloud/catalog.json` | 版本目录（归档镜像）：版本号、渠道、发布时间、更新说明、制品清单（CDN 地址、签名、`sha256`、体积） |
| `cloud/announcements.json` | 对客户端可见的公告（归档镜像），按渠道与时间窗过滤 |

## 制品分发

- 安装包与签名经 `dl.camzy.tech`（R2 + EdgeOne 缓存）分发，目录结构为 `dist/<版本>/...`。
- 发布标签与制品托管在主仓库 `MaoKeDei/ChronLink` 的 GitHub Releases。
- 启动器源码与内部构建流程不对外公开。

## 版本口径

- 渠道：`release`（稳定）/ `beta`（预发布）。
- 制品条目包含 `sha256` 与 Tauri updater 签名；客户端下载后校验通过方可安装。

## 许可与署名

| 路径 | 说明 |
| --- | --- |
| `LICENSE` | 启动器代码的 **GPL-3.0-only** 许可证全文副本，随安装包分发 |
| `COPYING.md` | 文档、图标与界面素材的 **CC BY-NC-SA 4.0** 授权说明与上游署名 |
| `third-party/licenses/` | 第三方组件许可与署名副本 |
