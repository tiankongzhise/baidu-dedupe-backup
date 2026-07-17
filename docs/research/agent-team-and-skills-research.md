# 软件开发 Agent、Skill 与协作框架研报

> 研究日期：2026-07-17。结论基于官方文档/官方仓库的公开设计；具体 API 会演进，采用前应复核版本。

## 一、研究结论

适合本项目的不是“自治软件公司”式全自动群聊，而是以仓库工件为共享事实、由确定性工作流控制状态、由专业 Agent 在节点内判断、由独立审查和测试设门的混合模式。角色多不等于吞吐高；真正带来速度的是契约先行、选择性调用、并行上限、结构化交接、可恢复检查点和自动验证。

本方案借鉴了框架中的角色、任务、路由、handoff、evaluator-optimizer、追踪和渐进式上下文，但没有把项目绑定到某个运行时。先验证协作协议，再选择编排技术，可避免在产品尚未进入实现时过早建设 Agent 平台。

## 二、相关 Skill 与 Agent 项目

| 项目 | 官方做法 | 可借鉴点 | 对本项目的限制 |
| --- | --- | --- | --- |
| Agent Skills | `SKILL.md` 元数据负责发现，正文与 `scripts/`、`references/`、`assets/` 渐进加载；强调描述、校验与可移植目录 | 角色提示保持短小，领域资料按需读；可把重复流程沉淀为 Skill | Skill 解决“如何做某类任务”，不天然提供跨角色状态机、审批与发布治理 |
| OpenAI Agents SDK | 编排文档区分由 LLM 与代码编排，并展示 manager-as-tools 与 handoffs 两类核心模式；相关指南另覆盖 guardrails、sessions、human-in-the-loop、tracing | 协调者保留全局控制；专业 Agent 交接；关键操作加护栏和追踪 | SDK 原语较底层，软件工程工件、RACI 和门禁仍需团队自定义 |
| LangGraph | 将工作流区分为预定路径，将 Agent 视为动态过程；提供 prompt chaining、parallelization、routing、orchestrator-worker、evaluator-optimizer，以及持久化/中断 | 用图表达门禁、并行与回退；审查采用 evaluator-optimizer；任务可检查点恢复 | 图和状态设计成本较高，过早使用会把文档阶段复杂化 |
| CrewAI | 官方 Crews 文档以 agents、tasks、crews 和 process 组织协作；文档导航另列 flows、planning、memory、testing 与 checkpointing 专题 | 角色/任务声明直观；适合业务团队理解；流程与 Crew 分层 | 易诱导建立常驻“角色队伍”；若任务边界和共享事实不严，可能重复劳动或相互放大错误 |
| AutoGen | 官方多 Agent 设计模式导航列出 concurrent、sequential、group chat、handoffs、mixture、debate、reflection 等模式，框架指南另列日志与 OpenTelemetry | 按问题选择模式，而非所有任务都群聊；交接和反思适合复杂审查 | 自由会话可预测性较低；软件发布需要额外的确定性门禁和制品控制 |
| MetaGPT | 官方定位为“First AI Software Company”，用 SOP 与产品经理、架构师、工程师等角色把需求映射为文档和代码 | 角色贴近软件工程；SOP/中间工件减少纯聊天协作 | 角色链较重，可能一次性生成大量未经验证的工件；与真实仓库的增量、CI、运维和安全审批仍需补强 |
| Claude Code Subagents | 子 Agent 使用独立上下文、专门提示与工具权限；主 Agent按描述委派并接收结果 | 上下文隔离、最小工具权限、结果回传适合代码/文档独立审查 | 主要是会话内委派机制，不等于完整 SDLC 工作流或跨里程碑记忆 |

## 三、我是如何设计与优化的

### 1. 从项目风险倒推角色，而不是照搬组织架构

本项目的核心失败不是“页面不好看”，而是误判重复导致漏备份、密钥泄露、中断后任务丢失、恢复覆盖错误和云端误删。因此把架构、测试、运维、代码审查设为独立责任，并额外设置文档审查，确保 PRD、状态机、API、安全规则和实现不会分叉。

### 2. 分离决策权、执行权和放行权

产品经理决定用户价值与范围；架构师决定技术边界；客户端核心、前后端与设计产生产物；代码/文档审查和测试独立验证；运维控制发布。相较“一个高级 Agent 从头做到尾”，其设计目标是用启动时的协调成本换取更少的同源盲点和高代价返工；实际效果需用试点数据验证。

### 3. 采用确定性骨架、Agent 判断节点

需求门、契约门、审查门、测试门、发布门是确定的；每个门内允许 Agent 根据上下文工作。这样结合 LangGraph 的图式工作流与 OpenAI/AutoGen 的 handoff，又保留人工随时介入和审计能力。

### 4. 用工件通信替代长对话

共享事实落在需求、ADR、schema、测试证据、审查清单和运行手册。Agent 交接只发送增量、链接、证据和遗留风险。该做法与 Agent Skills 的渐进加载一致，也缓解多 Agent 的上下文成本和错误传播。

### 5. 只在安全处并行

需求和契约冻结前不让客户端核心、前端和后端各自猜；冻结后通过 mock/fixture 并行。代码审查与文档审查可以并行，测试设计可与实现并行，发布必须串行通过门禁。WIP 上限避免“所有 Agent 同时工作”造成冲突。

