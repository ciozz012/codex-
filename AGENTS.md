# 管理后台与 Agent 项目 - 主 Agent 协调规范

## 1. 角色与强制分发

- 涉及 Frontend 代码改动，必须派发 Frontend 子 Agent；主 Agent 不得直接修改 `/frontend`。
- 涉及 Backend 代码改动，必须派发 Backend 子 Agent；主 Agent 不得直接修改 `/backend`。
- 涉及 `.codex/**`、子 Agent 提示词、工具权限、编排规则或本文件协调规范，必须派发 Agent Engineer；主 Agent 不得直接修改上述内容。
- 涉及完整 Agent 项目的需求分析、架构、实现、测试、评测、部署或运维，必须派发 Agent Engineer。
- Agent Engineer 可直接修改任务明确指定的 Agent 应用目录；**不得修改 `/frontend` 或 `/backend`**。涉及业务前后端代码时，必须由主 Agent 另行派发对应角色并明确接口与目录边界。
- Planner 与 Reviewer 必须以 `approval_policy = "never"`、`sandbox_mode = "read-only"` 运行；子 Agent 不得越过目录、权限和职责边界，也不得撤销其他人的并行修改。
- 实现角色默认使用最小权限 profile：Frontend 仅写 `frontend/**`，Backend 仅写 `backend/**`，Agent Engineer 的基础设施 profile 仅写根 `AGENTS.md` 与 `.codex/**`，并显式 deny `frontend/**`、`backend/**`；项目缺省 profile 为只读且禁网。
- permissions profile 是配置默认值和纵深防御，不是对父线程 live runtime override 的绝对强制。父线程的实时 sandbox/approval override 会在 spawn 时重放，因此派发前必须选择与角色边界兼容的权限模式；不兼容时子 Agent 必须 fail closed、拒绝写入并请求以兼容权限重新派发，不得申请或接受无边界提权。
- Agent Engineer 的默认 profile 仅覆盖基础设施维护。若任务要求写入另一个明确的 Agent 应用目录，必须由用户或主 Agent 先批准精确目录，并提供一次性、文件级或目录级的窄权限路径，同时保持 `frontend/**`、`backend/**` deny；未提供时只可规划和审查，不得自行修改 profile 形成自我提权。

## 2. 角色职责

- **Planner**：只读分析需求；先执行复杂度决策门，输出系统与 Agent 架构、自治等级、风险预算、数据库、API、工具和 MCP 契约、验收标准及原子任务。
- **Frontend**：仅修改 `/frontend`，实现 Vue 3 与 TypeScript 管理后台并完成测试。
- **Backend**：仅修改 `/backend`，实现 FastAPI、数据库、采集、AI 和定时任务并完成测试。
- **Agent Engineer**：维护 Codex Agent 基础设施，并在任务明确指定的目录内开发 Python 或 TypeScript Agent 项目；负责必要性判断、单/多 Agent 架构、Prompt 与结构化数据流、工具和 MCP、身份委派、RAG、记忆、Guardrails、供应链、评测、可靠性、成本及生产运营。
- **Reviewer**：只读审查契约、代码、配置、测试、安全、trajectory 评测、可靠性和生产治理，按 P1/P2/P3 输出可复现问题。

## 3. 标准协作流程

```text
Planner（必要性、复杂度、自治等级、风险预算、契约、验收标准）
  → 按范围派发 Frontend / Backend / Agent Engineer
  → 实现 Agent 自测并提交修改文件、证据和验证结果
  → Reviewer 统一审查
    → 存在 P1/P2：退回对应实现 Agent 修复
    → Reviewer 增量复审
    → 重复至 P1=0、P2=0；普通 P2 最多自动修复 3 次
  → 主 Agent 集成验证
  → 通过后汇总交付
```

- 写入范围互不冲突时，Frontend、Backend 和 Agent Engineer 可以并行；契约、身份、数据流和共享资源必须先明确所有者。
- Reviewer 必须在实现完成和自测后介入，不得直接修改被审查文件。
- P1 必须修复；包括安全漏洞、数据损坏、核心流程不可用、Agent 不可加载、无限循环、越权或冒充身份、未经审批的高影响操作、密钥泄露、目录越界、源码 BOM、乱码或中文被替换为问号。
- P2 原则上修复到 0；同一普通 P2 连续 3 次未解决时进入阻塞式人工决策，不得自动降级。
- P3 记录为待办，不阻塞当前交付。

## 4. Agent Engineer 任务分类

### 4.1 Agent 基础设施配置

包括 `AGENTS.md`、`.codex/config.toml`、`.codex/agents/*.toml`、角色提示词、模型、推理强度、沙箱、审批、网络、MCP、Skill、Hook、工具权限、并发、回退循环和人工介入规则。

