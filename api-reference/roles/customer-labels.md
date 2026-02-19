> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/roles/customer-labels)

# 客户标签（Customer Labels）

## GET `/roles/customer-labels`

获取合作方创建的客户标签列表及已分配的客户数量

**认证：** OAuth2 clientCredentials（必需）

### 响应

**200 OK**

标签列表（用于按所需逻辑对客户进行分组的项）及已分配的客户数量

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| label | string · min: 1 | 必需 | 客户标签名称 |
| customersCount | integer | 必需 | 分配到该标签的客户数量 |

---

## PATCH `/roles/customer-labels/{labelName}`

通过更改名称来更新客户标签。所有已分配的客户将使用更新后的标签名称。

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| labelName | string | 必需 | 标签名称 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| name | string · min: 1 | 必需 | 客户标签名称 |

### 响应

**202** Accepted

**400** Bad Request

---

## DELETE `/roles/customer-labels/{labelName}`

从所有已分配的客户中移除标签

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| labelName | string | 必需 | 标签名称 |

### 响应

**202** Accepted

---

## PATCH `/roles/customer-labels/{labelName}/customers`

将客户标签更新分配给所有提供的客户。如果任何客户超过标签最大数量（16），请求将失败并在响应中返回超出最大标签数量的客户 ID。如果任何客户 ID 无效，请求将失败并在响应中返回无效的客户 ID。

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| labelName | string | 必需 | 标签名称 |

### 请求体

`string · uuid[]` — 客户 ID 列表（可选）

### 响应

**202** Accepted

**400** Bad Request

---

## POST `/roles/customer-labels/{labelName}/customers`

从所有提供的客户中移除客户标签分配。如果任何客户 ID 无效，请求将失败并在响应中返回无效的客户 ID。

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| labelName | string | 必需 | 标签名称 |

### 请求体

`string · uuid[]` — 客户 ID 列表（可选）

### 响应

**202** Accepted

**400** Bad Request
