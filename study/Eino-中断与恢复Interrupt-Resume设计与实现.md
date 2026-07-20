# Eino 中断与恢复（Interrupt / Resume）设计与实现 —— 面试深度讲解

> 本文档面向**面试准备**，系统拆解 Eino 的中断/恢复机制：业务背景、详细代码实现与讲解、技术难点、技术亮点、技术方案、面试话术、完整业务流程图。核心源码位于 [`internal/core/interrupt.go`](internal/core/interrupt.go)、[`internal/core/address.go`](internal/core/address.go)、[`adk/interrupt.go`](adk/interrupt.go)、[`compose/interrupt.go`](compose/interrupt.go)。

---

## 一、它是什么（电梯陈述）

> **Interrupt/Resume 是 Eino 的"可中断执行 + 断点续跑"机制**：允许一个正在执行的 Agent 或工具在**任意嵌套层级**暂停下来（比如等待人工审批、等待外部输入），把当前完整执行状态持久化成 checkpoint，之后可以从这个断点**精确恢复**继续执行。它是实现 **Human-in-the-Loop（人在回路）** 的底层基础设施。

一句话记忆：**"任意深度可暂停、状态可持久化、断点可精确恢复"**。

---

## 二、业务背景

LLM Agent 在真实业务里经常需要"停下来等一下"：

1. **人工审批**：Agent 想执行高危操作（转账、删库、发邮件），必须先让人确认。
2. **补充信息**：Agent 发现信息不足，需要向用户追问后再继续。
3. **长耗时外部任务**：等待一个异步审批流、等待第三方回调。
4. **跨请求/跨进程延续**：Web 场景下，一次 Agent 会话可能跨越多个 HTTP 请求，甚至服务重启后仍要能接着跑。

这些场景的共性是：**执行必须能在中途"冻结"，把状态存起来，之后从冻结点原样"解冻"继续**。而 Eino 的执行拓扑是**多智能体 + 多层嵌套 + 可并行**的（Agent 调用工具，工具里又是一个子 Agent，子 Agent 又调用工具……），所以中断可能发生在**任意深度**，恢复时必须能精确定位回那个点。

---

## 三、技术难点

### 3.1 难点一：如何精确定位"中断点在哪"

嵌套结构下，同一个工具可能在不同路径上被调用（甚至并行调用同名工具）。恢复时必须唯一标识"是哪一次调用被中断了"，否则数据会投喂错地方。

### 3.2 难点二：如何跨越"执行环境边界"传播中断

Agent 调用一个工具，而这个工具内部其实是**另一个子 Agent**。子 Agent 的中断信号要能穿透"工具边界"冒泡到最外层，且保留完整的层级链路。

### 3.3 难点三：状态的完整持久化与精确恢复

中断时要保存的不只是"用户看到的提示"，还有每一层的**内部状态**（对话历史、迭代计数、工具中间结果）。这些状态可能包含流、函数闭包等**不可直接序列化**的东西。恢复时还要保证每份状态**只被消费一次**、投喂到**正确的地址**。

### 3.4 难点四：部分恢复 / 定向恢复

一次中断可能有**多个中断点**（并行分支各自中断）。恢复时用户可能只想恢复其中某几个、并分别投喂不同数据；未被恢复的点要能"重新中断"以保住自己的状态。

---

## 四、技术方案（核心设计）

Eino 用**三层 + 两条主线**来解决：

- **三层**：`internal/core`（地址与信号引擎）→ `compose`（图执行层中断）→ `adk`（Agent 层中断）。
- **两条主线**：**Address（地址）**解决"定位"，**InterruptSignal 树 + CheckPointStore**解决"状态持久化与恢复"。

