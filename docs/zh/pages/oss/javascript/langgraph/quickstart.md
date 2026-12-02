<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: Quickstart | https://docs.langchain.com/oss/javascript/langgraph/quickstart -->

# 快速入门

本快速入门演示了如何使用 LangGraph Graph API 构建计算器代理。

已经有代理并想要部署它？参见[LangSmith Agent Server](/langsmith/agent-server)。

> [!提示]
>
> **使用人工智能编码助手？**
>
> * 安装 [LangChain Docs MCP servers](/use-these-docs) 以使您的代理能够访问最新的 LangChain 文档和示例。
>
> 连接 LangChain 文档 MCP 服务器
>
> 将两个 LangChain 文档 MCP 服务器连接到我的编码代理，以便它可以查找当前的 LangChain、LangGraph 和 LangSmith 文档和 API 参考。
>
> 要添加的服务器：
>
> * `docs-langchain`: [https://docs.langchain.com/mcp](https://docs.langchain.com/mcp)
> * `reference-langchain`: [https://reference.langchain.com/mcp](https://reference.langchain.com/mcp)
>
> 检测我正在使用的代理或编辑器（Claude Code、Cursor、Codex CLI、Claude Desktop、Deep Agents Code、VS Code、Antigravity 或其他 MCP 兼容客户端）。使用 [https://docs.langchain.com/use-these-docs.md](https://docs.langchain.com/use-these-docs.md) 中的匹配设置：
>
> * Claude 代码：`claude mcp add --transport http` 对于每个服务器（默认情况下项目范围；仅当我要求全局访问时才使用`--scope user`）。
> * Codex CLI：`codex mcp add` 以及每个服务器 URL。
> * 光标、Deep Agents 代码、VS 代码或反重力：使用该页面上为我的客户显示的字段名称将两个条目合并到 MCP 设置 JSON 中。
> * Claude Desktop：在“设置”>“连接器”下添加两个 URL。
>> 不要发明备用 MCP URL。配置后，确认两台服务器均已列出并且可访问。
> * 安装 [LangChain Skills](https://github.com/langchain-ai/langchain-skills) 以提高代理在 LangChain 生态系统任务上的性能。
>
> 安装LangChain技巧
>
> 为我的编码代理安装 LangChain 技能，以便它可以更好地执行 LangChain、LangGraph、Deep Agents 和 LangSmith 跟踪和评估任务。
>
> 检测我正在使用的编码代理，然后从[https://github.com/langchain-ai/langchain-skills](https://github.com/langchain-ai/langchain-skills)安装。
>
> 更喜欢该插件。它将技能与 LangChain 文档和 API 参考 MCP 服务器捆绑在一起：
>
> * 克劳德代码：运行`claude plugin install langchain-skills --marketplace langchain-ai/langchain-skills`。在 v2.1.292 之前的 Claude Code 版本上，在会话中运行 `/plugin marketplace add langchain-ai/langchain-skills`，然后运行 ​​`/plugin install langchain-skills@langchain-skills`。
> * Codex：运行`codex plugin marketplace add langchain-ai/langchain-skills`，然后运行`codex plugin add langchain-skills@langchain-skills`。
> * Deep Agents 代码：运行`dcode plugin marketplace add langchain-ai/langchain-skills`，然后运行`dcode plugin install langchain-skills@langchain-skills`。
>
> 对于支持代理技能的任何其他代理，仅安装技能：
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
>   npx skills add langchain-ai/langchain-skills --skill '*' --yes
>   ```
>
> 如果我要求全局安装，请添加`--global`。如果我已经拥有已弃用的 `langsmith-skills` 存储库中的技能，请首先按照存储库自述文件中的迁移步骤删除它们。
>
> 不要发明备用技能包名称或安装 URL。安装后，告诉我启动新的代理会话，然后确认技能可用。

## 先决条件在开始之前，请确保您拥有模型提供商（例如 Gemini、Anthropic、OpenAI）提供的 API 密钥。
请参阅 [chat model integrations](/oss/javascript/integrations/chat) 了解所有可用的提供商。

如果您使用 [LangSmith Gateway](/langsmith/llm-gateway)，则可以使用 [bring your own provider keys](/langsmith/llm-gateway-quickstart) 或使用 [Gateway Credits](/langsmith/llm-gateway-credits) 在没有提供者密钥的情况下访问模型。

## 设置

安装 `@langchain/langgraph`、`@langchain/core`、`@langchain/anthropic`、`langchain` 和 `zod`：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install @langchain/langgraph @langchain/core @langchain/anthropic langchain zod
```

此示例使用Anthropic。在 shell 或 `.env` 文件中设置 API 密钥：

```bash Shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export ANTHROPIC_API_KEY="your-api-key"
```

```bash .env theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
ANTHROPIC_API_KEY=your-api-key
```

要使用其他提供程序，请参阅 [chat model integrations](/oss/javascript/integrations/chat) 并在后续步骤中调整模型初始化。

## 构建代理

模型可以调用工具，然后代理再次调用模型，直到返回最终答案。

创建一个文件。在上一步下方添加每个步骤的代码。

有关概念信息，请参阅[Graph API overview](/oss/javascript/langgraph/graph-api)。

构建 LangGraph 图形 API 计算器快速入门

按照 LangGraph 快速入门，在此工作目录中使用 Graph API 构建 LangGraph 计算器代理。

## 第 1 步：阅读指南

检测该项目是否使用Python或TypeScript/JavaScript。获取并关注匹配的页面；将其视为包名称、模型字符串和代码的真实来源：

* Python：[https://docs.langchain.com/oss/python/langgraph/quickstart.md](https://docs.langchain.com/oss/python/langgraph/quickstart.md)
* 打字稿：[https://docs.langchain.com/oss/javascript/langgraph/quickstart.md](https://docs.langchain.com/oss/javascript/langgraph/quickstart.md)

## 第二步：安装依赖项使用本项目中已使用的包管理器安装本快速入门所需的包。

## 步骤 3：配置模型凭据

本快速入门默认使用 Anthropic。检查是否设置了`ANTHROPIC_API_KEY`。如果不是，则要求用户创建一个密钥并将其设置在 shell 或 `.env` 文件中，然后停止并等待确认。请勿发明、硬编码或提交 API 密钥。如果用户更喜欢集成文档中的另一个聊天模型提供程序，请在确认后相应地调整示例。

## 步骤 4：实现计算器代理

定义工具和模型，然后定义图形 API 状态、节点、边以及指南中编译的图形。

## 步骤 5：可选 LangSmith 追踪

询问用户是否想要跟踪。如果是，请他们自行设置`LANGSMITH_TRACING=true`和`LANGSMITH_API_KEY`。不要发明 LangSmith 钥匙。

## 第 6 步：运行代理

根据指南中的示例算术查询调用代理并打印最终结果。

## 规则* 请关注本快速入门。除非用户要求，否则不要添加部署、评估或不相关的框架。
* 更喜欢所获取的指南中显示的结构，而不是发明不同的代理模式。
* 当秘密、提供商选择或项目约定不清楚时，询问而不是猜测。

## 1.定义工具和模型

此示例使用 Claude Sonnet 模型并定义加法、乘法和除法工具。

为代理创建文件（`agent.py` 或 `agent.ts`）。添加以下内容：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { ChatAnthropic } from "@langchain/anthropic";
import { tool } from "@langchain/core/tools";
import * as z from "zod";

const model = new ChatAnthropic({
  model: "claude-sonnet-4-6",
  temperature: 0,
});

// Define tools
const add = tool(({ a, b }) => a + b, {
  name: "add",
  description: "Add two numbers",
  schema: z.object({
    a: z.number().describe("First number"),
    b: z.number().describe("Second number"),
  }),
});

const multiply = tool(({ a, b }) => a * b, {
  name: "multiply",
  description: "Multiply two numbers",
  schema: z.object({
    a: z.number().describe("First number"),
    b: z.number().describe("Second number"),
  }),
});

const divide = tool(({ a, b }) => a / b, {
  name: "divide",
  description: "Divide two numbers",
  schema: z.object({
    a: z.number().describe("First number"),
    b: z.number().describe("Second number"),
  }),
});

// Augment the LLM with tools
const toolsByName = {
  [add.name]: add,
  [multiply.name]: multiply,
  [divide.name]: divide,
};
const tools = Object.values(toolsByName);
const modelWithTools = model.bindTools(tools);
```

## 2. 定义状态

该图的状态存储消息和 LLM 调用的数量。

在工具和模型下面添加以下内容：

> [!提示]
>
> LangGraph 中的状态在代理执行期间持续存在。
>
> `MessagesValue` 使用内置减速器附加消息。 `llmCalls` 字段使用 `ReducedValue` 和 `(x, y) => x + y` 来累加计数。

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import {
  StateGraph,
  StateSchema,
  MessagesValue,
  ReducedValue,
  GraphNode,
  ConditionalEdgeRouter,
  START,
  END,
} from "@langchain/langgraph";
import { z } from "zod/v4";

const MessagesState = new StateSchema({
  messages: MessagesValue,
  llmCalls: new ReducedValue(
    z.number().default(0),
    { reducer: (x, y) => x + y }
  ),
});
```

## 3.定义模型节点

模型节点调用LLM并决定是否调用工具。

在状态架构下方添加以下内容：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { SystemMessage } from "@langchain/core/messages";

const llmCall: GraphNode<typeof MessagesState> = async (state) => {
  const response = await modelWithTools.invoke([
    new SystemMessage(
      "You are a helpful assistant tasked with performing arithmetic on a set of inputs."
    ),
    ...state.messages,
  ]);
  return {
    messages: [response],
    llmCalls: 1,
  };
};
```

## 4.定义工具节点

工具节点调用工具并返回结果。

在模型节点下添加以下内容：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { AIMessage, ToolMessage } from "@langchain/core/messages";

const toolNode: GraphNode<typeof MessagesState> = async (state) => {
  const lastMessage = state.messages.at(-1);

  if (lastMessage == null || !AIMessage.isInstance(lastMessage)) {
    return { messages: [] };
  }

  const result: ToolMessage[] = [];
  for (const toolCall of lastMessage.tool_calls ?? []) {
    const tool = toolsByName[toolCall.name];
    const observation = await tool.invoke(toolCall);
    result.push(observation);
  }

  return { messages: result };
};
```

## 5.定义结束逻辑条件边函数路由到工具节点或末尾，具体取决于 LLM 是否进行了工具调用。

在工具节点下添加以下内容：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const shouldContinue: ConditionalEdgeRouter<{ InputSchema: typeof MessagesState; Nodes: "toolNode" }> = (state) => {
  const lastMessage = state.messages.at(-1);

  // Check if it's an AIMessage before accessing tool_calls
  if (!lastMessage || !AIMessage.isInstance(lastMessage)) {
    return END;
  }

  // If the LLM makes a tool call, then perform an action
  if (lastMessage.tool_calls?.length) {
    return "toolNode";
  }

  // Otherwise, we stop (reply to the user)
  return END;
};
```

## 6. 构建并编译代理

在路由功能下面添加以下内容。使用 [⟦T44⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/StateGraph) 构建图表并使用 [⟦T45⟧](https://reference.langchain.com/javascript/langchain-langgraph/index/StateGraph/compile) 进行编译：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const agent = new StateGraph(MessagesState)
  .addNode("llmCall", llmCall)
  .addNode("toolNode", toolNode)
  .addEdge(START, "llmCall")
  .addConditionalEdges("llmCall", shouldContinue, ["toolNode", END])
  .addEdge("toolNode", "llmCall")
  .compile();
```

## 7. 设置 LangSmith 追踪

[LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-langgraph-quickstart) 显示代理运行时的工具调用和模型响应。

此步骤是可选的。在 [smith.langchain.com](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-langgraph-quickstart) 注册，创建 API 密钥，并在运行代理之前在 shell 中设置这些环境变量：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
export LANGSMITH_TRACING=true
export LANGSMITH_API_KEY="your-langsmith-api-key"
```

## 8. 运行代理

在编译后的图表下方添加以下内容：

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { HumanMessage } from "@langchain/core/messages";

const result = await agent.invoke({
  messages: [new HumanMessage("Add 3 and 4.")],
});

for (const message of result.messages) {
  console.log(`[${message.type}]: ${message.text}`);
}
```

运行文件：

```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npx tsx agent.ts
```

您应该看到人工消息、对 `add` 的工具调用、工具结果 `7` 以及最终的助理回复。确切的文本因型号而异，但工具结果是`7`。

要检查您的文件，请将其与完整示例进行比较：

> [手风琴] 完整代码示例
>
> ```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { ChatAnthropic } from "@langchain/anthropic";
> import { tool } from "@langchain/core/tools";
> import {
>   StateGraph,
>   StateSchema,
>   MessagesValue,
>   ReducedValue,
>   GraphNode,
>   ConditionalEdgeRouter,
>   START,
>   END,
> } from "@langchain/langgraph";
> import { SystemMessage, AIMessage, ToolMessage, HumanMessage } from "@langchain/core/messages";
> import * as z from "zod";
>
> // Step 2: Define tools and model
>
> let model = new ChatAnthropic({
>   model: "claude-sonnet-4-6",
>   temperature: 0,
> });
>
> // Define tools
> const add = tool(({ a, b }) => a + b, {
>   name: "add",
>   description: "Add two numbers",
>   schema: z.object({
>     a: z.number().describe("First number"),
>     b: z.number().describe("Second number"),
>   }),
> });
>
> const multiply = tool(({ a, b }) => a * b, {
>   name: "multiply",
>   description: "Multiply two numbers",
>   schema: z.object({
>     a: z.number().describe("First number"),
>     b: z.number().describe("Second number"),
>   }),
> });
>
> const divide = tool(({ a, b }) => a / b, {
>   name: "divide",
>   description: "Divide two numbers",
>   schema: z.object({
>     a: z.number().describe("First number"),
>     b: z.number().describe("Second number"),
>   }),
> });
>
> // Augment the LLM with tools
> const toolsByName = {
>   [add.name]: add,
>   [multiply.name]: multiply,
>   [divide.name]: divide,
> };
> const tools = Object.values(toolsByName);
> const modelWithTools = model.bindTools(tools);
>
> // Step 3: Define state
>
> const MessagesState = new StateSchema({
>   messages: MessagesValue,
>   llmCalls: new ReducedValue(
>     z.number().default(0),
>     { reducer: (x, y) => x + y }
>   ),
> });
>
> // Step 4: Define model node
>
> const llmCall: GraphNode<typeof MessagesState> = async (state) => {
>   return {
>     messages: [await modelWithTools.invoke([
>       new SystemMessage(
>         "You are a helpful assistant tasked with performing arithmetic on a set of inputs."
>       ),
>       ...state.messages,
>     ])],
>     llmCalls: 1,
>   };
> };
>
> // Step 5: Define tool node
>
> const toolNode: GraphNode<typeof MessagesState> = async (state) => {
>   const lastMessage = state.messages.at(-1);
>
>   if (lastMessage == null || !AIMessage.isInstance(lastMessage)) {
>     return { messages: [] };
>   }
>
>   const result: ToolMessage[] = [];
>   for (const toolCall of lastMessage.tool_calls ?? []) {
>     const tool = toolsByName[toolCall.name];
>     const observation = await tool.invoke(toolCall);
>     result.push(observation);
>   }
>
>   return { messages: result };
> };
>
> // Step 6: Define end logic
>
> const shouldContinue: ConditionalEdgeRouter<{ InputSchema: typeof MessagesState; Nodes: "toolNode" }> = (state) => {
>   const lastMessage = state.messages.at(-1);
>
>   // Check if it's an AIMessage before accessing tool_calls
>   if (!lastMessage || !AIMessage.isInstance(lastMessage)) {
>     return END;
>   }
>
>   // If the LLM makes a tool call, then perform an action
>   if (lastMessage.tool_calls?.length) {
>     return "toolNode";
>   }
>
>   // Otherwise, we stop (reply to the user)
>   return END;
> };
>
> // Step 7: Build and compile the agent
>
> const agent = new StateGraph(MessagesState)
>   .addNode("llmCall", llmCall)
>   .addNode("toolNode", toolNode)
>   .addEdge(START, "llmCall")
>   .addConditionalEdges("llmCall", shouldContinue, ["toolNode", END])
>   .addEdge("toolNode", "llmCall")
>   .compile();
>
> // Step 8: Set up LangSmith tracing (optional)
> // export LANGSMITH_TRACING=true
> // export LANGSMITH_API_KEY="your-langsmith-api-key"
>
> // Step 9: Run the agent
> const result = await agent.invoke({
>   messages: [new HumanMessage("Add 3 and 4.")],
> });
>
> for (const message of result.messages) {
>   console.log(`[${message.type}]: ${message.text}`);
> }
> ```
>
>>【卡牌】[View example trace](https://smith.langchain.com/public/000c8e3b-4af4-47fb-bb34-48f82ff376a3/r)
>>
>> 为此示例打开公共 LangSmith 运行。

## 后续步骤

您现在有一个正在工作的计算器代理。继续以下主题之一：* **使用 Graph API 构建**：[Build checklist for the Graph API](/oss/javascript/langgraph/use-graph-api) 和 [Thinking in the Graph API](/oss/javascript/langgraph/thinking-in-graph-api)。
* **添加持久性**：使用[checkpointer](/oss/javascript/langgraph/persistence)，以便运行可以跨会话暂停和恢复。
* **添加人机交互**：使用 [interrupts](/oss/javascript/langgraph/interrupts) 暂停以进行批准或编辑。
* **流结果**：按照 [streaming](/oss/javascript/langgraph/streaming) 获取令牌和状态更新。
* **深入**：[Workflows and agents](/oss/javascript/langgraph/workflows-agents)。
* **部署**：使用 [LangSmith Agent Server](/langsmith/agent-server) 托管代理。
* **评估**：使用 [LangSmith evaluation](/langsmith/evaluation-quickstart) 测试行为。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/quickstart.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。