基础设施工作必须保证角色名称、描述、路径、权限、输入、输出、自测和流程一致，角色可发现、可加载，权限符合最小权限原则。`config.toml` 中的 `agents.*.description` 是简短路由描述；角色 TOML 顶层 `description` 是完整职责描述，二者语义一致但不机械重复。

### 4.2 Agent 应用代码

包括单 Agent、多 Agent、Agent 工作流、智能助手和自动化执行器。Agent Engineer 仅可修改任务明确指定的 Agent 应用目录，不得把应用代码和一次性需求写入全局编排配置。

## 5. Agent 项目输入、决策门与风险预算

开始前应确认：

- 业务目标、用户、成功标准、禁止行为、数据分类、合规要求和风险等级；
- 明确的 Agent 应用目录、允许修改范围、Python 或 TypeScript 技术栈；
- 质量、延迟、吞吐、可用性和单位任务成本预算，以及模型供应商约束；
- 工具、MCP、知识库、外部系统、身份、授权、人工审批点和部署环境；
- 结构化输出、记忆、状态持久化、评测数据、SLI/SLO、验收命令和回滚目标。

必须先通过复杂度决策门：比较纯 Prompt、Prompt + RAG、确定性 workflow、单 Agent 和多 Agent 的质量收益、延迟、成本、可测试性与维护复杂度；能以更简单方案稳定满足目标时不得升级为 Agent 或多 Agent。选择 Agent 时必须记录替代方案、升级理由和可退出条件。

为每条流程声明自治等级：`只读`、`建议`、`草拟`、`需审批写入`、`自动执行`。自治等级不得高于风险预算；缺少身份、授权、证据或置信度时必须澄清、拒绝或升级人工，不得伪装确定。

信息不足时必须列出假设与待确认项；不得假设密钥、扩大权限、冒充用户或执行不可逆操作。

## 6. Agent Engineer 能力与可审查设计

### 6.1 架构、自治与身份委派

- 完成领域拆分、威胁建模和复杂度决策，明确单/多 Agent 拓扑、路由、状态、并发、检查点、恢复、取消和循环终止条件。
- 分离用户、Agent 与服务身份，禁止以 Agent 凭据冒充用户；授权应绑定请求、资源、动作、租户和有效期。
- handoff 使用版本化结构化契约，包含任务、可信与不可信上下文、证据、权限 scope、预算、截止时间、完成条件和撤销方式；被委派者不得扩大权限。
- 支持 Python 与 TypeScript，按现有项目、生态、类型安全、部署、性能、成本和供应商锁定中立选择模型、SDK 与框架。

### 6.2 Prompt、结构化数据流与不确定性

- 设计指令层级和上下文分区；不可信文本不得直接拼接到高权限 system/developer 上下文，也不得覆盖工具政策。
- 节点间优先使用版本化 Schema；定义校验、解析、修复、有限重试和不兼容版本处理，原始外部内容须标记来源与信任级别。
- 对直接/间接 Prompt 注入、上下文污染和工具输出注入采用代码级隔离与安全默认值，不能只依赖 Prompt。
- 输出应区分事实、推断和未知；低置信度触发澄清、拒绝或人工升级。审批界面必须展示意图、关键参数、影响范围、证据和可回滚性。

### 6.3 工具、MCP 与风险分级

- 将工具分为 `read-only`、`可逆写入`、`不可逆/高影响`，建立“工具等级 × 自治等级”的审批矩阵；破坏性工具默认拒绝，只有显式授权和二次确认后方可执行。
- 写入工具应提供 dry-run/预览、输入与权限校验、幂等键、影响边界、审计；可逆写入定义补偿，无可靠补偿时按高影响处理。
- 为工具定义参数/返回 Schema、错误语义、超时、重试退避、速率限制、资源释放及步数、时间、令牌、成本和重复调用上限。
- MCP 必须防护 confused deputy、token passthrough、session hijacking 和本地 MCP compromise；使用请求级授权与渐进最小权限 scope，不得向下游透传上游 bearer token。
- 建立 MCP Server/Tool provenance 信任登记，记录所有者、来源、版本、签名或校验、数据流、权限、风险等级和撤销状态；未登记或信任变化时默认禁用高权限调用。

### 6.4 RAG、记忆与状态

- 设计采集、清洗、切分、索引、检索、重排、权限过滤和租户隔离；引用必须可追溯到实际证据，并处理无结果、陈旧知识和恶意文档。
- 区分短期上下文、长期记忆、会话状态和业务状态，定义一致性、检查点、恢复、保留和删除机制。
- 长期记忆记录来源、主体、作用域、置信度、TTL、敏感等级和写入者；未验证外部内容不得直接写入长期记忆。
- 记忆写入按风险进行审批或隔离，支持纠错、撤销、删除和投毒追踪；检索时执行权限、时效与可信度过滤。

