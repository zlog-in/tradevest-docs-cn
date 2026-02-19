> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/natural-persons-directory/trading-profiles)

# 交易档案（Trading Profile）

## POST `/entities/natural-persons/{naturalPersonId}/trading-profile/asset-types/{assetType}`

为特定资产类型创建新的交易档案详情

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |
| assetType | string · enum | 必需 | 用于创建和更新操作的传统资产类型 |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

每种资产类型的交易档案数据

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| hasKnowledge | boolean | 必需 | 表示该人是否具有交易知识 |
| hasExperience | boolean | 必需 | 表示该人是否具有交易经验 |

### 响应

**202** Accepted

**400** Bad Request

---

## PATCH `/entities/natural-persons/{naturalPersonId}/trading-profile/asset-types/{assetType}`

更新特定资产类型的现有交易档案详情

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |
| assetType | string · enum | 必需 | 用于创建和更新操作的传统资产类型 |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

每种资产类型的交易档案数据

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| hasKnowledge | boolean | 必需 | 表示该人是否具有交易知识 |
| hasExperience | boolean | 必需 | 表示该人是否具有交易经验 |

### 响应

**202** Accepted

**400** Bad Request

---

## POST `/entities/natural-persons/{naturalPersonId}/trading-profile/asset-types/{assetType}/acknowledge`

确认自然人的资产类型交易档案

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |
| assetType | string · enum | 必需 | 用于创建和更新操作的传统资产类型 |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 响应

**202** Accepted

**400** Bad Request

---

## POST `/entities/natural-persons/{naturalPersonId}/trading-profile/investment-objectives`

为自然人交易档案创建投资目标

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

按用途分类的投资目标

### 响应

**202** Accepted

**400** Bad Request

---

## PATCH `/entities/natural-persons/{naturalPersonId}/trading-profile/investment-objectives`

更新自然人交易档案的投资目标

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

按用途分类的投资目标

### 响应

**202** Accepted

**400** Bad Request
