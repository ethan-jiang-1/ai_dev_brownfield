# Spec Kit 宪章在遗留系统中的实操

> **自包含深挖**：本篇聚焦 GitHub Spec Kit 在**已有遗留系统**上的落地实操——宪章（constitution.md）的棕地特有条目如何编写、四阶段流水线如何嫁接到已有 CI/CD、AIDE 行为等效性网关如何在零测试覆盖的系统上冷启动、DocGuard 合规约束如何映射 CWE/OWASP、以及宪章的组织所有权与变更治理。每一个论断都锚定到公开案例与一手信息源。

---

## 一、棕地语境回顾

Spec Kit 的设计哲学将 AI 视为「需要无歧义字面指令的结对程序员」，通过 CLI 对编码代理施加**严格阶段控制**。但它的教程和演示几乎全部面向绿地场景。Martin Fowler 在亲身试用后直言：

> For two of the three tools I tried it also seems to be even more work to introduce them into an existing codebase, therefore making it even harder to evaluate their usefulness for brownfield codebases.

> 参见：[kol-fowler-sdd-tools-evaluation.md](../reference/kol-fowler-sdd-tools-evaluation.md)

棕地系统的特殊性在于：代码已经存在、架构已经定型、团队已经有 CI/CD 流水线和审批流程。Spec Kit 的引入不能「另起炉灶」，必须嫁接到已有基础设施上。EPAM 的 28 万行门户案例是目前公开的最大规模棕地实战：

> "Clean examples work beautifully for greenfield projects, but most teams operate on brownfield codebases shaped by months of evolving decisions, developers making tradeoffs, competing patterns, and non-negotiable quality standards."

> 参见：[enterprise-epam-spec-kit-brownfield-portal.md](../reference/enterprise-epam-spec-kit-brownfield-portal.md)

---

## 二、实现深挖

### 2.1 Constitution 实战：棕地特有条目

宪章（`.specify/memory/constitution.md`）是 Spec Kit 的基石——所有后续阶段的 AI 行为锚点。在绿地项目中，宪章通常只需写技术栈偏好和编码规范。**在棕地中，宪章必须额外承载三类「遗留系统防御性约束」**：

#### 类别一：代码复用与反重复造轮策略

EPAM 发现 AI agent 的默认行为是「写优于读」——它会生成新代码而不是复用已有组件：

> "Its default behavior is to produce new code instead of reusing existing components. During implementation, it even created a new 'email-service' directory with duplicate implementation rather than referencing the existing code."

**宪章条目示例**（来自 EPAM 实战）：

```markdown
## Core Principles — Code Reuse

- Code duplication is prohibited.
- You MUST search for existing functions before creating a new one.
- If no reusable functions exist, a new one may be introduced.
- This rule is especially critical for:
  - *-data-client (database access layer)
  - *-api-client (external HTTP service access layer)
  - shared UI components in packages/ui/
```

**对于混合 Java/COBOL/Python 微服务群的扩展**：

```markdown
## Cross-Stack Reuse Policy

- Before creating any new utility function, search across ALL service repositories:
  - Java services: check common-lib/src/main/java/util/
  - Python services: check shared/utils/ and shared/clients/
  - COBOL copybooks: check COPYLIB/ for existing business rule implementations
- When a business rule already exists in COBOL, create a thin wrapper/adapter
  rather than re-implementing the logic in Java/Python.
- NEVER re-implement currency rounding, date calculation, or tax computation
  that already has COBOL golden-source implementations.
```

#### 类别二：架构阻断与禁止模式

LLM 的训练数据中充满了「标准」模式（service layer、middleware chain、abstract factory），但你的遗留系统可能有意识地选择了不同路径。EPAM 的经历：

> "Without explicit instructions, the agent naturally defaults to these common conventions instead of your project's specific architecture."

**宪章条目示例**：

```markdown
## Architecture Constraints — What We Do NOT Use

- NO service layer between routers and data clients.
  Our API implementation structure:
  Router → Data Client / API Client directly.
  Simple logic stays in router; complex logic in data clients.
- NO abstract factory pattern for database connections.
  We use a singleton connection pool initialized in app bootstrap.
- NO ORM for the legacy Oracle tables (schema owned by COBOL batch).
  Use raw SQL with parameterized queries through our db-query-builder.
- NO GraphQL. All new APIs are REST following our OpenAPI 3.0 conventions.
```

