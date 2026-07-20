# Eino 框架完整讲解文档

> 本文档系统讲解 CloudWeGo **Eino** 项目的定位、整体架构、分层设计、各模块职责及模块间关系，帮助你快速建立对该框架的整体认知。

---

## 一、项目是什么与定位

**Eino**（读作 `['aino]`，谐音"爱诺"）是字节跳动 CloudWeGo 开源的、用 **Go 语言** 编写的 **大语言模型（LLM）应用开发框架**。

- **一句话定位**：Go 生态里对标 LangChain / LangGraph + Google ADK 的一站式 LLM/Agent 应用开发框架。
- **设计哲学**：借鉴 LangChain、Google ADK 等开源框架的思想，但严格遵循 **Go 语言的工程惯例**（强类型、泛型、显式错误处理、接口驱动）。
- **目标用户**：使用 Go 构建 AI 应用（聊天机器人、RAG 检索增强、Agent、工作流编排）的后端工程师。

### 它能解决什么问题

| 能力 | 说明 |
|------|------|
| **组件抽象（Components）** | 提供 `ChatModel`、`Tool`、`Retriever`、`Embedding`、`ChatTemplate` 等可复用积木，官方在 `eino-ext` 中实现了 OpenAI、Claude、Gemini、Ollama、Elasticsearch 等适配。 |
| **编排（Composition）** | 通过 `Graph`、`Chain`、`Workflow` 把组件连成有向图或流水线，可独立运行，也可作为工具暴露给 Agent。 |
| **智能体开发套件（ADK）** | 构建具备工具调用、多智能体协作、上下文管理、中断/恢复（Human-in-the-Loop）能力的 AI Agent，并内置多种现成 Agent 范式。 |
| **流式处理（Stream）** | 框架自动处理编排过程中的流拼接、装箱、合并、复制。 |
| **切面回调（Callbacks）** | 在固定切点（OnStart/OnEnd/OnError 等）注入日志、追踪、指标。 |
| **中断恢复（Interrupt/Resume）** | 任意 Agent 或 Tool 可暂停等待人工输入，并基于 checkpoint 恢复执行。 |

### 框架的整体生态（多仓库）

Eino 是一个"框架 + 生态"的组合，本仓库只是核心：

- **eino（本仓库）**：类型定义、流机制、组件抽象、编排引擎、Agent 实现、切面机制。
- **eino-ext**：各组件的具体实现（OpenAI/Claude 等）、回调 handler、评估器、Prompt 优化器。
- **eino-devops**：可视化开发与调试工具。
- **eino-examples**：示例应用与最佳实践。

---

## 二、整体架构分层

Eino 的架构可以从下到上划分为 **五个层次**，越往上抽象程度越高、越贴近业务：

```mermaid
graph TB
    subgraph L5[应用层 Application]
        APP[Agent 应用 / RAG 应用 / 工作流应用]
    end
    subgraph L4[智能体层 ADK & Flow]
        ADK[adk: ChatModelAgent/DeepAgent/Runner]
        FLOW[flow: react / host multiagent / retriever / indexer]
    end
    subgraph L3[编排层 Compose]
        GRAPH[Graph 有向图]
        CHAIN[Chain 链]
        WORKFLOW[Workflow 工作流]
        TOOLSNODE[ToolsNode 工具节点]
    end
    subgraph L2[组件抽象层 Components]
        MODEL[ChatModel]
        TOOL[Tool]
        RETRIEVER[Retriever]
        EMBEDDING[Embedding]
        INDEXER[Indexer]
        PROMPT[ChatTemplate]
        DOC[Document Loader/Transformer]
    end
    subgraph L1[基础设施层 Schema & Internal]
        SCHEMA[schema: Message/Stream/Document/ToolInfo]
        CALLBACK[callbacks: 切面机制]
        INTERNAL[internal: core/serialization/generic/safe]
    end

    APP --> ADK
    APP --> FLOW
    ADK --> GRAPH
    FLOW --> GRAPH
    ADK --> TOOLSNODE
    GRAPH --> MODEL
    CHAIN --> MODEL
    WORKFLOW --> MODEL
    GRAPH --> TOOL
    GRAPH --> RETRIEVER
    MODEL --> SCHEMA
    TOOL --> SCHEMA
    RETRIEVER --> SCHEMA
    GRAPH --> CALLBACK
    GRAPH --> INTERNAL
    ADK --> INTERNAL
```

