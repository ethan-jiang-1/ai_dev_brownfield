# Reddit — “We integrated AI into our legacy system and it nearly broke everything”

- **原始 URL**：https://www.reddit.com/r/AI_Agents/comments/1rlfu80/we_integrated_ai_into_our_legacy_system_and_it/
- **作者 / 机构**：r/AI_Agents 社区帖
- **发布日期**：2026-03-05 左右（抓取时显示 1 个月前）
- **与本研究的关联**：低证据等级，但属于少见的“公开带伤口经验帖”。不适合承担结论，适合给 Phase 2 增加真实失败语气和社区层信号。

## 原帖主张

作者说他们把 AI 接进一个运行了 `7` 年的 legacy system，结果差点把事情搞砸。

文中列出的三大失败点是：

- 数据混乱
  - 花了 `6` 周只做清洗，模型才开始可用
- 延迟太高
  - 团队预期 sub-second
  - 实际 `4–8` 秒
- 没人信
  - 老系统积累的团队直觉和肌肉记忆，让 AI 的不同判断很难被接受

## 评论区里最值得记的东西

虽然原帖本身带一点营销味，但评论区有几条很像真实经验：

- “legacy data with no contract”
- “app code that assumes perfect responses”
- “humans who’ve built muscle memory around quirks of the old system”
- “never wire it directly into critical paths”
- “have fallback and circuit breakers”
- “stable API layer over your legacy stack”

## 对本研究的意义

- **支持 `H4`**：
  数据无契约、信任不足、critical path 直连，都是 failure amplifier。
- **支持 `H6`**：
  真正的问题不只是模型，而是 data contract、latency perception 和 human trust。

## 证据等级判断

- 这是一张 `C` 级弱证据卡。
- 不能承担主结论。
- 但可以作为社区层公开失败信号，补“真实伤口感”。