**针对遗留系统的「禁止从通用模式推断」条目**：

```markdown
## Anti-Hallucination Rules

- Do NOT infer database schema from entity names.
  Always read the actual migration files or DDL scripts in db/migrations/.
- Do NOT assume microservice boundaries from package names.
  Consult docs/service-map.md for actual service ownership.
- Do NOT add new dependencies without checking package-lock.json / pom.xml
  for existing alternatives that serve the same purpose.
- When encountering undocumented behavior, add a TODO comment rather than
  guessing the intent and implementing a "fix".
```

#### 类别三：遗留系统特有的安全与合规约束

在金融/医疗等强监管棕地中，宪章需要显式编码安全原则。Constitutional SDD 论文（Marri, 2026）提供了形式化框架：

> "A versioned document encoding non-negotiable requirements as machine-readable principles with explicit CWE vulnerability mappings, enforcement levels (MUST/SHOULD/MAY), and rationale."

**银行遗留系统宪章安全条目示例**（来自论文案例）：

```markdown
## Security Constitution — CWE-Mapped Principles

### SEC-002: SQL Injection Prevention (CWE-89)
- Level: MUST
- Constraint: Database queries MUST use parameterized statements or ORM
- Pattern: Use SQLAlchemy ORM for new code; legacy stored procedures
  accessed through sp_executor wrapper with bind variables ONLY
- Rationale: Legacy system has 47 stored procedures; new code must not
  introduce injection vectors around them

### SEC-010: Authorization (CWE-862/863)
- Level: MUST
- Constraint: Every resource access MUST verify user permissions
- Pattern: Call auth_middleware.check_ownership(user_id, resource_id)
  before returning any customer-scoped data
- Rationale: Legacy API had 3 IDOR vulnerabilities fixed in 2023;
  this constraint prevents regression

### SEC-015: Log Sanitization (CWE-532)
- Level: MUST
- Constraint: Log entries MUST NOT contain passwords, tokens, PII
- Pattern: Use LogSanitizer.redact() wrapper; never log request bodies
  from /auth/* or /payment/* endpoints directly
```

论文实证显示，这种宪章级约束将 AI 生成代码的安全缺陷降低 **73%**，安全审查迭代从 4 次减少到 1 次。

> 参见：[paper-constitutional-sdd-security.md](../reference/paper-constitutional-sdd-security.md)

#### 宪章编写的实操陷阱

EPAM 总结了两条关键教训：

1. **避免引用外部标准全文**：写 "follow RFC 9457" 会导致 LLM 假定完全合规并提出冲突实现。应该写你**实际遵循的部分**。

2. **使用精确术语**：如果系统不使用数据库事务，不要在宪章中使用 "transaction" 一词——LLM 会按 ACID 属性实现。

Constitutional SDD 论文补充了第三条：

3. **Context 窗口管理**：全量 15 条原则一次性注入时合规率仅 78%；每次只选 3-5 条相关原则时合规率升至 96%。棕地宪章应当**模块化**，按领域分区（安全、架构、编码风格、遗留集成），让流水线各阶段只加载相关区块。

---

### 2.2 四阶段在已有 CI/CD 上的嫁接

Spec Kit 的核心流水线是 `/specify → /plan → /tasks → /implement`，但企业团队已有 Jenkins/GitLab CI 体系。嫁接的关键不是替换已有流水线，而是**在已有流水线的「代码提交」之前插入一个前置规范层**。

#### 嫁接模型

```
┌─────────────────────────────────────────────────────────────────┐
│  已有 CI/CD 流水线（Jenkins / GitLab CI / GitHub Actions）       │
│                                                                 │
│  feature-branch → build → test → lint → security-scan → deploy │
│                                                                 │
│       ↑ 代码提交点                                              │
│       │                                                         │
│  ┌────┴──────────────────────────────────────────┐              │
│  │  Spec Kit 前置层（开发者本地 + PR 检查）       │              │
│  │                                               │              │
│  │  /specify → /plan → /tasks → /implement      │              │
│  │       ↑          ↑         ↑                  │              │
│  │  constitution.md（从 repo 根目录读取）         │              │
│  │                                               │              │
│  │  产出：.specify/ 目录下的 md 文件              │              │
│  │  → 与代码一起提交到 feature branch             │              │
│  └───────────────────────────────────────────────┘              │
│                                                                 │
│  PR 阶段新增检查：                                               │
│  ✓ spec.md 存在且与变更对齐                                      │
│  ✓ plan.md 经架构师 approve                                      │
│  ✓ tasks.md 所有任务标记完成                                      │
│  ✓ DocGuard 验证通过                                             │
└─────────────────────────────────────────────────────────────────┘
```

