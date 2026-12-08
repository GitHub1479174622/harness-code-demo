# Harness Engineering 工作台

本目录定义本项目如何让 AI 智能体在真实软件工程环境中理解任务、操作仓库、验证结果并安全交付。它是工程约定索引，不代表技术栈和业务规则已经全部获批。

## 1. 初始化基线

- 产品名称：趣米 Data Agent。
- 产品方向：面向银行、营销及政府/企业管理人员的自然语言数据分析与经营决策辅助。
- 当前材料：根目录 `README.md`、`img.png`、`pyproject.toml`。
- `pyproject.toml` 声明 Python `>=3.12`，目前 dependencies 为空。
- README 中 Vue 3、FastAPI、LangGraph、Text2SQL、PostgreSQL、Redis、Milvus 等为候选建议，尚未通过 ADR 确认。
- 尚未确认：正式技术栈、部署形态、身份认证、数据源边界、数据分级、指标口径、模型供应商及数据处理审批。

## 2. 文档地图

| 路径 | 用途 |
|---|---|
| `/AGENTS.md` | 所有 AI Agent 的仓库级行为规则 |
| `product/PRD_TEMPLATE.md` | 产品需求与业务规则模板 |
| `tasks/TASK_SPEC_TEMPLATE.md` | 可执行任务契约 |
| `tasks/IMPLEMENTATION_PLAN_TEMPLATE.md` | 实施、风险和回滚计划 |
| `architecture/SYSTEM_OVERVIEW.md` | 已知事实、系统边界和待决架构 |
| `architecture/adr/` | 架构决策记录 |
| `security/SECURITY_POLICY.md` | 数据分级、隐私、模型与权限要求 |
| `security/SQL_SAFETY_POLICY.md` | Text-to-SQL 安全基线 |
| `quality/VERIFICATION_STRATEGY.md` | 测试分层、验收与需求追踪 |
| `quality/RELEASE_GATES.md` | PR 与发布门禁 |
| `operations/AGENT_RUNBOOK.md` | Agent 标准执行循环 |
| `operations/FAILURE_RECOVERY.md` | 失败分类、恢复与升级 |
| `evaluation/AGENT_BENCHMARK.md` | Agent 评测与指标 |
| `knowledge/KNOWLEDGE_MANAGEMENT.md` | 项目知识、上下文和记忆管理 |

GitHub 协作模板在 `.github/`，安全披露入口见根目录 `SECURITY.md`。

## 3. Agent 工作闭环

`需求契约 → 上下文收集 → 影响分析 → 执行计划 → 隔离执行 → 自动验证 → 独立审查 → 验收 → Pull Request`

需求契约定义目标和验收；上下文层提供项目事实；运行时管理工具调用和状态；执行环境提供隔离工作区；验证层提供测试和行为证据；治理层控制数据安全、权限和审批。

## 4. 强制安全底线

1. 不向未经批准的公共模型/外部服务发送真实敏感数据。
2. Agent 不持有生产数据库凭证，不直接连接生产数据库。
3. Text-to-SQL 默认只读，执行前经可信服务端策略校验。
4. 租户、行、列权限由可信身份和服务端/数据库实施，不由模型决定。
5. 使用最小权限、查询限时、结果限量、数据脱敏和审计。
6. 越权、跨租户泄露、敏感数据外传、未经授权写操作均阻断交付。

## 5. 新任务流程

1. 从 PRD 提取业务要求。
2. 使用 `tasks/TASK_SPEC_TEMPLATE.md` 定义目标、范围和验收。
3. 对跨模块、架构或高风险任务使用实施计划模板。
4. 涉及架构选择时新增 ADR。
5. 按 Agent Runbook 执行，按验证策略验收。
6. 通过发布门禁后提交 PR。

## 6. 文档维护原则

业务事实进入 PRD/领域文档；技术决策进入 ADR；运行规则进入本目录。避免重复规则互相矛盾；新增规则应说明适用范围、执行方式和验证证据。只沉淀经过核实的长期工程事实。
