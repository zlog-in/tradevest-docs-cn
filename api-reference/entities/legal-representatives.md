> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/legal-representatives)

# 法定代表人（Legal Representatives）

## POST `/entities/{legalEntityId}/legal-representatives`

创建新的法定代表人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalEntityId | string · uuid | 必需 | 法人实体 ID |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| firstName | string · min: 1 · max: 255 | 必需 | 根据身份证明文件的所有名字。Pattern: `^\S+( \S+)*$` |
| lastName | string · min: 1 · max: 255 | 必需 | 自然人姓氏 |
| birthDay | string · date | 必需 | 出生日期 |
| birthPlace | string · min: 1 · max: 255 | 必需 | 出生地 |
| birthCountry | string · enum | 必需 | ISO 3166-1 alpha-2 标准国家代码 |
| isUsNationality | boolean | 必需 | FATCA - 客户是否受美国纳税义务约束 |
| function | string · enum | 必需 | 职能 |
| soleSignatureAuthorized | boolean | 必需 | 法定代表人是否有权单独代表公司 |
| fatcaControllingPerson | boolean | 必需 | 是否为 FATCA 下的控制人。TRUE = 如果 fatcaClassification = PASSIVE_NFE |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| legalRepresentativeId | string · uuid | 只读，UUID 格式的唯一法定代表人标识号 |

**400** Bad Request

**409** Conflict

---

## GET `/entities/{legalEntityId}/legal-representatives`

获取法定代表人列表

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalEntityId | string · uuid | 必需 | 法人实体 ID |

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |
| legalRepresentativeStatus | string · enum | 可选 | 法定代表人状态筛选 |
| startDate | string · date-time | 可选 | 范围起始日期 |
| endDate | string · date-time | 可选 | 范围结束日期 |

### 响应

**200 OK**

**400** Bad Request

---

## GET `/entities/legal-representatives/{legalRepresentativeId}`

获取单个法定代表人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalRepresentativeId | string · uuid | 必需 | 法定代表人 ID |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| firstName | string · min: 1 · max: 255 | 必需 | 根据身份证明文件的所有名字 |
| lastName | string · min: 1 · max: 255 | 必需 | 自然人姓氏 |
| birthDay | string · date | 必需 | 出生日期 |
| birthPlace | string · min: 1 · max: 255 | 必需 | 出生地 |
| birthCountry | string · enum | 必需 | ISO 3166-1 alpha-2 标准国家代码 |
| isUsNationality | boolean | 必需 | FATCA - 客户是否受美国纳税义务约束 |
| function | string · enum | 必需 | 职能 |
| soleSignatureAuthorized | boolean | 必需 | 是否有权单独代表公司 |
| fatcaControllingPerson | boolean | 必需 | 是否为 FATCA 下的控制人 |
| deathDay | string · date | 可选 | 死亡日期 |
| legalRepresentativeId | string · uuid | 必需（只读） | 法定代表人 ID |
| globalId | string · min: 12 · max: 12 | 必需 | 法定代表人的 Global ID |
| status | string · enum | 必需 | 状态 |
| createdOn | string · date-time | 必需（只读） | 创建日期 |
| modifiedOn | string · date-time | 必需（只读） | 修改日期 |

**400** Bad Request

**404** Not Found

---

## PATCH `/entities/legal-representatives/{legalRepresentativeId}`

更新法定代表人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalRepresentativeId | string · uuid | 必需 | 法定代表人 ID |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| firstName | string · min: 1 · max: 255 | 可选 | 根据身份证明文件的所有名字 |
| lastName | string · min: 1 · max: 255 | 可选 | 自然人姓氏 |
| birthDay | string · date | 可选 | 出生日期 |
| birthPlace | string · min: 1 · max: 255 | 可选 | 出生地 |
| birthCountry | string · enum | 可选 | ISO 3166-1 alpha-2 标准国家代码 |
| isUsNationality | boolean | 可选 | FATCA - 客户是否受美国纳税义务约束 |
| function | string · enum | 可选 | 职能 |
| soleSignatureAuthorized | boolean | 可选 | 是否有权单独代表公司 |
| fatcaControllingPerson | boolean | 可选 | 是否为 FATCA 下的控制人 |

### 响应

**202** Accepted

**400** Bad Request

---

## DELETE `/entities/legal-representatives/{legalRepresentativeId}`

删除法定代表人（将法定代表人设为不活跃状态）

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalRepresentativeId | string · uuid | 必需 | 法定代表人 ID |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 响应

**202** Accepted

**400** Bad Request
