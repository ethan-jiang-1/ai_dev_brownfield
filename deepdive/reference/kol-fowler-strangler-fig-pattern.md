# Martin Fowler — Strangler Fig Pattern

- **原始 URL**：https://martinfowler.com/bliki/StranglerApplication.html
- **作者**：Martin Fowler
- **发布日期**：2004（首次发表），2024（重大更新）
- **与棕地工程的关联**：遗留系统渐进式替换的经典模式，是棕地现代化路径的基础策略之一。

## 灵感来源

> I coined the Strangler Fig pattern in 2004, inspired by observing strangler fig plants in Queensland rain forests.

绞杀榕的生物过程作为隐喻：在宿主树上发芽 → 逐渐汲取养分 → 建立独立根系 → 最终使宿主树变得多余。

## 核心原则

### 渐进替换 vs 大爆炸重写

> The Strangler Fig pattern offers **a gradual alternative to risky "big bang" rewrites** of legacy systems. Instead of replacing an entire system at once, new functionality is built separately from the legacy codebase, with behavior incrementally migrated from old to new systems.

### 发现驱动

> Acknowledges that true requirements of legacy systems **aren't always known**, treating modernization as a process of discovery rather than simple replacement.

### 即时价值

> Delivers benefits from the first service onward, with advantages steadily increasing—unlike big bang rewrites that **provide no value until completion**.

## 四个高层活动

1. 理解期望的结果
2. 将问题分解为更小的部分
3. 成功交付各个部分
4. 组织团队以支持持续现代化

## 与其他模式的关系

- **Steel Thread** (Mechanical Orchard)：Strangler Fig 的变体，强调选择关键业务路径
- **Characterization Tests** (Feathers)：在替换前锁定行为的互补策略
- **行为规约**：验证新旧系统等效性的方法
- **SDD 框架**：Strangler Fig 模式下每次替换的规范化

## AI 时代的增强

AI 可以加速 Strangler Fig 模式的每个阶段：
- **理解**：AI 辅助代码理解和依赖分析
- **分解**：AI 辅助模块边界识别
- **交付**：AI 辅助代码生成（在 Harness 约束下）
- **验证**：AI 辅助测试生成和行为等效性检查
