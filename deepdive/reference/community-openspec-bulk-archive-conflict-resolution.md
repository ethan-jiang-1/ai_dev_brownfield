# OpenSpec 批量归档与 Spec 冲突解决机制

- **URL**: https://playbooks.com/skills/runtime-env/runtime-env/openspec-bulk-archive-change
- **作者**: OpenSpec 社区 / runtime-env
- **日期**: 2026
- **类型**: 社区技能（Skill）

## 批量归档冲突检测

构建 capability → changes 映射，检测同一 capability 被多个 changes 修改的情况：

```
auth -> [change-a, change-b]  ← CONFLICT (2+ changes)
api  -> [change-c]            ← OK (only 1 change)
```

## 冲突解决策略（Agent 驱动）

对每个冲突：

1. **读取冲突双方的 delta specs** 理解各自声称的变更
2. **搜索代码库** 寻找实现证据
3. **确定解决方案**：
   - 仅一方已实现 → 同步该方的 specs
   - 双方均已实现 → 按时间顺序应用（旧先新后，新覆盖旧）
   - 均未实现 → 跳过同步，警告用户

### 示例：仅一方实现

```
Conflict: specs/auth/spec.md touched by [add-oauth, add-jwt]

Checking add-oauth:
- Delta adds "OAuth Provider Integration" requirement
- Searching codebase... found src/auth/oauth.ts implementing OAuth flow

Checking add-jwt:
- Delta adds "JWT Token Handling" requirement
- Searching codebase... no JWT implementation found

Resolution: Only add-oauth is implemented. Will sync add-oauth specs only.
```

### 示例：双方均已实现

```
Conflict: specs/api/spec.md touched by [add-rest-api, add-graphql]

Checking add-rest-api (created 2026-01-10):
- Searching codebase... found src/api/rest.ts

Checking add-graphql (created 2026-01-15):
- Searching codebase... found src/api/graphql.ts

Resolution: Both implemented. Will apply add-rest-api specs first,
then add-graphql specs (chronological order, newer takes precedence).
```

## Archive 目录结构

归档后的变更移至 `openspec/changes/archive/YYYY-MM-DD-<name>/`，保留完整的 proposal、design、tasks 和 delta specs 历史。

## 与棕地工程的关联

在棕地项目中，多个团队并行修改同一业务域的情况极为常见。OpenSpec 的冲突解决通过「检查代码库确定实际实现」的 Agent 驱动策略，避免了盲目合并导致的 spec 与现实脱节。时间顺序应用保证了后来者的意图不被覆盖。关键局限：这依赖 AI 能正确搜索和判断实现证据——在极度耦合的遗留系统中，这一判断本身可能不可靠。
