# Agent's Future：Agent的发展方向

> 本文完整重建本 Session 中围绕 Agent 未来形态、Agent OS、分层自治架构、Agent Runtime 和跨 Runtime Session Handoff 的连续讨论。尽可能保留原讨论的论点、技术论证、架构模型、反方意见和具体例子。
>
> 文中的七平面架构、演进阶段和通用 Session 方案属于研究模型与设计建议，不是行业统一标准。产品内部未公开的实现不会被写成已证实事实。

## 导读：从 Agent 工具走向 Agent 计算体系

讨论从一个根本问题开始：未来 3～5 年 Agent 会演变成什么？它会成为一种新的软件形态、一种新的操作系统，还是一种新的计算范式？

本次讨论逐步形成一个判断：**Agent OS 值得作为长期技术方向研究，但它未必是替代 Linux、Windows 或 Android 的新内核，更可能是一套以 Agent 为核心、统一管理智能体、任务、工具、数据、执行环境和计算资源的系统软件。**

进一步的工程判断是：采用中央治理与局部自治相结合的混合架构；以 Task 为顶层管理对象，以 Session/Event Log 为持久化事实基础，以 Runtime 为执行引擎；并将跨 Runtime Session Handoff（例如 Codex 完成上一轮、Claude Code 接手下一轮）作为检验通用 Agent OS 能力的典型场景。

---

# 第一部分：Agent 未来发展的六个方向

## 1. 从 Copilot 走向 Autopilot

Agent 将从辅助人类完成任务，逐渐转向自主理解目标、规划任务、执行操作、验证结果。人类更多负责目标、约束、授权和监督。

这不意味着人类退出流程，而是人类从逐步操作软件转向定义目标和验收边界。

## 2. Agent Runtime 成为核心基础设施

模型不再是唯一竞争壁垒。状态管理、执行隔离、任务调度、上下文管理、工具调用、容错恢复和可观测性会越来越重要。

模型能力提升，不代表系统天然能够可靠完成复杂工作。真正的工程难点往往在模型之外。

## 3. 从单 Agent 走向组织化多 Agent

未来可能出现类似企业组织的 Agent 网络：管理者、执行者、专家、审查者，以及动态协作和资源分配机制。

但多 Agent 不一定天然优于单 Agent。任务并行收益必须大于通信、协调、上下文传递和 Token 成本。单 Agent 优先，多 Agent 按需，是更合理的默认策略。

## 4. Memory 成为长期竞争壁垒

Agent 将不再每次从零开始，而是持续积累用户偏好、业务知识、执行经验和环境状态。

Memory 会从简单的对话摘要发展成复杂的信息管理系统。它需要解决的不只是检索，还包括信息来源、时效、冲突、权限、版本和遗忘。

## 5. 软件从面向人类 UI 转向面向 Agent 的接口

API、MCP、CLI、结构化操作接口以及 Computer Use 能力会共同构成 Agent 的操作体系。未来软件可能需要同时服务人类和 Agent。

专业软件不会因此立即消失，但会逐渐增加机器可调用的能力接口。

## 6. 企业级 Agent 的竞争最终落在可靠性

Demo 阶段比拼能力上限，生产环境比拼成功率、成本、可观测性、可恢复性、安全性和 ROI。

系统必须能够解释任务为什么成功或失败，能否安全重试，结果是否经过验证，以及每个操作是否在授权范围内。

## 7. Agent 技术的三层结构

从技术架构角度，可以把未来 Agent 体系理解为三个层次：

- **L1 · Model & Inference**：LLM、多模态模型、推理能力、长上下文、模型路由和推理成本优化。
- **L2 · Agent Runtime**：Context、Memory、State、Planning、Tool Runtime、Execution、Observation、Evaluation。
- **L3 · Agent Organization**：多 Agent 协作、角色分工、动态组队、组织记忆、资源分配和自主决策。

这是用于研究的概念分层，不是行业统一标准。

一个完整的软件迭代任务可以说明 Runtime 的价值：理解需求和历史代码、拆分开发任务、修改多个模块、执行测试、修复问题、提交代码、等待 Review，再根据反馈继续修复。真正困难的不是生成一段代码，而是让系统持续运行、记住状态、处理异常并保证交付结果可信。

---

# 第二部分：Agent OS——一个新的系统抽象

## 8. Agent OS 的定义

需要区分几个容易混淆的概念：

| 概念 | 核心职责 |
|---|---|
| 传统 OS | 管理 CPU、内存、进程、文件、设备等资源 |
| Agent Framework | 提供 Agent 构建、推理和工具调用能力 |
| Agent Harness | 把模型、上下文、工具、权限和执行循环连接起来 |
| Agent Runtime | 管理 Agent 的执行、状态、生命周期和恢复 |
| Agent OS | 以目标和 Agent 为中心，统一管理任务、智能体、工具、环境和资源 |

Agent Framework 解决如何构建 Agent；Agent Runtime 解决如何运行 Agent；Agent OS 解决如何组织和管理整个 Agent 计算体系。

Agent OS 不一定取代传统操作系统内核。它更可能运行在 Linux、Windows、Android 和云基础设施之上，提供高于进程、线程和容器的 Agent 系统抽象。

## 9. 从“人操作软件”到“Agent 组织资源”

传统计算模式：

1. 人理解任务。
2. 人打开软件并寻找功能。
3. 人手动操作。
4. 软件调用底层计算资源。

Agent 计算模式：

1. 人提出目标。
2. Agent 理解任务并规划。
3. Agent 组织工具、数据和执行环境。
4. Agent 调度资源、执行操作并验证结果。
5. 人在关键边界审批或验收。

例如，用户要求：“研究 Multica 的源码架构，形成完整架构拆解报告并发布到个人知识站点。”

