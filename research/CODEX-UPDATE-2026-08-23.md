# Codex Harness 2026-08-23 增订研究札记

本札记为《模型之外》2026-08-23 增订版的 Codex 章节提供可复核证据。它把四种内容分开：OpenAI 官方公开陈述、固定源码快照中的直接事实、由多个实现细节支持的工程解释，以及本书自己的哲学判断。

## 1. 样本冻结

| 项目 | 取值 |
|---|---|
| 官方仓库 | <https://github.com/openai/codex> |
| 本次主线快照 | `c9b19deb09c1841ce7acc33ddb96276030936a29` |
| 快照提交时间 | 2026-08-23 10:06:57 UTC |
| 快照提交主题 | `Distinguish Guardian review threads from subagents (#40221)` |
| 对比基线 | `85fc4def358b7df21883e72ae8dda43a0f572f32`，2026-08-15 |
| 基线到本次快照 | 1,554 files changed；101,540 insertions；22,686 deletions |
| 最新稳定发布 | `rust-v0.149.0`，2026-08-20 |
| 仓库许可证 | Apache-2.0 |
| 本书读取日期 | 2026-08-23 |

本次分析以主线快照为“正在演化的实现”，以 `rust-v0.149.0` 为“最近稳定发布”。两者不能混称为同一版本。本机 `codex-cli 0.144.6` 只是当前安装状态，也不等于源码快照或最新稳定版。

## 2. 官方叙事发生了什么变化

