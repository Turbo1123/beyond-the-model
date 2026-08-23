# *Beyond the Model* — English Translation Glossary (Terra)

**Status:** final terminology record for the complete GPT-5.6 Terra translation and bilingual QA.  
**Source corpus reviewed:** the complete Chinese and English manuscripts, including `00–22`, `appendices.md`, `outline.md`, and `research/source-manifest.md`.  
**Edition boundary:** terminology follows the Chinese draft and its frozen 2025–2026 research sample. Product names, repository paths, code identifiers, version names, dates, licenses, and evidence grades remain source-faithful.

## 1. House style and translation rules

- Use **harness** in lower case for the generic architectural concept; retain **Harness** in product names and chapter-title styling. Do not reduce it to *framework*, *wrapper*, *scaffolding*, or *glue code*.
- Use **agent** for 智能体 and **agent harness** on first mention where the compound is meant. The book's central claim is relational: an agent is not merely a model.
- Preserve established technical forms where they name an interface or artifact: *tool call*, *tool result*, *turn*, *step*, *session*, *schema*, *prompt cache*, *hook*, *plugin*, *MCP*, *profile*, *bundle*, *effect*, and *seam*.
- Keep code identifiers in code font and untranslated: `QueryEngine`, `RegularTask`, `ToolRouter`, `ToolRegistry`, `ReactLoopAgent`, `Cordis`, `AGENTS.md`, `CLAUDE.md`, `Model-visible means logged`, and `Everything is a Plugin`.
- Translate 命令 as **command** in shell contexts, as **instruction** in natural-language/prompt contexts, and as **directive** where it denotes a binding system-level requirement.
- Translate 权限 with its actual layer, never generically by default: *capability*, *tool visibility*, *policy authorization*, *user approval*, or *sandbox enforcement*.
- Use **evidence** for 证据, **audit trail** for 审计链, **accountability** for 可追责性, and **responsibility** for 责任. They are intentionally distinct in this book.
- The prose should be lucid, essayistic, and technically exact. Avoid marketing language such as “empower,” “seamless,” “intelligent collaboration,” and “fully autonomous” unless quoted or specifically warranted.

## 2. Recommended English book title and subtitle

### Primary recommendation

> **Beyond the Model: The Philosophy, Engineering, and Human Meaning of Agent Harnesses**  
> *From Claude Code to Codex to DeepSeek Harness*

This preserves 模型之外 as a spatial and conceptual claim: the consequential parts of an agent system lie beyond the model alone. **Human Meaning** carries 人 while retaining the book's concerns with authority, attention, consequences, responsibility, and the purpose of work.

### Acceptable alternatives

- **Beyond the Model: Philosophy, Engineering, and People in the Age of Agent Harnesses** — slightly broader and more trade-facing; less exact about the book's analytical focus.
- **Beyond the Model: How Agent Harnesses Govern Action, Evidence, and Human Judgment** — strongest thesis-led option; use only if the subtitle may become more interpretive.

Do not use *Beyond AI*, *Outside the Model*, *The Agent Harness*, or *Harnessing Models*: each loses the book's precise object or reverses its argument.

## 3. Recommended title hierarchy

These are English display-title recommendations. In body cross-references, retain the same terminology but sentence-case is acceptable.

