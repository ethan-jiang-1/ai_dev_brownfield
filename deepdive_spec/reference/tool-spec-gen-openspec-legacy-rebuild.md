# clay-good/spec-gen — 遗留代码逆向生成 OpenSpec 格式规范

- **原始 URL**：https://github.com/clay-good/spec-gen  
- **文档**：https://github.com/clay-good/spec-gen/blob/main/docs/OPENSPEC-FORMAT.md  
- **作者**：Clay Good（GitHub: clay-good）  
- **与 OpenSpec 协同**：显式支持 **OpenSpec 约定**（含 RFC 2119 MUST/SHOULD 等）、**静态分析 + LLM 生成 + drift 检测**，并暴露 **MCP** 供代理导航代码库——直接回答「legacy 如何帮着重建 spec」中的 **自动化路径**（仍需人工校验，与 intent-driven「勿盲信全库 AI spec」一致）。

## 能力摘要（基于仓库公开说明）

1. **Analyze**：多语言依赖图、跨语言 HTTP 连接等（静态分析阶段可无需 API key）。  
2. **Generate**：LLM 生成结构化 OpenSpec 风格规范。  
3. **Drift**：持续检测代码与 spec 偏离。  
4. **MCP**：语义搜索、调用图扩展等，便于与 Cursor/Claude 工作流结合。

## CLI 入口（仓库自述形态）

```bash
npm install -g spec-gen-cli
spec-gen init
spec-gen analyze
spec-gen generate   # 通常需 API key
spec-gen drift
```

## 与棕地治理的关系

- **适用**：快速 bootstrap `openspec/specs/` 的**草稿层**，或配合 `changes/` 外先产出「待审阅」领域说明。  
- **风险**：生成 spec **不可直接作为司法级 SoT**；须与 OpenSpec 校验器、Issue **#666**（Markdown 结构硬编码）等约束对齐后再归档。

## 交叉引用

- 仓库既有归档：`deepdive/reference/tool-spec-gen-reverse-engineer-openspec.md`（若存在可互链）。  
- OpenSpec Issue #690（opsx-discovery / baseline specs）：https://github.com/Fission-AI/OpenSpec/issues/690  
