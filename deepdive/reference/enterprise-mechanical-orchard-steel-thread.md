# Mechanical Orchard — 行为规约与 Steel Thread 大型机现代化

- **原始 URL**：
  - https://pulse2.com/mechanical-orchard-profile-rob-mee-interview/ (CEO 访谈)
  - https://www.mechanical-orchard.com/platform (Imogen 平台)
  - https://www.mechanical-orchard.com/restoring-confidence-in-modernizing-mainframes
- **作者**：Rob Mee (CEO), Mechanical Orchard
- **发布日期**：2024-2026
- **与棕地工程的关联**：企业级大型机现代化的标杆实践，核心哲学是「运行中的系统比源码更好的规范」。

## 公司背景

- **创始人**：Rob Mee (CEO), Matthew Work (COO), Dan Podsedly (VP R&D)——均为前 Pivotal Labs 高管
- **成立**：2022 年，San Francisco
- **融资**：$7M 种子轮 + $24M A 轮 = $31M 总融资
- **团队**：50 人，分布在英国、爱尔兰、意大利、德国
- **目标市场**：71% 的 Fortune 500 仍依赖大型机，支撑约 $13 万亿年收入

## 核心方法论：行为规约

与传统「lift and shift」代码翻译方法根本不同：

> This approach **doesn't focus simply on translating old code to new, but actually gets to grips with the behavior of the system** and then rewrites it piece by piece very quickly.

### 三步法

1. **Analyze and Comprehend**
   - 研究现有系统的实际运行方式
   - 选择一个关键工作负载
   - 创建**行为测试**，捕获工作负载的实际操作和在更广泛系统中的关系

2. **Recreate and Deliver Incrementally**
   - 在云环境中用现代语言重写工作负载
   - 以自动化测试为指导
   - 使用实际数据流进行**性能和功能等效性测试**

3. **Accelerate and Innovate Safely**
   - 后续工作负载基于积累的知识加速部署
   - 持续监控和测试，验证与生产系统的性能一致

### Steel Thread 策略

选择一条贯穿系统的关键业务路径（「钢线」），端到端地验证行为等效性，而不是试图一次性迁移整个系统。这与 Martin Fowler 的 Strangler Fig 模式异曲同工。

## Imogen 平台

端到端技术平台，结合：
- 行为规约方法论
- AI 能力（代码理解、模式识别、文档生成）
- 持续闭环反馈和测试

## 核心哲学

**运行中的系统是比源码更好的规范**——这一观点直接对应 Feathers 的 Characterization Tests 理念：不是验证「正确性」，而是锁定「当前行为」。

## 典型试点

- 6-8 周完成一个试点
- 选择有明确输入/输出的应用组件
- 在隔离沙箱中用各种输入测试
- 与遗留系统并行运行直到达到等效性

## 公共部门

专门针对联邦/政府大型机系统的现代化服务，这些系统通常有最严格的合规要求和最深的遗留依赖。
