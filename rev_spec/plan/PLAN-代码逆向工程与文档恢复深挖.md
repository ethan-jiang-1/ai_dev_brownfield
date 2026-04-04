# 代码逆向工程与文档恢复深挖计划

> 状态：拟定中
> 计划目录：`rev_spec/plan/`
> 证据目录：`rev_spec/reference/`
> 目标产出：1 份计划 + 1 个 reference 证据库 + 1 组 deep research 扩写文章

## 核心原则

这轮工作不是重复整理已有笔记，而是把 [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/) 里的主题，升级为一套可追溯、可继续投喂 AI、可支撑后续棕地研究的证据化资料库。

计划中的每个重要论断，后续都必须能回指到：

- 官方文档 / 官方博客 / 官方仓库
- 知名企业或咨询公司的公开实践
- 有持续热度的开源项目
- 有行业影响力的 KOL 观点
- 必要时再用社区讨论做旁证，而不是当作唯一依据

## 已有上下文与当前缺口

现有 `digested` 已经完成第一轮主题切片，核心输入包括：

- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/01-棕地逆向总问题与全流水线鸟瞰.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/01-棕地逆向总问题与全流水线鸟瞰.md)
- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/02-上下文工程-扁平化摄取与Repo-Map.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/02-上下文工程-扁平化摄取与Repo-Map.md)
- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/03-AST与语义锚点-动态记忆与类型解析.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/03-AST与语义锚点-动态记忆与类型解析.md)
- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/04-Wiki与知识库化-宏观架构文档.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/04-Wiki与知识库化-宏观架构文档.md)
- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/05-架构可视化-C4与多模态图表.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/05-架构可视化-C4与多模态图表.md)
- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/06-测试安全网-表征测试与形式化.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/06-测试安全网-表征测试与形式化.md)
- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/07-规范驱动-SDD框架对比与OpenSpec-spec-gen.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/07-规范驱动-SDD框架对比与OpenSpec-spec-gen.md)
- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/08-编码智能体编排-Claude-Aider-Cursor.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/08-编码智能体编排-Claude-Aider-Cursor.md)
- [`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/09-参考文献合并索引.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/09-参考文献合并索引.md)

这些内容已经足以构成研究骨架，但仍有明显缺口：

- 部分论断仍偏二手转述，缺原始出处摘录
- 若干项目和论文只提到名称，尚未核到 primary source
- 部分指标、命令、规模数字可能已过时，需要重新核实
- Google Code Wiki、FSoft CodeWiki、OpenDeepWiki、open-repo-wiki 等品牌与路线容易混淆
- 目前还没有一个按来源类型归档的 `reference` 证据库

## 信息源优先级

后续 deep research 一律按以下优先级取材：

1. 官方一手资料：项目官网、官方文档、GitHub 仓库 README / docs / issues / discussions、官方博客、论文原文
2. 知名企业/平台：Google、GitHub、OpenAI、Microsoft、AWS、NVIDIA、Snowflake 等公开技术文章与案例
3. 咨询与工程思想领袖：Thoughtworks、Martin Fowler、Mechanical Orchard、EPAM、Hashrocket 等
4. KOL / 实战派作者：与 AI coding、legacy modernization、SDD、agent orchestration 相关的持续输出者
5. 热门开源：star、release、issue 活跃度较高，且有真实用户采用迹象的项目
6. 社区讨论：Reddit、HN、论坛只用于发现问题、补充实战摩擦和交叉验证

### 信息源画像与检索提醒

为避免后续搜索只停留在“搜到名字”，每个主轴都尽量覆盖以下来源画像：

- 官方维护者视角：项目主页、维护者博客、版本说明、设计文档、官方 issue / discussion
- 原始研究视角：论文、技术报告、基准、方法学原文，而不是二手总结
- 工程落地视角：企业案例、真实仓库、演讲、迁移复盘、生产实践文章
- 生态对比视角：同类工具之间的能力边界、输入输出差异、维护状态与采用迹象
- 摩擦与反例视角：失败案例、局限说明、争议 issue、弃坑信号、过时命令或失效路线

执行时优先回答“谁最接近一手事实”，再回答“谁说得最响”。

## 研究主轴

本轮深挖建议分为 8 个主轴，和现有 `digested` 一一对应，但不机械照抄原文，而是补足证据、案例、反例与方法论。

### 00-基础篇：棕地逆向与文档恢复的方法学总纲

目的：
建立整套研究的共同前提，说明为什么“整仓拼接给 LLM”不足以支撑复杂遗留系统的再理解。

重点问题：

- 棕地逆向、文档恢复、spec recovery、architecture recovery 之间的关系是什么
- 为什么需要从上下文工程走向 AST、Wiki、测试和规范闭环
- 哪些观点来自论文，哪些来自企业工程实践，哪些只是社区共识

### 01-上下文工程与仓库摄取

对应输入：
[`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/02-上下文工程-扁平化摄取与Repo-Map.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/02-上下文工程-扁平化摄取与Repo-Map.md)

