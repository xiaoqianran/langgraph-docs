<!-- langgraph-docs: LangGraph overview | https://docs.langchain.com/oss/javascript/langgraph/overview -->

# LangGraph overview

Low-level orchestration framework and runtime for long-running, stateful agents

LangGraph is a low-level orchestration framework and runtime for long-running, stateful agents. You define workflows as graphs of shared state, nodes, and edges, and can mix deterministic steps with LLM-driven steps in the same graph.

LangGraph focuses on orchestration capabilities such as [durable execution](/oss/javascript/langgraph/persistence), [streaming](/oss/javascript/langgraph/streaming), and [human-in-the-loop](/oss/javascript/langgraph/interrupts). It does not prescribe prompts or agent architecture.

Before you start, learn the building blocks agents use, especially [models](/oss/javascript/langchain/models) and [tools](/oss/javascript/langchain/tools). Docs examples often use [LangChain](/oss/javascript/langchain/overview) for those integrations, but LangGraph does not require LangChain.

If you want a higher-level agent loop first, use [Deep Agents](/oss/javascript/deepagents/overview) or LangChain [agents](/oss/javascript/langchain/agents). Use LangGraph when you need explicit control over state and control flow.

**How LangChain products fit together**

* [Deep Agents](/oss/javascript/deepagents/overview) is an [agent harness](/oss/javascript/concepts/products#agent-harnesses-like-the-deep-agents-sdk): planning, subagents, filesystem tools, and context management on top of LangGraph.
* [LangChain](/oss/javascript/langchain/overview) is the agent framework: abstractions and integrations for models, tools, and agent loops.
* [LangGraph](/oss/javascript/langgraph/overview) is the orchestration runtime: durable execution, streaming, human-in-the-loop, and persistence.
* [LangSmith](/langsmith/observability) is the platform for tracing, evaluation, prompts, and deployment across frameworks.
* [LangSmith Engine](/langsmith/engine) detects issues in LangGraph agent traces and proposes fixes. You can open a pull request with the proposed fix from the Engine tab.
* [LangSmith Fleet](/langsmith/fleet/index) is the no-code agent builder for templates, integrations, and routine automation.

For a comparison of the open source stack, see [Frameworks, runtimes, and harnesses](/oss/javascript/concepts/products).

> [!TIP]
>
> The [`langchain-build-agent`](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-build-agent) skill helps your coding agent choose between Deep Agents, LangGraph, and LangChain and use their current APIs. To install it, see [LangSmith skills](/langsmith/skills).

## &#x20;Install

```bash npm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
npm install @langchain/langgraph @langchain/core
```

```bash pnpm theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
pnpm add @langchain/langgraph @langchain/core
```

```bash yarn theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
yarn add @langchain/langgraph @langchain/core
```

```bash bun theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
bun add @langchain/langgraph @langchain/core
```

Create a minimal graph:

```typescript theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { StateSchema, MessagesValue, type GraphNode, StateGraph, START, END } from "@langchain/langgraph";

const State = new StateSchema({
  messages: MessagesValue,
});

const mockLlm: GraphNode<typeof State> = (state) => {
  return { messages: [{ role: "ai", content: "hello world" }] };
};

const graph = new StateGraph(State)
  .addNode("mock_llm", mockLlm)
  .addEdge(START, "mock_llm")
  .addEdge("mock_llm", END)
  .compile();

await graph.invoke({ messages: [{ role: "user", content: "hi!" }] });
```

For a full calculator agent, see the [LangGraph quickstart](/oss/javascript/langgraph/quickstart).

## Capabilities

LangGraph provides the runtime primitives for stateful, long-running workflows. It does not abstract prompts or force a fixed agent architecture.

* **Deterministic and agentic steps**: Combine hand-coded nodes with model-driven nodes in one graph.
* [**Persistence**](/oss/javascript/langgraph/persistence): Checkpoint state and resume after failures or pauses.
* [**Human-in-the-loop**](/oss/javascript/langgraph/interrupts): Pause execution, inspect or edit state, then continue.
* [**Memory**](/oss/javascript/concepts/memory): Short-term thread state and longer-term memory across sessions.
* [**Streaming**](/oss/javascript/langgraph/streaming): Stream tokens, state updates, and other events as the graph runs.

## Integrations, deployment, and observability

LangGraph works on its own. However, you can also pair it with other LangChain products:

> [card] [LangChain](/oss/javascript/langchain/overview)
>
> Integrations and agent abstractions built on LangGraph.

> [card] [LangSmith Agent Server](/langsmith/deploy-overview)
>
> Deploy and scale stateful agents, with visual prototyping in Studio.

> [card] [LangSmith Observability](/langsmith/observability)
>
> Trace requests, evaluate outputs, and monitor deployments.

## See also

* [LangGraph quickstart](/oss/javascript/langgraph/quickstart)
* [Graph API overview](/oss/javascript/langgraph/graph-api)
* [Frameworks, runtimes, and harnesses](/oss/javascript/concepts/products)
* [Incorporate existing code and other frameworks](/langsmith/deploy-other-frameworks) (wrap a non-LangGraph agent for LangSmith Agent Server)

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/overview.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).