# Constitutional Spec-Driven Development: Enforcing Security by Construction

- **原始 URL**：https://arxiv.org/html/2602.02584v1
- **作者**：Srinivas Rao Marri
- **发布日期**：2026-01（arXiv 预印本）
- **与棕地工程的关联**：首次形式化了「软件宪章」（Constitution）的安全约束框架，将 CWE/MITRE Top 25 映射为宪章条目，通过银行微服务案例实证 73% 安全缺陷降低率——直接回答了棕地系统中 constitution.md 如何落地 OWASP/CWE 合规的问题。

## 核心定义

> We define a software constitution as a versioned document encoding non-negotiable requirements as machine-readable principles with explicit CWE vulnerability mappings, enforcement levels (MUST/SHOULD/MAY per RFC 2119), and rationale.

## 宪章原则结构（每条包含六要素）

1. **Identifier**：唯一编码（如 SEC-002）
2. **CWE Reference**：具体漏洞编号（如 CWE-89）
3. **Enforcement Level**：MUST / SHOULD / MAY
4. **Constraint**：代码必须/不得做什么
5. **Implementation Pattern**：如何满足约束
6. **Rationale**：为何存在此约束（攻击向量说明）

## 银行宪章示例（15 条原则，四类）

**I. Security-First**：
- SEC-001 (CWE-79): XSS — 所有用户数据须上下文编码
- SEC-002 (CWE-89): SQL Injection — 必须使用参数化查询或 ORM
- SEC-003 (CWE-352): CSRF — 状态变更操作须含 anti-CSRF 保护
- SEC-004 (CWE-306): Missing Auth — 除健康检查外所有 API 须认证
- SEC-005 (CWE-798): Hardcoded Credentials — 密钥须从环境变量加载

**II. Input Validation**：
- SEC-006 (CWE-20): 所有 API 输入须严格 schema 校验
- SEC-007 (CWE-190): 金融金额须用 Decimal 类型

**III. Auth & Authorization**：
- SEC-008 (CWE-287): OAuth2 + JWT Bearer
- SEC-009 (CWE-522): bcrypt cost ≥ 12
- SEC-010 (CWE-862/863): 每次资源访问须验证权限
- SEC-011 (CWE-613): Access Token ≤ 15 分钟过期

**IV. Secure Data Handling**：
- SEC-012 (CWE-312): 静态数据加密
- SEC-013 (CWE-319): TLS 1.2+
- SEC-014 (CWE-200): 错误响应不泄露实现细节
- SEC-015 (CWE-532): 日志不含密码或 Token

## 量化成果

| 指标 | Constitutional | Unconstrained | 改善 |
|------|---------------|---------------|------|
| CWE 违规 | 3 | 11 | 73% 降低 |
| 首次安全构建时间 | 4 天 | 9 天 | 56% 加速 |
| 合规文档覆盖 | 100% | 23% | 4.3x |
| 安全审查迭代 | 1 | 4 | 75% 降低 |

## Context 策略对合规率的影响

| 策略 | 原则数 | 合规率 | 质量 |
|------|--------|--------|------|
| 全量宪章 | 15 | 78% | 不稳定 |
| 相关选择 | 3-5 | 96% | 高 |
| 层级式 | 5-8 | 91% | 良好 |

## AI 生成代码被宪章拦截的典型违规

1. **SQL 注入**：AI 用 f-string 构建查询 → 被要求改用 ORM
2. **明文密码日志**：AI 将密码写入审计日志 → 被要求排除敏感字段
3. **缺失鉴权检查**：AI 未校验资源所有权 → 被要求加 IDOR 防护
4. **输入校验缺失**：AI 接受无约束 float → 被要求用 Decimal + 范围限制

## 可推广性

> The constitutional constraint mechanism generalizes to: architectural principles, design patterns, proprietary guidelines, performance/scalability constraints.

## 局限性

1. 受限于已知漏洞类别（无法预防零日）
2. 仅覆盖技术漏洞，不涵盖业务逻辑缺陷
3. 效果依赖 AI 模型理解自然语言原则的能力
4. 宪章可能存在覆盖空白
5. 宪章本身是攻击面（prompt injection / specification poisoning）
