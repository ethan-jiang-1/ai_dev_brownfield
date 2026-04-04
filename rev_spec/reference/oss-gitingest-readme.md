# Gitingest README

- 原始链接：https://raw.githubusercontent.com/coderamp-labs/gitingest/main/README.md
- 来源类型：oss
- 作者或机构：Coderamp Labs / Gitingest
- 发布时间：README 当前版本，未单列发布日期
- 适用主轴：01-上下文工程与仓库摄取；09-选型对照表；10-工具画像与输入输出速览

## 核心摘录

> "Turn any Git repository into a prompt-friendly text ingest for LLMs."

> "You can also replace `hub` with `ingest` in any GitHub URL to access the corresponding digest."

> "Easy code context: Get a text digest from a Git repository URL or a directory"

> "summary, tree, content = ingest(\"path/to/directory\")"

## 这份材料说明了什么

- Gitingest 的定位非常直接：它不是长期知识库，也不是结构分析器，而是把仓库快速转成 LLM 易消费的文本 digest。
- 它的输入既可以是本地目录，也可以是 GitHub URL，甚至可以只取子目录。
- README 明确给出了三个核心输出位：`summary`、`tree`、`content`，这对理解它“到底产出什么”很关键。
- 它同时提供 Web、CLI、Python 包和浏览器扩展，说明它的用户体验重点是“低摩擦获取上下文”。

## 为什么可信

- 官方 README，直接描述产品定位、使用入口、输入方式和输出结构。
- 对“它到底是个什么工具、怎么用”这类问题，README 属于一手材料。

## 对 `rev_spec` 的帮助

- 可以补足 `01` 中 Gitingest 的一手依据，不再只把它当作与 repomix 相邻的名字。
- 也适合用于 `09` 和 `10` 说明：Gitingest 更偏“快速 ingest 服务”，不是深层结构理解或持续治理工具。

## 需要继续核实的点

- 大仓上的切片质量与 token 控制策略。
- 与 repomix、Aider Repo Map 在真实遗留系统任务上的效果差异。
