# phase4-brownfield 判决矩阵底稿

> 状态：执行中
> 用途：给 `round3/25-brownfield 结论收拢与判决矩阵.md` 提供本地底稿，沉淀可复用的判决规则、推荐边界和证据状态

## 一、四级路径

- `N0`
  - 导航优先
- `S1`
  - 最小 durable context stack
- `S2`
  - 增强 stack
- `S3`
  - 平台化 stack

## 二、推荐规则

### 规则 1

- 如果任务主要是短根因链的局部定位和局部修复，默认先用 `N0`

### 规则 1b

- 如果 `symptom/cause` 分离，或 preservation boundary / hidden rules 很难说清，在 `N0` 上局部升到 `S1`

### 规则 2

- 如果任务开始反复进入同一系统，且关键规则不完全在代码里，默认升到 `S1`

### 规则 3

- 如果任务跨模块、跨会话、跨人或跨 agent 接力，默认升到 `S2`
- 对 continuity 任务，`S2` 的关键不是更大记忆，而是 clean handoff / freshness / state separation

### 规则 4

- 如果 `O3` 验证 discipline 太弱，不要急着升更重知识层

### 规则 5

- `S3` 只有在高共享度、高复杂度、高维护纪律同时成立时才值得考虑
- `paper-logiclens-multi-repo-semantic-graph.md`
  - 说明 semantic graph / shared graph substrate 对 multi-repo large systems 确实有吸引力
  - 但这类能力天然依赖更高建设和维护成本，所以更像条件升级项
- `platform-sourcegraph-shared-intelligence-layer.md`
  - 说明 enterprise 产品层也在把 `S3` 讲成 shared intelligence substrate
  - 但同样伴随 feature pruning 和聚焦取舍

## 三、最危险区间

- `B3` 低测试遗留仓
- `T4` 中断后续做
- stale docs + weak validation + no handoff

组合后最容易出现：

- 错知识跨 session 传播
- 错误更自信
- 团队逐步失去信任

## 四、当前已踩实

1. 导航层必要，但不充分。
2. 有效单位更像 stack，而不是单一产品。
3. `T2` 是导航优先区间，但复杂根因链和 `B4` hidden rules 是清晰例外。
4. `T4` 是增强 stack 强区间，而且要包含 clean handoff / state separation。
5. `B3` 是危险型，不是默认收益型。
6. `B4` 是高价值型，但要靠隐性规则、行为协议和治理约束外化，而不是 overview。
7. `S3` 当前不能当默认答案。

## 五、当前仍属强推断

1. `S3` 的真实 ROI 边界；当前更多看到的是技术吸引力，而不是长期团队 ROI 对照
2. `T2 + B4` 从 `N0` 升 `S1` 的频率边界与企业公开对照
3. 多团队共享知识服务相对高质量 `S2` 的净增益

## 六、最短判决版

- 短根因链局部 bug：先导航
- `symptom/cause` 分离或 preservation boundary 难说清：`N0 -> S1`
- 隐性规则不在代码里：升 `S1`
- 经常中断续做 / 多人接力：升 `S2`
- 验证弱：先补验证，不急着建重知识层
- 高共享、高复杂、高纪律：才考虑 `S3`
