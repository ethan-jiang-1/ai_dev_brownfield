# OpenSpec + Git WorkTrees 并行开发工作流

- **URL**: https://intent-driven.dev/blog/2026/04/01/openspec-git-worktrees-opencode/
- **作者**: intent-driven.dev
- **日期**: 2026-04-01
- **类型**: 技术博客

## 核心工作流

Git WorkTrees 允许同时在多个分支上签出独立工作目录。结合 SubAgent，实现 OpenSpec 工作流中的真正并行开发。

### 规则一：Propose 在 Main 分支

> Always run `/opsx:propose` on the main branch, never inside a worktree branch.

原因：OpenSpec 的 proposal 步骤会分析活跃变更和 Source of Truth specs 以检测冲突和缺口。在 worktree 分支上 propose 会丢失对其他在途变更和权威 specs 的可见性。

### 规则二：Apply 在隔离 WorkTree

每个 proposal 交给独立 SubAgent + WorkTree。每个 SubAgent 在隔离分支中独立工作。合并前在 WorkTree 内运行 Verify。

### 规则三：先 Merge 再 Archive

> Once a worktree branch passes Verify, merge it back to main before running Archive.

如果在 worktree 分支上 archive，spec 合并运行在不完整的 main 视图上——其他已合并功能不可见——冲突概率大增。

### 提交纪律

> More commits means more recovery points.

在每个逻辑边界提交：proposal 创建后、每次逻辑代码变更后、Archive 完成后。

## 与 Issue #332 的关系

Feature Request #332 提议自动创建 feature branch，社区讨论中出现了分支 vs worktree 的辩论：
- **@askpatrickw**: "I would definitely not prefer branches. Git worktrees are starting to be more popular."
- **@BretJohnson**: "Don't worktrees and branches normally go hand in hand?"
- **@c4jquick**: Ralph 的简单 Git 分支策略作为替代参考——每次迭代提交带描述性 commit message

Tabish Bidiwale 回应正在重做核心内部机制，此功能将随之推出。

## 与棕地工程的关联

在棕地场景中，并行开发极为常见（多个团队同时修复不同遗留模块）。WorkTree 模式通过物理隔离解决了 specs 在并行开发中的一致性问题。关键约束：propose 必须在 main 上以保持全局视图，archive 必须在 merge 后以确保完整上下文。
