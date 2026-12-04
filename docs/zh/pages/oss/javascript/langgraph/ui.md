<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: Build a chat UI | https://docs.langchain.com/oss/javascript/langgraph/ui -->

# 构建一个聊天界面

使用 useStream 和组件库（例如 AI Elements 或 CopilotKit）将聊天 UI 连接到您的代理

使用 [⟦T0⟧](https://reference.langchain.com/javascript/langchain-react/index/useStream) 将您的代理连接到聊天 UI，然后使用下面的组件库之一进行渲染。 `useStream` 可与 [local](/oss/javascript/langgraph/studio#set-up-local-agent-server) 和 [deployed](/oss/javascript/langgraph/deploy) 代理配合使用。对于工具调用、人机交互和时间旅行等模式，请参阅[frontend overview](/oss/javascript/langgraph/frontend/overview)。

## 组件库

> [卡][AI Elements](/oss/javascript/langchain/frontend/integrations/ai-elements)
>
> 用于 AI 聊天的可组合的基于 shadcn/ui 的组件。放入 `Conversation`、`Message`、`Tool` 和 `Reasoning`，并将它们直接连接到 `stream.messages`。

> [卡][CopilotKit](/oss/javascript/langchain/frontend/integrations/copilotkit)
>
> 完整的人工智能聊天运行时，具有结构化生成 UI 支持。将自定义 CopilotKit 端点添加到您的 LangGraph 部署中，然后在 React 中渲染动态组件树。

> [卡][assistant-ui](/oss/javascript/langchain/frontend/integrations/assistant-ui)
>
> 具有完整运行时层的 Headless React 框架。通过 `useExternalStoreRuntime` 适配器将 `useStream` 桥接到 `AssistantRuntimeProvider`。

> [卡][OpenUI](/oss/javascript/langchain/frontend/integrations/openui)
>
> 生成式 UI 库，使代理可以在声明性组件 DSL 中生成完整的交互式仪表板。专为数据丰富的报告式 UI 而构建。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/ui.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。