### 各层职责概览

1. **基础设施层（Schema / Callbacks / Internal）**：定义最底层的数据类型（消息、流、文档、工具信息）、流处理机制、切面回调机制、序列化与并发安全工具。是所有上层的公共基础。
2. **组件抽象层（Components）**：定义 LLM 应用中的原子能力接口（模型、工具、检索、向量化等），只定义接口不含具体实现。
3. **编排层（Compose）**：把组件按数据流连接成 Graph/Chain/Workflow，负责类型校验、流自动处理、并发调度、中断恢复、checkpoint。
4. **智能体层（ADK / Flow）**：在编排能力之上封装出"会自主决策"的 Agent 抽象与现成的多智能体、ReAct、RAG 编排范式。
5. **应用层**：使用方基于上述能力构建的具体应用。

---

## 三、架构核心机制讲解

### 3.1 强类型 + 泛型驱动

Eino 大量使用 Go 1.18+ 泛型，核心编排产物 `Runnable[I, O]` 与 `Graph[I, O]` 都带有输入输出类型参数，在编译期做类型校验（前一个节点的输出类型必须匹配后一个节点的输入类型）。

### 3.2 四种运行范式（Runnable）

编排后的产物 `Runnable[I, O]` 统一暴露四种调用方式，框架自动在它们之间转换：

- `Invoke(ctx, input) (output, error)`：非流入、非流出。
- `Stream(ctx, input) (StreamReader, error)`：非流入、流出。
- `Collect(ctx, inputReader) (output, error)`：流入、非流出。
- `Transform(ctx, inputReader) (StreamReader, error)`：流入、流出。

组件只需实现对它有意义的范式，框架通过流拼接/装箱自动补齐其余范式。

### 3.3 流式处理机制（Stream）

`schema.StreamReader[T]` 是核心流抽象。框架自动处理：**Concat（把流片段拼接成完整值）**、**Boxing（把完整值装成单元素流）**、**Merge（多路流合并）**、**Copy（流只能读一次，多消费者需复制）**。相关注册逻辑见 [`schema.init()`](schema/message.go:40)。

### 3.4 切面回调机制（Callbacks）

在组件、图、Agent 执行的固定切点注入横切逻辑：`OnStart`、`OnEnd`、`OnError`、`OnStartWithStreamInput`、`OnEndWithStreamOutput`。组件可实现 [`components.Checker`](components/types.go:51) 的 `IsCallbacksEnabled()` 来自行控制回调时机（例如流式场景需要在流中途触发）。

### 3.5 中断与恢复（Interrupt / Resume）

由 `internal/core` 提供底层支撑，核心类型见 [`core.InterruptSignal`](internal/core/interrupt.go:43) 与 [`core.CheckPointStore`](internal/core/interrupt.go:27)。任意节点可抛出中断信号并把状态持久化到 checkpoint store，之后从断点恢复，实现 Human-in-the-Loop。

---

## 四、模块分层与目录结构

仓库顶层目录与职责对应关系：

```mermaid
graph LR
    schema[schema<br/>数据基座] --> components[components<br/>组件抽象]
    components --> compose[compose<br/>编排引擎]
    compose --> adk[adk<br/>智能体套件]
    compose --> flow[flow<br/>现成范式]
    callbacks[callbacks<br/>切面] --> compose
    internal[internal<br/>内部实现] --> compose
    internal --> adk
    utils[utils<br/>回调工具] --> callbacks
```

