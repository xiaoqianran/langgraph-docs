<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: Interrupts | https://docs.langchain.com/oss/javascript/langgraph/human-in-the-loop -->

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

中断允许您在特定点暂停图形执行并在继续之前等待外部输入。这可以实现需要外部输入才能继续的人机交互模式。触发中断时，LangGraph 使用其[persistence](https://docs.langchain.com/oss/javascript/langgraph/persistence.md) 层保存图形状态，并无限期等待，直到恢复执行。中断通过在图形节点中的任意点调用 `interrupt()` 函数来工作。该函数接受向调用者显示的任何 JSON 可序列化值。当您准备好继续时，您可以通过使用 `Command` 重新调用图形来恢复执行，然后该图将成为从节点内部调用 `interrupt()` 的返回值。

与静态断点（在特定节点之前或之后暂停）不同，中断是动态的：它们可以放置在代码中的任何位置，并且可以根据应用程序逻辑设置条件。

* **检查点保留您的位置：** 检查点写入准确的图形状态，以便您可以稍后恢复，即使处于错误状态也是如此。
* **`thread_id` 是您的指针：** 使用 `{ configurable: { thread_id: ... } }` 作为 `invoke` 方法的选项来告诉检查指针要加载哪个状态。
* **中断有效负载表面为`__interrupt__`：**您传递给`interrupt()`的值返回到`__interrupt__`字段中的调用者，以便您知道图表正在等待什么。您选择的 `thread_id` 实际上是您的持久光标。当该检查点仍然存在时，重用它会恢复相同的检查点；使用新值启动一个处于空状态的全新线程。内存中检查点在重新启动时会丢失检查点，因此请使用持久检查点在重新启动后或从另一个进程恢复。参见[checkpointers](https://docs.langchain.com/oss/javascript/langgraph/checkpointers.md)。

## 使用 `interrupt` 暂停

[⟦T44⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 函数暂停图形执行并向调用者返回一个值。当您在节点内调用 [⟦T45⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 时，LangGraph 会保存当前图形状态并等待您通过输入恢复执行。

要使用[⟦T46⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)，您需要：

1. 用于持久化图形状态的**检查点**（在生产中使用持久检查点）
2. 配置中的 **线程 ID**，以便运行时知道从哪个状态恢复
3. 在要暂停的地方调用`interrupt()`（有效负载必须是JSON可序列化的）

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { interrupt } from "@langchain/langgraph";

async function approvalNode(state: State) {
    // Pause and ask for approval
    const approved = interrupt("Do you approve this action?");

    // Command({ resume: ... }) provides the value returned into this variable
    return { approved };
}
```

当您拨打 [⟦T48⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 时，会发生以下情况：

1. **图形执行在调用 [⟦T49⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 的确切位置暂停**

2. **使用检查指针保存状态**，以便稍后可以恢复执行，在生产中，这应该是一个持久的检查指针（例如由数据库支持）3. **在`__interrupt__`下将值返回**给调用者；它可以是任何 JSON 可序列化的值（字符串、对象、数组等）

4. **Graph 无限期地等待**，直到您通过响应恢复执行

5. 当您恢复时，**响应会被传回**节点，成为`interrupt()`调用的返回值

## 恢复中断

中断暂停执行后，您可以通过使用包含恢复值的 `Command` 再次调用它来恢复图表。恢复值被传递回`interrupt`调用，允许节点继续使用外部输入执行。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { Command } from "@langchain/langgraph";

// Initial run - hits the interrupt and pauses
// thread_id is the durable pointer back to the saved checkpoint
const config = { configurable: { thread_id: "thread-1" } };
const result = await graph.invoke({ input: "data" }, config);

// Check what was interrupted
// __interrupt__ mirrors every payload you passed to interrupt()
console.log(result.__interrupt__);
// [{ value: 'Do you approve this action?', ... }]

// Resume with the human's response
// Command({ resume }) returns that value from interrupt() in the node
await graph.invoke(new Command({ resume: true }), config);
```

**恢复要点：**

* 恢复时必须使用与中断发生时使用的**相同的线程 ID**
* 传递给`new Command({ resume: ... })`的值成为[⟦T55⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)调用的返回值
* 节点从恢复时调用[⟦T56⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)的节点开始重新启动，因此[⟦T57⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)之前的任何代码都会再次运行
* 您可以传递任何 JSON 可序列化值作为恢复值，当您指定 Zod `responseSchema` 时需要进行验证> [!警告]
>
> `new Command({ resume: ... })` 是**唯一** `Command` 模式，旨在作为 `invoke()`/`stream()` 的输入。其他`Command`参数（`update`、`goto`、`graph`）是为[returning from node functions](https://docs.langchain.com/oss/javascript/langgraph/graph-api.md#command)设计的。不要传递 `new Command({ update: ... })` 作为输入来继续多轮对话。而是传递一个普通的输入对象。

## 定义中断响应模式

[⟦T69⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 的 `responseSchema` 选项描述了恢复图表时预期的输入。客户端可以使用该架构来呈现键入的输入表单。

> [!注意]
>
> 中断响应模式需要 `@langchain/langgraph` 版本 1.4.16 或更高版本。

传递 Zod 架构来验证简历值。 LangGraph 将其转换为 JSON 架构，并将其包含在 `Interrupt.response_schema` 中，与中断的 `value` 负载分开。该模式可用于返回调用者的中断和检查点任务中断。

此示例使用 LangGraph 中断测试的批准模式：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import {
  Annotation,
  Command,
  MemorySaver,
  START,
  StateGraph,
  interrupt,
} from "@langchain/langgraph";
import { z } from "zod/v4";

const Decision = z.object({
  approved: z.boolean(),
  note: z.string().default(""),
});

const State = Annotation.Root({
  answer: Annotation<unknown>(),
});

const graph = new StateGraph(State)
  .addNode("node", () => ({
    answer: interrupt({ question: "approve?" }, { responseSchema: Decision }),
  }))
  .addEdge(START, "node")
  .compile({ checkpointer: new MemorySaver() });

const config = { configurable: { thread_id: "1" } };

const result = await graph.invoke({ answer: null }, config);
console.log(result.__interrupt__?.[0].response_schema);

const resumed = await graph.invoke(
  new Command({ resume: { approved: true } }),
  config
);
console.log(resumed.answer);
```

使用 Zod 模式，`interrupt()` 返回解析后的值。在此示例中，结果为 `{ approved: true, note: "" }`，包括默认的 `note`。无效输入引发 `ZodError`；您可以使用相同的线程 ID 使用更正后的 `new Command({ resume: ... })` 重试。您还可以将 JSON Schema 对象作为 `responseSchema` 传递。 LangGraph 暴露该对象不变，但**不**针对它验证简历值。当您省略 `responseSchema` 时，中断没有 `response_schema` 字段，并且恢复值无需架构验证即可通过。

Studio 将中断响应架构呈现为键入的输入字段而不是 JSON 编辑器。 Studio 组件的此预览使用带有批准、注释和数字金额字段的示例数据。

![Studio interrupt form with an approval toggle, a note field, and a numeric amount set to 125.50](https://mintcdn.com/langchain-5e9cc07a/u62GP5wl5NeQqwjE/images/langgraph-interrupt-response-schema.png?fit=max\&auto=format\&n=u62GP5wl5NeQqwjE\&q=85\&s=b10304786d356849862616a60b74aa3d)

## 常见模式

中断解锁的关键是能够暂停执行并等待外部输入。这对于各种用例都很有用，包括：

* [Approval workflows](#approve-or-reject)：在执行关键操作（API 调用、数据库更改、金融交易）之前暂停
* [Handling multiple interrupts](#handling-multiple-interrupts)：在单次调用中恢复多个中断时，将中断 ID 与恢复值配对
* [Review and edit](#review-and-edit-state)：让人们在继续之前检查和修改LLM输出或工具调用
* [Interrupting tool calls](#interrupts-in-tools)：执行工具调用前暂停，以在执行前查看和编辑工具调用
* [Validating human input](#validating-human-input)：在继续下一步验证人工输入之前暂停

### 具有人机交互 (HITL) 中断的流在构建具有人机循环工作流程的交互式代理时，您可以流式传输消息块以实现实时反馈并在同一循环中处理中断。直播直到运行暂停，询问用户，然后再次直播并恢复`Command`。重复此操作，直至运行完成且不间断。

使用 `"messages"` 和 `"updates"` 流模式，如果图有子图，则使用 `subgraphs: true`：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessage } from "@langchain/core/messages";
import {
  Command,
  INTERRUPT,
  isInterrupted,
  type Interrupt,
} from "@langchain/langgraph";

let streamInput: Record<string, unknown> | Command = initialInput;

while (true) {
  let interrupts: Interrupt[] = [];
  for await (const [namespace, mode, chunk] of await graph.stream(
    streamInput,
    { ...config, streamMode: ["messages", "updates"], subgraphs: true },
  )) {
    if (mode === "messages") {
      const [message] = chunk;
      if (AIMessage.isInstance(message) && message.text) {
        displayStreamingContent(message.text);
      }
    } else if (mode === "updates" && isInterrupted(chunk)) {
      interrupts = chunk[INTERRUPT];
    }
  }

  if (interrupts.length === 0) break;

  const userResponse = await getUserInput(interrupts[0].value);
  streamInput = new Command({ resume: userResponse });
}
```

> [卡][View example trace](https://smith.langchain.com/public/3c9a7b0a-b30b-4619-a357-c9d5165884de/r)
>
> 为此示例打开公共 LangSmith 运行。

* **`[namespace, mode, chunk]`**：具有多种流模式和`subgraphs: true`，每个块都是源图的命名空间（根图为空）、流模式和数据的元组
* **`isInterrupted(chunk)`**：对于当图形暂停时在`__interrupt__`下承载待处理中断的`"updates"`块为真
* **`subgraphs: true`**：也从嵌套图中传输消息块。无论哪种方式，子图中引发的中断都会到达根图的更新。
* **`new Command({ resume: ... })`**：使用用户提供的数据恢复图形执行

### 处理多个中断当并行分支同时中断时（例如，扇出到多个节点，每个节点都调用`interrupt()`），您可能需要在单次调用中恢复多个中断。
当通过一次调用恢复多个中断时，将每个中断 ID 映射到其恢复值。
这可确保每个响应在运行时与正确的中断配对。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import {
  Annotation,
  Command,
  END,
  INTERRUPT,
  MemorySaver,
  START,
  StateGraph,
  interrupt,
  isInterrupted,
} from "@langchain/langgraph";

const State = Annotation.Root({
  vals: Annotation<string[]>({
    reducer: (left, right) =>
      left.concat(Array.isArray(right) ? right : [right]),
    default: () => [],
  }),
});

function nodeA(_state: typeof State.State) {
  const answer = interrupt("question_a") as string;
  return { vals: [`a:${answer}`] };
}

function nodeB(_state: typeof State.State) {
  const answer = interrupt("question_b") as string;
  return { vals: [`b:${answer}`] };
}

const graph = new StateGraph(State)
  .addNode("a", nodeA)
  .addNode("b", nodeB)
  .addEdge(START, "a")
  .addEdge(START, "b")
  .addEdge("a", END)
  .addEdge("b", END)
  .compile({ checkpointer: new MemorySaver() });

const config = { configurable: { thread_id: "1" } };

async function main() {
  // Step 1: invoke - both parallel nodes hit interrupt() and pause
  const interruptedResult = await graph.invoke({ vals: [] }, config);
  console.log(interruptedResult);
  /*
  {
    vals: [],
    __interrupt__: [
      { id: '...', value: 'question_a' },
      { id: '...', value: 'question_b' }
    ]
  }
  */

  // Step 2: resume all pending interrupts at once
  const resumeMap: Record<string, string> = {};
  if (isInterrupted(interruptedResult)) {
    for (const i of interruptedResult[INTERRUPT]) {
      if (i.id != null) {
        resumeMap[i.id] = `answer for ${i.value}`;
      }
    }
  }
  const result = await graph.invoke(new Command({ resume: resumeMap }), config);

  console.log("Final state:", result);
  //> Final state: { vals: ['a:answer for question_a', 'b:answer for question_b'] }
}

main().catch(console.error);
```

### 批准或拒绝

中断最常见的用途之一是在关键操作之前暂停并请求批准。例如，您可能想要请求人工批准 API 调用、数据库更改或任何其他重要决策。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { interrupt, Command } from "@langchain/langgraph";

const approvalNode: typeof State.Node = (state) => {
  // Pause execution; payload surfaces in result.__interrupt__
  const isApproved = interrupt({
    question: "Do you want to proceed?",
    details: state.actionDetails
  });

  // Route based on the response
  if (isApproved === true) {
    return new Command({ goto: "proceed" }); // Runs after the resume payload is provided
  } else {
    return new Command({ goto: "cancel" });
  }
}
```

仅当恢复值恰好为`true`时，节点才会继续。如果没有 [response schema](#define-an-interrupt-response-schema)，LangGraph 不会验证简历值，并且像 `"no"` 这样的字符串在 JavaScript 中是真实的。 `=== true` 比较将所有其他值路由到 `cancel`。

当您恢复图表时，通过 `true` 批准或 `false` 拒绝：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
// To approve
await graph.invoke(new Command({ resume: true }), config);

// To reject
await graph.invoke(new Command({ resume: false }), config);
```

> [手风琴] 完整示例
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import {
>   Command,
>   MemorySaver,
>   START,
>   END,
>   StateGraph,
>   StateSchema,
>   interrupt,
> } from "@langchain/langgraph";
> import * as z from "zod";
>
> const State = new StateSchema({
>   actionDetails: z.string(),
>   status: z.enum(["pending", "approved", "rejected"]).nullable(),
> });
>
> const graphBuilder = new StateGraph(State)
>   .addNode("approval", async (state) => {
>     // Expose details so the caller can render them in a UI
>     const decision = interrupt({
>       question: "Approve this action?",
>       details: state.actionDetails,
>     });
>     return new Command({ goto: decision === true ? "proceed" : "cancel" });
>   }, { ends: ['proceed', 'cancel'] })
>   .addNode("proceed", () => ({ status: "approved" }))
>   .addNode("cancel", () => ({ status: "rejected" }))
>   .addEdge(START, "approval")
>   .addEdge("proceed", END)
>   .addEdge("cancel", END);
>
> // Use a more durable checkpointer in production
> const checkpointer = new MemorySaver();
> const graph = graphBuilder.compile({ checkpointer });
>
> const config = { configurable: { thread_id: "approval-123" } };
> const initial = await graph.invoke(
>   { actionDetails: "Transfer $500", status: "pending" },
>   config,
> );
> console.log(initial.__interrupt__);
> // [{ value: { question: ..., details: ... } }]
>
> // Resume with the decision; true routes to proceed, false to cancel
> const resumed = await graph.invoke(new Command({ resume: true }), config);
> console.log(resumed.status); // -> "approved"
> ```

### 查看和编辑状态

有时，您希望在继续之前让人工检查并编辑部分图形状态。这对于纠正法学硕士、添加缺失的信息或进行调整非常有用。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { interrupt } from "@langchain/langgraph";

const reviewNode: typeof State.Node = (state) => {
  // Pause and show the current content for review (surfaces in result.__interrupt__)
  const editedContent = interrupt({
    instruction: "Review and edit this content",
    content: state.generatedText
  });

  // Update the state with the edited version
  return { generatedText: editedContent };
}
```恢复时，提供编辑后的内容：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
await graph.invoke(
  new Command({ resume: "The edited and improved text" }), // Value becomes the return from interrupt()
  config
);
```

> [手风琴] 完整示例
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import {
>   Command,
>   MemorySaver,
>   START,
>   END,
>   StateGraph,
>   StateSchema,
>   interrupt,
> } from "@langchain/langgraph";
> import * as z from "zod";
>
> const State = new StateSchema({
>   generatedText: z.string(),
> });
>
> const builder = new StateGraph(State)
>   .addNode("review", async (state) => {
>     // Ask a reviewer to edit the generated content
>     const updated = interrupt({
>       instruction: "Review and edit this content",
>       content: state.generatedText,
>     });
>     return { generatedText: updated };
>   })
>   .addEdge(START, "review")
>   .addEdge("review", END);
>
> const checkpointer = new MemorySaver();
> const graph = builder.compile({ checkpointer });
>
> const config = { configurable: { thread_id: "review-42" } };
> const initial = await graph.invoke({ generatedText: "Initial draft" }, config);
> console.log(initial.__interrupt__);
> // [{ value: { instruction: ..., content: ... } }]
>
> // Resume with the edited text from the reviewer
> const finalState = await graph.invoke(
>   new Command({ resume: "Improved draft after review" }),
>   config,
> );
> console.log(finalState.generatedText); // -> "Improved draft after review"
> ```

### 工具中断

您还可以将中断直接放置在工具函数中。这使得工具本身在调用时暂停以等待批准，并允许在执行工具调用之前进行人工审查和编辑。

首先，定义一个使用[⟦T99⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)的工具：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { tool } from "@langchain/core/tools";
import { interrupt } from "@langchain/langgraph";
import * as z from "zod";

const sendEmailTool = tool(
  async ({ to, subject, body }) => {
    // Pause before sending; payload surfaces in result.__interrupt__
    const response = interrupt({
      action: "send_email",
      to,
      subject,
      body,
      message: "Approve sending this email?",
    });

    if (response?.action === "approve") {
      // Resume value can override inputs before executing
      const finalTo = response.to ?? to;
      const finalSubject = response.subject ?? subject;
      const finalBody = response.body ?? body;
      return `Email sent to ${finalTo} with subject '${finalSubject}'`;
    }
    return "Email cancelled by user";
  },
  {
    name: "send_email",
    description: "Send an email to a recipient",
    schema: z.object({
      to: z.string(),
      subject: z.string(),
      body: z.string(),
    }),
  },
);
```

当您希望批准逻辑与工具本身一起存在时，这种方法非常有用，使其可以在图表的不同部分中重复使用。 LLM 可以自然地调用该工具，每当调用该工具时中断就会暂停执行，允许您批准、编辑或取消操作。

> [手风琴] 完整示例
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { tool } from "@langchain/core/tools";
> import { ChatAnthropic } from "@langchain/anthropic";
> import {
>   Command,
>   MemorySaver,
>   START,
>   END,
>   StateGraph,
>   StateSchema,
>   MessagesValue,
>   interrupt,
> } from "@langchain/langgraph";
> import { ToolNode } from "@langchain/langgraph/prebuilt";
> import { AIMessage } from "@langchain/core/messages";
> import * as z from "zod";
>
> const sendEmailTool = tool(
>   async ({ to, subject, body }) => {
>     // Pause before sending; payload surfaces in result.__interrupt__
>     const response = interrupt({
>       action: "send_email",
>       to,
>       subject,
>       body,
>       message: "Approve sending this email?",
>     });
>
>     if (response?.action === "approve") {
>       const finalTo = response.to ?? to;
>       const finalSubject = response.subject ?? subject;
>       const finalBody = response.body ?? body;
>       console.log("[sendEmailTool]", finalTo, finalSubject, finalBody);
>       return `Email sent to ${finalTo}`;
>     }
>     return "Email cancelled by user";
>   },
>   {
>     name: "send_email",
>     description: "Send an email to a recipient",
>     schema: z.object({
>       to: z.string(),
>       subject: z.string(),
>       body: z.string(),
>     }),
>   },
> );
>
> const model = new ChatAnthropic({ model: "claude-sonnet-4-6" }).bindTools([sendEmailTool]);
> const toolNode = new ToolNode([sendEmailTool]);
>
> const State = new StateSchema({
>   messages: MessagesValue,
> });
>
> const agent: typeof State.Node = async (state) => {
>   // LLM may decide to call the tool; interrupt pauses before sending
>   const response = await model.invoke(state.messages);
>   return { messages: [response] };
> };
>
> const shouldContinue = (state: typeof State.State) => {
>   // Route to the tools node if the LLM made a tool call
>   const lastMessage = state.messages.at(-1);
>   if (AIMessage.isInstance(lastMessage) && lastMessage.tool_calls?.length) {
>     return "tools";
>   }
>   return END;
> };
>
> const graphBuilder = new StateGraph(State)
>   .addNode("agent", agent)
>   .addNode("tools", toolNode)
>   .addEdge(START, "agent")
>   .addConditionalEdges("agent", shouldContinue, ["tools", END])
>   .addEdge("tools", "agent"); // Loop back after tools
>
> const checkpointer = new MemorySaver();
> const graph = graphBuilder.compile({ checkpointer });
>
> const config = { configurable: { thread_id: "email-workflow" } };
> const initial = await graph.invoke(
>   {
>     messages: [
>       { role: "user", content: "Send an email to alice@example.com about the meeting" },
>     ],
>   },
>   config,
> );
> console.log(initial.__interrupt__); // -> [{ value: { action: 'send_email', ... } }]
>
> // Resume with approval and optionally edited arguments
> const resumed = await graph.invoke(
>   new Command({
>     resume: { action: "approve", subject: "Updated subject" },
>   }),
>   config,
> );
> console.log(resumed.messages.at(-1)); // -> Tool result returned by send_email
> ```

### 验证人工输入

有时您需要验证人类的输入并重新提示该值是否无效。推荐的方法是调用`interrupt()` **每次节点调用一次**，从状态中存储错误消息的节点返回，并使用**条件边**循环回节点，直到提供有效值。> [!警告]
>
> **避免 `while True` + `interrupt()` 在单个节点内循环。** 因为节点在每次恢复时都从头重新运行（请参阅 [Rules of interrupts](#rules-of-interrupts)），多次调用 `interrupt()` 的循环会导致每个恢复重播所有先前的迭代：第一个恢复重播 1 次迭代，第二次重播 2 次迭代，依此类推。

正确的模式：

1. 将重新提示的问题存储在状态中（例如`pendingQuestion`）。
2. 在节点中，调用`interrupt()` **恰好一次**，从状态传递当前问题。
3. 如果答案无效，则返回更新后的`pendingQuestion`，以便下次调用重新提示。
4. 使用`addConditionalEdges`路由回节点，直到收集到有效值。

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { interrupt } from "@langchain/langgraph";

const getAgeNode: typeof State.Node = (state) => {
  const question = state.pendingQuestion ?? "What is your age?";
  const answer = interrupt(question); // called exactly once per invocation

  if (typeof answer === "number" && answer > 0) {
    return { age: answer, pendingQuestion: null };
  }
  return {
    pendingQuestion: `'${answer}' is not a valid age. Please enter a positive number.`,
  };
};

// builder.addConditionalEdges("collectAge", (state) =>
//   state.age !== null ? END : "collectAge"
// );
```

> [卡][View example trace](https://smith.langchain.com/public/5e37f3fe-f35e-4c25-877e-c5741e401376/r)
>
> 为此示例打开公共 LangSmith 运行。

在此示例中，无效答案会导致节点返回更新后的问题。在同一图运行期间，条件边再次调用该节点，并且此新调用在`interrupt()`处暂停。在稍后恢复时，节点仍会从头开始重新启动，因此 `interrupt()` 之前的任何代码都会再次运行。参见[Rules of interrupts](#rules-of-interrupts)。

> [手风琴] 完整示例
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import {
>   Command,
>   MemorySaver,
>   START,
>   END,
>   StateGraph,
>   StateSchema,
>   interrupt,
> } from "@langchain/langgraph";
> import * as z from "zod";
>
> const State = new StateSchema({
>   age: z.number().nullable(),
>   pendingQuestion: z.string().nullable(),
> });
>
> const builder = new StateGraph(State)
>   .addNode("collectAge", (state) => {
>     const question = state.pendingQuestion ?? "What is your age?";
>     const answer = interrupt(question); // called exactly once per invocation
>
>     if (typeof answer === "number" && answer > 0) {
>       return { age: answer, pendingQuestion: null };
>     }
>     return { pendingQuestion: `'${answer}' is not a valid age. Please enter a positive number.` };
>   })
>   .addEdge(START, "collectAge")
>   .addConditionalEdges("collectAge", (state) =>
>     state.age !== null ? END : "collectAge"
>   );
>
> const checkpointer = new MemorySaver();
> const graph = builder.compile({ checkpointer });
>
> const config = { configurable: { thread_id: "form-1" } };
> const first = await graph.invoke({ age: null, pendingQuestion: null }, config);
> console.log(first.__interrupt__); // -> [{ value: "What is your age?", ... }]
>
> // Provide invalid data; the node re-prompts via the conditional edge
> const retry = await graph.invoke(new Command({ resume: "thirty" }), config);
> console.log(retry.__interrupt__); // -> [{ value: "'thirty' is not a valid age...", ... }]
>
> // Provide valid data; route returns END and the graph finishes
> const final = await graph.invoke(new Command({ resume: 30 }), config);
> console.log(final.age); // -> 30
> ```

## 中断规则当您在节点内调用 [⟦T110⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 时，LangGraph 会引发异常，指示运行时暂停，从而暂停执行。该异常通过调用堆栈向上传播并被运行时捕获，通知图保存当前状态并等待外部输入。

当执行恢复时（在您提供请求的输入之后），运行时会从头开始重新启动整个节点 - 它不会从调用 [⟦T111⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 的确切行恢复。这意味着在 [⟦T112⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 之前运行的任何代码都将再次执行。因此，在处理中断时需要遵循一些重要规则，以确保它们按预期运行。

### 不要将 `interrupt` 调用包装在 try/catch 中

[⟦T114⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 在调用点暂停执行的方法是抛出一个特殊的异常。如果将 [⟦T115⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 调用包装在 try/catch 块中，您将捕获此异常，并且中断将不会传递回图表。

* ✅ 将 [⟦T116⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 调用与容易出错的代码分开
* ✅ 如果需要有条件地捕获错误

```typescript Separating logic theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ✅ Good: interrupting first, then handling error conditions separately
  const name = interrupt("What's your name?");
  try {
    await fetchData(); // This can fail
  } catch (err) {
    console.error(error);
  }
  return state;
}
```

```typescript Conditionally handling errors theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ✅ Good: re-throwing the exception will
  // allow the interrupt to be passed back to
  // the graph
  try {
    const name = interrupt("What's your name?");
    await fetchData(); // This can fail
  } catch (err) {
    if (error instanceof NetworkError) {
      console.error(error);
    }
    throw error;
  }
  return state;
}
```

* 🔴 不要将 [⟦T117⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 调用包装在裸露的 try/catch 块中

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async function nodeA(state: State) {
    // ❌ Bad: wrapping interrupt in bare try/catch will catch the interrupt exception
    try {
        const name = interrupt("What's your name?");
    } catch (err) {
        console.error(error);
    }
    return state;
}
```

### 失败的节点保留其恢复值当节点在 [⟦T118⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 返回后引发错误时，检查点将保留恢复值。即使您使用不同的值继续运行，该节点的下一次运行也会收到保存的值。例如，如果审阅者发送 `"approve"` 并且节点随后失败，则使用 `"deny"` 恢复仍会从 [⟦T122⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 返回 `"approve"`。

* 要使用相同的答案重试，请使用 `null` 和相同的线程 ID 调用图表。
* 要请求新答案，请捕获[⟦T124⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)返回后引发的错误（不要包装[⟦T125⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)调用本身），在状态中返回错误标志，并使用条件边再次调用节点。新的调用再次命中[⟦T126⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)，并且可以接受不同的恢复值。参见[Validating human input](#validating-human-input)。

如果某个值未通过 `responseSchema` 验证，请使用更正后的值再次恢复，而不是使用 `null`，后者可能会重放无效值。参见[Define an interrupt response schema](#define-an-interrupt-response-schema)。

### 不要在节点内重新排序 `interrupt` 调用

在单个节点中使用多个中断是很常见的，但是如果处理不仔细，这可能会导致意外的行为。当节点包含多个中断调用时，LangGraph 会保留特定于执行该节点的任务的恢复值列表。每当执行恢复时，它都会从节点的开头开始。对于遇到的每个中断，LangGraph 检查任务的恢复列表中是否存在匹配的值。匹配**严格基于索引**，因此节点内中断调用的顺序很重要。

* ✅ 保持 [⟦T130⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 调用在节点执行之间保持一致

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async function nodeA(state: State) {
    // ✅ Good: interrupt calls happen in the same order every time
    const name = interrupt("What's your name?");
    const age = interrupt("What's your age?");
    const city = interrupt("What's your city?");

    return {
        name,
        age,
        city
    };
}
```

* 🔴 不要有条件地跳过节点内的 [⟦T131⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 调用
* 🔴 不要使用跨执行不确定的逻辑来循环 [⟦T132⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 调用，包括 `while True` 验证循环。使用条件边代替（参见[Validating human input](#validating-human-input)）

```typescript Skipping interrupts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ❌ Bad: conditionally skipping interrupts changes the order
  const name = interrupt("What's your name?");

  // On first run, this might skip the interrupt
  // On resume, it might not skip it - causing index mismatch
  if (state.needsAge) {
    const age = interrupt("What's your age?");
  }

  const city = interrupt("What's your city?");

  return { name, city };
}
```

```typescript Looping interrupts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ❌ Bad: looping based on non-deterministic data
  // The number of interrupts changes between executions
  const results = [];
  for (const item of state.dynamicList || []) {  // List might change between runs
    const result = interrupt(`Approve ${item}?`);
    results.push(result);
  }

  return { results };
}
```

### 不要在 `interrupt` 调用中返回复数值

根据使用的检查指针，复杂值可能无法序列化（例如，您无法序列化函数）。为了使您的图表适应任何部署，最佳实践是仅使用可以合理序列化的值。

* ✅ 将简单的 JSON 可序列化类型传递给 [⟦T135⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)
* ✅ 传递具有简单值的字典/对象

```typescript Simple values theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ✅ Good: passing simple types that are serializable
  const name = interrupt("What's your name?");
  const count = interrupt(42);
  const approved = interrupt(true);

  return { name, count, approved };
}
```

```typescript Structured data theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ✅ Good: passing objects with simple values
  const response = interrupt({
    question: "Enter user details",
    fields: ["name", "email", "age"],
    currentValues: state.user || {}
  });

  return { user: response };
}
```

* 🔴不要将函数、类实例或其他复杂对象传递给[⟦T136⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)

```typescript Functions theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
function validateInput(value: string): boolean {
    return value.length > 0;
}

const nodeA: GraphNode<typeof State> = async (state) => {
  // ❌ Bad: passing a function to interrupt
  // The function cannot be serialized
  const response = interrupt({
    question: "What's your name?",
    validator: validateInput  // This will fail
  });
  return { name: response };
}
```

```typescript Class instances theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
class DataProcessor {
    constructor(private config: any) {}
}

const nodeA: GraphNode<typeof State> = async (state) => {
  const processor = new DataProcessor({ mode: "strict" });

  // ❌ Bad: passing a class instance to interrupt
  // The instance cannot be serialized
  const response = interrupt({
    question: "Enter data to process",
    processor: processor  // This will fail
  });
  return { result: response };
}
```### 在`interrupt`之前调用的副作用必须是幂等的

因为中断是通过重新运行调用它们的节点来工作的，所以在 [⟦T138⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 之前调用的副作用应该（理想情况下）是幂等的。对于上下文来说，幂等性意味着可以多次应用相同的操作，而不会改变初始执行之外的结果。

例如，您可能有一个 API 调用来更新节点内的记录。如果在调用之后调用[⟦T139⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)，则当节点恢复时它将重新运行多次，可能会覆盖初始更新或创建重复记录。

* ✅ 在[⟦T140⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)之前使用幂等操作
* ✅ 在 [⟦T141⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 调用之后放置副作用
* ✅ 如果可能，将副作用分离到单独的节点中
* ✅ 在长时间中断后，在变异副作用发生之前重新读取外部状态（价格、库存、政策）。不要假设暂停前的世界仍然有效。

在下面的批准后示例中，副作用仅在批准成功时运行。如果节点在提交副作用后但完成之前失败，重试该节点可以重复该效果。在外部系统中使用幂等操作或重复写入。

```typescript Idempotent operations theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ✅ Good: using upsert operation which is idempotent
  // Running this multiple times will have the same result
  await db.upsertUser({
    userId: state.userId,
    status: "pending_approval"
  });

  const approved = interrupt("Approve this change?");

  return { approved };
}
```

```typescript Side effects after interrupt theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ✅ Good: placing side effect after the interrupt
  // Approval gates this side effect; retries still need idempotency
  const approved = interrupt("Approve this change?");

  if (approved === true) {
    await db.createAuditLog({
      userId: state.userId,
      action: "approved"
    });
  }

  return { approved };
}
```

```typescript Separating into different nodes theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const approvalNode: GraphNode<typeof State> = async (state) => {
  // ✅ Good: only handling the interrupt in this node
  const approved = interrupt("Approve this change?");

  return { approved };
}

const notificationNode: GraphNode<typeof State> = async (state) => {
  // ✅ Good: side effect happens in a separate node
  // Approval gates this side effect; retries still need idempotency
  if (state.approved === true) {
    await sendNotification({
      userId: state.userId,
      status: "approved",
    });
  }

  return state;
}
```* 🔴[⟦T142⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)之前不要进行非幂等操作
* 🔴 在未检查记录是否存在的情况下不要创建新记录

```typescript Creating records theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ❌ Bad: creating a new record before interrupt
  // This will create duplicate records on each resume
  const auditId = await db.createAuditLog({
    userId: state.userId,
    action: "pending_approval",
    timestamp: new Date()
  });

  const approved = interrupt("Approve this change?");

  return { approved, auditId };
}
```

```typescript Appending to arrays theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const nodeA: GraphNode<typeof State> = async (state) => {
  // ❌ Bad: appending to an array before interrupt
  // This will add duplicate entries on each resume
  await db.appendToHistory(state.userId, "approval_requested");

  const approved = interrupt("Approve this change?");

  return { approved };
}
```

### 当批准存在于图表之外时

某些工作流程使用外部系统进行审批和作业执行。在这种情况下，请将恢复值视为操作员返回的确认，而不是批准决定本身。

* 在一个节点中提交受管理的作业，并在单独的中断之前检查其标识符。
* 在恢复时，观察该作业在外部系统中的状态。如果仍待批准，请再次致电[⟦T143⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)，而不是提交新作业。
* 如果权限在暂停期间可能发生变化，请在执行批准的操作之前确认该权限仍然被授予。如果撤销必须立即生效，请在提交效果的位置强制执行该检查。
* 如果请求发生变化，请提交新的受管作业，而不是通过恢复有效负载重写原始作业。

## 与称为函数的子图一起使用当调用节点内的子图时，父图将从调用子图并触发[⟦T144⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt)的**节点**开始处恢复执行。同样，**子图**也会从调用 [⟦T145⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 的节点的开头开始恢复。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
async function nodeInParentGraph(state: State) {
    someCode(); // <-- This will re-execute when resumed
    // Invoke a subgraph as a function.
    // The subgraph contains an `interrupt` call.
    const subgraphResult = await subgraph.invoke(someInput);
    // ...
}

async function nodeInSubgraph(state: State) {
    someOtherCode(); // <-- This will also re-execute when resumed
    const result = interrupt("What's your name?");
    // ...
}
```

## 使用中断进行调试

要调试和测试图形，您可以使用静态中断作为断点，一次单步执行一个节点的图形执行。静态中断在节点执行之前或之后的定义点触发。您可以在编译图表时通过指定 `interruptBefore` 和 `interruptAfter` 来设置这些。

> [!注意]
>
> **不**建议将静态中断用于人机交互工作流程。请改用 [⟦T148⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/interrupt) 函数。> [选项卡] 编译时
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> const graph = builder.compile({
>     interruptBefore: ["node_a"],  // [!code highlight]
>     interruptAfter: ["node_b", "node_c"],  // [!code highlight]
>     checkpointer,
> });
>
> // Pass a thread ID to the graph
> const config = {
>     configurable: {
>         thread_id: "some_thread"
>     }
> };
>
> // Run the graph until the breakpoint
> await graph.invoke(inputs, config); // [!code highlight]
>
> await graph.invoke(null, config);  // [!code highlight]
> ```
>
> 1. 断点在`compile`时间内设置。
> 2. `interruptBefore` 指定执行该节点之前应暂停执行的节点。
> 3. `interruptAfter` 指定该节点执行完毕后应暂停执行的节点。
> 4. 需要一个检查点来启用断点。
> 5. 运行图表直至遇到第一个断点。
> 6. 通过传入 `null` 作为输入来恢复图表。这将运行图表直到遇到下一个断点。

> [选项卡] 在运行时
>
> ```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> const config = {
>     interruptBefore: ["node_a"],  // [!code highlight]
>     interruptAfter: ["node_b", "node_c"],  // [!code highlight]
>     configurable: {
>         thread_id: "some_thread"
>     }
> };
>
> // Run the graph until the breakpoint
> await graph.invoke(inputs, config);
>
> // Resume the graph. Pass the same interrupt settings again.
> await graph.invoke(null, config);
> ```
>
> 1. 在每次 `invoke` 调用时传递 `interruptBefore` 和 `interruptAfter`。这些是运行时设置，不会在调用过程中持续存在。
> 2. `interruptBefore` 指定执行该节点之前应暂停执行的节点。
> 3. `interruptAfter` 指定该节点执行完毕后应暂停执行的节点。
> 4. 运行图表直至遇到第一个断点。
> 5. 通过传递`null`作为输入和相同的中断设置来恢复。该图运行直到下一个断点。如果在恢复时忽略中断设置，则执行将在没有这些断点的情况下继续。

> [!提示]
>
> 要调试中断，请使用[LangSmith](https://docs.langchain.com/langsmith/observability.md)。

### 使用LangSmith Studio在运行图表之前，您可以使用 [LangSmith Studio](https://docs.langchain.com/langsmith/studio.md) 在 UI 中的图表中设置静态中断。您还可以使用 UI 在执行过程中的任意时刻检查图形状态。

![image](https://mintcdn.com/langchain-5e9cc07a/dL5Sn6Cmy9pwtY0V/oss/images/static-interrupt.png?fit=max\&auto=format\&n=dL5Sn6Cmy9pwtY0V\&q=85\&s=5aa4e7cea2ab147cef5b4e210dd6c4a1)

***

[Connect these docs](https://docs.langchain.com/use-these-docs.md) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/interrupts.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。