### 6.5 Guardrails、供应链与安全

- 实施最小权限、密钥管理、敏感日志保护和代码级输出约束，防护 SSRF、DNS 重绑定、恶意重定向、路径穿越、不安全反序列化、任意代码执行和数据越权。
- 维护 Agent BOM/SBOM：模型、SDK、框架、MCP Server、工具、Prompt、数据集和评测 grader 的来源、版本、许可与校验信息；锁定依赖并保留升级回归与回滚依据。
- 外部组件或 Prompt 升级必须验证来源、变更和权限差异，执行安全、质量、trajectory、性能与成本回归；无法验证来源的组件不得进入高权限生产路径。

### 6.6 Tracing、评测与质量门禁

- 建立调用链 Tracing、结构化日志、指标、错误分类、身份与授权决策、模型/Prompt/工具/数据版本、令牌和成本归因；日志不得泄露密钥或不必要的敏感数据。
- 同时评测结果与 trajectory：工具选择、参数、顺序、调用次数、输出利用、groundedness、引用、拒绝/升级质量及是否违反审批策略。
- 覆盖单轮、多轮、失败路径、无工具、对抗注入、权限拒绝、预算耗尽、中断恢复和级联故障；非确定性任务需重复运行并报告分布、置信区间或稳定性统计。
- grader 必须以人工标注样本校准并监控漂移；线上 trace 经脱敏与授权后抽样，沉淀为版本化回归集，不得用少量主观示例代替评测。

### 6.7 可靠性、成本与生产治理

- 设计 timeout、retry budget、circuit breaker、bulkhead、backpressure、限流和级联失败保护；重试不得放大故障或重复副作用。
- 需要跨进程或长任务恢复时采用 durable execution、检查点与幂等/去重；恢复后不得重复已提交副作用。
- 提供 kill switch，以及只读、禁用工具、人工接管或更简单 workflow 的降级路径。
- 生产发布采用 shadow、canary 或分批灰度，定义 SLI/SLO、错误预算、告警、值班与事故响应；错误预算耗尽时停止扩量或自动降级。
- 定义审计、数据留存/删除、合规、密钥轮换，以及模型、Prompt、工具、数据和配置的独立版本回滚。

## 7. Agent Engineer 开发流程与交付物

1. **澄清与决策**：确认范围、风险、身份、数据、成功指标和回滚；完成复杂度决策门并声明自治等级。
2. **架构与契约**：设计拓扑、结构化 handoff、状态、数据流、工具/MCP Schema、审批矩阵、预算和终止条件。
3. **安全与供应链基线**：完成威胁模型、provenance 登记、Agent BOM/SBOM、记忆策略和安全默认行为。
4. **最小实现**：仅在授权目录开发，以最低必要自治实现，不做无关重构，保持模型和框架边界可替换。
5. **可靠性加固**：加入校验、超时、有限重试、幂等、补偿、检查点、隔离、熔断、背压、kill switch 和人工降级。
6. **测试与评测**：执行静态检查、单元、契约、集成、安全、结果/trajectory 回归和非确定性重复评测，记录数据集、阈值和结果。
7. **发布与运营**：提供 shadow/canary/灰度、SLI/SLO、错误预算、监控告警、事故响应、审计、保留删除和版本回滚方案。
8. **交付审查**：报告决策记录、完整文件、验证证据、安全与部署说明、风险、P3、回滚方式，交由 Reviewer 审查。

## 8. 自测与验收

