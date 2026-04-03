# Fabián Silva Ortiz — Vibecoding vs SDD: I Built the Same API Four Times

- **原始 URL**：https://medium.com/@fabian_silva_/vibecoding-vs-spec-driven-development-i-built-the-same-api-four-times-to-compare-them-a69873ed86eb
- **GitHub 实验日志**：https://github.com/fsilvaortiz/sdd-experiment
- **作者**：Fabián Silva Ortiz (Software Engineer)
- **发布日期**：2026-02-24
- **与棕地工程的关联**：迄今最系统的 SDD vs Vibe Coding 对照实验（绿地，但方法论适用于棕地对比）。作者在文末明确提出下一步将测试棕地场景。

## 实验设计

任务：同一个 Task Management REST API（Java Spring Boot + H2），4 种方式构建：
1. **Vibecoding**（Claude Code，单条提示）
2. **OpenSpec**（CLI，先生成规范后实现）
3. **Spec Kit**（GitHub 官方，宪章 + 规范 + 计划 + TDD）
4. **Kiro**（Amazon IDE，集成可视化 SDD 流程）

规则：完整记录、不事后编辑结果。

## 核心数据

| 维度 | Vibecoding | OpenSpec | Spec Kit | Kiro |
|------|-----------|---------|----------|------|
| 总耗时 | ~3 分钟 | 数分钟 | ~18 分钟（spec+plan+implement） | ~75 分钟 |
| 生产文件 | 5 | ~5 | 12+（含 Dockerfile、Flyway） | 12 |
| 测试文件 | 0 | 0 | 38 个测试 | 60 个测试（含属性测试） |
| Service 层 | 无 | 有 | 有 | 有 |
| OpenAPI 契约 | 无 | 无 | 有（315 行） | 无 |
| 错误格式标准化 | 无 | 有（与设计匹配） | 有（含机器可读 errorCode） | 有 |
| 规范文档 | 无 | 4 个文档 | 宪章+规范+计划+任务 | 需求+设计+任务 |

## 关键发现

### 1. 真正的差异不在代码，在于遗漏的透明度

> All four approaches omitted something. The difference isn't the result. It's the transparency of what's missing.

- Vibecoding：遗漏测试/service 层/标准错误格式——**沉默遗漏**
- OpenSpec：遗漏测试——**声明为 Non-Goal**
- Spec Kit：宪章中声明的全部实现
- Kiro：遇技术问题时停下来询问

### 2. 原则产生无提示中包含的后果

> This is what distinguishes principles from instructions: instructions need to be repeated in every prompt. Principles generate consequences on their own.

关联 ID 过滤器、机器可读错误码、URI 版本化——都不在原始提示中，但出现在宪章的后果中。

### 3. Vibecoding 的真实代价是理解债务

> Vibecoded code works today. The problem is next week, when someone on the team asks: "why are we using Java 17 instead of 21?", "why is there no service layer?", or "why does the error format mix field names with messages?" There's no documented answer.

### 4. Spec Kit 耗时 5 倍但交付无高级开发者会反对的代码

### 5. 下一步：棕地场景

> What happens when vibecoding has to touch a legacy system? When Spec Kit encounters a constitution that contradicts existing code? ... Modifying existing code is where comprehension debt charges its real price.