| Chinese source title | Recommended English title |
|---|---|
| 序章　终端前的那一次停顿 | **Prologue: The Pause Before the Terminal** |
| 导论　模型之外 | **Introduction: Beyond the Model** |
| 第一部　历史：2025—2026 的 Harness | **Part I. History: Harnesses in 2025–2026** |
| 第一章　三个起点：从 Claude Code 到 DeepSeek Harness | **Chapter 1. Three Beginnings: From Claude Code to DeepSeek Harness** |
| 第二章　模型从回答者变成行动者 | **Chapter 2. When Models Became Actors** |
| 第二部　哲学：给可能性装上边界 | **Part II. Philosophy: Giving Possibility Its Boundaries** |
| 第三章　什么是 Harness：从马具、线束到制度 | **Chapter 3. What Is a Harness? From Tack and Wiring Harnesses to Institutions** |
| 第四章　有限自主：自由不是没有边界 | **Chapter 4. Bounded Autonomy: Freedom Is Not the Absence of Boundaries** |
| 第五章　时间机器：记忆、日志与可恢复的自我 | **Chapter 5. Time Machines: Memory, Logs, and a Recoverable Self** |
| 第六章　工具中介：语言怎样接触世界 | **Chapter 6. Tool Mediation: How Language Reaches the World** |
| 第三部　工程：一台 Harness 的共同解剖 | **Part III. Engineering: A Shared Anatomy of the Harness** |
| 第七章　一轮工作如何发生 | **Chapter 7. How a Turn of Work Happens** |
| 第八章　上下文工程：模型看到的世界 | **Chapter 8. Context Engineering: The World a Model Sees** |
| 第九章　工具系统：注册、路由、调度与呈现 | **Chapter 9. Tool Systems: Registration, Routing, Scheduling, and Presentation** |
| 第十章　权限与沙箱：把“不”设计进系统 | **Chapter 10. Permissions and Sandboxes: Designing “No” into the System** |
| 第十一章　会话、事件与压缩 | **Chapter 11. Sessions, Events, and Compaction** |
| 第十二章　扩展与多智能体 | **Chapter 12. Extensions and Multi-Agent Systems** |
| 第四部　三种系统：三种工程哲学 | **Part IV. Three Systems: Three Engineering Philosophies** |
| 第十三章　Claude Code：产品化的交互有机体 | **Chapter 13. Claude Code: A Productized Interactive Organism** |
| 第十四章　Codex：从协议化内核到开放 Harness 平台 | **Chapter 14. Codex: From a Protocolized Kernel to an Open Harness Platform** |
| 第十五章　DeepSeek Harness：一切皆插件 | **Chapter 15. DeepSeek Harness: Everything Is a Plugin** |
| 第十六章　同一个请求的三次旅行 | **Chapter 16. Three Journeys for the Same Request** |
| 第五部　人：谁在驾驭谁 | **Part V. People: Who Is Harnessing Whom?** |
| 第十七章　人不是环外监督者 | **Chapter 17. Humans Are Not Supervisors Outside the Loop** |
| 第十八章　信任、解释与责任 | **Chapter 18. Trust, Explanation, and Responsibility** |
| 第十九章　组织中的 Harness | **Chapter 19. Harnesses in Organizations** |
| 第二十章　技能、劳动与教育 | **Chapter 20. Skills, Labor, and Education** |
| 结语　设计第四种 Harness | **Conclusion: Designing a Fourth Kind of Harness** |
| 附录 | **Appendices** |

### Repeated subsection wording

Use **source-reading entry points** for 源码阅读入口 and **fixed reading paths** for 固定阅读入口. Use **research sample and evidentiary boundary** for 研究样本与证据边界. The source's rhetoric is deliberate: retain *boundary*, not merely *scope*.

**Outline-only variant:** if the planned part title “Harness 为什么在 2025—2026 年变厚” is restored in the final Chinese edition, render it as **Part I. History: Why Harnesses Thickened in 2025–2026**.

## 4. Core conceptual glossary

