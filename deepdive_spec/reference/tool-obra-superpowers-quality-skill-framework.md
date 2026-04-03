# obra/superpowers — Agentic Skills 与执行质量方法论

- **原始 URL**：https://github.com/obra/superpowers  
- **作者 / 机构**：Jesse Vincent（obra）及社区；配套技能库 https://github.com/obra/superpowers-skills  
- **发布日期**：持续演进（2026 年社区讨论中常见 v5 叙事）  
- **与 OpenSpec 协同**：社区普遍将二者定位为 **「规范/变更可追溯（OpenSpec）」与「执行纪律与质量（Superpowers：TDD、子代理、审查）」** 的互补；**官方尚未提供打包好的 OpenSpec skill**（见 `community-openspec-superpowers-integration-issues.md`）。

## 社区与第三方如何描述其重心

BSWEN 对比文（见 `kol-bswen-openspec-vs-superpowers.md`）概括：

> **OpenSpec excels at decision traceability**, while **Superpowers excels at execution quality**.

同一文中对 Superpowers 的归纳要点（摘录）：

- **Mandatory TDD**：RED-GREEN-REFACTOR，不通过测试难以继续。  
- **Git Worktree Isolation**：隔离开发环境。  
- **Subagent 架构**：Controller / Implementer / Reviewer 等角色分工。  
- **局限**：设计决策更多落在 plan/design 文档中，**缺乏 OpenSpec 式的独立 `specs/` 知识库与完整 proposal→archive 审计链**；多代理带来 **Token 成本上升**。

## 与 OpenSpec 并用的典型叙事（非官方承诺）

OpenSpec Issue #780 中用户描述的组合方式（摘录意译）：

- **Superpowers**：个人/团队「写代码」时的强质量技能（TDD、调试、规划执行）。  
- **OpenSpec**：**持久、标准化**的规范与协作面，便于产品/技术**对同一套 spec 沟通**，开发按 spec 实现。

维护者侧对「重叠」的质疑（同 Issue 讨论）：Superpowers v5 强化了 spec/plan 输出到 `docs/`，与 OpenSpec **功能收敛、哲学不同（人驱 vs 代理驱）** 的争议仍存在——**治理上需显式划定：哪类文档以 `openspec/` 为 SoT，哪类仅作过程稿**。

## 参考链接

- Superpowers Issue #831（与 OpenSpec 联用提问，维护者回应）：https://github.com/obra/superpowers/issues/831  
- OpenSpec Issue #780（请求 Superpowers skill pack）：https://github.com/Fission-AI/OpenSpec/issues/780  