OpenAI 在 2026-08-19 发布 [Codex as a platform: build on the open agent harness](https://learn.chatgpt.com/blog/codex-as-a-platform)，第一次把 Codex 明确描述为一个可复用、可嵌入、开源的 agent harness：App、CLI 与 IDE 是表面，底下由同一套 Codex harness 提供上下文组织、任务推理、工具使用、边界执行、审批与跨回合工作。

官方文章把 harness 定义为模型周围的执行系统：它负责理解任务、长期维护上下文、检查信息、调用工具、暴露进度、处理失败、必要时请求人类批准并交付结果。`app-server` 又把这些能力变成客户端协议，使应用能够创建 thread、启动 turn、接收事件并处理 approval。

这不是“Codex 开源范围扩大到所有产品”的同义词。OpenAI 的 [Open Source](https://learn.chatgpt.com/docs/open-source) 页面仍明确区分：CLI、SDK、app-server 和若干扩展基础设施开源；IDE extension 与 Codex cloud 不开源；模型访问和托管服务也不属于 Apache-2.0 仓库。

官方文章还给出一个必须谨慎解释的结果：在 ARC-AGI-3 上，保留推理与上下文压缩让 GPT-5.6 Sol 的得分从 13.3% 上升到 38.3%，同时把输出 token 降低六倍。它直接证明 harness 设计可以实质改变同一模型的任务表现；但这是 OpenAI 报告的特定模型、评测和配置结果，不能外推成跨模型或跨厂商的通用排名。

## 3. 三条嵌入路径，而不是一个万能 API

官方文档和源码共同显示出一条由轻到重的集成梯度：

1. `codex exec`：适合脚本、CI 和一次性非交互执行。调用者获得命令行边界和结构化输出，不必长期托管会话协议。
2. TypeScript SDK：当前实现包装 `codex exec`，通过 JSONL 接收事件；它把启动、继续和恢复 thread 做成程序接口，但仍复用 CLI 进程边界。
3. Python SDK：当前实现控制本地 `app-server`，通过 JSON-RPC 使用生成的类型；发布物固定配套 CLI runtime，从而降低版本漂移。
4. `app-server`：面向要把 agent 做成产品组成部分的宿主。它提供持久会话、事件流、审批、配置和远程控制，是最完整也最需要版本治理的接口。

因此，“SDK”不是唯一实现技术的别名。TypeScript SDK 与 Python SDK在进程边界上不同，但都把同一 Harness 的线程与回合语义带入应用。

## 4. App Server：把 Agent Loop 变成产品协议

[Codex App Server](https://learn.chatgpt.com/docs/app-server) 使用 JSON-RPC 风格协议。它把运行状态组织为三层基本对象：

- `Thread`：持久会话，保存跨多个 turn 的上下文；
- `Turn`：从用户输入开始，到 agent 完成、被中断或失败为止的一次运行；
- `Item`：消息、工具调用、工具结果、计划、diff、审批请求等可流式观察的最小工作单元。

典型生命周期是：`initialize` 握手，start/resume/fork thread，start/steer turn，持续接收 item 与状态事件，最后完成或 interrupt。稳定传输包括 stdio；WebSocket 仍属实验路径；源码和文档还包含 Unix socket、远程 TUI、remote code-mode host、认证、健康检查、有限队列与背压。生成的 TypeScript/JSON schema 与具体版本绑定，所以客户端不能把“能连上”误当作“协议永远兼容”。

2026-08-15 到 08-23 的改动让这一层更像产品底座：项目实体与 thread project metadata、MCP 状态和事件流、严格审查通知、浏览器与 computer-use 配置、持久 resume 设置、turn 成本处理、Bedrock 设置，以及大量 Guardian、residency、queue、remote thread store 和权限测试都进入 app-server 与协议 schema。

## 5. Core：一个 Turn 内真正发生的事

当前主线的关键调用链仍可从以下文件复核：

- `codex-rs/core/src/tasks/regular.rs`
- `codex-rs/core/src/session/turn.rs`
- `codex-rs/core/src/tools/router.rs`
- `codex-rs/core/src/tools/registry.rs`

`RegularTask::run` 先发出 `TurnStarted`，重置服务端推理包含状态，接收启动预热结果，然后调用 `run_turn`。一次 `run_turn` 返回后，它检查 active turn 的 input queue；若仍有输入便继续，而不是把运行中追加的消息悄悄丢掉。

`run_turn` 不是一个简单的 `while true`。当前实现会：

1. 在采样前检查 compaction；
2. 固定本轮模型可见状态；
3. 在因果允许时认领 pending input；
4. 组装项目指令、环境变化、插件注入、MCP/connector 信息与模型参数；
5. 用同一个 step-scoped context 对齐上下文、工具说明和后续工具调用；
6. 发起一次模型请求并流式处理 message、reasoning、tool call 等 response item；
7. 通过 ToolRouter 规范化调用，经 ToolRegistry 查找 runtime，执行并把结果写回会话；
8. 根据模型是否要求 follow-up、是否仍有待处理输入、是否接近上下文上限以及取消状态决定继续、压缩、滚转或结束。

工程上最重要的不是函数长度，而是“请求视图的一致性”：模型看到的上下文、看到的工具 schema 和 Harness 实际接受的工具调用必须属于同一个 step。否则动态插件、tool search、MCP 状态或用户 steering 可能让一次请求在开始和执行之间换掉规则。

## 6. 工具不是清单，而是暴露策略与运行时

当前 `ToolRouter` 同时持有 registry 与 `model_visible_specs`。这意味着“系统注册了哪些工具”和“当前模型看见哪些工具”可以分开。工具可以隐藏、延迟通过 namespace/tool search 暴露，也可以标记是否支持并行调用。

Router 负责把 provider response item 规范化为内部 `ToolCall`；Registry 负责工具定义、暴露状态、runtime 和 handler。随后 shell、patch、MCP、插件工具、多 agent 工具与 browser/computer-use 能进入各自的审批、策略、沙箱和事件路径。工具选择因此包含三次不同的决定：系统是否具备能力、当前请求是否向模型展示、这个具体动作是否获准执行。

`core-plugins` 在本次差异中继续扩张：执行器 hook、git policy、recommended plugin install 与 MCP executor 让扩展不只是“给 prompt 加一段文字”，而是进入工具发现、策略和执行管线。

## 7. 权限：从一个 approval mode 到能力交集

当前源码把安全分成相互独立但串联的层次：

- model 提出候选动作；
- tool policy 和 user authorization 判断调用是否在被委托范围内；
- approval/Guardian 处理需要人或自动审查的动作；
- permission profile 对文件系统、网络和外部能力做结构化限制；
- OS sandbox 与 exec-server 在执行边界强制落实；
- protocol/app-server 把请求、决定、结果和失败暴露给宿主 UI。

`permission_profile_intersection.rs` 表明最终能力可以由 authority 与 requested profile 求交集，而不是把子任务的声明当作新增授权。2026-08-23 的最新提交又把 `guardian_review` thread source 与普通 subagent source 分开。这是一个小而关键的语义修复：自动审查是在约束主任务，不是另一个拥有同等委托地位的协作者。

本次主线还出现 executable identity、worktree trust、no-follow 文件操作、统一 shell snapshot、远程 exec capability，以及 MCP issuer/凭据边界等加强。它们共同说明沙箱不只是“命令前弹窗”，而是一条从身份、授权、路径解析到进程执行的能力链。

## 8. 记忆、目标与多 Agent 已进入 Harness 内部

当前仓库除了 core/protocol/app-server，还包含 state、thread-store、memories、history-notes、goal、skills 与 multi-agent handler。状态层可以保存 thread metadata、project 归属、队列 revision 与恢复设置；memory runtime 具有抽取与全局整合的分阶段处理；goal 和 history notes 把长任务的意图与阶段性事实带到压缩后的上下文。

多 agent 工具则不只负责“启动一个模型调用”。它要维护 thread tree、agent identity、所有权、消息投递、等待/中断状态和父子授权。主 agent 的权限不应因创建子 agent 而扩大，子 agent 的请求也不能自动变成用户授权。Guardian 被单列进一步强化了这条边界。

## 9. 架构哲学：Harness 开放，意义留在应用

OpenAI 官方文章建议的不是把每一种工作都搬进通用聊天窗口，而是让业务应用保留自己的 dashboard、editor、queue、record、地图、审批流、系统记录与 MCP 服务，然后把 Codex Harness 嵌入其中。官方 Relay 示例也是这个模式：业务上下文和工具属于应用，Codex app-server 提供 agent loop 与沙箱执行，人保留关键动作的同意权。

由此可以得到本书的工程解释：Codex 2026 年 8 月的核心哲学已经从“一个协议化执行内核”前进为“一个开放、协议化、可被产品拥有的 agent 平台”。开放的是可运行和可审计的能力脊柱；宿主应用仍要决定工作意味着什么、哪些数据是事实源、谁能批准、怎样向人解释进度与后果。

## 10. 证据边界

- 官方页面支持 Codex 的公开产品定位、开源范围与接口承诺。
- 固定仓库快照支持本书对本地 core、protocol、app-server、SDK、工具、安全和状态实现的分析。
- 主线快照不是稳定发布，文件与协议可能继续变化。
- 仓库不能证明 IDE extension、Codex cloud、模型服务和所有托管基础设施的内部实现。
- 1554 个文件的差异规模说明更新广泛，但“规模大”本身不等于每一项都成熟或稳定。
- 哲学与组织判断是从实现边界推出的解释，不冒充源码作者的原话。

## 11. 固定阅读入口

- 官方平台文章：<https://learn.chatgpt.com/blog/codex-as-a-platform>
- Open Source：<https://learn.chatgpt.com/docs/open-source>
- App Server：<https://learn.chatgpt.com/docs/app-server>
- Codex SDK：<https://learn.chatgpt.com/docs/codex-sdk>
- 仓库：<https://github.com/openai/codex/tree/c9b19deb09c1841ce7acc33ddb96276030936a29>
- Agent loop：`codex-rs/core/src/tasks/regular.rs`、`codex-rs/core/src/session/turn.rs`
- Context：`codex-rs/core/src/context/`
- Tools：`codex-rs/core/src/tools/router.rs`、`codex-rs/core/src/tools/registry.rs`
- Protocol/App Server：`codex-rs/protocol/`、`codex-rs/app-server-protocol/`、`codex-rs/app-server/`
- Extensions：`codex-rs/core-plugins/`、`codex-rs/ext/`
- Security/Execution：`codex-rs/core/src/guardian/`、`codex-rs/protocol/src/permission_profile_intersection.rs`、`codex-rs/exec-server/`、`codex-rs/sandboxing/`
- State/Memory：`codex-rs/state/`、`codex-rs/thread-store/`、`codex-rs/memories/`
- SDKs：`sdk/typescript/`、`sdk/python/`