| Chinese | Preferred English | Usage note / distinction |
|---|---|---|
| 模型之外 | **beyond the model** | The book title and recurring thesis, not a literal location. Avoid *outside the model* except in a literal contrast. |
| 模型能力 | **model capability** | A model's ability to infer/generate; do not equate it with operational competence. |
| 工作能力 | **capacity to do work** / **operational capability** | Prefer *capacity to do work* in conceptual passages; use *operational capability* in compact technical comparison. |
| 候选行动 | **candidate action** | Central distinction: models propose candidate actions; systems make them real or not. |
| 有限现实行动 | **bounded real-world action** | Use where action has actual side effects; *bounded action* is fine after first use. |
| 运行制度 | **operating institution** | The core definition of harness. Do not flatten into *runtime* alone; it includes governance and human roles. |
| 微型制度 | **miniature institution** | Preserve the political/institutional metaphor. |
| 制度机器 | **institutional machine** | Use in the opening thesis; intentionally more forceful than *system*. |
| 智能体 | **agent** | Lower case generically; use *agent system* where the whole sociotechnical system is meant. |
| 智能体关系 | **agent relationship** | For the claim that an agent is a relation maintained by a runtime. |
| 被运行时维持的关系 | **a relationship maintained by the runtime** | Preferred near-verbatim formulation of the book's definition of agent. |
| 有限自主 | **bounded autonomy** | Use consistently; do not alternate with *limited autonomy* unless discussing a quantitative limit. |
| 自主性 | **autonomy** | Defined as latitude for ongoing action within goal, capabilities, and boundaries. |
| 决策跨度 | **decision span** | Distance between a human goal and actions selected by the agent. |
| 时间跨度 | **temporal span** | How long the system can act continuously. |
| 作用范围 | **scope of effect** | More precise than *scope* alone: how many objects an action can affect. |
| 后果可逆性 | **reversibility of consequences** | Use rather than *reversible consequences* when naming the design dimension. |
| 可撤销性 | **revocability** | Ability to withdraw permission or stop a course of action. |
| 可追责性 | **accountability** | Ability to explain and assign responsibility for an action; not blame-seeking. |
| 最小惊讶原则 | **principle of least surprise** | Established term; do not translate as *minimum surprise*. |
| 人机协商 | **human–machine negotiation** | The book's positive framing of interaction, beyond command-and-control. |
| 共同控制 | **shared control** | Preferred over *co-control* unless a formal term is needed. |
| 委托人 | **principal** | The person who sets the desired outcome; not simply *user*. |
| 操作者 | **operator** | Configures the environment and handles exceptions. |
| 审查者 | **reviewer** | Checks diffs, tests, and sources. |
| 被影响者 | **affected party** | May not participate in the session but bears consequences. |
| 环外监督者 | **supervisor outside the loop** | Keep the contrast with “human in the loop.” |
| 注意力预算 | **attention budget** | A finite human resource; use consistently across safety/UI chapters. |
| 责任流 | **responsibility flow** | Diagram showing who proposes, authorizes, executes, and verifies. |
| 控制流 | **control flow** | Standard technical term; contrast with *responsibility flow*. |
| 共同工作关系 | **shared working relationship** | Concluding formulation; avoids sentimental “partnership.” |

## 5. Runtime, state, and memory

