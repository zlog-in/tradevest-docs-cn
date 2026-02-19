> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/asset-management/trading)

# 传统资产

## POST /traditional/ex-ante {#post-traditional-ex-ante}

事前成本信息

**认证**：OAuth2 clientCredentials（必填）

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| tradeSide | string · enum | 是 | |
| quantityType | string · enum | 是 | |
| exchangeCode | string · enum | 是 | |
| orderType | string · enum | 是 | |
| isin | string | 是 | 模式：`^[A-Z]{2}[A-Z0-9]{10}$` |
| quantity | number | 是 | |
| price | number | 否 | 此属性表示限价或止损价（取决于订单类型）。对于止损/限价订单为必填 |

**200 OK**

| 参数 | 类型 | 必填 |
|------|------|------|
| exAnteId | string | 是 |
| createdOn | string · date-time | 是 |

**400** Bad Request

---

## POST /traditional/orders/market {#post-traditional-orders-market}

创建单个证券市价订单

**认证**：OAuth2 clientCredentials（必填）

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| depositoryCustomerProductId | string · uuid | 是 | 托管客户产品实例的标识符 |
| cashCustomerProductId | string · uuid | 是 | 用于订单的现金客户产品 |
| tradeSide | string · enum | 是 | |
| quantityType | string · enum | 是 | |
| exchangeCode | string · enum | 是 | |
| isin | string · min: 12 · max: 12 | 是 | 资产的 ISIN。示例：`US38259P5089`，模式：`^[A-Z]{2}[A-Z0-9]{10}$` |
| quantity | number | 是 | 股份数量 |
| externalId | string | 是 | 合作伙伴系统中的订单 ID。此值必须唯一 |

**200 OK**

| 参数 | 类型 | 必填 |
|------|------|------|
| orderId | string · uuid | 是 |
| createdOn | string · date-time | 是 |

**400** Bad Request

---

## POST /traditional/orders/limit {#post-traditional-orders-limit}

创建单个证券限价订单

**认证**：OAuth2 clientCredentials（必填）

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| depositoryCustomerProductId | string · uuid | 是 | 托管客户产品实例的标识符 |
| cashCustomerProductId | string · uuid | 是 | 用于订单的现金客户产品 |
| tradeSide | string · enum | 是 | |
| quantityType | string · enum | 是 | |
| exchangeCode | string · enum | 是 | |
| isin | string · min: 12 · max: 12 | 是 | 资产的 ISIN。示例：`US38259P5089`，模式：`^[A-Z]{2}[A-Z0-9]{10}$` |
| quantity | number | 是 | 股份数量 |
| limitPrice | number | 是 | 限价订单的限定价格 |
| expiryDate | string · date | 是 | 订单到期日（订单可交易的最后一天），格式为 YYYY-MM-DD。默认值为 T+1 年 |
| externalId | string | 是 | 合作伙伴系统中的订单 ID。此值必须唯一 |

**200 OK**

| 参数 | 类型 | 必填 |
|------|------|------|
| orderId | string · uuid | 是 |
| createdOn | string · date-time | 是 |

**400** Bad Request

---

## POST /traditional/orders/stop {#post-traditional-orders-stop}

创建单个证券止损订单

**认证**：OAuth2 clientCredentials（必填）

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| depositoryCustomerProductId | string · uuid | 是 | 托管客户产品实例的标识符 |
| cashCustomerProductId | string · uuid | 是 | 用于订单的现金客户产品 |
| tradeSide | string · enum | 是 | |
| quantityType | string · enum | 是 | |
| exchangeCode | string · enum | 是 | |
| isin | string · min: 12 · max: 12 | 是 | 资产的 ISIN。示例：`US38259P5089`，模式：`^[A-Z]{2}[A-Z0-9]{10}$` |
| quantity | number | 是 | 股份数量 |
| stopPrice | number | 是 | 止损订单的止损价格 |
| expiryDate | string · date | 是 | 订单到期日（订单可交易的最后一天），格式为 YYYY-MM-DD。默认值为 T+1 年 |
| externalId | string | 是 | 合作伙伴系统中的订单 ID。此值必须唯一 |

**200 OK**

| 参数 | 类型 | 必填 |
|------|------|------|
| orderId | string · uuid | 是 |
| createdOn | string · date-time | 是 |

