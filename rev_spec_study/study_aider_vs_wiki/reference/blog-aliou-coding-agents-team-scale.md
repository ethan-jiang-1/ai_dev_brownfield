# Aliou Diallo — Coding Agents at Team Scale

- **原始 URL**：https://aliou.me/posts/coding-agents-team-scale/
- **作者 / 机构**：Aliou Diallo
- **发布日期**：2026-02-03
- **与本研究的关联**：这是一张很适合放进 `round3/23` 的失败卡。它不是 formal study，但它把 `AGENTS.md` 在团队规模下为什么会陈旧、为什么会持续制造隐性错路、以及怎样做维护闭环，写得很具体。

## 真实伤口

作者给了一个非常值钱的客户项目例子：

- 团队已经从 `Kysely` 迁到 `Drizzle`
- 但 `AGENTS.md` 里还留着旧命令
- agent 每天都先跑过期的 `kysely migrate latest`
- 然后再读 `package.json` 自我纠正

最要命的不是它完全坏掉，而是：

- 它会“自我修正”，所以人一时看不见问题
- 文件不长，但已经 stale
- 错误指令会持续制造额外推理和额外错路

这正好对应我们在 `Phase 2` 想抓的那种失败：

- 不是 spectacular collapse
- 而是 context 已经开始伤人，但团队短期还察觉不到

## 这篇文章最值钱的 4 个判断

### 1. stale context 会先把决策搞旧，再把信任搞坏

作者直接把 drift 问题说穿了：

- agent 做决策时最先读到的就是 `AGENTS.md`
- 如果那份文件是旧的，最早的决策就是旧的
- 每条过期指令都会变成一个错路或额外 inference cost

最后形成的循环是：

1. agent 继续依据旧文件行动
2. 人工不断纠偏
3. 团队逐渐不再信它
4. 文件更少维护
5. 漂移继续累积

这比“文档没帮助”更糟，因为它描述的是一个复利型退化回路。

### 2. drift 的触发器通常是小变更，不是大重构

作者列出的高频 trigger 很贴近真实仓库：

- `package.json` 新增或改动脚本
- schema 变化
- 服务或 package 新增
- endpoint / behavior 被废弃
- module 被改名或搬迁

这些都不是宏大重写，但它们足够让上下文变旧。  
这对 `brownfield` 尤其关键，因为遗留系统常年就是靠这种小步变化活着。

### 3. 团队规模一上来，必须把维护责任显式化

作者给的 guardrails 很实：

- 用 `CODEOWNERS` 把 `AGENTS.md` 指派给明确 owner
- 当关键文件变化而 `AGENTS.md` 没变时，在 CI 里发 freshness warning
- 对文件长度加 friction，逼大家先问“该删、该拆还是该移到 tooling”
- review cadence 至少 weekly / biweekly，而不是 quarterly

这意味着 `durable context` 的成败，已经不是单纯内容问题，而是 ownership 和 process 问题。

### 4. “让 LLM 审 LLM 上下文”是一个很强的现实信号

作者建议周期性用模型审查 `AGENTS.md` 的 stale / bloat：

- 命令是否还存在
- 路径和包名是否还存在
- 版本信息是否和 lockfile / 工具版本冲突
- 新 workspace / service 是否没有被覆盖
- 若文件超过 `50` 行，优先建议 cut 或 split，而不是继续加

这对我们研究很有价值，因为它说明：

- 团队已经不再默认“写完就完”
- 而是把 context 文件当成需要定期体检的工程对象

## 对本研究的意义

- **强支持 `H4`**：`AGENTS.md` 的危险不只是“大而全”，也包括“短但过期”。  
- **强支持 `H6`**：真正决定成败的，不只是有没有 context file，而是有没有 owner、review cadence 和 drift guardrails。  
- **适合支撑 `F2/F5`**：这篇文章把 stale decisions、compound cost 和 trust erosion 串成了一个完整的失败链。

## 不能过度解读的边界

- 这是顾问式经验总结，不是正式对照实验。
- 文中的表格和 checklist 很像 field note，不适合单独拿来当效果量证据。
- 但它非常适合做 `Phase 2` 的“公开伤口卡”，因为伤口具体、机制清楚、可操作性强。