| Chinese | Preferred English | Usage note / distinction |
|---|---|---|
| 回合 | **turn** | A larger action boundary formed around a batch of inputs; do not call it a *round* in technical prose. |
| 线程 | **thread** | A persistent conversation/work container spanning multiple turns; preserve **Thread** when it names the Codex App Server object. |
| 工作项 | **item** | A stream-observable unit such as a message, plan, tool call, tool result, diff, or approval request; preserve **Item** when it names the Codex App Server object. |
| 步骤 | **step** | One model request plus the tool work it produces. Keep lower case unless a UI/API identifier. |
| 一轮工作 | **a turn of work** | Chapter 7 title; more concrete than *a work cycle*. |
| 输入队列 | **input queue** | Messages arriving while a task runs. |
| 请求组装 | **request assembly** | Construction of the exact model request from sources available then. |
| 当时世界的快照 | **a snapshot of the world at that moment** | Keep temporal emphasis; it is not merely a data snapshot. |
| 流式响应 | **streaming response** | It is not “a character-by-character animation of final text.” |
| 终止条件 | **termination condition** | Use for loop/turn ending logic. |
| 工具回路 | **tool loop** | The model–tool iterative loop. |
| 继续条件 | **continuation condition** | Condition for proceeding to another step. |
| 取消 | **cancellation** | A first-class outcome/state, not deletion of the current loop. |
| 收敛（已开始工作） | **converge in-flight work** | Use for safely bringing already-started work to a settled state after interruption. |
| 重试 | **retry** | Do not imply safety; pair with idempotency and uncertainty where relevant. |
| 幂等性 | **idempotency** | Standard term. |
| 事件 | **event** | A typed, identified fact in the runtime/event log. |
| 事件流 | **event stream** | Event sequence used for projections and recovery. |
| 事件日志 | **event log** | Append-only record of facts, not just a display log. |
| 追加式 / 追加式日志 | **append-only / append-only log** | Preferred spelling; avoids the ambiguous *additive log*. |
| 事实源 | **source of truth** | Use carefully: “fact source” only where emphasizing event ontology. |
| 投影 | **projection** | A derived model-message, UI, audit, or telemetry view from events. |
| 模型可见即可重建 | **what is model-visible must be reconstructible** | Architectural principle. For the DeepSeek invariant, preserve exact code-style form: **“Model-visible means logged.”** |
| 模型可见规格 | **model-visible specs** | The precise tools/specifications shown to the model in a request view; keep distinct from the registry of all installed tools. |
| 稳定前缀 | **stable prefix** | Prompt portion deliberately kept unchanged for cache reuse. |
| 上下文窗口 | **context window** | Standard term. |
| 上下文工程 | **context engineering** | The broader practice, not merely prompt-writing. |
| 上下文预算 | **context budget** | A governance budget as well as a token budget. |
| 上下文污染 | **context contamination** | Preferred over *context pollution*, which is less idiomatic in English technical prose. |
| 上下文失真 | **context distortion** | Use where evidence is distorted by selection/compression. |
| 延迟加载 | **lazy loading** | Standard term. |
| 按需加载 | **on-demand loading** | Use for user/model-triggered availability, distinct from implementation-level lazy loading. |
| 提示缓存 | **prompt cache** | Keep this exact product/technical form. |
| KV cache | **KV cache** | Do not expand unless an introductory explanatory passage requires *key–value cache*. |
| 压缩 | **compaction** | The book uses an agent-runtime operation, not generic data compression. |
| 会话压缩 | **conversation compaction** | Summarizes historical context into a new context node. |
| 微压缩 | **microcompaction** | Keep closed or hyphenated consistently; preferred body form is **microcompaction**. |
| 输出截断 | **output truncation** | Preserve raw output elsewhere where the design calls for it. |
| 摘要节点 | **summary node** | A new context node created by compaction. |
| 恢复 | **recovery** / **resume** | Use *recovery* for the system property/process; preserve `resume` for a named operation/API. |
| 分叉 | **fork** / **forking** | A session lineage operation. Avoid *branch* unless discussing version control or a UI branch. |
| 谱系 | **lineage** | Parentage of a forked session. |
| 身份 | **identity** | In sessions/events, use with stable identifiers where needed. |
| 成对事件 | **paired events** | E.g., tool call/result; approval asked/decided. |
| 不可能状态 | **impossible state** | Standard state-machine language. |
| 未完成义务 | **outstanding obligations** | Crucial to the “session as ledger of commitments” metaphor. |
| 承诺账本 | **ledger of commitments** | Preferred over *commitment ledger*, which reads more financially literal. |
| 未知副作用 | **unknown side effect** | Must not be automatically rewritten as failure on recovery. |

## 6. Tools, execution, and safety