**400** Bad Request

---

## POST /traditional/corporate-actions/{corporateActionId}/instructions {#post-traditional-corporate-actions-corporateactionid-instructions}

提交客户对公司行为的选择

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| corporateActionId | string · uuid | 是 | 公司行为的 ID |

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| depositoryCustomerProductId | string · uuid | 是 | 托管客户产品实例的标识符 |
| corporateActionOption | string · enum | 是 | |
| tenderedQuantity | number | 否 | 为公司行为选项招标的股份数量 |

**202** Accepted

**400** Bad Request

**404** Not Found

---

## DELETE /traditional/orders/{orderId} {#delete-traditional-orders-orderid}

取消单个交易订单。请注意，市价订单被取消的概率较低。

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 |
|------|------|------|
| orderId | string · uuid | 是 |

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**202** Accepted

**400** Bad Request

**404** Not Found

---

## GET /traditional/orders/{orderId} {#get-traditional-orders-orderid}

获取单个订单

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 |
|------|------|------|
| orderId | string · uuid | 是 |

**200 OK**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | string · uuid | 是 | |
| exAnteId | string · uuid | 是 | |
| createdOn | string · date-time | 是 | 订单创建日期 |
| modifiedOn | string · date-time | 是 | 订单最后修改日期 |
| status | string · enum | 是 | |
| message | string | 否 | |
| depositoryCustomerProductId | string · uuid | 是 | 托管客户产品实例的标识符 |
| cashCustomerProductId | string · uuid | 是 | 用于订单的现金客户产品 |
| tradeSide | string · enum | 是 | |
| isin | string · min: 12 · max: 12 | 是 | 资产的 ISIN。示例：`US38259P5089`，模式：`^[A-Z]{2}[A-Z0-9]{10}$` |
| quantity | number | 是 | 股份数量 |
| orderType | string · enum | 是 | |
| quantityType | string · enum | 是 | |
| limitPrice | number | 否 | 限价订单的限定价格 |
| stopPrice | number | 否 | 止损订单的止损价格 |
| expiryDate | string · date | 否 | 订单到期日（订单可交易的最后一天），格式为 YYYY-MM-DD。默认值为 T+1 年 |
| externalId | string | 是 | 合作伙伴系统中的订单 ID。此值必须唯一 |
| asset_experience_fit | boolean | 否 | 仅在用户未通过所订购资产类型的资产适当性检查时适用。为 true 表示用户已确认其交易意愿 |
| exchangeCode | string · enum | 是 | |

**400** Bad Request

**404** Not Found

---

## GET /products/{customerProductId}/traditional/orders {#get-products-customerproductid-traditional-orders}

获取订单列表

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 |
|------|------|------|
| customerProductId | string · uuid | 是 |

**查询参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| status | string · enum | 否 | 订单状态。如不提供，将返回所有状态 |
| startCreatedOn | string · date-time | 否 | 显示在此日期或之后创建的订单 |
| endCreatedOn | string · date-time | 否 | 显示在此日期或之前创建的订单 |
| limit | integer · min: 1 | 否 | 返回的最大条目数。默认值：20 |
| cursor | string | 否 | 用于分页的字符串值 |
| externalId | string · uuid | 否 | |

**200 OK**

**400** Bad Request

---

## GET /traditional/orders/trade-invoice/{executionId} {#get-traditional-orders-trade-invoice-executionid}

获取订单交易发票

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| executionId | string · uuid | 是 | 交易发票的 ID |

**200 OK**

string · binary（可选）

**400** Bad Request

**404** Not Found

---

## GET /traditional/ex-ante/{exAnteId} {#get-traditional-ex-ante-exanteid}

获取订单收据

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| exAnteId | string · uuid | 是 | 事前成本的 ID |

**200 OK**

string · binary（可选）

**400** Bad Request

**404** Not Found

---

## GET /traditional/assets/{isin}/document {#get-traditional-assets-isin-document}

获取传统资产的文档

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| isin | string | 是 | 资产的 ISIN |

**查询参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| language | string · enum | 否 | ISO 639-1 双字母语言代码（仅限欧盟）。默认值：de |
| documentType | string · enum | 否 | 传统资产的文档类型。默认值：kid |

**200 OK**

string · binary（可选）

**400** Bad Request

**404** Not Found
