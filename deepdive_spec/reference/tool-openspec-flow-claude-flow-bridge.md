# GitHub — scottwilkos/openspec-flow（OpenSpec × Claude-Flow 桥）

- **原始 URL**：https://github.com/scottwilkos/openspec-flow  
- **成熟度**：仓库 **极早期**（stars/forks 很少，截至抓取时）；**仅作探索指针**，生产采用前需自审代码与维护承诺。  
- **与 OpenSpec 协同**：自述为 CLI：**读 OpenSpec proposal/tasks → 生成 work brief → 通过 Claude-Flow 多代理 / swarm 执行**；带并行 batch、YAML flow、MCP。适合作为 **「执行层编排」** 实验，与 OpenSpec **规范 SoT** 分离评估。

## 自述摘要（GitHub About）

> CLI tool bridging OpenSpec change management with Claude-Flow multi-agent automation. Reads OpenSpec proposals/tasks, generates work briefs, and orchestrates implementation via swarm-based agent execution.

## 使用建议

- 若试用：为每个 swarm run **绑定单一 `changes/<id>`**，避免跨 change 混任务。  
- 与 #863 类似：归档阶段 **仍以 CLI 或团队明确流程为准**，勿假设第三方桥接实现与 `openspec archive` 完全一致。

## 交叉引用

- [04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md](../digested/04-规划上游与宪章借用-轻量SpecKit-BMAD触点.md)  
- [07-OpenSpec技术栈总图与采纳路线图.md](../digested/07-OpenSpec技术栈总图与采纳路线图.md)  
