# BMAD Method — Established Projects FAQ（document-project / Quick Flow）

- **原始 URL**：https://docs.bmad-method.org/explanation/established-projects-faq/  
- **机构**：BMAD Method（BMM）  
- **与 OpenSpec 协同**：**官方**说明在 **已存在项目**上何时跑 `document-project`、能否用 Quick Flow——适合作为 **OpenSpec explore 之前** 的「结构化读库」外环；产出应 **喂给** `changes/<id>/` 或 `project.md`，**不替代** OpenSpec delta SoT。

## 是否必须先跑 document-project？（摘录）

**Highly recommended**, especially if:

- No existing documentation  
- Documentation is outdated  
- **AI agents need context about existing code**

可跳过条件（摘录）：

> You can skip it if you have comprehensive, up-to-date documentation including `docs/index.md` or will use **other tools or techniques** to aid in discovery for the agent to build on an existing system.

## 若忘记跑过？

> you can do it **at any time**. You can even do it **during or after** a project to help keep docs up to date.

## Quick Flow 与已建立项目（摘录）

> Quick Flow works great for established projects. It will:

- Auto-detect your existing stack  
- Analyze existing code patterns  
- Detect conventions and ask for confirmation  
- Generate **context-rich spec** that respects existing code patterns  

适用于 **bug fixes and small features**（原文）。

## 代码不规范时（摘录）

Quick Flow 会检测惯例并问：*"Should I follow these existing conventions?"* ——由人选择沿用或立新标准（需在 spec 中记录原因）。

## 交叉引用

- [04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md](../digested/04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md)  
- [04-deepdive-BMAD屎山编排实战.md](../../deepdive/digested_spec_deepdive/04-deepdive-BMAD屎山编排实战.md)  
