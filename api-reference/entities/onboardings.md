> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/onboardings)

# 入驻（Onboardings）

## POST `/entities/onboardings`

启动入驻流程

**认证：** OAuth2 clientCredentials（必需）

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| entityType | string · enum | 必需 | 实体类型 |
| entityId | string · uuid | 必需 | UUID 格式的实体标识号 |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| onboardingId | string · uuid | 只读，入驻 ID |

**400** Bad Request

**404** Not Found

**409** Conflict

---

## GET `/entities/onboardings`

获取实体的入驻列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| onboardingEntityType | string · enum | 必需 | 实体类型 |
| entityId | string · uuid | 必需 | UUID 格式的实体唯一标识号 |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| onboardingId | string · uuid | 必需（只读） | 入驻 ID |
| status | string · enum | 必需（只读） | 状态 |
| entityType | string · enum | 必需 | 实体类型 |
| entityId | string · uuid | 必需 | UUID 格式的实体标识号 |
| createdOn | string · date-time | 必需（只读） | 创建日期 |
| modifiedOn | string · date-time | 必需（只读） | 修改日期 |

**404** Not Found

---

## GET `/entities/onboardings/{onboardingId}`

获取入驻信息

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| onboardingId | string · uuid | 必需 | UUID 格式的唯一入驻标识号 |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| onboardingId | string · uuid | 必需（只读） | 入驻 ID |
| status | string · enum | 必需（只读） | 状态 |
| entityType | string · enum | 必需 | 实体类型 |
| entityId | string · uuid | 必需 | UUID 格式的实体标识号 |
| createdOn | string · date-time | 必需（只读） | 创建日期 |
| modifiedOn | string · date-time | 必需（只读） | 修改日期 |

**404** Not Found