#### 具体集成点

**1. Jenkins Pipeline 集成**

在 `Jenkinsfile` 中不需要修改核心构建逻辑，而是在 PR 验证阶段添加规范检查：

```groovy
// Jenkinsfile — 在已有 pipeline 中添加 SDD 检查
stage('SDD Compliance Check') {
    when { changeRequest() }
    steps {
        script {
            // 检查 .specify/ 目录是否存在于变更中
            def specFiles = sh(
                script: "git diff --name-only origin/main...HEAD | grep '^.specify/' || true",
                returnStdout: true
            ).trim()

            if (specFiles.isEmpty()) {
                echo "WARNING: No spec files found in this PR."
                // 对于遗留代码的小修改（bugfix/hotfix），允许跳过
                def changedLines = sh(
                    script: "git diff --stat origin/main...HEAD | tail -1",
                    returnStdout: true
                ).trim()
                // 超过阈值的变更必须有 spec
                if (changedLines.contains("insertions") && /* parse > 100 */) {
                    error("Changes exceeding 100 lines require spec files.")
                }
            }
        }

        // 运行 DocGuard 验证（如果已安装）
        sh 'npx docguard-cli guard --profile standard || true'
    }
}
```

**2. GitLab CI 集成**

```yaml
# .gitlab-ci.yml — 添加 SDD 合规 stage
sdd-compliance:
  stage: validate
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  script:
    - |
      # 检查 spec 文件
      SPEC_COUNT=$(git diff --name-only $CI_MERGE_REQUEST_DIFF_BASE_SHA...HEAD | grep -c '.specify/' || echo 0)
      if [ "$SPEC_COUNT" -eq 0 ]; then
        CHANGED_LINES=$(git diff --stat $CI_MERGE_REQUEST_DIFF_BASE_SHA...HEAD | tail -1 | grep -oP '\d+ insertion')
        echo "⚠️ No spec files found. Changed: $CHANGED_LINES"
      fi
    - npx docguard-cli guard --profile standard --format json > docguard-report.json || true
  artifacts:
    reports:
      codequality: docguard-report.json
```

**3. 渐进式采纳策略**

EPAM 的经验表明，不应一步到位强制所有变更走 Spec Kit：

| 变更类型 | Spec Kit 阶段要求 | CI 门禁 |
|---------|-------------------|---------|
| Hotfix / < 50 行 bugfix | 不需要 | 已有测试通过即可 |
| 中等特征（1-5 天） | 完整四阶段 | spec + plan + tasks 需存在 |
| 大型特征 / 架构变更 | 完整四阶段 + 架构师审查 | plan.md 需 architect approve |
| 遗留代码重构 | specify + plan + characterization tests | 行为等效性验证通过 |
| 纯文档/配置变更 | 不需要 | 已有流程 |

**关键原则**：Spec Kit 的 `.specify/` 目录作为普通文件提交到 Git，与代码共存。不需要额外的基础设施——它只是一组 Markdown 文件和一个 CLI。CI 只检查这些文件**是否存在**且**格式正确**，不需要理解语义。

---

### 2.3 AIDE 行为等效性网关与 Characterization Tests

AIDE（AI Development Environment）将 Spec Kit 的四步扩展为七步产品生命周期，其中最关键的棕地概念是**行为等效性网关**：重构后的系统必须证明其行为与旧系统一致。

这直接呼应了 Michael Feathers 在 2004 年提出的**特征测试（Characterization Tests）**：

> "In nearly every legacy system, what the system does is more important than what it is supposed to do."

> 参见：[kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md)

#### 在零测试覆盖系统上建立等效基线

对于完全没有测试的遗留系统，建立行为等效性基线的实操路径：

**步骤一：识别关键业务路径（Steel Thread）**

不试图对整个系统建立基线，而是选择关键业务路径：