传统方式需要人自己打开 GitHub、阅读源码、整理架构、绘制图表、写 Markdown、发布网站。

Agent OS 模式则可以创建研究任务，分配源码分析、架构分析和文档 Agent，为其提供仓库、文件系统和工具权限，监控状态、处理异常、质量检查并发布结果。

软件不再是人操作的主要对象，而是 Agent 完成目标时使用的资源。

## 10. 传统 OS 抽象可能如何演进

| 传统 OS 抽象 | Agent OS 可能增加的抽象 |
|---|---|
| Process | Agent Instance / Execution |
| Thread | Turn / Task Execution |
| Memory | Context / Long-term Memory |
| File System | Knowledge / Resource Space |
| System Call | Tool / Capability Call |
| Scheduler | Agent Scheduler |
| User / Permission | Agent Identity / Delegated Authority |
| Process Recovery | Agent State Recovery |

这不是说 Agent 可以直接替代 Process。Agent 仍然需要传统进程、线程、容器和虚拟机来运行。变化在于系统需要理解更高层次的逻辑执行实体。

传统进程调度器关心 CPU、I/O、优先级和运行状态；Agent 调度器还要关心任务目标、工具等待、子任务依赖、上下文恢复、重试安全性和人类审批。

## 11. Agent OS 的五项核心基础能力

### 11.1 Agent Identity

Agent 可能代表用户执行操作，也可能创建子 Agent 委派任务。系统必须回答：谁授权它访问文件？子 Agent 能否继承父 Agent 权限？父 Agent 结束后，子 Agent 权限是否失效？如何区分用户行为和 Agent 行为？

因此需要独立 Agent 身份，以及可委派、可撤销、有时效的权限凭证。

### 11.2 Context Management

传统内存管理解决数据如何存储、映射和访问；Agent Context Management 需要解决当前任务需要哪些信息、哪些信息应该保留、哪些信息可以压缩、哪些信息需要从长期记忆重新加载、子 Agent 如何获得恰当上下文，以及任务恢复后如何保证上下文一致。

这是跨越模型推理、存储系统和任务执行的管理问题。

### 11.3 Durable Execution

长任务可能持续数小时甚至数天。系统重启、模型 API 超时、子 Agent 崩溃、人类审批等待或网络中断，都不应该导致任务从零开始。

系统需要事件日志、检查点、恢复机制和外部副作用对账。

### 11.4 Capability System

Agent 不应该拥有无限制系统访问权限，而应该通过受控能力接口访问资源，例如读取指定仓库、修改指定目录、调用指定 API、查询企业数据库、创建云端运行环境或发送消息。

### 11.5 Evaluation & Observability

传统程序可以通过日志、指标和调用栈排查问题。Agent 系统还需要记录选择工具的原因、计划形成过程、错误来源、最终结果是否满足目标，以及完整的授权和执行轨迹。

---

# 第三部分：产业趋势与反方论据

## 12. 产业路线正在从不同方向靠拢

不同厂商未必都把产品称作 Agent OS，但其公开产品和工程路线开始覆盖相似的基础能力。

| 厂商 / 产品方向 | 主要切入点 | 所处位置 |
|---|---|---|
| Microsoft Windows Agent | 身份、隔离、治理和企业管理 | 桌面 OS |
| Google Android | 应用能力接口、智能交互和 UI 操作 | 移动 OS |
| Google Cloud Agent Executor | 持久执行、事件、恢复和分布式运行 | 云基础设施 |
| Anthropic Managed Agents | Agent、Session、Environment 解耦 | Agent 执行平台 |

这些路线不代表各家公司已经实现完整 Agent OS。它们分别从 OS、应用生态、云 Runtime 和托管 Harness 切入。

### 12.1 Microsoft

微软的方向可以理解为在现有 Windows 进程、会话、身份和隔离体系上增加 Agent 原生能力，而不是重新发明一个操作系统。重点包括 Agent 身份、执行隔离和企业管理。

### 12.2 Google Android

应用可能逐渐向 Agent 暴露可发现、可调用的功能接口；当缺少专门接口时，Agent 也可能通过 UI Automation 操作应用。这意味着软件开发者可能需要同时设计人类 UI 和 Agent 可调用的能力接口。

### 12.3 Google Cloud

长时间运行的 Agent 不应只被当作一次 HTTP 请求。事件日志、快照、执行恢复和资源隔离会成为云端 Agent 基础设施的重要能力。

### 12.4 Anthropic

Managed Agents 将 Agent Harness、Session 和执行环境拆分为可独立管理的组件，推动原本由开发者自行构建的 Harness 能力平台化。

## 13. 五个主要反方论据

### 13.1 Agent 不一定需要新的 OS

Linux、Windows、容器、虚拟机、API、数据库和 Workflow Engine 已经提供大量基础能力。Agent 完全可以运行在现有 OS 之上。

**回应**：Agent OS 不应该以替代 Linux 为目标，而应该形成新的系统抽象。如果只是把 Framework、Workflow Engine、Memory 和容器包装起来，没有创造新的资源管理和治理价值，就不是真正的 Agent OS。

### 13.2 LLM 的不确定性与 OS 的确定性冲突

相同输入可能产生不同计划，模型也可能错误选择工具。

**回应**：概率性决策由模型负责，确定性约束由系统负责。Agent 可以提出计划，但不能自行决定自己拥有什么权限。权限、预算、状态迁移、幂等和业务提交边界必须由系统强制执行。

### 13.3 安全可能成为最大阻碍

Agent 可能读取文件、访问数据库、发送邮件、调用支付、执行命令或创建其他 Agent。Prompt Injection 和权限传递会放大风险。

**回应**：需要系统级身份、授权、隔离和审计。子 Agent 的权限必须受父 Agent 和任务范围共同约束；敏感操作需要人工审批。

### 13.4 人类不会完全放弃传统软件