| Chinese | Preferred English | Usage note / distinction |
|---|---|---|
| 工具调用 | **tool call** | A structured candidate commitment, not action already taken. |
| 工具结果 | **tool result** | Includes successful execution, rejection, cancellation, error, or unavailability. |
| 工具中介 | **tool mediation** | Chapter title term: language reaches the world through this mediation. |
| 工具语义 | **tool semantics** | Includes execution environment, not only input/output schema. |
| 模式 / Schema | **schema** | Lower-case generic; preserve `Schema` only where source/API style demands it. |
| 结构验证 | **structural validation** | Parsing and validating call shape/parameters. |
| 类型化调用 | **typed call** | Use *type-safe call* only when the claim specifically concerns compile-time/type safety. |
| 执行器 | **executor** | The component performing an action. Distinct from router and registry. |
| 工具注册表 | **tool registry** | Runtime directory of tool implementations and identities. |
| 工具路由器 | **tool router** | Normalizes model response items and passes them to handlers. |
| 调度 | **scheduling** | Do not use *orchestration* unless referring to a specific orchestration service or broader product pipeline. |
| 并发安全 | **concurrency-safe** | Preserves the declaration/property language in source discussion. |
| 连续安全组 | **contiguous concurrency-safe group** | A Claude Code scheduling policy: adjacent safe calls form a parallel batch. |
| 并行只读、串行写入 | **parallel reads, serial writes** | Compact design maxim. |
| 屏障 | **barrier** | An exclusive call forms a barrier; not merely a *blocker*. |
| 有界滚动池 | **bounded rolling pool** | Bounded-concurrency scheduler; retain *rolling* where source's incremental admission matters. |
| 按模型顺序最终化 | **finalized in model order** | Results can complete out of order but are committed/presented in call order. |
| 执行环境 | **execution environment** | May be local process, remote sandbox, MCP server, browser, database, or agent. |
| 副作用 | **side effect** | Standard, including real-world state change. |
| 风险分类 | **risk classification** | A policy-level classification. |
| 策略层 | **policy layer** | Determines whether an action is allowed in principle. |
| 批准层 | **approval layer** | Human contextual judgment of a specific action/exception. |
| 沙箱层 | **sandbox layer** | Capability ceiling that enforces what the process can actually affect. |
| 能力 | **capability** | Whether an implementation exists; not synonymous with permission. |
| 可见权限 / 工具可见性 | **tool visibility** | Whether the model is shown a capability this turn. Avoid literal *visible permission*. |
| 策略授权 | **policy authorization** | Whether a specific call is allowed under policy. |
| 用户授权 / 人工批准 | **user approval** / **human approval** | Limited authorization for a concrete action; not an endorsement of the outcome. |
| 执行隔离 | **execution isolation** | What reality permits even after authorization. |
| 权限配置交集 | **permission profile intersection** | The final permission profile is the intersection of delegated authority and the task's requested profile; a subtask cannot create authority by requesting more. |
| 隔离 | **isolation** | Use for the general property; use *sandboxing* for the mechanism. |
| 最小权限 | **least privilege** | Use for credentials and delegated tools/agents. |
| 最小委托 | **least delegation** | Preferred for subagent permissions. |
| 一次性批准 | **one-time approval** | Limited to a single action/call. |
| 持久规则 | **persistent rule** | Distinguish from cached approval. |
| 批准缓存 | **cached approval** | Must have an explicit, explainable scope. |
| 升级（权限） | **escalation** | E.g., escalate a concrete capability; avoid vague “elevate permissions” if source is about sandbox scope. |
| 拒绝 | **denial** / **rejection** | Use *denial* for a policy/approval decision; *rejection* for a tool result or broader refusal. |
| 策略拒绝 | **policy denial** | One of the named tool-result categories. |
| 执行错误 | **execution error** | Action was attempted but did not achieve its expected result. |
| 协议错误 | **protocol error** | Candidate call cannot be understood/validated at the protocol level. |
| 不可用 | **unavailable** / **unavailability** | A required capability is not currently present. |
| fail closed | **fail closed** | Keep established security idiom; do not translate as “fail safely.” |
| 不可逆动作 | **irreversible action** | Requires stronger evidence and narrower authorization. |
| checkpoint | **checkpoint** | Preserve as an established product/runtime term. |
| Guardian | **Guardian** | Product/code proper noun; do not translate. |
| Guardian 审查线程 | **Guardian review thread** | A separately typed review thread, not a generic subagent or ordinary collaborator. |
| OS sandbox | **OS sandbox** / **operating-system sandbox** | Use latter on first explanatory mention, then former. |