```markdown
# research.md — 行为基线识别

## 关键业务路径（按风险排序）
1. 用户登录 → 获取账户列表 → 查看余额（日调用量：50K）
2. 转账 → 余额扣减 → 通知（日交易额：$2.4M）
3. 月度对账单生成（批处理，月末运行）

## 每条路径的行为基线方法
- 路径 1, 2: HTTP 请求/响应捕获 + 数据库状态快照
- 路径 3: 批处理输入/输出文件 Golden Master
```

**步骤二：生成 Characterization Tests**

利用 AI 辅助生成特征测试，但**输入来自生产流量捕获**而非 AI 推断：

```python
# characterization_test_login.py
# 从生产日志中提取的真实请求/响应对

class TestLoginBehaviorBaseline:
    """
    Characterization tests: 不验证「正确性」，
    只锁定「当前行为」作为重构安全网。
    """

    def test_valid_login_returns_token_and_user_profile(self):
        # 来自生产日志 2025-11-01 的真实请求
        response = client.post("/auth/login", json={
            "username": "user@example.com",
            "password": "test_password"
        })
        assert response.status_code == 200
        body = response.json()
        # 锁定响应结构（不验证值的正确性）
        assert "token" in body
        assert "user" in body
        assert "id" in body["user"]
        assert "email" in body["user"]
        # 锁定 token 格式（JWT，3 段）
        assert len(body["token"].split(".")) == 3

    def test_invalid_login_returns_legacy_error_format(self):
        # 遗留系统使用非标准错误格式，这是有意行为
        response = client.post("/auth/login", json={
            "username": "nonexistent",
            "password": "wrong"
        })
        assert response.status_code == 401
        body = response.json()
        # 遗留系统返回 {"error": "..."} 而非 RFC 7807
        assert "error" in body
        assert "details" not in body  # 刻意不含 details
```

**步骤三：Golden Master 用于批处理系统**

对于 COBOL 批处理等无法直接写单元测试的系统：

```bash
# golden_master_capture.sh
# 捕获批处理的输入/输出作为 Golden Master

# 1. 保存当前输入
cp /data/batch/monthly_input.dat golden/input_2025_11.dat

# 2. 运行批处理
./run_monthly_batch.sh

# 3. 保存输出
cp /data/batch/monthly_output.dat golden/output_2025_11.dat
cp /data/batch/monthly_report.txt golden/report_2025_11.txt

# 4. 在重构后对比
diff golden/output_2025_11.dat /data/batch/monthly_output.dat
```

**步骤四：在 Spec Kit 流水线中集成等效性检查**

在 `tasks.md` 中显式要求每个重构任务包含等效性验证：

```markdown
## Task T-007: Refactor payment-service /transfer endpoint
- [ ] Run existing characterization tests (baseline)
- [ ] Implement refactored version
- [ ] Run characterization tests again (must ALL pass)
- [ ] If any test fails, document behavioral difference in CHANGES.md
- [ ] Get architect approval for ANY intentional behavioral change
```

#### Characterization Tests 与行为等效性网关的关系

| 概念 | 来源 | 作用 | 在 Spec Kit 中的位置 |
|------|------|------|---------------------|
| Characterization Tests | Feathers (2004) | 锁定现有行为（含 bug） | /specify 阶段的 research.md |
| Golden Master | Approval Testing | 保存完整输出用于 diff | CI 中的回归检查 |
| Behavioral Equivalence Gateway | AIDE | 重构须证明行为不变 | /implement 阶段的验收门禁 |
| Steel Thread | Mechanical Orchard | 选一条关键路径端到端验证 | /plan 阶段的路径选择 |

---

### 2.4 DocGuard 合规：CWE/OWASP 落地到宪章

DocGuard 是 Spec Kit 生态中的合规执行工具——零 NPM 运行时依赖、51 项检查、已并入 spec-kit 社区目录。

#### DocGuard 在棕地合规中的角色

```
constitution.md                DocGuard
    │                            │
    │  定义安全原则                │  执行验证
    │  (CWE-mapped)              │  (19 validators, 51 checks)
    │                            │
    ├── SEC-001: XSS             ├── 检查: 所有组件是否使用编码
    ├── SEC-002: SQL Injection   ├── 检查: 是否存在原始 SQL 拼接
    ├── SEC-010: Authorization   ├── 检查: API 端点是否有鉴权中间件
    │                            │
    └── ADR 存在性               └── 检查: docs/adr/ 目录下是否有
        要求                          对应的架构决策记录
```