程序员仍需要 IDE，设计师需要设计工具，财务人员需要表格，运维人员需要监控平台，医生需要专业系统。

**回应**：Agent 更可能成为统一任务入口和自动化执行者，专业软件继续作为能力提供者和人工控制界面。

### 13.5 生态可能被平台割裂

Windows、Android、云厂商和模型厂商可能形成各自封闭的身份、Memory、工具协议和 Session 体系。

**回应**：开放的事件模型、能力描述、身份标准和 Runtime Adapter 将成为互操作性的关键。

## 14. Agent OS 的三阶段演进假设

1. **Runtime 化**：持久化 Session、工具执行、沙箱、事件历史和基础恢复。
2. **OS 化**：系统级 Agent 身份、权限、资源配额、跨应用能力和全局治理。
3. **组织化**：Agent 团队围绕长期目标动态组队、积累经验和自我评估，人类负责目标、边界和监督。

这是研究假设，不是确定的行业时间表。

---

# 第四部分：Agent OS 工程架构——选择分层混合型

## 15. 为什么选择分层混合型

讨论中对中央控制型、分布式自治型和混合型进行了比较：

- **中央控制型**：统一调度、Memory、身份权限和任务分配。治理简单，但可能出现中心依赖、扩展性和上下文协调压力。
- **分布式自治型**：Agent 自主管理状态、执行、发现和协作。自治性和扩展性较好，但权限治理、状态一致性和全局协调更难。
- **分层混合型**：中央负责身份、权限、资源配额、全局目标和治理；局部团队自主决定任务拆解、执行和协作。

最终选择 C：**全局治理与局部自治结合。**

核心原则：

> 全局控制面负责约束和治理，局部执行面负责自主决策和执行，持久化状态负责连接两者。

## 16. 七个逻辑平面

| 平面 | 职责 | 典型组件 |
|---|---|---|
| P1 Interaction Plane | 人机交互 | Chat、Voice、Intent API、Approval UI |
| P2 Control & Governance Plane | 全局控制与治理 | Identity、Policy、Authorization、Tenant、Quota、Audit |
| P3 Coordination Plane | 协同与调度 | Planner、Dispatcher、DAG、Agent Discovery、Delegation |
| P4 Agent Runtime Plane | Agent 执行 | Agent Loop、Harness、Turn、Tool Router、Lifecycle |
| P5 Memory & Context Plane | 记忆与上下文 | Event History、Context Assembly、Long-term Memory、Knowledge |
| P6 Execution & Capability Plane | 工具和执行环境 | Sandbox、Tool、MCP、API、Browser、Device |
| P7 Infrastructure Plane | 底层基础设施 | Linux、Container、VM、Kubernetes、GPU、Network、Storage |

Observability、Evaluation、Reliability 和 Security 横向贯穿所有平面。

P2/P3 主要构成中央控制面；P4/P5/P6 主要构成分布式执行能力。P1 提供入口，P7 提供计算资源。

## 17. 中央控制面与局部执行面的边界

| 能力 | 中央控制面 | 局部执行面 |
|---|---|---|
| Agent 注册 | 统一注册、版本和能力目录 | 加载自身配置 |
| 身份与权限 | 颁发、撤销、策略管理 | 执行权限检查 |
| 任务规划 | 全局目标和依赖关系 | 局部任务拆分 |
| 调度 | 跨 Agent 资源分配 | 内部执行调度 |
| Memory | 租户策略、共享知识治理 | 私有记忆和局部上下文 |
| 工具调用 | 能力注册、授权策略 | 实际执行 |
| 故障恢复 | 全局监督、重新分配 | 本地状态恢复 |
| 质量评估 | 全局验收规则 | 局部自检 |

中央控制面不应该参与每一次 Agent 内部推理。它应规定仓库访问范围、资源预算、交付要求、子 Agent 创建权限和审批边界。

## 18. 重新定义 Agent 生命周期与对象模型

不要把 Agent、Task、Session、Process、Conversation 混为一谈。

| 对象 | 定义 | 生命周期 |
|---|---|---|
| Agent Definition | 模型、Harness、工具、Prompt、策略版本模板 | 长期 |
| Agent Instance | 逻辑身份、能力配置和长期状态 | 长期 |
| Task | 需要完成的目标、约束和验收条件 | 直到完成或取消 |
| Task Run | 一次任务执行过程 | 一次执行周期 |
| Session | 持久化交互和事件历史 | 可跨多次恢复 |
| Turn | 一轮模型推理与工具交互 | 短期 |
| Execution Attempt | 一次具体运行尝试 | 可失败、可重试 |
| Sandbox | 隔离的物理执行环境 | 可销毁、可重建 |
| Tool Invocation | 一次工具调用及结果 | 单次调用 |

Agent 是身份和能力，不等于 Process；Task 是目标；Session 是持久化历史，不等于模型 Context Window。

一个代码审查 Agent 可以同时审查十个 PR，每个 PR 拥有独立 Task、Session 和 Sandbox。一个 Task Run 失败后可以重新分配给其他 Agent，Session 仍然保留。

## 19. Agent 与 Task 的状态机

Agent Instance 状态可以包括：

Registered → Ready → Active → Ready；异常时进入 Degraded，也可以 Suspended 或 Terminated。

Task Run 状态可以包括：

Created → Queued → Running → Completed / Failed / Cancelled；执行中还可能进入 WaitingTool、WaitingApproval 或 Suspended。

WaitingTool 和 WaitingApproval 不代表 Agent 已经停止，只表示当前执行正在等待外部事件。任务可能等待几分钟，也可能等待几天，因此不能一直占用线程或容器。

## 20. 三层 Scheduler

1. **Global Scheduler**：任务分配、Agent 发现、租户配额、跨团队依赖和优先级。
2. **Team Scheduler**：子任务拆分、DAG 执行、Agent 协作和局部重规划。
3. **Local Scheduler**：Model Call、Tool Call、Retry 和 Context Assembly。

