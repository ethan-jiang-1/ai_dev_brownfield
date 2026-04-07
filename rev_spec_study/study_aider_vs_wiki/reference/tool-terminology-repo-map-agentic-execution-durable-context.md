# 术语卡：repo map / agentic execution / durable context

- 记录日期：`2026-04-06`
- 用途：给 `round2` 里几个容易突然冒出来的词补“外部出处 + 我们自己的用法边界”
- 先说结论：
  - `durable context stack` 不是我查到的成熟统一官方品类名，更像是我们基于 `2025-2026` 官方做法总结出来的研究归纳词。
  - 公开世界里真正有明确产品或官方表述支撑的，是：
    `repo map`、`CLAUDE.md / AGENTS.md / instructions`、`agent mode / coding agent`、`plans / docs / memory / validation` 这些构件。
  - 所以在正文里，`durable context stack` 最好明确写成“研究归纳词”，不要写得像业界人人默认都这么叫。

## 1. `repo map` 这个词从哪来

### 来源

- Aider 官方文档：
  https://aider.chat/docs/repomap.html

### 与我们研究最相关的内容

- Aider 把 `repository map` 讲得很明确：
  它是对整个 git repo 的“精简骨架图”，包含关键 classes、functions、types、call signatures。
- 它的作用不是代替全部代码阅读，而是：
  - 先让模型知道仓库里有什么
  - 再帮助模型决定下一步应该看哪些具体文件
  - 在 token 预算有限时，只挑最相关的骨架部分送进去

### 这对我们的意义

- `repo map` 不是我们自己发明的词。
- 但 `precision navigation` 是我们的抽象说法，用来概括：
  `repo map + search + symbol jump + local expansion`
  这一整层“先定位、再展开”的方法。

### 使用边界

- 这张卡主要用于解释术语，不适合拿来证明 `2025-2026` 的市场热度迁移。
- 它说明的是：
  为什么 `repo map` 在上一阶段会成为高价值能力。

## 2. `durable context` 这层的外部出处是什么

### 来源 A

- Anthropic Claude Code memory 文档：
  https://docs.anthropic.com/en/docs/claude-code/memory

### 与我们研究最相关的内容

- Anthropic 明说：每次 session 都是新的 context window。
- 跨 session 保留知识，靠的是两类机制：
  - `CLAUDE.md` files
  - auto memory
- `CLAUDE.md` 可以按项目、用户、本地多层放置，并且会按目录层级加载。
- 文档还明确建议：
  - 指令要 concise
  - 文件不要过大
  - 大项目应拆分，而不是把所有规则堆进一个大文件

### 这对我们的意义

- 它说明“持久上下文”在官方产品里已经不是抽象概念，而是明确的 repo / user / local 文件机制。
- 它也说明 `durable` 的核心含义不是“文档很多”，而是：
  能跨 session 持续生效。

## 3. 为什么我们说它不是单一 `wiki`，而更像 `stack`

### 来源 B

- OpenAI Harness Engineering：
  https://openai.com/index/harness-engineering/

### 与我们研究最相关的内容

- OpenAI 公开写得很清楚：
  一个“大而全的 `AGENTS.md`”会失败。
- 他们后来的做法不是把所有知识塞进一个 instruction file，而是：
  - 短 `AGENTS.md` 当目录
  - `docs/` 当 system of record
  - `PLANS` 当 first-class artifacts
  - 再配机械化的 validation / freshness / cross-link 检查

### 这对我们的意义

- 这正是我们把题目从“独立 wiki 产品”升级成 `durable context stack` 的直接依据之一。
- 因为真实长出来的，不是单一知识页，而是：
  `AGENTS.md + docs + plans + validation`
  这种多层工件协同。

### 重要边界

- “`durable context stack`”这个具体短语，不是 OpenAI 官方在这里发明或定义的。
- 这是我们根据它展示出来的结构做的归纳。

## 4. `agentic execution` 外部世界到底在说什么

### 来源 C

- GitHub Copilot Agent mode changelog：
  https://github.blog/changelog/2025-05-13-agent-mode-mcp-and-next-edit-suggestions-come-to-github-copilot-in-visual-studio-17-14/

### 与我们研究最相关的内容

- GitHub 对 `agent mode` 的描述不是“回答更聪明”，而是：
  - 自动识别并修复错误
  - 建议终端命令
  - 分析运行时报错
  - 迭代执行直到完成 prompt

### 这对我们的意义

- 这很接近我们文里的 `agentic execution`：
  agent 不只是解释，而是真的持续推进任务。
- 所以我们文里写“`2025-2026` 新增注意力先被 `agentic execution` 截流”，并不是空口造词，而是在总结这类产品形态的上升。

## 5. `repo-local` 这层为什么成立

### 来源 D

- GitHub Copilot coding agent 支持 `AGENTS.md`：
  https://github.blog/changelog/2025-08-28-copilot-coding-agent-now-supports-agents-md-custom-instructions/

### 与我们研究最相关的内容

- GitHub 已经明确支持：
  - 根目录 `AGENTS.md`
  - 嵌套 `AGENTS.md`
  - `.instructions.md`
  - `CLAUDE.md`
  - `GEMINI.md`

### 这对我们的意义

- `repo-local` 不是我们自说自话的偏好，而是已经被多家工具产品化的约定方向。
- 也就是说，真实世界正在收敛到：
  - 文件放在仓库里
  - 跟代码一起版本化
  - 按目录和路径生效

## 6. 所以 `durable context stack` 在我们研究里到底是什么意思

这是我们基于上面几类来源做的归纳，不是某一家的原话：

- `repo map` 解决的是：
  去哪里看
- `knowledge layer` 解决的是：
  为什么这里要这样做、哪些知识不在代码里
- `agentic execution` 解决的是：
  agent 能不能自己把长任务持续推进下去
- `durable context stack` 解决的是：
  怎样把 instructions、docs、plans、memory、validation 写成可跨会话复用的仓库内工件

所以我们在 `round2` 里把问题从 `wiki` 升级成 `durable context stack`，不是为了说大词，  
而是因为 `2025-2026` 真正增长中的单元，已经不再只是一个独立 `wiki` 产品。

## 7. 写作提醒

后面如果正文里再出现这些词，最好遵守这三个写法：

1. 第一次出现时，先写中文解释，再写英文术语。
2. `durable context stack` 要明写“这是研究归纳词，不是统一官方品类名”。
3. 只要出现 `precision navigation`，最好顺手补一句：
   它基本就是 `repo map + search + symbol jump + local expansion` 这一层。