#### CWE/OWASP 约束落地路径

**来源一：OWASP Secure Agent Playbook**

OWASP 提供了专门面向 AI 编码代理的安全操作手册（15 个安全技能），每个技能输出都包含 CWE 映射和修复代码。这些可以**直接转化为宪章条目**：

> 参见：[community-owasp-secure-agent-playbook.md](../reference/community-owasp-secure-agent-playbook.md)

**来源二：Constitutional SDD 论文的模板**

Marri (2026) 的论文提供了完整的银行微服务宪章模板（15 条原则、四类），包含从 CWE 编号到实现模式的完整映射链：

> Identifier → CWE Reference → Enforcement Level → Constraint → Implementation Pattern → Rationale

> 参见：[paper-constitutional-sdd-security.md](../reference/paper-constitutional-sdd-security.md)

**来源三：DocGuard 合规 Profile**

DocGuard 提供三级合规模板：

```bash
# 初始化合规 profile
npx docguard-cli init --profile starter    # 基础级
npx docguard-cli init --profile standard   # 标准级（推荐棕地起步）
npx docguard-cli init --profile enterprise # 企业级（金融/医疗）
```

#### 金融棕地宪章合规模板（综合示例）

```markdown
# Constitution — Regulated Brownfield (Finance)

## 1. Regulatory Framework Alignment
- All code changes MUST be traceable to an approved change request (JIRA/ADO)
- PCI-DSS scope: any code touching cardholder data MUST follow SEC-* rules below
- SOX scope: financial reporting logic changes require dual-review sign-off

## 2. Security Principles (CWE-Mapped)

### SEC-002: SQL Injection (CWE-89) — MUST
- Use ORM for new code
- Legacy stored procedures: access ONLY through sp_executor with bind variables
- NEVER construct SQL strings with user input concatenation

### SEC-008: Authentication (CWE-287) — MUST
- OAuth2 + JWT for all new services
- Legacy services using session cookies: wrap with auth-bridge middleware
- Token expiry: access ≤ 15min, refresh ≤ 7days

### SEC-010: Authorization (CWE-862) — MUST
- Every customer-scoped endpoint MUST verify resource ownership
- Admin endpoints MUST check role claim in JWT
- Legacy APIs without auth: add auth-proxy sidecar before any modification

## 3. Architecture Constraints
- New services MUST NOT directly access legacy Oracle schemas
- Use the data-gateway service for cross-system data access
- Event-driven integration preferred over synchronous HTTP between services

## 4. Documentation Requirements
- Every new API endpoint MUST have OpenAPI 3.0 spec in docs/api/
- Architecture changes MUST have ADR in docs/adr/
- Compliance-sensitive changes MUST reference the regulatory requirement
```

---

## 三、管理深挖

### 3.1 宪章的所有权

宪章的所有权问题在实践中比技术问题更棘手。EPAM 的经验给出了明确指引：

> "Writing an effective constitution is not an entry-level task. It requires senior engineers who understand the system's structure, the team's working patterns, and the reasoning behind architectural choices."

#### 推荐的 RACI 矩阵

| 宪章域 | R (执行) | A (负责) | C (咨询) | I (知会) |
|--------|----------|----------|----------|----------|
| 架构约束 | Tech Lead | 首席架构师 | 开发团队 | 项目经理 |
| 安全原则 (CWE-mapped) | 安全工程师 | CISO / 安全负责人 | 架构师 | 合规团队 |
| 编码规范 | 高级开发者 | Tech Lead | 开发团队 | — |
| 遗留集成规则 | 了解遗留系统的 SME | Tech Lead | 架构师 | 运维 |
| 合规要求 | 合规团队 | CTO / VP Engineering | 安全+法务 | 全团队 |

#### 变更审批流程

宪章是**架构级文档**，其变更流程应类似 ADR（Architecture Decision Record）：

```
1. 提出变更 PR（修改 constitution.md）
2. 自动触发 DocGuard 验证
3. 必须有至少一名架构师 approve
4. 安全相关变更需安全团队 approve
5. 合规相关变更需合规团队 approve
6. 变更记录在 CHANGELOG.md 中（含 rationale）
7. 合并后通知全团队
```