全局调度器不必知道每次 grep 的执行细节；局部执行器也不应该有权修改企业级资源配额。

## 21. 多 Agent 协作：DAG 为主，事件驱动为辅

多 Agent 不应该完全自由通信，否则可能产生循环委派、重复工作、无限创建子 Agent、上下文污染、资源竞争和难以定位的失败。

建议：

- 明确依赖关系：DAG。
- 动态发现能力：Agent Discovery。
- 实时反馈：Event-driven。
- 高风险决策：Human-in-the-loop。

例如源码研究任务可以拆成架构分析、模块分析和运行维护分析，最后由 Integration Agent 汇总，再由 Evaluation Agent 验收。验收失败则创建修复任务。

---

# 第五部分：Memory、Durable Execution 与安全

## 22. Memory 和 Context 的四层体系

先区分三个概念：

- **State**：系统现在处于什么状态。
- **Event History**：系统过去发生了什么。
- **Memory**：系统从历史中提取了哪些可复用信息。

建议四层：

| 层级 | 内容 | 生命周期 |
|---|---|---|
| L1 Working Context | 当前 Prompt、工具结果、临时变量和计划 | 单 Turn 或短期任务 |
| L2 Session Memory | Event Log、执行轨迹、工具调用、检查点 | 整个 Session |
| L3 Agent Memory | 用户偏好、经验、技能、历史任务总结 | 跨 Session |
| L4 Organizational Memory | 企业知识库、架构规范、业务规则和共享经验 | 跨 Agent、跨团队 |

不要把所有 Memory 都放进 Vector Database：

- Session Event：PostgreSQL / Event Store。
- 当前 Task State：PostgreSQL。
- Agent 长期记忆：结构化数据库和文档存储。
- 向量检索：Vector Database。
- 代码和文件：Git / Object Storage。
- 共享知识：Knowledge Graph / RAG。
- 临时 Context：Runtime 内存或缓存。

Vector Database 只是 Memory 系统的一种索引能力，不是 Memory 本身。

## 23. Context 动态组装

Agent 当前只需要与任务相关的信息，不应该把全部历史记忆塞进模型上下文。

Context Assembly Engine 可以从 Task、Session Event History、Agent Memory、Organizational Knowledge、Tool Results 和 Context Policy 中取材，再进行相关性排序和 Token Budget 分配。

Context Assembly Engine 应独立于模型。上下文窗口变大不意味着应该无差别塞入更多信息。

## 24. Durable Execution：让 Agent 像服务一样持续运行

传统 Agent：

用户请求 → 启动 Agent → 执行任务 → 返回结果 → 结束

Agent OS：

创建任务 → 持久化状态 → 执行 → 等待外部事件 → 恢复 → 继续执行 → 验收

关键原则是：**Agent 的逻辑生命周期不能依赖某一个物理进程的生命周期。**

### 24.1 Event Sourcing + Snapshot

事件日志作为任务执行的事实来源。例如：

- TaskCreated
- PlanGenerated
- AgentAssigned
- ToolCallRequested
- ToolCallCompleted
- CheckpointCreated
- ApprovalRequested
- ApprovalGranted
- TaskCompleted

每次从头回放所有事件成本很高，因此需要 Snapshot。恢复时读取最近 Snapshot，回放后续 Event，检查未完成的 Tool Invocation，再重新调度尚未完成的工作。

### 24.2 外部副作用与重复执行

不能认为 Event Sourcing 可以保证所有操作 Exactly Once。

例如支付接口已经成功，但服务端尚未记录成功事件就崩溃；恢复后再次执行可能导致重复支付。

建议组合使用：

- Tool Invocation 唯一 ID；
- Idempotency Key；
- Intent 和 Result 记录；
- Outbox Pattern；
- Reconciliation；
- 人工处理队列。

还必须区分：

- Model Completed：模型停止生成。
- Task Completed：执行流程结束。
- Task Accepted：结果通过验收。
- Business Committed：业务副作用已经可靠提交。

### 24.3 Brain – Session – Hands 解耦

- **Brain**：模型与 Harness。
- **Session**：持久化状态和事件历史。
- **Hands**：Sandbox、文件、Shell 和工具。

三者可以独立扩缩容、独立故障恢复和独立替换。容器崩溃时，Session 不应受影响；可以重建 Hands，再由 Brain 根据历史状态继续执行。

## 25. 安全与权限：Delegated Authority

Agent OS 需要委派权限，而不是简单复用用户或服务账号。

建议采用权限收缩原则：

P_child ⊆ P_parent ∩ P_task

子 Agent 只能获得父 Agent 已拥有且当前任务允许的权限交集，不能通过委派扩大权限。

还要支持权限过期、撤销、委派链追踪、租户隔离、工具级授权、人工审批和审计。

Agent Identity 应独立于模型：模型升级不应导致逻辑身份变化。

模型不能直接读取长期有效的生产密钥；Sandbox 不应直接获得全局数据库凭证；工具代理负责凭证注入和权限检查；网络默认拒绝；敏感操作需要独立授权。

Tool Runtime 不应只是简单 MCP Client，而应该是具有身份校验、授权、审计、隔离和执行策略的 Capability Gateway。

---

# 第六部分：技术选型与落地路线

## 26. 技术选型建议

| 模块 | 初始建议 | 职责 |
|---|---|---|
| Control Plane API | Go / TypeScript | 管理 API、策略和身份 |
| Agent Runtime | Python | 模型编排、Harness、Context |
| Task / Session State | PostgreSQL | 状态和事务 |
| Event Stream | PostgreSQL 起步，后续 Kafka / NATS | 事件传播 |
| Cache | Redis | 短期缓存和协调 |
| Memory Retrieval | pgvector 起步 | 语义检索 |
| Object Storage | S3 兼容存储 | 文件、快照和产物 |
| Sandbox | Docker / Kubernetes | 隔离执行 |
| Workflow | Temporal 或自研 Durable Runtime | 长任务恢复 |
| Observability | OpenTelemetry | Trace、Metrics、Logs |

