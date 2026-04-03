# 规范驱动开发（SDD）与 BMAD 文档切片

> **自包含摘要**：**SDD** 要求 **意图先于实现**——先有机器可读规范（YAML/JSON/带 Schema 的 Markdown 等），再允许生成代码；**BMAD** 在棕地上的工作流：**document-project** 生成活体架构文档、**Doc-Sharding** 控制上下文粒度、**多智能体交叉审查**降低「自说自话」风险。

## SDD：意图先于实现

**Specification-Driven Development（SDD）** 核心是先产出**机器可读**规范，再驱动 AI 写实现，避免直接从混沌自然语言跳进代码。

## BMAD 与棕地工作流

开源框架 **BMAD**（Breakthrough Method for Agile AI-driven Development）提供面向棕地的流程要点：

- **活体文档**：介入遗留项目时通过 **`bmad document-project`** 等命令让 AI 扫盘并生成 `architecture.md` 等上下文文件，使后续操作有锚点。  
- **文档切片（Doc-Sharding）**：超大型遗留库不能把整份 PRD/架构文塞进窗口；用 **`bmad-shard-doc`** 等工具切成**小粒、聚焦**的目录结构，使智能体每次只加载**当前任务所需**上下文，减轻上下文丢失。  
- **多智能体交叉审查**：例如「产品」智能体写重构需求 → **独立模型**（如另一厂商大模型）做逻辑审查与打回 → 「开发」执行 → 「QA」验收，降低单一路径偏见。

## 延伸阅读（同目录）

- Harness 与自动化门禁：`02-Harness治理与自动化背压.md`  
- 行为层验证：`01-行为规约与钢线策略.md`、`04-特征表述测试.md`

## 本片段引用

8. Specification Driven Development (SDD) — Medium: https://medium.com/ai-pace/specification-driven-development-sdd-ai-first-coding-practice-e8f4cc3c2fc4  
9. Managing AI context in brownfield projects using BMAD — Reddit: https://www.reddit.com/r/vibecoding/comments/1pvaj4x/managing_ai_context_in_brownfield_projects_using/  
10. walkinglabs/learn-harness-engineering — GitHub: https://github.com/walkinglabs/learn-harness-engineering  
