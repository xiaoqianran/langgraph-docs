<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: LangGraph v1 migration guide | https://docs.langchain.com/oss/python/migrate/langgraph-v1 -->

# LangGraph v1 迁移指南

将代码库迁移到 LangGraph v1。

将此代码库迁移到LangGraph v1（需要`langgraph>=1.0.0`、`langchain>=1.0.0`、`langchain-core>=1.0.0`）。

主要变化：

1. **升级包**：运行`pip install -U langgraph langchain langchain-core`（或`uv add langgraph langchain langchain-core`）。安装 `langchain` 以便 `from langchain.agents import create_agent` 解决。
2. **`create_react_agent`→`create_agent`**：将所有`from langgraph.prebuilt import create_react_agent`替换为`from langchain.agents import create_agent`。更新调用站点：`create_agent(model, tools, system_prompt=...)`而不是`create_react_agent(model, tools, prompt=...)`。
3. **Supervisors**：如果代码库使用`langgraph-supervisor`中的`create_supervisor`，则在迁移代理后遵循[https://docs.langchain.com/oss/python/migrate/langgraph-supervisor.md](https://docs.langchain.com/oss/python/migrate/langgraph-supervisor.md)。单独更换 `create_react_agent` 不会更新监控器接线。
4. **删除已弃用的状态类型**：用 `langchain.agents.AgentState` 替换 `AgentState`、`AgentStatePydantic`、`AgentStateWithStructuredResponse` 和 `AgentStateWithStructuredResponsePydantic`（全部来自 `langgraph.prebuilt`）。
5. **人机交互**：将`HumanInterruptConfig`、`ActionRequest`和`HumanInterrupt`（来自`langgraph.types`或`langgraph.prebuilt`）替换为`langchain.agents.middleware.human_in_the_loop.InterruptOnConfig`和`HITLRequest`。
6. **`ValidationNode`**：删除它。 `create_agent` 自动验证工具输入。
7. **`MessageGraph`**：使用`messages`键替换为`StateGraph`，或直接使用`create_agent`。
8. **LangGraph v1 在其他方面向后兼容**：基于自定义 `StateGraph` 的图表、检查点、`interrupt()`、`Command`、`Send` 和 `MemorySaver` 都将继续保持不变。在代码库中搜索来自 `langgraph.prebuilt`（`create_react_agent`、`AgentState`、`AgentStatePydantic`、`AgentStateWithStructuredResponse`、`HumanInterruptConfig`、`ActionRequest`、`HumanInterrupt`、`ValidationNode`、`MessageGraph`）的所有导入对于 `create_supervisor` / `langgraph_supervisor`，然后应用必要的更改。标记任何无法自动迁移的内容。

本指南概述了 LangGraph v1 中的更改以及如何从以前的版本迁移。有关更改的高级概述，请参阅 [what's new](/oss/python/releases/langgraph-v1) 页面。

升级：

```bash pip theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pip install -U langgraph langchain langchain-core
```

```bash uv theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
uv add langgraph langchain langchain-core
```

迁移到 [⟦T57⟧](https://reference.langchain.com/python/langchain/agents/factory/create_agent) 时安装 `langchain`。 `langgraph` 和 `langchain-core` 单独不提供该导入。

## 变更摘要

LangGraph v1 在很大程度上向后兼容以前的版本。主要变化是弃用 [⟦T60⟧](https://reference.langchain.com/python/langchain-classic/agents/react/agent/create_react_agent)，转而使用 LangChain 的新 [⟦T61⟧](https://reference.langchain.com/python/langchain/agents/factory/create_agent) 功能。

## 弃用

下表列出了 LangGraph v1 中已弃用的所有项目：

|已弃用的项目 |另类|
| - | - |
| `create_react_agent` | [⟦T63⟧](https://reference.langchain.com/python/langchain/agents/factory/create_agent) |
| `AgentState` | [⟦T65⟧](https://reference.langchain.com/python/langchain/agents/middleware/types/AgentState) |
| `AgentStatePydantic` | `langchain.agents.AgentState`（不再有卑鄙状态）|
| `AgentStateWithStructuredResponse` | `langchain.agents.AgentState` |
| `AgentStateWithStructuredResponsePydantic` | `langchain.agents.AgentState`（不再有卑鄙状态）|
| `HumanInterruptConfig` | `langchain.agents.middleware.human_in_the_loop.InterruptOnConfig` |
| `ActionRequest` | `langchain.agents.middleware.human_in_the_loop.InterruptOnConfig` |
| `HumanInterrupt` | `langchain.agents.middleware.human_in_the_loop.HITLRequest` |
| `ValidationNode` |工具自动使用 [⟦T79⟧](https://reference.langchain.com/python/langchain/agents/factory/create_agent) 验证输入 |
| `MessageGraph` | [⟦T81⟧](https://reference.langchain.com/python/langgraph/graph/state/StateGraph) 带有 `messages` 密钥，如 [⟦T83⟧](https://reference.langchain.com/python/langchain/agents/factory/create_agent) 提供 |

## `create_react_agent` → `create_agent`LangGraph v1 弃用了预构建的 [⟦T86⟧](https://reference.langchain.com/python/langchain-classic/agents/react/agent/create_react_agent)。使用LangChain的[⟦T87⟧](https://reference.langchain.com/python/langchain/agents/factory/create_agent)，它运行在LangGraph上并添加了灵活的中间件系统。

有关详细信息，请参阅 LangChain v1 文档：

* [Release notes](/oss/python/releases/langchain-v1#create_agent)
* [Migration guide](/oss/python/migrate/langchain-v1#migrate-to-create_agent)

```python v1 (new) theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.agents import create_agent

agent = create_agent(  # [!code highlight]
    model,
    tools,
    system_prompt="You are a helpful assistant.",
)
```

```python v0 (old) theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(  # [!code highlight]
    model,
    tools,
    prompt="You are a helpful assistant.",  # [!code highlight]
)
```

如果您还使用 [⟦T89⟧](https://github.com/langchain-ai/langgraph-supervisor-py) 中的 `create_supervisor`，请单独迁移这些调用站点。单独更换 `create_react_agent` 不会更新监控器接线。参见[Migrate from langgraph-supervisor](/oss/python/migrate/langgraph-supervisor)。

## 重大变更

### 放弃了 Python 3.9 支持

LangGraph 需要 Python 3.10 或更高版本。 Python 3.9 于 2025 年 10 月达到 [end of life](https://devguide.python.org/versions/)。对于 `langchain` 1.5 和 `langchain-core` 1.8，最低版本是 Python 3.11。请参阅[LangChain v1 migration guide](/oss/python/migrate/langchain-v1#raised-minimum-python-version)。

## 另请参阅

* [Migrate from langgraph-supervisor](/oss/python/migrate/langgraph-supervisor)：用子代理模式替换`create_supervisor`
* [LangChain v1 migration guide](/oss/python/migrate/langchain-v1#migrate-to-create_agent)：详细的`create_agent` API 变更
* [Subagents](/oss/python/langchain/multi-agent/subagents)：当前取代主管的多代理模式

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/python/migrate/langgraph-v1.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。