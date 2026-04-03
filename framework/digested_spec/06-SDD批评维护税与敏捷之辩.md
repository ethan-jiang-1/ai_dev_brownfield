# SDD 的批评：维护税、敏捷失速与治理辩护

> **自包含摘要**：社区对 SDD 的意识形态批评（退回瀑布、**BDUF**）；**维护税**——现实快于规范、逆向更新规范成隐形负担及 **AI 污染**；心流破坏、棕地全库扫描耗时与 **Token 成本**；**暴力并行多代理试错**作为对立策略；以及 SDD 支持方 **「治理重于生成」**、在大库修 AI 乱改成本更高的辩护——本篇可单独用于平衡选型演讲。

## 形式主义与瀑布倒退论

Reddit、HN 等场合的批评：过度形式化 SDD 像回到 1990 年代瀑布与 **Big Design Up Front**。

## 维护税与现实脱节

核心批评：**现实变化快于规范**；探索往往在编码与对接中才暴露边缘条件。实现偏离设计时须**回溯更新**所有规范与架构文档——隐形工作量巨大。若滞后，规范成「陈旧谎言」：传统上误导新人；在 SDD 下还会**毒害代理上下文**，使其自信地生成与真系统冲突的代码（**AI 污染**）。另有人认为自然语言规范不如 **TDD/BDD** 可执行测试确定。

## 敏捷失速与代际成本

为中等脚本走「提案→规范→设计→任务→编码」破坏 **心流**；棕地上阶段间反复扫全库索引，时间可能长于直接修；完整多智能体阶段构建可达**数小时**与**百万级 Token**（社区叙事）。

**对立策略**：算力便宜则并行大量代理、弱提示快速试错，人只做评审合并最优分支。

## SDD 阵营辩护：治理重于生成

大企业库中，**生成几百行**容易，但修 **AI 自由黑客** 造成的深层逻辑错误、依赖乱局与跨服务违规，成本**灾难级**；所谓「官僚主义」是控制 **AI 熵增** 的必要摩擦，使数十万行基建仍在人类意图轨道上演进。

## 延伸阅读（同目录）

- 为何需要规范锚点：`01-SDD范式演进与三阶成熟度.md`  
- 选型收束：`07-结论与框架总表.md`

## 本片段引用

54. Thoughtworks — unpacking SDD 2025: https://www.thoughtworks.com/en-us/insights/blog/agile-engineering-practices/spec-driven-development-unpacking-2025-new-engineering-practices  
55. Spec-driven back to the future — Medium (Jérôme Van Der Linden): https://jeromevdl.medium.com/spec-driven-development-back-to-the-future-d71fde8d47cf  
56. HN — Fowler SDD tools: https://news.ycombinator.com/item?id=45610996  
57. Limits of SDD — Isoform: https://isoform.ai/blog/the-limits-of-spec-driven-development  
58. Reddit criticism — technical masturbation: https://www.reddit.com/r/ChatGPTCoding/comments/1o6j1yr/specdriven_development_for_ai_is_a_form_of/  
59. What SDD gets wrong — AugmentCode: https://www.augmentcode.com/blog/what-spec-driven-development-gets-wrong  
60. HN — SDD doomed: https://news.ycombinator.com/item?id=47422065  
62. Reddit — Spec Kit benefits doubts: https://www.reddit.com/r/ClaudeCode/comments/1ok1qxf/do_spec_driven_development_frameworks_like_github/  
63. Reddit — ExperiencedDevs: https://www.reddit.com/r/ExperiencedDevs/comments/1reiro1/spec_driven_development_and_other_shitty_stuff/  
64. Reddit — SDD only way to scale: https://www.reddit.com/r/vibecoding/comments/1rkh6r7/specdriven_development_is_the_only_way_to_scale/  
66. HN — VSDD: https://news.ycombinator.com/item?id=47197595  
