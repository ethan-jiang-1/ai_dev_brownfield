# Thoughtworks — Legacy Modernization in the Age of AI

- **原始 URL**：https://www.thoughtworks.com/en-us/insights/blog/legacy-modernization/legacy-modernization-in-the-age-of-ai
- **作者 / 机构**：Subhrajit Roy, Nick Hill / Thoughtworks
- **发布日期**：2026-01-15
- **与本研究的关联**：标准的 `2026` 年 `brownfield` 样本，直接描述了老旧 Angular 仪表盘如何在 AI 辅助下完成现代化，并把 guardrails、tests、人工专家的作用说得很清楚。

## 背景

- 客户依赖一个 Angular `v2.2` 构建的关键仪表盘，日用户数千人。
- 原团队不可联系，缺少低环境，维护者也不懂老框架。
- 原始估算至少 `6` 个月。

## 关键做法

### 1. 先恢复理解，再恢复实现

- 先用 Claude Code 理解代码库、业务能力和技术细节。
- 先生成静态 HTML 视图重建 UI 认知，再逐步转成 React 代码库。

### 2. 护栏不是一个文件，而是一整套约束

- 隐式 guardrails：
  - 现有代码
  - 文档
- 显式 guardrails：
  - 自动化测试
  - lint / 代码质量配置
  - accessibility 与 clean-code 要求

### 3. 持续开发循环比单次 prompt 更重要

- 理解期望行为
- 形成 prompt
- AI 执行
- 人类评估
- 反过来改 guardrails
- 再继续

## 结果

- `2` 天：新仪表盘 demo
- `4` 周：后端集成、认证授权、扩展测试
- `6` 周：生产上线
- 总工作量约为原估算的 `20%`

## 对本研究的意义

- **支持 `H3`**：durable context 成立的关键，是它和 tests / quality gates / explicit rules 一起工作。
- **支持 `H5`**：对真实遗留系统，最佳路径是 stack，不是“只靠导航”或“只靠知识层”。
- **强提醒 `H6`**：这个案例不能被解读成“AI 自己完成了 modernization”，因为资深工程师和持续验证是明确主角。

## 不能过度解读的边界

- 这不是“纯 durable context” 的单因素案例。
- 这里的收益明显混合了：
  - human expertise
  - incremental delivery
  - explicit quality gates
  - AI-assisted code understanding
- 因此它更适合用来证明“stack 有效”，不适合证明“知识层单独有效”。