Constitutional SDD 论文对此有形式化建议：

> "Governance mechanisms prevent constitutional drift. Semantic versioning and approval workflows prevented ad-hoc modifications that would compromise security."

### 3.2 引入成本与 ROI

#### 时间投入

| 活动 | 人·天 | 执行者 |
|------|-------|--------|
| 初始宪章草案 | 2-3 天 | 架构师 + Tech Lead |
| 宪章迭代完善 | 持续（每个特征后微调） | Tech Lead |
| CI/CD 集成 | 1 天 | DevOps |
| 团队培训 | 0.5 天 | 全开发团队 |
| **总计冷启动** | **~5 天** | — |

#### ROI 叙事

EPAM 的 80/20 法则为管理层叙事提供了基础：

> "Spec Kit handled about 80% of the structured work automatically. The remaining 20% demanded human input."

对上汇报建议用以下框架：

- **成本**：首次投入约一周；后续每个特征增加 10-20% 的规范编写时间
- **收益**：
  - AI 生成代码的架构一致性从「看运气」提升到 60-80% 直接可用
  - 安全缺陷减少 73%（来自 Constitutional SDD 论文实证）
  - 安全审查迭代从 4 次降到 1 次
  - 新成员 onboarding 时间缩短（宪章即团队知识的显式化）
- **风险**：不引入宪章的替代方案——AI 自由发挥导致的架构漂移和技术债复利

### 3.3 团队分工调整

引入 Spec Kit 后团队角色的变化：

| 角色 | 之前 | 之后 |
|------|------|------|
| 架构师 | 口头传达架构约束 | 编写并维护 constitution.md 的架构约束区 |
| Tech Lead | Code review 中发现架构偏离 | 在 plan.md 审查中前置发现偏离 |
| 高级开发者 | 写代码 + review | 写 spec/plan + 引导 AI 实现 + review |
| 初级开发者 | 写代码 | 在 Spec Kit 框架内执行 /implement |
| BA/产品 | 写 JIRA ticket | 提供 spec 输入 + 验证 40-50 条功能需求 |
| 安全团队 | 事后 penetration test | 前置编写宪章安全条目 + 审批变更 |

EPAM 的关键洞察是角色前移：

> "The real shift isn't in removing humans but in redefining their role. Spec Kit gives AI the structure it needs to behave like part of the team rather than a code generator."

---

## 四、运维深挖

### 4.1 宪章的持续维护

宪章不是一次性文档——它必须随系统演进。

#### 宪章腐化的信号

| 信号 | 检测方式 | 应对 |
|------|---------|------|
| AI 频繁违反同一条规则 | 实现阶段的 review 记录 | 规则可能过于模糊，需细化 |
| 新技术栈引入但宪章未更新 | 代码库 diff vs constitution | 将技术栈变更与宪章更新绑定 |
| 宪章条目与实际代码矛盾 | DocGuard 验证失败增多 | 同步代码或更新宪章 |
| 团队绕过宪章直接编码 | Git log 中无 .specify/ 变更 | 检查是否规则过于繁重 |

#### 宪章版本化策略

```markdown
# constitution.md — Header

VERSION: 3.2.0
LAST_UPDATED: 2026-03-15
APPROVED_BY: @architect-jane, @security-bob
CHANGELOG:
  - 3.2.0: Added SEC-016 (API rate limiting) per OWASP recommendation
  - 3.1.0: Updated code reuse policy to cover new Python microservices
  - 3.0.0: Major rewrite for multi-stack support (Java + Python + COBOL)
```

### 4.2 审查疲劳的应对

EPAM 坦诚面对了审查疲劳问题：

> "Reading AI-generated text is mentally exhausting. Your focus naturally drifts. The prose is grammatical and seemingly reasonable, but validating it requires sustained concentration."

Martin Fowler 也表达了同样的担忧：

> "To be honest, I'd rather review code than all these markdown files."

**缓解策略**：

1. **分阶段审查**：每个阶段完成后即审查，不要等到最后
2. **轮换审查者**：spec 审查者 ≠ code 审查者
3. **关注变化而非全文**：对宪章已稳定的部分不需每次全读
4. **自动化可自动化的**：用 DocGuard 覆盖格式/结构检查，人类专注语义

