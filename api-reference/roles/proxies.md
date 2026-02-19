> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/roles/proxies)

# 代理人（Proxies）

## POST `/roles/proxies`

将自然人分配为授权代理人角色

**认证：** OAuth2 clientCredentials（必需）

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| proxyType | string · enum | 必需 | 代理人类型 |
| naturalPersonId | string · uuid | 必需 | 将被分配为代理人的自然人标识符 |
| entityId | string · uuid | 必需 | 将由代理人管理的实体（自然人、联名人或法人实体）的标识符 |
| entityType | string · enum | 必需 | 定义代理人所分配的实体类型。代理人可以分配给自然人、法人实体或联名人 |
| productIds | string · uuid[] | 可选 | 代理人被允许代表作为客户的实体执行操作的产品 ID（可多个产品） |
| validityType | string · enum | 必需 | 定义代理权的有效期 |
| scopeType | string · enum | 可选 | 仅对 proxyType 为 SIGNATORY 时必需。定义代表权的范围，取决于法定代表人的签署授权：<br>- INDIVIDUAL：如果法定代表人的 soleSignatureAuthorized = YES<br>- JOINT：如果法定代表人的 soleSignatureAuthorized = NO |
| custodyType | string · enum | 可选 | 仅对 proxyType 为 GUARDIAN 时必需。指定与监护人关联的监护类型：<br>- SINGLE_CUSTODY：仅一名监护人拥有孩子的法定和实际监护权<br>- JOINT_CUSTODY：孩子的监护权由两名监护人共享，通常意味着双方均拥有关于孩子抚养的法律权利 |

### 响应

**200 OK**

**400** Bad Request

**409** Conflict

---

## GET `/roles/proxies`

获取代理人列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |
| naturalPersonId | string · uuid | 可选 | 自然人 ID |
| entityId | string · uuid | 可选 | 实体 ID |
| proxyStatus | string · enum | 可选 | 代理人状态 |
| proxyType | string · enum | 可选 | 代理人类型 |
| proxyValidityType | string · enum | 可选 | 代理权有效期类型 |
| customerProductIds | string · uuid[] | 可选 | 代理人被允许代表客户执行操作的产品 ID（可多个产品） |

### 响应

**200 OK**

**400** Bad Request

---

## GET `/roles/proxies/{proxyId}`

获取单个代理人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| proxyId | string · uuid | 必需 | 代理人 ID |

### 响应

**200 OK**

**400** Bad Request

**404** Not Found

---

## PATCH `/roles/proxies/{proxyId}`

更新代理人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| proxyId | string · uuid | 必需 | 代理人 ID |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 可选 | UUID 格式的文件 ID，用于需要文件上传的参数（scopeType, custodyType） |

### 响应

**202** Accepted

**400** Bad Request
