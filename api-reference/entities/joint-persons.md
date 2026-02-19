> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/joint-persons)

# 联名人（Joint Persons）

## POST `/entities/joint-persons`

创建新的联名人

**认证：** OAuth2 clientCredentials（必需）

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| annualIncomeNet | number | 可选 | 年净收入 |
| availableAssets | number | 可选 | 可用资产 |
| firstNaturalPersonId | string · uuid | 必需 | 第一个自然人的标识符 |
| secondNaturalPersonId | string · uuid | 必需 | 第二个自然人的标识符 |
| externalId | string · min: 1 | 可选 | 合作方系统中的外部 ID，此值必须唯一 |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| jointPersonId | string · uuid | 只读，UUID 格式的唯一联名人标识号 |

**400** Bad Request

**409** Conflict

---

## GET `/entities/joint-persons`

获取联名人列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |
| jointPersonStatus | string · enum | 可选 | 联名人状态筛选 |

### 响应

**200 OK**

**400** Bad Request

---

## PATCH `/entities/joint-persons/{jointPersonId}`

更新现有联名人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| jointPersonId | string · uuid | 必需 | 联名人 ID |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| annualIncomeNet | number | 可选 | 年净收入 |
| availableAssets | number | 可选 | 可用资产 |
| externalId | string · min: 1 | 可选 | 合作方系统中的外部 ID，此值必须唯一 |

### 响应

**202** Accepted

**400** Bad Request

---

## GET `/entities/joint-persons/{jointPersonId}`

获取单个联名人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| jointPersonId | string · uuid | 必需 | 联名人 ID |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| annualIncomeNet | number | 可选 | 年净收入 |
| availableAssets | number | 可选 | 可用资产 |
| firstNaturalPersonId | string · uuid | 必需 | 第一个自然人的标识符 |
| secondNaturalPersonId | string · uuid | 必需 | 第二个自然人的标识符 |
| externalId | string · min: 1 | 可选 | 合作方系统中的外部 ID，此值必须唯一 |
| jointPersonId | string · uuid | 必需 | UUID 格式的唯一联名人标识号 |
| createdOn | string · date-time | 必需 | 联名人创建日期 |
| modifiedOn | string · date-time | 必需 | 联名人最后修改日期 |
| globalId | string · min: 12 · max: 12 | 必需 | 联名人的 Global ID |
| jointPersonStatus | string · enum | 必需 | 联名人状态 |

**400** Bad Request

**404** Not Found
