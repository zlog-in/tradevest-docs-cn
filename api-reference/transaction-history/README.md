> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/transaction-history)

# 交易历史

## GET /transactions/{transactionId}

获取交易。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| transactionId | string · uuid | 是 | UUID 格式的唯一交易标识号 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| transactionId | string · uuid | 是 | UUID 格式的唯一交易参考号 |
| customerId | string · uuid | 是 | UUID 格式的唯一客户标识号 |
| createdOn | string · date-time | 是 | 交易记录最初创建的日期 |
| modifiedOn | string · date-time | 否 | 交易记录修改的日期 |
| transactionType | enum | 是 | 正在执行的交易类型 |
| transactionStatus | enum | 是 | 交易状态 |
| bookingDate | string · date | 是 | 记账日期是交易在系统中记录的日期。即系统处理交易并在账户持有人记录中记录的日期。 |
| valueDate | string · date | 是 | 起息日是交易资金实际可用或开始计息的日期。它决定了交易在计息、资金可用性或其他与时间相关目的上的生效日期。 |

### 400 Bad Request

### 404 Not Found

---

## GET /customers/{customerId}/transactions

获取历史交易列表。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerId | string · uuid | 是 | UUID 格式的唯一客户标识号 |

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| transactionType | enum | 否 | 正在执行的交易类型 |
| startBookingDate | string · date | 否 | 显示记账日期在此日期当天或之后的交易 |
| endBookingDate | string · date | 否 | 显示记账日期在此日期当天或之前的交易 |
| customerProductId | string · uuid | 否 | UUID 格式的唯一客户产品标识号 |

**响应**

### 200 OK

### 400 Bad Request
