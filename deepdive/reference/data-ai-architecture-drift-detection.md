# AI 架构漂移（Architecture Drift）— 检测与防御

- **原始 URL**：
  - https://techdebt.guru/ai-architecture-drift/
  - https://dev.to/singhdevhub/how-we-prevent-ai-agents-drift-code-slop-generation-2eb7
- **与棕地工程的关联**：AI 在遗留系统上放大架构漂移的机制与检测方法

## AI 导致架构漂移的五种机制

1. **模式分歧（Pattern Divergence）**：不同 AI 会话为同一问题建议不同方案
2. **层违反（Layer Violations）**：业务逻辑放入错误层
3. **依赖方向反转**：核心模块依赖基础设施
4. **约定破坏**：忽略命名规范、文件结构
5. **框架误用**：使用废弃 API 或混合不同版本模式

## 量化影响

| 指标 | 数据 |
|------|------|
| 架构不一致时新人 onboarding | 3-5x 更长 |
| 不一致架构的缺陷率 | 比正常高 40% |
| 12 个月无检查的速度下降 | 60% |

## 检测方法

1. **架构决策记录（ADR）**：将隐性知识显性化
2. **自动化架构测试**：ArchUnit / NetArchTest / dependency-cruiser
3. **依赖分析工具**：可视化实际依赖图与预期架构对比
4. **定期架构审查**：人工发现意图漂移（技术上合规但精神上违反）

## 防御策略

1. **架构决策写在代码旁**：ADR 在 repo 中，ARCHITECTURE.md 在根目录
2. **架构适应度函数**：CI 中的可执行架构规范
3. **给 AI 代理提供架构上下文**：CLAUDE.md / .cursorrules
4. **自定义 Linter 规则**：编码架构约束
5. **定期架构债务冲刺**：10-20% 冲刺容量用于架构卫生

## Traycer 的防漂移机制（DEV 社区文章）

来自 SinghDevHub 对 Traycer 实现的分析：

1. **双阈值断路器**：警告阈值 + 硬阈值，防止无限探索循环
2. **结构化输出契约**：所有 LLM 响应经严格 JSON/XML 验证
3. **显式终止工具**：代理必须调用 `complete_review`/`submit_plan` 等工具
4. **持久状态管理**：LRU 缓存在中断后从检查点恢复
5. **AI 审查 AI**：独立验证代理以全新视角审查生成代码
6. **提供商冗余**：每种请求类型多个 LLM 提供商自动故障转移
7. **范围边界**：显式约束限制代理聚焦特定代码库