```mermaid
graph TB
    subgraph L3[adk 层]
        AI[Interrupt/StatefulInterrupt/CompositeInterrupt]
        RES[Runner.Resume / ResumeWithParams]
    end
    subgraph L2[compose 层]
        CI[图节点中断 InterruptInfo]
        CP[CheckPointStore checkpoint 保存/加载]
    end
    subgraph L1[core 引擎层]
        ADDR[Address 分层地址]
        SIG[InterruptSignal 中断信号树]
        RINFO[globalResumeInfo 恢复上下文]
    end
    AI --> SIG
    RES --> RINFO
    CI --> SIG
    CP --> RINFO
    SIG --> ADDR
    RINFO --> ADDR
```

### 4.1 Address —— 分层地址（解决"定位"）

见 [`address.go`](internal/core/address.go:30)。地址是一串**层级段（AddressSegment）**：

```go
type Address []AddressSegment

type AddressSegment struct {
    ID    string             // 段标识，如节点 key、工具名
    Type  AddressSegmentType // 段类型：agent / node / tool / runnable
    SubID string             // ★ 当 ID 不够唯一时用（如并行调用同名工具，用 tool call id 区分）
}
```

序列化成字符串形如：`agent:A;node:graph_a;tool:tool_call_123`（见 [`Address.String()`](internal/core/address.go:34)）。**这个字符串就是中断点的全局唯一 ID**，恢复时用它来定位。

进入子组件时，[`AppendAddressSegment`](internal/core/address.go:117) 会在当前地址后追加一段，形成新的更深地址，并存入 context。这样每一层执行都"知道自己在哪"。

> **技术亮点**：`SubID` 的设计精准解决了难点一——并行调用同名工具时，仅靠工具名无法区分，加上 tool call id 作为 SubID 就唯一了。

### 4.2 InterruptSignal —— 中断信号树（解决"跨边界传播"）

见 [`interrupt.go`](internal/core/interrupt.go:43)：

```go
type InterruptSignal struct {
    ID string
    Address                    // 中断点地址
    InterruptInfo              // 用户可见信息 + IsRootCause 标记
    InterruptState             // ★ 内部状态：State + LayerSpecificPayload
    Subs []*InterruptSignal    // ★ 子中断信号 → 形成树
}
```

- **它是一棵树**：外层组件的中断信号可以挂载内层的子信号（`Subs`），完美映射"Agent→工具→子 Agent→子工具"的嵌套中断链。
- **它实现了 `error` 接口**（[`Error()`](internal/core/interrupt.go:51)）：所以中断可以像错误一样沿调用栈**向上抛/冒泡**，用 `errors.As` 就能在任意上层捕获，天然穿透执行边界。

创建中断的核心函数 [`Interrupt`](internal/core/interrupt.go:82)：

```go
func Interrupt(ctx, info, state any, subContexts []*InterruptSignal, opts ...) (*InterruptSignal, error) {
    addr := GetCurrentAddress(ctx)        // ① 取当前地址
    config := &InterruptConfig{}
    for _, opt := range opts { opt(config) }

    myPoint := InterruptInfo{Info: info}

    if len(subContexts) == 0 {            // ② 没有子信号 → 我就是根因
        myPoint.IsRootCause = true
        return &InterruptSignal{
            ID:            uuid.NewString(),
            Address:       addr,
            InterruptInfo: myPoint,
            InterruptState: InterruptState{State: state, LayerSpecificPayload: config.LayerPayload},
        }, nil
    }
    return &InterruptSignal{              // ③ 有子信号 → 我是中间层，挂上子信号
        ID: uuid.NewString(), Address: addr, InterruptInfo: myPoint,
        InterruptState: InterruptState{State: state, LayerSpecificPayload: config.LayerPayload},
        Subs: subContexts,
    }, nil
}
```

**讲解要点**：
- `IsRootCause` 标记"真正的中断源头"。叶子节点（无 Subs）是根因；中间层只是传递链路。恢复时靠它区分"谁需要真正被投喂数据"。
- `state` 是这一层要保存的内部状态；`LayerSpecificPayload` 存层级特定元数据（adk 层用它存 RunPath）。

### 4.3 用户视图与内部视图的双向转换