不要为了统一语言强行统一技术栈。控制面和基础设施管理可考虑 Go；模型推理与 Harness 可考虑 Python；对外 API 可采用 TypeScript 或 Go。

初期优先 PostgreSQL，只有当事件吞吐量、消费者数量和跨服务解耦需求上升时再引入 Kafka。

Temporal 擅长确定性工作流和持久化执行，但不是完整 Agent Runtime。可以让 Temporal 管理确定性业务流程，让 Agent Runtime 管理模型推理和动态决策。非确定性的 LLM 调用应放在受控 Activity 或执行边界中。

## 27. 从 Coding Agent 演进到 Agent OS

Coding Agent 是适合验证 Agent OS 的试验场，因为它天然具备长时间执行、多工具调用、多 Agent 协作、文件系统操作、任务依赖、代码执行和结果验证。

建议四个阶段：

### Phase 1：Agent Runtime

- Agent Definition / Instance
- Task / Run / Session
- Event Log
- Tool Runtime
- Sandbox
- 基础 State Recovery

验收：一个 Agent 能够在进程重启后恢复任务。

### Phase 2：Distributed Coordination

- Agent 注册和发现
- DAG 调度
- 子任务委派
- 分布式执行
- 重试与故障转移
- 资源配额

验收：多个 Agent 能够协作完成一个复杂软件开发任务。

### Phase 3：Governance & Memory

- Agent Identity
- Delegated Authority
- Context Assembly
- Long-term Memory
- 组织级知识
- Human Approval
- Evaluation

验收：Agent 能够跨 Session 工作，并在授权范围内自主执行。

### Phase 4：Agent OS

- 多租户
- 跨机器调度
- 多模型支持
- 动态 Agent 组队
- 多种 Runtime 接入
- 统一管理控制台
- 成本和性能优化

验收：能够承载多个独立团队和不同类型的 Agent 工作负载。

## 28. 第一个 MVP

第一版只验证完整的软件研发流程：

1. 用户提交开发需求。
2. AgentOS 创建 Task。
3. Planner Agent 生成 Task DAG。
4. Coding Agent、Research Agent 和 Test Agent 执行子任务。
5. Integration 汇总结果。
6. Evaluation 验收。
7. 验收失败则重新规划。
8. 通过后交付 PR。
9. Event Log 和 Memory 保存执行历史。

关键指标：

- Recovery Rate：崩溃后任务恢复成功率。
- Task Success Rate：真正完成任务的比例。
- Duplicate Execution Rate：重复副作用发生率。
- Mean Recovery Time：故障后恢复时间。
- Resource Cost：每个成功任务的资源成本。
- Coordination Overhead：多 Agent 协作的额外成本。
- Audit Completeness：关键操作和授权链是否可还原。

不能因为 Agent 调用次数更多、任务拆分更细，就认为系统更先进。单 Agent 十分钟完成的任务，多 Agent 花三十分钟和三倍 Token，没有产生实际价值。

## 29. 工程陷阱与反方检验

1. **过度设计**：七个平面不等于七个微服务。逻辑分层，物理部署可以合并。
2. **中央控制瓶颈**：不要让每次 Tool Call 都经过全局决策。
3. **状态复杂化**：明确唯一事实来源，避免 Event、Snapshot、Memory 多套状态互相冲突。
4. **多 Agent 低效率**：按任务价值决定是否拆分。
5. **安全边界不清**：采用 Capability-based Security。
6. **模型快速变化**：Harness 与 Model 解耦。

还要警惕 Agent OS 被质疑为 Workflow Engine 的重新包装。如果系统只有任务队列、工作流和容器调度，就仍然是 Workflow Platform。Agent OS 必须进一步提供 Agent Identity、Context Management、Capability Discovery、概率性执行管理、动态协作和 Runtime Assurance。

不建议把 LLM 推理、任务规划和上下文管理直接放入 Linux Kernel。更合理的层次是：

Linux Kernel → Container / VM Runtime → Agent Execution Substrate → Agent OS Control Plane → Agent Runtime / Harness

---

# 第七部分：主流 Agent Runtime 的实现路线

## 30. 统一 Runtime 定义

行业对 Agent Runtime、Harness 和 Framework 没有完全统一的定义。本文采用：

- **LLM**：负责推理和决策。
- **Agent Harness**：负责驱动模型持续完成任务。
- **Agent Runtime**：负责承载、执行、管理和恢复 Agent。
- **Agent Framework**：负责帮助开发者构建 Agent。
- **Agent OS**：负责统一管理多个 Agent 及其资源。

一个参考 Runtime 结构包括 Lifecycle & Session Management、Agent Loop、Context Management、Model Adapter、Tool Dispatcher、Planning、Error Handling、Execution Environment 和 State & Event Store。

## 31. 五种 Runtime 技术路线

| 路线 | 特点 | 代表 |
|---|---|---|
| Process-based Runtime | 进程型运行时 | Claude Code、Codex CLI |
| Client–Server Runtime | 客户端与服务端分离 | Codex App Server |
| Sandbox-based Runtime | 隔离环境型运行时 | OpenHands、Cloud Coding Agent |
| Graph-based Runtime | 状态图驱动 | LangGraph |
| Managed Distributed Runtime | 托管分布式运行时 | Managed Agents、Agents API |

这些路线并不互斥，同一产品可能支持多种模式。

## 32. Claude Code：Session 与 Agent Loop

