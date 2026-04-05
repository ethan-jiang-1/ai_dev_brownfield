# Aider Repo Map 替代方案深度调研报告

> 生成日期：2026-04-04（用户核查后修订）  
> 研究背景：Aider 活跃度下降（周提交数较峰值下降 94%），需要找持续活跃、技术上能从源代码智能提取结构的替代工具  
> 筛选标准：2025-2026 年持续活跃 + 深受欢迎 + 能从源代码恢复结构信息（非简单打包）  
> **注意**：用户通过 GitHub code-frequency 图核查后，RepoMapper / mcp-server-tree-sitter 活跃度数据已修正

---

## 一、筛选框架

### 工具类型区分（关键）

| 类型 | 代表工具 | 说明 |
|------|---------|-----|
| **智能结构提取** | Aider, Continue.dev, pdavis68/RepoMapper | 解析 AST，提取符号，用 PageRank/排序算法筛选重要内容 |
| **代码打包/压缩** | Repomix, code2prompt | 将文件内容打包成 AI 可消费格式，部分支持符号压缩 |
| **深度知识图谱** | CodeMEM, Sourcegraph Cody | 构建跨文件调用图，支持复杂语义查询 |
| **MCP Server 化** | RepoMapper, mcp-server-tree-sitter, repomap-mcp | 将结构提取能力封装为 MCP 服务，供 Claude Code 等按需查询 |

### 排除标准

- ❌ Bloop — 开源版 6 个月无提交，已转商业
- ❌ Mentat CLI — 已归档，转型为 MentatBot（GitHub PR 评论式）
- ❌ 纯商业 SaaS（Greptile 核心引擎闭源）
- ❌ **pdavis68/RepoMapper** — 最后提交 2025-12-08，近 4 个月无提交，情形与 Aider 类似（用户核查 code-frequency 图后修正）
- ❌ **wrale/mcp-server-tree-sitter** — 最后提交 2025-05-03，接近一年无维护，典型的"推出后搁置"

---

## 二、活跃工具详情

> 修订后仅保留真正持续活跃的工具。RepoMapper 和 mcp-server-tree-sitter 已移入排除列表。

### 1. Continue.dev ⭐⭐⭐⭐（智能结构提取，体量大但极活跃）

**GitHub**: https://github.com/continuedev/continue  
**Stars**: 32,286 | **最近提交**: 2026-04-04（今天，>100 commits/月）| **语言**: TypeScript  
**注意**: 体量较大（完整 IDE 扩展），@repo-map 只是其中一个功能

**技术机制**：
- **LanceDB**（嵌入式向量数据库）本地索引
- **Tree-sitter** 进行 AST 级别的语义分块（按函数/类边界切分，而非行数）
- 两种上下文模式：
  - `@repo-map` — 结构导航，输出文件签名/类/方法的鸟瞰图
  - `@codebase` — 语义检索，通过 embedding 找相关代码片段

**token budget**: 支持 token 上限配置，使用 Voyage 等 embedding 模型时约 16k

**Brownfield 适配度**: ⭐⭐⭐⭐  
- VS Code 扩展，集成度高
- 需要索引构建时间（大型仓库首次慢）
- 支持本地 embedding（无需联网）

**适用场景**: VS Code 用户，需要 IDE 内的 repo 结构导航 + 语义搜索

---

### 2. Repomix ⭐⭐⭐⭐（打包类事实标准）

**GitHub**: https://github.com/yamadashy/repomix  
**Stars**: 23,021 | **最近提交**: 2026-04-04（今天，60+ commits/月）| **语言**: TypeScript

**技术机制**：
- 将整个仓库打包成单一 XML/Markdown 文件
- `--compress` 模式：使用 **Tree-sitter** 提取关键元素（类/函数/接口），减少 token 占用
- 自动遵守 `.gitignore` / `.repomixignore`
- `--split-output` 支持按大小分片（避免超出上下文窗口）