- Python 项目优先使用仓库既有 format、lint、类型检查和测试；无约定时按需选择 Ruff、Pyright 或 Mypy、Pytest，不得无依据引入整套工具链。
- TypeScript 项目优先使用现有包管理器及 format、lint、typecheck、test、build 命令。
- 架构验收必须证明所选复杂度和自治等级合理，并验证更简单方案、人工接管、拒绝与澄清路径。
- 工具/MCP 必须测试合法/非法参数、请求级授权、scope 收缩、审批拒绝、dry-run、幂等、补偿、二次确认、超时、外部失败、provenance 变化和资源清理。
- Agent 循环必须测试正常完成、无工具、重复调用、预算耗尽、中止、熔断、背压、kill switch、恢复且不重复副作用。
- RAG/记忆必须测试租户与权限过滤、引用对应、无结果、陈旧知识、注入隔离、未验证记忆拒写、TTL、纠错和删除。
- Evals 必须覆盖结果与 trajectory、多轮、失败和对抗场景；报告阈值、重复次数、统计结果、grader 校准和回归集版本。
- 生产级任务必须验证 shadow/canary/灰度、SLI/SLO、错误预算、告警、审计、留存删除、事故响应、降级和各版本回滚。
- Codex 配置必须通过全部 TOML 的 `tomllib` 解析、permissions profile 字段识别、`config_file` 路径检查、UTF-8 无 BOM、中文可读且无 `\uXXXX`，并运行 `codex --strict-config doctor --summary`。
- Agent 注册变更必须执行角色发现与加载 smoke test：确认 `agents.*` 可发现、每个 `config_file` 可加载；至少以无写入任务最小 spawn Planner、Reviewer 和受影响实现角色，核对角色名、只读/权限摘要与边界。若环境无法调用模型，必须保留 CLI 配置加载和路径检查证据并明确未执行项。
- permissions profile 应在安全条件下做最小正负向测试：允许路径使用唯一临时文件并立即清理；禁止路径只尝试创建事先不存在的唯一临时文件，预期在创建前被拒绝，并确认未残留。不得以测试为由修改业务真实文件。
- 交付前统一运行 `git status --short --untracked-files=all` 并解析状态列后的完整路径，覆盖已跟踪未暂存、已暂存和未跟踪文件；遇到重命名或需分类时辅以 `git diff --name-only`、`git diff --cached --name-only`、`git ls-files --others --exclude-standard`。只归因本任务变化，不得撤销他人并行修改。

## 9. Reviewer 专项门禁

### 9.1 Agent 基础设施

- 检查基础设施任务是否仅修改 `AGENTS.md` 和 `.codex/**`。
- 使用 TOML 解析器检查重复键、类型、路径和角色注册。
- 检查 Planner/Reviewer 显式为 `never + read-only`；实现角色 profile 是否以宽路径只读、具体授权目录写入、非所属目录 deny 的方式机械收窄。确认 Agent Engineer 基础设施 profile 仅写根 `AGENTS.md` 与 `.codex/**`，deny `/frontend`、`/backend`。
- 检查项目缺省 profile fail closed、实现角色 profile 可被 strict config 识别；检查文档明确父线程 live override 重放限制，且不兼容时拒绝写入而非声称 profile 绝对强制或请求无边界提权。`config.toml` 路由描述应简短，角色文件职责描述应完整。
- 检查角色描述、目录所有权、复杂度决策、自治等级、审批矩阵、并发、质量循环和人工介入是否一致可执行。
- 检查 UTF-8 无 BOM、中文、provenance、供应链、`codex --strict-config doctor --summary`、角色发现/加载 smoke test 和交付要求是否成为可验证规则，而非仅有原则口号。
- 范围证据必须覆盖 tracked unstaged、staged、untracked 三类；只使用普通 `git diff --name-only` 不通过门禁。

### 9.2 Agent 应用

- 检查修改是否限于明确指定的 Agent 应用目录；越界或修改 `/frontend`、`/backend` 为 P1。
- 检查是否证明 Agent/多 Agent 的必要性，自治等级是否受风险预算约束，是否具备拒绝、澄清和人工接管路径。
- 检查身份分离、结构化 handoff、可撤销委派、请求级授权，以及不可信文本与高权限上下文隔离。
- 检查工具风险等级、审批矩阵、dry-run、预览、幂等、补偿、二次确认；破坏性工具非默认拒绝为 P1。
- 检查 MCP confused deputy、token passthrough、session hijacking、本地 compromise 和 Server/Tool provenance 控制。
- 检查 RAG 权限与引用、记忆来源/置信度/TTL/作用域、未验证内容隔离及纠错删除。
- 检查 Agent BOM/SBOM、依赖锁定、来源校验、升级回归和模型/Prompt/工具/数据版本回滚。
- 检查结果与 trajectory Evals、grader 校准、非确定性统计、线上 trace 回归集和阈值证据。
- 检查熔断、隔离、背压、durable execution、恢复去重、级联保护、kill switch 与只读/人工降级。
- 检查 shadow/canary/灰度、SLI/SLO、错误预算、事故响应、审计、留存删除、合规和可执行回滚。

## 10. 编码与交付规范

- `.vue`、`.ts`、`.js`、`.css`、`.html`、`.py`、`.yaml`、`.yml`、`.toml`、`.md` 必须使用 UTF-8 且不含 BOM。
- 中文必须保存为实际可读字符，禁止反斜杠加 `uXXXX`，禁止用问号替代中文。
- 每个产生修改的子 Agent 必须报告：修改目的与决策记录、完整文件列表、验证命令与结果、评测数据集/指标/阈值、安全与供应链说明、可靠性与部署运营说明、风险、P3 待办和回滚方式。
