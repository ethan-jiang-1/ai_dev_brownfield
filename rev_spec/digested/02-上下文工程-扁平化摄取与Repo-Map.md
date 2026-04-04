# 上下文工程：扁平化摄取与 Repo Map

> **自包含摘要**：把本地仓库变成 LLM 可用输入的 **工具谱系**；为何百万 token 窗口仍不够；**Repo Map** 如何缓解。  
> **来源**：`raw/代码逆向工程与文档恢复研究.md` §2。

---

## 1. 问题：长窗口 ≠ 可塞全仓

即使用 **百万级 token** 模型，**未经裁剪的整仓**仍会导致注意力稀释、成本失控。长文以 **Google Cloud python-docs-samples** 为例：全量可达 **约 5600 万–6900 万 token**（见 raw 注 9），远超窗口物理极限。

## 2. 扁平化摄取工具（对比表）

| 工具 | 机制 | 特点 | 适用场景 |
|------|------|------|----------|
| **repomix** | 单文件 XML/Markdown 打包 | tree-sitter **压缩**、token 计数、.gitignore、Secretlint | 一次性把「全项目」交给 Claude/Gemini 做全局任务 |
| **gitingest** | 远程/URL 解析 | 浏览器改 URL 即用；可有 **MCP** | 快速分析外部仓、轻量代理 |
| **code2prompt / files2prompt** | 结构化摘要 | MCP 集成；基准上较「纯拼接」指令遵循更好 | 复杂逻辑提取、提示词结构优化 |
| **llm-context** | Profile + glob 规则 | 多配置切换包含/排除 | 超大仓、多子模块反复切换上下文 |

（表意来自长文 §2.1；细节与版本以各项目官方为准。）

## 3. Repo Map（Aider 思路）

- **不**默认加载每文件全文，而用解析器生成 **压缩拓扑**：类/函数签名、导出、依赖骨架，**省略实现体**。  
- 作用：导航 + 按需展开文件，**抑制**「捏造不存在的库函数」类幻觉（长文 §2.2，注 7）。

## 4. 与逆向流水线的位置

本段是流水线 **第一阶段（广度）**：没有可控摄取，后续 AST/Wiki/测试/规范都建立在 **不稳的上下文** 上。

## 5. Deep research 补充：广度摄取已出现明显分层

- **Repomix** 的官方定位非常清楚：它是把整仓打成单个 AI-friendly 文件的工具，核心卖点是输出格式、token 计数、遵守 `.gitignore` 与敏感信息检查。它解决的是“如何把仓库整体带进模型”，不是“如何理解仓库结构”。[`../reference/official-repomix-guide.md`](../reference/official-repomix-guide.md)
- **Aider Repo Map** 代表另一条路线：不给模型全量实现，而是先给“文件 + 关键类/函数 + 签名 + 关键定义行”的骨架图，再按需展开。官方文档还明确提到基于依赖图和 token budget 做相关性优化。这比“整仓拼接”更接近结构导航，而不是纯打包。[`../reference/official-aider-repo-map.md`](../reference/official-aider-repo-map.md)
- 从这两类一手材料看，`01` 里的一个大判断可以更明确：**长窗口没有消灭上下文工程，只是把上下文工程从“能不能塞进去”推到了“该塞什么骨架、什么时候展开”**。
- 另一个需要补上的现实点来自 **OpenRepoWiki** README：仓库级 wiki 生成本身也可能轻易消耗 **百万级输入/输出 token**。也就是说，即使目标不是“聊天上下文”而是“自动生成文档”，广度摄取和成本控制问题依然存在。[`../reference/oss-openrepowiki-readme.md`](../reference/oss-openrepowiki-readme.md)
- 后续若继续深挖同类方案，建议把问题从“有哪些工具”改成：它们究竟属于 **整仓打包**、**骨架导航**、**静态分析产物**，还是 **知识库中间层**。这几类常被混在一起讨论，但工程角色并不相同。

---

## 参考文献

Repomix 官网/GitHub、Aider Repo Map 官方文档、gitingest、awesome-mcp-servers、OpenAI community repo packing 列表、Karl Weinmeister 长上下文优化文等 —— 索引见 [09](./09-参考文献合并索引.md)；本轮新增本地证据见 `../reference/official-repomix-guide.md`、`../reference/official-aider-repo-map.md`、`../reference/oss-openrepowiki-readme.md`。