内部用 `InterruptSignal` 树，但对外暴露给用户的是扁平、易用的 [`InterruptCtx`](internal/core/interrupt.go:120) 列表（带 `Parent` 指针可回溯）。两者双向转换：

- **[`ToInterruptContexts`](internal/core/interrupt.go:263)**：把信号树递归展开成"根因上下文列表"，每个 ctx 带 Parent 链。还支持按 `allowedSegmentTypes` **过滤地址段**——比如 adk 层只想暴露 `agent`/`tool` 段，隐藏内部 `node`/`runnable` 段（见 [`filterParentChain`](internal/core/interrupt.go:298) 与 [`encapsulateContextAddresses`](internal/core/interrupt.go:314)）。
- **[`FromInterruptContexts`](internal/core/interrupt.go:207)**：反向——从用户上下文列表**重建信号树**，用 `signalMap` 缓存 + 递归 `getOrCreateSignal` **合并公共祖先**。这是"工具其实是子 Agent"场景的关键：子 Agent 把自己的 InterruptCtx 交给外层工具，工具用它重建信号树再 `CompositeInterrupt` 抛出去。

```go
// FromInterruptContexts 自底向上重建信号树，合并公共祖先
func FromInterruptContexts(contexts []*InterruptCtx) *InterruptSignal {
    signalMap := make(map[string]*InterruptSignal)
    var rootSignal *InterruptSignal
    var getOrCreateSignal func(*InterruptCtx) *InterruptSignal
    getOrCreateSignal = func(ctx *InterruptCtx) *InterruptSignal {
        if ctx == nil { return nil }
        if s, ok := signalMap[ctx.ID]; ok { return s }  // ★ 已建过就复用 → 合并公共祖先
        newSignal := &InterruptSignal{ID: ctx.ID, Address: ctx.Address,
            InterruptInfo: InterruptInfo{Info: ctx.Info, IsRootCause: ctx.IsRootCause}}
        signalMap[ctx.ID] = newSignal
        if parent := getOrCreateSignal(ctx.Parent); parent != nil {
            parent.Subs = append(parent.Subs, newSignal)  // 挂到父下
        } else {
            rootSignal = newSignal                        // 没父 → 是根
        }
        return newSignal
    }
    for _, ctx := range contexts { _ = getOrCreateSignal(ctx) }
    return rootSignal
}
```

### 4.4 持久化：信号树扁平化成两张 map

见 [`SignalToPersistenceMaps`](internal/core/interrupt.go:328)：把信号树**深度遍历**，拍平成 `id2addr`（ID→地址）和 `id2state`（ID→内部状态）两张 map，存入 checkpoint。

```go
func SignalToPersistenceMaps(is *InterruptSignal) (map[string]Address, map[string]InterruptState) {
    id2addr := make(map[string]Address)
    id2state := make(map[string]InterruptState)
    var traverse func(*InterruptSignal)
    traverse = func(signal *InterruptSignal) {
        id2addr[signal.ID] = signal.Address
        id2state[signal.ID] = signal.InterruptState
        for _, sub := range signal.Subs { traverse(sub) } // 递归所有子节点
    }
    if is != nil { traverse(is) }
    return id2addr, id2state
}
```

**讲解要点**：树结构不方便查找，拍平成 map 后按地址/ID 查找是 O(1)。恢复时正是靠"地址匹配"来定位每个中断点该恢复什么状态。

### 4.5 恢复：globalResumeInfo + 地址匹配 + 一次性消费

恢复的核心状态见 [`globalResumeInfo`](internal/core/address.go:88)：

```go
type globalResumeInfo struct {
    mu                sync.RWMutex
    id2ResumeData     map[string]any            // 用户投喂的数据（按中断 ID）
    id2ResumeDataUsed map[string]bool           // ★ 标记已消费，保证只用一次
    id2State          map[string]InterruptState // 持久化恢复的内部状态
    id2StateUsed      map[string]bool           // ★ 状态也只恢复一次
    id2Addr           map[string]Address        // ID→地址
}
```

恢复流程分两步注入 context：

