# Characterization Testing：实践与工具载体（2026-04-04）

- 原始链接：
  - https://michaelfeathers.silvrback.com/characterization-testing
  - https://approvaltests.com/faq/
  - https://approvaltests.com/platforms/
  - https://raw.githubusercontent.com/VerifyTests/Verify/main/readme.md
  - https://jestjs.io/docs/snapshot-testing
- 来源类型：mixed（KOL + official）
- 作者或机构：Michael Feathers；Approval Tests；VerifyTests；Jest
- 发布时间：抓取与整理时间 2026-04-04
- 适用主轴：05-测试安全网；09-选型对照表；10-工具画像

## 这份材料回答什么

- `Characterization Tests` 到底是**概念**、**实践**，还是**工具**
- 如果它不是工具，那么常见的**落地载体**有哪些
- 读者想“直接去看做法”时，应该看哪一类官方资料

## 核心结论

1. **Characterization Testing 首先是一种测试哲学 / 工程实践，不是单一工具。**
2. **它的定义来自 Michael Feathers 对 legacy code 改造的描述。**
3. **具体落地时，最常见的是三类载体：**
   - 普通测试框架里的手写断言（`JUnit / pytest / Jest / xUnit`）
   - `Approval Tests` 这类 approval-style 工具
   - `Verify`、`Jest Snapshot` 这类 snapshot / baseline 对比工具

## 一手材料告诉了什么

### 1. Feathers：这是实践方法，不是产品名

Feathers 原文的几个关键点：

> "document your system’s actual behavior"

> "production ... becomes its own specification"

> "Characterization testing is a simple process."

他的重点非常明确：

- 目标是先记录 **actual behavior**
- 行为是否“本来就正确”是下一阶段问题
- 真正的困难往往不是断言语法，而是先把代码放进可测试的 harness 中

这说明 `Characterization Testing` 更接近 **方法名**，不是某个具体软件包。

### 2. Approval Tests：它是承载这种实践的一类工具

Approval Tests FAQ 明确写到：

> "Approvals are just an alternative for assertions."

> "They work with your favorite framework"

> "Both. Approvals help assert complicated states"

这说明：

- `Approval Tests` 不是替代整个测试框架，而是替代“如何验证输出”的那一段
- 它特别适合输出很复杂、不适合手写一长串断言的场景
- 它能和现有测试框架一起工作，不需要另起一套体系

Approval Tests 平台页还明确列出 `.Net`、`C++`、`Java`、`NodeJS`、`Python` 等实现，并提醒有些实现仍在不同成熟阶段。

### 3. Verify：这是 .NET 生态里非常典型的 snapshot/baseline 载体

Verify README 的定位很直接：

> "Verify is a snapshot tool"

> "stores it in a file that matches the test name"

> "compared to the existing file"

这说明它的核心机制是：

- 先把当前结果序列化为基线文件
- 以后每次运行再和基线文件比较
- 差异就是需要人工确认的行为变化

这和 Characterization Testing 的“先固化当前行为，再比较变化”高度一致。这里是**推论**：`Verify` 不是 Characterization Testing 本身，但它很适合作为其中一种落地工具。

### 4. Jest Snapshot：这是 JavaScript 生态里最常见的 snapshot 变体之一

Jest 官方文档写到：

> "Snapshot tests are a very useful tool"

> "does not change unexpectedly"

这说明 snapshot testing 的核心价值是：

- 把当前输出保存成基线
- 以后检测是否发生了意外变化

这里同样需要区分层次：**snapshot testing 是一种验证载体，不等于 Characterization Testing 本身**。但当你在遗留系统改造前先把当前 UI/JSON/HTML 输出固化下来时，它就成了 Characterization practice 的一种具体实现。

## 结论：三层分清楚

| 层次 | 它是什么 | 代表例子 | 该去哪里看 |
|------|----------|----------|------------|
| 概念 / 哲学 | 先记录系统当前真实行为，而非期望行为 | Feathers 的定义 | Feathers 原文 |
| 实践 / 工作法 | 选接口 -> 运行 -> 观察 -> 固化 -> 回归比对 | 遗留模块的行为冻结 | `05` 深挖正文 |
| 工具 / 载体 | 帮你把“固化与比对”做得更高效 | `JUnit/pytest/Jest`、`Approval Tests`、`Verify`、`Jest Snapshot` | 各工具官方文档 |

## 常见落地形态

| 落地形态 | 适合什么输出 | 常见载体 | 说明 |
|----------|--------------|----------|------|
| 普通断言型 | 标量、布尔、状态码、少量 JSON 字段 | `JUnit / pytest / Jest / xUnit` | 最直接，适合边界清晰的小接口 |
| Approval / baseline 型 | 大段文本、HTML、复杂对象、报表 | `Approval Tests` | 用“批准过的输出”替代大段手写断言 |
| Snapshot 型 | UI 结构、序列化对象、文档片段 | `Verify`、`Jest Snapshot` | 保存基线文件，下次执行自动 diff |

## 对 `rev_spec` 的直接帮助

- `09` 里再出现 `Characterization Tests` 时，应该明确写成**方法 / 实践**，不要让读者误以为这是某个产品名。
- `10` 里的工具画像需要补一句：它**不是单一工具**，而是由普通测试框架 + approval/snapshot 工具族承载的实践。
- `05` 里应该给读者一张更明确的“概念 / 实践 / 工具载体”对照表。

## 仍需保持克制的地方

- 没有一个“官方唯一工具清单”能覆盖所有 Characterization Testing 实践。
- Approval / snapshot 工具是否最合适，取决于输出是否稳定、是否容易序列化、是否便于人工 review。
- 某些极端 legacy 系统真正的难点仍然是找到 seam、隔离依赖、搭出可重复执行的 harness。
