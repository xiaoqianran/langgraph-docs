<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: Interrupts | https://docs.langchain.com/oss/python/langgraph/human-in-the-loop -->

# 中断

---
代理：
  说明：使用此搜索 API 通过关键字或自然语言查询在本网站上查找相关内容，而不是抓取各个页面。结果以 Markdown 形式返回。
  端点：https://docs.langchain.com/.well-known/search?q={query}
  方法：获取
  文档：https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## 文档索引
> 获取完整文档索引：https://docs.langchain.com/llms.txt
> 在进一步探索之前，使用此文件来发现所有可用页面。

# 中断

中断允许您在特定点暂停图形执行并在继续之前等待外部输入。这可以实现需要外部输入才能继续的人机交互模式。触发中断时，LangGraph 使用其[persistence](https://docs.langchain.com/oss/python/langgraph/persistence.md) 层保存图形状态，并无限期等待，直到恢复执行。中断通过在图形节点中的任意点调用 `interrupt()` 函数来工作。该函数接受向调用者显示的任何 JSON 可序列化值。当您准备好继续时，您可以通过使用 `Command` 重新调用图形来恢复执行，然后该图将成为从节点内部调用 `interrupt()` 的返回值。

与静态断点（在特定节点之前或之后暂停）不同，中断是动态的：它们可以放置在代码中的任何位置，并且可以根据应用程序逻辑设置条件。

* **检查点保留您的位置：** 检查点写入准确的图形状态，以便您可以稍后恢复，即使处于错误状态也是如此。
* **`thread_id` 是你的指针：** 设置 `config={"configurable": {"thread_id": ...}}` 告诉检查指针要加载哪个状态。
* **通过 `chunk["interrupts"]` 呈现中断负载：** 使用 `version="v2"` 进行流式传输时，传递给 `interrupt()` 的值出现在 `values` 流部分的 `interrupts` 字段中，以便您知道图表正在等待什么。您选择的 `thread_id` 实际上是您的持久光标。当该检查点仍然存在时，重用它会恢复相同的检查点；使用新值启动一个处于空状态的全新线程。内存中检查点在重新启动时会丢失检查点，因此请使用持久检查点在重新启动后或从另一个进程恢复。参见[checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers.md)。

## 使用 `interrupt` 暂停

[⟦T45⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 函数暂停图形执行并向调用者返回一个值。当您在节点内调用 [⟦T46⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 时，LangGraph 会保存当前图形状态并等待您通过输入恢复执行。

要使用[⟦T47⟧](https://reference.langchain.com/python/langgraph/types/interrupt)，您需要：

1. 用于持久化图形状态的**检查点**（在生产中使用持久检查点）
2. 配置中的 **线程 ID**，以便运行时知道从哪个状态恢复
3. 在要暂停的地方调用`interrupt()`（有效负载必须是JSON可序列化的）

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.types import interrupt

def approval_node(state: State):
    # Pause and ask for approval
    approved = interrupt("Do you approve this action?")

    # When you resume, Command(resume=...) returns that value here
    return {"approved": approved}
```

当您拨打 [⟦T49⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 时，会发生以下情况：

1. **图形执行在调用 [⟦T50⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 的确切位置暂停**

2. **使用检查指针保存状态**，以便稍后可以恢复执行，在生产中，这应该是一个持久的检查指针（例如由数据库支持）3. 使用 `version="v2"` 时，**在 `result.interrupts` 上（或使用默认 v1 调用 API 在 `__interrupt__` 下）将值返回给调用者。它可以是任何 JSON 可序列化的值（字符串、对象、数组等）

4. **Graph 无限期地等待**，直到您通过响应恢复执行

5. 当您恢复时，**响应会被传回**节点，成为`interrupt()`调用的返回值

## 恢复中断

中断暂停执行后，您可以通过使用包含恢复值的 `Command` 再次调用它来恢复图表。恢复值被传递回`interrupt`调用，允许节点继续使用外部输入执行。

对于 `version="v2"`，`graph.invoke(...)` 返回 [⟦T59⟧](https://reference.langchain.com/python/langgraph/types/GraphOutput)。它的 `interrupts` 字段保存传递给 `interrupt()` 的有效负载，其 `value` 字段保存图状态。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.types import Command

# Initial run - hits the interrupt and pauses
# thread_id is the persistent pointer (stores a stable ID in production)
config = {"configurable": {"thread_id": "thread-1"}}
result = graph.invoke({"input": "data"}, config=config, version="v2")

# result is a GraphOutput with .value and .interrupts
# .interrupts contains the payloads passed to interrupt()
print(result.interrupts)
# > (Interrupt(value='Do you approve this action?'),)

# Resume with the human's response
# The resume payload becomes the return value of interrupt() inside the node
resumed = graph.invoke(Command(resume=True), config=config, version="v2")
```

> [卡][View example trace](https://smith.langchain.com/public/e1f77a37-1042-40af-95df-74229da16161/r)
>
> 为此示例打开公共 LangSmith 运行。

> [!注意]
>
> 如果没有 `version="v2"`，`graph.invoke(...)` 表面会在 `result["__interrupt__"]` 下中断。

**恢复要点：*** 恢复时必须使用与中断发生时使用的**相同的线程 ID**
* 传递给`Command(resume=...)`的值成为[⟦T67⟧](https://reference.langchain.com/python/langgraph/types/interrupt)调用的返回值
* 节点从恢复时调用[⟦T68⟧](https://reference.langchain.com/python/langgraph/types/interrupt)的节点开始重新启动，因此[⟦T69⟧](https://reference.langchain.com/python/langgraph/types/interrupt)之前的任何代码都会再次运行
* 您可以传递任何 JSON 可序列化值作为恢复值，当您指定类型化 `response_schema` 时需要进行验证

> [!警告]
>
> `Command(resume=...)` 是**唯一** `Command` 模式，旨在作为 `invoke()`/`stream()` 的输入。其他`Command`参数（`update`、`goto`、`graph`）是为[returning from node functions](https://docs.langchain.com/oss/python/langgraph/graph-api.md#command)设计的。不要传递 `Command(update=...)` 作为输入来继续多轮对话。而是传递一个简单的输入字典。

## 定义中断响应模式

[⟦T81⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 的 `response_schema` 参数描述了恢复图表时预期的输入。客户端可以使用该架构来呈现键入的输入表单。

> [!注意]
>
> 中断响应模式需要`langgraph>=1.2.12`。传递 Pydantic 模型类、来自 `typing_extensions` 的 `TypedDict` 或数据类来验证简历值。 LangGraph 将类型转换为 JSON Schema 并将其包含在 `Interrupt.response_schema` 中，与中断的 `value` 负载分开。该模式可用于返回调用者的中断和检查点任务中断。

此示例使用 LangGraph 中断测试的批准模式：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from typing import Any

from pydantic import BaseModel
from typing_extensions import TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import START, StateGraph
from langgraph.types import Command, interrupt


class Decision(BaseModel):
    approved: bool
    note: str | None = None


class State(TypedDict):
    answer: Any


def node(state: State) -> State:
    answer = interrupt({"question": "approve?"}, response_schema=Decision)
    return {"answer": answer}


graph = (
    StateGraph(State)
    .add_node("node", node)
    .add_edge(START, "node")
    .compile(checkpointer=InMemorySaver())
)
config = {"configurable": {"thread_id": "1"}}

result = graph.invoke({"answer": None}, config)
pending = result["__interrupt__"][0]
assert pending.response_schema == Decision.model_json_schema()

result = graph.invoke(Command(resume={"approved": True}), config)
assert result["answer"] == Decision(approved=True)
```

使用类型化模式，`interrupt()` 返回经过验证的对象：Pydantic 模型实例、`TypedDict` 的字典或数据类实例。 Pydantic 的验证和强制规则适用。无效输入引发 `pydantic.ValidationError`；您可以使用相同的线程 ID 使用更正后的 `Command(resume=...)` 重试。

您还可以传递 JSON 模式字典作为 `response_schema`。 LangGraph 公开该字典不变，但**不**根据它验证简历值。当您省略 `response_schema` 时，其值为 `None`，并且恢复值无需架构验证即可通过。

Studio 将中断响应架构呈现为键入的输入字段而不是 JSON 编辑器。 Studio 组件的此预览使用带有批准、注释和数字金额字段的示例数据。

![Studio interrupt form with an approval toggle, a note field, and a numeric amount set to 125.50](https://mintcdn.com/langchain-5e9cc07a/u62GP5wl5NeQqwjE/images/langgraph-interrupt-response-schema.png?fit=max\&auto=format\&n=u62GP5wl5NeQqwjE\&q=85\&s=b10304786d356849862616a60b74aa3d)

## 常见模式中断解锁的关键是能够暂停执行并等待外部输入。这对于各种用例都很有用，包括：

* [Approval workflows](#approve-or-reject)：在执行关键操作（API 调用、数据库更改、金融交易）之前暂停
* [Handling multiple interrupts](#handling-multiple-interrupts)：在单次调用中恢复多个中断时，将中断 ID 与恢复值配对
* [Review and edit](#review-and-edit-state)：让人们在继续之前检查和修改LLM输出或工具调用
* [Interrupting tool calls](#interrupts-in-tools)：执行工具调用前暂停，以在执行前查看和编辑工具调用
* [Validating human input](#validating-human-input)：在继续下一步验证人工输入之前暂停

### 具有人机交互 (HITL) 中断的流

在构建具有人机循环工作流程的交互式代理时，您可以流式传输消息块以实现实时反馈并在同一循环中处理中断。直播直到运行暂停，询问用户，然后再次直播并恢复`Command`。重复此操作，直至运行完成且不间断。

使用 `"messages"` 和 `"values"` 流模式，如果图有子图，则使用 `subgraphs=True`：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.messages import AIMessage
from langgraph.types import Command

stream_input: dict | Command = initial_input

while True:
    interrupts = ()
    for chunk in graph.stream(
        stream_input,
        config=config,
        stream_mode=["messages", "values"],
        subgraphs=True,
        version="v2",
    ):
        if chunk["type"] == "messages":
            message, _ = chunk["data"]
            if isinstance(message, AIMessage) and message.text:
                display_streaming_content(message.text)
        elif chunk["type"] == "values" and chunk["interrupts"]:
            interrupts = chunk["interrupts"]

    if not interrupts:
        break

    user_response = get_user_input(interrupts[0].value)
    stream_input = Command(resume=user_response)
```

> [卡][View example trace](https://smith.langchain.com/public/d9c7132e-1b79-497a-a842-a8751821a24d/r)
>
> 为此示例打开公共 LangSmith 运行。* **`version="v2"`**：所有块都是带有 `type`、`ns` 和 `data` 键的 `StreamPart` 字典。 `"values"` 部件还带有 `chunk["interrupts"]` 上的待处理中断。
* **`chunk["type"]`**：缩小流模式（`"messages"`、`"values"`等）的类型推断
* **`chunk["ns"]`**：标识源图（根为空元组，子图已填充）
* **`subgraphs=True`**：也从嵌套图中流式传输消息块。无论哪种方式，子图中引发的中断都会到达根图的部分。
* **`Command(resume=...)`**：使用用户提供的数据恢复图形执行

### 处理多个中断

当并行分支同时中断时（例如，扇出到多个节点，每个节点都调用`interrupt()`），您可能需要在单次调用中恢复多个中断。
当通过一次调用恢复多个中断时，将每个中断 ID 映射到其恢复值。
这可确保每个响应在运行时与正确的中断配对。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from typing import Annotated, TypedDict
import operator

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class State(TypedDict):
    vals: Annotated[list[str], operator.add]


def node_a(state):
    answer = interrupt("question_a")
    return {"vals": [f"a:{answer}"]}


def node_b(state):
    answer = interrupt("question_b")
    return {"vals": [f"b:{answer}"]}


graph = (
    StateGraph(State)
    .add_node("a", node_a)
    .add_node("b", node_b)
    .add_edge(START, "a")
    .add_edge(START, "b")
    .add_edge("a", END)
    .add_edge("b", END)
    .compile(checkpointer=InMemorySaver())
)

config = {"configurable": {"thread_id": "1"}}

# Step 1: invoke with version="v2" to get typed GraphOutput
# Both parallel nodes hit interrupt() and pause
interrupted_result = graph.invoke({"vals": []}, config, version="v2")
print(interrupted_result.interrupts)
# > (Interrupt(value='question_a', id='...'), Interrupt(value='question_b', id='...'))

# Step 2: resume all pending interrupts at once
resume_map = {
    i.id: f"answer for {i.value}" for i in interrupted_result.interrupts
}
result = graph.invoke(Command(resume=resume_map), config, version="v2")

print("Final state:", result.value)
# Final state: {'vals': ['a:answer for question_a', 'b:answer for question_b']}
```

> [卡][View example trace](https://smith.langchain.com/public/a5fcddff-2ff1-4c50-aa7f-aad857792f71/r)
>
> 为此示例打开公共 LangSmith 运行。

### 批准或拒绝中断最常见的用途之一是在关键操作之前暂停并请求批准。例如，您可能想要请求人工批准 API 调用、数据库更改或任何其他重要决策。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from typing import Literal
from langgraph.types import interrupt, Command

def approval_node(state: State) -> Command[Literal["proceed", "cancel"]]:
    # Pause execution. The payload shows up in result.interrupts (v2) or result["__interrupt__"] (v1)
    is_approved = interrupt({
        "question": "Do you want to proceed with this action?",
        "details": state["action_details"]
    })

    # Route based on the response
    if is_approved is True:
        return Command(goto="proceed")  # Runs after the resume payload is provided
    else:
        return Command(goto="cancel")
```

仅当恢复值恰好为`True`时，节点才会继续。如果没有 [response schema](#define-an-interrupt-response-schema)，LangGraph 不会验证简历值，并且像 `"no"` 这样的字符串在 Python 中是 true。 `is True` 比较将所有其他值路由到 `cancel`。

当您恢复图表时，通过 `True` 批准或 `False` 拒绝：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
# To approve
graph.invoke(Command(resume=True), config=config, version="v2")

# To reject
graph.invoke(Command(resume=False), config=config, version="v2")
```

> [手风琴] 完整示例
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from typing import Literal, Optional, TypedDict
>
> from langgraph.checkpoint.memory import InMemorySaver
> from langgraph.graph import END, START, StateGraph
> from langgraph.types import Command, interrupt
>
>
> class ApprovalState(TypedDict):
>     action_details: str
>     status: Optional[Literal["pending", "approved", "rejected"]]
>
>
> def approval_node(state: ApprovalState) -> Command[Literal["proceed", "cancel"]]:
>     # Expose details so the caller can render them in a UI
>     decision = interrupt(
>         {
>             "question": "Approve this action?",
>             "details": state["action_details"],
>         }
>     )
>
>     # Route to the appropriate node after resume
>     return Command(goto="proceed" if decision is True else "cancel")
>
>
> def proceed_node(state: ApprovalState):
>     return {"status": "approved"}
>
>
> def cancel_node(state: ApprovalState):
>     return {"status": "rejected"}
>
>
> builder = StateGraph(ApprovalState)
> builder.add_node("approval", approval_node)
> builder.add_node("proceed", proceed_node)
> builder.add_node("cancel", cancel_node)
> builder.add_edge(START, "approval")
> builder.add_edge("proceed", END)
> builder.add_edge("cancel", END)
>
> # Use a more durable checkpointer in production
> checkpointer = InMemorySaver()
> graph = builder.compile(checkpointer=checkpointer)
>
> config = {"configurable": {"thread_id": "approval-123"}}
> initial = graph.invoke(
>     {"action_details": "Transfer $500", "status": "pending"},
>     config=config,
>     version="v2",
> )
> print(initial.interrupts)  # -> (Interrupt(value={'question': ..., 'details': ...}),)
>
> # Resume with the decision; True routes to proceed, False to cancel
> resumed = graph.invoke(Command(resume=True), config=config, version="v2")
> print(resumed.value["status"])
> ```
>
>>【卡片】[View example trace](https://smith.langchain.com/public/7b654d4b-c773-4183-8b00-ca0457104e9f/r)
>>
>> 为此示例打开公共 LangSmith 运行。

### 查看和编辑状态

有时，您希望在继续之前让人工检查并编辑部分图形状态。这对于纠正法学硕士、添加缺失的信息或进行调整非常有用。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langgraph.types import interrupt

def review_node(state: State):
    # Pause and show the current content for review (surfaces in result.interrupts with v2)
    edited_content = interrupt({
        "instruction": "Review and edit this content",
        "content": state["generated_text"]
    })

    # Update the state with the edited version
    return {"generated_text": edited_content}
```

恢复时，提供编辑后的内容：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
graph.invoke(
    Command(resume="The edited and improved text"),  # Value becomes the return from interrupt()
    config=config,
    version="v2",
)
```

> [手风琴] 完整示例
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from typing import TypedDict
>
> from langgraph.checkpoint.memory import MemorySaver
> from langgraph.graph import END, START, StateGraph
> from langgraph.types import Command, interrupt
>
>
> class ReviewState(TypedDict):
>     generated_text: str
>
>
> def review_node(state: ReviewState):
>     # Ask a reviewer to edit the generated content
>     updated = interrupt(
>         {
>             "instruction": "Review and edit this content",
>             "content": state["generated_text"],
>         }
>     )
>     return {"generated_text": updated}
>
>
> builder = StateGraph(ReviewState)
> builder.add_node("review", review_node)
> builder.add_edge(START, "review")
> builder.add_edge("review", END)
>
> checkpointer = MemorySaver()
> graph = builder.compile(checkpointer=checkpointer)
>
> config = {"configurable": {"thread_id": "review-42"}}
> initial = graph.invoke({"generated_text": "Initial draft"}, config=config, version="v2")
> print(initial.interrupts)  # -> (Interrupt(value={'instruction': ..., 'content': ...}),)
>
> # Resume with the edited text from the reviewer
> final_state = graph.invoke(
>     Command(resume="Improved draft after review"),
>     config=config,
>     version="v2",
> )
> print(final_state.value["generated_text"])  # -> "Improved draft after review"
> ```
>
>>【卡片】[View example trace](https://smith.langchain.com/public/d7dff951-4b3d-4945-ac71-61fa4b130f81/r)
>>
>> 为此示例打开公共 LangSmith 运行。

### 工具中断您还可以将中断直接放置在工具函数中。这使得工具本身在调用时暂停以等待批准，并允许在执行工具调用之前进行人工审查和编辑。

首先，定义一个使用[⟦T118⟧](https://reference.langchain.com/python/langgraph/types/interrupt)的工具：

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from langchain.tools import tool
from langgraph.types import interrupt

@tool
def send_email(to: str, subject: str, body: str):
    """Send an email to a recipient."""

    # Pause before sending. The payload surfaces in result.interrupts (v2)
    response = interrupt({
        "action": "send_email",
        "to": to,
        "subject": subject,
        "body": body,
        "message": "Approve sending this email?"
    })

    if response.get("action") == "approve":
        # Resume value can override inputs before executing
        final_to = response.get("to", to)
        final_subject = response.get("subject", subject)
        final_body = response.get("body", body)
        return f"Email sent to {final_to} with subject '{final_subject}'"
    return "Email cancelled by user"
```

当您希望批准逻辑与工具本身一起存在时，这种方法非常有用，使其可以在图表的不同部分中重复使用。 LLM 可以自然地调用该工具，每当调用该工具时中断就会暂停执行，允许您批准、编辑或取消操作。

> [手风琴] 完整示例
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import sqlite3
> import operator
> from typing import TypedDict, Annotated, Literal
> from langchain.tools import tool
> from langchain_anthropic import ChatAnthropic
> from langgraph.checkpoint.sqlite import SqliteSaver
> from langgraph.graph import StateGraph, START, END
> from langgraph.types import Command, interrupt
> from langchain.messages import AnyMessage, SystemMessage, ToolMessage
>
>
> class AgentState(TypedDict):
>     messages: Annotated[list[AnyMessage], operator.add]
>
>
> @tool
> def send_email(to: str, subject: str, body: str):
>     """Send an email to a recipient."""
>
>     # Pause before sending. The payload surfaces in result.interrupts (v2)
>     response = interrupt({
>         "action": "send_email",
>         "to": to,
>         "subject": subject,
>         "body": body,
>         "message": "Approve sending this email?",
>     })
>
>     if response.get("action") == "approve":
>         final_to = response.get("to", to)
>         final_subject = response.get("subject", subject)
>         final_body = response.get("body", body)
>
>         # Actually send the email (your implementation here)
>         print(f"[send_email] to={final_to} subject={final_subject} body={final_body}")
>         return f"Email sent to {final_to}"
>
>     return "Email cancelled by user"
>
>
> model = ChatAnthropic(model="claude-sonnet-4-6").bind_tools([send_email])
> tools_by_name = {"send_email": send_email}
>
>
> def agent_node(state: AgentState):
>     # LLM may decide to call the tool; interrupt pauses before sending
>     result = model.invoke(state["messages"])
>     return {"messages": [result]}
>
> def tool_node(state: AgentState):
>     """Performs the tool call"""
>     result = []
>     for tool_call in state["messages"][-1].tool_calls:
>         tool = tools_by_name[tool_call["name"]]
>         observation = tool.invoke(tool_call["args"])
>         result.append(ToolMessage(content=observation, tool_call_id=tool_call["id"]))
>     return {"messages": result}
>
> def should_continue(state: AgentState) -> Literal["tool_node", END]:
>     """Decide if we should continue the loop or stop based upon whether the LLM made a tool call"""
>     messages = state["messages"]
>     last_message = messages[-1]
>
>     if last_message.tool_calls:
>         return "tool_node"
>     return END
>
> builder = StateGraph(AgentState)
> builder.add_node("agent", agent_node)
> builder.add_node("tool_node", tool_node)
>
> builder.add_edge(START, "agent")
> builder.add_conditional_edges("agent", should_continue, ["tool_node", END])  # Routes to "tools" or END
> builder.add_edge("tool_node", "agent")  # Loop back after tools
>
> checkpointer = SqliteSaver(
>     sqlite3.connect("tool-approval.db", check_same_thread=False)
> )
> graph = builder.compile(checkpointer=checkpointer)
>
> config = {"configurable": {"thread_id": "email-workflow"}}
> initial = graph.invoke(
>     {
>         "messages": [
>             {"role": "user", "content": "Send an email to alice@example.com about the meeting"}
>         ]
>     },
>     config=config,
>     version="v2",
> )
> print(initial.interrupts)  # -> (Interrupt(value={'action': 'send_email', ...}),)
>
> # Resume with approval and optionally edited arguments
> resumed = graph.invoke(
>     Command(resume={"action": "approve", "subject": "Updated subject"}),
>     config=config,
>     version="v2",
> )
> print(resumed.value["messages"][-1])  # -> Tool result returned by send_email
> ```

### 验证人工输入

有时您需要验证人类的输入并重新提示该值是否无效。推荐的方法是调用`interrupt()` **每次节点调用一次**，从状态中存储错误消息的节点返回，并使用**条件边**循环回节点，直到提供有效值。> [!警告]
>
> **避免 `while True` + `interrupt()` 在单个节点内循环。** 因为节点在每次恢复时都从头重新运行（请参阅 [Rules of interrupts](#rules-of-interrupts)），多次调用 `interrupt()` 的循环会导致每个恢复重播所有先前的迭代：第一个恢复重播 1 次迭代，第二次重播 2 次迭代，依此类推。

正确的模式：

1. 将重新提示的问题存储在状态中（例如`pending_question`）。
2. 在节点中，调用`interrupt()` **恰好一次**，从状态传递当前问题。
3. 如果答案无效，则返回更新后的`pending_question`，以便下次调用重新提示。
4. 使用`add_conditional_edges`路由回节点，直到收集到有效值。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import interrupt


class FormState(TypedDict):
    age: int | None
    pending_question: str | None


def get_age_node(state: FormState):
    question = state.get("pending_question") or "What is your age?"
    answer = interrupt(question)  # called exactly once per invocation
    if isinstance(answer, int) and answer > 0:
        return {"age": answer, "pending_question": None}
    return {"pending_question": f"'{answer}' is not a valid age. Please enter a positive number."}


def route(state: FormState):
    return END if state.get("age") is not None else "collect_age"


builder = StateGraph(FormState)
builder.add_node("collect_age", get_age_node)
builder.add_edge(START, "collect_age")
builder.add_conditional_edges("collect_age", route)
```

在此示例中，无效答案会导致节点返回更新后的问题。在同一图运行期间，条件边再次调用该节点，并且此新调用在`interrupt()`处暂停。在稍后的恢复中，节点仍然从头开始重新启动，因此 `interrupt()` 之前的任何代码都会再次运行。参见[Rules of interrupts](#rules-of-interrupts)。

> [手风琴] 完整示例
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> from typing import TypedDict
>
> from langgraph.checkpoint.memory import InMemorySaver
> from langgraph.graph import END, START, StateGraph
> from langgraph.types import Command, interrupt
>
>
> class FormState(TypedDict):
>     age: int | None
>     pending_question: str | None
>
>
> def get_age_node(state: FormState):
>     question = state.get("pending_question") or "What is your age?"
>     answer = interrupt(question)  # called exactly once per node invocation
>     print(f"I got {answer}")  # runs exactly once per resume
>     if isinstance(answer, int) and answer > 0:
>         return {"age": answer, "pending_question": None}
>     return {"pending_question": f"'{answer}' is not a valid age. Please enter a positive number."}
>
>
> def route(state: FormState):
>     # Loop back to collect_age until we have a valid age
>     return END if state.get("age") is not None else "collect_age"
>
>
> builder = StateGraph(FormState)
> builder.add_node("collect_age", get_age_node)
> builder.add_edge(START, "collect_age")
> builder.add_conditional_edges("collect_age", route)
>
> checkpointer = InMemorySaver()
> graph = builder.compile(checkpointer=checkpointer)
>
> config = {"configurable": {"thread_id": "form-1"}}
> first = graph.invoke({"age": None, "pending_question": None}, config=config, version="v2")
> print(first.interrupts)  # -> (Interrupt(value='What is your age?', ...),)
>
> # Provide invalid data; the node re-prompts via the conditional edge
> retry = graph.invoke(Command(resume="thirty"), config=config, version="v2")
> print(retry.interrupts)  # -> (Interrupt(value="'thirty' is not a valid age...", ...),)
>
> # Provide valid data; route() returns END and the graph finishes
> final = graph.invoke(Command(resume=30), config=config, version="v2")
> print(final.value["age"])  # -> 30
> ```

## 中断规则当您在节点内调用 [⟦T129⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 时，LangGraph 通过引发异常来通知运行时暂停，从而暂停执行。该异常通过调用堆栈向上传播并被运行时捕获，通知图保存当前状态并等待外部输入。

当执行恢复时（在您提供请求的输入之后），运行时会从头开始重新启动整个节点 - 它不会从调用 [⟦T130⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 的确切行恢复。这意味着在 [⟦T131⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 之前运行的任何代码都将再次执行。因此，在处理中断时需要遵循一些重要规则，以确保它们按预期运行。

### 不要将 `interrupt` 调用包装在 try/ except 中

[⟦T133⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 在调用时暂停执行的方法是抛出一个特殊的异常。如果将 [⟦T134⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 调用包装在 try/except 块中，您将捕获此异常，并且中断将不会传递回图表。

* ✅ 将 [⟦T135⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 调用与容易出错的代码分开
* ✅ 在 try/ except 块中使用特定的异常类型

```python Separating logic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ✅ Good: interrupting first, then handling
    # error conditions separately
    interrupt("What's your name?")
    try:
        fetch_data()  # This can fail
    except Exception as e:
        print(e)
    return state
```

```python Explicit exception handling theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ✅ Good: catching specific exception types
    # will not catch the interrupt exception
    try:
        name = interrupt("What's your name?")
        fetch_data()  # This can fail
    except NetworkException as e:
        print(e)
    return state
```

* 🔴 不要将 [⟦T136⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 调用包装在裸的 try/ except 块中

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ❌ Bad: wrapping interrupt in bare try/except
    # will catch the interrupt exception
    try:
        interrupt("What's your name?")
    except Exception as e:
        print(e)
    return state
```

### 失败的节点保留其恢复值当节点在 [⟦T137⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 返回后引发错误时，检查点将保留恢复值。即使您使用不同的值继续运行，该节点的下一次运行也会收到保存的值。例如，如果审阅者发送 `"approve"` 并且节点随后失败，则使用 `"deny"` 恢复仍会从 [⟦T141⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 返回 `"approve"`。

* 要使用相同的答案重试，请使用 `None` 和相同的线程 ID 调用图表。
* 要请求新答案，请捕获 [⟦T143⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 返回后引发的错误（不要包装 [⟦T144⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 调用本身），在状态中返回错误标志，并使用条件边再次调用该节点。新的调用再次命中[⟦T145⟧](https://reference.langchain.com/python/langgraph/types/interrupt)，并且可以接受不同的恢复值。参见[Validating human input](#validating-human-input)。

如果某个值未通过 `response_schema` 验证，请使用更正后的值再次恢复，而不是使用 `None`，后者可能会重放无效值。参见[Define an interrupt response schema](#define-an-interrupt-response-schema)。

### 不要在节点内重新排序 `interrupt` 调用

在单个节点中使用多个中断是很常见的，但是如果处理不仔细，这可能会导致意外的行为。当节点包含多个中断调用时，LangGraph 会保留特定于执行该节点的任务的恢复值列表。每当执行恢复时，它都会从节点的开头开始。对于遇到的每个中断，LangGraph 检查任务的恢复列表中是否存在匹配的值。匹配**严格基于索引**，因此节点内中断调用的顺序很重要。

* ✅ 保持 [⟦T149⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 调用在节点执行之间保持一致

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ✅ Good: interrupt calls happen in the same order every time
    name = interrupt("What's your name?")
    age = interrupt("What's your age?")
    city = interrupt("What's your city?")

    return {
        "name": name,
        "age": age,
        "city": city
    }
```

* 🔴 不要有条件地跳过节点内的 [⟦T150⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 调用
* 🔴 不要使用跨执行不确定的逻辑来循环 [⟦T151⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 调用，包括 `while True` 验证循环。使用条件边代替（参见 [Validating human input](#validating-human-input)）

```python Skipping interrupts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ❌ Bad: conditionally skipping interrupts changes the order
    name = interrupt("What's your name?")

    # On first run, this might skip the interrupt
    # On resume, it might not skip it - causing index mismatch
    if state.get("needs_age"):
        age = interrupt("What's your age?")

    city = interrupt("What's your city?")

    return {"name": name, "city": city}
```

```python Looping interrupts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ❌ Bad: looping based on non-deterministic data
    # The number of interrupts changes between executions
    results = []
    for item in state.get("dynamic_list", []):  # List might change between runs
        result = interrupt(f"Approve {item}?")
        results.append(result)

    return {"results": results}
```

### 不要在 `interrupt` 调用中返回复数值

根据使用的检查指针，复杂值可能无法序列化（例如，您无法序列化函数）。为了使您的图表适应任何部署，最佳实践是仅使用可以合理序列化的值。

* ✅ 将简单的 JSON 可序列化类型传递给 [⟦T154⟧](https://reference.langchain.com/python/langgraph/types/interrupt)
* ✅ 传递具有简单值的字典/对象

```python Simple values theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ✅ Good: passing simple types that are serializable
    name = interrupt("What's your name?")
    count = interrupt(42)
    approved = interrupt(True)

    return {"name": name, "count": count, "approved": approved}
```

```python Structured data theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ✅ Good: passing dictionaries with simple values
    response = interrupt({
        "question": "Enter user details",
        "fields": ["name", "email", "age"],
        "current_values": state.get("user", {})
    })

    return {"user": response}
```

* 🔴 不要将函数、类实例或其他复杂对象传递给[⟦T155⟧](https://reference.langchain.com/python/langgraph/types/interrupt)

```python Functions theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def validate_input(value):
    return len(value) > 0

def node_a(state: State):
    # ❌ Bad: passing a function to interrupt
    # The function cannot be serialized
    response = interrupt({
        "question": "What's your name?",
        "validator": validate_input  # This will fail
    })
    return {"name": response}
```

```python Class instances theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
class DataProcessor:
    def __init__(self, config):
        self.config = config

def node_a(state: State):
    processor = DataProcessor({"mode": "strict"})

    # ❌ Bad: passing a class instance to interrupt
    # The instance cannot be serialized
    response = interrupt({
        "question": "Enter data to process",
        "processor": processor  # This will fail
    })
    return {"result": response}
```### 在`interrupt`之前调用的副作用必须是幂等的

因为中断是通过重新运行调用它们的节点来工作的，所以在 [⟦T157⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 之前调用的副作用应该（理想情况下）是幂等的。对于上下文来说，幂等性意味着可以多次应用相同的操作，而不会改变初始执行之外的结果。

例如，您可能有一个 API 调用来更新节点内的记录。如果在调用之后调用[⟦T158⟧](https://reference.langchain.com/python/langgraph/types/interrupt)，则当节点恢复时它将重新运行多次，可能会覆盖初始更新或创建重复记录。

* ✅ 在[⟦T159⟧](https://reference.langchain.com/python/langgraph/types/interrupt)之前使用幂等操作
* ✅ 在 [⟦T160⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 调用后放置副作用
* ✅ 如果可能，将副作用分离到单独的节点中
* ✅ 在长时间中断后，在变异副作用发生之前重新读取外部状态（价格、库存、政策）。不要假设暂停前的世界仍然有效。

在下面的批准后示例中，副作用仅在批准成功时运行。如果节点在提交副作用后但完成之前失败，重试该节点可以重复该效果。在外部系统中使用幂等操作或重复写入。

```python Idempotent operations theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ✅ Good: using upsert operation which is idempotent
    # Running this multiple times will have the same result
    db.upsert_user(
        user_id=state["user_id"],
        status="pending_approval"
    )

    approved = interrupt("Approve this change?")

    return {"approved": approved}
```

```python Side effects after interrupt theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ✅ Good: placing side effect after the interrupt
    # Approval gates this side effect; retries still need idempotency
    approved = interrupt("Approve this change?")

    if approved is True:
        db.create_audit_log(
            user_id=state["user_id"],
            action="approved"
        )

    return {"approved": approved}
```

```python Separating into different nodes theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def approval_node(state: State):
    # ✅ Good: only handling the interrupt in this node
    approved = interrupt("Approve this change?")

    return {"approved": approved}

def notification_node(state: State):
    # ✅ Good: side effect happens in a separate node
    # Approval gates this side effect; retries still need idempotency
    if state["approved"] is True:
        send_notification(
            user_id=state["user_id"],
            status="approved"
        )

    return state
```* 🔴[⟦T161⟧](https://reference.langchain.com/python/langgraph/types/interrupt)之前不要进行非幂等操作
* 🔴 在未检查记录是否存在的情况下不要创建新记录

```python Creating records theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ❌ Bad: creating a new record before interrupt
    # This will create duplicate records on each resume
    audit_id = db.create_audit_log({
        "user_id": state["user_id"],
        "action": "pending_approval",
        "timestamp": datetime.now()
    })

    approved = interrupt("Approve this change?")

    return {"approved": approved, "audit_id": audit_id}
```

```python Appending to lists theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_a(state: State):
    # ❌ Bad: appending to a list before interrupt
    # This will add duplicate entries on each resume
    db.append_to_history(state["user_id"], "approval_requested")

    approved = interrupt("Approve this change?")

    return {"approved": approved}
```

### 当批准存在于图表之外时

某些工作流程使用外部系统进行审批和作业执行。在这种情况下，请将恢复值视为操作员返回的确认，而不是批准决定本身。

* 在一个节点中提交受管理的作业，并在单独的中断之前检查其标识符。
* 在恢复时，观察该作业在外部系统中的状态。如果仍在等待批准，请再次致电[⟦T162⟧](https://reference.langchain.com/python/langgraph/types/interrupt)，而不是提交新作业。
* 如果权限在暂停期间可能发生变化，请在执行批准的操作之前确认该权限仍然被授予。如果撤销必须立即生效，请在提交效果的位置强制执行该检查。
* 如果请求发生变化，请提交新的受管作业，而不是通过恢复有效负载重写原始作业。

## 与称为函数的子图一起使用当调用节点内的子图时，父图将从调用子图并触发 [⟦T163⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 的**节点**开始处恢复执行。同样，**子图**也会从调用 [⟦T164⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 的节点的开头开始恢复。

```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
def node_in_parent_graph(state: State):
    some_code()  # <-- This will re-execute when resumed
    # Invoke a subgraph as a function.
    # The subgraph contains an `interrupt` call.
    subgraph_result = subgraph.invoke(some_input)
    # ...

def node_in_subgraph(state: State):
    some_other_code()  # <-- This will also re-execute when resumed
    result = interrupt("What's your name?")
    # ...
```

## 使用中断进行调试

要调试和测试图形，您可以使用静态中断作为断点，一次单步执行一个节点的图形执行。静态中断在节点执行之前或之后的定义点触发。您可以在编译图表时通过指定 `interrupt_before` 和 `interrupt_after` 来设置这些。

> [!注意]
>
> **不**建议将静态中断用于人机交互工作流程。请改用 [⟦T167⟧](https://reference.langchain.com/python/langgraph/types/interrupt) 函数。> [选项卡] 编译时
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> graph = builder.compile(
>     interrupt_before=["node_a"],  # [!code highlight]
>     interrupt_after=["node_b", "node_c"],  # [!code highlight]
>     checkpointer=checkpointer,
> )
>
> # Pass a thread ID to the graph
> config = {
>     "configurable": {
>         "thread_id": "some_thread"
>     }
> }
>
> # Run the graph until the breakpoint
> graph.invoke(inputs, config=config)  # [!code highlight]
>
> # Resume the graph
> graph.invoke(None, config=config)  # [!code highlight]
> ```
>
> 1. 断点在`compile`时间内设置。
> 2. `interrupt_before` 指定执行该节点之前应暂停执行的节点。
> 3. `interrupt_after` 指定该节点执行完毕后应暂停执行的节点。
> 4. 需要一个检查点来启用断点。
> 5. 运行图表直至遇到第一个断点。
> 6. 通过传入 `None` 作为输入来恢复图表。这将运行图表直到遇到下一个断点。

> [选项卡] 在运行时
>
> ```python theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> config = {
>     "configurable": {
>         "thread_id": "some_thread"
>     }
> }
>
> # Run the graph until the breakpoint
> graph.invoke(
>     inputs,
>     interrupt_before=["node_a"],  # [!code highlight]
>     interrupt_after=["node_b", "node_c"],  # [!code highlight]
>     config=config,
> )
>
> # Resume the graph. Pass the same interrupt settings again.
> graph.invoke(
>     None,
>     interrupt_before=["node_a"],  # [!code highlight]
>     interrupt_after=["node_b", "node_c"],  # [!code highlight]
>     config=config,
> )
> ```
>
> 1. 在每次 `invoke` 调用时传递 `interrupt_before` 和 `interrupt_after`。这些是运行时设置，不会在调用过程中持续存在。
> 2. `interrupt_before` 指定执行该节点之前应暂停执行的节点。
> 3. `interrupt_after` 指定该节点执行完毕后应暂停执行的节点。
> 4. 运行图表直至遇到第一个断点。
> 5. 通过传递`None` 作为输入和相同的中断设置来恢复。该图运行直到下一个断点。如果在恢复时忽略中断设置，则执行将在没有这些断点的情况下继续。

> [!提示]
>
> 要调试中断，请使用[LangSmith](https://docs.langchain.com/langsmith/observability.md)。

### 使用LangSmith Studio在运行图表之前，您可以使用 [LangSmith Studio](https://docs.langchain.com/langsmith/studio.md) 在 UI 中的图表中设置静态中断。您还可以使用 UI 在执行过程中的任意时刻检查图形状态。

![image](https://mintcdn.com/langchain-5e9cc07a/dL5Sn6Cmy9pwtY0V/oss/images/static-interrupt.png?fit=max\&auto=format\&n=dL5Sn6Cmy9pwtY0V\&q=85\&s=5aa4e7cea2ab147cef5b4e210dd6c4a1)

***

[Connect these docs](https://docs.langchain.com/use-these-docs.md) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/interrupts.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。