---
layout: post
title: "常驻 Agent 的核心不是一直运行：解读 Anthropic《Building always-on agents》"
description: "结合 Anthropic 发布的《Building always-on agents》，梳理常驻 Agent“休眠—唤醒—保存状态”的运行周期，以及事件收件箱、定时器、记忆、权限与发件箱五项核心原语。"
category: tech
---

提起“常驻在线”的 AI Agent（Always-on Agent），很多人直觉里会想到一个 7×24 小时挂在后台、不断轮询并持续消耗 Token 的长驻进程。但“常驻”描述的其实是用户体验，而不是底层运行方式：真正实用的常驻 Agent 大部分时间都处在零 Token 消耗的休眠状态，只在事件到达时短暂唤醒、完成工作、保存状态，随后再次休眠。

![左侧收件箱与时钟触发短暂脉冲，中间棱镜在记忆文件与权限盾牌守护下唤醒处理，右侧发出单封结果信件后恢复平静休眠](https://image.tongchenblog.cn/articles/building-always-on-agents/cover-40dd985259ec.jpg)

2026 年 11 月 13 日，Anthropic 工程师 William Hu 在 Claude 平台发布了架构指南 [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)，系统拆解了这类 Agent 的外围基础设施与设计模式。[1]

按照原文的定义，常驻 Agent 具备两个核心特征：**有状态（stateful）**与**主动性（proactive）**——它能够跨多次会话管理上下文，并在没有人类实时盯守的情况下主动采取行动。在最底层，它跑的依然是普通 Agent 的[核心循环](https://www.anthropic.com/research/building-effective-agents)；真正的差异来自外围架构：由一套基础原语共同控制它何时醒来、两次运行之间保留什么信息，以及工作成果如何交付给用户。[1][2]

原文指出，这类形态近期重新受到关注，主要得益于两项模型侧的变化：一是最新模型的判断力更稳，能更准确地理解用户意图、把握何时需要主动向用户确认；二是推理成本持续下降，长周期任务受益尤为明显——例如在[一项长周期编程基准测试](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)中，Opus 5.5 每解决一个任务的成本比 Opus 5 降低了 78%，而在常规工作负载上的降幅约为 40%。[1][3]

下文先完整梳理这篇文章提出的运行模型与五项核心原语，最后结合后台系统工程实践谈谈我的理解与补充。

## 一、先拆解运行周期：Run、Session 与休眠

理解常驻 Agent 的第一步，是把**单次运行（Run）**、**会话（Session）**与**跨运行状态**区分开来。

在原文给出的时间线模型中，Agent 绝大多数时间都在休眠，不占用活跃计算，也不消耗 Token。每当外部或内部触发条件满足时，系统才唤醒它执行一小段工作，这段工作就叫作一次 **Run**：

1. 接收触发本次工作的事件；
2. 启动或恢复一个会话（Session）；
3. 运行 Agent 工具调用循环，推进任务；
4. 将需要跨次保留的信息写回持久存储，然后重新进入休眠。

这里的 **Session** 指的是消息与工具调用的完整对话记录（transcript）。每一次 Run 都在某个 Session 内部执行：如果当前事件是在延续之前的工作（比如用户回复了上一条消息），Run 就恢复已有 Session；如果是全新的独立触发，就开启一个新 Session。[1]

**这个抽象把“长期在线”的责任从模型进程身上卸了下来。** 模型不需要一直醒着维持记忆，只要外围架构能可靠地接住事件、管好时间、存住状态，无数次短暂的 Run 串联起来，在用户眼里就是一个随时在线的助手。

## 二、支撑外围架构的五项核心原语

围绕上述运行周期，原文将常驻 Agent 的外围架构归纳为五项核心原语：**事件收件箱（Event inbox）**、**定时器（Timers）**、**记忆（Memory）**、**权限（Permissions）**与**发件箱（Outbox）**。[1]

可以先从整体职责上看清它们的分工：

| 核心原语 | 解决的核心问题 | 关键组成或机制 |
| --- | --- | --- |
| 事件收件箱（Event inbox） | 承接多源异步触发，避免并发冲突与崩溃丢事件 | 持久化事件表、HTTP Handler、单活跃 Worker |
| 定时器（Timers） | 让休眠中的系统按计划或自我约定主动醒来 | 跟进（Follow-ups）、例行计划（Schedules）、Scheduler |
| 记忆（Memory） | 在离散的多次 Run 之间保持上下文连续性 | 持久化文件目录、索引按需加载、离线整理（Dreaming） |
| 权限（Permissions） | 控制无人值守执行时的安全风险半径 | 凭据代理注入、Auto mode 分类拦截、延迟工具调用 |
| 发件箱（Outbox） | 管理后台结果的交付节奏、异常重试与信噪比 | `send` 工具或发件表 + Dispatcher、基于 Evals 调优频率 |

下面逐一展开这五项原语的设计要点。

### 1. 事件收件箱（Event inbox）：把外部触发与模型执行解耦

普通聊天 Agent 只有用户发消息时才会动起来；常驻 Agent 则可能被 Webhook、定时任务、后台作业等多种来源唤醒。

一种很诱人但脆弱的做法，是让每个事件源直接调用 Agent。原文指出了它的典型故障模式：两个事件同时到达会拉起相互竞争的并发 Run，互相覆盖状态；而运行中途一旦进程崩溃，当前事件就会直接丢失。[1]

引入**事件收件箱**的目的，就是让所有触发源只负责把事件投递进收件箱，再由后台 Worker 统一领取处理。最简实现包含三部分：

- **持久化事件列表**：通常是关系型数据库里的一张表，新事件按行追加，记录处理状态，并利用来源提供的唯一标识做幂等去重。原文建议起步时采用**每个用户一个收件箱**的粒度，后续需要更高并行度时再进一步拆分。
- **接入处理器（Handler）**：通常是 HTTP 接口，负责把外部请求写入收件箱并唤醒 Worker。
- **工作进程（Worker）**：读取待处理事件，拉起一次 Run，等待循环结束后将对应事件标记为完成。

针对收件箱的工程细节，原文总结了四条非常实用的最佳实践：[1]

- **Handler 要快速确认返回。** 许多 Webhook 提供方会把慢响应当作投递失败并触发重试。因此 Handler 只做轻量校验，落库后立即响应；像提示词注入（Prompt Injection）筛查这类较重的检查，留到 Run 启动后再做。
- **收件箱必须是唯一事实来源（Source of Truth）。** Worker 被唤醒后，第一步永远是从收件箱拉取最新的未完成事件。这样即便 Worker 在运行中途挂掉，新拉起的 Worker 也能捡起同一条事件重试，不会丢活。
- **每个收件箱同一时刻只保留一个活跃 Worker。** 用串行化防止两次 Run 重复执行或踩踏彼此的状态。如果运行期间又来了新事件，系统可以在三种明确策略中选一种：留给下一轮 Run、并入当前正在执行的 Run，或者中断当前运行并重启。
- **合并积压的待处理事件。** 例如用户连续发了三四条补充消息，Worker 可以把它们打包进同一次 Run，让 Agent 看完全部上下文后只回复一次，而不是机械地逐条回复。

### 2. 定时器（Timers）：让被动的系统具备主动性

如果只有收件箱，Agent 依然只能被动等待外部敲门。配合**定时器**之后，它才真正具备了主动性。原文将定时器分为两类：[1]

- **跟进（Follow-ups）**：Agent 在运行过程中**自己给自己设定的单次截止时间**。比如发出一封询问后，设定稍后醒来检查对方有没有回复。触发后直接标为已完成。
- **例行计划（Schedules）**：按已知周期重复执行的任务，比如每日简报。数据结构与 Follow-up 类似，但需要额外记录重复规则，触发后把到期时间更新为下一周期。

在存储边界上，**定时器应当放在独立的持久化表中，不要直接混进事件收件箱**——收件箱里只应该存放“此刻已经准备好要处理”的事件。

定时器本身也不会直接启动 Run，而是由独立的后台调度器（Scheduler，可以自建轮询服务，也可以借助持久化执行引擎）按固定间隔扫描到期记录：先按类别更新定时器状态（标为完成或推进下次执行时间），再往事件收件箱里写入一条新事件并唤醒 Worker。[1]

这样一来，无论是外部 Webhook、用户消息，还是内部到期的时间任务，最终都汇入同一条收件箱消费链路，不需要维护两套并发与重试逻辑。

### 3. 记忆（Memory）：跨离散运行保持连续性

由于每次 Run 都是短暂且离散的，常驻 Agent 必须依靠独立的**记忆层**来维持跨会话连续性。

在 Claude Code 的 [Auto memory](https://code.claude.com/docs/en/memory) 以及 Messages API 的 [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) 中，记忆在模型视角下被抽象为**一组文件目录**；对于常驻 Agent，这些目录背后应映射到数据库或对象存储等持久化介质，确保记忆生命周期独立于任何单个 Worker 进程。[1][4][5]

什么东西该写进记忆？原文给出了一条清晰的经验法则：**只存 Agent 无法重新查到的信息。** 如果某项事实本来就保存在外部系统（例如 Issue 跟踪系统）里，记忆中只存一个指向它的指针，不要把内容复制过来变成一份容易过期的副本。[1]

围绕日常运行，原文建议按四类文件组织记忆（并在架构示意图中给出了 `instructions.md`、`index.md`、`reported.md` 搭配 `notes/` 与 `progress/` 目录的示例）：[1]

- **用户指令（User instructions）**：用户对 Agent 行为方式的要求（如 `instructions.md`）。因为无人值守运行时用户不在旁边随时纠偏，这类指令必须在每次 Run 启动时固定加载。
- **用户笔记（User notes）**：Agent 逐渐了解到的用户角色、偏好及历史指正。早期可以放进单个文件；规模增长后拆成多个小文件（如放入 `notes/` 目录），每次 Run 启动时只加载一份轻量索引（`index.md`），需要细节时再由 Agent 按需读取具体文件。
- **已发送消息记录（Past messages）**：记录已经向用户汇报过的内容（如 `reported.md`，或由 Worker 直接加载最近几轮对话消息），防止 Agent 每次醒来把同样的话再说一遍。
- **任务进度（Task progress）**：为每个跨周期推进的任务维护进度文件（如放入 `progress/` 目录），写明已完成的部分与待办事项。同样只预加载索引，按需拉取明细，让后续 Run 能准确接着往下做。

除了在 Run 执行期间同步读写，原文还提到了**离线整理（Dreaming）**：定期回顾过往会话，替换过时条目，并挖掘跨多次运行才会显现的规律。[1][6]

#### 上下文窗口与缓存开销控制

每次 Run 真正开始干活之前，都需要先把系统提示词、工具定义和基础记忆文件放进上下文窗口。原文将这部分每次必带的初始内容称为上下文“固定开销（overhead）”，建议保持精简，并启用[提示词缓存（Prompt Caching）](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)来降低重复调用成本。[1][7]

新会话只带这部分固定开销加上触发事件；恢复已有会话时，则会把该会话此前的消息和工具调用记录一并带回来。随着同一会话越跑越长，系统要么对早期消息做[上下文压缩（Compaction）](https://platform.claude.com/docs/en/build-with-claude/compaction)，要么干脆另起新会话——**这两种做法都会丢失历史细节，所以凡是需要长期保留的结论与进展，都必须在运行过程中及时写进持久记忆。**[1][8]

### 4. 权限控制（Permissions）：收敛无人值守时的风险半径

原文明确指出，**权限是常驻 Agent 风险最高的地方**。原因很直接：每一次 Run 都握着用户的访问权限，而且在设计上就是无人值守运行的。面对每一次工具调用，系统都必须判断是自行放行、直接拦截，还是停下来等待人工批准。[1]

为此，原文组合了三层机制：

- **凭据隔离与外部代理注入（Credential store）**：常驻 Agent 往往需要访问密码或 Access Token 才能干实事，但敏感凭据不应直接暴露在 Agent 运行环境内。[推荐做法](https://code.claude.com/docs/en/agent-sdk/secure-deployment#credential-management)是在环境外部署一层代理服务：Agent 发出不带真实密钥的请求，由代理在转发前注入凭据。[1][9]
- **自动模式（Auto mode）**：为了减少频繁中断，可以像 Claude Code 的 [Auto mode](https://www.anthropic.com/research/claude-code-auto-mode) 一样，用分类器审查较高风险的动作，自动拦下危险操作并促使模型改用更安全的路径；真正重大的决策仍然交回人工审查。[1][10]
- **延迟工具调用（Deferred tool calls）**：当遇到必须找用户澄清或请求授权的操作时，不能让进程傻等。借助 [Hook 延迟机制](https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later)，系统会在工具调用中途直接结束当前 Run，并将整个 Session 状态完整保存下来；随后将审批请求展示给用户（例如通过 [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview) 渲染成交互卡片）。等用户做出回应后，这条回应会作为新事件进入**事件收件箱**，拉起一次新的 Run 来恢复先前保存的 Session 继续执行。在等待人工回复的空档里，Worker 可以照常处理其他事件，既不阻塞队列，也不空烧 Token。[1][11][12]

### 5. 发件箱（Outbox）：管理交付节奏与信噪比

交互式 Agent 通常一边思考、一边把生成的文字流式展示给用户；常驻 Agent 则把绝大部分过程留在后台，只向用户交付最终结果和少量必要背景。

在原文的设计里，每一次 Run 结束时只有三种归宿：[1]

1. 向发件箱写入一条待发送给用户的消息；
2. 判断当前无需打扰用户，什么也不发；
3. 发起一次延迟工具调用，向用户请求授权或补充信息。

对于大多数简单场景，直接给 Agent 提供一个发送消息的 `send` 工具就够用了。**只有当你需要控制消息发送节奏（pacing），或者需要让系统具备发送失败后的错误恢复能力时，才需要引入正式的发件箱。**[1]

正式发件箱的结构与事件收件箱对称：一张独立的待发消息表，配一个后台投递服务（Dispatcher）。Dispatcher 读取待发记录，决定何时投递并完成实际发送；延迟工具调用产生的审批请求既可以走发件箱，也可以直接在产品界面中展示。

比投递机制更难拿捏的，是**到底该发多少消息**。发得太勤会变成恼人的噪音，发得太少又会漏掉关键提醒。原文建议搭建专门的评测（Evals）来寻找平衡点，并给出了一条经验判断：**实践上，让 Agent 一开始保持安静克制，再随着时间推移逐步赢得用户的注意力，效果更好。**[1]

## 三、五个组件如何闭环协作

把这五项原语拼在一起，就能看到一个完整的自维持循环：

每一次工作都始于**事件收件箱**里的一条事件——它的源头可能是用户发来的消息、外部系统的 Webhook，或是**定时器**到期后由调度器塞入的提醒。**Worker** 取出事件，在新建或恢复的 **Session** 中唤醒 Agent 执行一次短暂的 **Run**。运行期间，Agent 读取**记忆**建立上下文基准，在**权限**机制约束下调用外部工具，把新学到的信息和任务进展写回记忆，必要时再给自己设一个未来的跟进定时器。最后，无需通知就直接休眠；需要沟通则写入**发件箱**由 Dispatcher 送达用户——而用户的回复又会化作一条新事件回到收件箱，推动下一轮循环。[1]

每次 Run 都很简短，但这个外围循环可以无限延续下去。这就是“常驻在线”体验背后的真实结构。

## 四、读后思考：常驻 Agent 拼的其实是传统系统工程

读完这篇指南，我最大的感受是：**把“常驻智能”拆开来看，里面决定系统生死的，大半都是经典的后台与分布式系统工程。**

首先，文章最关键的贡献，是帮开发者纠正了架构重心。很多人做常驻 Agent 时，容易把精力全花在写更复杂的系统提示词或堆叠多代理编排上，却让 Webhook 直接打穿到模型循环里。原文展示的五项原语——持久化队列缓冲、单 Worker 串行消费、按源标识去重、定时存储与就绪队列分离、外部代理隔离密钥、发件箱异步投递——本质上是用确定性的系统管道，把不确定的模型推理包裹起来。这与我之前在[《如何让定时任务长期可靠地执行》]({{ site.baseurl }}/reliable-scheduled-tasks/)里讨论的幂等身份、事务性发件箱以及“安静结束也要留痕”思路完全一致。

其次，**延迟工具调用（Deferred tool calls）**的设计非常值得借鉴。在无人值守自动化里，人工审批一直是个两难问题：不拦，怕高危操作闯祸；同步挂起等审批，又会占死工作线程和连接上下文。把“等待人工批准”变成“保存会话快照 → 结束当前 Run → 用户响应作为新事件入箱恢复”，相当于用异步状态机消除了长连接等待，让安全审批和后台吞吐不再对立。

同时，原文作为一篇面向通用模式的架构导览，刻意保持了简洁。真要把这套架构放进生产环境，我认为团队至少还要补齐三处工程细节：

- **坏事件的死信隔离与重试上限。** 原文强调“Worker 崩溃后新 Worker 从收件箱重新拉取同一事件重试”。但如果触发崩溃或超时的根源就在这条事件本身（例如畸形负载或触发某工具死循环），在“单收件箱单活跃 Worker”的串行约束下，无限重试会直接堵死该用户后续的所有正常事件。收件箱状态机必须包含尝试次数上限与死信（Dead-letter）隔离状态。
- **持久记忆的污染治理与人工可见性。** 让模型自主维护 `notes/`、`progress/` 甚至通过 Dreaming 回顾改写记忆，确实能减轻上下文负担；但模型总结错了的时候，错误认知也会跨会话固化下来。正如业务系统里“模型笔记不应自动升级为业务规则”，生产上最好把用户明确下达的刚性规则与模型自己归纳的经验严格分仓，并对记忆变更保留版本记录与人工修正入口。
- **防唤醒风暴与成本硬护栏。** 虽然休眠阶段不花一分钱，但高频外部 Webhook，或者模型在循环里频繁给自己设几分钟后的 Follow-up 定时器，依然可能把“间歇休眠”跑成事实上的高频轮询。在 Handler 与 Scheduler 侧加上单用户唤醒速率限制、最小定时间隔和每日预算熔断，是上线前不可省掉的保护。

归根结底，评价一个常驻 Agent 做得好不好，不在于它一直在后台忙活了多久，而在于三件事：**没事的时候能不能安静休眠不添乱，醒来的时候能不能接上之前的状态不丢活，遇到越界动作的时候能不能稳稳停下来等人确认。** 先把收件箱、状态边界和权限护栏搭扎实，再逐步放大它的主动性，才是一条让人放心的落地路径。

## 参考资料

以下资料核验于 2026 年 11 月 16 日。文中涉及的模型基准降幅引用自 Anthropic 官方说明，代表特定基准测试下的对比结果。

1. William Hu / Anthropic：[Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)。本文解读的核心文章（2026 年 11 月 13 日发布）。
2. Anthropic：[Building effective agents](https://www.anthropic.com/research/building-effective-agents)。Agent 基础执行循环与工作流模式。
3. Claude Platform Docs：[Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence)。长周期任务与常规工作负载下的模型成本效率对比。
4. Claude Code Docs：[Manage Claude's memory](https://code.claude.com/docs/en/memory)。基于文件目录的自动记忆机制。
5. Claude Platform Docs：[Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)。Messages API 中的持久化记忆工具规范。
6. Anthropic：[Components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)。运行中记忆保存与跨会话离线记忆整理（Dreaming）。
7. Claude Platform Docs：[Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)。降低每次运行固定上下文开销的缓存机制。
8. Claude Platform Docs：[Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction)。长会话历史消息的压缩摘要机制。
9. Claude Code Docs：[Secure deployment - Credential management](https://code.claude.com/docs/en/agent-sdk/secure-deployment#credential-management)。通过外部代理向出站请求注入敏感凭据。
10. Anthropic：[Claude Code auto mode](https://www.anthropic.com/research/claude-code-auto-mode)。利用分类器拦截高危操作以支持无人值守执行。
11. Claude Code Docs：[Hooks - Defer a tool call for later](https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later)。挂起工具调用并保存会话状态等待用户输入。
12. Model Context Protocol：[MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview)。用于展示审批请求等交互式界面的扩展规范。
