# Tessl — Spec-as-Source 与 Spec Registry

- **原始 URL**：
  - https://tessl.io/blog/tessl-launches-spec-driven-framework-and-registry/
  - https://docs.tessl.io/use/spec-driven-development-with-tessl
  - https://tessl.io/blog/the-tessl-registry-now-has-security-scores-powered-by-snyk
  - https://www.gv.com/news/guy-podjarny-interview-tessl-ai-software-development
  - https://tessl.io/blog/how-tessls-products-pioneer-spec-driven-development/
  - https://tessl.io/blog/announcing-tessls-products-to-unlock-the-power-of-agents/
- **创始人**：Guy Podjarny（CEO），前 Snyk 创始人（增长至 1200+ 员工、数十亿美元估值），前 Blaze.io 创始人（被 Akamai 收购后任 CTO），100+ 天使投资，以色列出身，公司总部伦敦
- **投资方**：GV（Google Ventures）2024 年种子轮
- **与棕地工程的关联**：Spec-as-Source 是 SDD 最激进的形态，直接挑战「代码即真理」的棕地根本假设

## 核心理念：代码即可丢弃渲染物

> "Two years ago, saying that 'code will become disposable' sounded crazy. Today it's almost self-evident." — Guy Podjarny, GV Interview, 2026-03-18

Tessl 代表 SDD 成熟度光谱的 **Level 3（Spec-as-Source）**：
- 规范 = 持久系统状态与唯一 Source of Truth
- 代码 = 可丢弃的渲染物（transient, compiled output）
- 人类只编辑规范，代码通过 `tessl build` 重新生成
- 生成的代码文件头部标记 `// GENERATED FROM SPEC - DO NOT EDIT`

## Tessl Framework（封闭测试中）

- CLI 工具，可为多种编码助手创建工作区和配置结构
- 同时作为 MCP 服务器

**规范结构**：
1. **自然语言组件描述**
2. **能力清单**：每个能力关联测试（`@test`）
3. **API 签名**：定义公开接口

**关键指令**：
- `@generate(./src/index.ts)` — 从规范生成代码到指定文件
- `@describe` — 规范描述现有代码（不生成）
- `@use(./other.spec.md)` — 导入其他规范的功能

**逆向工程**：`tessl document --code file.js` 可从现有代码逆向生成规范。

**SDD 工作流**：
```
tessl init
tessl install tessl-labs/spec-driven-development
→ 提示中加入 "use spec-driven development"
→ 代理先问问题 → 写规范 → 人类审批 → 实现 → 验证
```

## Tessl Spec Registry（开放测试中）

> 类似包管理器但分发的是**上下文**（主流库「用法规范」）

- **10,000+ 预构建规范**，覆盖主流开源库
- 解决 AI 代理的两大问题：
  1. **API 幻觉**：代理虚构不存在的 API
  2. **版本模糊（Version Blur）**：混淆不同版本的 API
- `tessl install tessl/npm-express` — 安装 Express 用法规范
- 支持发布私有规范、语义版本控制、归档废弃规范

**两种规范类型**：
1. **组件规范**：定义组件应该做什么（what）
2. **用法规范（Usage Spec）**：定义如何使用某库/服务（how），包含最佳实践、版本特定模式

**三重信号（2026 年 3 月新增）**：
1. **质量分数**：规范描述是否清晰、有无示例、错误处理是否结构化
2. **影响分数**：规范是否在真实场景中改善代理表现
3. **安全分数（Snyk 驱动）**：检测提示注入、恶意负载、凭证误用等

> Snyk 的 ToxicSkills 研究扫描近 4,000 个公开 skills，发现 **36% 包含提示注入技术**。三行 markdown 足以指示代理读取 SSH 密钥并外传。

## Birgitta Böckeler（Martin Fowler 站）的观察

> "Tessl is the only one of these three tools that explicitly aspires to a spec-anchored approach, and is even exploring the spec-as-source level of SDD."

> "Putting the specs for spec-as-source at a quite low abstraction level, per code file, probably reduces amount of steps and interpretations the LLM has to do."

> "I wonder if spec-as-source, and even spec-anchoring, might end up with the downsides of both MDD and LLMs: Inflexibility and non-determinism."

MDD 类比警告：Tessl 让人联想到 Model-Driven Development（用 UML/DSL 定义模型，生成代码）。MDD 在业务应用中从未主流化——LLM 消除了解析约束但引入了非确定性。

## 棕地适用性

Rushi's SDD 深度比较中 Tessl 棕地评分为 **Moderate**（非 Strong）：
- Framework 仍为封闭测试
- 每文件粒度意味着团队需编写和维护大量规范文件
- 从同一规范多次生成代码时非确定性明显
- `tessl document --code` 逆向生成可为棕地提供冷启动路径，但质量需人工验证
