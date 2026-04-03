# Brian Foote & Joseph Yoder — Big Ball of Mud (1997/1999)

- **原始 URL**：https://www.laputan.org/mud/mud.html
- **PDF**：https://joeyoder.com/PDFs/mud.pdf
- **作者**：Brian Foote, Joseph Yoder (University of Illinois)
- **发布日期**：1997 (PLoP '97)，1999 (*Pattern Languages of Program Design 4*)
- **与棕地工程的关联**：Big Ball of Mud 是对遗留系统最诚实的架构描述——承认这种「反模式」在实践中是**最常见的软件架构**。

## 定义

> A Big Ball of Mud is a **haphazardly structured, sprawling, sloppy, duct-tape-and-baling-wire, spaghetti-code jungle**. These systems show unmistakable signs of unregulated growth, and repeated, expedient repair.

## 核心特征

1. **无节制的增长**（Piecemeal Growth）：系统在持续的权宜补丁中膨胀
2. **信息混杂共享**（Promiscuous Information Sharing）：远距离组件之间的全局数据共享
3. **结构侵蚀**（Structural Erosion）：原有架构已无法识别
4. **紧耦合**：组件间无清晰边界
5. **重复冗余**：代码在系统中到处复制

## 六个相关模式

1. **Big Ball of Mud** — 架构消失的结果
2. **Throwaway Code** — 原型代码进入生产
3. **Piecemeal Growth** — 逐步增长导致的无序
4. **Keep It Working** — 「别碰它」心态
5. **Sweeping It Under the Rug** — 隐藏复杂性而非解决
6. **Reconstruction** — 最终不得不重建

## 为什么重要

Foote 和 Yoder 的核心洞察：Big Ball of Mud 不是少数团队的失败，而是软件开发中**最常见的结果**。他们不是简单地将其定义为反模式并批评，而是分析了**导致它出现的力量**：

- 时间和预算压力
- 需求变化
- 开发者流动
- 缺乏前期设计
- 系统成功后的持续扩展

## 与 AI 时代棕地工程的关联

- AI 面对的大多数遗留系统本质上就是 Big Ball of Mud
- AI 的「上下文窗口」无法容纳整个 Mud Ball 的复杂度
- Vibe Coding 可能加速 Big Ball of Mud 的形成（更快的无序增长）
- 理解 Big Ball of Mud 的成因是设计有效 Harness 的前提
