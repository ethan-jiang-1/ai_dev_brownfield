# Martin Fowler — 评估 SDD 工具：Kiro, spec-kit, Tessl

- **原始 URL**：https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- **作者**：Martin Fowler / Thoughtworks "Exploring Gen AI" 系列
- **发布日期**：2026 年（系列文章之一）
- **与棕地工程的关联**：Fowler 对三大 SDD 工具的亲身评测，明确指出它们在棕地场景中的适用困难——agent 会忽略现有代码而重新生成、工作流过于笨重、Review 疲劳、对不同问题规模缺乏灵活性。

## SDD 三级成熟度

1. **Spec-first**：先写规范再编码，但代码仍为主要产物
2. **Spec-anchored**：规范在任务完成后保留，持续用于演进维护
3. **Spec-as-source**：规范为唯一源文件，人类只编辑规范

## Spec 的定义

> A spec is a structured, behavior-oriented artifact written in natural language that expresses software functionality and serves as guidance to AI coding agents.

## 对 spec-kit 的关键观察

### 工作流

> Constitution → 𝄆 Specify → Plan → Tasks 𝄇

### 宪章的定位

> The constitution is supposed to contain the high level principles that are "immutable" and should always be applied, to every change. It's basically a very powerful rules file that is heavily used by the workflow.

### 棕地适配的困难

> For two of the three tools I tried it also seems to be even more work to introduce them into an existing codebase, therefore making it even harder to evaluate their usefulness for brownfield codebases.

### Agent 忽略现有代码

> The agent ignored the notes that these were descriptions of existing classes, it just took them as a new specification and generated them all over again, creating duplicates.

### 过度执行

> I also saw the agent go way overboard because it was too eagerly following instructions (e.g. one of the constitution articles).

### 审查负担

> Spec-kit created a LOT of markdown files for me to review. They were repetitive, both with each other, and with the code that already existed. To be honest, I'd rather review code than all these markdown files.

### 问题规模适配

> An effective SDD tool would at the very least have to provide flexibility for a few different core workflows, for different sizes and types of changes.

### 控制幻觉

> Even with all of these files and templates and prompts and workflows and checklists, I frequently saw the agent ultimately not follow all the instructions.

## MDD 类比警告

> I think another important parallel to look at for spec-as-source in particular is MDD (model-driven development)... I wonder if spec-as-source, and even spec-anchoring, might end up with the downsides of both MDD and LLMs: Inflexibility and non-determinism.

## 总结判断

> I've listed many of my questions about their real world usefulness here. I wonder if some of them are trying to feed AI agents with our existing workflows too literally, ultimately amplifying existing challenges like review overload and hallucinations.

> Are we making something worse in the attempt of making it better? ("Verschlimmbesserung")
