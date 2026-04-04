# AST 与语义锚点深挖

> **自包含深挖**：对应 `digested/03-AST与语义锚点-动态记忆与类型解析.md`。本篇聚焦：**为什么在仓库摄取之后，还需要 AST 和语义锚点**——纯文本上下文和结构化代码表示的本质差异，tree-sitter 作为基础设施的边界，以及 CodeMEM/SCIP 代表的"图谱化记忆"这一更深层次的路线。同时显式区分三个层级的证据强度，避免把实验性论文方法与成熟工程工具混写。
>
> 配套阅读：如果你现在更关心“**结构理解这一层该不该上、该先上哪种底座**”，直接跳 [`09-选型对照表与决策矩阵.md` 的 3.1 小节](./09-选型对照表与决策矩阵.md#context-and-structure)。如果你对 `tree-sitter`、`CodeMEM` 这些名字还不熟，配合看 [`10-工具画像与输入输出速览.md`](./10-工具画像与输入输出速览.md#tree-sitter)。本篇里出现但未进入 `10` 的 `Dossier`、`polyglot_ls`，仍按待验证线索处理。

---

## 一、问题定义：从"能看见"到"能理解结构"

### 1.1 摄取层的残留问题

第一段（上下文工程）解决了"能看见代码"的问题，但在遗留系统中，"看见文字"和"理解结构"之间有一条鸿沟。

典型场景：一个 Java 支付服务有 300 个类。repomix 把所有 Java 文件打包成一个大文本，交给 LLM。LLM 能读到每个方法的代码，但它**看不见**：
- `PaymentProcessor` 被 47 个其他类引用
- `LegacyValidator` 是一个带状态的单例，不能并发调用
- `AuditLogger` 在事务提交后必须调用，否则违反合规要求

这些结构信息藏在调用图、继承链、依赖关系中——纯文本没有这些信息，AST 和依赖图才有。

### 1.2 AST 解决的是哪类问题

AST（抽象语法树）和 CST（具体语法树）提供的不是"更多代码"，而是**代码的结构表示**：

| 问题类型 | 纯文本能否解决 | AST/依赖图能否解决 |
|---------|--------------|------------------|
| 函数 A 在哪个文件里 | 可以（grep） | 可以 |
| 函数 A 被哪些函数调用 | 困难（需要分析文本） | 直接（调用图） |
| 类 B 有哪些子类 | 困难 | 直接（继承图） |
| 修改方法 C 会影响哪些路径 | 几乎不可能 | 可以（blast radius 分析） |
| 找出所有没有测试的公共方法 | 困难 | 可以（AST + 测试覆盖率交叉） |

对遗留系统改动来说，**blast radius 分析**（改动影响范围）是最有价值的能力——在没有测试保护的情况下，知道"改这里会影响什么"是唯一的预防性手段。

---

## 二、基础设施层：tree-sitter

### 2.1 tree-sitter 是什么，不是什么

tree-sitter 的官方定位：

> "Tree-sitter is a parser generator tool and an incremental parsing library. It can build a concrete syntax tree for a source file and efficiently update the syntax tree as the source file is edited."
> "Fast enough to parse on every keystroke in a text editor. Robust enough to provide useful results even in the presence of syntax errors."

关键特征：
- **输出的是具体语法树（CST）**，包含每个 token 的位置信息，不是抽象语法树（AST）——但实践中常被称为 AST，因为它足够结构化
- **增量更新**：不是每次改动都完整重解析，而是只更新变化的部分。这对频繁编辑的大仓是重要的性能保证
- **对语法错误有韧性**：遗留代码可能有不完整的 shebang、注释掉的半段代码、奇怪的宏展开——tree-sitter 在这种情况下仍能给出有用的结构输出
- **可嵌入任意应用**：不是独立工具，而是一个库——VS Code、Neovim、GitHub Linguist 都用它来理解代码

> 参见：[official-tree-sitter-introduction.md](../reference/official-tree-sitter-introduction.md)

### 2.2 tree-sitter 不解决的问题

tree-sitter 是**语法层**工具，不是**语义层**工具。它能告诉你"这里有一个函数调用"，但不能告诉你"这个函数调用会失败" 或"调用这个函数会触发哪些副作用"。

具体局限：
- **无类型推断**：知道有一个变量 `x`，但不知道 `x` 的具体类型（需要类型系统）
- **无跨文件语义**：知道调用了 `foo()`，但不知道 `foo` 最终解析到哪个实现（需要符号解析）
- **无运行时行为**：不知道某个分支在生产中是否被执行（需要运行时分析或测试覆盖数据）

这些局限说明：tree-sitter 提供底座，但不是终点。

### 2.3 在遗留系统逆向中的角色

tree-sitter 在遗留系统逆向中的实际价值是**解锁后续工具**：

```
tree-sitter（CST 底座）
      │
      ├─ 符号抽取 → 函数/类/导出名单（支持 Repo Map）
      ├─ 结构切片 → 精准定位函数体、类体（支持 repomix 压缩）
      ├─ 依赖图构建 → 调用关系、导入关系（支持 CodeMEM/SCIP）
      └─ 查询接口 → 自定义 s-expression 查询（支持 Dossier 等工具）
```

它本身不直接产出"可读文档"，但没有它，上层工具就缺乏可靠的代码结构基础。

### 2.4 多语言支持的现实

tree-sitter 有官方和社区维护的语言 grammar：
- **主流语言**：Java、Python、TypeScript、JavaScript、Go、Rust、C/C++、C#——语法覆盖完整，稳定
- **遗留语言**：COBOL、PL/SQL、ABAP——grammar 存在但通常由社区维护，质量和覆盖率不保证
- **配置文件**：JSON、YAML、TOML、SQL——有 grammar，但语义信息有限

**对真实遗留系统的含义**：如果系统主体是 COBOL 或 PL/SQL，tree-sitter 提供的骨架质量会下降，后续依赖骨架的工具也会受影响。这是"AST 路线"在某些遗留系统上的硬性局限。

---

## 三、图谱/记忆层：CodeMEM 与 SCIP

### 3.1 从 CST 到知识图谱

tree-sitter 给了结构表示，但它不解决**跨会话记忆**问题。一个典型的遗留系统探索场景：

- 第一次对话：理解了 `PaymentService` 的主流程
- 第二次对话：理解了 `AuditLogger` 的接口
- 第三次对话：需要修改 `PaymentService`，但 LLM 不记得第二次对话里发现的 `AuditLogger` 合规约束

这就是为什么"知识图谱 + 跨会话记忆"是 AST 之上的下一层需求。

### 3.2 CodeMEM：跨会话结构记忆

CodeMEM 的核心主张：
> "Codemem stores what your AI assistant discovers -- files read, symbols searched, edits made -- so repositories don't need re-exploring across sessions."
> "The assistant needs a knowledge graph -- not more text."

工作机制：
1. `codemem analyze` 用 tree-sitter 索引代码库，生成 CST
2. 叠加 **SCIP**（Semantic Code Intelligence Protocol）的交叉引用——获得跨文件的"谁调用了谁"
3. 把每次会话中发现的内容（读了哪些文件、找到了哪些符号、做了哪些修改）写入知识图谱
4. 后续会话可以查询图谱，而不是重新探索仓库

> 参见：[oss-codemem-readme.md](../reference/oss-codemem-readme.md)

**blast radius 分析**：CodeMEM 还明确提到分析"修改某个函数会影响哪些调用路径"——这对遗留系统改动前的风险评估是关键能力。

**可信度说明**：CodeMEM 的 README 是自我描述，带有宣传色彩。效果数字（如声称的 +12% 指令遵循率）来自 digested 文件中引用的 CodeIF-Bench / CoderEval 基准，**需要以原论文/项目核验**，本篇不将其作为确定事实引用。

### 3.3 SCIP：语义级交叉引用

SCIP（Semantic Code Intelligence Protocol）是 Sourcegraph 推动的标准，用于表示跨文件的符号引用关系。与 tree-sitter 的 CST 不同，SCIP 提供：

- **定义到引用的双向映射**：从任意符号定义跳转到所有引用，反向亦然
- **语言无关的标准格式**：不依赖具体编译器，可跨语言工作
- **工具生态**：支持 SCIP 的语言有专用的 indexer（如 `scip-java`、`scip-python`）

CodeMEM 使用 SCIP 作为其图谱的交叉引用数据来源，表明这两个工具是互补的：tree-sitter 提供语法层（什么结构存在），SCIP 提供语义层（这些结构如何互相引用）。

**局限**：SCIP indexer 需要编译或运行语言特定的分析工具，对一些遗留系统（如古董 Java 版本、COBOL）可能无法直接运行。

---

## 四、待验证线索层（显式降格）

以下工具和方法在 digested 系列中被提及，但一手证据目前不足，不应与 tree-sitter / CodeMEM 写在同一可信度层。

### 4.1 TreeDiff

**一手论文存在**，主问题是"AST-guided masking / diffusion code generation"——利用 AST 子树做更语法感知的代码腐化与重建，主要用于代码生成模型的训练方法。

**重新定位**：这更偏生成模型训练方法，而不是仓库级逆向恢复工具。在"代码逆向工程"脉络里，它应被归到"方法学启发"（理解了为什么 AST 比 token 级操作更好），而不是"可直接落地的工具"。

### 4.2 Dossier

描述：基于 tree-sitter 的多语言 CLI，不调用编译器即可做返回类型追溯，输出结构化 JSON 供下游 LLM 使用。

**问题**：目前只找到 Reddit 线索，缺乏官方文档或 GitHub 仓库的充分证据。可保留为"有潜力的工具线索"，但不作为推荐工具写入方案。

### 4.3 polyglot_ls

描述：LLM + tree-sitter 的 LSP 向精准切片。

**问题**：GitHub 线索存在，但同样缺乏足够的使用案例和文档深度。列为待验证线索。

### 4.4 ContextGem

描述：从文档/结构中抽取业务洞察。

**问题**：定位模糊，证据不足。暂不纳入方案。

### 4.5 arXiv:2509.19587（用户故事逆向）

内容：用轻量模型 + 提示从 C++ 代码恢复用户故事，F1≈0.8 级结果。

**价值**：如果 F1≈0.8 能被复现，这是遗留 C++ 文档恢复的有价值路线。但需要原论文核实，不在本篇确定引用。

---

## 五、三层架构总结

```
┌─────────────────────────────────────────────────────────────────┐
│                     AST/语义锚点三层架构                          │
├──────────────────────┬──────────────────┬───────────────────────┤
│     基础设施层         │   图谱/记忆层     │    待补证据层          │
│  (工程级证据)          │  (可信线索)       │  (显式降格)            │
├──────────────────────┼──────────────────┼───────────────────────┤
│ tree-sitter          │ CodeMEM          │ TreeDiff              │
│                      │ SCIP             │ Dossier               │
│ - CST 底座           │                  │ polyglot_ls           │
│ - 增量更新           │ - 知识图谱        │ ContextGem            │
│ - 语法错误韧性        │ - 跨会话记忆      │ arXiv:2509.19587      │
│ - 可嵌入             │ - blast radius   │                       │
│                      │ - SCIP 交叉引用   │ 保留为线索，           │
│ VS Code/Neovim       │                  │ 不作为推荐方案         │
│ 等已内嵌             │ README 可信，     │                       │
│                      │ 效果数字待核实    │                       │
└──────────────────────┴──────────────────┴───────────────────────┘
```

---

## 六、工程接入

### 6.1 遗留系统中的接入点

```
接入顺序（遗留系统推荐）：

第一步：tree-sitter 扫描
  目的：确认仓库语言覆盖率，哪些文件能被可靠解析
  工具：tree-sitter CLI 或 repomix（内置 tree-sitter 压缩）
  输出：可解析文件列表 + 符号清单

第二步：SCIP 索引（如果语言有对应 indexer）
  目的：建立跨文件引用图
  工具：scip-java / scip-python / scip-typescript
  输出：SCIP 索引文件（可供 CodeMEM 或其他工具消费）

第三步：CodeMEM analyze（如果采用此工具）
  目的：把 CST + SCIP 融合为可查询知识图谱
  工具：codemem analyze
  输出：本地知识图谱，支持 MCP 查询

第四步：blast radius 评估（改动前必做）
  目的：在修改遗留代码前，了解影响范围
  工具：CodeMEM 的 blast radius 功能 或 手动分析 SCIP 引用图
  输出：受影响的调用路径列表
```

### 6.2 前置条件

- **语言环境可用**：SCIP indexer 通常需要能编译/运行对应语言（如 Java 项目需要 JDK）。古老 Java 版本（Java 6 以下）可能与现代 indexer 不兼容
- **tree-sitter grammar 存在**：在用骨架导航之前，确认目标语言有可用的 tree-sitter grammar
- **仓库可克隆到本地**：CodeMEM 等工具需要本地代码访问，不能只有 URL

### 6.3 人工校准点

- **未解析文件的处理**：tree-sitter 对某些遗留文件（古董 Makefile、自定义 DSL、生成的代码）可能产生残缺的 CST。需要人工判断是否排除这些文件，或用纯文本摄取补偿
- **知识图谱的冷启动验证**：第一次 `codemem analyze` 后，抽查几个已知的类关系，验证图谱是否准确

---

## 七、适用边界

**适合 AST/语义锚点路线的场景**：
- 遗留系统以主流语言为主（Java、Python、TypeScript）
- 需要在改动前评估风险（blast radius）
- 团队有多次探索同一仓库的需求（跨会话记忆价值高）
- 仓库规模大（> 10 万行），骨架导航不够，需要符号级精确定位

**适合跳过或简化此层的场景**：
- 小型仓库（< 2 万行），整仓打包已足够
- 主要语言是 COBOL 或 PL/SQL，tree-sitter grammar 质量不保证
- 一次性分析任务，不值得建立持久知识图谱

**需要补充其他手段的场景**：
- 遗留系统有大量运行时动态行为（如反射、动态代理），静态 AST 分析会漏掉这些
- 系统依赖数据库存储的配置（如用表驱动的业务规则），纯代码分析看不到

---

## 八、与整体流水线的关系

```
上下文工程（01篇）——提供代码的文本可见性
      ↓
AST / 语义锚点（本篇）——提供代码的结构可见性
      ↓
Wiki / 文档化（03篇）——把结构信息转化为可读文档
架构可视化（04篇）——把结构信息转化为架构图
      ↓
测试安全网（05篇）——冻结行为，为改动提供保护
      ↓
规范恢复（06篇）——将理解沉淀为持久规范
```

AST 层是文档化和架构可视化的**基础数据来源**。Wiki 生成工具（如 OpenDeepWiki）如果有 tree-sitter 支持，能产出质量更高的文档；架构恢复工具（如 c4-diagram-generator）依赖依赖图来识别组件边界。没有 AST 层，文档化层只能依赖 LLM 对纯文本的理解，准确性和一致性会下降。

---

## 九、开放问题

1. **效果数字的空缺**：CodeMEM 和 SCIP 路线缺乏公开的对比 benchmark——"使用知识图谱 vs 不使用，改动引起的 bug 率差异是多少"。这是整个语义锚点领域最明显的证据空缺。

2. **遗留语言的 AST 品质**：COBOL、PL/SQL 的 tree-sitter grammar 实际能覆盖多少真实遗留代码的语法边缘案例（如 COBOL 的 copybook、宏替换）？目前缺乏系统性的测试数据。

3. **动态行为的盲区**：静态 AST 分析对运行时动态行为（反射、AOP、动态代理）是盲目的。对于大量使用 Spring、Hibernate 等框架（依赖大量反射和 AOP）的遗留 Java 系统，AST 路线的实际覆盖率是多少？

4. **CodeMEM 的生产稳定性**：CodeMEM 是相对新的工具，其 32 个 MCP 工具的稳定性和真实企业使用门槛尚无公开数据。在关键遗留系统上依赖它之前，需要自行评估。

---

## 引用

| # | 来源 | 类型 | 本地参考 |
|---|------|------|---------|
| 1 | tree-sitter 官方介绍 | 官方 | [official-tree-sitter-introduction.md](../reference/official-tree-sitter-introduction.md) |
| 2 | Codemem README | OSS | [oss-codemem-readme.md](../reference/oss-codemem-readme.md) |
| 3 | Aider Repo Map（tree-sitter 符号抽取的应用）| 官方 | [official-aider-repo-map.md](../reference/official-aider-repo-map.md) |
| 4 | TreeDiff（方法学启发，非可落地工具）| 论文线索 | arXiv 线索，待核实 |
| 5 | Dossier（待验证线索）| 社区线索 | 待找 primary source |
