# Augment Code — SDD for Brownfield Codebases

- **原始 URL**：https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases
- **作者**：Molisha Shah (Augment Code / Intent)
- **发布日期**：2026
- **与棕地工程的关联**：最全面的棕地 SDD 实操指南，提出 5 步棕地工作流和 3 种规范模式。

## 核心论断

> "Brownfield codebases break greenfield SDD assumptions because legacy behavior, dependencies, and contracts are rarely documented."

> "The practical approach is to write specs only for the change being made, incrementally grow coverage."

## 棕地 SDD 的五大失效模式

| 失效模式 | 绿地影响 | 棕地影响 |
|----------|---------|---------|
| 规范规模 | 可管理：新系统，范围明确 | 不切实际：10万+ 文件超出审查能力 |
| 知识可用性 | 开发者直接定义意图 | 部落知识丧失，原始架构师已离开 |
| 依赖可见性 | 设计时定义 | 未文档化，积累 10-15 年 |
| 行为契约 | 实现前指定 | 隐式的，须从生产环境逆向工程 |
| AI 代码质量 | 干净代码，低缺陷风险 | 不健康代码库中缺陷风险更高 |

## 棕地 5 步工作流

1. **Build Semantic Understanding**：先理解代码库，非先写规范
2. **Write Change-Level Specs**：仅为当前变更写规范（当前行为→目标行为→不变量→范围边界）
3. **Decompose Against Existing Architecture**：按现有架构结构分解
4. **Execute in Isolated Worktrees**：Git worktree 并行隔离执行
5. **Verify Against Spec and Existing Tests**：双重验证——匹配规范 + 不破坏现有行为

## 三种棕地规范模式

1. **Change Specs（Delta 规范）**：单次修改的行为增量
2. **Dependency Boundary Specs（服务契约规范）**：集成点的隐式契约形式化
3. **Migration Specs（渐进现代化规范）**：目标状态 + 增量步骤 + 集成层设计

## 度量建议

- **Drift Rate**：规范与系统行为的偏离度
- **Regression Rate**：有规范区域 vs 无规范区域的缺陷密度
- **Time-to-Merge vs Baseline**：DORA Lead Time for Changes
- **Spec Coverage Growth**：每 Sprint 新增规范数
