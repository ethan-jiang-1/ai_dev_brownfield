# AST 与语义锚点：动态记忆与类型解析

> **自包含摘要**：为何要把 LLM 推理 **锚在 AST** 上；CodeMEM、TreeDiff、Dossier、polyglot_ls 等工具/论文角色。  
> **来源**：合并 `raw/代码逆向工程与文档恢复研究-语义.md` §2 与 `raw/代码逆向工程与文档恢复研究.md` §3.2。

---

## 1. 动机

纯文本输入易 **注意力稀释**；**tree-sitter** 等增量解析提供 **不依赖运行时的具体语法树**，为「确定性剪枝 + 跨文件符号」打底座（长文 §3.2，语义篇 §2）。

## 2. CodeMEM（语义篇）

- **AST 引导**的自适应内存：动态合并/更新代码上下文，保留核心调用链、剔除噪音。  
- **会话级**：AST 级 diff 检测对话中的遗忘与冲突并修正。  
- 声称：CodeIF-Bench / CoderEval **指令遵循约 +12%**，交互轮次 **减 2–3**（语义篇 §2.1；**请以原论文/项目核验**）。

## 3. TreeDiff（语义篇）

- **语法感知**掩码：在 AST 子树上做破坏/重建，而非随机 token 掩码，以利 **长距离句法依赖** 与语法正确恢复（语义篇 §2.2）。

## 4. Dossier（两文共通）

- 基于 tree-sitter 的多语言 CLI；**不调用 TS/Python 编译器**即可做 **返回类型追溯** 等，输出结构化 JSON 供下游 LLM/文档（语义篇 §2.2；长文 §3.2）。

## 5. 其他长文列举（检索用关键词）

- **polyglot_ls**：LLM + tree-sitter 的 LSP 向精确切片。  
- **ast-visualizer** 等：复杂度、依赖、热点提取。  
- **ContextGem**：从文档/结构抽业务洞察。  
- **用户故事逆向**（arXiv:2509.19587）：轻量模型 + 提示从 C++ 恢复 user story，**F1≈0.8** 级结果（长文 §3.2，待复核）。

## 6. Deep research 补充：这一层最硬的证据先落在底座与新路线

- **tree-sitter** 的官方定位是“增量解析库 + 具体语法树生成器”，强调可增量更新、对语法错误有韧性、可嵌入任意应用。也就是说，它首先解决的是“稳定拿到结构化代码表示”，而不是直接给出高层业务语义。[`../reference/official-tree-sitter-introduction.md`](../reference/official-tree-sitter-introduction.md)
- **Codemem** 代表了 AST 之后继续往上的一条路线：把代码理解沉淀为可查询知识图谱，并可叠加 SCIP 交叉引用、时序记忆、blast radius 分析。这类工具的重点已经不是单次 prompt 辅助，而是跨会话持续记忆。[`../reference/oss-codemem-readme.md`](../reference/oss-codemem-readme.md)
- **TreeDiff** 的一手论文可以确认其主问题是“AST-guided masking / diffusion code generation”，即利用 AST 子树做更语法感知的腐化与重建。这更偏生成模型训练方法，而不是仓库级逆向恢复产品，因此在本文脉络里应被归到“方法学启发”，不是可直接落地的仓库理解工具。
- 相比之下，`Dossier`、`polyglot_ls` 目前在本轮检索中还缺少足够扎实的 primary source；它们可以保留为线索，但不宜和 tree-sitter / Codemem 这类证据更强的对象写在同一可信度层。
- 因而 `02` 的结构现在更适合分成三层来写：
  1. **基础设施层**：tree-sitter
  2. **图谱/记忆层**：Codemem、SCIP 这类增强方案
  3. **待补证据的方法线索**：TreeDiff、Dossier、polyglot_ls、ContextGem 等
- 这样写能避免把“成熟基础设施”“新兴工程实现”“论文级方法线索”混成一个平面列表。

---

## 参考文献

tree-sitter 官网、CodeMEM README、TreeDiff arXiv、Dossier Reddit 线索、polyglot_ls GitHub —— 其中后两者证据仍偏弱；通用索引见 [09](./09-参考文献合并索引.md)，本轮新增本地证据见 `../reference/official-tree-sitter-introduction.md`、`../reference/oss-codemem-readme.md`。
