# 执行计划：术语归一到 `repository-scoped durable context for coding agents`

> 状态：进行中
> 创建日期：2026-04-07
> 适用目录：`rev_spec_study/study_aider_vs_wiki/`

---

## 目标

把这组研究从历史题目 `Aider vs Wiki`，收束到一个更适合 `2025-2026` coding agent 语境、且与外部正式说法更一致的总术语：

- **总术语**：`repository-scoped durable context for coding agents`
- **中文建议**：`面向 coding agents 的仓库范围持久上下文`

这个计划的重点不是抹掉研究演化过程，而是：

1. 保留早期探索痕迹
2. 明确哪些词是历史阶段用语
3. 明确哪些词是当前正文应优先使用的正式口径
4. 避免让读者把 `repo map`、`wiki`、`repo-local`、`memory` 混成一个东西

---

## 已确认的术语口径

### A. 可以直接当外部正式术语引用

- `repo map` / `repository map`
- `AGENTS.md`
- `CLAUDE.md`
- `repository custom instructions`
- `repository-scoped memory`
- `validation`
- `harness`

### B. 可以作为本研究当前主口径

- `repository-scoped durable context for coding agents`

使用原则：
- 它是本研究当前采用的总称
- 它不是我方声称“全行业唯一官方统一品类名”
- 它比 `wiki`、`repo-local durable context stack` 更稳，因为能覆盖：
  - repo 内文件
  - 仓库范围的 memory
  - 与 coding agent 配套的验证/执行闭环

### C. 只适合做子集或阶段性用语

- `wiki`
  - 只用于指早期“独立 code wiki 产品”，或解释研究题目来源
- `repo-local`
  - 只用于指“物理上就在仓库里、与代码一起版本化”的文件性工件
  - 不能再拿它当整个研究对象的总称
- `durable context stack`
  - 保留为研究内部归纳词
  - 后续正文第一次出现时，应说明它是研究抽象，不是假装外部统一正式名词

---

## 写作规范

后续回写时，统一遵守：

1. 入口文件先讲一句：
   - 目录名仍沿用历史命名 `study_aider_vs_wiki`
   - 当前正式总口径已经升级为 `repository-scoped durable context for coding agents`
2. 首次出现 `wiki` 时，要标明它是：
   - 早期产品层用语；或
   - 历史研究标题遗留词
3. 首次出现 `repo-local` 时，要标明它只是：
   - `repository-scoped durable context` 的一个重要子集
4. 首次出现 `durable context stack` 时，要标明它是：
   - 本研究的结构化归纳词
5. `repo map` 保持不改，因为这是外部稳定术语

---

## 执行范围

### 第一层：必须先统一的入口文件

- `README.md`
- `00-INDEX.md`
- `plan/` 下本计划文件

### 第二层：当前对外结论文件

- `final_result_short/*`
- `final_result_detailed/*`

目标：
- 让读者一进目录就不会再把研究对象理解成“wiki 产品 vs Aider”

### 第三层：round2 / round3 的关键收口文稿

- `round2/11-强论点版总稿.md`
- `round2/19-brownfield 最小 durable context stack 与成立条件.md`
- `round2/20-社区与开源采纳证据补强.md`
- `round3/26-brownfield 验证升级最终总稿.md`
- `round3/27-知识文件的组织方式与内容优先级.md`
- `round3/28-四个悬而未决的边界问题.md`

目标：
- 保留历史演化叙事
- 但让最后收口时的总称稳定一致

### 第四层：round1 / reference 的历史材料

原则：
- 不做“把历史全部重写成现在口径”
- 只在必要入口处加注释或回链
- 保留研究演进痕迹

---

## 目录命名原则

- 当前目录名 **不改**
- 保持 `study_xxx` 形式
- `study_aider_vs_wiki` 作为历史研究题目继续保留

如果未来确实要做更贴近当前口径的平行目录，新名字也应保持 `study_xxx` 格式，例如：

- `study_repository_scoped_durable_context_for_coding_agents`

但这不是当前动作。

---

## 执行步骤

1. 先更新 `README.md` 和 `00-INDEX.md`
2. 再统一 `final_result_short/` 和 `final_result_detailed/` 的总称与术语表
3. 再回扫 `round2/round3` 的关键收口文稿
4. 最后评估是否需要给 `round1/reference` 增加“历史术语说明”

---

## 完成标准

- 入口文件不再把研究对象写成单纯的 `wiki / knowledge base`
- 读者能明确分清：
  - `repo map`
  - `repository-scoped durable context for coding agents`
  - `repo-local` 子集
  - `wiki` 历史用语
- 目录名保留历史连续性，不强行重命名