Claude Code 本地模式可以理解为具备 Session 管理、工具调用和上下文管理能力的 Agent 进程。

其 Agent Loop 可以概括为：

1. Gather Context：收集信息。
2. Take Action：执行操作。
3. Verify Results：验证结果。

简化伪代码：

~~~python
while session.is_active():
    context = build_context(session)
    response = model.generate(
        context=context,
        tools=available_tools
    )

    if response.has_tool_calls():
        for call in response.tool_calls:
            check_permission(call)
            result = execute_tool(call)
            session.append(result)
    else:
        return response
~~~

Claude Code 会保存消息、工具调用和结果，可用于恢复会话。但 Session Resume 不等于 Durable Execution：

- 已持久化历史通常可以恢复；
- 已保存的工具结果可以读取；
- 已写入磁盘的代码通常保留；
- 正在进行的模型请求不能直接恢复原请求；
- 正在运行的 Shell 命令不保证恢复；
- 未确认的外部副作用需要额外处理。

重点研究 Agent Loop、Session、Context、Permission、Hooks 和工具执行边界。

## 33. Codex：Core Runtime 与事件协议

Codex 将 Agent Loop 和 Thread 持久化放在 Core 中，并通过 App Server 为 CLI、IDE 和其他客户端提供结构化协议。

核心对象：

| 对象 | 含义 |
|---|---|
| Thread | 长生命周期会话 |
| Turn | 一次用户请求触发的执行过程 |
| Item | 消息、命令、工具调用等原子交互 |

Codex 通过 item/started、item/.../delta、item/completed 等事件向客户端报告执行过程。客户端不需要知道模型如何推理，只需要消费 Runtime 事件来构建 UI、审批和进度展示。

**值得借鉴的原则：Runtime 不依赖 UI，UI 是 Runtime 事件流的消费者。**

公开源码研究入口包括 codex-rs/core、app-server、protocol、sandboxing、exec 和 tui。

## 34. Multica：以 Daemon 管理异构 Agent Runtime

Multica 的核心区别是：它不必自己实现完整 Agent Loop，而是管理已有 Agent Runtime。

其逻辑架构：

- Multica Server：Issue、Agent Registry、Assignment、Task Management。
- Daemon：常驻后台服务，检测本机安装的 Agent CLI，注册可用 Runtime，并在任务到来时启动对应 Agent。
- Runtime Adapter：适配不同 CLI 的启动方式、输出协议、Session 恢复和权限能力。
- Local Workspace：实际文件和代码执行环境。

Runtime Adapter 应声明能力，不能假设所有 Runtime 都支持 Resume、Interrupt 或运行中消息注入。

一个参考接口：

~~~go
type AgentRuntime interface {
    Probe(ctx context.Context) (Capabilities, error)
    Start(ctx context.Context, req StartRequest) (RunHandle, error)
    Resume(ctx context.Context, req ResumeRequest) (RunHandle, error)
    Subscribe(runID string) (<-chan Event, error)
    Interrupt(runID string) error
    Terminate(runID string) error
    Status(runID string) (RunStatus, error)
}
~~~

这是通用参考接口，不是 Multica 的真实接口。

Multica 的进程清理设计揭示了一个重要问题：Agent CLI 主进程退出，不代表它创建的子进程已经退出。旧任务可能仍在修改文件、占用端口或访问共享资源。

必须区分等待超时、主进程退出、进程树真正停止和工作区安全释放。旧执行器尚未停止时，不应将同一工作区分配给新执行器。

## 35. OpenHands：Conversation、Workspace 与 Action / Observation

OpenHands 提供 Agent SDK 和 Agent Server，围绕 Agent、Conversation、Event、Tool 和 Workspace 构建执行体系。

其重要抽象包括：

- Conversation：Agent 执行和生命周期管理入口。
- Action：Agent 发出的结构化动作。
- Observation：工具执行后的结构化结果。
- Executor：实际执行 Action。
- Workspace：本地或远程工作区。

这种设计便于记录、验证、审计和测试工具行为，而不是把所有结果都混成一段字符串。

## 36. DeepSeek Harness：插件化 Runtime

DeepSeek Harness 的核心理念是 Everything is a Plugin。基于 Cordis，模型适配器、工具注册、Session Log，甚至 Agent Loop 本身都可以作为插件组合。

Profile、Bundle 和 Config Patch 决定启动何种 Runtime。不同 Profile 不是五套独立 Runtime，而是通过不同插件组合形成不同运行形态。

值得研究的模块包括：

- Core：Agent Loop、Prompt、Tool；
- Session：Session 持久化和投影；
- LLM：模型服务与 Provider；
- Subprocess：子进程和进程树管理；
- Jobs：后台任务；
- Workflow：工作流执行；
- Workspace：工作区抽象；
- Interaction：人机交互、权限和审批；
- Extensions：Runtime 插件；
- SDK：进程外 SDK 和 JSON-RPC；
- ACP：Agent Client Protocol。

插件化提高可组合性，但也增加依赖、启动顺序、服务生命周期和错误隔离的复杂度。

## 37. Cursor 与 Qoder：产品驱动的 Runtime

Cursor 的公开产品能力展示了 Local Agent 与 Cloud Agent 的切换、远程 VM、环境快照、独立 Git Branch、云端子 Agent 和执行产物验证。

其工程重点逐渐从 IDE Agent 扩展到 Execution Environment Management。

Qoder 的公开产品材料展示了 Spec-driven 和 Direct Agent 等软件工程任务流程，以及任务、Spec、代码实现和验证。其内部 Runtime、Session Store、调度器和故障恢复细节没有足够公开证据时，不应将推测写成事实。

## 38. LangGraph：State Graph 与 Checkpoint

LangGraph 以 State、Node、Edge、Super-step、Thread 和 Checkpointer 作为核心抽象。

