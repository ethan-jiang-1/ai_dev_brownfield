# Martin Fowler — Harness Engineering for Coding Agent Users

- **原始 URL**：https://martinfowler.com/articles/harness-engineering.html
- **作者**：Martin Fowler (Thoughtworks)
- **发布日期**：2026-04-02（全文发布），2026-02-17（初始备忘）
- **与棕地工程的关联**：定义了 Agent = Model + Harness 的核心公式，明确指出遗留代码库是「harness 最被需要但最难建设」的场景。

## 核心概念

### Agent = Model + Harness

> The term harness has emerged as a shorthand to mean everything in an AI agent except the model itself - Agent = Model + Harness.

Fowler 将 Harness 在编码代理语境中的定义收窄为：用户为自己的用例和系统构建的**外层 harness**。

### Feedforward（前馈）与 Feedback（反馈）

- **Guides (feedforward controls)** — anticipate the agent's behaviour and aim to steer it before it acts.
- **Sensors (feedback controls)** — observe after the agent acts and help it self-correct. Particularly powerful when they produce signals that are optimised for LLM consumption.

> Separately, you get either an agent that keeps repeating the same mistakes (feedback-only) or an agent that encodes rules but never finds out whether they worked (feed-forward-only).

### Computational vs Inferential

- **Computational** — deterministic and fast, run by the CPU. Tests, linters, type checkers, structural analysis.
- **Inferential** — Semantic analysis, AI code review, "LLM as judge". Slower and more expensive; results are more non-deterministic.

### 三类 Harness 维度

1. **Maintainability harness** — 内部代码质量与可维护性
2. **Architecture fitness harness** — 架构特征检查（Fitness Functions）
3. **Behaviour harness** — 功能行为验证（仍为最大挑战）

### 棕地关键段落

> This plays out differently for greenfield versus legacy. Greenfield teams can bake harnessability in from day one - technology decisions and architecture choices determine how governable the codebase will be. **Legacy teams, especially with applications that have accrued a lot of technical debt, face the harder problem: the harness is most needed where it is hardest to build.**

### Harness 模板

> Most enterprises have a few common topologies of services that cover 80% of what they need... These might evolve into harness templates in the future: a bundle of guides and sensors that leash a coding agent to the structure, conventions and tech stack of a topology.

### 人类角色

> A coding agent has none of this: no social accountability, no aesthetic disgust at a 300-line function, no intuition that "we don't do it that way here," and no organisational memory. It doesn't know which convention is load-bearing and which is just habit.

> A good harness should not necessarily aim to fully eliminate human input, but to direct it to where our input is most important.

### 业界验证

- OpenAI 团队：layered architecture enforced by custom linters and structural tests，三名工程师平均 3.5 PR/天
- Stripe Minions：pre-push hooks + 蓝图（blueprints）集成反馈传感器
- Thoughtworks：architecture drift 的 computational + inferential 混合检测

## 致谢中提到的人

Michael Feathers 是本文的审稿人之一，进一步连接了遗留代码权威与 Harness Engineering 的关联。
