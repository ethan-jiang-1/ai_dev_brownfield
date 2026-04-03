# intent-driven.dev — OpenSpec 棕地增量 SDD 实践

- **URL**: https://intent-driven.dev/blog/2026/03/10/spec-driven-development-brownfield/
- **作者**: intent-driven.dev（OpenSpec 社区核心贡献者）
- **日期**: 2026-03-10
- **类型**: 技术博客

## 核心论点：增量优于逆向

### 逆向工程 Specs 的问题

> In practice, AI-generated specs are often inaccurate. The model doesn't fully capture the original developer's intent or the subtle nuances embedded in the code. The result is a spec that looks plausible on the surface but diverges from reality. This can't be trusted as a foundation for future development.

逆向生成的 spec 是**派生工件**（derived artifact）。当新功能基于不对齐的 spec 开发时，回归和副作用风险急剧上升。

### 类比 Michael Feathers 的 TDD 棕地方法

> When dealing with legacy code which does not have tests, should we start by writing all the tests first? That is not practical. The approach taken is largely to cover the area of code change with tests to first establish current behavior (characterization tests). Then we can test drive the remaining code.

同理，增量编写 specs 比一次性全量逆向更实际。

## 推荐的棕地工作流

1. **`/opsx:explore`** — 在写任何 spec 前先探索变更和理解代码库
2. **审查探索输出**
3. **`/opsx:continue`**（或逐步快进） — 逐个生成 proposal、spec、design、tasks

> In brownfield projects reviewing each artifact individually gives you more control over what gets generated thereby keeping the spec grounded in the real codebase.

### 使用 Repomix MCP 传递代码库上下文

> During the explore phase, pass context about the existing codebase using Repomix MCP. This educates the AI on the brownfield codebase before spec writing begins.

示例命令：
```
/opsx:explore I would like to remove the maybe option in RSVP, use repomix mcp to understand existing code
```

### 增量覆盖的复利效应

> Each change leaves behind a spec that covers its slice of the system. As spec density grows in frequently touched areas, those sections start to behave like greenfield zones. The coverage builds naturally where it matters most.

## Git WorkTrees 并行开发（2026-04-01 博文补充）

- **Propose 在 main 分支**：`/opsx:propose` 必须在 main 上运行，确保能看到所有在途变更和权威 specs
- **Apply 在隔离 WorkTree**：每个 SubAgent 在独立 WorkTree 分支中实现
- **先 Merge 再 Archive**：合并回 main 后才运行 Archive，避免在不完整视图上同步 specs
- **提交纪律**：尽可能频繁提交，每个逻辑边界都是恢复点

## 与棕地工程的关联

这是目前最具操作性的 OpenSpec 棕地实践指南。核心洞察：不要试图为遗留代码一次性生成完整 specs，而是在每次变更前为涉及区域编写局部 spec，让覆盖率随开发自然增长。Repomix MCP 是弥合 AI 上下文缺口的关键工具。
