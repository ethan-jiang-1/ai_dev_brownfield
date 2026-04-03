# Steve Yegge — Vibe Maintainer

- **原始 URL**：https://steve-yegge.medium.com/vibe-maintainer-a2273a841040
- **作者**：Steve Yegge
- **发布日期**：2026-03（约 2 天前于 2026-04-01）
- **与棕地工程的关联**：展示了 AI 时代大规模维护（50+ PR/天）的新范式，Yegge 管理两个大型开源项目（Beads 20K stars, Gas Town 13K stars），88% 合并率，是「AI 代码维护」的标杆实践。

## 核心概念

### Vibe Maintainer 工作流

日处理约 50 个社区 PR（7 天/周），99% 为 AI 生成。核心哲学：

> My core philosophy is, help contributors get to the finish line. I optimize for **community throughput**.

### PR Sheriff 工作流

自动分类为：
- **Easy wins**：bug 修复、文档更新、依赖升级 → 自动处理
- **Fix-merge**：PR 有价值但有问题 → 拉到本地修复后合并
- **Needs-review**：可疑 PR → 代理深度审查 → 产出报告

### PR 决策树（关键）

> - **Merge**: 测试完善、广泛有用、文档完整
> - **Merge-fix**: 可合并，后续修复
> - **Fix-merge**: 问题较多，本地大改后推送
> - **Cherry-pick**: M 个变更只取 N 个
> - **Split-merge**: 拆分不同关注点
> - **Reimplement**: 拒绝设计但解决其要解决的问题
> - **Retire**: 已被其他 PR 取代
> - **Reject**: 不值得技术债
> - **Request changes**: **最后手段**（传统维护者的第一选择在这里是最后选择）

### 为什么接受 AI PR

> If you refuse enough PRs, the community will consider you a dead-end street and begin routing around you. They will copy your software... and use their own mutated version.

> Software survival is now about velocity—specifically, keeping up with what your users want.

### 人类判断仍不可替代

> That last 25% or so of pull requests need human review. At least, so far. It's because there's still a thing called **taste** that current models can't be trusted with. Not yet.

### 规模数据

- Beads: 20K stars, 5 个月
- Gas Town: 13K stars, 3 个月
- 1000+ 独立贡献者
- 4K+ PR（2300+ 合并），15K+ commits
- Median time to resolution: ~15 小时
- 实际合并率: 88%
- 每周维护时间: 15-20 小时

### Gas City = Dark Factory Factory

Gas Town 的重写版本，使用 MEOW 栈（Beads + Dolt），完全声明式，无代码——orchestrator-builder。
