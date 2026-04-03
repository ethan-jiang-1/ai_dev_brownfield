# spec-compare — 12 框架对比研究

- **原始 URL**：https://github.com/cameronsjo/spec-compare
- **作者**：Cameron Sjo
- **发布日期**：2026-02（最后更新）
- **与棕地工程的关联**：最全面的 SDD 工具对比矩阵，特别标注了各框架的棕地适用性与「修改问题」。

## 对比范围

**初始 6 工具**：Spec-Kit、Spec Kitty、BMAD、OpenSpec、Kiro、Tessl

**扩展 6 工具**（2026-02 新增）：GSD、Ralph Loop、Zencoder/Zenflow、Kilo Code、Conductor、PromptX

## 关键发现

### 修改问题（Modification Problem）

> 大多数 SDD 工具在明确的前期需求下表现优异，但在迭代修改（如「把按钮从蓝色改为绿色」）时表现挣扎。

OpenSpec 是唯一专门为修改场景设计的工具，使用 delta 格式（ADDED/MODIFIED/REMOVED）。

### Git Worktree 支持

Spec Kitty 是唯一内置 Git worktree 支持的工具，支持每个功能自动创建 worktree，实现并行功能隔离。

## 分析维度

- 个别工具技术剖析
- 多维度功能对比矩阵
- 12 个真实场景评分
- Git worktree 支持分析
- 迭代开发工作流文档

21 stars, 4 forks, MIT 许可
