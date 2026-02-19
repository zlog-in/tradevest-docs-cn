> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/asset-management/digital-assets/create-order)

# 订单

## GET /products/{customerProductId}/digital/orders {#get-products-customerproductid-digital-orders}

获取订单列表

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 |
|------|------|------|
| customerProductId | string · uuid | 是 |

**查询参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 | 否 | 返回的最大条目数。默认值：20 |
| externalId | string | 否 | 合作伙伴系统中的外部 ID。此值必须唯一 |
| startCreatedOn | string · date-time | 否 | 显示在此日期或之后创建的订单 |
| endCreatedOn | string · date-time | 否 | 显示在此日期或之前创建的订单 |

**200 OK**

**400** Bad Request

---

## GET /digital/orders/{orderId} {#get-digital-orders-orderid}

获取订单

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | string · uuid | 是 | 要查找的订单 ID |

**200 OK**

**400** Bad Request

---

## GET /digital/orders/{orderId}/receipt {#get-digital-orders-orderid-receipt}

获取订单收据

**认证**：OAuth2 clientCredentials（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | string · uuid | 是 | 要查找的订单 ID |

**200 OK**

**400** Bad Request

**404** Not Found

---

## POST /digital/orders/market {#post-digital-orders-market}

创建订单。

**认证**：OAuth2 clientCredentials（必填）

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cryptoSymbol | string | 是 | |
| tradeSide | string · enum | 是 | |
| quantityType | string · enum | 是 | |
| quantity | number | 是 | |
| externalId | string | 是 | 合作伙伴系统中的外部 ID。此值必须唯一 |
| walletCustomerProductId | string · uuid | 是 | 用于订单的钱包客户产品 |
| cashCustomerProductId | string · uuid | 是 | 用于订单的现金客户产品 |

**200 OK**

**400** Bad Request

**409** Conflict
