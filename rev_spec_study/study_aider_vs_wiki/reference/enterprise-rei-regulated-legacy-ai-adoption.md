# REI Systems — 受监管遗留系统中的 AI 采用

- **原始 URL**：https://www.reisystems.com/coding-in-the-age-of-ai-how-developers-work-today-how-rei-systems-is-adopting-it-and-whats-next/
- **作者 / 机构**：REI Systems
- **发布日期**：2025-11-20
- **与本研究的关联**：这是一个 `2025-11` 的受监管 brownfield 样本，重点不在“知识层本身”，而在 context、validation、governance 如何一起出现。

## 场景

- 联邦奖项管理遗留系统
- 监管、审计和安全约束强
- 文档、测试、重构成本都高

## 关键内容

### 1. AI 价值分布很广，不只在写代码

- 用于代码生成
- 用于重构
- 用于单元测试
- 用于文档产出

### 2. 强监管环境把“验证层”抬成主角

- provenance tracking
- audit logs
- review
- security / compliance gates

### 3. 团队自己也承认 context integration 仍是难点

- trust 仍是障碍
- repository indexing 仍要补
- structured workflows 还不够成熟

## 可见收益

- 每个 team / sprint 增加 `5–7` story points
- 单测速度提升 `40–60%`
- 文档工作减少 `60–80%`

## 对本研究的意义

- **支持 `H1`**：复杂遗留系统确实存在高昂持续理解与维护成本。
- **强支持 `H6`**：这里的收益明显不是知识层单独贡献，而是 validation / governance / automation 的混合结果。
- **间接支持 `H5`**：在强监管系统里，stack 深度天然更高。

## 不能过度解读的边界

- 文章并没有细拆 repo-local durable context 的独立贡献。
- 它更适合被当成“regulated brownfield adoption 样本”，而不是“知识层成败判例”。