1. **[`PopulateInterruptState`](internal/core/address.go:265)**：从 checkpoint 把 `id2Addr`/`id2State` 灌进 `globalResumeInfo`。
2. **[`BatchResumeWithData`](internal/core/address.go:236)**：把用户提供的 `resumeData`（`map[中断ID]数据`）灌进去。

然后在重新执行、每次 `AppendAddressSegment` 进入组件时，做**地址匹配**（[`address.go:150-180`](internal/core/address.go:150)）：

```go
// 遍历所有已知中断地址，若与当前正在进入的地址相等，且状态尚未被用过 → 恢复该层状态
for id_, addr := range rInfo.id2Addr {
    if addr.Equals(currentAddress) {
        if used, ok := rInfo.id2StateUsed[id_]; !ok || !used {
            runCtx.interruptState = generic.PtrOf(rInfo.id2State[id_]) // 注入状态
            rInfo.id2StateUsed[id_] = true                             // ★ 标记已用
            id = id_
            break
        }
    }
}
// 若该地址正是用户定向恢复的目标 → 注入 resumeData 并标记为恢复目标
if !rInfo.id2ResumeDataUsed[id] {
    if rData, existed := rInfo.id2ResumeData[id]; existed {
        rInfo.id2ResumeDataUsed[id] = true
        runCtx.resumeData = rData
        runCtx.isResumeTarget = true
    }
}
```

**讲解要点（关键）**：
- **重放式恢复**：恢复不是"跳回内存断点"，而是**从头重新执行**，但在重新走到每个中断地址时，把当时保存的状态**原样注入**，让这一层"感觉自己从没停过"。这就是所谓的 replay + state injection。
- **一次性消费**：`id2StateUsed`/`id2ResumeDataUsed` 保证每份状态/数据只注入一次，避免同一路径被重复经过时错误地重复恢复。
- **定向恢复**：只有 ID 出现在 `id2ResumeData` 里的点，`isResumeTarget` 才为 true，业务据此判断"这次是不是真的要我继续"。未被定向的点会重新中断（保住状态）。

### 4.6 adk 层封装：三种中断 API

见 [`adk/interrupt.go`](adk/interrupt.go)，对上层暴露语义化 API：

| API | 用途 | 底层 |
|-----|------|------|
| [`Interrupt(ctx, info)`](adk/interrupt.go:88) | 无状态中断，只暂停 + 传信息 | `core.Interrupt(info, nil, nil)` |
| [`StatefulInterrupt(ctx, info, state)`](adk/interrupt.go:123) | 有状态中断，保存内部状态 | `core.Interrupt(info, state, nil)` |
| [`CompositeInterrupt(ctx, info, state, subs...)`](adk/interrupt.go:156) | 复合中断，聚合子中断信号（跨工具/子 Agent 边界） | `core.Interrupt(info, state, subs)` |

它们都把 `RunPath` 作为 `LayerPayload` 附带（[`interrupt.go:100`](adk/interrupt.go:100)），并调用 `ToInterruptContexts` 只暴露 `agent`/`tool` 段（`allowedAddressSegmentTypes`），最终封装成 `AgentEvent.Action.Interrupted` 返回。

### 4.7 恢复入口与业务判断

- **Runner 侧**：[`Resume`](adk/runner.go:124)（隐式全部恢复）与 [`ResumeWithParams`](adk/runner.go:147)（定向恢复，`Targets map[地址]数据`）。
- **Agent 侧**：每个可恢复 Agent 实现 `Resume(ctx, *ResumeInfo, ...)`。[`ResumeInfo`](adk/interrupt.go:33) 携带 `WasInterrupted`、`InterruptState`（要恢复的内部状态）、`IsResumeTarget`（是否本次定向目标）、`ResumeData`（投喂数据）——业务据此决定是"继续"还是"重新中断"。

---

## 五、技术亮点提炼（面试记忆点）

