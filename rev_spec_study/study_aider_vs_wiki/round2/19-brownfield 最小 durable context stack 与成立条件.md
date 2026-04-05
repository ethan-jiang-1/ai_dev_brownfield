# brownfield 最小 durable context stack 与成立条件

> 状态：已产出
> 轮次：第二轮
> 目的：把第二轮研究从“有说服力的研究判断”压成“在 brownfield 里什么时候成立、什么时候不成立、最小该怎么做”的工程结论

## 一、先给结论

我的当前判断不是：

- 所有 brownfield 团队都该先上完整 wiki 平台

而是：

- 如果你的工作开始跨会话、跨人、跨 agent、跨周持续推进，那么只靠 `repo map / search / prompt` 已经不够，必须建设 durable context

但 durable context 的最小有效形态，通常不是重平台。  
更常见、也更可行的起点是：

1. `precision navigation`
2. 短的项目级 instructions file
3. 模块化的 repo-local docs / runbooks / specs
4. task plans / session summaries / memory
5. tests / lint / citations / freshness validation

也就是：

- `最小 durable context stack` 先成立
- 完整 wiki 平台再视条件升级

## 二、这套判断在什么条件下成立

### 条件 1：代码库会被反复进入，而不是一次性看完就走

只要同一个系统会被：

- 多次修 bug
- 多轮重构
- 多人接力
- 多个 agent 分段处理

那么“每次都重新理解”的成本会持续累积。  
这时 durable context 的收益会越来越高。

### 条件 2：存在明显的跨会话损耗

如果任务经常出现这些现象：

- 中断后回来要重新找上下文
- 另一个人接手时要重新讲一遍
- agent 开新线程后又从零扫仓

那就说明问题已经不只是“找文件慢”，而是“上下文没有外化”。  
此时知识层开始有硬价值。

### 条件 3：关键知识并不完全写在代码里

一旦系统里存在下面这些信息：

- 业务约束
- 历史折中
- 特殊命名约定
- 依赖关系雷区
- 哪些文件必须一起改

而这些东西又难以仅凭代码直接推断，那么单靠 repo map 不够。  
必须有：

- instructions
- runbooks
- specs
- architecture notes

### 条件 4：团队愿意让知识跟着代码一起演化

真正有效的 durable context，必须满足：

- 跟代码一起放
- 跟版本一起走
- 任务完成后会更新

如果团队没有这个维护纪律，再好的 wiki 或 docs 都会迅速陈旧化。

### 条件 5：有验证手段抑制陈旧化

只要 durable context 会被 agent 读，它就不能是“纯信仰资产”。  
它至少要有一部分验证机制，例如：

- 代码链接
- citations
- tests
- branch-level validation
- 定期删除 stale memory

没有验证层，知识层很容易从资产变成污染源。

## 三、什么时候它不成立，或者暂时不值得做重

### 情况 1：任务非常短、非常局部、一次性

如果任务只是：

- 明确文件里的局部 bug
- 已知路径的小修
- 一次性脚本改动

那么 `repo map + search + diff` 往往已经足够。  
这时硬上 knowledge layer，收益未必覆盖维护成本。

### 情况 2：团队没有维护回路

如果现实是：

- 没人愿意更新文档
- 任务结束后没有总结
- 没有任何 freshness 检查

那知识层很快就会失真。  
在这种情况下，重文档形态甚至可能比没有文档更危险。

### 情况 3：把 durable context 误做成“一份超大总说明书”

这是目前最容易踩的坑。

OpenAI `Harness engineering` 已经把这个坑讲得很清楚：

- 一份超大 `AGENTS.md` 会挤占上下文
- 容易让 agent抓不到重点
- 更容易迅速腐烂

所以 durable context 成立，不等于“说明文档越大越好”。  
相反，它更依赖：

- 短入口
- 分层文档
- 路径作用域
- 动态加载

### 情况 4：你真正缺的是导航，不是记忆

有些问题看起来像“系统理解难”，本质其实只是：

