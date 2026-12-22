<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: Checkpointers | https://docs.langchain.com/oss/javascript/langgraph/checkpointers -->

# 检查点

LangGraph 检查点将图状态保存为每一步的检查点，从而实现持久性、人机交互和容错执行。

检查指针在每个超级步骤保存图形状态的快照，并组织成**线程**。使用检查点编译图形，以实现人机循环工作流程、时间旅行调试、容错执行和会话内存。

![Checkpoints](https://mintcdn.com/langchain-5e9cc07a/-_xGPoyjhyiDWTPJ/oss/images/checkpoints.jpg?fit=max\&auto=format\&n=-_xGPoyjhyiDWTPJ\&q=85\&s=966566aaae853ed4d240c2d0d067467c)

> [!注意]
>
> **代理服务器自动处理检查点**
> 使用[Agent Server](/langsmith/agent-server)时，您不需要手动实现或配置检查点。服务器在幕后为您处理所有持久性基础设施。

> [!提示]
>
> 跟踪检查点状态并调试代理如何使用 [LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-langgraph-checkpointers) 跨会话恢复。按照[tracing quickstart](/langsmith/trace-with-langgraph)进行设置。

## 为什么使用检查指针

以下功能需要检查点：* **人机交互**：检查点通过允许人类检查、中断和批准图形步骤来促进[human-in-the-loop workflows](/oss/javascript/langgraph/interrupts)。这些工作流程需要检查点，因为人员必须能够在任何时间点查看图形的状态，并且图形必须能够在人员对状态进行任何更新后恢复执行。示例请参见[Interrupts](/oss/javascript/langgraph/interrupts)。
* **内存**：检查点允许交互之间存在["memory"](/oss/javascript/concepts/memory)。在重复的人际交互（如对话）的情况下，任何后续消息都可以发送到该线程，该线程将保留先前消息的记忆。有关如何使用检查点添加和管理对话内存的信息，请参阅[Add memory](/oss/javascript/langgraph/add-memory)。
* **时间旅行**：检查点允许["time travel"](/oss/javascript/langgraph/use-time-travel)，允许用户重放之前的图形执行以查看和/或调试特定的图形步骤。此外，检查点使得可以在任意检查点分叉图状态以探索替代轨迹。
* **容错**：检查点提供容错和错误恢复：如果一个或多个节点在给定的超级步骤中失败，您可以从上一个成功的步骤重新启动图形。- **挂起写入**：当图节点在给定的[super-step](#super-steps)执行中失败时，LangGraph存储来自在该超级步骤成功完成的任何其他节点的挂起检查点写入。当您从该超级步骤恢复图形执行时，您不会重新运行成功的节点。

## 核心概念

### 话题

线程是分配给检查指针保存的每个检查点的唯一 ID 或线程标识符。它包含[runs](/langsmith/runs)序列的累积状态。当运行执行时，助手底层图的[state](/oss/javascript/langgraph/graph-api#state)将被持久化到线程中。

使用检查点调用图形时，您**必须**指定 `thread_id` 作为配置的 `configurable` 部分的一部分：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{
  configurable: {
    thread_id: "1";
  }
}
```

可以检索线程的当前和历史状态。要保持状态，必须在执行运行之前创建线程。 LangSmith API 提供了多个用于创建和管理线程及线程状态的端点。更多详情请参阅[API reference](https://reference.langchain.com/python/langsmith/)。

检查点使用`thread_id`作为存储和检索检查点的主键。如果没有它，检查指针就无法在[interrupt](/oss/javascript/langgraph/interrupts)之后保存状态或恢复执行，因为检查指针使用`thread_id`来加载保存的状态。#### 选择如何继续话题

`thread_id` 标识保存的状态。输入和 `checkpoint_id` 确定调用是否开始新工作、恢复未完成的工作或重播历史记录。单独重用线程 ID 并不意味着恢复执行。

使用检查指针和现有线程，选择适合您目标的调用：

|目标|调用|执行|
| - | - | - |
|提交新的输入 | `await graph.invoke(input, config)` |将输入应用于保存的状态并从入口点开始。 |
|出现错误后继续 | `await graph.invoke(null, config)` |加载最新的检查点并重试未完成的工作。省略`checkpoint_id`。 |
|回答`interrupt()` | `await graph.invoke(new Command({ resume: answer }), config)` |提供中断的返回值。中断的节点再次从头开始。 |
|回放历史 | `await graph.invoke(null, snapshot.config)` |使用 `getStateHistory()` 的快照并在该检查点之后重新执行节点。 |

新输入不会清除线程。 LangGraph 使用州的[reducers](/oss/javascript/langgraph/graph-api#reducers) 应用它。使用新的 `thread_id` 从空状态开始。

当最新的检查点没有未完成的工作时，Resume 返回保存的结果，而不运行节点。有关可运行的示例，请参阅[resuming interrupts](/oss/javascript/langgraph/interrupts#resuming-interrupts)和[replaying history](/oss/javascript/langgraph/use-time-travel#replay)。有关包装另一个框架时的入口点恢复规则，请参阅[Functional API overview](/oss/javascript/langgraph/functional-api#run-and-resume)。

### 检查点线程在特定时间点的状态称为检查点。检查点是每个[super-step](#super-steps)处保存的图状态的快照，并由`StateSnapshot`对象表示（有关完整字段参考，请参阅[StateSnapshot fields](#statesnapshot-fields)）。

#### 超级步骤

LangGraph 在每个**超级步骤**边界创建一个检查点。超级步骤是图表的单个“刻度”，其中为该步骤安排的所有节点都执行（可能并行）。对于像 `START -> A -> B -> END` 这样的顺序图，输入、节点 A 和节点 B 都有单独的超级步骤 - 在每个超级步骤之后生成一个检查点。了解超级步边界对于[time travel](/oss/javascript/langgraph/use-time-travel)很重要，因为您只能从检查点（即超级步边界）恢复执行。除了超步检查点之外，LangGraph还在**节点（任务）级别**保留写入。当超级步骤中的每个节点完成时，其输出将作为链接到正在进行的检查点的任务条目写入检查点的`checkpoint_writes`表。这些按任务写入可以实现[pending writes](#pending-writes)恢复：如果同一超级步骤中的另一个节点发生故障，则成功节点的写入已经是持久的，不需要在恢复时重新运行。一旦超级步骤完成，就会提交完整状态快照。

LangGraph 还保留超级步骤中各个节点执行的写入。这些写入存储为任务并用于容错：如果同一超级步骤中的另一个节点发生故障，则在恢复时不需要重新计算成功的节点写入。这些任务写入不是完整的`StateSnapshot`检查点，因此时间旅行从超步边界的完整检查点恢复。

检查点是持久的，可用于稍后恢复线程的状态。

让我们看看调用简单图时保存了哪些检查点，如下所示：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { StateGraph, StateSchema, ReducedValue, START, END, MemorySaver } from "@langchain/langgraph";
import { z } from "zod/v4";

const State = new StateSchema({
  foo: z.string(),
  bar: new ReducedValue(
    z.array(z.string()).default(() => []),
    {
      inputSchema: z.array(z.string()),
      reducer: (x, y) => x.concat(y),
    }
  ),
});

const workflow = new StateGraph(State)
  .addNode("nodeA", (state) => {
    return { foo: "a", bar: ["a"] };
  })
  .addNode("nodeB", (state) => {
    return { foo: "b", bar: ["b"] };
  })
  .addEdge(START, "nodeA")
  .addEdge("nodeA", "nodeB")
  .addEdge("nodeB", END);

const checkpointer = new MemorySaver();
const graph = workflow.compile({ checkpointer });

const config = { configurable: { thread_id: "1" } };
await graph.invoke({ foo: "", bar: [] }, config);
```

运行该图后，将恰好有 4 个检查点：* 清空检查点，以[⟦T28⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/START)作为下一个要执行的节点
* 将用户输入`{'foo': '', 'bar': []}`和`nodeA`作为下一个要执行的节点的检查点
* 检查点，`nodeA` `{'foo': 'a', 'bar': ['a']}` 和 `nodeB` 的输出作为下一个要执行的节点
* 检查点具有`nodeB``{'foo': 'b', 'bar': ['a', 'b']}`的输出，并且没有要执行的下一个节点

请注意，`bar` 通道值包含来自两个节点的输出，因为此示例具有用于 `bar` 通道的减速器。

#### 检查点命名空间

每个检查点都有一个 `checkpoint_ns` （检查点命名空间）字段，用于标识它属于哪个图或子图：

* **`""`**（空字符串）：检查点属于父（根）图。
* **`"node_name:uuid"`**：检查点属于作为给定节点调用的子图。对于嵌套子图，命名空间使用 `|` 分隔符（例如 `"outer_node:uuid|inner_node:uuid"`）连接。

您可以通过配置从节点内访问检查点名称空间：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { RunnableConfig } from "@langchain/core/runnables";

function myNode(state: typeof State.Type, config: RunnableConfig) {
  const checkpointNs = config.configurable?.checkpoint_ns;
  // "" for the parent graph, "node_name:uuid" for a subgraph
}
```

有关使用子图状态和检查点的更多详细信息，请参阅[Subgraphs](/oss/javascript/langgraph/use-subgraphs)。

## 获取并更新状态

### 获取状态与保存的图形状态交互时，您**必须**指定[thread identifier](#threads)。您可以通过调用 `graph.getState(config)` 查看图表的*最新*状态。这将返回一个 `StateSnapshot` 对象，该对象对应于与配置中提供的线程 ID 关联的最新检查点或与线程的检查点 ID 关联的检查点（如果提供）。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
// get the latest state snapshot
const config = { configurable: { thread_id: "1" } };
await graph.getState(config);

// get a state snapshot for a specific checkpoint_id
const checkpointConfig = {
  configurable: {
    thread_id: "1",
    checkpoint_id: "1ef663ba-28fe-6528-8002-5a559208592c",
  },
};
await graph.getState(checkpointConfig);
```

在此示例中，`getState`的输出将如下所示：

```
StateSnapshot {
  values: { foo: 'b', bar: ['a', 'b'] },
  next: [],
  config: {
    configurable: {
      thread_id: '1',
      checkpoint_ns: '',
      checkpoint_id: '1ef663ba-28fe-6528-8002-5a559208592c'
    }
  },
  metadata: {
    source: 'loop',
    step: 2,
    parents: {},
    thread_id: '1'
  },
  createdAt: '2024-08-29T19:19:38.821749+00:00',
  parentConfig: {
    configurable: {
      thread_id: '1',
      checkpoint_ns: '',
      checkpoint_id: '1ef663ba-28f9-6ec4-8001-31981c2c39f8'
    }
  },
  tasks: []
}
```

#### 状态快照字段

|领域 |类型 |描述 |
| - | - | - |
| `values` | `object` |该检查点的状态通道值。 |
| `next` | `string[]` |接下来要执行的节点名称。空`[]`表示图是完整的。 |
| `config` | `object` |包含 `thread_id`、`checkpoint_ns` 和 `checkpoint_id`。 |
| `metadata` | `object` |执行元数据。包含 `source`（`"input"`、`"loop"`、`"update"` 或 `"fork"`）、`step`（超级步计数器）、`parents`（父检查点的 ID，由检查点命名空间键入）和 `thread_id`。 |
| `createdAt` | `string` |创建此检查点时的 ISO 8601 时间戳。 |
| `parentConfig` | `object \| null` |前一个检查点的配置。 `null`为第一个检查站。 || `tasks` | `PregelTask[]` |此步骤要执行的任务。每个任务都有`id`、`name`、`error`、`interrupts`，以及可选的`state`（子图快照，当使用`subgraphs: true`时）。 |

### 获取状态历史记录

您可以通过调用 `graph.getStateHistory(config)` 获取给定线程的图形执行的完整历史记录。这将返回与配置中提供的线程 ID 关联的 `StateSnapshot` 对象列表。重要的是，检查点将按时间顺序排序，最近的检查点/`StateSnapshot`是列表中的第一个。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const config = { configurable: { thread_id: "1" } };
for await (const state of graph.getStateHistory(config)) {
  console.log(state);
}
```

在这个例子中，`getStateHistory`的输出将如下所示：

```
[
  StateSnapshot {
    values: { foo: 'b', bar: ['a', 'b'] },
    next: [],
    config: {
      configurable: {
        thread_id: '1',
        checkpoint_ns: '',
        checkpoint_id: '1ef663ba-28fe-6528-8002-5a559208592c'
      }
    },
    metadata: {
      source: 'loop',
      step: 2,
      parents: {},
      thread_id: '1'
    },
    createdAt: '2024-08-29T19:19:38.821749+00:00',
    parentConfig: {
      configurable: {
        thread_id: '1',
        checkpoint_ns: '',
        checkpoint_id: '1ef663ba-28f9-6ec4-8001-31981c2c39f8'
      }
    },
    tasks: []
  },
  StateSnapshot {
    values: { foo: 'a', bar: ['a'] },
    next: ['nodeB'],
    config: {
      configurable: {
        thread_id: '1',
        checkpoint_ns: '',
        checkpoint_id: '1ef663ba-28f9-6ec4-8001-31981c2c39f8'
      }
    },
    metadata: {
      source: 'loop',
      step: 1,
      parents: {},
      thread_id: '1'
    },
    createdAt: '2024-08-29T19:19:38.819946+00:00',
    parentConfig: {
      configurable: {
        thread_id: '1',
        checkpoint_ns: '',
        checkpoint_id: '1ef663ba-28f4-6b4a-8000-ca575a13d36a'
      }
    },
    tasks: [
      PregelTask {
        id: '6fb7314f-f114-5413-a1f3-d37dfe98ff44',
        name: 'nodeB',
        error: null,
        interrupts: []
      }
    ]
  },
  StateSnapshot {
    values: { foo: '', bar: [] },
    next: ['node_a'],
    config: {
      configurable: {
        thread_id: '1',
        checkpoint_ns: '',
        checkpoint_id: '1ef663ba-28f4-6b4a-8000-ca575a13d36a'
      }
    },
    metadata: {
      source: 'loop',
      step: 0,
      parents: {},
      thread_id: '1'
    },
    createdAt: '2024-08-29T19:19:38.817813+00:00',
    parentConfig: {
      configurable: {
        thread_id: '1',
        checkpoint_ns: '',
        checkpoint_id: '1ef663ba-28f0-6c66-bfff-6723431e8481'
      }
    },
    tasks: [
      PregelTask {
        id: 'f1b14528-5ee5-579c-949b-23ef9bfbed58',
        name: 'node_a',
        error: null,
        interrupts: []
      }
    ]
  },
  StateSnapshot {
    values: { bar: [] },
    next: ['__start__'],
    config: {
      configurable: {
        thread_id: '1',
        checkpoint_ns: '',
        checkpoint_id: '1ef663ba-28f0-6c66-bfff-6723431e8481'
      }
    },
    metadata: {
      source: 'input',
      step: -1,
      parents: {},
      thread_id: '1'
    },
    createdAt: '2024-08-29T19:19:38.816205+00:00',
    parentConfig: null,
    tasks: [
      PregelTask {
        id: '6d27aa2e-d72b-5504-a36f-8620e54a76dd',
        name: '__start__',
        error: null,
        interrupts: []
      }
    ]
  }
]
```

![State](https://mintcdn.com/langchain-5e9cc07a/-_xGPoyjhyiDWTPJ/oss/images/get_state.jpg?fit=max\&auto=format\&n=-_xGPoyjhyiDWTPJ\&q=85\&s=38ffff52be4d8806b287836295a3c058)

#### 查找特定检查点

您可以过滤状态历史记录以查找符合特定条件的检查点：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const history: StateSnapshot[] = [];
for await (const state of graph.getStateHistory(config)) {
  history.push(state);
}

// Find the checkpoint before a specific node executed
const beforeNodeB = history.find((s) => s.next.includes("nodeB"));

// Find a checkpoint by step number
const step2 = history.find((s) => s.metadata.step === 2);

// Find checkpoints created by updateState
const forks = history.filter((s) => s.metadata.source === "update");

// Find the checkpoint where an interrupt occurred
const interrupted = history.find(
  (s) => s.tasks.length > 0 && s.tasks.some((t) => t.interrupts.length > 0)
);
```

#### 列出每个线程

要查看检查点保存状态的每个线程，例如构建管理或调试视图，请在列出检查点时省略 `thread_id`：

当设置 `thread_id` 时，`graph.getStateHistory(config)` 返回一个线程的历史记录。省略 `thread_id` 来列出每个线程中的检查点，可以通过传递给 `compile` 的同一个检查点上的 `graph.getStateHistory({})` 或 `.list`：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
// No thread_id in configurable: returns checkpoints across every thread
for await (const checkpointTuple of checkpointer.list({})) {
  console.log(checkpointTuple.config.configurable?.thread_id);
}
```

这适用于 [⟦T90⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/MemorySaver)、[⟦T91⟧](https://reference.langchain.com/javascript/langchain-langgraph-checkpoint-sqlite/SqliteSaver) 和 [⟦T92⟧](https://reference.langchain.com/javascript/langchain-langgraph-checkpoint-postgres/index/PostgresSaver)。 `.list` 仍然为每个检查点返回一行，而不是每个线程，因此您自己按 `thread_id` 分组以构建线程列表。### 重播

重播从先前的检查点重新执行步骤。使用先前的 `checkpoint_id` 调用图表以在该检查点之后重新运行节点。检查点之前的节点将被跳过（它们的结果已保存）。检查点之后的节点重新执行，包括任何 LLM 调用、API 请求或 [interrupts](/oss/javascript/langgraph/interrupts) — 这些在重放期间始终会重新触发。

有关重放过去执行的完整详细信息和代码示例，请参阅[Time travel](/oss/javascript/langgraph/use-time-travel)。

![Replay](https://mintcdn.com/langchain-5e9cc07a/dL5Sn6Cmy9pwtY0V/oss/images/re_play.png?fit=max\&auto=format\&n=dL5Sn6Cmy9pwtY0V\&q=85\&s=d7b34b85c106e55d181ae1f4afb50251)

### 更新状态

您可以使用`graph.updateState()`编辑图形状态。这将创建一个具有更新值的新检查点 - 它不会修改原始检查点。更新被视为与节点更新相同：值在定义时通过 [reducer](/oss/javascript/langgraph/graph-api#reducers) 函数传递，因此具有减速器的通道*累积*值而不是覆盖它们。

您可以选择指定 `asNode` 来控制更新被视为来自哪个节点，这会影响下一个执行的节点。详情请参阅[Time travel: ⟦T98⟧](/oss/javascript/langgraph/use-time-travel#from-a-specific-node)。

![Update](https://mintcdn.com/langchain-5e9cc07a/-_xGPoyjhyiDWTPJ/oss/images/checkpoints_full_story.jpg?fit=max\&auto=format\&n=-_xGPoyjhyiDWTPJ\&q=85\&s=a52016b2c44b57bd395d6e1eac47aa36)

## 耐久性模式

LangGraph 支持三种持久模式，让您平衡性能和数据一致性。您可以在调用任何图形执行方法时指定持久性模式：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
await graph.stream(
  { input: "test" },
  { durability: "sync" }
)
```耐用性模式（从最不耐用到最耐用）如下：

* `"exit"`：LangGraph 仅在图形执行成功退出、出现错误或由于人机循环中断时才保留更改。这为长时间运行的图形提供了最佳性能，但意味着不会保存中间状态，因此您无法从执行中的系统故障（例如进程崩溃）中恢复。

* `"async"`：LangGraph 在执行下一步时异步保留更改。这提供了良好的性能和耐用性，但存在一个小风险，即如果进程在执行过程中崩溃，LangGraph不会写入检查点。

* `"sync"`：LangGraph 在整个运行过程中保留检查点写入，并在运行完成时等待未完成的检查点承诺。中间步骤可以在这些写入完成之前继续，因此运行中的进程崩溃仍然可能会丢失最近的检查点；持久性高于`"async"`，只是因为在挂起的写入完成之前运行不会返回。

### 新线程上的第一个持久检查点对于新线程，持久模式还确定在第一个用户节点执行之前提交哪些检查点。内部`__start__`超级步首先运行；步骤 `0` 是在该超级步骤之后写入的循环检查点。

* `"exit"`：在运行结束之前不存在检查点。运行期间的崩溃不会留下线程的记录。

* `"async"`：LangGraph在第一个用户节点执行之前开始写入输入检查点，但不等待写入完成。第一个用户节点可以在提交任何检查点之前运行。

* `"sync"`：LangGraph 安排输入和步骤`0` 在早期滴答期间写入，但仅在运行完成后等待未完成的检查点承诺。对于缓慢或延迟的保存程序，第一个用户节点可以在提交任何检查点之前运行，因此此边界的准入可见性与 `"async"` 匹配。> [!警告]
>
> 在每种模式下，第一个检查点变得持久之前的崩溃会使线程与从未调用过的线程无法区分：`getTuple()`在两种情况下都返回`undefined`，并且`invoke(null, config)`引发`EmptyInputError`。如果您需要区分“从未接受”和“已接受但丢失”，请在检查点之外记录入场情况，例如，在调用 `invoke` 之前将发件箱行提交到您自己的商店。

## 优化检查点存储

## 检查点库

在底层，检查点由符合 [⟦T115⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/BaseCheckpointSaver) 接口的检查点对象提供支持。 LangGraph 提供了多种检查点实现，全部通过独立的可安装库实现。* `@langchain/langgraph-checkpoint`：检查点保存器（[⟦T117⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/BaseCheckpointSaver)）和序列化/反序列化接口（[⟦T118⟧](https://reference.langchain.com/javascript/langchain-langgraph-checkpoint/SerializerProtocol)）的基本接口。包括用于实验的内存检查指针实现 ([⟦T119⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/MemorySaver))。 LangGraph 附带`@langchain/langgraph-checkpoint`。
* `@langchain/langgraph-checkpoint-sqlite`：使用 SQLite 数据库 ([⟦T122⟧](https://reference.langchain.com/javascript/langchain-langgraph-checkpoint-sqlite/SqliteSaver)) 的 LangGraph 检查点实现。非常适合实验和本地工作流程。需要单独安装。
* `@langchain/langgraph-checkpoint-postgres`：使用Postgres数据库（[⟦T124⟧](https://reference.langchain.com/javascript/langchain-langgraph-checkpoint-postgres/index/PostgresSaver)）的高级检查点，在LangSmith中使用。非常适合在生产中使用。需要单独安装。
* `@langchain/langgraph-checkpoint-mongodb`：由 MongoDB 支持的高级检查点 (`MongoDBSaver`) 和长期内存存储 (`MongoDBStore`)。该商店支持跨线程持久性以及可选的集成向量搜索。非常适合生产使用。需要单独安装。
* `@langchain/langgraph-checkpoint-redis`：使用Redis数据库的高级检查点（`RedisSaver`）。非常适合在生产中使用。需要单独安装。

### 检查点接口

每个检查点都符合[⟦T130⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/BaseCheckpointSaver)接口并实现以下方法：* `.put` - 存储检查点及其配置和元数据。
* `.putWrites` - 存储链接到检查点的中间写入（即[pending writes](#pending-writes)）。
* `.getTuple` - 获取用于给定配置的检查点元组（`thread_id` 和 `checkpoint_id`）。这用于填充 `graph.getState()` 中的 `StateSnapshot`。
* `.list` - 列出与给定配置和过滤条件匹配的检查点。这用于填充`graph.getStateHistory()`中的状态历史记录。通过 `{}`（无 `thread_id`）来列出每个线程的检查点 - 请参阅 [List every thread](#list-every-thread)。

## 构建自定义检查点

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/checkpointers.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。