> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/roles/customers)

# 客户（Customers）

## POST `/roles/customers`

将实体分配为客户角色

**认证：** OAuth2 clientCredentials（必需）

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| entityId | string · uuid | 必需 | 将成为客户的实体（自然人、联名人或法人实体）的标识符 |
| entityType | string · enum | 必需 | 实体类型 |
| labels | string[] · max: 16 | 可选 | 最多可提供 16 个用户自定义标签，以便按所需逻辑对客户进行分组 |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| customerId | string · uuid | 只读，客户 ID |

**400** Bad Request

**409** Conflict

---

## GET `/roles/customers`

获取客户列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |
| entityId | string · uuid | 可选 | 实体 ID |
| customerStatus | string · enum | 可选 | 当前客户状态 |
| customerType | string · enum | 可选 | 客户类型 |
| labels | string[] · max: 16 | 可选 | 用户自定义标签筛选；将筛选出包含所有提供标签的客户 |

### 响应

**200 OK**

**400** Bad Request

---

## GET `/roles/customers/{customerId}`

获取单个客户

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| customerId | string · uuid | 必需 | 客户 ID |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| customerId | string · uuid | 必需 | 客户 ID |
| customerStatus | string · enum | 必需 | 当前客户状态 |
| createdOn | string · date-time | 必需 | 客户创建日期 |
| modifiedOn | string · date-time | 必需 | 客户更新日期 |
| cancellationDate | string · date-time | 可选 | 客户取消日期（离场日期） |
| entityId | string · uuid | 必需 | 实体标识符 |
| entityType | string · enum | 必需 | 实体类型 |
| labels | string[] · max: 16 | 可选 | 最多 16 个用户自定义标签 |

**404** Not Found

---

## PATCH `/roles/customers/{customerId}`

更新客户

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| customerId | string · uuid | 必需 | 客户 ID |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| labels | string[] · max: 16 | 可选 | 最多 16 个用户自定义标签 |

### 响应

**202** Accepted

**400** Bad Request
