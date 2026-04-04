# Qodo Cover README

- 原始链接：https://raw.githubusercontent.com/qodo-ai/qodo-cover/main/README.md
- 来源类型：oss
- 作者或机构：Qodo
- 发布时间：README 当前版本；维护状态更新写明 2025-06-15
- 适用主轴：05-测试安全网与行为恢复

## 核心摘录

> "Qodo Cover aims to help efficiently increase code coverage, by automatically generating qualified tests to extend code coverage."

> "Qodo Cover can run in your GitHub CI workflow or locally as a CLI tool."

> "This repository is no longer maintained. Please fork it if you wish to continue development or use it in your own projects."

> "Check test flakiness, e.g. by running 5 times as suggested by TestGen-LLM"

## 这份材料说明了什么

- qodo-cover 体现了 TestGen-LLM 路线中很重要的一层：测试不是生成完就算，而是要跑、看覆盖率、检查 flaky。
- 它同时支持本地 CLI 与 CI，这意味着这条路线是可以工程接入的，不只是论文原型。
- 但 README 也明确写出项目已停止维护，这一点很关键，不能再把它写成活跃主流方案。

## 为什么可信

- 官方 README 对产品目标、运行方式、Roadmap 和维护状态均有直接说明。

## 对 `rev_spec` 的帮助

- 可以把 `05` 里的 qodo-cover 从“正面案例”修正为“有价值但已停维护的开源实现”。
- 也支撑“测试生成要靠执行与过滤闭环，而不是纯 prompt 产物”。

## 需要继续核实的点

- 与 qodo-ci / 商业版之间的能力迁移关系。
- 在现代模型下，这套流程相对 newer test-generation 方法的竞争力。
