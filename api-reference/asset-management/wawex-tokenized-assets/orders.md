> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/asset-management/wawex-tokenized-assets/orders)

# 订单

## POST /wawex/orders/market {#post-wawex-orders-market}

创建新的市价订单

**认证**：HTTP（必填）

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| symbol | string | 是 | 交易符号 |
| quantity | number · decimal | 是 | 订单数量 |
| quantityType | string · enum | 是 | |
| side | string · enum | 是 | |
| externalId | string | 是 | 合作伙伴系统中的外部 ID。此值必须唯一 |
| walletCustomerProductId | string · uuid | 是 | 用于订单的钱包客户产品 |
| cashCustomerProductId | string · uuid | 是 | 用于订单的现金客户产品 |

**200 OK**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | string · uuid | 是 | |
| createdOn | string · date-time | 是 | 订单记录最初创建的日期 |

**400** Bad Request

---

## GET /wawex/orders/{orderId} {#get-wawex-orders-orderid}

按 ID 获取订单详情

**认证**：HTTP（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | string · uuid | 是 | 订单 ID |

**200 OK**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| status | undefined · enum | 是 | |
| side | string · enum | 是 | |
| orderId | string · uuid | 是 | 订单标识符 |
| walletCustomerProductId | string · uuid | 是 | 钱包客户产品标识符 |
| message | string | 否 | |
| createdOn | string · date-time | 是 | 订单接收时间戳 |
| modifiedOn | string · date-time（只读） | 是 | 订单状态变更时间戳 |
| externalId | string | 是 | 合作伙伴系统中的外部 ID。此值必须唯一 |
| cashCustomerProductId | string · uuid | 是 | 用于订单的现金客户产品 |

**400** Bad Request

**404** Not Found

---

## DELETE /wawex/orders/{orderId} {#delete-wawex-orders-orderid}

取消现有订单

**认证**：HTTP（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | string · uuid | 是 | 订单 ID |

**请求头**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**200 OK**

object（可选）

**400** Bad Request

**404** Not Found

---

## GET /wawex/products/{customerProductId}/orders {#get-wawex-products-customerproductid-orders}

获取订单列表（支持可选筛选）

**认证**：HTTP（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | |

**查询参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 | 否 | 返回的最大条目数。默认值：20 |
| startCreatedOn | string · date-time | 否 | 显示在此日期或之后创建的订单 |
| endCreatedOn | string · date-time | 否 | 显示在此日期或之前创建的订单 |

**200 OK**

**400** Bad Request

---

## GET /wawex/orders/{orderId}/receipt {#get-wawex-orders-orderid-receipt}

获取交易收据详情

**认证**：HTTP（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | string · uuid | 是 | 订单标识符 |

**200 OK**

string · binary（可选）

**400** Bad Request

**404** Not Found
