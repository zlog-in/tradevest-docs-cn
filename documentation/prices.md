> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/prices)

# 价格

我们的 API 提供基于 WebSocket 的 endpoint，允许合作伙伴订阅数字资产价格的实时流。

在与 [Websocket Prices](/websockets/websocket-prices/prices#get-websocket-prices) endpoint 建立 HTTPS 连接后，客户端应将连接升级为 WebSocket 协议（大多数 WebSocket 客户端库会自动处理此步骤）。

成功升级后，客户端应发送一条 PRICE_SUBSCRIPTION 消息，指定要流式传输的法定货币/数字资产对价格。属性 markets 是可选的，如果省略则表示订阅应包含平台支持的所有 EUR 和 cryptoSymbol 对。

[WebSocketRequest](/websockets/websocket-prices/prices#get-websocket-prices)

```json
{
  "type": "PRICE_SUBSCRIPTION",
  "priceSubscription": {
    "markets": [
      {
        "currency": "EUR",
        "cryptoSymbol": "BTC"
      },
      {
        "currency": "EUR",
        "cryptoSymbol": "ETH"
      }
    ]
  }
}
```

成功处理 PRICE_SUBSCRIPTION 消息后，服务器将开始生成 PRICES 消息，包含所请求的 currency / cryptoSymbol 对的 Ask 和 Bid 数组集合。

此消息流将持续直到遇到错误或客户端或服务器终止连接。

为了维持会话，我们的价格提供服务（服务端）将每秒发送一条 PRICES 消息，如果价格没有变化，则 market 中的 asks 和 bids 数组为空。

[WebSocketResponse](/websockets/websocket-prices/prices#get-websocket-prices)

```json
{
  "type": "PRICES",
  "prices": [
    {
      "market": {
        "currency": "EUR",
        "cryptoSymbol": "BTC"
      },
      "time": "2024-07-10T08:01:22.783+02:00",
      "asks": [
        {
          "price": "54577.54",
          "quantity": "0.01832255"
        },
        {
          "price": "54578.84",
          "quantity": "0.07328847"
        }
      ],
      "bids": [
        {
          "price": "54564.14",
          "quantity": "0.01832705"
        },
        {
          "price": "54559.06",
          "quantity": "0.07331504"
        }
      ]
    }
  ]
}
```

如果在任何时候遇到错误，服务器将发送一条 ERROR 消息并立即关闭连接：

[WebSocketResponse](/websockets/websocket-prices/prices#get-websocket-prices)

```json
{
  "type": "ERROR",
  "error": "Error message",
  "connectionId": "0116ec3f-6237-4c13-97b0-c3de46c5f6f1"
}
```

connectionId 属性用作参考标识符，在需要调查特定错误时提供给我们。

一旦 PRICE_SUBSCRIPTION 消息被处理且 PRICES 消息开始流式传输，服务器不再期望接收任何额外消息。如果客户端想要修改订阅的资产列表，应建立新连接并发送新的 PRICE_SUBSCRIPTION 消息。

客户端应假设 WebSocket 连接可能随时被服务器关闭，在这种情况下应重新建立新连接。

## 通信图

示例通信图

## OpenAPI 模型

我们的 OpenAPI 规范包含 [Websocket Prices](/websockets/websocket-prices/prices#get-websocket-prices) endpoint 使用的请求和响应消息的定义。

这些结构作为所有当前和未来消息类型的包装器，为了消费者的便利，其内容始终可以通过 TYPE 属性的值（PRICES_SUBSCRIPTION、PRICES、ERROR）及其附带的数据块来区分。
