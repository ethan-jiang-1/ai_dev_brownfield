# Augment Code — What Happens When AI Technical Debt Compounds

- **原始 URL**：https://www.augmentcode.com/guides/ai-technical-debt-compounds-spec-driven-development
- **作者**：Paula Hingel (Augment Code)
- **发布日期**：2026（具体日期未标注）
- **与棕地工程的关联**：量化 AI 技术债复合增长机制——棕地系统本已有大量技术债，AI 生成代码的 3-4x 体量放大效应使棕地风险加倍。提供了向高管解释 SDD 投资的 ROI 叙事框架。

## 核心内容摘录

### 速度陷阱 → 维护危机

> The first month feels electric: features ship in hours instead of days. By month three, every change breaks something unexpected. By month six, the team is slower than before adopting AI tooling, and nobody can explain why.

He et al. 研究（MSR 2026 接收，806 个开源仓库，Difference-in-Differences 准实验设计）：
- AI 采纳后代码复杂度增加 **41%**
- 静态分析警告增加 **30%**
- 速度增益短暂，但债务持续

Stack Overflow 2025 调查（n=49,000+）：
- **66%** 开发者花更多时间修复"几乎正确"的 AI 代码
- **45%** 认为调试 AI 生成代码更耗时

### AI 代码嵌入 10-30 个未声明假设/功能

| 假设类别 | 示例 | 代码审查中可见性 |
|---------|------|---------------|
| 依赖假设 | 声称 3 个包，运行时加载 52 个 | 差异中不可见 |
| Schema 假设 | 期望特定大小写/嵌套的 JSON 键 | 仅审查者了解契约时可见 |
| 错误处理假设 | 静默吞异常或返回默认值 | 孤立看"正确" |
| 并发假设 | 假设单线程执行 | 无架构上下文不可见 |

### 代码审查结构性失败

Uber 工程团队直接记录：
> Reviewers are overloaded with the increasing volume of code from AI-assisted code development, and have limited time to identify subtle bugs, security issues, or consistently enforce best practices.

生成-审查速率比：代理 10 分钟产 1,500 行 vs 审查者 1 小时审 500 行 → **18x 失配**

### 五阶段复合循环

1. **原型期**（无规范）：假设无害因范围小
2. **扩展期**：假设分歧，局部修补
3. **集成期**：覆盖层叠加，速度下降
4. **维护期**：调试成本攀升，67% 开发者花更多时间调试 AI 代码
5. **侵蚀期**："无变更区"——开发者不敢更新

### SDD 四层防护架构

1. **规范层**：显式、结构化、版本化的规范
2. **契约执行层**：Pydantic/Zod 运行时验证
3. **可追溯层**：活规范的双向链接
4. **验证层**：CI/CD 规范合规性检查

### 关键数据点

- AI 生成代码 3-4x 人类代码体量（Apiiro 报告）
- 复制粘贴代码从 2020 年 8.3% 升至 2024 年 12.3%（GitClear）
- 重构从 25% 降至 <10%（GitClear）
- 63%+ 场景中 LLM 在歧义情况下不寻求澄清直接生成代码