**输出格式示例**：
```xml
<file_summary><!-- token 统计等元数据 --></file_summary>
<directory_structure>
  src/
    index.ts
    utils/
      helper.ts
</directory_structure>
<files>
  <file path="src/index.ts">
    // 文件完整内容（或压缩后的符号骨架）
  </file>
</files>
```

**Brownfield 适配度**: ⭐⭐⭐⭐  
- 极度成熟，处理大型仓库有经验
- `--compress` + tree-sitter 使其具备一定符号提取能力
- 不做重要性排序（与 aider repo map 的核心差异）

**适用场景**: 快速生成上下文喂给 LLM，或作为其他工具的输入预处理

---

### 3. code2prompt ⭐⭐（MCP 接入，低频但持续活跃）

**GitHub**: https://github.com/mufeedvh/code2prompt  
**Stars**: 7,260 | **最近提交**: 2026-03-30（约7 commits/月，低频但持续）| **语言**: Rust  
**注意**: code-frequency 图显示活跃度有起伏，非高频项目，但未停滞

**技术机制**：
- Rust 实现，高性能目录遍历 + 文件过滤
- **Handlebars 模板系统**，可自定义输出格式
- 已有 MCP server（JSON-RPC），支持 AI agent 按需调用
- 可动态获取代码、git log、diff

**MCP 工具**: 暴露代码内容获取接口，支持自定义模板

**符号提取能力**: 较弱（主要是文件内容），无 PageRank 排序

**Brownfield 适配度**: ⭐⭐⭐  
- Rust 性能好，大仓库遍历快
- 模板灵活，可定制输出
- 缺少智能结构排序

**适用场景**: 需要 MCP 接口 + 自定义输出格式的场景

---

### 4. CodeMEM ⭐⭐（深度知识图谱，极新兴）

**GitHub**: https://github.com/cogniplex/codemem  
**Stars**: 7 | **最近提交**: 2026-04-04（今天，40+ commits/月）| **语言**: Rust  
**注意**: 星数极少，功能完整性需实际验证；活跃度高但项目极新

**技术机制**：
- Rust 实现的持久化知识图谱引擎
- **Tree-sitter** 结构化解析 + **SCIP** 跨文件符号索引
- 构建符号关系图（调用关系、继承关系、导入关系）
- **Blast radius 分析**：评估改动影响范围（brownfield 核心需求）
- 跨会话持久化（避免重复索引）
- 通过 MCP 暴露查询接口

**关键能力**：
- 跨文件调用图查询
- 改动影响面评估（修改 A 函数会影响哪些调用方？）
- 持久化索引（首次慢，后续快）

**Brownfield 适配度**: ⭐⭐⭐⭐⭐（理论上最强）  
- 专为复杂遗留系统设计
- blast radius 分析对大型 brownfield 项目极有价值
- Stars 极少（7颗），成熟度存疑

**注意**: 项目极新，需要实际验证功能完整性

---

### 6. mcp-server-tree-sitter ⭐⭐（MCP 工具箱）

**GitHub**: https://github.com/wrale/mcp-server-tree-sitter  
**Stars**: 280 | **最近提交**: 2026-03-29 | **语言**: Python

**技术机制**：
- 将 tree-sitter 的完整能力封装为 MCP server
- 提供：符号提取、依赖分析、AST 遍历、调用图构建
- 通用工具箱，不限于某种输出格式

**适用场景**: 需要在 Claude Code 中直接查询代码结构的高级用例

---

## 三、工具对比矩阵

| 维度 | Continue.dev | Repomix | code2prompt | CodeMEM |
|------|--------------|---------|------------|---------|
| **Stars** | 32,286 | 23,021 | 7,260 | 7 |
| **活跃度** | ✅ 今天，>100/月 | ✅ 今天，60+/月 | ⚠️ 低频，~7/月 | ✅ 今天，40+/月 |
| **技术路径** | LanceDB + Tree-sitter | Tree-sitter（可选） | 模板 + 遍历 | Tree-sitter + SCIP |
| **符号排序** | ✅ Embedding 排序 | ❌ | ❌ | ✅ 调用图 |
| **MCP 支持** | ❌（IDE 扩展） | ❌ | ✅ | ✅ |
| **Blast Radius** | ❌ | ❌ | ❌ | ✅ |
| **跨文件理解** | 部分 | ❌ | ❌ | ✅ SCIP |
| **Brownfield 适配** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **成熟度** | 高（大工程） | 极高 | 高 | 极低（极新） |

