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

## 关键做法

### 1. 把架构约束写进 Constitution

- 强制复用已有代码
- 明确禁止某些不符合现有架构的默认模式
- 对数据库访问、外部服务调用、异常处理等给出项目级规则

### 2. 先把图转成文，再给 AI 做 plan

- 由架构师先画图
- 再转成文本技术说明和 API 契约
- 然后才让 AI 进入 plan 阶段

### 3. Spec / Plan / Tasks 是协作层，不是自治层

- AI 可以大量完成结构化工作
- 但每个中间工件都要 review
- 文中明确把它叫做 collaboration，不是 delegation

## 结果

- across phases 约 `80%` 结构化工作可自动化
- 生成结果通常仍需 `20%-40%` refinement
- 如果没有中间检查，累计质量可能掉到约 `33%`
- feature integration 场景比单纯新写代码更能暴露 brownfield 难点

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
