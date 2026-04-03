# Thoughtworks — Legacy Modernization in the Age of AI

- **原始 URL**：https://www.thoughtworks.com/en-us/insights/blog/legacy-modernization/legacy-modernization-in-the-age-of-ai
- **作者**：Subhrajit Roy, Nick Hill (Thoughtworks)
- **发布日期**：2026-01-15
- **与棕地工程的关联**：Thoughtworks 的一手遗留现代化案例，6 周完成原估 6 个月的 Angular→React 迁移，展示了 AI 辅助棕地工程的完整流程。

## 背景

客户依赖一个 Angular v2.2 构建的关键仪表板，日用户数千人。原始团队估计升级/重写需至少 6 个月。Thoughtworks 团队仅 2 人（后增至 3 人），均无 Angular 经验。

## 遗留现代化的四大挑战（通用总结）

1. **历史上下文丧失**：构建系统的人已不在，维护团队理解有限
2. **自动化测试缺失**：无法作为新系统的验证护栏
3. **遗留工具/语言专业知识不足**：代码不可读或框架已弃用
4. **时间投入过高**：工程团队给出的估计让业务方望而却步

## 方法与关键步骤

### Claude Code 做代码理解

> We used Claude Code to understand the codebase, its business capabilities and its technical details **in minutes**. Claude also provided the step-by-step tasks to upgrade to the latest Angular version, advising against a direct jump in favor of small, incremental version updates.

### 行为还原：静态 HTML 生成

无法接触原始团队或环境，请 Claude 生成静态 HTML 视图来还原仪表板外观——然后将 HTML 反馈给 Claude 生成完整 React 代码库。

### 护栏（Guardrails）= 隐式 + 显式

> **Implicit guardrails** are referenced by the AI each time a prompt is executed and typically include documentation and existing code.

> **Explicit guardrails** yield tremendous value by providing quality gates that the AI must adhere to in order to proceed. These quality gates include automated tests and code quality configurations (linters).

### 持续开发循环

> Creating a continuous development workflow is essential to effectively generating high-quality code with AI. The development loop empowers developers to clearly understand the behavior they wish to implement → form prompt → AI actions → developer evaluates → refactor guardrails → repeat.

## 成果

- **2 天**：新仪表板 demo
- **4 周**：后端集成、认证授权、扩展测试
- **6 周**：全面响应式、可访问的仪表板部署到生产
- 工作量 = 原估计的 **20%**

## 核心结论

> AI tools like Claude are powerful assets that organizations should consider as part of their toolkit, **provided they retain skilled humans to guide them** toward extraordinary results.