### 4.3 退化应对

当 Spec Kit 流程产出质量持续下降时的升级路径：

```
质量下降信号
  ├── AI 输出与宪章对齐率下降
  │   └── 检查: 模型是否变化？宪章是否过于庞大？
  │       → 分区宪章 + 按需加载
  │
  ├── 累积质量衰减（0.8^5 ≈ 33%）
  │   └── 每阶段增加人工检查点
  │       → EPAM 的 "第三次迭代规则": 3 次微调后必须重启
  │
  └── 团队抵触
      └── 检查: 是否对小变更也强制走全流程？
          → 按变更规模分级（见 2.2 节渐进式采纳策略）
```

---

## 五、KOL 与标杆引述

### 5.1 EPAM（标杆企业）

28 万行门户案例是 Spec Kit 棕地实战的标杆。核心贡献：识别了宪章的三类必要棕地条目（代码复用、架构阻断、禁止模式），量化了 80/20 法则和累积质量衰减效应。

> 参见：[enterprise-epam-spec-kit-brownfield-portal.md](../reference/enterprise-epam-spec-kit-brownfield-portal.md)

### 5.2 Martin Fowler（经典权威）

Fowler 对 Spec Kit 的评测揭示了核心矛盾：agent 会忽略已有代码重新生成、创造大量审查负担、对不同问题规模缺乏灵活性。他用德语词 "Verschlimmbesserung"（越改越差）表达了对 SDD 工具过度工程化的警惕。

> 参见：[kol-fowler-sdd-tools-evaluation.md](../reference/kol-fowler-sdd-tools-evaluation.md)

同时，Fowler 的 Harness Engineering 框架为宪章提供了理论定位——宪章本质上是 **Guide（前馈控制）** 的最高层：在 agent 行动之前预设行为边界。

> 参见：[kol-fowler-harness-engineering.md](../reference/kol-fowler-harness-engineering.md)

### 5.3 Constitutional SDD 论文（学术）

Marri (2026) 将宪章从经验做法提升为形式化框架，提供了 CWE-mapped 的原则结构模板和量化实证（73% 安全缺陷降低）。其局限在于只有单项目案例（n=1），且聚焦绿地银行微服务而非棕地改造。

> 参见：[paper-constitutional-sdd-security.md](../reference/paper-constitutional-sdd-security.md)

### 5.4 Michael Feathers（经典权威）

Characterization Tests 是行为等效性网关的操作基础。Feathers 的「遗留代码困境」在 AI 时代获得新解——AI 可以大规模生成 Characterization Tests，但测试的**输入数据必须来自生产捕获**而非 AI 推断。

> 参见：[kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md)

### 5.5 Augment Code（企业指南）

明确提出棕地 SDD 的核心原则「写变更级规范，不写全系统规范」，与 Spec Kit 的 Research Doc + 架构上下文生成器的局部探索策略高度一致。

> 参见：[enterprise-augmentcode-brownfield-sdd.md](../reference/enterprise-augmentcode-brownfield-sdd.md)

### 5.6 GitHub spec-kit 社区

社区 Discussion #746 和 Issue #1436 揭示了 Spec Kit 棕地适配的需求空白：多仓协调、宪章模板保护（Issue #1541）、brownfield-bootstrap 扩展（自动项目发现 + 多模块支持 + 架构逆向工程）。

> 参见：[community-speckit-brownfield-discussions.md](../reference/community-speckit-brownfield-discussions.md)

---

## 六、开放问题与研究边界

### 6.1 宪章的规模上限

当遗留系统跨 50+ 微服务、涉及 5+ 技术栈时，单一 constitution.md 是否仍然可行？是否需要「宪章继承」（Constitution Inheritance）——全局宪章 + 每服务 overlay？Constitutional SDD 论文将此列为未来工作方向，但尚无实证。

### 6.2 宪章与 AGENTS.md / CLAUDE.md 的关系

Spec Kit 的 constitution.md 与 Cursor 的 `.cursor/rules/`、Claude 的 `CLAUDE.md`、Copilot 的 `.github/copilot-instructions.md` 在功能上重叠。在棕地中，团队可能已有这些文件。如何避免规则分散和冲突？EPAM 在 Discussion #746 中建议从 constitution.md 中**引用**外部规则文件而非复制内容，但缺乏标准化方案。

