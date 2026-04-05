# Armin Ronacher — Agentic Coding Things That Didn’t Work

- **原始 URL**：https://lucumr.pocoo.org/2025/7/30/things-that-didnt-work/
- **作者 / 机构**：Armin Ronacher
- **发布日期**：2025-07-30
- **与本研究的关联**：这张卡很适合补 `round3/23` 和 `25`。它不是正式实验，但它有一个很值钱的特点：作者明确写的是“哪些 workflow helper 我试过但没有留下来”，而不是又一篇泛泛成功学总结。这正好对应我们一直缺的“context / automation 结构后来被收紧、删除或降级”的公开信号。

## 文章最值钱的基线规则

作者先给了一个很硬的规则：

- 只自动化自己经常做的事
- 如果做了自动化但后来不再使用，就把它视为 failed automation 并删除

这点非常适合 `round3`，因为它把很多模糊的“这个 workflow 好像有点帮助”压成了工程判断：

- 没有留存下来的 context helper，不该被当作稳定收益

## 哪些东西作者明确试过但没留下

文章里最有价值的是这些失败样本：

### 1. 多个 slash commands 没留下

作者提到一批自己建过但没继续用的命令：

- `/fix-bug`
- `/commit`
- `/add-tests`
- `/fix-nits`
- `/next-todo`

原因并不是“功能不存在”，而是：

- 没有比直接说话和即时补充上下文明显更好
- 很多命令没变成 muscle memory
- 静态 prompt 结构并没有稳定带来更好结果

这里最重要的是 `/fix-bug`：

- 作者专门说它没有明显优于“直接贴 GitHub issue URL，再把自己的修复想法说出来”

这对 `T2` 很有价值，因为它说明：

- 固化过度的 reusable bug-fix prompt，并不天然比任务现场的临时上下文更强

### 2. hooks 没带来预期收益

作者也明确说：

- 自己很努力想把 hooks 用起来
- 但还没看到效率提升

还给出几个非常具体的问题：

- deny 机制在 `yolo mode` 下不好使
- 很难 hook 到真正想插入的时机
- formatters 如果在每次 Edit 后跑，会逼 agent 反复重读文件，浪费上下文

这很适合补我们对 `T4` 和 context hygiene 的理解：

- 不是所有自动化接缝都能稳定变成增益
- 有些还会反过来制造 context tax

### 3. sub-tasks / sub-agents 也不是天然更好

作者说自己常用 task tool 做基本并行和 context isolation；
但对 Anthropic 新出的 agents 体验，结论并不积极：

- 不好用
- 读写混合任务容易失控
- 除了调查类任务外，结果经常不理想
- 与其相信 sub-agents 自动保 context，不如直接开新 session、写 Markdown 文件，甚至换模型

这对 `round3/T4` 很关键，因为它支持：

- continuity 的关键不是“多 agent 自动继承上下文”
- 而是显式 handoff 和 context isolation

## 对 context engineering 的直接批评

文章后段最值钱的判断是：

- context engineering 和 context management 仍然是 major challenges
- agents 经常拉太多或太少数据
- 长会话会忘掉前面的上下文
- 静态 prompts 和 commands 让这件事更难

这个判断和我们 `round3/23` 的 failure taxonomy 几乎同向：

- 长会话漂移
- 工具化结构没有稳定收益
- 静态 helper 会过时或失去使用频率

## 对本研究的意义

- **强支持“回滚/收紧”信号**：这不是理论风险，而是作者明确删除和停用了多种 helper。  
- **支持 `T2`**：固定 bug-fix command 不一定优于任务现场的 issue context + 人类解释。  
- **支持 `T4`**：sub-agent continuity 并不可靠，开新 session + Markdown handoff 可能更稳。  
- **支持 `H6`**：收益未必来自预制 context 结构；很多时候是靠开发者自己持续补充清晰说明。  

## 不能过度解读的边界

- 这是个人经验复盘，不是受控评测。
- 作者的工作方式偏个人和高自主度，不一定代表团队环境。
- 但它非常适合补“哪些东西没有留下来”这一类公开证据缺口。
