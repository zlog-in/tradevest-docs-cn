> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/roles/offboarding)

# 离场（Offboarding）

## POST `/roles/offboardings`

启动角色的离场流程

**认证：** OAuth2 clientCredentials（必需）

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| roleType | string · enum | 必需 | 角色类型 |
| roleId | string · uuid | 必需 | UUID 格式的角色（客户或代理人）标识号 |
| reason | string · enum | 必需 | 离场原因 |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| offboardingId | string · uuid | 只读，离场 ID |

**400** Bad Request

**404** Not Found

**409** Conflict

---

## GET `/roles/offboardings`

获取角色的离场列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| offboardingRoleType | string · enum | 必需 | 离场的角色类型 |
| roleId | string · uuid | 必需 | UUID 格式的角色（客户或代理人）唯一标识号 |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| offboardingId | string · uuid | 必需（只读） | 离场 ID |
| status | string · enum | 必需（只读） | 状态 |
| roleType | string · enum | 必需 | 角色类型 |
| roleId | string · uuid | 必需 | UUID 格式的角色标识号 |
| reason | string · enum | 必需 | 离场原因 |
| createdOn | string · date-time | 必需（只读） | 创建日期 |
| modifiedOn | string · date-time | 必需（只读） | 修改日期 |

**404** Not Found

---

## GET `/roles/offboardings/{offboardingId}`

获取离场信息

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| offboardingId | string · uuid | 必需 | UUID 格式的唯一离场标识号 |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| offboardingId | string · uuid | 必需（只读） | 离场 ID |
| status | string · enum | 必需（只读） | 状态 |
| roleType | string · enum | 必需 | 角色类型 |
| roleId | string · uuid | 必需 | UUID 格式的角色标识号 |
| reason | string · enum | 必需 | 离场原因 |
| createdOn | string · date-time | 必需（只读） | 创建日期 |
| modifiedOn | string · date-time | 必需（只读） | 修改日期 |

**404** Not Found

---

## DELETE `/roles/offboardings/{offboardingId}`

取消已创建但尚未开始的离场

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| offboardingId | string · uuid | 必需 | UUID 格式的唯一离场标识号 |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 响应

**202** Accepted

**400** Bad Request

**404** Not Found