执行过程由状态图驱动，在 Checkpoint 边界保存状态。故障后可以从最近检查点恢复，而不必从头执行整个流程。

但节点内部已经发生的外部副作用仍需要幂等机制保护。

LangGraph 的价值是 Durable Execution 和显式状态管理，不意味着所有自主 Agent 都应该被建模成静态 Workflow。

## 39. Managed Agent Runtime：Harness、Session、Sandbox 解耦

Anthropic Managed Agents 的一个重要设计是将 Harness、Session 和 Sandbox 拆分：

- Harness：模型推理、Agent Loop、Tool Routing 和 Context Management。
- Session：完整事件历史，包括用户输入、模型输出、工具调用和执行结果。
- Sandbox：文件、Shell、网络和代码执行环境。

这允许组件独立替换，但不意味着任意第三方 Harness 已经能够直接接管同一个原生 Session。

OpenAI Agents API 也展示了托管 Harness 与可替换执行环境的方向：开发者可以使用托管 Harness，同时提供自己的本地、Docker 或企业私有执行环境。

## 40. 主流 Runtime 横向对比

| 工具 | 核心抽象 | 执行模式 | 持久化重点 |
|---|---|---|---|
| Claude Code | Session | 本地 Agent Loop | 会话历史 |
| Codex | Thread / Turn / Item | Core + App Server | 结构化事件 |
| Multica | Daemon / Task / Adapter | 外部 Runtime 调度 | 任务与执行状态 |
| OpenHands | Conversation / Workspace | SDK + Server | Conversation Event |
| DeepSeek Harness | Profile / Plugin / Session | 插件化 Runtime | Session Log |
| Cursor | Local / Cloud Agent | 本地与远程执行 | 产品内部细节有限 |
| Qoder | Task / Spec | 产品级工程流程 | 产品内部细节有限 |
| LangGraph | State / Graph / Thread | Graph Engine | Checkpoint |
| Managed Agents | Harness / Session / Sandbox | 托管分布式 | Event Log |

## 41. Runtime 的五阶段演进模型

1. **Runtime 1.0 — Agent Loop**：模型调用、工具执行、Observation 和循环。
2. **Runtime 2.0 — Stateful Runtime**：Session、Context、Event 和 Checkpoint。
3. **Runtime 3.0 — Service Runtime**：App Server、RPC、SDK 和事件订阅。
4. **Runtime 4.0 — Distributed Runtime**：Harness 与 Sandbox 解耦、远程执行和故障恢复。
5. **Runtime 5.0 — Agent OS Runtime**：统一身份、资源调度、执行迁移、持久化恢复和安全治理。

这是分析模型，不是行业正式版本标准。

---

# 第八部分：跨 Runtime Session Handoff——Codex 到 Claude Code

## 42. 三种不同的切换

“Harness 可以独立升级”不等于任意 Harness 可以直接无损接管同一个 Session。需要区分：

| 类型 | 示例 | 难度 |
|---|---|---|
| Model Switching | 同一 Codex Runtime 更换模型 | 较低 |
| Harness Switching | Codex → Claude Code | 高 |
| Runtime Migration | 本地 Runtime → 云端 Runtime | 中高 |

模型切换仍可能受 Tokenizer、Tool Calling 格式、System Prompt、Context Compaction 和多模态能力差异影响。

Harness 切换则涉及 Agent Loop、事件模型、工具格式、权限和上下文重建。Codex 的 Thread / Turn / Item 与 Claude Code 的 Session JSONL 并不是天然通用的 Session 格式。

## 43. 目标场景：同一 Session，Codex 完成上一轮，Claude Code 继续下一轮

理想体验：

~~~text
Session S1
  ├── Turn 1 → Codex
  │     ├── 分析项目
  │     ├── 修改代码
  │     └── 执行测试
  └── Turn 2 → Claude Code
        ├── 读取之前的工作
        ├── 理解已有修改
        └── 继续开发
~~~

这里不是简单的模型切换，而是旧 Harness 停止、新 Harness 启动、读取统一 Session、重新构造 Context 并接管后续任务。

## 44. OS-owned Session 架构

建议 Agent OS 自己管理统一 Session，而不是让 Codex 或 Claude Code 独占 Session。

核心组件：

- **Agent Session Manager**：统一 Session 生命周期。
- **Canonical Session Store**：保存统一事件格式、Task State、Artifacts 和 Context Snapshot。
- **Runtime Adapter**：把统一事件和执行请求转换成各 Runtime 能理解的形式。
- **Native Session**：保留 Codex Thread、Claude Code Session 等原生子会话。
- **Shared Workspace / Sandbox**：保存真实文件状态、Git 分支和执行产物。

示意事件：

~~~json
{
  "session_id": "session_001",
  "task_id": "task_001",
  "active_runtime": "claude_code",
  "workspace": {
    "repository": "project-x",
    "branch": "feature/agent-runtime"
  },
  "history": [
    {
      "event_id": "event_001",
      "type": "user.message",
      "content": "分析项目的 Runtime 架构"
    },
    {
      "event_id": "event_002",
      "type": "agent.action",
      "runtime": "codex",
      "action": "read_files"
    },
    {
      "event_id": "event_003",
      "type": "tool.result",
      "status": "success"
    },
    {
      "event_id": "event_004",
      "type": "agent.handoff",
      "from": "codex",
      "to": "claude_code"
    }
  ]
}
~~~

这是设计示意，不是已实现的标准 Schema。真实系统还需要定义事件版本、内容引用、工具参数、权限和执行结果。

## 45. Handoff 的执行流程

1. 在安全 Turn Boundary 停止旧 Runtime。
2. 确认旧进程树已停止，或隔离仍在运行的工作。
3. 持久化事件、产物和工作区状态。
4. 检查未完成 Tool Invocation 和外部副作用。
5. 根据统一事件模型生成 Context Package。
6. 启动新 Runtime，并提供工作区、权限和任务目标。
7. 新 Runtime 重建上下文并继续执行。
8. 记录 Handoff 事件，保留新旧 Runtime 的关联。

