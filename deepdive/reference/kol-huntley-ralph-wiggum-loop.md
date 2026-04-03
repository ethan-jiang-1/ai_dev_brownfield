# Geoffrey Huntley — Everything is a Ralph Loop

- **原始 URL**：https://ghuntley.com/loop/
- **作者**：Geoffrey Huntley
- **发布日期**：2026-01-17
- **与棕地工程的关联**：Ralph Wiggum Loop 是目前最具影响力的 AI 自主遗留迁移编排模式，已用于 React v16→v19 等大规模框架升级。

## 核心理念

### 从「搭积木」到「循环」的范式转变

> Standard software practices is to build it vertically brick by brick - like Jenga but these days I approach everything as a loop.

> Ralph is an orchestrator pattern where you allocate the array with the required backing specifications and then give it a goal then looping the goal.

### 单体编排器 vs 多代理

> While I was in SFO, everyone seemed to be trying to crack on multi-agent, agent-to-agent communication and multiplexing. At this stage, it's not needed. Consider microservices and all the complexities that come with them. Now, consider what microservices would look like if the microservices (agents) themselves are non-deterministic—a red hot mess. What's the opposite of microservices? A monolithic application. A single operating system process that scales vertically. **Ralph is monolithic. Ralph works autonomously in a single repository as a single process that performs one task per loop.**

### 工程师角色重定义

> I'm there as an engineer just as I was in the brick by brick era but instead am **programming the loop, automating my job function** and removing the need to hire humans.

### 失败域驱动改进

> It's important to watch the loop as that is where your personal development and learning will come from. When you see a failure domain – put on your engineering hat and resolve the problem so it never happens again.

### 进化式软件

Huntley 提出 Level 9 概念（对比 Yegge 的 Eight Levels）：

> I'm going for a level 9 where autonomous loops evolve products and optimise automatically for revenue generation. Evolutionary software - also known as a software factory.

### 自动自愈实证

> something incredible just happened here perhaps first evolutionary software auto heal. i was running the system under a ralph system loop test. it identified a problem with a feature. then it studied the codebase, fixed it, deployed it automatically, verified that it worked

## 遗留迁移案例

- React v16→v19 迁移
- Next.js 14→16 + App Router 迁移（Dan Malone 案例：3 天、236 文件、271 commits）
- YC hackathon 团队用 $297 API 成本一夜 ship 6+ 仓库
- 14 小时自主升级会话

## Ralph 核心文件结构

- `PROMPT.md`：每次迭代的指令
- `specs/*`：按需加载的规范文件
- `fix_plan.md`：动态任务追踪
- `AGENT.md`：项目约定

## 关键机制

- 每次迭代使用**全新上下文窗口**（避免 context rot）
- 背压（backpressure）：最大迭代限制 + 完成信号
- 循环：读取状态 → 选最重要任务 → 拉规范 → 实现 → 测试 → 重复