## 7. Extension, protocol, and multi-agent vocabulary

| Chinese | Preferred English | Usage note / distinction |
|---|---|---|
| 插件 | **plugin** | Alters runtime structure; has installation/uninstallation lifecycle. |
| 一切皆插件 | **Everything Is a Plugin** | Preserve as DeepSeek Harness's own architectural slogan. |
| 钩子 / Hook | **hook** | Intervenes at a fixed lifecycle point; does not automatically receive a capital. |
| 技能 | **skill** | On-demand model-facing domain workflow/material, potentially including scripts/templates. |
| 工具搜索 | **tool search** | Discovery of available tools; distinct from text search. |
| MCP | **MCP** | Do not expand in repeated prose; on first use, **Model Context Protocol (MCP)** is acceptable. |
| 跨边界能力 | **cross-boundary capability** | Capability exposed across a process or remote-service boundary. |
| 扩展点 | **extension point** | A controlled point of augmentation. |
| 生命周期 | **lifecycle** | Includes installation, use, teardown, and cleanup. |
| 可逆 effect | **reversible effect** | Keep *effect* in lower case when discussing Cordis's construct. |
| 作用域 | **scope** | In plugin/Cordis context, use *scope*; distinguish from *scope of effect*. |
| 清理 / 卸载 | **cleanup / unload** | Use *unload* for plugin removal; *cleanup* for resource disposal. |
| 热重载 | **hot reload** | Standard term. |
| 幽灵工具 | **ghost tool** | Keep the vivid metaphor for a tool improperly left after lifecycle exit. |
| 失效的 disposer | **stale disposer** | Do not call it a *cleanup handler* when source refers to a `disposer`. |
| Profile | **profile** | A configuration/product composition; preserve initial capital only as an API/UI label. |
| Bundle | **bundle** | An aggregate of common capabilities. |
| 配置补丁层 | **configuration patch layer** | A layered override system; not a code patch. |
| 有效配置 | **effective configuration** | Final resolved settings after layered overrides. |
| 配置考古 | **configuration archaeology** | Retain this purposeful metaphor. |
| 能力接缝 | **capability seam** | Preferred and intentional: an explicit substitution boundary, not just an *interface*. |
| 服务定义 | **service definition** | Declares a capability interface. |
| 提供者 | **provider** | Implements/offers a service. |
| 消费者 | **consumer** | Uses a service, often via a model-callable tool. |
| 事件瀑布 | **event waterfall** | Retain the architecture term; capitalize only where code/API names it. |
| 终端派发 | **terminal dispatch** | Dispatch marking terminal completion; not a terminal/shell dispatch. |
| 单调 guard | **monotonic guard** | Preserve this technical phrase. |
| 围绕执行 | **around execution** | Use for an “around-execute” extension/gate. |
| agent loop | **agent loop** | Keep lower case in generic discussion; preserve `ReactLoopAgent` exactly. |
| 子智能体 | **subagent** | Closed compound is preferred. Do not use *sub-agent* unless matching an official UI/style. |
| 多智能体 | **multi-agent** | Hyphenated adjectival form; **multi-agent system(s)** in full. |
| agent team | **agent team** | Use when referring to a named product concept, not as a universal synonym for multi-agent. |
| 父任务 | **parent task** | Owns delegation/cancellation relationship. |
| 子任务 | **subtask** | Work unit delegated by a parent task. |
| worker | **worker** | Independent execution unit/process; preserve where source uses it. |
| 领导者 | **leader** | In Claude swarm context, the authorization-holding higher-level agent. |
| 上报 | **escalate to the leader** / **report upward** | Use *escalate* for a permission request; *report upward* for status. |
| 所有权 | **ownership** | Who owns task, result integration, cancellation, and cleanup. |
| 授权不能自动继承 | **authorization must not be inherited automatically** | Core multi-agent safety maxim. |
| 集成责任 | **integration responsibility** | The parent must validate/combine subagent results. |
| 产品状态纠缠 | **product-state entanglement** | A characteristic risk of highly productized agent systems: feature gates, UI modes, and handlers alter one another's paths. |
| 协议语义漂移 | **protocol semantic drift** | Core and client diverge on the meaning or presentation of protocol state. |
| 插件组合失效 | **plugin-composition failure** | Individually sound plugins fail when providers, listener order, or lifecycle composition is wrong. |

