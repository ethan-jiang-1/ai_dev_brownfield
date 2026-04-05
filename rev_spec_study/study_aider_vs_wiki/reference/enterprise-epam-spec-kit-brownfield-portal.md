# EPAM — Spec Kit 在 28 万行棕地门户上的实战

- **原始 URL**：https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase
- **作者 / 机构**：EPAM
- **发布日期**：2026-03（当前检索可见）
- **与本研究的关联**：当前最完整的 `2026` 年 brownfield 文件化工作流样本之一，直接覆盖 `constitution / spec / plan / tasks` 在大体量遗留系统里的真实表现与限制。

## 项目规模

- `280,000` 行代码
- `10` 名活跃开发者
- 生产运行超过 `1.5` 年
- 定义为中等复杂度企业软件

## 为什么这个案例特别值钱

它不是一个轻仓 demo，而是典型企业 brownfield：

- 代码量已经足够大，不能再靠“全仓轻松读一遍”
- 已经形成了既有架构、模式和质量标准
- 需求不是从零写功能，而是把新功能接到旧结构里

文章自己选的测试 feature 也很说明问题：

- 一个用户反馈功能
- 同时涉及 UI
- 后端
- 邮件
- 文件附件
- 还要接 Amplitude

这使它比很多“只改单点功能”的案例更接近真实 brownfield integration 难题。

## 关键做法

### 1. 把架构约束写进 Constitution

- 强制复用已有代码
- 明确禁止某些不符合现有架构的默认模式
- 对数据库访问、外部服务调用、异常处理等给出项目级规则

文章里有几个非常扎眼的教训：

- 作者直接说：`agent prefers writing over reading`
  也就是 AI 默认更愿意新写，而不是费劲复用已有代码。
- 他们就遇到过 agent 新建重复的 `email-service` 目录，而不是调用原有实现。
- 他们还遇到过 agent 默认套通用架构约定，而不是遵守项目自己的 layering。

这就是为什么 Constitution 在 brownfield 里不是锦上添花，而是“把项目私有约束显式写出来”的最低成本办法。

### 2. 先把图转成文，再给 AI 做 plan

- 由架构师先画图
- 再转成文本技术说明和 API 契约
- 然后才让 AI 进入 plan 阶段

文中明确说，中等规模 feature 的架构设计通常还是要花 `1–2` 天资深工程师时间。

这句话特别关键，因为它基本直接打在 `H6` 上：

- AI 可以接很多结构化工作
- 但设计 trade-off 和 project-wide principles 仍然要 senior engineer 定

### 3. 文档质量会反向塑造 Constitution 质量

- 文章提醒：assistant 会优先读 repo 里的 markdown
- 如果这些文档过期，生成出来的 Constitution 也会跟着过期

这其实就是 `H3/H4` 的现实版本：

- 文档不是“有就行”
- 文档如果 stale，会直接把污染注入规则层

### 4. “沙箱示例能跑”不等于“生产工程可落地”

文章开宗明义就说，Spec Kit 文档和视频能让你几小时内把框架跑起来，但真正困难的地方在于：

- 一离开 sandbox
- 一进入带历史折中、竞争模式、非谈判质量标准的 brownfield
- 示例就不再能替你做工程判断

这个提醒很适合我们后面约束其他 SDD/文件化工作流材料，不让研究漂成“框架宣传”。

### 4. Spec / Plan / Tasks 是协作层，不是自治层

- AI 可以大量完成结构化工作
- 但每个中间工件都要 review
- 文中明确把它叫做 collaboration，不是 delegation

它还有两个很重要的失败提醒：

- 即使 constitution、plan、tasks 都写得很明确，agent 还是会违反规则，比如继续生成 `try/catch`。
- 规则写得越像“外部标准全文引用”，模型越容易误读并生成冲突实现。

## 结果

- across phases 约 `80%` 结构化工作可自动化
- 生成结果通常仍需 `20%-40%` refinement
- 如果没有中间检查，累计质量可能掉到约 `33%`
- feature integration 场景比单纯新写代码更能暴露 brownfield 难点

文章还有一个非常适合后续 Phase 2 的操作性结论：

- 同一个 artifact 如果已经迭代修了 `3–4` 次，还修不正，就别再补 prompt 了，应该直接重启上游 phase。

这相当于把“上下文已经污染或偏航”的判断门槛写成了操作规则。

## 对本研究的意义

- **强支持 `H2`**：真正起作用的是 `constitution + spec + plan + tasks + review` 的 stack。
- **强支持 `H3`**：文件化工件必须带中间验证。
- **强支持 `H4`**：没有检查回路时，质量衰减会快速累积。
- **强支持 `H6`**：这个案例本身就是在说“AI 需要被工程纪律包住”。

## 不能过度解读的边界

- 这不是普通团队的低门槛默认工作流。
- 它依赖：
  - 资深工程师写 Constitution
  - 明确架构师输入
  - 高强度人工 review
- 因此它证明的是“高纪律 stack 在 brownfield 可行”，而不是“所有团队都能轻松照搬”。

还要补一层边界：

- 这个案例虽然强，但仍然主要来自 EPAM 自家实践。
- 因此它是高价值一手样本，但不是外部独立审计。