| 目录 | 层次 | 职责 |
|------|------|------|
| `schema/` | 基础设施 | 消息、流、文档、工具信息、序列化等最底层类型 |
| `callbacks/` | 基础设施 | 切面回调接口与 handler 构建器 |
| `internal/` | 基础设施 | 核心引擎实现（core）、序列化、泛型工具、并发安全、mock |
| `components/` | 组件抽象 | 各类组件接口定义（不含实现） |
| `compose/` | 编排 | Graph/Chain/Workflow/ToolsNode、编译、运行、中断 |
| `adk/` | 智能体 | Agent 接口、ChatModelAgent、Runner、多智能体协调 |
| `flow/` | 智能体/编排范式 | react、host multiagent、RAG（parent/multiquery/router）等现成实现 |
| `utils/` | 工具 | 回调相关的辅助工具 |

---

## 五、各模块详细讲解

### 5.1 schema —— 数据基座

定义整个框架流动的数据类型，是所有模块的公共依赖，本身不依赖其他业务模块。

- **Message**：对话消息，含角色（system/user/assistant/tool）、多模态内容（文本/图片/音频/视频）、工具调用信息。工具消息通过 `ToolCallID` 与之前的 assistant 工具调用消息关联。
- **AgenticMessage**：面向 Agent 场景的消息类型，工具结果以 `ContentBlocks` 内嵌在消息中。
- **StreamReader / StreamWriter**：核心流抽象，见 [`schema/stream.go`](schema/stream.go)。提供 `ErrNoValue`（跳过某个流元素）、`MergeNamedStreamReaders`（命名流合并）等能力。
- **Document**：检索/RAG 场景的文档类型，含内容与 `MetaData`（相关性得分、后端元数据）。
- **ToolInfo / ToolArgument / ToolResult**：工具的元信息与调用参数、结果（支持多模态结果）。
- **serialization**：checkpoint 场景下的序列化支持。

### 5.2 components —— 组件抽象层

只定义接口，具体实现放在 `eino-ext` 仓库。核心接口：

- **ChatModel 系列**（[`components/model/interface.go`](components/model/interface.go)）
  - `BaseModel[M]`：泛型基础模型，暴露 `Generate`（阻塞返回完整响应）与 `Stream`（返回流）。
  - `BaseChatModel = BaseModel[*schema.Message]`：向后兼容别名。
  - `ChatModel`（已废弃）：带 `BindTools`，会原地修改实例导致并发问题。
  - `ToolCallingChatModel`：推荐用法，`WithTools` 返回新实例，并发安全。
  - `AgenticModel = BaseModel[*schema.AgenticMessage]`：Agent 专用。
- **Tool 系列**（[`components/tool/interface.go`](components/tool/interface.go)）
  - `BaseTool`：`Info()` 返回工具元信息，供模型决定是否调用。
  - `InvokableTool` / `StreamableTool`：可执行工具（阻塞式/流式），参数为 JSON 字符串。
  - `EnhancedInvokableTool` / `EnhancedStreamableTool`：增强版，参数为 `ToolArgument`，结果为多模态 `ToolResult`，优先级更高。
- **Retriever**（[`components/retriever/interface.go`](components/retriever/interface.go)）：`Retrieve(query)` 按相关性返回文档，支持 `TopK`、`ScoreThreshold`、`Embedding` 等选项。
- **Embedding**：文本向量化。
- **Indexer**：文档写入向量库（索引）。
- **Prompt / ChatTemplate**：提示词模板（支持 pyfmt、Jinja/gonja、Go template 多种格式）。
- **Document Loader / Transformer / Parser**：文档加载、切分、解析。

所有组件通过 [`components.Typer`](components/types.go:29) 提供类型名（用于 DevOps 展示），通过 [`components.Component`](components/types.go:63) 常量标识类别。

### 5.3 compose —— 编排引擎（核心中枢）

把组件连成可执行的图，是整个框架技术含量最高的部分。

