> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/legal-entities)

# 法人实体（Legal Entities）

## POST `/entities/legal-entities`

创建新的法人实体

**认证：** OAuth2 clientCredentials（必需）

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalEntityIdentifier | string · min: 20 · max: 20 | 可选 | 参与金融交易的法人实体的唯一全球标识符。Pattern: `^\d{4}[0]{2}[A-Z\d]{12}\d{2}$` |
| legalName | string · max: 255 | 必需 | 实体的法定名称 |
| legalForm | string · enum | 必需 | 法律形式 (LegalFormEnum) |
| registerCountry | string · enum | 必需 | ISO 3166-1 alpha-2 标准国家代码 |
| registerNumber | string · min: 1 · max: 255 | 必需 | 公司注册编号 |
| registerCourt | string · min: 1 · max: 255 | 必需 | 公司注册的行政法院 |
| registerCourtZipCode | string · min: 1 · max: 255 | 可选 | 公司注册的行政法院邮编 |
| registeredOn | string · date | 可选 | 实体注册日期 |
| foundedOn | string · date | 必需 | 实体成立日期 |
| vatId | string · min: 11 · max: 11 | 可选 | 法人实体的增值税 ID |
| purpose | string · min: 1 · max: 255 | 可选 | 法人实体的经营目的 |
| searchId | string · uuid | 可选 | 搜索 ID |
| taxNumber | string · min: 1 · max: 255 | 必需 | 法人实体的税号 |
| isListed | boolean | 可选 | 确定该公司的股份是否在证券交易所正式交易的上市名单（或板块）上 |
| listedAt | string · min: 1 · max: 255 | 可选 | 确定该公司股份在哪个证券交易所正式交易。仅在实体已上市时适用 |
| averageProfit | number | 可选 | 年均利润（税后） |
| averageRevenue | number | 可选 | 年均收入 |
| liquidAssets | number | 可选 | 流动资产 |
| lastAnnualFinancialStatement | string · date | 可选 | 最近年度财务报表日期 |
| externalId | string · min: 1 | 可选 | 合作方系统中的外部 ID，此值必须唯一 |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| legalEntityId | string · uuid | 只读，UUID 格式的唯一法人实体标识号 |

**400** Bad Request

**409** Conflict

---

## GET `/entities/legal-entities`

获取法人实体列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |
| legalEntityStatus | string · enum | 可选 | 法人实体状态筛选 |

### 响应

**200 OK**

**400** Bad Request

---

## GET `/entities/legal-entities/{legalEntityId}`

获取单个法人实体

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalEntityId | string · uuid | 必需 | 法人实体 ID |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalEntityId | string · uuid | 必需 | UUID 格式的唯一法人实体标识号 |
| globalId | string · min: 12 · max: 12 | 必需 | Global ID |
| createdOn | string · date-time | 必需 | 创建日期 |
| modifiedOn | string · date-time | 必需 | 最后修改日期 |
| verifiedOn | string · date-time | 可选 | 验证日期 |
| isSanction | boolean | 可选 | 是否在制裁名单上 |
| riskLevel | string · enum | 可选 | 风险等级 |
| legalEntityStatus | string · enum | 必需 | 法人实体状态 |
| legalName | string · max: 255 | 必需 | 实体的法定名称 |
| legalForm | string · enum | 必需 | 法律形式 (LegalFormEnum) |
| registerCountry | string · enum | 必需 | ISO 3166-1 alpha-2 标准国家代码 |
| registerNumber | string · min: 1 · max: 255 | 必需 | 公司注册编号 |
| registerCourt | string · min: 1 · max: 255 | 必需 | 公司注册的行政法院 |
| registerCourtZipCode | string · min: 1 · max: 255 | 可选 | 行政法院邮编 |
| registeredOn | string · date | 可选 | 注册日期 |
| foundedOn | string · date | 必需 | 成立日期 |
| vatId | string · min: 11 · max: 11 | 可选 | 增值税 ID |
| purpose | string · min: 1 · max: 255 | 可选 | 经营目的 |
| searchId | string · uuid | 可选 | 搜索 ID |
| taxNumber | string · min: 1 · max: 255 | 必需 | 税号 |
| isListed | boolean | 可选 | 是否上市 |
| listedAt | string · min: 1 · max: 255 | 可选 | 上市交易所 |
| averageProfit | number | 可选 | 年均利润（税后） |
| averageRevenue | number | 可选 | 年均收入 |
| liquidAssets | number | 可选 | 流动资产 |
| lastAnnualFinancialStatement | string · date | 可选 | 最近年度财务报表日期 |
| externalId | string · min: 1 | 可选 | 合作方系统中的外部 ID |

**400** Bad Request

**404** Not Found

---

## PATCH `/entities/legal-entities/{legalEntityId}`

更新法人实体

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalEntityId | string · uuid | 必需 | 法人实体 ID |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| documentIds | string · uuid[] | 可选 | UUID 格式的文件 ID，用于需要文件上传的参数（legalName, legalForm, mainAddress, correspondenceAddress, invoiceAddress） |

### 响应

**202** Accepted

**400** Bad Request

---

## GET `/entities/vendor/legal-entities`

搜索法人实体

此操作通过公司名称和注册国家对法人实体执行模糊搜索。名称不必完整，将返回与搜索条件最匹配的公司列表。

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| legalName | string | 必需 | 法定名称 |
| providerId | string | 可选 | 供应商 ID |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| businessOfficeType | string · enum | 例如：Headquarters |
| legalForm | string | 例如：GMBH |
| name | string | 例如：Hummel Dienstleistungsgesellschaft mbH |
| providerId | string | 例如：727420 |
| registerCourt | string | 例如：Kassel |
| registrationNumber | string | 例如：HRB 205873 |

**400** Bad Request

**404** Not Found

---

## POST `/entities/vendor/legal-entities`

准备法人实体

此操作通过公司全名和注册国家请求准备法人实体数据。操作结果返回一个唯一的 searchId，可用于其他 endpoint。匹配结果将在"按搜索 ID 获取法人实体"endpoint 上展示供审核。结果可以被丢弃并手动填写所有公司详情，也可以接受结果并在"基于搜索创建法人实体客户"endpoint 上创建公司。此 endpoint 还将自动从公共登记处拉取公司文件。由于这并不总是成功，建议在失败时多次调用此 endpoint。

**认证：** OAuth2 clientCredentials（必需）

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| companyName | string · min: 1 · max: 255 | 必需 | 公司名称 |
| providerId | string · min: 1 · max: 255 | 可选 | 公司的供应商 ID |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| searchId | string · uuid | 只读，UUID 格式的唯一标识号 |

**400** Bad Request

---

## GET `/entities/vendor/legal-entities/{searchId}`

获取法人实体搜索结果

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| searchId | string · uuid | 必需 | 搜索 ID |

### 响应

**200 OK**

**400** Bad Request

**404** Not Found