重点问题：

- repomix、gitingest、code2prompt、llm-context、Aider Repo Map 的能力边界与适用场景
- 长上下文窗口为什么仍不能替代切片、骨架图谱与选择性展开
- 可信来源中是否有真实 token 成本、规模上限、效果差异的公开证据

### 02-AST、语义锚点与类型解析

对应输入：
[`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/03-AST与语义锚点-动态记忆与类型解析.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/03-AST与语义锚点-动态记忆与类型解析.md)

重点问题：

- tree-sitter 在逆向恢复中的基础设施价值是什么
- CodeMEM、TreeDiff、Dossier、polyglot_ls 各自解决的是哪类上下文问题
- 现有笔记里的效果数字和论文表述哪些能被原文核实，哪些需要降格成“待验证线索”

### 03-Wiki 化、知识库化与 Repo-to-Docs

对应输入：
[`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/04-Wiki与知识库化-宏观架构文档.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/04-Wiki与知识库化-宏观架构文档.md)

重点问题：

- Google Code Wiki、FSoft CodeWiki、OpenDeepWiki、open-repo-wiki 的定位差异
- 从代码到 Wiki 的流水线，哪些是研究原型，哪些已可工程落地
- 可视化、RAG、Mermaid、聊天问答在这些系统里分别扮演什么角色

### 04-架构恢复与可视化

对应输入：
[`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/05-架构可视化-C4与多模态图表.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/05-架构可视化-C4与多模态图表.md)

重点问题：

- C4 为什么适合作为逆向后的人类可读产物
- Swark、c4-diagram-generator、Eraser、论文型 SAD 生成方法各自的输入、输出和局限
- 哪些工具更偏演示，哪些适合持续集成或持续更新文档

### 05-测试安全网与行为恢复

对应输入：
[`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/06-测试安全网-表征测试与形式化.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/06-测试安全网-表征测试与形式化.md)

重点问题：

- Characterization Tests 在 AI 改码之前为什么几乎是必需的
- TestGen-LLM、qodo-cover、UnitTenX、形式化方法在棕地测试恢复里如何分层协作
- 有哪些企业或高质量开源案例真正把这套思路跑起来了

### 06-规范恢复、SDD 与 spec-from-code

对应输入：
[`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/07-规范驱动-SDD框架对比与OpenSpec-spec-gen.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/07-规范驱动-SDD框架对比与OpenSpec-spec-gen.md)

重点问题：

- Spec-Kit、BMAD、OpenSpec 在 brownfield 场景下到底怎么分工
- spec-gen 这类“从现有代码逆出规范”的路线是否足够成熟，证据来自哪里
- OpenSpec 当前命令、工作流、归档机制需要如何对齐最新官方材料

### 07-智能体编排与工具分工

对应输入：
[`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/08-编码智能体编排-Claude-Aider-Cursor.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/08-编码智能体编排-Claude-Aider-Cursor.md)

重点问题：

- Claude Code、Aider、Cursor、MCP 工具链在遗留系统上的分工边界
- 什么情况下该用高自主 Agent，什么情况下必须转向外科手术式精修
- 可信来源里是否有真实团队给出迁移、重构、回滚、成本方面的公开经验

### 08-综合路线图：从仓库理解到可持续文档恢复

对应输入：
[`/Users/bowhead/ai_dev_brownfield/rev_spec/digested/01-棕地逆向总问题与全流水线鸟瞰.md`](/Users/bowhead/ai_dev_brownfield/rev_spec/digested/01-棕地逆向总问题与全流水线鸟瞰.md)

重点问题：

- 如何把摄取、AST、Wiki、图谱、测试、规范、Agent 串成一条完整路线
- 哪些环节最适合先做 exploratory research，哪些必须在 evidence 足够后再定论
- 最终产出如何组织，才能被下一轮 deep research 反复利用

## 每个主轴的默认打靶维度

为避免各篇只写成“工具清单”或“概念综述”，后续每个主轴默认都从以下维度打靶；具体篇章可按主题裁剪，不必机械全写：

1. 机制原理：它到底解决哪类逆向/恢复问题，核心输入输出是什么
2. 工程接入：如何接入真实遗留仓库，前置条件、依赖、切片方式、CI 或工作流位置是什么
3. 证据强度：哪些结论来自官方/论文，哪些只是案例经验，哪些仍只能标记为“待验证线索”
4. 适用边界：适合什么仓库规模、语言栈、文档缺口与团队成熟度，不适合什么场景
5. 失败模式：常见混淆、误用方式、品牌混名、过时命令、生成幻觉、信息漂移、维护断裂
6. 与上下游关系：它在整条恢复流水线里处于哪一层，依赖什么，又为后续什么环节提供产物

如果遇到特别值得深挖的主题，可额外追问：

- 冷启动怎么做
- 冲突或多方案竞争时怎么裁决
- 成本是否有公开数据
- 人工校准点在哪里
- 如何持续更新而不是一次性生成

## 研究方法

每个主轴都按同一套方法推进：

