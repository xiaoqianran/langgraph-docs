<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: Deployment | https://docs.langchain.com/oss/javascript/langgraph/deploy -->

# 部署

使用 LangSmith 云将 LangGraph 代理部署到生产环境。

当您准备好将 LangGraph 代理部署到生产环境时，请选择适合您的堆栈的托管模型。 **[LangSmith Cloud](/langsmith/deploy-to-cloud)** 为有状态、长期运行的代理提供完全托管的基础设施，具有持久状态和后台执行。

对于全栈示例，请将 LangSmith 代理服务器与 [Vite + React UI](/langsmith/deploy-vite-langsmith) 配对。

> [!提示]
>
> LangSmith 提供云之外的多种部署选项，包括 [hybrid](/langsmith/hybrid)、[standalone servers](/langsmith/deploy-standalone-server) 和 [self-hosted with control plane](/langsmith/deploy-with-control-plane)。欲了解更多信息，请参阅[Deploy agents](/langsmith/deploy-overview)。

## LangSmith 云

本节介绍如何将代理从 GitHub 存储库部署到 LangSmith 云。 LangSmith 处理基础设施、扩展和运营问题。

### 先决条件

在开始之前，请确保您具备以下条件：

* [GitHub account](https://github.com/)
* A [LangSmith account](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-langgraph-deploy)（免费报名）

### 部署你的代理

#### 1. 在 GitHub 上创建存储库

您的应用程序的代码必须驻留在 GitHub 存储库中才能部署在 LangSmith 上。支持公共和私有存储库。对于本快速入门，首先按照 [local server setup guide](/oss/javascript/langgraph/studio#set-up-local-agent-server) 确保您的应用与 LangGraph 兼容。然后，将您的代码推送到存储库。

#### 2. 部署到LangSmith

**1.导航到代理服务器**登录[LangSmith](https://smith.langchain.com?utm_source=docs\&utm_medium=cta\&utm_campaign=langsmith-signup\&utm_content=oss-langgraph-deploy)。在左侧边栏中，选择 **代理服务器**。

**2.创建代理服务器**

单击 **+ 代理服务器** 按钮。将打开一个窗格，您可以在其中填写必填字段。

**3.链接存储库**

如果您是首次使用或添加之前未连接过的私有存储库，请单击 **添加新帐户** 按钮并按照说明连接您的 GitHub 帐户。

**4.部署存储库**

选择您的应用程序的存储库。单击**提交**进行部署。这可能需要大约 15 分钟才能完成。您可以在 **代理服务器详细信息** 视图中检查状态。

#### 3. 在 Studio 中测试您的应用程序

部署您的应用程序后：

1. 选择您刚刚创建的代理服务器以查看更多详细信息。
2. 单击右上角的 **Studio** 按钮。 Studio 将打开并显示您的图表。

#### 4. 获取代理服务器的 API URL

在 LangSmith 的 **代理服务器详细信息** 视图中，找到 **URL** 行。单击 **复制代理服务器 URL** 将地址复制到剪贴板。

#### 5. 测试 API

您现在可以测试 API：

> [选项卡] TypeScript
>
> 1.安装LangGraph SDK：
>
> ```shell theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> npm install @langchain/langgraph-sdk
> ```
>
> 2. 向代理发送消息：
>
> ```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> import { Client } from "@langchain/langgraph-sdk";
>
> const client = new Client({ apiUrl: "your-deployment-url", apiKey: "your-langsmith-api-key" });
>
> const streamResponse = client.runs.stream(
>   null,    // Threadless run
>   "agent", // Name of agent. Defined in langgraph.json.
>   {
>     input: {
>       "messages": [
>         { "role": "user", "content": "What is LangGraph?"}
>       ]
>     },
>     streamMode: "messages",
>   }
> );
>
> for await (const chunk of streamResponse) {
>   console.log(`Receiving new event of type: ${chunk.event}...`);
>   console.log(JSON.stringify(chunk.data));
>   console.log("\n\n");
> }
> ```> [选项卡] 休息API
>
> ```bash theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
> curl -s --request POST \
>     --url <DEPLOYMENT_URL>/runs/stream \
>     --header 'Content-Type: application/json' \
>     --header "X-Api-Key: <LANGSMITH API KEY> \
>     --data "{
>         \"assistant_id\": \"agent\", `# Name of agent. Defined in langgraph.json.`
>         \"input\": {
>             \"messages\": [
>                 {
>                     \"role\": \"human\",
>                     \"content\": \"What is LangGraph?\"
>                 }
>             ]
>         },
>         \"stream_mode\": \"updates\"
>     }"
> ```

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/deploy.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。