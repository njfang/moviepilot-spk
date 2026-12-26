# MoviePilot 群晖套件（DS918+ / DSM 7.2）

[![构建状态](https://github.com/njfang/moviepilot-spk/actions/workflows/build-ds918.yml/badge.svg)](https://github.com/njfang/moviepilot-spk/actions/workflows/build-ds918.yml)
[![许可证](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> 基于 [tbc0309/moviepilot-spk](https://github.com/tbc0309/moviepilot-spk)（MIT License）修改：仅保留 DSM 7.2 x86_64（适用于 DS918+ 等 Apollolake 机型）的自动构建目标，并适配 MoviePilot v3.3.10 上游 Dockerfile 的插件规则变化。

本项目用于自动构建适用于 Synology DSM 7.2 x86_64 的 MoviePilot SPK。仓库提供套件模板、构建脚本和 GitHub Actions 工作流；MoviePilot 主程序、前端、插件及资源文件均在构建时从官方项目获取。

MoviePilot 是新一代智能化个人媒体库管理工具，基于前后端分离设计架构，拥有丰富的插件生态系统。

## 支持范围

| DSM 版本 | 架构 | 适用机型示例 | Node.js 依赖 | Python 依赖 | FFmpeg 依赖 |
| --- | --- | --- | --- | --- | --- |
| DSM 7.2 | x86_64（Apollolake 等） | DS918+ | Node.js 22 | Python 3.14 | FFmpeg 8 ≥ 8.1.2-3 |

每个 MoviePilot 版本对应一个 DSM 7.2 x86_64 套件。

## 安装

1. 在本仓库的 [Releases](https://github.com/njfang/moviepilot-spk/releases) 下载 `*_x86_64-Python3.14-DSM7.2.spk`。
2. 在群晖套件中心安装对应版本的 Node.js 22、Python 3.14 和 FFmpeg 8 依赖套件。
3. 在套件中心选择“手动安装”，上传 SPK 并按向导完成安装。
4. 安装完成后从 DSM 主菜单打开 MoviePilot。

升级套件时会保留 MoviePilot 配置和用户数据。升级前仍建议备份重要配置。

## 自动构建

- `build-ds918.yml` 每小时自动检查上游 `jxxghp/MoviePilot` 最新 Release；发现新版本且本仓库尚无同名 Release 时自动构建并发布。
- 使用 SynoCommunity `spksrc` 与群晖官方工具链，在 x86_64 GitHub 托管节点交叉编译必要的原生 Python 依赖，并在 x86_64 原生节点组装完整 SPK。
- `scripts/official_plugin_rules.py` 以白名单方式读取官方 Dockerfile 的插件打包规则（含 v3.3.10 新增的 `ARG TARGETARCH` 与按架构清理 LunaTV 离线包逻辑），规则发生未知变化时直接停止，避免静默使用过期规则。
- 构建时验证官方 Release 资源的 SHA256 摘要，并记录各上游项目的版本或提交。
- 构建成功后发布一个 `.spk` 到正式 GitHub Release；失败时通过仓库 `WEBHOOK_URL` 发送告警。

原主线工作流 `build.yml` 已禁用（保留文件以便后续同步上游修复）；`build-manylinux.yml` 仅可手动触发、只保存 Action artifacts，不修改 Release。

套件内的 `package.tgz` 使用 XZ（LZMA2、级别 6、CRC64）压缩，外层 SPK 使用未压缩 TAR，以兼顾体积和 DSM 套件格式兼容性。

## 上游内容

构建过程会获取以下官方内容：

- [MoviePilot](https://github.com/jxxghp/MoviePilot)：后端主程序与版本规则
- [MoviePilot-Frontend](https://github.com/jxxghp/MoviePilot-Frontend)：Web 前端
- [MoviePilot-Plugins](https://github.com/jxxghp/MoviePilot-Plugins)：内置插件
- [MoviePilot-Resources](https://github.com/jxxghp/MoviePilot-Resources)：站点资源与原生模块

最终采用的版本和提交记录在套件的 `BUILD-METADATA` 文件中。

## 手动构建

在仓库的 **Actions** 页面选择 **MoviePilot SPK | DS918+ (DSM 7.2 x86_64) 自动构建** → **Run workflow**，`version` 可填写指定版本，留空时获取上游最新 Release。

## 同步上游

如需同步 [tbc0309/moviepilot-spk](https://github.com/tbc0309/moviepilot-spk) 的后续修复：

```bash
git remote add upstream https://github.com/tbc0309/moviepilot-spk.git
git fetch upstream
git merge upstream/main
```

合并时保留本仓库的 `build-ds918.yml`（禁用上游 `build.yml`）与 `scripts/official_plugin_rules.py` 补丁。

## 许可证

本仓库中的套件模板、构建脚本和工作流继承自 [tbc0309/moviepilot-spk](https://github.com/tbc0309/moviepilot-spk)，采用 [MIT License](LICENSE) 开源。

MoviePilot 及构建过程中下载的前端、插件、资源和第三方依赖分别遵循其各自项目的许可证，本仓库的 MIT License 不会改变这些上游项目的授权条款。

本项目是第三方 Synology SPK 构建项目，与 MoviePilot 官方及 Synology Inc. 无隶属关系。
