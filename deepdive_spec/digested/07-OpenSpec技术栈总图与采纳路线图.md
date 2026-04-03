# 07 — OpenSpec 棕地技术栈总图与采纳路线图

> **本卷收束**：一张 **以 OpenSpec 为枢纽** 的分层图 + **3 / 6 / 12 月**渐进采纳节奏；八维决策仍回指 [07-deepdive-选型决策与路线图](../../deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md)。

---

## § 1 技术栈总图（Mermaid）

```mermaid
flowchart TB
  subgraph hub [OpenSpec 枢纽]
    specs["specs/ SoT"]
    changes["changes/ 沙箱与 delta"]
    archive["archive 审计链"]
  end
  subgraph ctx [01 上下文与切片]
    repomix[Repomix MCP]
    osmcp[openspec-mcp]
    semmap[语义图可选]
    legacy2spec[spec-gen unwind SpecFact]
  end
  subgraph harness [02 Harness CI]
    comp[计算型闸门]
    verify[opsx verify CLI validate]
    inf[推理型审查可选]
  end
  subgraph verify [03 验证锚定]
    char[特征测试 golden]
    shadow[影子金丝雀]
  end
  subgraph upstream [04 规划上游]
    bmad[BMAD 考古]
    const[轻量宪章]
  end
  subgraph agent [05 Agent Skills]
    agents[AGENTS rules]
    skills[平台 Skills 白名单]
  end
  subgraph git [06 Git]
    main[main propose]
    wt[worktree apply]
    pr[PR 审 delta]
  end
  ctx --> hub
  upstream --> hub
  hub --> git
  hub --> harness
  hub --> verify
  agent --> hub
  harness --> verify
```

**读图顺序**：外环 **输入真相与约束**（上下文、上游宪章、Agent 契约）→ 枢纽 **意图与规范增量** → **Git 协作** → **Harness** → **验证** 闭环。

### § 1.1 配套工具速查（落地）

| 层 | 工具 / 能力 | 证据 |
|----|-------------|------|
| 上下文 | **openspec-mcp**（`uvx openspec-mcp`） | [tool-openspec-mcp-pypi.md](../reference/tool-openspec-mcp-pypi.md) |
| 上下文 | Repomix 切片 | [tool-repomix-mcp-legacy-slicing.md](../../deepdive/reference/tool-repomix-mcp-legacy-slicing.md) |
| 命令面 | OPSX `/opsx:*`（v1.0） | [tool-openspec-github-release-v1-opsx.md](../reference/tool-openspec-github-release-v1-opsx.md) |
| 验证 | `/opsx:verify` | [tool-openspec-github-release-v0.20-verify.md](../reference/tool-openspec-github-release-v0.20-verify.md) |
| 归档纪律 | CLI `openspec archive` vs 技能 #863 | [community-github-openspec-issue-863-archive-cli-vs-skill.md](../reference/community-github-openspec-issue-863-archive-cli-vs-skill.md) |
| 实验编排 | openspec-flow | [tool-openspec-flow-claude-flow-bridge.md](../reference/tool-openspec-flow-claude-flow-bridge.md) |
| 工单×规范 | Linear MCP + OpenSpec（What/How） | [kol-intent-driven-linear-mcp-openspec-workflow.md](../reference/kol-intent-driven-linear-mcp-openspec-workflow.md) |
| 宪章/重型 SDD | GitHub spec-kit（借 constitution） | [enterprise-github-spec-kit-constitution-and-phases.md](../reference/enterprise-github-spec-kit-constitution-and-phases.md) |
| 读库考古 | BMAD document-project / Quick Flow | [tool-bmad-established-projects-faq.md](../reference/tool-bmad-established-projects-faq.md) |

---

## § 2 与八维矩阵的映射（操作提示）

若某维度得分升高（合规、耦合、人员流动等），**加厚边**：

- **合规 / 安全** ↑ → 04 宪章借用 + 02 CI 安全门 + 05 OWASP 映射。  
- **隐式耦合** ↑ → 01 切片与 `project.md` 记录 + 03 影子/特征测试 + 06 冲突 RFC。  
- **多代理并行** ↑ → 05 skill 白名单 + 06 worktree 规范 + **禁止**无 `change id` 的 batch 乱入（见 05 篇）。

---

## § 3 采纳路线图（建议）

### § 3.1 0–3 月：MVP 可转起来

- `openspec init` 与单变更全流程跑通；PR 模板 **delta-first**。  
- Repomix（或等价）+ **增量 spec**；AGENTS.md **一页纸**。  
- CI：`validate`（若采用）+ lint/type/test **变更邻域**。

### § 3.2 3–6 月：增强闭环

- Harness：分层测试、archive **语言走查**（#678 意识）。  
- 可选：spec-gen/unwind **草稿管道**，晋升规则成文。  
- Skills：**项目级**白名单表 + 与 OpenSpec 阶段表（05 篇）对齐。

### § 3.3 6–12 月：规模化

- Bulk archive / capability **治理流程**（CODEOWNERS、RFC）。  
- 可选：语义图、drift 守护、`opsx:discover` 官方化进展 **按 Issue 实况** 迭代（见 03 篇 #724 指向）。

---

## § 4 任务清单回链

| 计划 ID | 本卷篇目 |
|---------|----------|
| os-01 | [01-上下文与切片层-MCP-Repomix-图谱.md](./01-上下文与切片层-MCP-Repomix-图谱.md) |
| os-02 | [02-Harness与CI门控-与openspec同仓.md](./02-Harness与CI门控-与openspec同仓.md) |
| os-03 | [03-验证与行为锚定-特征测试-影子-外循环.md](./03-验证与行为锚定-特征测试-影子-外循环.md) |
| os-04 | [04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md](./04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md) |
| os-05 | [05-Agent契约与Skills-AGENTS-规则-OWASP.md](./05-Agent契约与Skills-AGENTS-规则-OWASP.md) |
| os-06 | [06-Git团队工作流与多变更并行.md](./06-Git团队工作流与多变更并行.md) |
| os-07 | 本文 |
| os-00 | [00-目录与阅读顺序.md](./00-目录与阅读顺序.md) |

---

## § 5 生态地图指针（深读）

Vishal Mysore 等 **多框架地图** 用于你自己扩展阅读，本卷不展开；入口见计划文档 · 信息源。

---

## § 6 参考索引

- [07-deepdive-选型决策与路线图](../../deepdive/digested_spec_deepdive/07-deepdive-选型决策与路线图.md)  
- [PLAN-OpenSpec棕地技术栈深挖.md](../plan/PLAN-OpenSpec棕地技术栈深挖.md)  
- [enterprise-augment-sdd-brownfield-change-level.md](../reference/enterprise-augment-sdd-brownfield-change-level.md)（变更级规范行业叙事）  
