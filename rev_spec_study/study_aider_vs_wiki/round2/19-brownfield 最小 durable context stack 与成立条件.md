# 老系统什么时候该开始建 durable context

> 状态：已重写（可读性调整）
> 轮次：第二轮
> 目的：把 `round2` 的研究判断翻译成 `brownfield` 场景下可直接执行的工程建议

> 如果你只想知道一句话：对 `brownfield`，最现实的路线不是直接上重平台，而是先把最小 durable context stack 做顺，再按条件升级。
> 读完这篇建议继续：
> 看主判断回 [`11-强论点版总稿.md`](11-强论点版总稿.md)；
> 看任务级验证去 [`13-同仓同题实验设计.md`](13-同仓同题实验设计.md)；
> 看时间顺序去 [`17-时间轴迁移证据链.md`](17-时间轴迁移证据链.md)。

## 这份文稿是做什么的

前面的文稿主要回答的是：

- 为什么问题已经不该只写成 `Aider vs Wiki`
- 为什么真正增长中的更像 `durable context stack`

但对工程团队来说，更实际的问题是：

- 我到底什么时候该开始建 durable context
- 是先做最小组合，还是直接上重平台
- 什么情况下其实只做导航就够

这份文稿就是专门回答这三个问题。

## 先补一句当前口径

这篇保留了 `round2` 当时的写法，所以标题里仍然用 `durable context stack`。
但在当前统一口径里，它更准确对应的是：

- `repository-scoped durable context for coding agents`

其中：

- `durable context stack` 强调的是“多层协同”
- `repo-local` 强调的是“物理上跟代码一起版本化的文件性子集”
- 当前总称则覆盖 repo 内文件，也覆盖 repository-scoped memory、validation 等仓库范围机制

## 先解释这里的 durable context 是什么

这里说的 `durable context`，不是“再多写点文档”。  
它更接近：

- 把原本只活在会话里的规则、理解和任务状态
- 写成能跨会话、跨人、跨 agent 继续复用的仓库内工件

之所以叫 `stack`，是因为它通常不是一份 `wiki` 或一份 `AGENTS.md` 就能解决，而是几层东西一起工作：

| 层 | 最小形态 | 它解决什么 |
|---|---|---|
| 导航层 | `repo map / search / diff` | 先知道去哪里看 |
| 约束层 | 短的 instructions file | 先把硬规则说清 |
| 知识层 | docs / runbooks / specs | 把不在代码里的事实写下来 |
| 任务层 | plans / session summaries / memory | 让上下文能跨会话续接 |
| 验证层 | tests / lint / citations / freshness checks | 防止知识陈旧或执行跑偏 |

所以这篇说“先做最小 durable context stack”，不是让团队一上来堆平台，  
而是先把上面这几层里最小但能闭环的部分补齐。

## 先说最重要的结论

对 `brownfield`，更合理的判断不是：

- 所有团队都该先上完整 wiki 平台

而是：

- 一旦工作开始跨会话、跨人、跨 agent、跨周持续推进，只靠 `repo map / search / prompt` 就已经不够了，必须开始建设 durable context

但这个 durable context 的起点，通常不是重平台。  
更常见、也更可行的起点是：

1. `precision navigation`
2. 短的项目级 instructions file
3. 模块化的 repo-local docs / runbooks / specs
4. task plans / session summaries / memory
5. tests / lint / citations / freshness checks

也就是：

- `最小 durable context stack` 先成立
- 完整 wiki / 平台层再视条件升级

如果换成当前统一口径，也可以理解成：

- 先做最小可行的 `repository-scoped durable context for coding agents`
- 再视条件升级到更重的平台层

## 先用一张表看判断路径

| 你的情况 | 先做什么 | 不要急着做什么 |
|---|---|---|
| 只是一次性、局部、短任务 | 先做 `precision navigation` | 不要先堆重文档或平台 |
| 任务会反复进入、跨会话、跨人接力 | 先补最小 durable context | 不要再靠口头和会话记忆硬撑 |
| 关键知识不在代码里 | 补 repo-local docs / runbooks / specs | 不要只靠搜索和猜隐性规则 |
| 测试和验证很弱 | 先补验证层 | 不要先加厚知识层 |
| 多团队共享、onboarding 高频、系统很大 | 先把轻量 stack 做顺，再考虑平台 | 不要一步跳到完整 wiki / 平台 |

## 再看最短决策图

```mermaid
flowchart TD
  A["开始"] --> B{"只是一次性 / 局部任务?"}
  B -- 是 --> N0["先做 navigation<br/>repo map / search / diff"]
  B -- 否 --> C{"会反复进入 / 跨会话 / 跨人吗?"}
  C -- 否 --> D{"关键知识不在代码里吗?"}
  C -- 是 --> S1["补最小 durable context<br/>plan / summary / repo-local docs"]
  D -- 否 --> N1["先补导航，不急着上重知识层"]
  D -- 是 --> E{"团队能维护并验证吗?"}
  E -- 否 --> V["先补维护回路和验证层"]
  E -- 是 --> S2["最小 durable context stack 成立"]
  S2 --> F{"多团队共享 / onboarding 高频 / 可视化压力高?"}
  F -- 否 --> Stay["先停在轻量 stack"]
  F -- 是 --> S3["再考虑完整 wiki / 平台层"]
```

## 一、先用五个问题判断你需不需要它

如果下面五个问题里，你有三条以上明确回答“是”，那就已经不太适合只靠导航层了。

### 问题 1

- 这个代码库会被反复进入，而不是一次性看完就走吗

比如：

- 多次修 bug
- 多轮重构
- 多人接力
- 多个 agent 分段处理

### 问题 2

