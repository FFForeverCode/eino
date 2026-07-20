# Eino Agent 核心模块深度讲解

> 本文档聚焦 Eino 的 **智能体（Agent）核心模块 `adk/`（Agent Development Kit）**，系统讲解其模块划分、架构设计、各子模块的具体技术设计与实现、以及关键技术亮点，并附源码位置便于对照阅读。

---

## 目录

1. [项目核心模块总览](#一项目核心模块总览)
2. [Agent 核心模块构成](#二agent-核心模块构成)
3. [Agent 抽象接口层](#三agent-抽象接口层设计)
4. [ChatModelAgent —— 核心执行引擎](#四chatmodelagent--核心执行引擎)
5. [ReAct 循环与内部状态](#五react-循环与内部状态)
6. [Runner 与执行入口](#六runner--执行入口)
7. [会话与运行上下文（runctx）](#七会话与运行上下文-runctx)
8. [flowAgent 流水线](#八flowagent-流水线)
9. [中断与恢复（Interrupt/Resume）](#九中断与恢复-interruptresume)
10. [多智能体：AgentTool 与 Transfer](#十多智能体agenttool-与-transfer)
11. [Handler / Middleware 扩展体系](#十一handler--middleware-扩展体系)
12. [ChatModel 增强：Retry 与 Failover](#十二chatmodel-增强retry-与-failover)
13. [预置 Agent（prebuilt）与中间件（middlewares）](#十三预置-agentprebuilt与中间件middlewares)
14. [整体协作关系与数据流](#十四整体协作关系与数据流)
15. [工具调用模块（Tool Calling）](#十六工具调用模块tool-calling)
16. [记忆模块（Memory）在 Eino 中的实现](#十七记忆模块memory在-eino-中的实现)
17. [Agent 核心模块完整性对照](#十八agent-核心模块完整性对照)

---

## 一、项目核心模块总览

从整个 Eino 仓库看，**核心模块**可分为四类：

| 分类 | 模块 | 角色 |
|------|------|------|
| **数据基座** | `schema/` | 消息、流、文档、工具信息等底层类型 |
| **组件抽象** | `components/` | ChatModel / Tool / Retriever / Embedding 等接口 |
| **编排引擎** | `compose/` | Graph / Chain / Workflow / ToolsNode，把组件编译成 `Runnable` |
| **智能体套件** | **`adk/`** | 本文主角：构建"会自主决策"的 Agent |

> `adk/` 建立在 `compose/` 之上（ChatModelAgent 内部就是编译好的 Graph），并大量复用 `schema/` 与 `components/`。它是整个框架面向"Agent 应用开发者"的最上层门面。

---

## 二、Agent 核心模块构成

`adk/` 内部按职责可拆分为如下子模块：

```mermaid
graph TB
    subgraph 接口与事件[接口 & 事件模型]
        IFACE[interface.go<br/>TypedAgent/Event/Action/Input]
    end
    subgraph 执行引擎[核心执行引擎]
        CMA[chatmodel.go<br/>ChatModelAgent]
        REACT[react.go<br/>ReAct 循环 & State]
        TURNLOOP[turn_loop.go<br/>回合循环调度]
    end
    subgraph 运行时[运行时 & 入口]
        RUNNER[runner.go<br/>Runner 入口]
        RUNCTX[runctx.go<br/>会话/上下文/事件]
        FLOW[flow.go<br/>flowAgent 流水线]
        CANCEL[cancel.go<br/>取消传播]
    end
    subgraph 扩展[扩展 & 高级能力]
        HANDLER[handler.go<br/>Middleware/Handler]
        WRAP[wrappers.go<br/>模型/工具包装]
        RETRY[retry_chatmodel.go]
        FAILOVER[failover_chatmodel.go]
        INT[interrupt.go<br/>中断恢复]
        ATOOL[agent_tool.go<br/>Agent 转工具]
        TRANSFER[deterministic_transfer.go<br/>WorkflowAgent]
    end
    subgraph 生态[预置能力]
        PREBUILT[prebuilt/<br/>deep/supervisor/planexecute]
        MW[middlewares/<br/>skill/plantask/summarization...]
    end

    IFACE --> CMA
    CMA --> REACT
    CMA --> TURNLOOP
    RUNNER --> FLOW
    FLOW --> CMA
    RUNCTX --> FLOW
    CANCEL --> FLOW
    HANDLER --> CMA
    WRAP --> CMA
    RETRY --> WRAP
    FAILOVER --> WRAP
    INT --> CMA
    ATOOL --> CMA
    TRANSFER --> FLOW
    PREBUILT --> CMA
    MW --> HANDLER
```

各子模块职责一览：

| 文件/目录 | 职责 |
|-----------|------|
| [`interface.go`](adk/interface.go) | 定义 `TypedAgent`、`AgentEvent`、`AgentAction`、`AgentInput/Output` 等核心抽象与事件模型 |
| [`chatmodel.go`](adk/chatmodel.go) | `ChatModelAgent` 实现，最常用的 Agent；配置、执行上下文、GenModelInput |
| [`react.go`](adk/react.go) | ReAct 循环的内部 `State`、迭代控制、checkpoint 兼容 |
| [`turn_loop.go`](adk/turn_loop.go) | 回合（Turn）级循环调度、缓冲（turn_buffer） |
| [`runner.go`](adk/runner.go) | `Runner`/`TypedRunner` 执行入口，Run/Query/Resume |
| [`runctx.go`](adk/runctx.go) | `runSession` 会话状态、事件序列、SessionValues |
| [`flow.go`](adk/flow.go) | `flowAgent` 统一执行流水线，负责多智能体编排、命名、路径 |
| [`cancel.go`](adk/cancel.go) | 取消信号在 Agent 树中的传播 |
| [`interrupt.go`](adk/interrupt.go) | 中断/恢复原语，`InterruptInfo`、`Interrupt`、`StatefulInterrupt` |
| [`agent_tool.go`](adk/agent_tool.go) | 把 Agent 包装成 Tool（推荐的多智能体范式） |
| [`handler.go`](adk/handler.go) | `ChatModelAgentMiddleware` 接口式扩展体系 |
| [`wrappers.go`](adk/wrappers.go) | 模型/工具的内部包装链（事件发送、回调注入等） |
| [`retry_chatmodel.go`](adk/retry_chatmodel.go) | 模型调用重试 |
| [`failover_chatmodel.go`](adk/failover_chatmodel.go) | 模型故障转移 |
| [`deterministic_transfer.go`](adk/deterministic_transfer.go) | 确定性转交（WorkflowAgent） |
| [`prebuilt/`](adk/prebuilt) | 开箱即用 Agent：DeepAgent、Supervisor、PlanExecute |
| [`middlewares/`](adk/middlewares) | 中间件：技能、任务规划、摘要、上下文缩减、文件系统等 |

---

## 三、Agent 抽象接口层设计

### 3.1 核心接口 TypedAgent

所有 Agent 都实现 [`adk.TypedAgent[M]`](adk/interface.go:453)：

```go
type TypedAgent[M MessageType] interface {
    Name(ctx context.Context) string
    Description(ctx context.Context) string
    Run(ctx context.Context, input *TypedAgentInput[M],
        options ...AgentRunOption) *AsyncIterator[*TypedAgentEvent[M]]
}
type Agent = TypedAgent[*schema.Message]
```

**技术设计要点**：

1. **泛型参数化消息类型** `M`：受 `MessageType` 密封约束（[`interface.go`](adk/interface.go:43)），只允许 `*schema.Message`（标准）与 `*schema.AgenticMessage`（多模态 Agentic）两种，外部无法扩展。这样同一套逻辑既支持传统对话，也支持 Agentic 协议，且编译期类型安全。
2. **事件流返回值** `AsyncIterator[*TypedAgentEvent[M]]`：`Run` 不直接返回结果，而是返回**异步事件迭代器**，让调用方以流式消费 Agent 执行过程中产生的每个事件（模型输出、工具结果、动作、错误）。这是"可观测的、可流式的、可中断的"Agent 执行模型的基础。
3. **可恢复接口** [`TypedResumableAgent[M]`](adk/interface.go:481)：在 `TypedAgent` 上增加 `Resume()`，用于中断后恢复。

### 3.2 事件模型 TypedAgentEvent

[`TypedAgentEvent[M]`](adk/interface.go:419) 是 Agent 执行的原子输出单元：

```go
type TypedAgentEvent[M MessageType] struct {
    AgentName string
    RunPath   []RunStep      // 从根 Agent 到当前事件源的执行路径
    Output    *TypedAgentOutput[M]  // 消息输出（完整或流）
    Action    *AgentAction   // 动作（退出/转交/中断/跳出循环）
    Err       error
}
```

- **Output**：承载模型生成或工具结果，`TypedMessageVariant` 支持"完整消息"或"流式（`MessageStream`）"两种形态，流式时可在不消费流的前提下先拿到 `Role`/`ToolName` 元信息。
- **Action**：见 [`AgentAction`](adk/interface.go:357)，包括 `Exit`、`TransferToAgent`、`BreakLoop`、`Interrupted`（含内部 `core.InterruptSignal`）。
- **RunPath**：框架自动维护的执行路径，用于多智能体场景定位事件来源。

**技术亮点**：事件同时具备 **gob 序列化能力**（[`GobEncode/GobDecode`](adk/interface.go:126)），因此可作为 checkpoint 的一部分持久化——这是中断/恢复能跨进程工作的关键。流式事件在序列化时会先 `Concat` 成完整消息再编码。

### 3.3 输入 TypedAgentInput

[`TypedAgentInput[M]`](adk/interface.go:440) 携带 `Messages []M` 与 `EnableStreaming bool`，决定本次执行是否走流式。

---

## 四、ChatModelAgent —— 核心执行引擎

[`ChatModelAgent`](adk/chatmodel.go:419)（泛型 `TypedChatModelAgent[M]`）是最常用、也是能力最完整的 Agent 实现。绝大多数上层 Agent（DeepAgent、Supervisor 等）都基于它构建。

### 4.1 配置 TypedChatModelAgentConfig

核心配置见 [`TypedChatModelAgentConfig[M]`](adk/chatmodel.go:260)：

| 字段 | 作用 |
|------|------|
| `Name` / `Description` | 标识与能力描述；作为 sub-agent 工具时必填 |
| `Instruction` | 系统提示词，支持 f-string 占位符注入 SessionValues（如 `{Time}`、`{User}`） |
| `Model` | 底层 `model.BaseModel[M]`；若用工具需支持 `model.WithTools` |
| `ToolsConfig` | 工具配置（见 4.2） |
| `GenModelInput` | 把 instruction + input 转换为模型输入的钩子（核心定制点） |
| `MaxIterations` | ReAct 最大迭代次数，默认 20，超限报 `ErrExceedMaxIterations` |
| `Handlers` / `Middlewares` | 扩展点（见第十一节） |
| `ModelRetryConfig` | 模型重试策略 |
| `ModelFailoverConfig` | 模型故障转移策略 |
| `Exit` / `OutputKey` | 退出工具、输出写入会话（多智能体相关，官方标注 NOT RECOMMENDED） |

### 4.2 工具配置 ToolsConfig

[`ToolsConfig`](adk/chatmodel.go:136) 内嵌 `compose.ToolsNodeConfig`，并扩展两项关键能力：

- **`ReturnDirectly map[string]bool`**：指定某些工具被调用后 Agent **立即返回**（不再进入下一轮模型生成）。典型用于"最终答案工具"或人工确认场景。
- **`EmitInternalEvents bool`**：当本 Agent 的工具是"另一个 Agent"（AgentTool）时，是否把内层 Agent 的事件实时转发给最外层 Runner，实现嵌套 Agent 的流式透传（但这些转发事件不计入父 Agent 的 runSession/checkpoint）。

### 4.3 GenModelInput —— 输入定制核心点

[`TypedGenModelInput[M]`](adk/chatmodel.go:162) 是"模型看到什么"的唯一入口。默认实现 [`defaultGenModelInput`](adk/chatmodel.go:167)：

1. 若 `Instruction` 非空，构造 system message；
2. 若存在 SessionValues，用 `prompt.FromMessages(schema.FString, ...)` 对 instruction 做 f-string 模板渲染；
3. 追加用户输入消息。

**技术亮点**：把"提示词工程"抽象为一个可替换函数，既提供开箱即用的默认行为，又允许高级用户完全接管（例如自定义 few-shot、RAG 上下文拼接、JSON 场景避免花括号被误解析）。

### 4.4 执行上下文 execCtx

[`typedChatModelAgentExecCtx[M]`](adk/chatmodel.go:45) 通过 `context.Value` 在一次 Run 内传递运行期状态：

- `generator`：事件异步生成器（`AsyncGenerator`），`send()` 方法把事件推给消费方；
- `cancelCtx`：取消上下文，`send` 前检查是否已被立即取消（避免向已取消的执行发事件）；
- `runtimeReturnDirectly`：运行期动态标记 return-directly 的工具；
- `failoverLastSuccessModel` / `retryVerdictSignal` / `suppressEventSend`：配合 failover/retry 控制事件去重（重试被拒绝时抑制事件重复发送）。

---

## 五、ReAct 循环与内部状态

### 5.1 ReAct 循环原理

ChatModelAgent 内部实现经典的 **ReAct（Reasoning + Acting）** 循环：

```mermaid
graph TB
    Start[输入消息] --> Gen[ChatModel 生成]
    Gen --> Check{是否有 ToolCall?}
    Check -->|无| Final[产出最终回复 → Exit]
    Check -->|有| Exec[ToolsNode 执行工具]
    Exec --> Direct{ReturnDirectly?}
    Direct -->|是| Final
    Direct -->|否| Append[工具结果 append 到 Messages]
    Append --> Iter{超过 MaxIterations?}
    Iter -->|是| Err[ErrExceedMaxIterations]
    Iter -->|否| Gen
```

### 5.2 内部状态 typedState

[`typedState[M]`](adk/react.go:35) 是循环期的可持久化状态：

```go
type typedState[M MessageType] struct {
    Messages          []M               // 累积的对话消息
    Extra             map[string]any    // 用户/中间件扩展数据
    ToolInfos         []*schema.ToolInfo // 传给模型的工具定义（可被中间件改写）
    DeferredToolInfos []*schema.ToolInfo // 服务端延迟检索的工具定义
    HasReturnDirectly bool
    RemainingIterations int             // 剩余可迭代次数
    RetryAttempt      int
    ToolMsgIDs        map[string]map[string]string // toolName→callID→消息ID
    // ...
}
```

**技术亮点 —— checkpoint 兼容工程**：见 [`react.go` init()](adk/react.go:77)。ADK 的 checkpoint 使用 gob 编码，而 gob 对同一类型名只允许一种本地类型。为了跨版本（v0.7 / v0.8.0-v0.8.3 / 当前）兼容旧 checkpoint，代码维护了多个"gob 类型名 epoch"，并对旧字节流做 **byte-patching**（改写类型名后用兼容结构解码再迁移）。这是生产级框架处理"状态持久化向后兼容"的典型手法。

### 5.3 回合循环 turn_loop

[`turn_loop.go`](adk/turn_loop.go) 与 [`turn_buffer.go`](adk/turn_buffer.go) 提供"回合（Turn）"级别的调度与缓冲，支持 Push+Preempt 等模式（如中间件在一轮工具调用后向下一轮注入内容），并配合 [`WithAfterToolCallsHook`](adk/chatmodel.go:130) 在"工具全部执行完、下一次模型调用前"同步插入逻辑。

---

## 六、Runner 与执行入口

[`TypedRunner[M]`](adk/runner.go:55) 是执行 Agent 的**唯一推荐入口**，通过 [`NewRunner`](adk/runner.go:89) 创建。

### 6.1 三种启动方式

- [`Run(ctx, messages, opts)`](adk/runner.go:102)：传入完整消息列表启动。
- [`Query(ctx, query, opts)`](adk/runner.go:108)：便捷方法，单条用户 query 启动。
- [`Resume(...)`](adk/runner.go:124) / [`ResumeWithParams(...)`](adk/runner.go:147)：从 checkpoint 恢复中断的执行。

### 6.2 执行流程

[`typedRunnerRunImpl`](adk/runner.go:156) 的关键动作：

1. 把 Agent 包装成 [`flowAgent`](adk/flow.go:104)（`toFlowAgent`）；
2. 注入 checkpoint store；
3. 用 [`ctxWithNewTypedRunCtx`](adk/runctx.go) 建立本次运行的 runCtx，并写入 SessionValues；
4. 调用 `fa.Run`，得到事件迭代器；
5. 若配置了 store 或 cancelCtx，则另起 goroutine（`typedRunnerHandleIterImpl`）在事件流经过时处理 checkpoint 保存与取消。

**技术设计**：Runner 把"业务 Agent"与"运行时能力（checkpoint / 取消 / 会话）"解耦——业务 Agent 只管产生事件，Runner 负责在事件流上叠加横切能力。

### 6.3 Resume 的两种语义

- `Resume`：**隐式全部恢复**，所有中断点都以 `isResumeFlow=false` 继续（适合"简单确认"场景）。
- `ResumeWithParams`：**精确定向恢复**，通过 `Targets map[address]data` 指定要恢复哪些中断点并携带数据；未命中的"叶子"中断点必须重新中断以保存状态，"复合"Agent 则作为管道让恢复信号流向子节点。

---

## 七、会话与运行上下文（runctx）

[`runSession`](adk/runctx.go:34) 是一次完整执行（含多智能体、多轮）的共享会话状态：

```go
type runSession struct {
    Values     map[string]any      // SessionValues：跨 Agent 共享的 KV
    Events     []*agentEventWrapper // 事件历史（用于多智能体 history）
    LaneEvents *laneEvents          // 分层事件（多智能体并行时的事件归并）
    TypedEvents any                 // 泛型消息类型的事件存储
}
```

- **SessionValues**：通过 `GetSessionValues` / `AddSessionValue` 读写，供 instruction 模板渲染、跨 Agent 传值。
- **agentEventWrapper**（[`runctx.go`](adk/runctx.go:55)）：包裹每个事件，带时间戳 `TS`（用于多智能体事件排序）、`concatenatedMessage`（流式事件被消费后的完整消息缓存）、`StreamErr`（流错误，配合重试时标记 `WillRetryError`）。
- **laneEvents**：树状结构，让多智能体（父子/并行）产生的事件能按 lane 归并并保持时序。

**技术亮点**：整个 `runSession` 及事件都实现了 gob 序列化，且在编码流式事件时会**先物化（Concat）流再编码**（[`GobEncode`](adk/runctx.go:87)），保证中断恢复时事件历史可完整重建。

---

## 八、flowAgent 流水线

[`flowAgent`](adk/flow.go:42) 是所有 Agent 执行的**统一包装层**：

```go
type flowAgent struct {
    Agent                    // 内嵌被包装的业务 Agent
    subAgents   []*flowAgent // 子 Agent
    parentAgent *flowAgent   // 父 Agent
    disallowTransferToParent bool
    historyRewriter          HistoryRewriter
    checkPointStore          compose.CheckPointStore
}
```

职责：

1. **统一执行管道**：Runner 中所有执行都经过 flowAgent（负责 Agent 命名、RunPath 维护、回调触发、取消传播）。
2. **多智能体编排**：维护 `subAgents`/`parentAgent` 树，支持 agent transfer。
3. **历史改写**：`historyRewriter`（[`HistoryRewriter`](adk/flow.go:40)）在 transfer 时改写传递给目标 Agent 的对话历史，默认实现见 [`buildDefaultHistoryRewriter`](adk/flow.go:117)。
4. **深拷贝**：`deepCopy` 保证每次运行独立，不污染共享的 Agent 定义。

> 注意：源码中大量标注 **agent transfer NOT RECOMMENDED**——官方经验表明"全上下文共享的智能体转交"效果不佳，更推荐 AgentTool / DeepAgent 组合模式。

---

## 九、中断与恢复（Interrupt/Resume）

中断恢复是 Eino Agent 支持 **Human-in-the-Loop** 的核心能力，实现见 [`interrupt.go`](adk/interrupt.go)，底层依赖 `internal/core` 的 `InterruptSignal` 与 `CheckPointStore`。

### 9.1 两类中断原语

- [`Interrupt(ctx, info)`](adk/interrupt.go:88)：**无状态中断**——只暂停并携带用户可见的 `info`，恢复时不需要还原内部状态。
- [`StatefulInterrupt(ctx, info, state)`](adk/interrupt.go:94)：**有状态中断**——额外保存 Agent 内部 `state`，恢复时精确还原到中断点。

### 9.2 中断信息结构

[`InterruptInfo`](adk/interrupt.go:49) 携带 `Data`（用户数据）与 `InterruptContexts []*InterruptCtx`（结构化的中断链，表示 Agent 层级中每一层的中断点）。中断动作最终封装为 `AgentAction.Interrupted`，并保留内部 `core.InterruptSignal` 用于框架路由与恢复。

### 9.3 工作机制

```mermaid
graph LR
    A[Agent 执行中] --> B[调用 Interrupt/StatefulInterrupt]
    B --> C[生成 InterruptSignal + 事件]
    C --> D[Runner 捕获 → 状态存入 CheckPointStore]
    D --> E[返回中断事件给用户]
    E --> F[人工提供输入]
    F --> G[Runner.ResumeWithParams<br/>按 address 定向恢复]
    G --> H[从 checkpoint 还原 → 继续执行]
```

**技术亮点**：中断可发生在**任意嵌套层级**（Agent、工具、甚至内层 compose 图节点），通过 **address（地址）机制**唯一标识中断点。`ResumeWithParams` 用地址精确定位并投喂数据，未定向的叶子节点会 re-interrupt 以保存状态，复合节点则作为信号管道透传——形成一套可组合的分层中断/恢复协议。

---

## 十、多智能体：AgentTool 与 Transfer

Eino 提供三种多智能体协作方式，**推荐程度依次为 AgentTool > DeepAgent > Transfer**。

### 10.1 AgentTool（推荐）

[`NewAgentTool`](adk/agent_tool.go:69) 把一个 Agent 包装成 `tool.BaseTool`，让另一个 Agent 通过"调用工具"的方式委派子任务：

- 输入 schema 默认为 `{request: string}`（[`defaultAgentToolParam`](adk/agent_tool.go:33)），也可用 [`WithAgentInputSchema`](adk/agent_tool.go:57) 自定义。
- [`WithFullChatHistoryAsInput`](adk/agent_tool.go:50)：把完整对话历史作为子 Agent 输入。
- **动作作用域隔离**：内层 Agent 的 `Exit`/`Transfer`/`BreakLoop` 不会传播到父 Agent；只有 `Interrupted` 通过 `CompositeInterrupt` 跨边界传播，保证中断/恢复可用。

**为什么推荐**：父子边界清晰、上下文可控、子 Agent 无法意外终止父流程，工程上更可预测。

### 10.2 Transfer / WorkflowAgent

[`deterministic_transfer.go`](adk/deterministic_transfer.go) 提供 WorkflowAgent（确定性转交，按固定顺序/条件在子 Agent 间流转）。而基于 `TransferToAgentAction` 的动态转交由 flowAgent 的 subAgents 树支撑，但被官方标注为 NOT RECOMMENDED。

---

## 十一、Handler / Middleware 扩展体系

ChatModelAgent 提供两代扩展机制：`Middlewares`（旧，结构体式，已废弃）与 `Handlers`（新，接口式）。

### 11.1 Handler 接口

[`ChatModelAgentMiddleware`](adk/handler.go:257)（泛型 `TypedChatModelAgentMiddleware[M]`）提供细粒度切点，例如：

- `BeforeModelRewriteState` / `AfterModelRewriteState`：模型调用前后改写 `state`（改工具列表的推荐位置）；
- [`WrapModel`](adk/handler.go:254)：包装模型调用（重试、故障转移、事件发送、响应流处理）；
- `WrapToolCall` / `WrapEnhancedStreamableToolCall`：包装工具执行。

### 11.2 精心设计的执行顺序

配置文档（[`chatmodel.go`](adk/chatmodel.go:323)）明确定义了模型调用与工具调用生命周期的**包装链顺序**（从外到内）。例如模型调用链：

```
BeforeChatModel → BeforeModelRewriteState → failoverWrapper → retryWrapper
→ eventSenderWrapper → 用户 WrapModel → callbackInjection → 真正的 Model.Generate
```

**技术亮点**：
- **包装链（onion model）**：先注册的 Handler 是最外层，`[A,B,C]` → `A(B(C(model)))`。
- **事件发送位置可控**：通过把 `NewEventSenderModelWrapper()` 放在链的不同位置，控制"发出的事件反映的是原始输出还是被中间件修改后的输出"，并自动去重（检测到用户自定义 sender 时跳过默认 sender）。
- **工具列表修改的三种时机**及其副作用（是否持久化、是否影响 prompt cache）都有清晰约定，引导用户用正确的方式（`BeforeModelRewriteState` 改 `state.ToolInfos`）而非 `WithTools`。

---

## 十二、ChatModel 增强：Retry 与 Failover

这两项作为内部模型包装器，通过 `ModelRetryConfig` / `ModelFailoverConfig` 启用。

- **Retry**（[`retry_chatmodel.go`](adk/retry_chatmodel.go)）：按策略对失败的模型调用重试；重试时通过 `suppressEventSend` + `retryVerdictSignal` 避免重复对外发送已产生的事件。
- **Failover**（[`failover_chatmodel.go`](adk/failover_chatmodel.go)）：优先使用上次成功的模型（`failoverLastSuccessModel`），失败时调用 `GetFailoverModel` 选择备用模型；回调注入在此模式下改为 per-model 处理（`failoverProxyModel` 内部）。

**技术亮点**：Retry/Failover 作为**可插拔的模型包装层**嵌入统一的 WrapModel 链，对上层 ReAct 循环透明，且与事件系统深度协作以保证"重试/切换不产生重复或错乱的事件"。

---

## 十三、预置 Agent（prebuilt）与中间件（middlewares）

### 13.1 prebuilt —— 开箱即用的高级 Agent

| Agent | 位置 | 说明 |
|-------|------|------|
| **DeepAgent** | [`prebuilt/deep/deep.go`](adk/prebuilt/deep/deep.go) | 面向复杂任务：拆解步骤、委派子 Agent、跟踪进度（TODO 列表）、内置文件系统与丰富系统提示词 |
| **Supervisor** | [`prebuilt/supervisor/supervisor.go`](adk/prebuilt/supervisor/supervisor.go) | 主管模式：一个 supervisor 协调多个 worker agent |
| **PlanExecute** | [`prebuilt/planexecute/plan_execute.go`](adk/prebuilt/planexecute/plan_execute.go) | 计划-执行模式：先制定计划再逐步执行 |

[`deep.TypedConfig[M]`](adk/prebuilt/deep/deep.go:44) 展示了预置 Agent 的组合思路：以 ChatModel 为核心，用 `SubAgents`（类型受 `M` 约束，标准/Agentic 不可混用）+ 内置工具 + 中间件叠加出复杂能力。

### 13.2 middlewares —— 可复用的中间件

| 中间件 | 位置 | 能力 |
|--------|------|------|
| `skill` | [`middlewares/skill`](adk/middlewares/skill) | 技能（Skill）系统，动态加载技能指令 |
| `plantask` | [`middlewares/plantask`](adk/middlewares/plantask) | 任务规划工具（create/get/list/update） |
| `summarization` | [`middlewares/summarization`](adk/middlewares/summarization) | 对话摘要，压缩历史 |
| `reduction` | [`middlewares/reduction`](adk/middlewares/reduction) | 上下文缩减（清理/裁剪大工具结果） |
| `filesystem` | [`middlewares/filesystem`](adk/middlewares/filesystem) | 文件系统工具与大结果落盘 |
| `agentsmd` | [`middlewares/agentsmd`](adk/middlewares/agentsmd) | 加载 AGENTS.md 指令文件 |
| `dynamictool/toolsearch` | [`middlewares/dynamictool/toolsearch`](adk/middlewares/dynamictool/toolsearch) | 动态工具检索（工具过多时按需检索） |
| `patchtoolcalls` | [`middlewares/patchtoolcalls`](adk/middlewares/patchtoolcalls) | 修补/规整工具调用 |

**技术亮点**：中间件统一实现 `adk.ChatModelAgentMiddleware` / `adk.AgentMiddleware` 接口（如各自的 `New(ctx, config)`），可自由组合叠加到任意 ChatModelAgent 上，形成"能力即插件"的生态。

---

## 十四、整体协作关系与数据流

### 14.1 模块协作关系

```mermaid
graph TB
    User[应用/用户] --> Runner[Runner 入口]
    Runner --> RunCtx[建立 runSession/SessionValues]
    Runner --> Flow[flowAgent 流水线]
    Flow --> CMA[ChatModelAgent]
    CMA --> GenInput[GenModelInput]
    CMA --> WrapChain[Handler/Wrapper 包装链]
    WrapChain --> Retry[Retry/Failover]
    Retry --> Model[ChatModel]
    CMA --> ReAct[ReAct 循环 + State]
    ReAct --> Tools[ToolsNode]
    Tools --> AgentTool[AgentTool → 子 Agent]
    CMA --> Interrupt[Interrupt/Resume]
    Interrupt --> Store[CheckPointStore]
    CMA --> Event[TypedAgentEvent 事件流]
    Event --> Runner
    Runner --> User
    MW[middlewares] -.叠加.-> CMA
    Prebuilt[prebuilt Agents] -.基于.-> CMA
```

### 14.2 一次带工具调用的完整数据流

1. 用户经 `Runner.Query/Run` 提交输入；
2. Runner 建立 `runSession`（含 SessionValues），把 Agent 包装为 `flowAgent`；
3. `ChatModelAgent` 用 `GenModelInput` 构造模型输入（渲染 instruction 模板）；
4. 进入 ReAct 循环：`state.Messages` 经包装链（含 retry/failover）送入 `ChatModel`；
5. 模型返回若含 ToolCall → `ToolsNode` 执行（可能是普通工具或 AgentTool 委派子 Agent）；
6. 工具结果 append 回 `state.Messages`，触发 `AfterToolCallsHook`，进入下一轮；若命中 `ReturnDirectly` 则立即返回；
7. 任意节点可 `Interrupt` → 状态写入 `CheckPointStore` → 返回中断事件；人工介入后 `ResumeWithParams` 定向恢复；
8. 全过程以 `TypedAgentEvent` 事件流经 Runner 流式返回用户；`runSession` 记录事件历史用于多智能体与恢复。

---

## 十六、工具调用模块（Tool Calling）

Agent 的"行动（Acting）"能力完全依赖工具调用。Eino 把工具调用拆成 **工具抽象 → 工具执行节点 → Agent 集成** 三层，跨越 `components/`、`compose/`、`adk/` 三个模块协同实现。

### 16.1 工具抽象层（components/tool）

工具接口定义见 [`components/tool/interface.go`](components/tool/interface.go)，采用分级设计：

| 接口 | 能力 |
|------|------|
| `BaseTool` | 只提供 `Info()`（工具名/描述/参数 JSON schema），供模型决定是否调用 |
| `InvokableTool` | 可执行（阻塞式），入参为 JSON 字符串，返回字符串 |
| `StreamableTool` | 流式执行，返回 `StreamReader[string]` |
| `EnhancedInvokableTool` | 增强版，入参 `ToolArgument`、返回多模态 `ToolResult`（文本/图片/音视频/文件） |
| `EnhancedStreamableTool` | 增强流式版，流式返回 `ToolResult` |

配套工具 [`components/tool/utils`](components/tool/utils)（`InferTool`/`NewTool`）能把普通 Go 函数自动包装成工具：根据函数签名生成 JSON schema、自动完成参数反序列化与结果序列化。

### 16.2 工具执行节点 ToolsNode（compose/tool_node.go）

真正"执行工具调用"的核心是 [`compose.ToolsNode`](compose/tool_node.go:79)：

```go
type ToolsNode struct {
    tools                []tool.BaseTool
    unknownToolHandler   func(ctx, name, input) (string, error)
    executeSequentially  bool
    toolArgumentsHandler func(ctx, name, input) (string, error)
    toolCallMiddlewares  []InvokableToolMiddleware
    // ... 各类增强/流式中间件、别名配置
}
```

- **输入/输出**：输入是包含 `ToolCalls` 的 AssistantMessage，输出是与 ToolCalls **顺序一一对应**的 ToolMessage 数组。
- **配置** [`ToolsNodeConfig`](compose/tool_node.go:184) 的关键能力：
  - `ExecuteSequentially`：串行 or **并行**执行多个工具调用（默认并行，性能好）。
  - `UnknownToolsHandler`：当 **LLM 幻觉调用不存在的工具**时优雅兜底（否则报错），是生产环境健壮性的关键设计。
  - `ToolArgumentsHandler`：执行前对参数字符串做预处理。
  - `ToolAliases`（[`ToolAliasConfig`](compose/tool_node.go:172)）：**工具名别名 + 参数键别名**重映射——不同模型对同一工具的命名/参数习惯不同，别名机制提升兼容性。执行顺序：参数别名重映射 → ToolArgumentsHandler → 工具执行。
  - `ToolCallMiddlewares`（[`ToolMiddleware`](compose/tool_node.go:153)）：以 endpoint 包装方式拦截/增强工具执行，分 Invokable/Streamable/Enhanced 四种。
- **接口优先级**：当工具同时实现标准与 Enhanced 接口时，ToolsNode 优先走 Enhanced（支持多模态结果）。
- **Agentic 版本**：[`compose.AgenticToolsNode`](compose/agentic_tools_node.go:41) 面向 `*schema.AgenticMessage`，与 ToolsNode 对应。

### 16.3 Agent 层集成（adk）

ChatModelAgent 通过 [`ToolsConfig`](adk/chatmodel.go:136)（内嵌 `compose.ToolsNodeConfig`）把 ToolsNode 编入 ReAct 循环，并扩展了 Agent 语义：

- **`ReturnDirectly`**：某工具被调用后 Agent 立即返回，不再进入下一轮模型生成。
- **`EmitInternalEvents`**：AgentTool（Agent 包装成工具）的内层事件是否实时透传。
- **工具事件发送**：内部 `eventSenderToolWrapper` 把工具执行结果封装为 `TypedAgentEvent`（`Role=schema.Tool`、带 `ToolName`），可流式发给用户；位置可通过 [`NewEventSenderToolWrapper`](adk/chatmodel.go:364) 精确控制。
- **工具级中间件**：`ToolsConfig.ToolCallMiddlewares` 与 `ChatModelAgentMiddleware.WrapToolCall` 形成工具调用的洋葱包装链（见第十一节）。

### 16.4 工具调用完整链路

```mermaid
graph TB
    Model[ChatModel 输出 ToolCalls] --> Node[ToolsNode]
    Node --> Alias[工具名/参数别名重映射]
    Alias --> ArgH[ToolArgumentsHandler 预处理]
    ArgH --> MW[ToolCallMiddlewares 包装链]
    MW --> Dispatch{工具是否存在?}
    Dispatch -->|存在| Exec[并行/串行执行 InvokableRun/StreamableRun]
    Dispatch -->|不存在| Unknown[UnknownToolsHandler 兜底]
    Exec --> Result[ToolMessage 顺序对齐]
    Unknown --> Result
    Result --> Event[封装 TypedAgentEvent 发给用户]
    Result --> Loop[append 回 state.Messages → 下一轮]
```

**技术亮点**：工具调用不是简单的"函数分发"，而是内建了 **并行执行、幻觉兜底、名称/参数别名兼容、多模态结果、可插拔中间件、流式事件透传** 等生产级能力，且在 compose 层（可独立复用）与 adk 层（Agent 语义）职责清晰分离。

---

## 十七、记忆模块（Memory）在 Eino 中的实现

**Eino 没有一个名叫 `memory` 的独立组件包**，而是把"记忆"这一能力按不同生命周期、不同用途，拆分到多个机制中协同实现。理解这一点很关键：Eino 的记忆是**分层组合**出来的。

### 17.1 短期记忆 —— 对话消息历史（Working Memory）

最基础的记忆就是 ReAct 循环中不断累积的对话消息，存于内部状态 [`typedState.Messages`](adk/react.go:36)。每轮模型输出、每个工具结果都会 append 进去，作为下一轮模型的上下文。这是 Agent 的"工作记忆"。

- 由 [`GenModelInput`](adk/chatmodel.go:162) 决定"模型实际看到多少历史"。
- 多智能体场景下，历史由 [`runSession.Events`](adk/runctx.go:38) 与 `laneEvents` 维护，并可通过 [`HistoryRewriter`](adk/flow.go:40) 在 Agent 间转交时改写。

### 17.2 会话记忆 —— SessionValues（跨 Agent 的 KV 记忆）

[`runSession.Values`](adk/runctx.go:35) 是一次运行内、跨多个 Agent/多轮共享的键值存储：

- 通过 `AddSessionValue` / `GetSessionValues` 读写；
- 可被 instruction 的 f-string 模板引用（如 `{User}`、`{Time}`）；
- `OutputKey` 配置可把 Agent 输出自动写入 SessionValues 供后续 Agent 读取。

这类似"黑板（blackboard）"式的共享记忆。

### 17.3 持久化记忆 —— CheckPointStore（可跨进程恢复的长期记忆）

[`CheckPointStore`](adk/runner.go:61)（= [`core.CheckPointStore`](internal/core/interrupt.go:27)）是把 Agent 完整状态（消息历史、runSession、事件、内部 State）**gob 序列化后持久化**的接口：

```go
type CheckPointStore interface {
    Get(ctx, checkPointID) ([]byte, bool, error)
    Set(ctx, checkPointID, checkPoint []byte) error
}
```

- 用途：中断/恢复（Human-in-the-Loop）、断点续跑、跨请求/跨进程延续会话。
- 可选 [`CheckPointDeleter`](internal/core/interrupt.go:39) 支持显式清理。
- 由用户提供具体实现（内存、Redis、DB 等）；`eino-ext` 提供现成实现。

这是 Eino 记忆能力中**唯一能真正跨会话/跨进程持久化**的机制，扮演"长期记忆"角色。

### 17.4 记忆管理中间件 —— 控制记忆规模与质量

随着对话变长，上下文会超出模型窗口。Eino 用中间件在 ReAct 循环中动态管理记忆：

| 中间件 | 位置 | 记忆管理能力 |
|--------|------|--------------|
| `summarization` | [`middlewares/summarization`](adk/middlewares/summarization) | 把过长的历史**摘要压缩**成简短记忆，保留要点 |
| `reduction` | [`middlewares/reduction`](adk/middlewares/reduction) | **裁剪/清理**历史（如清除或落盘大工具结果），控制上下文体积 |
| `patchtoolcalls` | [`middlewares/patchtoolcalls`](adk/middlewares/patchtoolcalls) | 修补历史中悬空的 tool call，保证消息序列合法 |

### 17.5 外部记忆 —— 文件系统与检索（RAG 作为长期知识）

- **文件系统后端**：[`adk/filesystem`](adk/filesystem)（如 `InMemoryBackend`）+ [`middlewares/filesystem`](adk/middlewares/filesystem)，让 Agent 把内容写入/读取文件，作为可扩展的外部记忆（DeepAgent 默认集成）。
- **检索记忆（RAG）**：通过 `components/retriever` + `components/indexer` + `flow/retriever`，把外部知识库作为 Agent 的"长期语义记忆"按需检索——这是记忆的另一种形态（知识记忆）。

### 17.6 记忆机制全景

```mermaid
graph TB
    subgraph 短期[短期/工作记忆]
        MSG[state.Messages 对话历史]
        SESS[SessionValues 会话 KV]
    end
    subgraph 管理[记忆规模管理]
        SUM[summarization 摘要]
        RED[reduction 裁剪]
    end
    subgraph 长期[长期/持久记忆]
        CP[CheckPointStore 状态持久化]
        FS[filesystem 文件记忆]
        RAG[retriever/indexer 知识检索]
    end
    MSG --> SUM
    MSG --> RED
    MSG --> CP
    SESS --> CP
    FS --> MSG
    RAG --> MSG
```

**设计取向说明**：Eino 不提供"开箱即用的 Memory 组件"，是因为记忆策略高度业务相关（保留多少轮、如何摘要、存哪里）。框架选择提供**正交的基础机制**（历史 / SessionValues / CheckPointStore / 摘要与裁剪中间件 / 文件与检索），由使用方组合出符合自己场景的记忆方案。

---

## 十八、Agent 核心模块完整性对照

一个完整的 Agent 通常需要以下能力模块。下表逐项对照它们在 Eino 中的实现位置，回答"记忆/工具调用等模块是否都有"：

| Agent 核心能力 | 是否具备 | Eino 中的实现位置 |
|----------------|:--------:|-------------------|
| **规划/推理（Reasoning）** | ✅ | ReAct 循环 [`react.go`](adk/react.go)；PlanExecute/DeepAgent [`prebuilt/`](adk/prebuilt) |
| **工具调用（Tool Calling）** | ✅ | 抽象 [`components/tool`](components/tool)、执行 [`compose.ToolsNode`](compose/tool_node.go:79)、集成 [`ToolsConfig`](adk/chatmodel.go:136) |
| **记忆（Memory）** | ✅（组合式） | 历史 `state.Messages`、`SessionValues`、`CheckPointStore`、summarization/reduction、filesystem、RAG |
| **模型交互（Model）** | ✅ | [`components/model`](components/model)，含 Retry/Failover 增强 |
| **多智能体协作** | ✅ | AgentTool [`agent_tool.go`](adk/agent_tool.go)、Supervisor/Deep [`prebuilt/`](adk/prebuilt)、Transfer [`flow.go`](adk/flow.go) |
| **中断/人工介入（HITL）** | ✅ | [`interrupt.go`](adk/interrupt.go) + CheckPointStore |
| **可观测性（Callbacks）** | ✅ | [`callbacks/`](callbacks) + 事件流 |
| **取消/超时控制** | ✅ | [`cancel.go`](adk/cancel.go) |
| **扩展机制（插件）** | ✅ | Handler/Middleware [`handler.go`](adk/handler.go) + [`middlewares/`](adk/middlewares) |
| **技能/动态工具** | ✅ | skill、dynamictool/toolsearch [`middlewares/`](adk/middlewares) |

**结论**：Eino 覆盖了 Agent 所需的全部核心能力。其中"工具调用"有明确的独立模块（`ToolsNode`），"记忆"则采用**分层组合**而非单一 Memory 包的设计——这是框架有意的架构取舍，而非能力缺失。

---

## 十九、技术亮点总结

| 亮点 | 说明 |
|------|------|
| **泛型密封消息类型** | 用 Go 泛型 + 密封约束统一 `*schema.Message` 与 `*schema.AgenticMessage`，一套代码两种协议，编译期安全 |
| **事件驱动 + 异步迭代器** | `Run` 返回 `AsyncIterator[Event]`，天然支持流式、可观测、可中断 |
| **可组合的中断/恢复协议** | 基于 address 的分层中断，支持任意嵌套层级的 Human-in-the-Loop，checkpoint 可跨进程恢复 |
| **洋葱式包装链** | Handler/Wrapper/Retry/Failover/事件发送以确定顺序层层包装，位置语义清晰、事件自动去重 |
| **生产级 checkpoint 兼容** | gob 类型名 epoch + byte-patching，跨版本还原旧 checkpoint |
| **组合式多智能体** | AgentTool 边界隔离动作，比全上下文 transfer 更可控（官方推荐） |
| **能力即插件** | prebuilt Agent + middlewares 生态，按需叠加复杂能力 |

> 建议对照阅读顺序：[`interface.go`](adk/interface.go) → [`chatmodel.go`](adk/chatmodel.go) → [`react.go`](adk/react.go) → [`runner.go`](adk/runner.go) → [`flow.go`](adk/flow.go) → [`interrupt.go`](adk/interrupt.go) → [`agent_tool.go`](adk/agent_tool.go) → [`handler.go`](adk/handler.go) → `prebuilt/` 与 `middlewares/`。