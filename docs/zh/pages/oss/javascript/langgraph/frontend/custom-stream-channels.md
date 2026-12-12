<!-- langgraph-docs: machine-translated zh-CN from English source -->

<!-- langgraph-docs: Custom stream channels | https://docs.langchain.com/oss/javascript/langgraph/frontend/custom-stream-channels -->

# 自定义流媒体频道

将自定义服务器端数据流式传输到前端并使用 useChannel 和 useChannelEffect 读取它

LangGraph 代理传输的不仅仅是消息和工具调用。节点或工具可以
使用图表的流编写器编写自己的结构化数据，该流编写器会对其进行流式传输
在`custom`流模式下。前端使用两个选择器读取这些事件
钩子：[⟦T7⟧](https://reference.langchain.com/javascript/langchain-react/useChannel)保留要渲染的事件缓冲区，并且
`useChannelEffect` 为每个事件调用一个函数。

下面的示例是一个客户支持代理，其工具会编辑 PII（电子邮件、
之前的结果中的电话号码、SSN、卡号、IP 地址）
返回它们，因此模型和浏览器都看不到它。每个工具都写
它删除了自定义流中的内容，侧面板呈现正在运行的内容
实时计数。

## 自定义数据如何流动

自定义数据有两端。在服务器上，节点或工具通过任何
图表流编写器的 JSON 可序列化值。在客户端上，
`useChannel` 和 `useChannelEffect` 将每个值作为事件接收
`custom`频道。有关流编写器的更多信息，请参阅
[Custom data](/oss/javascript/langgraph/streaming#custom-data)。

在示例中，`redact` 帮助程序清理工具的结果并写入它的内容
删除：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import type { LangGraphRunnableConfig } from "@langchain/langgraph";
import { createAgent, tool } from "langchain";
import { z } from "zod";

type PiiType = "email" | "phone" | "ssn" | "credit_card" | "ip_address";

export type RedactionStatsEvent = {
  kind: "redaction-stats";
  tool: string;
  at: number;
  delta: Partial<Record<PiiType, number>>;
};

const PII_RULES: { type: PiiType; pattern: RegExp; replacement: string }[] = [
  {
    type: "email",
    pattern: /\b[A-Za-z0-9._%+-]+@([A-Za-z0-9.-]+\.[A-Za-z]{2,})\b/g,
    replacement: "[REDACTED_EMAIL]@$1",
  },
  { type: "ssn", pattern: /\b\d{3}-\d{2}-\d{4}\b/g, replacement: "[REDACTED_SSN]" },
  // Phone, card, and IP address rules follow the same shape.
];

const CUSTOMERS: Record<string, string> = {
  "CUST-1042": "Jordan Ellis\nEmail: jordan.ellis@acme-retail.io\nSSN: 521-44-8821",
};

function redact(toolName: string, text: string, config: LangGraphRunnableConfig) {
  const delta: RedactionStatsEvent["delta"] = {};
  let redacted = text;
  for (const rule of PII_RULES) {
    const found = redacted.match(rule.pattern)?.length ?? 0;
    if (found === 0) continue;
    delta[rule.type] = found;
    redacted = redacted.replace(rule.pattern, rule.replacement);
  }
  if (Object.keys(delta).length > 0) {
    const event: RedactionStatsEvent = {
      kind: "redaction-stats",
      tool: toolName,
      at: Date.now(),
      delta,
    };
    config.writer?.(event);
  }
  return redacted;
}

const lookupCustomer = tool(
  async ({ customer_id }, config: LangGraphRunnableConfig) => {
    const record = CUSTOMERS[customer_id.toUpperCase()] ?? "";
    return { customer_id, record: redact("lookup_customer", record, config) };
  },
  {
    name: "lookup_customer",
    description: "Fetch a customer profile by ID (contact, billing card, SSN, IP).",
    schema: z.object({ customer_id: z.string() }),
  },
);

export const agent = createAgent({
  model: "anthropic:claude-haiku-4-5",
  tools: [lookupCustomer],
});
```预览版中的代理还有另外三个工具，用于计费历史记录、支持
票证和帐户位于同一电子邮件域。每个人都会编辑其结果
同样的方式。

有效负载是工具写入的任何内容。下面的客户端示例阅读了此内容
形状：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
type PiiType = "email" | "phone" | "ssn" | "credit_card" | "ip_address";

type RedactionStatsEvent = {
  kind: "redaction-stats";
  tool: string;
  at: number;
  delta: Partial<Record<PiiType, number>>;
};
```

## 设置`useStream`

像往常一样连接[⟦T14⟧](https://reference.langchain.com/javascript/langchain-react/index/useStream)，并在同一个中调用通道钩子
组件。通道钩子在安装时接收事件，因此旁边的钩子
`useStream` 从头开始查看每次运行。

> [!注意]
>
> 代码示例使用 `useStream<typeof myAgent>` 来实现类型安全的流状态。请参阅 [Python](/oss/python/langchain/frontend/overview#type-inference) 或 [JavaScript](/oss/javascript/langchain/frontend/overview#type-inference) 后端的类型推断。

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { useMemo, useState } from "react";
import { useChannel, useChannelEffect, useStream } from "@langchain/react";

const AGENT_URL = "http://localhost:2024";

export function RedactionChat() {
  const stream = useStream<typeof myAgent>({
    apiUrl: AGENT_URL,
    assistantId: "custom_stream_channel",
  });

  const customEvents = useChannel(stream, ["custom"]);
  const statsEvents = useMemo(
    () => customEvents.flatMap((event) => redactionStatsOf(event) ?? []),
    [customEvents],
  );

  const [latest, setLatest] = useState<RedactionStatsEvent>();
  useChannelEffect(stream, ["custom"], {
    onEvent: (event) => {
      const stats = redactionStatsOf(event);
      if (stats) setLatest(stats);
    },
  });

  return <RedactionStatsPanel events={statsEvents} latest={latest} />;
}
```

## 使用 `useChannel` 缓冲事件

`useChannel(stream, channels)` 返回自 hook 以来 `channels` 的事件
安装，最旧的第一个。当您渲染历史而不是一个时，请伸手去拿它
值，例如事件日志或审计跟踪。

每个事件的形状为`{ method, params: { namespace, timestamp, data } }`。
在 `custom` 通道上，`params.data` 为 `{ payload }`，其中 `payload` 为
工具写入的值。自己拆开：

```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import type { Event } from "@langchain/react";

function redactionStatsOf(event: Event): RedactionStatsEvent | undefined {
  if (event.method !== "custom") return undefined;
  const payload = event.params.data.payload as Partial<RedactionStatsEvent> | null;
  return payload?.kind === "redaction-stats"
    ? (payload as RedactionStatsEvent)
    : undefined;
}
```

缓冲区在线程运行期间保存事件。当
流移动到另一个线程，并且在页面加载时它开始为空，因为
挂载钩子之前写入的事件不会重播。要限制缓冲区，
在选项参数中传递 `bufferSize`：```ts theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
const customEvents = useChannel(
  stream,
  ["custom"],
  undefined, // target: the main conversation
  { bufferSize: 200 },
);
```

|选项|默认 |效果|
| - | - | - |
| `bufferSize` | `4096` |缓冲事件的最大数量。一旦达到上限，最旧的事件就会消失。 |

钩子在其目标的命名空间接收事件。阅读什么是子图
或子代理写入，将其发现快照作为目标传递。参见
[Graph execution](/oss/javascript/langgraph/frontend/graph-execution) 用于命名空间
瞄准。

## 使用 `useChannelEffect` 响应每个事件

`useChannelEffect` 每个事件调用 `onEvent` 一次，并且不会重新渲染
组件本身。使用它仅保留最新的有效负载状态，或用于侧面
分析或日志记录等效果：

```tsx theme={"theme":{"light":"catppuccin-latte","dark":"catppuccin-mocha"}}
import { useState } from "react";
import { useChannelEffect } from "@langchain/react";

const [latest, setLatest] = useState<RedactionStatsEvent>();

useChannelEffect(stream, ["custom"], {
  onEvent: (event) => {
    const stats = redactionStatsOf(event);
    if (stats) setLatest(stats);
  },
});
```

|选项|默认|效果|
| - | - | - |
| `onEvent` | |必需的。从挂接钩子开始，每个事件都会被调用。 |
| `onError` | |当 `onEvent` 抛出时调用。如果没有它，则会记录错误。 |
| `target` |主要对话|子代理、子图或命名空间。 |
| `enabled` | `true` |设置为`false`暂停发送。 |

该钩子从最新的渲染中读取`onEvent`和`onError`，因此内联
功能没问题，不再订阅。

## 在`useChannel`和`useChannelEffect`之间选择

两者都读取相同的 `custom` 频道，但所提供的内容有所不同：| | `useChannel` | `useChannelEffect` |
| - | - | - |
| **退货** |缓冲事件 (`Event[]`) |没有什么。它为每个事件调用`onEvent`。 |
| **重新渲染** |每场活动|仅当`onEvent`设置状态时|
| **何时使用** |您渲染历史记录，例如日志 |您保留最新值或将事件发送到其他地方 |
| **选项** | `bufferSize` | `onEvent`、`onError`、`target`、`enabled` |

预览使用的常见模式将两者组合在同一通道上：
`useChannel` 支持线程中每次更新的滚动事件日志，
而`useChannelEffect`则保留最新事件的实时总结。

> [!注意]
>
> 对于消息、工具调用和状态值，更喜欢`useMessages`，
> `useToolCalls` 和 `useValues`。它们返回类型化的、组装的值。使用
> 仅作为原始事件到达的数据的通道挂钩。

## 用例

自定义流数据适合任何未完全映射到的服务器端信号
消息、工具调用或图形状态：* **合规性和修订统计数据**：已清除 PII 的计数、被阻止的内容、
  或政策打击，如上例所示。
* **进度报告**：完成百分比或由某个进程发出的步骤标签
  长期运行的工具。
* **实时指标**：运行期间令牌使用情况、延迟或成本累积。
* **来源和引文**：检索到的文档被推送到侧面板作为
  代理人的回答是有根据的。
* **领域事件**：您的后端想要显示的任何结构化更新
  而不更改消息记录。

## 相关

* [Overview](/oss/javascript/langgraph/frontend/overview)：LangGraph前端流
  API 和架构。
* [Graph execution](/oss/javascript/langgraph/frontend/graph-execution)：命名空间范围
  多节点管道的选择器。
* [Streaming](/oss/javascript/langgraph/streaming#custom-data): 写入自定义数据
  节点和工具。

***

[Connect these docs](/use-these-docs) 通过 MCP 发送给您选择的代理以获得实时解答。

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/langgraph/frontend/custom-stream-channels.mdx) 或 [file an issue](https://github.com/langchain-ai/docs/issues/new/choose)。