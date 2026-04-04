# Aider 替代方案研究

## 原始收集的URL

- Aider: https://github.com/Aider-AI/aider
- Aider:  https://github.com/Aider-AI/aider/graphs/commit-activity
- codemap-ai-codebase-explorer: https://mcpmarket.com/tools/skills/codemap-ai-codebase-explorer
- Get-Shit-Done (map-codebase workflow): https://github.com/gsd-build/get-shit-done/blob/main/get-shit-done/workflows/map-codebase.md
- Get-Shit-Done (codebase-mapper agent): https://github.com/gsd-build/get-shit-done/blob/main/agents/gsd-codebase-mapper.md
- Get-Shit-Done主项目: https://github.com/gsd-build/get-shit-done
- Understand-Anything: https://github.com/Lum1104/Understand-Anything

---

## 快速总结（2026-04-05）

### 为什么需要替代方案？

**Aider 活跃度急剧衰退的硬数据**（来源：GitHub Commit API）：

| 时间段 | 平均 weekly commits | 单周最高 | 状态 |
|-------|-------------------|---------|------|
| **2025年4月**（高峰期） | **118.8** | 280 | 🟢 高度活跃 |
| 最近12周 | 7.08 | 38 | 🟡 下降94% |
| 最近4周 | 5.75（23,0,0,0） | 23 | 🔴 多周零提交 |
| 最近2周 | **0** | 0 | 🔴 **完全停滞** |

**结论**：Aider 已进入维护模式，新功能和 bug 修复速度大幅放缓，不再适合作为活跃项目的代码库理解工具。

---

### 什么是这类工具？

**代码库理解工具（Codebase Understanding Tools）** - 将代码库转化为可理解、可查询、可维护的知识资产的工具。

核心能力：
- ✅ **符号级理解** - 理解代码的结构、关系和语义
- ✅ **映射与导航** - 建立代码库的"地图"
- ✅ **影响分析** - 分析代码改动的影响范围（blast radius）
- ✅ **跨会话记忆** - 将探索结果沉淀
- ✅ **结构化输出** - 生成可读文档或可查询知识图谱

### 推荐排序

1. **🥇 Get-Shit-Done (GSD)** - ⭐⭐⭐⭐⭐
   - 活跃度：✅ 非常活跃（今天更新）
   - 输出：7个高质量结构化文档（STACK, ARCHITECTURE, STRUCTURE, CONVENTIONS, TESTING, INTEGRATIONS, CONCERNS）
   - 优势：Claude Code原生、文档质量极高、安全可靠、学习成本低
   - 适用：生成可读技术文档、团队协作、项目交接

2. **🥈 Understand-Anything** - ⭐⭐⭐⭐
   - 活跃度：✅ 非常活跃（今天更新）
   - 输出：交互式知识图谱
   - 优势：可查询、可问答、多平台支持
   - 适用：交互式探索、复杂关系分析、快速查询

3. **🥉 CodeMEM** - ⭐⭐⭐
   - 活跃度：⚠️ 未知
   - 输出：知识图谱 + 32个MCP工具
   - 优势：跨会话记忆、blast radius分析、tree-sitter+SCIP融合
   - 适用：大型遗留系统、改动风险评估

4. **❓ codemap-ai** - 无法访问详情
   - 状态：MCP Market返回403 Forbidden
   - 建议：后续尝试通过其他渠道了解

### 核心对比

| 维度 | Aider | GSD | Understand-Anything | CodeMEM |
|-----|------|-----|-------------------|---------|
| 活跃度 | ⬇️下降 | ⬆️很高 | ⬆️很高 | ⚠️未知 |
| 输出形式 | 符号骨架 | 7个MD文档 | 知识图谱 | 知识图谱+MCP |
| 人类友好 | 中 | ✅✅✅ | ⭐⭐ | ⭐⭐ |
| 机器友好 | ⭐⭐⭐ | ⭐⭐ | ✅✅✅ | ✅✅✅ |
| 学习成本 | 低 | 低 | 中 | 高 |

### 立即行动建议

**本周内**：
1. 安装 Get-Shit-Done
2. 在 `ai_dev_brownfield` 项目上运行 `/gsd-map-codebase`
3. 审查生成的7个文档质量

**本月内**：
- 考察 Understand-Anything 的交互式探索能力
- 评估是否需要 CodeMEM 的 blast radius 功能

---

## 详细分析报告

完整的深度研究报告请查看：
**[aider_alternatives_analysis.md](./aider_alternatives_analysis.md)**

包含内容：
- 各工具的技术细节和核心特点
- 活跃度与社区支持评估
- 核心技术对比（技术栈、输出范式、使用场景）
- 推荐方案与集成路径
- 与 OpenSpec/BMAD 的整合建议
- "技能化/插件化"潜力分析
- 风险提示和行动建议