## 8. Evidence, research, and organizational terms

| Chinese | Preferred English | Usage note / distinction |
|---|---|---|
| 证据边界 | **evidentiary boundary** | Preferred over *evidence boundary* in formal analytical passages. |
| 不对称边界 | **asymmetric evidentiary boundaries** | The three case studies have unequal source access and licensing. |
| 源码事实 | **source-code fact** | A claim directly supported by fixed source code, license, tests, or official architecture docs. |
| 工程解释 | **engineering interpretation** | Inference from multiple implementation details. |
| 设计取舍 | **design trade-off** | Avoid *design choice* when consequences/costs matter. |
| 哲学与社会判断 | **philosophical and social judgment** | Needs argument; does not follow automatically from source code. |
| 证据等级 | **evidence grade** | Retain letter grades A–D. |
| 固定提交 | **pinned commit** | A specific commit used to freeze the research sample. |
| 固定版本 | **pinned version** | Use alongside *pinned commit* as appropriate. |
| 本地快照 | **local snapshot** | Be explicit that the Claude snapshot is non-official and read-only research material. |
| 开源边界 | **open-source boundary** | What is licensed/open versus product/cloud components not open sourced. |
| 可复核 | **open to verification** / **verifiable** | Use *open to verification* where public/fixed evidence is meant. |
| 可观察性 | **observability** | Standard system property; not simply human visibility. |
| 可追溯性 | **traceability** | Ability to trace a fact/action to source and history. |
| 审计 | **audit** | A process; use *audit trail* for the record. |
| 遥测 | **telemetry** | Data collection for operations/analysis; distinguish from event log. |
| 验收 | **acceptance** | A real-world completion check; use *acceptance test* only for a defined test. |
| 真实验收 | **real-world acceptance** | Confirms outcome beyond code/tests; do not weaken to *final check*. |
| 自述 | **self-report** | Model saying “done” is a self-report, not proof. |
| 验证高于自述 | **verification outranks self-report** | The conclusion's principle. |
| 来源可追溯 | **traceable to source** | Prefer this to *source traceability* in prose. |
| 组织运行时 | **organizational runtime** | A harness as organizational infrastructure, not a generic org environment. |
| 应用拥有意义，Harness 拥有行动连续性 | **the application owns meaning; the Harness owns continuity of action** | Codex platform principle: the host application owns business semantics, records, interface, and final consent; the Harness maintains the agent loop, state, streaming events, execution, and continuity. |
| 组织能力 | **organizational capability** | Credentials are lent organizational capabilities. |
| 凭据 | **credentials** | Tokens, cloud accounts, service identities; never *passwords* unless literal. |
| 凭据注入 | **credential injection** | Must be task/tool scoped and kept out of model context. |
| 数据最小化 | **data minimization** | Privacy principle for telemetry/logging. |
| 治理债务 | **governance debt** | The accumulated, unreviewed cost of permissive exceptions/defaults. |
| 默认值 | **defaults** | Organizational power often hides in defaults. |
| 责任域 | **domain of responsibility** | Use rather than *responsibility area* in governance passages. |
| 完成条件 | **completion criteria** | Product/acceptance condition; distinct from a model's stop condition. |
| 评测 | **evaluation** | Use *benchmark* only for a formal benchmark. |
| 失败形状 | **failure shape** | Retain as a useful systems phrase: how failure manifests and propagates. |