- **Graph[I, O]**（[`compose/generic_graph.go`](compose/generic_graph.go:72)）：最通用的有向图编排。通过 `AddChatModelNode` / `AddToolsNode` / `AddRetrieverNode` / `AddLambdaNode` 加节点，`AddEdge` 加边，`AddBranch` 加条件分支，最后 `Compile` 成 `Runnable`。
- **Chain[I, O]**（[`compose/chain.go`](compose/chain.go:34)）：Graph 的线性简化封装，顺序串联节点。
- **Workflow[I, O]**（[`compose/workflow.go`](compose/workflow.go:58)）：支持字段级映射（field mapping）的工作流编排。
- **ToolsNode**：批量执行工具调用的专用节点。
- **节点触发模式** `NodeTriggerMode`（[`compose/types.go`](compose/types.go:39)）：
  - `AnyPredecessor`：任一前驱完成即触发（Pregel 风格）。
  - `AllPredecessor`：所有前驱完成才触发（DAG 风格）。
- **两种运行引擎**：`pregel.go`（超步/BSP 模型，支持环路）与 `dag.go`（有向无环图调度）。
- **State（状态）**：`WithGenLocalState` 提供图运行期共享状态，配合 `WithPreHandler`/`WithPostHandler` 读写。
- **中断/恢复与 checkpoint**：`interrupt.go`、`checkpoint.go`、`resume.go`。
- **字段映射**：`field_mapping.go`，实现结构体字段级别的数据流连接。

### 5.4 adk —— Agent Development Kit（智能体套件）

在 compose 之上构建"会自主决策"的 Agent。

- **核心接口** [`adk.TypedAgent[M]`](adk/interface.go:453)：`Name()`、`Description()`、`Run()`（返回事件异步迭代器 `AsyncIterator`）。`Agent = TypedAgent[*schema.Message]`。
- **TypedResumableAgent**：在 Agent 基础上增加 `Resume()`，支持中断恢复。
- **ChatModelAgent**（[`adk/chatmodel.go`](adk/chatmodel.go)）：最常用的 Agent，内部实现 ReAct 循环（自主决定何时调用工具、何时回复）。
- **Runner**（[`adk/runner.go`](adk/runner.go:50)）：`TypedRunner[M]` 是执行 Agent 的主入口，管理生命周期（启动、恢复、checkpoint）。所有执行都经过 flowAgent 流水线（处理多智能体编排、回调、命名、运行路径、取消）。
- **事件模型**：`TypedAgentEvent[M]` 承载 Agent 执行过程中产生的事件（消息输出、Action、错误、运行路径 RunPath）。
- **AgentAction**（[`adk/interface.go`](adk/interface.go:357)）：Agent 可发出的动作，如 `Exit`（退出）、`TransferToAgent`（转交）、`BreakLoop`（跳出循环）、`Interrupted`（中断）。
- **AgentTool**（`adk/agent_tool.go`）：把一个 Agent 包装成工具供另一个 Agent 调用，实现分层多智能体（推荐范式）。
- **DeepAgent**（`adk/prebuilt`）：面向复杂任务，拆解步骤、委派子 Agent、跟踪进度。
- **中断/恢复**：`adk/interrupt.go`，配合 `CheckPointStore` 实现 Human-in-the-Loop。

> 设计取向：文档中多处标注"agent transfer（全上下文共享的智能体转交）经验上并不更有效"，官方更**推荐 ChatModelAgent + AgentTool 或 DeepAgent** 的组合式多智能体方案。

### 5.5 flow —— 现成编排范式

基于 compose/组件封装的开箱即用高层模式：

- **flow/agent/react**（[`flow/agent/react/react.go`](flow/agent/react/react.go)）：经典 ReAct（Reasoning + Acting）Agent 实现。
- **flow/agent/multiagent/host**：Host 多智能体模式——一个 host 根据用户意图把请求分发给多个专家 agent。
- **flow/retriever**：RAG 检索增强的多种策略：
  - `parent`：父文档检索（先检索子块，再返回父文档）。
  - `multiquery`：多查询改写后并行检索再合并。
  - `router`：路由到不同检索源。
- **flow/indexer/parent**：父文档索引，与 parent retriever 配套。

### 5.6 callbacks / utils —— 切面机制

- **callbacks**（[`callbacks/interface.go`](callbacks/interface.go)）：定义回调 Handler 接口与 `HandlerBuilder`，支持在组件/图/Agent 的生命周期切点注入逻辑。
- **utils/callbacks**：提供按组件类型分发的模板化回调工具，简化 handler 编写。

