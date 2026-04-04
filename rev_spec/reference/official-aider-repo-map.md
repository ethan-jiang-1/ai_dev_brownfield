# Aider Repository Map 官方文档

- 原始链接：https://aider.chat/docs/repomap.html
- 来源类型：official
- 作者或机构：Aider
- 发布时间：未在页面显式标注
- 适用主轴：01-上下文工程与仓库摄取；08-智能体编排与工具分工

## 核心摘录

> "Aider uses a concise map of your whole git repository that includes the most important classes and functions along with their types and call signatures."

> "The LLM can see classes, methods and function signatures from everywhere in the repo."

> "Aider solves this problem by sending just the most relevant portions of the repo map."

> "Aider optimizes the repo map by selecting the most important parts of the codebase which will fit into the active token budget."

## 这份材料说明了什么

- Repo Map 不是全文塞仓，而是把全仓压成“符号骨架图”。
- 官方明确把它描述为：文件列表 + 关键符号 + 定义关键行，而不是完整实现体。
- 它的目标是让模型先知道“仓库里有什么”和“应该去看哪里”，再按需展开。
- Aider 还明确提到基于依赖图做相关性排序，这为“骨架导航优于纯拼接”提供了更强的一手支撑。

## 为什么可信

- 官方文档直接解释了 Repo Map 的输入、内容和优化思路。
- 对“Repo Map 到底做了什么”这种机制性问题，属于一手说明。

## 对 `rev_spec` 的帮助

- 可以把 `01` 中“长上下文并不替代切片与选择性展开”写得更扎实。
- 也能支持 `08` 中“为何 Aider 更适合局部精修而不是无约束全仓漫游”的论述。

## 需要继续核实的点

- 图排序算法的具体细节与效果基准。
- 在不同仓库规模、不同语言栈上的稳定性差异。