### 6.3 Characterization Tests 的 AI 自动生成

AI 可以辅助生成 Characterization Tests 的测试代码，但**测试的可靠性取决于输入数据的真实性**。生产流量捕获涉及隐私合规（GDPR 数据脱敏）、环境差异（staging vs production）等实操障碍。目前没有 Spec Kit 原生的 Characterization Test 生成流程。

### 6.4 宪章的审计合规性

在 SOX/PCI-DSS 审计中，constitution.md 能否作为控制证据？其法律地位不明确。Constitutional SDD 论文的 Compliance Traceability Matrix（原则 → 文件:行号）提供了技术基础，但缺乏审计师认可的先例。

### 6.5 Fowler 的「Verschlimmbesserung」警告

Fowler 对 SDD 工具的核心质疑——是否在试图解决问题的过程中制造了更大的问题——在棕地中尤为尖锐。对于已经有沉重流程负担的遗留团队，再叠加一层规范流水线是否会压垮他们？EPAM 的 80/20 数据提供了部分答案，但更多棕地案例数据才能回答这个问题。

---

## 引用

| # | 来源 | 类型 | URL | 本地参考 |
|---|------|------|-----|---------|
| 1 | EPAM — Spec Kit 28 万行棕地门户实战 | 企业 | https://www.epam.com/insights/ai/blogs/using-spec-kit-for-brownfield-codebase | [enterprise-epam-spec-kit-brownfield-portal.md](../reference/enterprise-epam-spec-kit-brownfield-portal.md) |
| 2 | Martin Fowler — SDD 工具评测（Kiro, spec-kit, Tessl） | KOL | https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html | [kol-fowler-sdd-tools-evaluation.md](../reference/kol-fowler-sdd-tools-evaluation.md) |
| 3 | Martin Fowler — Harness Engineering | KOL | https://martinfowler.com/articles/harness-engineering.html | [kol-fowler-harness-engineering.md](../reference/kol-fowler-harness-engineering.md) |
| 4 | Constitutional SDD 论文（Marri, 2026） | 学术 | https://arxiv.org/html/2602.02584v1 | [paper-constitutional-sdd-security.md](../reference/paper-constitutional-sdd-security.md) |
| 5 | Michael Feathers — Characterization Tests | KOL | *Working Effectively with Legacy Code*, 2004 | [kol-feathers-legacy-code-definition.md](../reference/kol-feathers-legacy-code-definition.md) |
| 6 | OWASP Secure Agent Playbook | 社区 | https://github.com/OWASP/secure-agent-playbook | [community-owasp-secure-agent-playbook.md](../reference/community-owasp-secure-agent-playbook.md) |
| 7 | Augment Code — Brownfield SDD 指南 | 企业 | https://www.augmentcode.com/guides/spec-driven-development-brownfield-codebases | [enterprise-augmentcode-brownfield-sdd.md](../reference/enterprise-augmentcode-brownfield-sdd.md) |
| 8 | GitHub spec-kit 社区棕地讨论 | 社区 | https://github.com/github/spec-kit/discussions/746 | [community-speckit-brownfield-discussions.md](../reference/community-speckit-brownfield-discussions.md) |
| 9 | GitHub Blog — Spec Kit 官方介绍 | 企业 | https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/ | — |
| 10 | DocGuard — Spec Kit 合规扩展 | 社区 | https://github.com/raccioly/docguard | — |
| 11 | Spec Kit 棕地扩展（wcpaxx） | 社区 | https://github.com/wcpaxx/spec-kit-brownfield-extensions | [community-speckit-brownfield-discussions.md](../reference/community-speckit-brownfield-discussions.md) |
| 12 | Spec Kit Brownfield Java Demo (420K 行) | 社区 | https://github.com/mnriem/spec-kit-java-brownfield-demo | — |
| 13 | vFunction — LLMs vs Brownfield Reality | 企业 | — | [enterprise-vfunction-llms-vs-brownfield.md](../reference/enterprise-vfunction-llms-vs-brownfield.md) |
| 14 | Mechanical Orchard — Steel Thread 策略 | 企业 | — | [enterprise-mechanical-orchard-steel-thread.md](../reference/enterprise-mechanical-orchard-steel-thread.md) |
