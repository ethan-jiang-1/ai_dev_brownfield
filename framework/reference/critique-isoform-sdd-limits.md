# Isoform.ai — The Limits of Spec-Driven Development

- **原始 URL**：https://isoform.ai/blog/the-limits-of-spec-driven-development
- **作者**：Isoform.ai 团队
- **发布日期**：2025-11-25
- **与棕地工程的关联**：SDD 批评的代表性文章之一，四个失败模式直接映射棕地场景——维护税、上下文丢失、虚假完整感、抽象层次错位。

## 核心内容摘录

### 四大失败模式

**1. 规范维护昂贵（Specs Are Expensive to Maintain）**

> Writing comprehensive specs takes a significant amount of time... keeping specs in sync with the code creates a maintenance tax that grows with system complexity. Instead of reducing overhead, SDD often doubles it.

订阅发票系统示例：写好的规范在一周后因财务要求"欧洲 VAT 处理"而需要更新——更新代码远比先更新规范容易。

**2. 规范无法反映全部上下文（Specs Don't Reflect All Context）**

> Specs are used to describe what a system should do, but they can't explain why it works that way.

- 边缘情况只在使用中暴露
- 性能问题只在负载下暴露
- 用户行为只在上线后暴露

> LLMs don't struggle because the spec is "wrong." They struggle because the spec can never capture all the context they need.

**3. 过度规范制造虚假完整感（Over-specification Creates False Completeness）**

> Software development is exploratory. The most important insights come after you begin building. Being too fixed to a static spec leads to less iteration, creativity, and emergent solutions.

**4. 抽象层次错误（Wrong Level of Abstraction）**

大多数 SDD 工具聚焦实现细节（字段定义、枚举、请求/响应模式、函数签名），而非解读意图、约束和上下文。

### 替代方案：Context Engineering

- 从意图出发而非规范
- 保持上下文实时更新
- 规范应跟随代码库
- 保存"为什么"而非仅保存需求
