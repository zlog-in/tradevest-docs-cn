> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/transfers/transfers)

# 转账

## POST /transfers

创建转账。

**认证：** OAuth2 clientCredentials（必填）

**Headers**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerId | string · uuid | 是 | 客户标识符 |
| customerProductId | string · uuid | 是 | UUID 格式的唯一客户产品标识号 |
| reference | string · min: 6 · max: 140 | 否 | 转账参考信息。如未提供，将使用文本 'NOT PROVIDED'。如提供，必须包含至少 6 个非全部相同的字母数字字符，可包含空格、连字符(-)、句号(.)、和号(&)和斜杠(/)等特殊字符。示例：`This is a test SEPA transfer` |
| receiverIban | string · max: 33 | 是 | IBAN 代码。示例：`DE39500105172896993442`。Pattern: `^[A-Z]{2}[0-9A-Z]{14,31}$` |
| amount | number | 是 | 转账金额。示例：`750.55` |
| instant | boolean | 否 | 标识是否为即时转账。默认值：`false` |
| externalId | string | 是 | 合作伙伴系统中的外部 ID。此值必须唯一。示例：`a2281c82009017817759909450706418`。Pattern: `[a-zA-Z0-9]{32,32}` |
| currency | enum | 否 | SEPA 转账货币 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| transferId | string · uuid | 是 | UUID 格式的唯一转账标识号 |
| createdOn | string · date-time | 是 | 转账记录最初创建的日期 |

### 400 Bad Request

---

## GET /products/{customerProductId}/transfers

获取转账列表。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | UUID 格式的唯一客户产品标识号 |

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| externalId | string | 否 | 合作伙伴系统中的外部 ID。此值必须唯一 |
| startCreatedOn | string · date-time | 否 | 显示在此日期当天或之后创建的转账 |
| endCreatedOn | string · date-time | 否 | 显示在此日期当天或之前创建的转账 |

**响应**

### 200 OK

### 400 Bad Request

---

## GET /transfers/{transferId}

获取转账。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| transferId | string · uuid | 是 | UUID 格式的唯一转账标识号 |

**响应**

### 200 OK

### 404 Not Found
