# 新月杀·国战的平行时空

《国战的平行时空》是由紫乔主持设计的 DIY 应变国战模式，在国战基础上加入汉、晋势力，以及统领能力、翼从效果和客将等机制。本扩展将它移植到《[新月杀](https://github.com/Qsgs-Fans/FreeKill)》。[设计专栏](https://www.bilibili.com/read/readlist/rl931960)

## 本仓库说明

本仓库是为了方便《[新月杀](https://github.com/Qsgs-Fans/FreeKill)》安装扩展而建立的一个精简化后的仓库。

### 仓库分支情况说明

| 分支 | 自动化 | 功能名称 | 说明 |
| :--: | :---: | :-----: | :--- |
| [main](https://github.com/IceMoonDragon/qiao/tree/main) | √ | 默认分支 | 通过 [`Github Actions`](https://docs.github.com/zh/actions) 实现自动从开发分支精简内容<br>执行的工作流文件为：[.github/workflows/extract-to-default.yml](.github/workflows/extract-to-default.yml) |
| [dev](https://github.com/IceMoonDragon/qiao/tree/dev)  | × | 开发分支 | 正式可供提交的分支，存放着完整的项目内容，镜像分支会通过 [`Github Actions`](https://docs.github.com/zh/actions) 尝试向该分支提交最新内容，如果冲突会提交 `PR`<br>其执行的工作流文件为：[.github/workflows/sync-upstream.yml](.github/workflows/sync-upstream.yml) |
| [upstream-sync](https://github.com/IceMoonDragon/qiao/tree/upstream-sync) | √ | 镜像分支 | 通过 [`Github Actions`](https://docs.github.com/zh/actions) 实现周期性的自动从上游镜像<br>执行的工作流文件为：[.github/workflows/sync-upstream.yml](.github/workflows/sync-upstream.yml) |

### 上游仓库

本仓库的上游仓库为：<https://github.com/SSadamune/Free-kill-hanjin>

### 文档

上游的原文档并没有被包含在 `默认分支` 中，其位于 `开发分支` 和 `镜像分支` 中。  
且该文档的原文件位于 `开发分支` 之中，并以 [`README.default.md`](https://github.com/IceMoonDragon/qiao/blob/dev/README.default.md) 为名。

你可以通过以下渠道查看原文档：

- [`镜像分支的文档`](https://github.com/IceMoonDragon/qiao/blob/upstream-sync/README.md)
- [`开发分支的原文档`](https://github.com/IceMoonDragon/qiao/blob/dev/README.md)