- 任务经常中断，回来后要重新找上下文吗

比如：

- 开新会话后又从零扫仓
- 另一个人接手时要重新讲一遍
- agent 开新线程后又重走同样理解路径

### 问题 3

- 关键知识是不是并不完全写在代码里

比如：

- 业务约束
- 历史折中
- 特殊命名约定
- 依赖关系雷区
- 哪些文件必须一起改

### 问题 4

- 团队愿不愿意让知识跟着代码一起演化

也就是：

- 能不能写回 repo
- 任务结束后会不会更新
- 有没有人负责维护

### 问题 5

- 有没有验证手段抑制知识陈旧化

比如：

- 测试
- lint
- citations
- branch-level validation
- freshness checks

如果前三条成立、后两条也至少不弱，那 durable context 开始有硬价值。

## 二、什么时候它最容易成立

### 情况 1：代码库会被反复进入

只要同一个系统会被反复进入，“每次都重新理解”的成本就会累积。  
这时 durable context 的收益不是一次性的，而是复利型的。

### 情况 2：存在明显的跨会话损耗

如果团队已经出现：

- 中断后回来要重新找上下文
- 另一个人接手时要重新讲一遍
- agent 开新线程后又从零扫仓

那问题已经不只是“找文件慢”，而是“上下文没有外化”。

### 情况 3：关键知识不在代码里

一旦系统里有很多代码难以直接表达的事实，单靠 `repo map` 就不够。  
必须开始补：

- instructions
- runbooks
- specs
- architecture notes

### 情况 4：团队愿意维护

真正有效的 durable context 必须满足：

- 跟代码一起放
- 跟版本一起走
- 跟任务一起更新

如果团队没有维护纪律，再好的 wiki 或 docs 也会迅速陈旧化。

### 情况 5：有验证层兜底

只要 durable context 会被 agent 读，它就不能是“纯信仰资产”。  
它至少要有一部分验证机制，防止错误知识扩散。

## 三、什么时候别急着投重

### 情况 1：任务非常短、非常局部、一次性

如果任务只是：

- 明确文件里的局部 bug
- 已知路径的小修
- 一次性脚本改动

那 `repo map + search + diff` 往往就够了。  
这时先上知识层，维护成本未必覆盖收益。

### 情况 2：团队没有维护回路

如果现实是：

- 没人愿意更新文档
- 任务结束后没有总结
- 没有任何 freshness 检查

那知识层很快会失真。  
在这种情况下，重文档形态甚至可能比没有文档更危险。

### 情况 3：把 durable context 做成一份超大总说明书

这是一类最常见、也最容易误以为“自己在做对事”的错误。

大文件的问题是：

- 挤占上下文
- 让 agent 抓不到重点
- 作用域控制差
- 更容易快速腐烂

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
如果连导航层都没打通，知识层往往会空转。

## 四、最小 durable context stack 应该长什么样

这一层最适合被理解成五层，而不是“要不要上 wiki”的二选一问题。

### 第 1 层：导航层

回答的问题是：

- 去哪里看

典型形态：

- `repo map`
- tree / symbol map
- grep / semantic search
- diff / blame / recent history

### 第 2 层：共享指令层

回答的问题是：

- 进入项目后先遵守什么

典型形态：

- `AGENTS.md`
- `CLAUDE.md`
- `copilot-instructions.md`

### 第 3 层：模块化知识层

回答的问题是：

- 这个系统为什么长这样
- 哪些隐性规则不能踩

典型形态：

- `docs/architecture/*.md`
- runbooks
- troubleshooting guides
- domain specs
- path-specific rules

### 第 4 层：任务记忆层

回答的问题是：

- 我们上次已经理解到了哪里

典型形态：

- execution plans
- session summaries
- progress logs
- task memory

### 第 5 层：验证层

回答的问题是：

- 这些知识现在还是真的吗

典型形态：

- tests
- lint
- citations
- freshness checks
- stale memory eviction

## 五、什么时候才考虑从“最小 stack”升级到完整 wiki / 平台

下面这些条件越多，越值得认真考虑完整 wiki / code knowledge product：

- 仓库非常大，而且 onboarding 高频
- 需要 architecture / class / sequence diagrams 这类自动可视化
- 多个团队长期共享同一套 legacy / internal codebase
- 原始作者离开，隐性知识流失严重
- 代码和业务映射复杂，普通 runbook 已经不够

更直白地说：

- 先把最小 stack 做顺
- 再决定要不要上重平台

而不是反过来。

## 六、什么时候通常先停在轻量方案更划算

下面这些条件下，通常先做轻量 durable context 更现实：

- 团队小，沟通链路短
- 主要痛点还是快速定位和局部修补
- 代码还在剧烈变化，沉淀层容易频繁作废
- 还没有建立持续更新和验证纪律

这时更现实的组合往往是：

- `repo map + AGENTS/CLAUDE + runbooks + plans + validation`

而不是直接上重平台。

## 七、如果只保留一句建议

> 先把 `precision navigation` 做好，但不要停在那里。  
> 一旦任务开始跨会话和跨人复用，就立刻建设最小 `durable context stack`。  
> 先做 repo-local、版本化、可验证、可更新的轻量知识层；  
> 只有在大仓、多团队、legacy onboarding 和可视化理解压力都很高时，再考虑完整 wiki / 平台层。

## 八、来源

- OpenAI, `Harness engineering`
- OpenAI, `How OpenAI uses Codex`
- Anthropic, `How Anthropic teams use Claude Code`
- Anthropic Claude Code Docs, `How Claude remembers your project`
- GitHub Docs, `Copilot Memory` and repository instructions
- Google Developers Blog, `Introducing Code Wiki`
- Aider FAQ