| 亮点 | 一句话 |
|------|--------|
| **分层地址唯一定位** | Address = 段序列，`SubID` 解决并行同名工具冲突，字符串化即全局唯一 ID |
| **中断信号树 + error 接口** | 信号是树（映射嵌套），又实现 error（可 `errors.As` 冒泡穿透边界） |
| **replay + 状态注入恢复** | 恢复靠重新执行 + 走到断点时注入历史状态，而非依赖内存断点，天然支持跨进程 |
| **一次性消费保护** | `id2StateUsed`/`id2ResumeDataUsed` 保证每份状态/数据只用一次 |
| **定向/部分恢复** | 按中断 ID 定向投喂，未命中的叶子点自动重新中断保状态 |
| **用户视图/内部视图双转换** | InterruptCtx（扁平易用）↔ InterruptSignal（树），并可按段类型过滤隐藏内部细节 |
| **公共祖先合并** | FromInterruptContexts 用 signalMap 缓存重建树，自动合并公共祖先 |

---

## 六、完整业务流程图

### 6.1 中断流程

```mermaid
graph TB
    Run[Runner.Run 执行 Agent] --> Exec[逐层 AppendAddressSegment 累积地址]
    Exec --> Need{需要人工介入?}
    Need -->|否| Normal[正常返回结果]
    Need -->|是| Call[调用 Interrupt/StatefulInterrupt]
    Call --> Sig[生成 InterruptSignal 含地址+状态+IsRootCause]
    Sig --> Bubble[作为 error 沿调用栈冒泡<br/>经过工具/子Agent时 CompositeInterrupt 聚合子信号]
    Bubble --> Flat[SignalToPersistenceMaps 拍平成 id2addr/id2state]
    Flat --> Save[写入 CheckPointStore]
    Save --> Emit[返回 AgentEvent.Action.Interrupted 给用户]
```

### 6.2 恢复流程

```mermaid
graph TB
    User[用户提供 checkPointID + Targets 数据] --> Resume[Runner.ResumeWithParams]
    Resume --> Load[从 CheckPointStore 加载 checkpoint]
    Load --> Pop[PopulateInterruptState 灌入 id2Addr/id2State]
    Pop --> Batch[BatchResumeWithData 灌入用户 resumeData]
    Batch --> Replay[从头重新执行 Agent]
    Replay --> Match[每次 AppendAddressSegment 做地址匹配]
    Match --> Hit{地址命中且未消费?}
    Hit -->|命中: 是恢复目标| Inject[注入 state+resumeData<br/>isResumeTarget=true 继续执行]
    Hit -->|命中: 非目标叶子| Reint[重新中断 保住状态]
    Hit -->|未命中| Pass[正常执行]
    Inject --> Done[继续跑完 / 或再次中断]
```

---

## 七、面试话术

### 7.1 项目介绍（30 秒）

> "我实现/研究了一个 Agent 框架的**可中断执行与断点恢复机制**，用来支撑 Human-in-the-Loop——比如 Agent 执行高危操作前暂停等人工审批，审批后再从断点继续。难点在于执行是**多智能体、多层嵌套、可并行**的，中断可能发生在任意深度，恢复时要能精确定位并投喂数据。我的方案核心是两条主线：用**分层地址（Address）**唯一定位中断点，用**中断信号树 + checkpoint**持久化并恢复状态；恢复采用 **replay + 状态注入**，所以天然支持跨进程恢复。"

### 7.2 亮点阐述（"最难/最得意"）

> "最得意的是**恢复机制的 replay + 状态注入设计**。很多人第一反应是'把内存断点存下来跳回去'，但那在跨进程/服务重启后根本做不到。我的做法是：中断时把每一层的地址和内部状态拍平存进 checkpoint；恢复时**从头重新执行**，但在重新走到每个中断地址时，把当时保存的状态原样注入回去，让那一层'感觉自己从没停过'。配合'一次性消费'标记，保证每份状态只注入一次。这样恢复不依赖任何内存现场，换台机器、重启服务都能接着跑。"

### 7.3 深挖应对

