# durable context 生态信号底稿（2026-04-05）

- 原始链接：
  - OpenAI Agentic AI Foundation / `AGENTS.md` 采用信号：https://openai.com/index/agentic-ai-foundation/
  - GitHub Copilot `.instructions.md`：https://github.blog/changelog/2025-07-23-github-copilot-coding-agent-now-supports-instructions-md-custom-instructions/
  - GitHub Copilot `AGENTS.md`：https://github.blog/changelog/2025-08-28-copilot-coding-agent-now-supports-agents-md-custom-instructions/
  - GitHub agent-specific instructions：https://github.blog/changelog/2025-11-12-copilot-code-review-and-coding-agent-now-support-agent-specific-instructions/
  - GitHub `2,500+` repositories `agents.md` 总结：https://github.blog/ai-and-ml/github-copilot/how-to-write-a-great-agents-md-lessons-from-over-2500-repositories/
  - Anthropic Claude Code memory：https://code.claude.com/docs/en/memory
  - Gemini CLI repo：https://github.com/google-gemini/gemini-cli
  - Gemini CLI roadmap discussion：https://github.com/google-gemini/gemini-cli/discussions/4226
  - GitHub Spec Kit：https://github.com/github/spec-kit
  - `agents-md`：https://github.com/ivawzh/agents-md
  - `agent.md`：https://github.com/agentmd/agent.md
  - `planning-with-files`：https://github.com/OthmanAdi/planning-with-files
  - `dotai`：https://github.com/udecode/dotai
  - `render-claude-context`：https://github.com/czottmann/render-claude-context
  - Reddit context 管理讨论：https://www.reddit.com/r/ClaudeAI/comments/1rrkv0h/how_are_you_guys_managing_context_in_claude_code/
  - Reddit 文档接入讨论：https://www.reddit.com/r/ClaudeCode/comments/1sbsoch/whats_your_approach_for_giving_claude_code_access/
- 来源类型：synthesized
- 作者或机构：基于官方文档、GitHub 开源仓库与社区讨论整理
- 发布时间：2026-04-05
- 适用主轴：03-Wiki 化、知识库化与 Repo-to-Docs；09-选型对照表；10-工具画像与输入输出速览

## 目的

- 这份底稿不是比较某一个产品强不强。
- 它回答的是一个更基础的问题：**`durable context` 到底是不是已经从“厂商叙事”进入了公开生态的真实工程实践。**

## 核心结论

- `durable context stack` 已经不只是 OpenAI / Anthropic 的产品话术。
- 公开生态里已经同时出现三层同向信号：
  1. **官方能力收敛**：`AGENTS.md`、`.instructions.md`、`CLAUDE.md`、`GEMINI.md`、path-specific rules、repo memory。
  2. **开源抽象层出现**：开始有人围绕这些文件做标准、组合器、迁移器、计划框架、上下文管理器。
  3. **社区高频实践形成**：高频建议不再是“再要更多 context window”，而是把计划、决策、文档、约束写回 repo。

## 这份材料说明了什么

### 1. 多厂商正在收敛到“仓库内说明文件 + 分层上下文”

- GitHub 在 `2025-07-23`、`2025-08-28`、`2025-11-12` 连续补上 `.instructions.md`、`AGENTS.md`、agent-specific instructions，说明 repo-local instruction file 已经进入主流平台能力层。
- GitHub 又在 `2025-11-19` 总结了 `2,500+` 个公开仓库里的 `agents.md`，说明这不是零星试验。
- OpenAI 在 `2025-12-09` 直接给出 `60,000+` 个开源项目和 framework 采用 `AGENTS.md` 的信号。
- Anthropic 把 `CLAUDE.md`、层级加载、`@` 导入、path-specific rules 做成正式文档能力。
- Gemini CLI 也把 `GEMINI.md` 列进官方 repo，并公开讨论 hierarchical `GEMINI.md`。

这说明 repo-local durable context 已经跨 vendor 收敛，不再只是单家生态私有习惯。

### 2. 开源世界已经开始为这些上下文文件做“第二层工程”

- `github/spec-kit` 不是只给 prompt，而是把 `constitution/spec/plan/tasks/research` 做成长期工件。
- `agents-md` 说明社区已经不满足于单一 `AGENTS.md`，开始做可组合、可自动更新的分层 context。
- `agent.md` 试图统一 `.cursorrules / CLAUDE.md / copilot-instructions.md / AGENTS.md` 这一堆碎片格式。
- `planning-with-files` 直接把“Context Window = RAM, Filesystem = Disk”做成高热度开源方法。
- `dotai` 把上下文管理、恢复、阶段流转做成独立工具层。
- `render-claude-context` 说明文件化上下文已经开始跨 agent 迁移，而不是被锁死在单一工具里。

这说明 durable context 已经从“写点文档”进化到了“有工具链和抽象层”的阶段。

### 3. 社区高频实践正在从“大窗口”转向“文件化记忆”

- Reddit 上关于 Claude Code context 的高频解法已经是：
  - `CLAUDE.md`
  - `PLAN.md / TODO.md`
  - repo 内 markdown docs
  - session 分段与 context 恢复
- 另一个高频建议是：先把文档转成 repo 内 markdown，再从 `CLAUDE.md` 引用，而不是先上复杂外部系统。

这说明最自然的落地形态通常不是“完整 wiki 平台”，而是“repo 内 markdown + 路由文件 + 分层文档 + 计划文件”。

## 为什么可信

- 官方层：OpenAI、GitHub、Anthropic、Google/Gemini 都在公开文档里明确支持类似模式。
- 开源层：已经出现了多种围绕 durable context 的抽象与工程化项目。
- 社区层：真实用户讨论已经形成重复出现的工作法，而不是一次性 showcase。

## 对 `rev_spec` 的帮助

- 支撑“知识层增长未必先反映为独立 wiki 产品热度”的判断。
- 支撑“真正增长的单位已从单工具变成 context stack”的判断。
- 有助于把 `wiki` 从“单独产品形态”重新放回“durable context stack 的一种可能实现”。
- 对 brownfield 很关键：说明最小可行路线通常是 `repo map + instructions + docs + plans + validation`，而不是一上来就重平台。

## 需要继续核实的点

- 第三方企业团队的公开复盘还偏少，官方与半官方材料仍占较大比例。
- 还缺少严格的同仓同题公开实验，去量化“只靠导航 / 只靠知识层 / 分层组合”的真实任务差异。
- 这些信号更强地支持“durable context stack 在增长”，但还不能直接推出“独立 wiki 平台一定赢”。

## 对应研究稿

- `rev_spec_study/study_aider_vs_wiki/round2/20-社区与开源采纳证据补强.md`