- 文件太多
- 依赖太乱
- 入口找不到

这时先补 `precision navigation` 比先建 wiki 更有效。  
如果连导航层都没打通，知识层往往会变成空转。

## 四、最小 durable context stack 应该长什么样

我建议把它压成五层。

### 第 1 层：导航层

目标：

- 快速定位相关代码，降低全仓扫描成本

典型形态：

- `repo map`
- tree / symbol map
- grep / semantic search
- diff / blame / recent history

这一层回答的是：

- 去哪里看

### 第 2 层：共享指令层

目标：

- 把项目共识、关键约束、常用命令外化成短入口

典型形态：

- `AGENTS.md`
- `CLAUDE.md`
- `copilot-instructions.md`

这一层回答的是：

- 进入项目后先遵守什么

### 第 3 层：模块化知识层

目标：

- 把代码难以直接表达的系统知识沉淀下来

典型形态：

- `docs/architecture/*.md`
- runbooks
- troubleshooting guides
- domain specs
- path-specific rules

这一层回答的是：

- 这个系统为什么长这样
- 哪些隐性规则不能踩

### 第 4 层：任务记忆层

目标：

- 把一次任务的中间理解沉淀成下一次任务可复用的资产

典型形态：

- execution plans
- session summaries
- auto memory
- progress logs

这一层回答的是：

- 我们上次已经理解到了哪里

### 第 5 层：验证层

目标：

- 抑制错误知识扩散

典型形态：

- tests
- lint
- citations
- freshness checks
- stale memory eviction

这一层回答的是：

- 这些知识现在还是真的吗

## 五、什么时候需要从“最小 stack”升级到完整 wiki 平台

下面这些条件越多，越值得考虑完整 wiki / code knowledge product：

- 仓库非常大，且存在大量新成员 onboarding
- 需要 architecture / class / sequence diagrams 这类自动可视化
- 有多个团队长期共享同一套 legacy/internal codebase
- 原始作者离开，隐性知识流失严重
- 代码和业务映射复杂，普通 runbook 已经不够
- 希望让“理解代码”和“跳到代码”在同一界面里连续发生

这时 Google `Code Wiki` 这类产品形态会开始变得有说服力。

## 六、什么时候不必急着上完整 wiki

下面这些条件下，通常先做轻量 durable context 更划算：

- 团队小，沟通链路短
- 主要痛点还是快速定位和局部修补
- 代码还在剧烈变化，沉淀层容易频繁作废
- 还没有建立持续更新和验证纪律

这时更现实的组合往往是：

- `repo map + AGENTS/CLAUDE + runbooks + plans + validation`

而不是直接上重平台。

## 七、把它翻译成一句可执行建议

如果只保留一句给 brownfield 的建议，我会写成：

> 先把 `precision navigation` 做好，但不要停在那里；  
> 一旦任务开始跨会话和跨人复用，就立刻建设最小 `durable context stack`。  
> 先做 repo-local、版本化、可验证、可更新的轻量知识层；  
> 只有在大仓、多团队、legacy onboarding 和可视化理解压力都很高时，再考虑完整 wiki 平台。

## 八、来源

- OpenAI, `Harness engineering`
  https://openai.com/index/harness-engineering/
- OpenAI, `How OpenAI uses Codex`
  https://openai.com/business/guides-and-resources/how-openai-uses-codex/
- Anthropic PDF, `How Anthropic teams use Claude Code`
  https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf
- Anthropic Claude Code Docs, `How Claude remembers your project`
  https://code.claude.com/docs/en/memory
- GitHub Docs, `Copilot Memory` and repository instructions
  https://docs.github.com/en/copilot/concepts/agents/copilot-memory
  https://docs.github.com/fr/enterprise-cloud@latest/copilot/how-tos/configure-custom-instructions/add-repository-instructions
- Google Developers Blog, `Introducing Code Wiki`
  https://developers.googleblog.com/introducing-code-wiki-accelerating-your-code-understanding/
- Aider FAQ
  https://aider.chat/docs/faq.html
