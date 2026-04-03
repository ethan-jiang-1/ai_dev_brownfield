# 06 — Git 团队工作流与多变更并行

> **目的**：把 03 篇中的 **main SoT、worktree、PR 审 delta、bulk archive** 收敛成 **可粘贴到团队手册** 的规则。  
> **基线**：[03-deepdive-OpenSpec混沌库实战](../../deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md) § 2–§ 3。

---

## § 1 不可妥协的三条

1. **`openspec/specs/`（在 main 上）为规范真相**；propose 应能 **看到** 与其他进行变更的关系（intent-driven：**勿在脱离 main 视图的 worktree 里独自 propose**，见 [blog-openspec-git-worktrees-parallel.md](../../deepdive/reference/blog-openspec-git-worktrees-parallel.md)）。  
2. **先 merge 再 archive**（或等价：在完整权威视图上 archive），避免在 **不完整 git 状态** 上同步主 spec。  
3. **PR 先审 delta 再审代码**（03 § 3.3）。

---

## § 2 Feature branch vs Git worktree

| 模式 | 适用 | 注意 |
|------|------|------|
| **Feature branch** | 单变更、传统发布节奏 | 多变更并行时 **capability 冲突** 依赖 bulk 流程与人工协调 |
| **Worktree 并行** | 多变更同时 apply、物理隔离工作区 | **propose 仍在 main**；密集提交作恢复点（03 § 3.2） |

自动建分支类提议（如历史 Issue #332）以 **当前仓库讨论** 为准，不在此写死产品行为。

---

## § 3 Bulk archive 与 capability 冲突

机制与 Agent 驱动解决路径见 [community-openspec-bulk-archive-conflict-resolution.md](../../deepdive/reference/community-openspec-bulk-archive-conflict-resolution.md)。

**棕地加险**：文件级 capability 检测 **看不到** 隐式耦合——须配合 `project.md`、架构审查与 03 § 2.6 的缓解策略。

---

## § 3.1 归档务必对齐 CLI（Issue #863）

在 Git 流程中明确写进 **「可合并」定义**：**归档 = 已执行 `openspec archive …`（或组织封装脚本）**，而不仅仅是「代理说 archive 完成」。原因：自动生成的 archive 技能可能 **手工 mv** 而 **不调用** `openspec archive`，与官方 CLI 叙事分叉——见 [community-github-openspec-issue-863-archive-cli-vs-skill.md](../reference/community-github-openspec-issue-863-archive-cli-vs-skill.md)。

**PR 检查建议**：若 `openspec/specs/` 的合并方式与 `openspec archive` 的已知行为不一致（例如缺少预期的合并结构），要求作者贴 **CLI 输出**或说明为何走人工路径。

---

## § 4 合并语义与验证器坑（提醒清单）

- **#678**：delta 里「变更导向」句子合并进主 spec 后需 **改写为现状描述**；CLI 路径可能 **不自动洗稿**。  
- **#847**：`MODIFIED` Scenario 标签与主 spec **对不上** 时应 **失败可见**，而非静默新建（修复方向见 03 § 2.5）。  
- **#709**：`archive` 若用文件系统 move **丢 `git mv` 历史**——发布说明里提醒 reviewer **接受移动噪声** 或团队 wrapper。

---

## § 5 多仓（polyrepo）

`openspec/` **放哪**：通常 **主服务仓**；跨仓变更用 **主仓 changes/** 统一意图，子仓 **分 PR 落代码**。与 03 § 3.4 一致。

---

## § 6 MVP → 增强 → 重型

- **MVP**：PR 模板 + main propose + 单变更 archive。  
- **增强**：worktree  playbook + `validate` CI。  
- **重型**：bulk archive RFC、能力域 CODEOWNERS、与 monorepo 变更调度工具联动。

---

## § 7 参考索引

- [community-github-openspec-issue-863-archive-cli-vs-skill.md](../reference/community-github-openspec-issue-863-archive-cli-vs-skill.md)  
- [03-deepdive-OpenSpec混沌库实战](../../deepdive/digested_spec_deepdive/03-deepdive-OpenSpec混沌库实战.md)  
- [blog-openspec-git-worktrees-parallel.md](../../deepdive/reference/blog-openspec-git-worktrees-parallel.md)  
- [community-openspec-bulk-archive-conflict-resolution.md](../../deepdive/reference/community-openspec-bulk-archive-conflict-resolution.md)  
