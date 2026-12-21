# 实践指南：维护下游 Fork

[English](maintaining-a-downstream-fork.md) | 中文

## 概要

使用本流程保持已定制的 DeepSeek Harness Fork 与上游同步，同时避免将上游源码、本地试验和已经验证的下游改动混在一起。本文假定 `origin` 指向下游 Fork，`upstream` 指向 `https://github.com/deepseek-ai/deepseek-harness.git`。

DeepSeek Harness 仍处于开发者预览阶段，上游可能引入破坏兼容性的变更。每次上游更新都应视为一次集成变更，而不是一次普通拉取。

## 1. 分离分支职责

使用以下分支，并让每个分支只承担一种职责：

| 分支 | 远端 | 用途 |
| --- | --- | --- |
| `master` | `upstream/master` | 官方源码的干净、仅允许快进的镜像。不要在此提交下游改动。 |
| `custom/main` | `origin/custom/main` | 当前已经验证的下游基线。 |
| `feature/*` | `origin/feature/*` | 一项聚焦的下游功能改动。 |
| `integration/upstream-YYYY-MM-DD` | `origin/integration/*` | 将一次上游更新合入下游基线的候选分支。 |

若已记录的扩展点能够满足需求，将可复用的产品行为放在外部插件、Profile patch 或用户配置中。只有在无法通过这些方式实现时才修改 Harness 源码。这样可以减少冲突，并保留跟随上游更新的能力。

切换分支前，必须先确保工作区干净：

```sh
git status --short
```

继续前，暂存、提交或仅丢弃你自己拥有的改动。不要把无关的本地文件带入上游合并。

## 2. 更新前检查仓库

确认每个远端和分支承担了预期职责：

```sh
git remote -v
git branch -vv
git status --short --branch
```

`origin` 必须指向下游 Fork，`upstream` 必须指向官方 DeepSeek 仓库。任一远端不符合预期时，先停止，不要抓取或推送；先修复仓库配置。

合并前检查更新规模：

```sh
git fetch upstream --prune --tags
git log --oneline custom/main..upstream/master
git diff --stat custom/main...upstream/master
```

阅读发布说明、升级指南，以及下游代码依赖的包的改动。涉及 Agent Loop、Session 格式、Profile 启动、工具执行、权限或插件 API 的大改动，需要单独的集成分支和聚焦验证。

## 3. 同步上游镜像

只能以快进方式更新 `master`。更新失败说明镜像中出现了下游提交或历史不一致；不要通过 `reset --hard` 或强制推送掩盖问题。

```sh
git switch master
git fetch upstream --prune --tags
git merge --ff-only upstream/master
git push origin master
```

快进失败时，保留现状、检查分歧，再决定分支策略：

```sh
git log --oneline --left-right master...upstream/master
```

正常情况下，`master` 不应包含任何下游独有提交。

## 4. 通过可评审分支集成上游

不要把非小型上游更新直接合入 `custom/main`。从最后一次已验证的下游基线创建集成分支：

```sh
git switch custom/main
git switch -c integration/upstream-YYYY-MM-DD
git merge master
```

只解决你理解的冲突。暂存前检查每一处源码、配置、锁文件或生成记录中的冲突。如果冲突暴露出无法确认的上游行为变化，不要机械地选择任一方；先中止合并并调查：

```sh
git merge --abort
```

保留集成提交或 Pull Request 描述，其中必须记录：

- 更新前后的上游 commit。
- 每个需要解决冲突的下游文件。
- 重新验证的行为以及通过的命令。
- 尚未解决的风险或兼容性问题。

推送集成分支并完成评审后，再合入 `custom/main`。评审应在下游仓库中进行；官方仓库当前不接收外部 Pull Request。

## 5. 在正确层级验证候选分支

锁文件或包管理器元数据变更后，安装依赖：

```sh
corepack pnpm install --frozen-lockfile
```

运行能够覆盖变更扩展点的检查。源代码级集成至少运行 `pnpm run typecheck`。对变更包运行聚焦测试；下游行为属于插件或配置时，运行已记录的插件或 Profile 冒烟测试。

本指南或其他文档变更应运行仓库规定的文档检查：

```sh
pnpm run doc-sync
```

不要因为上游更新可以干净合并就宣称它安全。干净合并不能证明插件 API、Session 持久化、权限策略或已构建应用仍然兼容。

## 6. 提升已验证的集成

候选分支通过所选检查并完成评审后，将其合入下游基线并推送：

```sh
git switch custom/main
git merge --no-ff integration/upstream-YYYY-MM-DD
git push origin custom/main
```

在下游 CI 给出结果前保留集成分支。仅当提升已被接受，且后续排查不再需要精确的合并结果时，才删除该分支。

## 7. 安全地开发下游改动

从当前下游基线创建功能分支：

```sh
git switch custom/main
git pull --ff-only
git switch -c feature/short-description
```

每个功能分支只处理一个行为变化。在改动说明中记录所使用的扩展点和依赖的上游包。合并前，验证最小相关检查；下游改动影响持久化 Session 数据、公开插件配置或用户可见行为时，保留升级说明。

不要为了让本地试验通过而修改 vendored 代码、生成文件、锁文件或上游 `master`，除非该变更是有意的且已有文档记录。不要把 API 密钥、代理凭据或机器专用路径提交到配置中。

## 8. 在不销毁证据的前提下恢复

更新失败时，保留失败的集成分支。尝试其他方法前，记录上游范围、失败命令、错误输出和受影响的下游功能。使用 `git merge --abort` 或 `git rebase --abort` 回到集成前状态。

不要使用 `git reset --hard`、`git clean -fd`、裸 `force-push` 或未经审查的冲突解决作为恢复捷径。如果必须重写仅自己使用的分支，使用 `git push --force-with-lease`，并先确认远端分支没有新的提交。

## 延伸阅读

- [架构](../architecture.zh.md)——插件、Profile、Bundle、Session、工具和 Agent 的扩展模型。
- [开发指南](../development.zh.md)——环境准备、源码构建命令和本地验证规则。
- [第一个插件教程](../cordis-tutorial/01-first-plugin.zh.md)——能够保持在 Harness 核心之外的行为，应优先采用此路线。
- [贡献说明](../../CONTRIBUTING.zh.md)——官方仓库当前的贡献政策。
