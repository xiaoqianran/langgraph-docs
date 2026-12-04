<!-- langgraph-docs: Build a chat UI | https://docs.langchain.com/oss/javascript/langgraph/ui -->

# Build a chat UI

Connect a chat UI to your agent with useStream and a component library such as AI Elements or CopilotKit

Connect your agent to a chat UI with [`useStream`](https://reference.langchain.com/javascript/langchain-react/index/useStream), then render it with one of the component libraries below. `useStream` works with both [local](/oss/javascript/langgraph/studio#set-up-local-agent-server) and [deployed](/oss/javascript/langgraph/deploy) agents. For patterns like tool calls, human-in-the-loop, and time travel, see the [frontend overview](/oss/javascript/langgraph/frontend/overview).

## Component libraries

> [card] [AI Elements](/oss/javascript/langchain/frontend/integrations/ai-elements)
>
> Composable shadcn/ui-based components for AI chat. Drop in `Conversation`, `Message`, `Tool`, and `Reasoning` and wire them directly to `stream.messages`.

> [card] [CopilotKit](/oss/javascript/langchain/frontend/integrations/copilotkit)
>
> Full AI chat runtime with structured generative UI support. Add a custom CopilotKit endpoint to your LangGraph deployment, then render dynamic component trees in React.

> [card] [assistant-ui](/oss/javascript/langchain/frontend/integrations/assistant-ui)
>
> Headless React framework with a full runtime layer. Bridge `useStream` to `AssistantRuntimeProvider` via the `useExternalStoreRuntime` adapter.

> [card] [OpenUI](/oss/javascript/langchain/frontend/integrations/openui)
>
> Generative UI library that lets the agent produce complete, interactive dashboards in a declarative component DSL. Purpose-built for data-rich, report-style UIs.

***

[Connect these docs](/use-these-docs) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/ui.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).