### 5.7 internal —— 内部实现（不对外暴露）

- **internal/core**：编排引擎核心，包含中断信号、checkpoint 存储抽象等（[`internal/core/interrupt.go`](internal/core/interrupt.go)）。
- **internal/serialization**：gob 序列化，用于 checkpoint 持久化。
- **internal/generic**：泛型辅助工具。
- **internal/safe**：并发安全工具（如 panic 恢复）。
- **internal/mock**：单元测试用的 mock 实现。
- **internal/channel.go / concat.go / merge.go**：流通道、流拼接、流合并的底层实现。

---

## 六、模块之间的关系

### 6.1 依赖方向（自底向上，单向依赖）

```mermaid
graph BT
    internal[internal 内部引擎]
    schema[schema 数据类型]
    callbacks[callbacks 切面]
    components[components 组件抽象]
    compose[compose 编排]
    adk[adk 智能体]
    flow[flow 范式]

    schema --> components
    internal --> compose
    schema --> compose
    callbacks --> compose
    components --> compose
    compose --> adk
    compose --> flow
    internal --> adk
    components --> flow
```

- **schema** 位于最底层，被几乎所有模块依赖，自身不依赖业务模块。
- **components** 依赖 schema，定义接口。
- **compose** 是中枢，依赖 schema + components + callbacks + internal，把组件编排成可运行图。
- **adk 与 flow** 都构建在 compose 之上，adk 提供 Agent 抽象，flow 提供现成范式；二者可互相配合（如 flow/react 与 adk 的 Agent 概念相通）。

### 6.2 典型数据流（以带工具的 Agent 为例）

```mermaid
graph TB
    User[用户输入 Query] --> Runner[adk.Runner]
    Runner --> Agent[ChatModelAgent]
    Agent --> Model[ChatModel 生成]
    Model -->|决定调用工具| ToolsNode[ToolsNode]
    ToolsNode --> Tool[Tool 执行]
    Tool -->|工具结果 Message| Agent
    Agent -->|循环 ReAct| Model
    Model -->|最终回复| Event[AgentEvent 事件流]
    Event --> User
```

1. 用户 Query 交给 `Runner`。
2. `Runner` 驱动 `ChatModelAgent` 进入 ReAct 循环。
3. `ChatModel` 生成响应；若决定调用工具，则产生 tool call。
4. `ToolsNode` 执行对应 `Tool`，把结果作为 tool message 回灌给模型。
5. 循环直到模型产出最终回复，以事件流（`AsyncIterator[AgentEvent]`）返回用户。
6. 全过程中，`callbacks` 在各切点触发，`schema.StreamReader` 承载流式输出，若遇到需要人工介入的节点则通过 `internal/core` 的中断机制暂停并 checkpoint。

### 6.3 编排与 Agent 的互通（桥接确定性与自主性）

Eino 的一个关键设计是：**Graph/Workflow 可以被包装成 Tool 暴露给 Agent**（`NewInvokableGraphTool`），也可以 Agent 被包装成 Tool（`NewAgentTool`）。这样：

- 用 `compose` 构建**确定性、精确可控**的业务流水线；
- 用 `adk` 让 Agent **自主决定**何时调用这些流水线；
- 两者组合，兼顾可控性与灵活性。

---

## 七、总结

Eino 是一个分层清晰、类型安全、Go 原生的 LLM 应用框架：

- **底层**用 `schema` 统一数据模型、用流机制贯穿始终；
- **中层**用 `components` 抽象能力、用 `compose` 编排为可运行图；
- **上层**用 `adk` / `flow` 提供 Agent 与现成范式；
- **横切**用 `callbacks` 注入可观测性，用 `internal/core` 提供中断恢复与 checkpoint。

它的核心竞争力在于：**四范式统一的 Runnable 抽象 + 自动流处理 + 强类型编排 + 组合式多智能体**，让 Go 开发者能以工程化、可维护的方式构建复杂 AI 应用。

> 更多实现细节可查阅：`eino-ext`（组件实现）、`eino-examples`（示例）、官方文档 https://www.cloudwego.io/docs/eino/