如果旧 Runtime 正在执行 Shell 命令，不能简单把执行中的状态当作普通对话历史交给新 Runtime。必须确认命令状态、文件落盘、外部副作用和工作区锁。

## 46. “无损切换”的四个等级

| 等级 | 能力 | 可行性 |
|---|---|---|
| L1 | 保留用户对话历史 | 高 |
| L2 | 保留任务状态、工作区和产物 | 可以，通过 OS 统一管理 |
| L3 | 保留工具调用历史、决策依据和恢复信息 | 需要统一事件和状态标准 |
| L4 | 完全恢复原 Runtime 的内部推理状态 | 通常不可行 |

不同 Harness 有不同 System Prompt、Context Compaction、工具格式、规划状态和模型内部状态。KV Cache 和推理过程状态通常不能跨模型和推理服务直接迁移。

因此合理目标不是复制所有内部状态，而是：

**无损保留外部可观察状态，让新 Harness 从相同的业务事实继续工作。**

这称为 Semantic Continuity（语义连续性）。

## 47. OS-owned Session 还是 Runtime-owned Session

- **Runtime-owned Session**：每个 Runtime 管理自己的 Session，Agent OS 只维护索引、任务状态和切换记录。接入容易，但跨 Runtime 连续性弱。
- **OS-owned Session**：Agent OS 自己维护统一事件模型、Session、Task State 和 Artifact Store。跨 Runtime 能力强，但需要实现事件转换和上下文重建。
- **混合模式**：OS 管理主 Session，各 Runtime 保留原生子 Session。

推荐混合模式：一个 OS-owned 主 Session，下面挂载 Codex Thread、Claude Code Session 等原生子 Session。这样既保留工具原生能力，又实现统一生命周期管理。

---

# 第九部分：最终技术判断与后续研究

## 48. Agent OS 的八条架构原则

1. **Agent 是逻辑执行主体，不等于 OS Process。** Agent Identity 与物理执行进程解耦。
2. **Task 是第一类系统对象。** 每项工作都有目标、状态、预算和可验证终态。
3. **Session 是持久化执行历史。** 不等于模型上下文，也不依赖某个容器存活。
4. **中央控制，局部自治。** 全局管理策略和资源，局部管理具体执行。
5. **事件驱动与持久化优先。** 故障恢复不能依赖进程内存。
6. **权限通过 Capability 授予。** 子 Agent 只能继承或缩小权限。
7. **单 Agent 优先，多 Agent 按需。** 协作由任务价值驱动。
8. **模型、Harness、Session、Sandbox 解耦。** 保证底层实现可以独立演进。

## 49. 从 Coding Agent 到通用 Agent OS

真正值得追求的，不只是实现一个更好的 Coding Agent，而是设计一个可以运行 Claude Code、Codex、Multica 甚至未来未知 Agent 的通用操作环境。

通用 Agent OS 不一定需要自己实现所有 Agent Loop。更有扩展性的方向是统一管理 Task、Session、身份、能力和执行环境，通过 Runtime Adapter 接入不同 Harness，同时将统一事件和状态作为跨 Runtime 连续性的基础。

## 50. 最值得继续研究的开放问题

1. Agent OS 的核心内核究竟应该是什么：以 Task 为中心的任务操作系统、以 Session 为中心的状态管理系统，还是以 Agent Runtime 为中心的执行系统？
2. 传统 Process、Thread、Memory、Scheduler 哪些需要重新定义，哪些应该继续保留？
3. Agent OS 的中央控制与局部自治边界应该如何划分？
4. 如何在模型概率性决策与系统确定性约束之间建立可靠边界？
5. 跨 Runtime 的事件、Context 和执行状态如何迁移？
6. 如何验证 Agent 交付的是正确结果，而不只是模型宣称完成？
7. 多 Agent 协作何时真正优于单 Agent？
8. 哪些 Agent 工作值得用户长期委托，哪些必须保留人工决策？

## 51. 本次讨论的最终结论

- Agent OS 大概率会先以现有操作系统之上的 Control Plane 和 Runtime 基础设施出现，而不是一个全新的内核。
- Agent Runtime 是 Agent OS 的技术起点，但不是终点。
- Agent OS 的核心价值在于统一身份、任务、Session、能力、执行环境、资源和治理。
- 未来竞争不只是哪个 Agent 更聪明，而是谁能成为 Agent 世界可靠、开放、可治理的基础设施。
- 最值得验证的工程路径，是先从 Coding Agent 的持久化执行、异构 Runtime 接入和跨 Runtime Handoff 开始。

**当前最明确的架构倾向：以 Task 为顶层管理对象，以 Session/Event Log 为持久化事实基础，以 Runtime 为执行引擎；全局治理、局部自治，模型决策与系统约束分离。**

---

## 延伸阅读与源码入口

### Agent Runtime
- [Claude Code：How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [OpenAI Codex Repository](https://github.com/openai/codex)
- [Codex App Server](https://developers.openai.com/codex/app-server/)
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
- [OpenHands Software Agent SDK](https://github.com/OpenHands/software-agent-sdk)
- [LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

### Agent OS 与基础设施
- [Anthropic Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview)
- [Kubernetes Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Temporal Documentation](https://docs.temporal.io/)
- [SPIFFE Overview](https://spiffe.io/docs/latest/spiffe-about/overview/)

> 说明：本文中的七平面架构、三阶段演进、Runtime 五阶段和 Canonical Session Store 均为本次讨论形成的研究模型或设计建议，不是行业已统一的标准。各厂商的公开能力与内部实现应以其最新官方文档和公开源码为准。
