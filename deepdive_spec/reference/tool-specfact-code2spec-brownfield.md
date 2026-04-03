# SpecFact — code2spec / 棕地工程师指南（逆向规范）

- **原始 URL**：  
  - https://specfact.dev/blog/code2spec-technical-deepdive  
  - https://docs.specfact.io/brownfield-engineer/  
- **作者 / 机构**：SpecFact（商业产品 + 文档站点）  
- **与 OpenSpec 协同**：代表「**从代码侧抽取可验证规范/故事**」的一条产品线思路（强调 AST/分析与工作流，而非仅聊天生成）。**与 OpenSpec 目录直接兼容与否需在执行深挖时查其导出格式**；本文件作为**重建 spec 手段谱系**中的一环，供计划篇「遗留→spec」对比。

## 文档侧叙事（棕地工程师指南）

公开文档将棕地现代化概括为多阶段路径（意译）：**分析现有系统 → 为关键路径加契约 → 迁移中持续合规门控**等（详见 docs.specfact.io/brownfield-engineer）。

## code2spec 技术文（博客）

声称方向包括：自 Python 等代码库**自动提取特性/用户故事/业务逻辑**（博客称秒级 vs 数周人工），并强调 **AST 分析**等与「纯 LLM 臆测」的差异化叙事——与 OpenSpec 社区对「AI 全库 spec 不可信」的警告形成**方法层对照**。

## 使用注意

- 商业产品与许可证、离线能力、语言支持范围以**官方最新文档**为准。  
- 引入团队治理时，需定义：SpecFact 产出物是 **输入到 `openspec/changes/` 的草稿**，还是经转换后进入 `specs/`。