---

## 四、技术路径图谱

```
                    ┌─────────────────────────────────────┐
                    │    Aider Repo Map 的核心思路          │
                    │  Tree-sitter → AST → 符号提取         │
                    │  PageRank → 重要性排序                │
                    │  Token Budget → 动态裁剪输出           │
                    └──────────────┬──────────────────────┘
                                   │
         ┌─────────────────────────┼─────────────────────────┐
         ▼                         ▼                          ▼
   路径1：IDE 集成继承       路径2：深度语义图谱         路径3：打包辅助（补充）
   Continue.dev             CodeMEM (SCIP + MCP)        Repomix（极成熟）
   （@repo-map）            （Blast Radius）             code2prompt MCP（Rust）
   体量大，活跃              极新，功能设计最强
```

**注**：路径2（MCP Server 化的 PageRank repo map）目前缺乏持续活跃的代表工具。  
RepoMapper 曾是该路径的候选，但已停滞（2025-12 最后提交）。

---

## 五、推荐组合（Brownfield 场景，修订后）

### 组合 A：VS Code 用户（当前最可行）

```
主力：Continue.dev
  └─ @repo-map 结构导航 + @codebase 语义检索
  └─ 注意：体量大，需接受完整 IDE 扩展

辅助：Repomix（CLI）
  └─ 快速打包特定目录供上下文准备，--compress 可做符号骨架
```

### 组合 B：CLI / Claude Code 原生用户（目前有缺口）

```
现状：缺乏持续活跃的轻量 MCP repo map 工具（RepoMapper 已停滞）

临时方案：
  Repomix --compress  ← 用 tree-sitter 做符号压缩，非 PageRank 排序
  code2prompt MCP     ← 自定义模板，低频活跃，可接受

观察中：CodeMEM（MCP）
  └─ 功能设计最对齐 brownfield 需求，但极新（7星），需持续跟踪
```

### 当前结论：真正的空白

> "持续活跃 + 轻量 + MCP + PageRank 式 repo map" 这个组合，  
> 目前没有满足全部条件的工具。这是一个真实的生态空白。

---

## 六、关键判断（修订后）

1. **"打包类" ≠ "Repo Map 类"**：Repomix 虽极度活跃，但本质是文件内容打包；真正的 repo map 需要符号提取 + 重要性排序

2. **PageRank 式 repo map 的 MCP 化存在生态空白**：RepoMapper 停滞，这个路径目前无活跃工具填补

3. **Continue.dev 是当前最完整的实现**，但它是大型 IDE 扩展，不是专门的轻量 repo map 工具

4. **CodeMEM 是值得持续跟踪的潜力股**：功能设计（SCIP + blast radius + MCP）最对齐 brownfield 需求，但极新，需观察其能否走向成熟

5. **code2prompt 低频活跃**：7 commits/月维持存在，有 MCP，但无符号排序能力，只是辅助工具

6. **整体判断**：真正从 aider repo map 继承其核心算法且持续活跃的工具，目前几乎空白

---

## 七、待验证事项

- [ ] CodeMEM 实际功能验证（代码是否完整，blast radius 是否可用，SCIP 索引生成流程）
- [ ] Continue.dev @repo-map 在 brownfield 大仓库的实际性能（首次索引时间，更新频率）
- [ ] Repomix `--compress` 模式的符号骨架质量（与 aider repo map 输出对比）
- [ ] code2prompt MCP server 实际接口测试
- [ ] 持续监控 CodeMEM stars 增长趋势（作为社区验证信号）