- **Q：多层嵌套的中断怎么传播？**
  > "中断信号是一棵树，同时实现了 error 接口。叶子层 Interrupt 生成一个根因信号，往上抛；中间层（比如一个把子 Agent 包成工具的节点）用 CompositeInterrupt 把子信号挂到自己下面再往上抛。因为它是 error，用 errors.As 就能在任意上层捕获，天然穿透工具/Agent 边界。"

- **Q：并行调用同一个工具，怎么区分是哪次被中断？**
  > "地址段除了 Type 和 ID，还有一个 SubID。并行调用同名工具时 ID 相同，但用 tool call id 作为 SubID 就唯一了，地址字符串化后就是全局唯一的中断 ID。"

- **Q：怎么做到只恢复部分中断点？**
  > "恢复时用户传一个 map，key 是想恢复的中断点 ID。执行重放时做地址匹配，只有 ID 在 map 里的点 isResumeTarget 才为 true、才注入数据继续；没被点名的叶子点会重新中断，把自己的状态再存回去，下次再恢复。"

- **Q：状态里有流、闭包这种不能序列化的怎么办？**
  > "中断时对携带流的事件先物化——把流读干净、拼成完整消息，再替换成基于数组的无错流，这样 gob 能安全编码；闭包类不可序列化的东西不进 checkpoint，而是恢复时由框架按地址重新构建执行上下文。"

### 7.4 收益表述

> "这套机制让框架支持任意深度嵌套的 Human-in-the-Loop、支持一次中断多点、支持定向部分恢复，并且因为是 replay + 状态注入而非内存断点，能跨请求、跨进程、跨服务重启恢复——对生产环境的可靠性至关重要。"

---

## 八、可迁移的设计模式

1. **分层地址定位**：任何"树状/嵌套结构里定位一个节点"的场景（配置路径、DOM 定位、分布式 trace span）都可用"段序列 + 唯一化后缀"。
2. **信号即 error 冒泡**：需要跨多层调用栈传递控制信号时，让信号实现 error 接口 + errors.As 捕获，比逐层返回值透传优雅。
3. **replay + 状态注入恢复**：任何需要"跨进程/重启后恢复执行"的系统（工作流引擎、Saga 事务、断点续传）都可借鉴——存地址+状态，重放时按地址注入。
4. **一次性消费标记**：`xxxUsed` map 防止重放时重复执行副作用，是幂等的轻量实现。
5. **双视图转换**：内部用高效结构（树/图），对外暴露扁平易用视图，中间做双向转换 + 过滤。

---

## 九、源码索引

| 关注点 | 位置 |
|--------|------|
| Address / AddressSegment | [`address.go:29-72`](internal/core/address.go:29) |
| 地址字符串化（唯一 ID） | [`address.go:34`](internal/core/address.go:34) |
| AppendAddressSegment + 地址匹配恢复 | [`address.go:117`](internal/core/address.go:117) |
| globalResumeInfo（一次性消费） | [`address.go:88`](internal/core/address.go:88) |
| BatchResumeWithData / PopulateInterruptState | [`address.go:236`](internal/core/address.go:236) |
| InterruptSignal 树 + error 接口 | [`interrupt.go:43-54`](internal/core/interrupt.go:43) |
| Interrupt 生成信号 | [`interrupt.go:82`](internal/core/interrupt.go:82) |
| ToInterruptContexts / FromInterruptContexts | [`interrupt.go:207-263`](internal/core/interrupt.go:207) |
| SignalToPersistenceMaps 拍平 | [`interrupt.go:328`](internal/core/interrupt.go:328) |
| adk 三种中断 API | [`adk/interrupt.go:88-159`](adk/interrupt.go:88) |
| ResumeInfo | [`adk/interrupt.go:33`](adk/interrupt.go:33) |
| Runner.Resume / ResumeWithParams | [`adk/runner.go:124-149`](adk/runner.go:124) |
| CheckPointStore 接口 | [`interrupt.go:27`](internal/core/interrupt.go:27) |