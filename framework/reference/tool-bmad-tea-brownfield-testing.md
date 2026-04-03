# BMAD TEA Module — 企业级棕地测试架构

- **原始 URL**：https://bmad-code-org.github.io/bmad-method-test-architecture-enterprise/
- **NPM 包**：bmad-method-test-architecture-enterprise (v1.7.2, 2026-03-23)
- **独立仓库**：https://github.com/bmad-code-org/bmad-method-test-architecture-enterprise
- **Agent 名**：Murat（Master Test Architect and Quality Advisor）
- **与棕地工程的关联**：TEA 是 BMAD 生态中专为企业级遗留系统设计的测试策略模块，支持棕地两阶段策略——先建基线、再优先改进。

## 棕地两阶段策略

### Phase 1: 建立基线

- 运行 `trace` 工作流，将现有测试映射到需求
- 识别覆盖缺口：FULL / PARTIAL / NONE 分类
- 运行 `test-review` 审计测试质量
- 识别常见问题：硬等待（hard waits）、Flaky 测试、隔离差

### Phase 2: 优先改进

- 先聚焦 P0 需求达到 100% 覆盖
- 修复 Flaky 测试（用网络优先模式替代硬等待）
- 增量现代化——不从零开始

## 9 个工作流

| 工作流代码 | 技术角色 | 关键产出 |
|-----------|---------|---------|
| test-design | 策略生成 | test-strategy.md |
| atdd | 验收标准映射 | acceptance-criteria.md |
| automate | 代码生成 | *.spec.ts, *.test.js |
| test-review | 质量门验证 | review-report.md |
| traceability | 需求→测试映射 | traceability-matrix.csv |
| nfr-assessment | 非功能评估 | nfr-report.md |
| ci-setup | 流水线编排 | ci-pipeline.yaml |
| framework-scaffolding | 环境初始化 | test-config.js |
| release-gate | 最终 go/no-go 逻辑 | release-decision.md |

## 风险优先级模型 (P0–P3)

- **P0 (Critical)**：阻断发布。release-gate 在 P0 测试缺失或失败时自动失败
- **P1 (High)**：主要功能。标准发布必须覆盖
- **P2 (Medium)**：重要路径
- **P3 (Low)**：边界用例和外观检查

优先级基于 probability × impact 计算。

## Token 问题

TEA 是 BMAD 生态中 Token 占用最重的组件：
- 完整知识库加载 571 KB (~143K tokens)，占 Claude 200K 上下文的 86%
- 知识库包含 34 个知识片段，涵盖 fixtures, network, data, component-testing, playwright, ci, risk, api, backend, ui, contract-testing, auth, debugging, nfr
- JIT 优化后预期从 86% 降至 8%

## 内建 QA vs TEA 选型

| 因素 | 内建 QA | TEA 模块 |
|------|--------|---------|
| 适用项目 | 中小型、快速覆盖 | 大型、受监管或复杂领域 |
| 安装 | 无需安装 | 独立安装 |
| 方式 | 先生成、后迭代 | 先策划、后生成+可追溯 |
| 测试类型 | API + E2E | API, E2E, ATDD, NFR 等 |
| 工作流数 | 1 | 9 |

## 参考源

- TEA 文档: https://bmad-code-org.github.io/bmad-method-test-architecture-enterprise/
- NPM: https://www.npmjs.com/package/bmad-method-test-architecture-enterprise
- DeepWiki: https://deepwiki.com/bmad-code-org/BMAD-METHOD/5.2-test-architect-enterprise-(tea)
- Testing Options: https://docs.bmad-method.org/reference/testing/
- Issue #1343 (Token 优化): https://github.com/bmad-code-org/BMAD-METHOD/issues/1343
