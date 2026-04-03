# Birgitta Böckeler（Martin Fowler 站）— Understanding SDD: Kiro, spec-kit, and Tessl

- **原始 URL**：https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- **作者**：Birgitta Böckeler（Thoughtworks），发表于 martinfowler.com "Exploring Gen AI" 系列
- **与棕地工程的关联**：对三种 SDD 工具的一手评测，明确指出棕地引入的困难，提出 MDD 类比警告

## SDD 三层定义

1. **Spec-first**：先写规范再用 AI 开发，完成后规范可弃
2. **Spec-anchored**：规范作为活文档在功能生命周期中维护
3. **Spec-as-source**：规范是人类唯一编辑的制品，代码永不直接修改

## 对 Kiro 的评估

- 最轻量的 SDD 工具
- 小 bug 修复产生 4 个 user story、16 个验收标准——大炮打蚊子
- 未提及规范的长期维护策略

## 对 Spec-Kit 的评估

- GitHub 出品，CLI + bash 工作流
- 为每个 spec 创建分支——暗示规范生命周期与变更请求绑定而非功能绑定
- 大量 markdown 文件审查负担重、重复冗余
- 代理最终忽略了部分指令，将已有代码描述当新规范重新生成

## 对 Tessl Framework 的评估

- 唯一明确追求 spec-anchored 并探索 spec-as-source 的工具
- 低抽象层（每文件一个规范）减少 LLM 解释步骤
- 从同一规范多次生成代码时观察到非确定性
- 迭代优化规范以提高代码生成可重复性的过程"让人想起写无歧义完整规范的挑战"

## 关键观察

### 虚假控制感（False Sense of Control）
> "Even with all of these files and templates and prompts and workflows and checklists, I frequently saw the agent ultimately not follow all the instructions."

### 棕地引入困难
> "For two of the three tools I tried it also seems to be even more work to introduce them into an existing codebase, therefore making it even harder to evaluate their usefulness for brownfield codebases."

### MDD 平行类比
> "I wonder if spec-as-source, and even spec-anchoring, might end up with the downsides of both MDD and LLMs: Inflexibility and non-determinism."

### Verschlimmbesserung（越改越糟）
> "I can't help but think of the German compound word 'Verschlimmbesserung': Are we making something worse in the attempt of making it better?"

## 结论

spec-first 原则在很多场景确实有价值。但 "spec-driven development" 术语已经语义扩散，部分工具可能在试图将已有人类工作流过于字面地投喂给 AI。
