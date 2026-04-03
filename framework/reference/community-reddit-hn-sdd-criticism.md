# 社区讨论汇编：Reddit & Hacker News 上的 SDD 批评

- **调研日期**：2026-04
- **与棕地工程的关联**：一线开发者对 SDD 的真实反馈——包括维护成本质疑、棕地适用性怀疑、"技术自慰"批评，以及实际使用经验分享。

## Reddit 讨论

### r/ClaudeCode — Spec Kit 效果质疑
- **URL**：https://www.reddit.com/r/ClaudeCode/comments/1ok1qxf/do_spec_driven_development_frameworks_like_github/
- **核心观点**：
  - 规范是否随项目演进保持准确？
  - Claude 输出偏离规范时如何处理？
  - 团队是否花更多时间重写规范而非写代码？
  - 多数用户推荐维护活文档（架构/需求/实现文档）而非僵硬的 spec-kit
  - 维护良好的 CLAUDE.md 文件比静态规范更有效

### r/ClaudeCode — Spec 工作流实际体验
- **URL**：https://www.reddit.com/r/ClaudeCode/comments/1rzh9gr/those_of_you_whove_tried_specbased_workflows_spec/
- **核心观点**：
  - 每次编码会话前规划、会后维护规划文档一致产生更好结果
  - 76K 行 Claude Code 生产代码中，118 个函数运行慢 446x——测试通过但有隐形性能成本

### r/ChatGPTCoding — "技术自慰"
- **URL**：https://www.reddit.com/r/ChatGPTCoding/comments/1o6j1yr/specdriven_development_for_ai_is_a_form_of/
- **核心观点**：SDD 被部分社区成员视为过度工程化的形式主义

### r/ExperiencedDevs — "SDD 和其他烂东西"
- **URL**：https://www.reddit.com/r/ExperiencedDevs/comments/1reiro1/spec_driven_development_and_other_shitty_stuff/
- **核心观点**：经验丰富的开发者对 SDD 的整体性怀疑

### r/vibecoding — "SDD 是唯一可扩展的方式"
- **URL**：https://www.reddit.com/r/vibecoding/comments/1rkh6r7/specdriven_development_is_the_only_way_to_scale/
- **核心观点**：Vibe Coding 有"三个月之墙"——技术债复合增长导致速度崩塌

## Hacker News 讨论

### HN — "SDD 注定失败"
- **URL**：https://news.ycombinator.com/item?id=47422065
- **核心论点**：

> There's nothing that couples the english language specs you've written with the actual code and behaviour of the system — unless your agent is being insanely diligent and constantly checking if the entire system aligns with your specs.

- 自然语言规范无法自动与实际代码行为耦合
- 应该用"真正的、可执行的、可扩展的规范（即自动化测试）"代替
- 建议使用形式化规范而非自然语言以减少歧义

### HN — Fowler SDD 工具讨论
- **URL**：https://news.ycombinator.com/item?id=45610996
- **核心观点**：Martin Fowler 团队 SDD 工具文章引发的讨论

### HN — What SDD Gets Wrong 讨论
- **URL**：https://news.ycombinator.com/item?id=47141366
- **核心观点**：Augment Code 文章引发的 HN 讨论，大量关于文档维护可行性的辩论

### HN — VSDD（Verified SDD）
- **URL**：https://news.ycombinator.com/item?id=47197595
- **核心观点**：验证式 SDD 作为 SDD 缺陷的修补方案

## 社区共识与分歧

### 共识点
1. 文档/规范**必然**会腐化——这是人类行为的结构性问题
2. AI 在棕地中的失败率远高于绿地
3. 某种形式的"先想后做"比纯 vibe coding 好

### 分歧点
1. SDD 是否**值得**其维护成本（尤其在棕地）
2. 自然语言规范 vs 形式化规范 vs 可执行测试——哪个是正确的"规范"载体
3. 规范应该人维护、AI 维护、还是双方共维护