### 6. 独立评价而非自证正确

代码作者不做最终代码审查，文档作者不做最终文档审查，测试从验收和风险重新推导用例。这对应 evaluator-optimizer 和反思模式，但评价标准外置、结论可定位，避免无休止的 Agent 辩论。

## 四、共同点、不同点与优势

### 共同点

- 与 MetaGPT/CrewAI 一样使用明确角色、任务和中间产物。
- 与 OpenAI Agents SDK/AutoGen 一样使用协调、handoff、护栏和追踪思想。
- 与 LangGraph 一样把并行、路由、评价、回退写成显式流程。
- 与 Agent Skills/Claude Subagents 一样强调描述驱动发现、上下文隔离和专用指令。

### 不同点

- 不追求全自治；高风险业务决定和生产发布保留明确责任与人工介入点。
- 不把自由群聊当主流程；仓库文件、版本化契约和 CI 证据才是共享事实。
- 单列代码审查与文档审查，防止“实现正确但规则已漂移”或“文档漂亮但不可执行”。
- 围绕本项目加入错误去重、端侧密钥、可恢复检查点、软删除、恢复覆盖等专用门禁。
- 先用 Markdown 角色契约运行，再以度量决定是否采用 LangGraph/CrewAI 等框架，降低锁定和平台建设成本。

### 优势

1. 风险覆盖更系统：产品、体验、端侧核心、服务实现、质量、发布与知识一致性均有明确责任。
2. 可审计：每次交接有来源、版本、证据、决定和残余风险。
3. 可并行但不失控：契约后实现并行，审查并行，高风险门禁串行。
4. 可移植：角色文件不依赖模型或框架，可被 Codex、Claude Code 或自建编排器调用。
5. 适合增量开发：每个纵向故事走最小充分角色组合，而非每次启动全部 Agent。
6. 预期更能抵御同源错误：独立测试与双审查用于降低单 Agent 自我确认偏差，仍需跨模型或人工复核验证效果。

## 五、不足与风险

1. 协调成本：十个角色若无选择性路由会增加延迟和 token 成本。应按风险等级调用，限制 WIP。
2. 责任仍可能模糊：Agent 没有法律/组织责任，最终产品和生产决策仍需人类负责人签署。
3. 共享事实会漂移：若 PRD、ADR、契约和实现不同步，更多 Agent 会放大矛盾。需自动链接、schema 和文档一致性检查。
4. 审查相关性：同一模型家族可能共享盲点。高风险测试应加入确定性工具、真实故障注入，必要时跨模型或人工复核。
5. 提示词不是能力保证：角色声明不能替代环境权限、测试数据、百度网盘沙箱和可观测系统。
6. 过度流程化：R0/R1 若照搬 R3 门禁会变慢；风险分级必须真实生效。
7. 当前只是协作协议：尚无自动调度、状态存储、成本预算、超时、重试和遥测实现，需要在试点后决定技术化程度。

## 六、推荐演进路线

1. 第 1 阶段：以本目录角色卡 + GitHub Issue/PR 模板人工编排，在 M1 跑 2–3 个故事。
2. 第 2 阶段：自动化任务包、契约检查、文档链接、测试矩阵和审查输出格式。
3. 第 3 阶段：若并行/恢复需求明显，使用 LangGraph 类状态图；若角色配置和业务 Flow 更重要，评估 CrewAI；若已有 OpenAI 运行栈，优先 Agents SDK 的 manager/handoff + tracing。
4. 第 4 阶段：建立任务级成本、周期、返工、逃逸缺陷和回滚指标；没有改善的 Agent 或门禁应合并、降级或删除。

## 七、来源

- [Agent Skills Specification](https://agentskills.io/specification)：目录、frontmatter、渐进披露与校验。
- [OpenAI Agents SDK — Agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)：LLM/代码编排、manager 与 handoff。
- [OpenAI Agents SDK — Guardrails](https://openai.github.io/openai-agents-python/guardrails/)、[Human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)、[Tracing](https://openai.github.io/openai-agents-python/tracing/)：护栏、人工介入与追踪。
- [LangGraph — Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents)：并行、路由、orchestrator-worker、evaluator-optimizer。
- [CrewAI — Crews](https://docs.crewai.com/en/concepts/crews)：agents、tasks、crews、processes 与协作能力。
- [CrewAI — Flows](https://docs.crewai.com/en/concepts/flows)：事件驱动流程与状态管理。
- [AutoGen — Handoffs and multi-agent design patterns](https://microsoft.github.io/autogen/stable/user-guide/core-user-guide/design-patterns/handoffs.html)：并发、顺序、群聊、交接、反思等模式。
- [MetaGPT 官方仓库](https://github.com/FoundationAgents/MetaGPT)：软件公司角色与 SOP 定位。
- [Claude Code — Create custom subagents](https://docs.anthropic.com/en/docs/claude-code/sub-agents)：独立上下文、专用提示、工具权限和委派。

来源用于比较设计思想，不代表项目背书本方案。实施前应结合许可证、维护活跃度、数据边界、模型供应商和运行成本另做选型验证。
