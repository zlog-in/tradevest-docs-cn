> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/websockets/websocket-prices/prices)

# 价格

如果您发送的 PRICE_SUBSCRIPTION 请求中 priceSubscription.markets 数组为空（或完全省略该字段），服务器将其视为通配符订阅。
WebSocket 不会仅返回特定货币/cryptoSymbol 对的价格，而是会推送平台当前支持的所有市场数据。
当您需要完整的市场数据流而无需逐一列举每个货币对时，可以使用此便捷功能。

## /websocket/prices

从 WebSocket 获取价格。
此 endpoint 将从 WebSocket 返回价格。

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | string · enum | 是 | |

**200 OK**

| 参数 | 类型 | 必填 |
|------|------|------|
| type | string · enum | 是 |
| error | string | 否 |
| connectionId | string | 否 |

**400** Bad Request

**403** Forbidden
