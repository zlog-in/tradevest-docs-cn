> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/webhooks)

# Webhooks

## GET /webhooks

获取现有 webhook 的信息。

**认证：** OAuth2 clientCredentials（必填）

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |
| eventType | string · enum | 是 | |
| url | string | 是 | URL 必须为 HTTPS |

---

## POST /webhooks

创建 webhook，如果该事件类型已存在 webhook 则替换。每个事件只能创建一个 webhook。

**认证：** OAuth2 clientCredentials（必填）

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| eventType | string · enum | 是 | |
| url | string | 是 | URL 必须为 HTTPS |

**响应**

### 200 OK

无内容

### 400 Bad Request

---

## DELETE /webhooks/{eventType}

删除给定 eventType 的 webhook。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| eventType | string | 是 | Webhook 的事件类型 |

**响应**

### 200 Webhook 已删除

无内容

---

## GET /webhooks/{eventType}

按 eventType 获取 webhook。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| eventType | string | 是 | Webhook 的事件类型 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |
| eventType | string · enum | 是 | |
| url | string | 是 | URL 必须为 HTTPS |

### 404 Not Found

---

## GET /webhooks-missing

获取所有缺失的 webhook。这是一个辅助 endpoint，用于帮助避免通知被遗漏的情况。

**认证：** OAuth2 clientCredentials（必填）

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| eventType | string · enum | 是 | |

---

## GET /undelivered-webhooks

获取未送达的 webhook 以重试发送。未送达的 webhook 将在数据库中保留 30 天，之后可能会被删除。这是一个辅助 endpoint，用于帮助查找未送达的 webhook。

**认证：** OAuth2 clientCredentials（必填）

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| limit | integer · min: 1 | 否 | 返回的最大条目数。默认值：`20`。示例：`20` |
| cursor | string | 否 | 用于分页的字符串值 |
| startDate | string · date-time | 否 | 范围的起始时间。日期时间在此参数之后。示例：`2019-04-12T23:20:50.52Z` |
| endDate | string · date-time | 否 | 范围的结束时间。日期时间在此参数之前。示例：`2019-05-12T23:20:50.52Z` |
| eventType | string · enum | 否 | Webhook 的事件类型 |

**响应**

### 200 OK

---

## POST /undelivered-webhooks

将指定 ID 的 webhook 及之前的所有 webhook 标记为已送达。它们将不再出现在获取未送达 webhook 的响应中。

**认证：** OAuth2 clientCredentials（必填）

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| undeliveredWebhookId | string · uuid | 是 | 要标记为已送达的最新未送达 webhook 的 ID。所有更早的 webhook 也将被标记。 |

**响应**

### 200 OK

无内容
