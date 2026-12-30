<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: Checkpointers | https://docs.langchain.com/oss/python/langgraph/checkpointers -->

# 检查点

LangGraph 检查指针将图状态保存为每一步的检查点，从而实现持久性、人机交互和容错执行。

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

以下功能需要检查点：* **人机交互**：检查点通过允许人类检查、中断和批准图形步骤来促进[human-in-the-loop workflows](/oss/python/langgraph/interrupts)。这些工作流程需要检查点，因为人员必须能够在任何时间点查看图形的状态，并且图形必须能够在人员对状态进行任何更新后恢复执行。有关示例，请参阅[Interrupts](/oss/python/langgraph/interrupts)。
* **内存**：检查点允许交互之间存在["memory"](/oss/python/concepts/memory)。在重复的人际交互（如对话）的情况下，任何后续消息都可以发送到该线程，该线程将保留先前消息的记忆。有关如何使用检查点添加和管理对话内存的信息，请参阅[Add memory](/oss/python/langgraph/add-memory)。
* **时间旅行**：检查点允许["time travel"](/oss/python/langgraph/use-time-travel)，允许用户重放之前的图形执行以查看和/或调试特定的图形步骤。此外，检查点使得可以在任意检查点分叉图状态以探索替代轨迹。
* **容错**：检查点提供容错和错误恢复：如果一个或多个节点在给定的超级步骤中失败，您可以从上一个成功的步骤重新启动图形。- **挂起写入**：当图形节点在给定的[super-step](#super-steps)执行中失败时，LangGraph存储来自在该超级步骤成功完成的任何其他节点的挂起检查点写入。当您从该超级步骤恢复图形执行时，您不会重新运行成功的节点。

## 核心概念

### 话题

线程是分配给检查指针保存的每个检查点的唯一 ID 或线程标识符。它包含[runs](/langsmith/runs)序列的累积状态。当运行执行时，助手底层图的[state](/oss/python/langgraph/graph-api#state)将被持久化到线程中。

当使用检查点调用图形时，您**必须**指定 `thread_id` 作为配置的 `configurable` 部分的一部分：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
{"configurable": {"thread_id": "1"}}
```

可以检索线程的当前和历史状态。要保持状态，必须在执行运行之前创建线程。 LangSmith API 提供了多个用于创建和管理线程及线程状态的端点。更多详情请参阅[API reference](https://reference.langchain.com/python/langsmith/)。

检查点使用`thread_id`作为存储和检索检查点的主键。如果没有它，检查指针就无法在[interrupt](/oss/python/langgraph/interrupts)之后保存状态或恢复执行，因为检查指针使用`thread_id`来加载保存的状态。#### 选择如何继续话题

`thread_id` 标识保存的状态。输入和 `checkpoint_id` 确定调用是否开始新工作、恢复未完成的工作或重播历史记录。单独重用线程 ID 并不意味着恢复执行。

使用检查指针和现有线程，选择适合您目标的调用：

|目标|调用|执行|
| - | - | - |
|提交新的输入 | `graph.invoke(input, config)` |将输入应用于保存的状态并从入口点开始。 |
|出现错误后继续 | `graph.invoke(None, config)` |加载最新的检查点并重试未完成的工作。省略`checkpoint_id`。 |
|回答`interrupt()` | `graph.invoke(Command(resume=answer), config)` |提供中断的返回值。中断的节点再次从头开始。 |
|回放历史 | `graph.invoke(None, snapshot.config)` |使用 `get_state_history()` 的快照并在该检查点之后重新执行节点。 |

新输入不会清除线程。 LangGraph 使用州的[reducers](/oss/python/langgraph/graph-api#reducers) 应用它。使用新的`thread_id`从空状态开始。

当最新的检查点没有未完成的工作时，Resume 返回保存的结果，而不运行节点。有关可运行的示例，请参阅 [resuming interrupts](/oss/python/langgraph/interrupts#resuming-interrupts) 和 [replaying history](/oss/python/langgraph/use-time-travel#replay)。有关包装另一个框架时的入口点恢复规则，请参阅[Functional API overview](/oss/python/langgraph/functional-api#run-and-resume)。

### 检查点线程在特定时间点的状态称为检查点。检查点是每个[super-step](#super-steps)保存的图状态的快照，并由`StateSnapshot`对象表示（有关完整字段参考，请参阅[StateSnapshot fields](#statesnapshot-fields)）。

#### 超级步骤

LangGraph 在每个**超级步骤**边界创建一个检查点。超级步骤是图表的单个“刻度”，其中为该步骤安排的所有节点都执行（可能并行）。对于像 `START -> A -> B -> END` 这样的顺序图，输入、节点 A 和节点 B 都有单独的超级步骤 - 在每个超级步骤之后生成一个检查点。了解超级步边界对于[time travel](/oss/python/langgraph/use-time-travel)很重要，因为您只能从检查点（即超级步边界）恢复执行。除了超步检查点之外，LangGraph还保留**节点（任务）级别**的写入。当超级步骤中的每个节点完成时，其输出将作为链接到正在进行的检查点的任务条目写入检查点的`checkpoint_writes`表。这些按任务写入可以实现[pending writes](#pending-writes)恢复：如果同一超级步骤中的另一个节点发生故障，成功节点的写入已经是持久的，不需要在恢复时重新运行。一旦超级步骤完成，就会提交完整状态快照。

LangGraph 还保留超级步骤中各个节点执行的写入。这些写入存储为任务并用于容错：如果同一超级步骤中的另一个节点发生故障，则在恢复时不需要重新计算成功的节点写入。这些任务写入不是完整的`StateSnapshot`检查点，因此时间旅行从超步边界的完整检查点恢复。

检查点是持久的，可用于稍后恢复线程的状态。

让我们看看调用简单图时保存了哪些检查点，如下所示：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langchain_core.runnables import RunnableConfig
from typing import Annotated
from typing_extensions import TypedDict
from operator import add

class State(TypedDict):
    foo: str
    bar: Annotated[list[str], add]

def node_a(state: State):
    return {"foo": "a", "bar": ["a"]}

def node_b(state: State):
    return {"foo": "b", "bar": ["b"]}


workflow = StateGraph(State)
workflow.add_node(node_a)
workflow.add_node(node_b)
workflow.add_edge(START, "node_a")
workflow.add_edge("node_a", "node_b")
workflow.add_edge("node_b", END)

checkpointer = InMemorySaver()
graph = workflow.compile(checkpointer=checkpointer)

config: RunnableConfig = {"configurable": {"thread_id": "1"}}
graph.invoke({"foo": "", "bar":[]}, config)
```

运行该图后，将恰好有 4 个检查点：* 清空检查点，以[⟦T40⟧](https://reference.langchain.com/python/langgraph/constants/START)作为下一个要执行的节点
* 将用户输入`{'foo': '', 'bar': []}`和`node_a`作为下一个要执行的节点的检查点
* 检查点，以`node_a`、`{'foo': 'a', 'bar': ['a']}`和`node_b`的输出作为下一个要执行的节点
* 检查点具有`node_b``{'foo': 'b', 'bar': ['a', 'b']}`的输出，并且没有要执行的下一个节点

请注意，`bar` 通道值包含来自两个节点的输出，因为此示例具有用于 `bar` 通道的减速器。

#### 检查点命名空间

每个检查点都有一个 `checkpoint_ns` （检查点命名空间）字段，用于标识它属于哪个图或子图：

* **`""`**（空字符串）：检查点属于父（根）图。
* **`"node_name:uuid"`**：检查点属于作为给定节点调用的子图。对于嵌套子图，命名空间使用 `|` 分隔符（例如 `"outer_node:uuid|inner_node:uuid"`）连接。

您可以通过配置从节点内访问检查点名称空间：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain_core.runnables import RunnableConfig

def my_node(state: State, config: RunnableConfig):
    checkpoint_ns = config["configurable"]["checkpoint_ns"]
    # "" for the parent graph, "node_name:uuid" for a subgraph
```

有关使用子图状态和检查点的更多详细信息，请参阅[Subgraphs](/oss/python/langgraph/use-subgraphs)。

## 获取并更新状态

### 获取状态与保存的图形状态交互时，您**必须**指定[thread identifier](#threads)。您可以通过调用 `graph.get_state(config)` 查看图表的*最新*状态。这将返回一个 `StateSnapshot` 对象，该对象对应于与配置中提供的线程 ID 关联的最新检查点或与线程的检查点 ID 关联的检查点（如果提供）。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# get the latest state snapshot
config = {"configurable": {"thread_id": "1"}}
graph.get_state(config)

# get a state snapshot for a specific checkpoint_id
config = {"configurable": {"thread_id": "1", "checkpoint_id": "1ef663ba-28fe-6528-8002-5a559208592c"}}
graph.get_state(config)
```

在此示例中，`get_state`的输出将如下所示：

```
StateSnapshot(
    values={'foo': 'b', 'bar': ['a', 'b']},
    next=(),
    config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28fe-6528-8002-5a559208592c'}},
    metadata={'source': 'loop', 'step': 2, 'parents': {}},
    created_at='2024-08-29T19:19:38.821749+00:00',
    parent_config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28f9-6ec4-8001-31981c2c39f8'}},
    tasks=()
)
```

#### 状态快照字段

|领域|类型 |描述 |
| - | - | - |
| `values` | `dict` |该检查点的状态通道值。 |
| `next` | `tuple[str, ...]` |接下来要执行的节点名称。空`()`表示图是完整的。 |
| `config` | `dict` |包含 `thread_id`、`checkpoint_ns` 和 `checkpoint_id`。 |
| `metadata` | `dict` |执行元数据。包含 `source`（`"input"`、`"loop"`、`"update"` 或 `"fork"`）、`step`（超级步计数器）和 `parents`（父检查点的 ID，以检查点命名空间为键）。 |
| `created_at` | `str` |创建此检查点时的 ISO 8601 时间戳。 |
| `parent_config` | `dict \| None` |前一个检查点的配置。 `None`为第一个检查站。 |
| `tasks` | `tuple[PregelTask, ...]` |此步骤要执行的任务。每个任务都有`id`、`name`、`error`、`interrupts`，以及可选的`state`（子图快照，当使用`subgraphs=True`时）。 |### 获取状态历史记录

您可以通过调用 [⟦T90⟧](https://reference.langchain.com/python/langgraph/graphs/#langgraph.graph.state.CompiledStateGraph.get_state_history) 获取给定线程的图形执行的完整历史记录。这将返回与配置中提供的线程 ID 关联的 `StateSnapshot` 对象列表。重要的是，检查点将按时间顺序排序，最近的检查点/`StateSnapshot`是列表中的第一个。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
config = {"configurable": {"thread_id": "1"}}
list(graph.get_state_history(config))
```

在此示例中，[⟦T93⟧](https://reference.langchain.com/python/langgraph/graphs/#langgraph.graph.state.CompiledStateGraph.get_state_history)的输出将如下所示：

```
[
    StateSnapshot(
        values={'foo': 'b', 'bar': ['a', 'b']},
        next=(),
        config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28fe-6528-8002-5a559208592c'}},
        metadata={'source': 'loop', 'step': 2, 'parents': {}},
        created_at='2024-08-29T19:19:38.821749+00:00',
        parent_config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28f9-6ec4-8001-31981c2c39f8'}},
        tasks=(),
    ),
    StateSnapshot(
        values={'foo': 'a', 'bar': ['a']},
        next=('node_b',),
        config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28f9-6ec4-8001-31981c2c39f8'}},
        metadata={'source': 'loop', 'step': 1, 'parents': {}},
        created_at='2024-08-29T19:19:38.819946+00:00',
        parent_config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28f4-6b4a-8000-ca575a13d36a'}},
        tasks=(PregelTask(id='6fb7314f-f114-5413-a1f3-d37dfe98ff44', name='node_b', error=None, interrupts=()),),
    ),
    StateSnapshot(
        values={'foo': '', 'bar': []},
        next=('node_a',),
        config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28f4-6b4a-8000-ca575a13d36a'}},
        metadata={'source': 'loop', 'step': 0, 'parents': {}},
        created_at='2024-08-29T19:19:38.817813+00:00',
        parent_config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28f0-6c66-bfff-6723431e8481'}},
        tasks=(PregelTask(id='f1b14528-5ee5-579c-949b-23ef9bfbed58', name='node_a', error=None, interrupts=()),),
    ),
    StateSnapshot(
        values={'bar': []},
        next=('__start__',),
        config={'configurable': {'thread_id': '1', 'checkpoint_ns': '', 'checkpoint_id': '1ef663ba-28f0-6c66-bfff-6723431e8481'}},
        metadata={'source': 'input', 'step': -1, 'parents': {}},
        created_at='2024-08-29T19:19:38.816205+00:00',
        parent_config=None,
        tasks=(PregelTask(id='6d27aa2e-d72b-5504-a36f-8620e54a76dd', name='__start__', error=None, interrupts=()),),
    )
]
```

![State](https://mintcdn.com/langchain-5e9cc07a/-_xGPoyjhyiDWTPJ/oss/images/get_state.jpg?fit=max\&auto=format\&n=-_xGPoyjhyiDWTPJ\&q=85\&s=38ffff52be4d8806b287836295a3c058)

#### 查找特定检查点

您可以过滤状态历史记录以查找符合特定条件的检查点：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
history = list(graph.get_state_history(config))

# Find the checkpoint before a specific node executed
before_node_b = next(s for s in history if s.next == ("node_b",))

# Find a checkpoint by step number
step_2 = next(s for s in history if s.metadata["step"] == 2)

# Find checkpoints created by update_state
forks = [s for s in history if s.metadata["source"] == "update"]

# Find the checkpoint where an interrupt occurred
interrupted = next(
    s for s in history
    if s.tasks and any(t.interrupts for t in s.tasks)
)
```

#### 列出每个线程

要查看检查点保存状态的每个线程，例如构建管理或调试视图，请在列出检查点时省略 `thread_id`：

`graph.get_state_history(config)` 需要 `config` 中的 `thread_id`，并且仅返回一个线程的历史记录。在传递给 `compile` 的同一个检查指针上调用 `.list`，并使用 `config=None`：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# config=None returns checkpoints across every thread
for checkpoint_tuple in checkpointer.list(None):
    print(checkpoint_tuple.config["configurable"]["thread_id"])
```

通过`None`，而不是`{}`。 [⟦T103⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.sqlite.SqliteSaver) 将任何非 `None` 配置视为线程过滤器，并在缺少 `thread_id` 时引发。对于异步图，请使用 `.alist(None)` 代替。这适用于 [⟦T107⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.memory.InMemorySaver)、[⟦T108⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.sqlite.SqliteSaver) 和 [⟦T109⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.postgres.PostgresSaver)。 `.list` 仍然为每个检查点返回一行，而不是每个线程，因此您自己按 `thread_id` 分组以构建线程列表。

### 重播重放从先前的检查点重新执行步骤。使用先前的 `checkpoint_id` 调用图表以在该检查点之后重新运行节点。检查点之前的节点将被跳过（它们的结果已保存）。检查点之后的节点重新执行，包括任何 LLM 调用、API 请求或[interrupts](/oss/python/langgraph/interrupts)——这些在重放期间总是重新触发。

有关重放过去执行的完整详细信息和代码示例，请参阅[Time travel](/oss/python/langgraph/use-time-travel)。

![Replay](https://mintcdn.com/langchain-5e9cc07a/dL5Sn6Cmy9pwtY0V/oss/images/re_play.png?fit=max\&auto=format\&n=dL5Sn6Cmy9pwtY0V\&q=85\&s=d7b34b85c106e55d181ae1f4afb50251)

### 更新状态

您可以使用[⟦T113⟧](https://reference.langchain.com/python/langgraph/graphs/#langgraph.graph.state.CompiledStateGraph.update_state)编辑图形状态。这将创建一个具有更新值的新检查点 - 它不会修改原始检查点。更新被视为与节点更新相同：值在定义时通过 [reducer](/oss/python/langgraph/graph-api#reducers) 函数传递，因此具有减速器的通道*累积*值而不是覆盖它们。

您可以选择指定 `as_node` 来控制更新被视为来自哪个节点，这会影响下一个执行的节点。详情请参见[Time travel: ⟦T115⟧](/oss/python/langgraph/use-time-travel#from-a-specific-node)。

![Update](https://mintcdn.com/langchain-5e9cc07a/-_xGPoyjhyiDWTPJ/oss/images/checkpoints_full_story.jpg?fit=max\&auto=format\&n=-_xGPoyjhyiDWTPJ\&q=85\&s=a52016b2c44b57bd395d6e1eac47aa36)

## 耐久性模式

LangGraph 支持三种持久模式，让您平衡性能和数据一致性。您可以在调用任何图形执行方法时指定持久性模式：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph.stream(
    {"input": "test"},
    durability="sync"
)
```

耐用性模式（从最不耐用到最耐用）如下：* `"exit"`：LangGraph 仅在图形执行成功退出、出现错误或由于人机循环中断时才保留更改。这为长时间运行的图形提供了最佳性能，但意味着不会保存中间状态，因此您无法从执行中的系统故障（例如进程崩溃）中恢复。

* `"async"`：LangGraph 在执行下一步时异步保留更改。这提供了良好的性能和耐用性，但存在一个小风险，即如果进程在执行过程中崩溃，LangGraph不会写入检查点。

* `"sync"`：LangGraph在下一步开始之前同步保存更改。这确保了LangGraph在继续执行之前写入每个检查点，以一些性能开销为代价提供高持久性。

### 新线程上的第一个持久检查点

对于新线程，持久模式还确定在第一个用户节点执行之前提交哪些检查点。内部`__start__`超级步首先运行；步骤 `0` 是在该超级步骤之后写入的循环检查点。

* `"exit"`：在运行结束之前不存在检查点。运行期间的崩溃不会留下线程的记录。* `"async"`：LangGraph在第一个用户节点执行之前开始写入输入检查点，但不等待写入完成。第一个用户节点可以在提交任何检查点之前运行。

* `"sync"`：LangGraph在第一个用户节点执行之前提交输入检查点（步骤`-1`）和步骤`0`检查点。

> [!警告]
>
> 在每种模式下，第一个检查点变得持久之前的崩溃会使线程与从未调用过的线程无法区分：`get_tuple()`在两种情况下都返回`None`，并且`invoke(None, config)`引发`EmptyInputError`。如果您需要区分“从未接受”和“已接受但丢失”，请在检查点之外记录入场情况，例如，在致电 `invoke` 之前将发件箱行提交到您自己的商店。

## 优化检查点存储

默认情况下，LangGraph检查点在每个超级步骤写入每个状态通道的完整值。对于具有大量累积的长时间运行的线程（例如多轮对话），这可能会随着时间的推移产生显着的存储增长。[⟦T131⟧](https://reference.langchain.com/python/langgraph/channels/delta/DeltaChannel) 仅存储增量增量而不是完整的累加值，从而大大减少了大量追加通道的检查点大小。有关使用情况以及存储与延迟的权衡，请参阅[DeltaChannel](/oss/python/langgraph/pregel#deltachannel)。

> [!警告]
>
> `DeltaChannel` 需要 `langgraph>=1.2`，目前处于测试阶段。 API 可能会在未来版本中发生变化。

## 检查点库

在底层，检查点由符合 [⟦T134⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.base.BaseCheckpointSaver) 接口的检查点对象提供支持。 LangGraph 提供了多种检查点实现，全部通过独立的可安装库实现。

> [!注意]
>
> 请参阅 [checkpointer integrations](/oss/python/integrations/checkpointers/index) 了解可用的提供商。* `langgraph-checkpoint`：检查点保存器（[⟦T136⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.base.BaseCheckpointSaver)）和序列化/反序列化接口（[⟦T137⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.base.SerializerProtocol)）的基本接口。包括用于实验的内存检查指针实现 ([⟦T138⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.memory.InMemorySaver))。 LangGraph 附带`langgraph-checkpoint`。
* `langgraph-checkpoint-sqlite`：使用 SQLite 数据库 ([⟦T141⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.sqlite.SqliteSaver) / [⟦T142⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.sqlite.aio.AsyncSqliteSaver)) 的LangGraph 检查点实现。非常适合实验和本地工作流程。需要单独安装。
* `langgraph-checkpoint-postgres`：使用Postgres数据库的高级检查点（[⟦T144⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.postgres.PostgresSaver) / [⟦T145⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.postgres.aio.AsyncPostgresSaver)），在LangSmith中使用。非常适合在生产中使用。需要单独安装。
* `langgraph-checkpoint-mongodb`：使用 MongoDB 的高级检查点（`MongoDBSaver` / `AsyncMongoDBSaver`）。非常适合在生产中使用。需要单独安装。
* `langchain-azure-cosmosdb`：使用 Azure Cosmos DB for NoSQL 的 LangGraph 检查点实现 ([⟦T150⟧](https://reference.langchain.com/python/langchain-azure-cosmosdb/) / [⟦T151⟧](https://reference.langchain.com/python/langchain-azure-cosmosdb/))。非常适合在 Azure 生产中使用。支持同步和异步操作，并具有 Microsoft Entra ID 身份验证。需要单独安装。

### 检查点接口

每个检查点都符合[⟦T152⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.base.BaseCheckpointSaver)接口并实现以下方法：* `.put` - 存储检查点及其配置和元数据。
* `.put_writes` - 存储链接到检查点的中间写入（即[pending writes](#pending-writes)）。
* `.get_tuple` - 获取用于给定配置的检查点元组（`thread_id` 和 `checkpoint_id`）。这用于填充`graph.get_state()`中的`StateSnapshot`。
* `.list` - 列出与给定配置和过滤条件匹配的检查点。这用于填充`graph.get_state_history()`中的状态历史记录。通过 `config=None` 列出每个线程的检查点。参见[List every thread](#list-every-thread)。

如果检查指针与异步图执行一起使用（即通过`.ainvoke`、`.astream`、`.abatch`执行图），则将使用上述方法的异步版本（`.aput`、`.aput_writes`、`.aget_tuple`、`.alist`）。

> [!注意]
>
> 要异步运行图形，您可以使用 [⟦T170⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.memory.InMemorySaver) 或 Sqlite/Postgres 检查点的异步版本 - [⟦T171⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.sqlite.aio.AsyncSqliteSaver) / [⟦T172⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.postgres.aio.AsyncPostgresSaver) 检查点。

### 序列化器

当检查指针保存图状态时，它们需要序列化状态中的通道值。这是使用序列化器对象完成的。

`langgraph_checkpoint` 定义了 [protocol](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.base.SerializerProtocol) 用于实现序列化器，提供了处理各种类型的默认实现 ([⟦T174⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.jsonplus.JsonPlusSerializer))，包括 LangChain 和 LangGraph 原语、日期时间、枚举等。#### 使用 `pickle` 进行序列化

默认序列化器[⟦T176⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.jsonplus.JsonPlusSerializer)在底层使用ormsgpack和JSON，这并不适合所有类型的对象。

如果您想对 msgpack 编码器当前不支持的对象（例如 Pandas 数据帧）回退到 pickle，
您可以使用 [⟦T178⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.jsonplus.JsonPlusSerializer) 的 `pickle_fallback` 参数：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.checkpoint.serde.jsonplus import JsonPlusSerializer

# ... Define the graph ...
graph.compile(
    checkpointer=InMemorySaver(serde=JsonPlusSerializer(pickle_fallback=True))
)
```

#### 加密

检查点可以选择加密所有持久状态。要启用此功能，请将 [⟦T179⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.encrypted.EncryptedSerializer) 的实例传递给任何 [⟦T181⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.base.BaseCheckpointSaver) 实现的 `serde` 参数。创建加密序列化器的最简单方法是通过 [⟦T182⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.encrypted.EncryptedSerializer.from_pycryptodome_aes)，它从 `LANGGRAPH_AES_KEY` 环境变量中读取 AES 密钥（或接受 `key` 参数）：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import sqlite3

from langgraph.checkpoint.serde.encrypted import EncryptedSerializer
from langgraph.checkpoint.sqlite import SqliteSaver

serde = EncryptedSerializer.from_pycryptodome_aes()  # reads LANGGRAPH_AES_KEY
checkpointer = SqliteSaver(sqlite3.connect("checkpoint.db"), serde=serde)
```

`PostgresSaver.from_conn_string` 不接受 `serde` 参数。要加密 Postgres 检查指针，请自行打开连接并将序列化器传递给构造函数：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.checkpoint.postgres import PostgresSaver
from langgraph.checkpoint.serde.encrypted import EncryptedSerializer
from psycopg import Connection
from psycopg.rows import dict_row

serde = EncryptedSerializer.from_pycryptodome_aes()

with Connection.connect(
    "postgresql://...",
    autocommit=True,
    prepare_threshold=0,
    row_factory=dict_row,
) as conn:
    checkpointer = PostgresSaver(conn, serde=serde)
    checkpointer.setup()
```

在LangSmith上运行时，只要存在`LANGGRAPH_AES_KEY`，就会自动启用加密，因此您只需提供环境变量即可。通过实现[⟦T188⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.base.CipherProtocol)并将其提供给[⟦T189⟧](https://reference.langchain.com/python/langgraph/checkpoints/#langgraph.checkpoint.serde.encrypted.EncryptedSerializer)，可以使用其他加密方案。

## 构建自定义检查点> [!提示]
>
> 使用 [conformance test suite](#testing-with-the-conformance-suite) 构建时验证您的实现。它涵盖了所有五种基本方法和扩展功能，包括增量通道。发货前在 CI 中运行它。

本节介绍从头开始为自定义存储后端实现`BaseCheckpointSaver`。如果您已经有一个可用的检查点并且只需要添加增量通道支持，请跳转到[Delta channel support](#delta-channel-support)。

### 概述

LangGraph的持久层构建在两个存储抽象之上：

* **检查点表** — 每个超级步一行；存储序列化图状态（`channel_values`、`channel_versions`、`versions_seen`）并链接到其父检查点。
* **写表** — 超级步中每个节点输出一行；存储链接到检查点的 `(task_id, channel, value)` 元组。

您的检查点管理两个表。 `put` 写入检查点行； `put_writes` 写入节点输出行； `get_tuple` 将两者读回`CheckpointTuple`。

### 基础合约

子类`BaseCheckpointSaver`并实现这五个方法。所有这些都是必需的 - 缺少基本方法会在运行时引发 `NotImplementedError`。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from collections.abc import AsyncIterator, Iterator, Sequence
from typing import Any
from langchain_core.runnables import RunnableConfig
from langgraph.checkpoint.base import (
    BaseCheckpointSaver,
    ChannelVersions,
    Checkpoint,
    CheckpointMetadata,
    CheckpointTuple,
)

class MyCheckpointer(BaseCheckpointSaver):
    async def aput(
        self,
        config: RunnableConfig,
        checkpoint: Checkpoint,
        metadata: CheckpointMetadata,
        new_versions: ChannelVersions,
    ) -> RunnableConfig:
        ...

    async def aput_writes(
        self,
        config: RunnableConfig,
        writes: Sequence[tuple[str, Any]],
        task_id: str,
        task_path: str = "",
    ) -> None:
        ...

    async def aget_tuple(self, config: RunnableConfig) -> CheckpointTuple | None:
        ...

    async def alist(
        self,
        config: RunnableConfig | None,
        *,
        filter: dict[str, Any] | None = None,
        before: RunnableConfig | None = None,
        limit: int | None = None,
    ) -> AsyncIterator[CheckpointTuple]:
        ...
        yield  # make this an async generator

    async def adelete_thread(self, thread_id: str) -> None:
        ...
```

#### put / aput

存储一行检查点。使用存储的`checkpoint_id`返回更新的配置。

关键要求：* 使用`self.serde.dumps_typed(checkpoint)`序列化检查点——这可以处理所有LangGraph原生类型，包括增量通道使用的`_DeltaSnapshot` blob。
* 完整存储`metadata` — 不要删除未知的密钥。 LangGraph 在次要版本中添加了新的元数据字段（例如用于增量通道的`counters_since_delta_snapshot`）；默默地丢弃它们会破坏功能。
* 将`config["configurable"].get("checkpoint_id")`存储为父检查点ID，以便`get_tuple`可以填充`parent_config`。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async def aput(self, config, checkpoint, metadata, new_versions):
    thread_id = config["configurable"]["thread_id"]
    checkpoint_ns = config["configurable"]["checkpoint_ns"]
    checkpoint_id = checkpoint["id"]
    parent_id = config["configurable"].get("checkpoint_id")

    type_, blob = self.serde.dumps_typed(checkpoint)
    serialized_metadata = self.serde.dumps_typed(metadata)

    await self.db.execute(
        "INSERT INTO checkpoints (...) VALUES (...)",
        thread_id, checkpoint_ns, checkpoint_id, parent_id,
        type_, blob, *serialized_metadata,
    )
    return {
        "configurable": {
            "thread_id": thread_id,
            "checkpoint_ns": checkpoint_ns,
            "checkpoint_id": checkpoint_id,
        }
    }
```

#### put_writes / aput_writes

存储当前超级步内单个任务的节点输出行。这些行通过 `(thread_id, checkpoint_ns, checkpoint_id)` 链接到检查点。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async def aput_writes(self, config, writes, task_id, task_path=""):
    thread_id = config["configurable"]["thread_id"]
    checkpoint_ns = config["configurable"]["checkpoint_ns"]
    checkpoint_id = config["configurable"]["checkpoint_id"]

    rows = []
    for idx, (channel, value) in enumerate(writes):
        type_, blob = self.serde.dumps_typed(value)
        final_idx = WRITES_IDX_MAP.get(channel, idx)
        rows.append((thread_id, checkpoint_ns, checkpoint_id,
                      task_id, task_path, final_idx, channel, type_, blob))

    await self.db.executemany("INSERT INTO writes (...) VALUES (...)", rows)
```

从 `langgraph.checkpoint.base` 导入 `WRITES_IDX_MAP`。它将特殊通道（`__error__`、`__interrupt__`等）映射到保留的负索引，这样它们就不会与常规写入索引发生冲突。

#### get_tuple / aget_tuple

检索检查点。配置可能包含：

* **否 `checkpoint_id`** — 返回线程+命名空间的最新检查点。
* **特定的 `checkpoint_id`** — 返回确切的检查点。

**两条路径都必须正确工作。** Specific-id 路径用于时间旅行，并且至关重要的是，用于每次图调用时的增量通道状态重建（请参阅[Delta channel support](#delta-channel-support)）。损坏的特定 ​​ID 查找会默默地破坏增量通道状态。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async def aget_tuple(self, config):
    thread_id = config["configurable"]["thread_id"]
    checkpoint_ns = config["configurable"].get("checkpoint_ns", "")
    checkpoint_id = config["configurable"].get("checkpoint_id")

    if checkpoint_id:
        row = await self.db.fetchone(
            "SELECT * FROM checkpoints "
            "WHERE thread_id=? AND checkpoint_ns=? AND checkpoint_id=?",
            thread_id, checkpoint_ns, checkpoint_id,
        )
    else:
        row = await self.db.fetchone(
            "SELECT * FROM checkpoints "
            "WHERE thread_id=? AND checkpoint_ns=? "
            "ORDER BY checkpoint_id DESC LIMIT 1",
            thread_id, checkpoint_ns,
        )

    if row is None:
        return None

    writes = await self.db.fetchall(
        "SELECT task_id, channel, type, value FROM writes "
        "WHERE thread_id=? AND checkpoint_ns=? AND checkpoint_id=? "
        "ORDER BY task_id, idx",
        thread_id, checkpoint_ns, row["checkpoint_id"],
    )
    pending_writes = [
        (w["task_id"], w["channel"], self.serde.loads_typed((w["type"], w["value"])))
        for w in writes
    ]

    checkpoint = self.serde.loads_typed((row["type"], row["blob"]))
    metadata = self.serde.loads_typed((row["metadata_type"], row["metadata"]))

    parent_config = None
    if row["parent_checkpoint_id"]:
        parent_config = {
            "configurable": {
                "thread_id": thread_id,
                "checkpoint_ns": checkpoint_ns,
                "checkpoint_id": row["parent_checkpoint_id"],
            }
        }

    return CheckpointTuple(
        config={
            "configurable": {
                "thread_id": thread_id,
                "checkpoint_ns": checkpoint_ns,
                "checkpoint_id": row["checkpoint_id"],
            }
        },
        checkpoint=checkpoint,
        metadata=metadata,
        parent_config=parent_config,
        pending_writes=pending_writes,
    )
```> [!警告]
>
> **行键/索引设计对于特定 id 查找很重要。** 如果您的存储使用不嵌入 `checkpoint_id` 的时间排序键（例如，反向时间戳），则无法通过 id 直接读取行。您必须在行键中编码 `checkpoint_id`，或者构建二级索引。每次查找时使用值过滤器的扫描都有效，但无法扩展。

#### 列表/列表

返回线程的检查点，最新的在前。尊重`before`（仅返回早于该配置的`checkpoint_id`的检查点）和`limit`。

#### 删除线程 / adelete_thread

删除线程的所有检查点和写入。检查点行和写入行都必须删除。

###行键/索引设计

如何存储和索引检查点直接影响正确性和性能。

**推荐架构 (SQL)：**

```sql theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
CREATE TABLE checkpoints (
    thread_id          TEXT NOT NULL,
    checkpoint_ns      TEXT NOT NULL DEFAULT '',
    checkpoint_id      TEXT NOT NULL,   -- ULID, lexicographically sortable newest-last
    parent_checkpoint_id TEXT,
    type               TEXT,
    checkpoint         BYTEA,
    metadata           JSONB,
    PRIMARY KEY (thread_id, checkpoint_ns, checkpoint_id)
);

CREATE TABLE writes (
    thread_id     TEXT NOT NULL,
    checkpoint_ns TEXT NOT NULL DEFAULT '',
    checkpoint_id TEXT NOT NULL,
    task_id       TEXT NOT NULL,
    task_path     TEXT NOT NULL DEFAULT '',
    idx           INTEGER NOT NULL,
    channel       TEXT NOT NULL,
    type          TEXT,
    value         BYTEA,
    PRIMARY KEY (thread_id, checkpoint_ns, checkpoint_id, task_id, task_path, idx)
);
```

因为 `checkpoint_id` 是一个 ULID，所以它按字典顺序排序 — 值越大越新。 “获取最新”是`ORDER BY checkpoint_id DESC LIMIT 1`； “get by id”是对主键的相等查找。

**对于非 SQL 存储：**同样的原则适用。无论您使用什么密钥方案，通过 `(thread_id, checkpoint_ns, checkpoint_id)` 直接查找都必须是 O(1) 或接近它。避免这样的设计：通过 id 查找检查点的唯一方法是扫描线程的所有行。### 序列化

始终使用`self.serde`（继承自`BaseCheckpointSaver`，默认为`JsonPlusSerializer`）进行检查点、写入和元数据。不要直接将 `pickle` 用于元数据 - 它可以工作，但 `JsonPlusSerializer` 会生成人类可读的输出并更好地处理版本控制。

`JsonPlusSerializer` 自动处理所有 LangGraph 原生类型：

* `_DeltaSnapshot` — 增量通道使用的哨兵 blob（msgpack 扩展代码 7）
* Pydantic v2 模型、数据类、numpy 数组、日期时间、枚举等

如果您编写自定义序列化程序，请确保它可以从 `langgraph.checkpoint.serde.types` 往返 `_DeltaSnapshot`。

### 扩展功能

这些方法是可选的，但可以解锁其他代理服务器功能。如果您的存储后端可以有效地支持它们，请实施它们。

|方法|它能实现什么 |
| - | - |
| `adelete_for_runs` |回滚多任务策略|
| `acopy_thread` |高效的线程分叉 |
| `aprune` |线程历史修剪|
| `aget_delta_channel_history` |高效的增量通道状态重建（见下文）|

代理服务器会自动检测您的检查点在启动时实现的功能并激活相应的功能。

### 达美渠道支持> [!注意]
>
> **DeltaChannel 处于测试阶段。** 当设计稳定时，API 和磁盘上的表示可能会发生变化。

`DeltaChannel` 是一个减速器通道，仅在检查点 blob 中存储哨兵 (`MISSING`)，而不是完整的通道值。状态是通过减速器重放祖先写入来重建的。对于像 `messages` 这样随时间累积的通道，这使得检查点 blob 每步的复杂度为 O(1)，而不是 O(N)。

#### 运行时需要什么

当加载`channel_values`中不存在增量通道的检查点时，LangGraph调用`saver.get_delta_channel_history(config=config, channels=[...])`。对于每个通道，这将返回：

* **`writes`** — 所有写入到祖先链中的该通道，最旧的在前，直到最近的快照。
* **`seed`** (可选) — 在最近的祖先处存储的 `_DeltaSnapshot` blob；如果步行到达根部而没有找到快照，则不存在。

然后，运行时调用 `channel.from_checkpoint(seed)` 和 `channel.replay_writes(writes)` 来重建实时值。

#### 默认实现

`BaseCheckpointSaver` 提供了默认的 `get_delta_channel_history`，可与任何正确的 `get_tuple` 实现一起使用：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# Simplified from BaseCheckpointSaver
def get_delta_channel_history(self, *, config, channels):
    target = self.get_tuple(config)          # load the head checkpoint
    cursor = target.parent_config            # walk from its parent
    collected = {ch: [] for ch in channels}
    seed = {}
    remaining = set(channels)

    while cursor and remaining:
        tup = self.get_tuple(cursor)         # ← requires correct by-id lookup
        if tup is None:
            break
        for write in reversed(tup.pending_writes or []):
            if write[1] in remaining:
                collected[write[1]].append(write)
        for ch in list(remaining):
            if ch in tup.checkpoint["channel_values"]:
                seed[ch] = tup.checkpoint["channel_values"][ch]
                remaining.discard(ch)
        cursor = tup.parent_config

    return {
        ch: {"writes": list(reversed(collected[ch])), **({"seed": seed[ch]} if ch in seed else {})}
        for ch in channels
    }
```**关键依赖项：** `get_tuple(cursor)` 始终使用特定的 `checkpoint_id`（父级 ID）进行调用。如果该查找返回 `None`，则步行会立即停止，并且每个增量通道都会默默地重建为空，没有错误。这就是为什么`get_tuple`中的特定ID路径必须正确。

#### 性能覆盖

默认的 walk 对每个祖先检查点发出一次 `get_tuple` 调用。对于具有良好查询支持的后端，覆盖`get_delta_channel_history`（及其异步双胞胎）以检索祖先链并写入两个查询：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async def aget_delta_channel_history(self, *, config, channels):
    if not channels:
        return {}

    thread_id = config["configurable"]["thread_id"]
    checkpoint_ns = config["configurable"].get("checkpoint_ns", "")
    checkpoint_id = config["configurable"]["checkpoint_id"]

    # Stage 1: stream ancestors newest-first until every channel has a seed
    ancestors = await self.db.fetchall(
        "SELECT checkpoint_id, parent_checkpoint_id, type, checkpoint "
        "FROM checkpoints "
        "WHERE thread_id=? AND checkpoint_ns=? AND checkpoint_id < ? "
        "ORDER BY checkpoint_id DESC",
        thread_id, checkpoint_ns, checkpoint_id,
    )

    chain_by_ch: dict[str, list[str]] = {ch: [] for ch in channels}
    seed_by_ch: dict[str, Any] = {}
    remaining = set(channels)
    cur_id = config["configurable"]["checkpoint_id"]

    for row in ancestors:
        if not remaining:
            break
        parent_id = row["parent_checkpoint_id"]
        ckpt = self.serde.loads_typed((row["type"], row["checkpoint"]))
        cv = ckpt.get("channel_values") or {}
        for ch in list(remaining):
            chain_by_ch[ch].append(row["checkpoint_id"])
            if ch in cv:
                seed_by_ch[ch] = cv[ch]
                remaining.discard(ch)
        cur_id = parent_id

    # Stage 2: fetch writes for each channel's ancestor chain in one query
    result: dict[str, DeltaChannelHistory] = {}
    for ch in channels:
        chain = chain_by_ch[ch]
        if not chain:
            entry: DeltaChannelHistory = {"writes": []}
            if ch in seed_by_ch:
                entry["seed"] = seed_by_ch[ch]
            result[ch] = entry
            continue

        write_rows = await self.db.fetchall(
            f"SELECT checkpoint_id, task_id, idx, type, value FROM writes "
            f"WHERE thread_id=? AND checkpoint_ns=? AND channel=? "
            f"AND checkpoint_id IN ({','.join('?' * len(chain))})"
            f"ORDER BY checkpoint_id, task_id, idx",
            thread_id, checkpoint_ns, ch, *chain,
        )
        writes_by_cid: dict[str, list[PendingWrite]] = {}
        for row in write_rows:
            cid = row["checkpoint_id"]
            value = self.serde.loads_typed((row["type"], row["value"]))
            writes_by_cid.setdefault(cid, []).append((row["task_id"], ch, value))

        # chain is newest-first; iterate oldest-first to get correct replay order
        collected: list[PendingWrite] = []
        for cid in reversed(chain):
            collected.extend(writes_by_cid.get(cid, []))

        entry = {"writes": collected}
        if ch in seed_by_ch:
            entry["seed"] = seed_by_ch[ch]
        result[ch] = entry

    return result
```

#### 使用 Delta 通道进行修剪

`DeltaChannel` 状态不是独立于单个检查点的——它依赖于返回最近的 `_DeltaSnapshot` 的祖先写链。如果您实现`prune`或`delete_for_runs`，则不得删除幸存检查点的增量通道所依赖的写入行。

安全选项：1. **修剪前遍历** — 对于您打算保留的每个检查点，遍历其祖先链并将所有写入行标记为最近的 `_DeltaSnapshot` 为不可删除。
2. **在修剪之前强制创建快照** — 在您保留的检查点上重写 `channel_values[ch] = _DeltaSnapshot(reconstructed_value)`，然后自由删除祖先。
3. **跳过增量通道线程的修剪** - 如果您还不需要修剪，这是最安全的短期选项。

#### 使用增量通道复制线程

实现`copy_thread`时，复制完整的祖先链——而不仅仅是头部检查点。对于每个增量通道，目标线程必须具有至少返回一个 `_DeltaSnapshot` 的写入行，否则这些通道将在复制后重建为空。

### 使用一致性套件进行测试

`langgraph-checkpoint-conformance` 根据完整合约验证您的实施，包括 Delta 通道历史记录：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install langgraph-checkpoint-conformance
```

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import asyncio
from langgraph.checkpoint.conformance import checkpointer_test, validate

@checkpointer_test(name="MyCheckpointer")
async def my_checkpointer():
    async with MyCheckpointer.create() as saver:
        yield saver

async def main():
    report = await validate(my_checkpointer)
    report.print_report()
    # Fails the process if any base capability is missing or broken
    if not report.passed_all_base():
        raise RuntimeError("Checkpointer failed conformance suite")

asyncio.run(main())
```

该套件自动检测您的检查点实现了哪些扩展功能（包括`aget_delta_channel_history`）并为每个功能运行相关测试。在发货前将其作为 CI 的一部分运行。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/checkpointers.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。