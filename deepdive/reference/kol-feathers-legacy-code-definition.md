# Michael Feathers — Legacy Code is Code Without Tests

- **原始 URL**（书籍摘要）：https://understandlegacycode.com/blog/key-points-of-working-effectively-with-legacy-code
- **原始 URL**（O'Reilly 前言）：https://www.oreilly.com/library/view/working-effectively-with/0131177052/pre03.html
- **作者**：Michael Feathers
- **发布日期**：2004（书籍出版），概念持续影响至今
- **与棕地工程的关联**：Feathers 对遗留代码的定义是棕地工程的基石——将「遗留」从「老旧」重新定义为「没有测试」，深刻影响了 AI 时代对屎山的理解。

## 核心定义

> **Legacy code is code without tests.**

这个定义将遗留代码的本质从「年龄」转移到「可验证性」——一个只有两周的代码库，如果没有测试，也是遗留代码。

## 遗留代码困境（The Legacy Code Dilemma）

> When we change code, we should have tests in place. To put tests in place, we often have to change code.

这是一个悖论：安全修改代码需要测试，但添加测试需要修改代码。

## 遗留代码变更算法（The Legacy Code Change Algorithm）

1. **Identify change points** — 找到需要修改的位置
2. **Find test points** — 找到可以插入测试的位置
3. **Break dependencies** — 打破阻止测试的依赖
4. **Write tests** — 编写特征测试（Characterization Tests）
5. **Make changes and refactor** — 在测试保护下进行修改

## 接缝（Seams）— 最关键的概念

> A seam is a place in the code where you can change the behaviour of your program **without modifying the code itself**.

接缝使得两种操作成为可能：
- **Sensing**（感知）：验证代码执行的效果
- **Separation**（分离）：将代码隔离到测试工具中

## 特征测试（Characterization Tests）

锁定现有系统的**实际行为**（包括 bug），作为重构前的安全网。不是验证「正确性」，而是记录「当前行为」。

## AI 时代的延伸意义

Feathers 的定义在 AI 时代更加重要：
- AI 生成的代码如果没有测试，立刻成为遗留代码
- Characterization Tests 是 AI 重构遗留系统前的必要步骤
- 接缝概念直接对应 Harness Engineering 中的「可治理性」（harnessability）
- Fowler 在 Harness Engineering 文章的致谢中提到 Feathers 是审稿人

## 书籍信息

- **书名**：*Working Effectively with Legacy Code*
- **出版社**：Prentice Hall
- **出版年**：2004
- **ISBN**：0131177052