## 9. Proper names and source-sensitive forms

| Source form | English handling |
|---|---|
| Claude Code, Codex, DeepSeek Harness | Preserve product names exactly. |
| DeepSeek-V4-Pro, V4-Flash, V3, R1, V3.1, V3.2 | Preserve exact model/version styling as in the frozen source. |
| Claude 3.7 Sonnet, Claude 4, Sonnet 4.5, Opus 4.6, Opus 4.8, Fable 5 | Preserve exact product names; do not “correct” source timeline claims during translation. |
| o4-mini, o3, codex-1, GPT-5-Codex, GPT-5.1-Codex-Max, GPT-5.4, GPT-5.6 | Preserve exact styling. |
| Cordis, QueryEngine, React/Ink, Bun, Rust, TypeScript | Preserve. Explain only on first occurrence if the final English edition requires it. |
| Core, Protocol, App Server | Capitalize when denoting Codex architectural layers; lower case for generic uses. |
| Approval, Guardian, OS Sandbox | Capitalize only when referring to named Codex components/features; otherwise use lower-case generic terms. |
| Responses API, programmatic tool calling, computer use | Preserve established API/product terminology. |
| app-server | Preserve in repository paths/package names; use **App Server** in prose where it denotes the architectural layer. |
| developer preview | Use lower case unless reproducing an official label. |
| GA | On first mention, write **general availability (GA)** if the readership needs expansion. |

## 10. High-risk false friends and consistency checks

| Do not render as | Use instead | Why |
|---|---|---|
| harness = framework | **harness** / **agent harness** | A framework may supply components; the book's harness governs perception, action, time, power, evidence, and human intervention. |
| permission = approval | Layer-specific term | Visibility, policy authorization, approval, and sandbox enforcement are intentionally separate. |
| tool call = action | **candidate tool call** / **candidate action** where needed | The action is not real until validation, policy, approval, and execution. |
| context = memory | **context** vs. **memory** | Context is the current model input; memory requires durable, recoverable evidence/history. |
| log = transcript | **event log** vs. **transcript** | A transcript is one representation; the event log supports projections and recovery. |
| compaction = compression | **compaction** | Compaction rewrites/re-narrates usable history and has epistemic risk. |
| autonomy = unsupervised operation | **bounded autonomy** | Autonomy is latitude within stated goal, capability, and boundary. |
| sandbox = safety | **sandbox** plus policy/approval/semantic safeguards | Sandbox limits process capability; it cannot understand business meaning. |
| agent team = independent human-like team | **multi-agent resource coordination** when analytical | Avoid anthropomorphic overstatement. |
| source code proves product behavior | **source code supports a structural claim** | The manuscript distinguishes code, official documentation, inference, and philosophical judgment. |

## 11. Translation QA checklist for the later full-English pass

- Verify every instance of 权限 against the four-part distinction: capability, visibility, policy authorization, and approval, with sandbox enforcement separate.
- Keep **turn** and **step** distinct, including in captions, diagrams, and section headings.
- Retain the candidate/action distinction in all descriptions of tool calls and model outputs.
- Preserve the difference between **event log**, **projection**, **model context**, **transcript**, and **telemetry**.
- Do not normalize product-specific vocabulary across systems: Claude Code's `QueryEngine`, Codex's **Core/Protocol/App Server**, and DeepSeek Harness's **Cordis/Profile/Bundle/Capability Seam** are evidence-sensitive architectures, not interchangeable abstractions.
- Keep every statement about the Claude Code leaked snapshot qualified as a **local, non-official, read-only research snapshot**; do not describe it as open source.
- Preserve A/B/C/D evidence grades and avoid upgrading an engineering interpretation or philosophical judgment into a sourced fact.
- Preserve rhetorical pairings: *language/action*, *candidate/reality*, *control flow/responsibility flow*, *verification/self-report*, and *human attention/system autonomy*.