1. 先回读 `rev_spec/digested` 中对应片段，列出待核实主张、待扩展问题和候选关键词
2. 以官方资料为起点做 Web 深挖，再向企业案例、KOL、热门开源延展
3. 搜到高价值原文后，立即沉淀为 `rev_spec/reference/*.md`
4. 每个 `reference` 文件至少包含：原始 URL、作者/机构、日期、关键摘录、可信度判断、与当前主轴的关系
5. 将同一主题的多份证据交叉比对，清理冲突表述与过时说法
6. 在证据足够后，再写对应的 deep research 扩写文档，且每个关键判断都回链本地 `reference`
7. 写作时优先回答“能否落到遗留仓库实践”，而不只停留在概念定义或功能罗列
8. 如果某个说法只有社区讨论或二手转述支撑，则显式降格，不写成确定事实

```mermaid
flowchart LR
digestedNotes[digested主题片段] --> questionList[待核实问题]
questionList --> trustedSources[可信来源检索]
trustedSources --> referenceVault[reference证据库]
referenceVault --> synthesisDocs[deep research扩写]
```

## 单篇 deep research 推荐结构

为提高复用性，后续 `rev_spec/deepdive/` 下各篇尽量按统一骨架组织，但允许按主题删减：

1. 问题定义：这一篇试图恢复什么认知缺口，和棕地逆向/文档恢复的关系是什么
2. 机制与路线：核心方法、关键工具、输入输出、与同类路线的差异
3. 工程落地：在真实仓库中的接入点、人工校准点、持续更新机制
4. 证据与反例：官方、论文、企业、开源、社区各自提供了什么支撑或反证
5. 适用边界：适合的项目类型、规模、语言栈、治理成熟度，以及明显不适配场景
6. 与整体流水线的关系：它和上下文工程、AST、Wiki、测试、规范、Agent 的接口是什么
7. 开放问题：当前仍未证实、需要继续补证据或等待生态成熟的点

这样可以保证每篇文章既能单独投喂 AI，也能在全局路线图里找到位置。

## 证据库规范

`rev_spec/reference/` 中的文件命名统一为：

- `official-机构或项目-主题.md`
- `enterprise-公司或咨询-主题.md`
- `kol-作者-主题.md`
- `oss-项目-主题.md`
- `paper-标题缩写.md`
- `community-平台-主题.md`

每份参考文件都应包含：

- 原始链接
- 来源类型
- 作者或机构
- 发布时间
- 核心摘录
- 为什么可信
- 对 `rev_spec` 哪个主轴有帮助
- 需要继续核实的点

## 目标产出结构

```text
rev_spec/
  plan/
    PLAN-代码逆向工程与文档恢复深挖.md
  reference/
    official-google-code-wiki.md
    official-tree-sitter-overview.md
    enterprise-thoughtworks-ai-native-engineering.md
    kol-fowler-sdd-tools.md
    oss-repomix-overview.md
    paper-codemem.md
    ...
  deepdive/
    00-目录与阅读顺序.md
    00-方法学总纲.md
    01-上下文工程与仓库摄取深挖.md
    02-AST与语义锚点深挖.md
    03-Wiki与知识库化深挖.md
    04-架构恢复与可视化深挖.md
    05-测试安全网与行为恢复深挖.md
    06-规范恢复与SDD深挖.md
    07-智能体编排深挖.md
    08-综合路线图.md
```

## 执行顺序

建议按以下顺序推进，而不是并行乱搜：

1. 先打底：00、01、02
2. 再补文档化形态：03、04
3. 再补治理与可落地性：05、06、07
4. 最后收束为 08 综合路线图

这样能先把“理解仓库”的证据补齐，再去讨论“如何让 AI 安全地持续介入”。

## 任务清单

- `rs-00`：建立 `rev_spec/reference/` 证据文件模板与命名规则
- `rs-01`：为 01/02 主轴补齐上下文工程、token 规模、AST primary source
- `rs-02`：为 03/04 主轴补齐 Wiki、图谱、架构恢复 primary source
- `rs-03`：为 05 主轴补齐 Characterization、TestGen-LLM、UnitTenX 证据
- `rs-04`：为 06 主轴补齐 OpenSpec、Spec-Kit、BMAD、spec-gen 最新官方资料
- `rs-05`：为 07 主轴补齐 Claude Code、Aider、Cursor、MCP 编排可信案例
- `rs-06`：输出 `rev_spec/deepdive/00-08` 深挖文稿并链接 `reference`
- `rs-07`：复核所有引用，清理二手转述、过时命令和品牌混淆

## 完成标准

计划执行完成时，应满足：

- `rev_spec/reference/` 已形成可复用证据库，而非零散收藏夹
- 每篇 deep research 都是自包含文章，可单独投喂
- 每篇关键结论都能回溯到可信来源
- 对“热门开源 / KOL / 企业案例 / 官方材料”有清晰分层，不混写
- 对尚未证实的说法显式标记“待验证”，不把线索写成事实
