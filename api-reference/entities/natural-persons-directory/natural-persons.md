> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/natural-persons-directory/natural-persons)

# 自然人（Natural Persons）

## POST `/entities/natural-persons`

创建新的自然人

**认证：** OAuth2 clientCredentials（必需）

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| gender | string · enum | 必需 | 性别 |
| title | string · enum | 可选 | 称谓 |
| firstName | string · min: 1 · max: 255 | 必需 | 根据身份证明文件的所有名字。Pattern: `^\S+( \S+)*$` |
| lastName | string · min: 1 · max: 255 | 必需 | 自然人姓氏 |
| maritalStatus | string · enum | 可选 | 婚姻状况 |
| birthDay | string · date | 必需 | 出生日期 |
| birthPlace | string · min: 1 · max: 255 | 必需 | 出生地 |
| birthCountry | string · enum | 必需 | ISO 3166-1 alpha-2 标准国家代码 |
| language | string · enum | 可选 | ISO 639-1 双字母语言代码（仅限欧盟） |
| isUsNationality | boolean | 必需 | FATCA - 客户是否受美国纳税义务约束（因国籍或绿卡、注册地址等其他原因） |
| profession | string · min: 1 · max: 255 | 可选 | 职业 |
| professionGroup | string · enum | 可选 | 职业群组 |
| annualIncomeNet | number | 可选 | 年净收入 |
| availableAssets | number | 可选 | 可用资产 |
| externalId | string · min: 1 | 可选 | 合作方系统中的外部 ID，此值必须唯一 |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| naturalPersonId | string · uuid | 只读，UUID 格式的唯一自然人标识号 |

**400** Bad Request

**409** Conflict

---

## GET `/entities/natural-persons`

获取自然人列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |
| naturalPersonStatus | string · enum | 可选 | 自然人状态筛选 |

### 响应

**200 OK**

**400** Bad Request

---

## GET `/entities/natural-persons/{naturalPersonId}`

获取单个自然人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| deathDay | string · date | 可选 | 死亡日期 |
| naturalPersonId | string · uuid | 必需 | UUID 格式的唯一自然人标识号 |
| globalId | string · min: 12 · max: 12 | 必需 | 自然人、联名人和法人实体的唯一标识符，相应的数据集指示数据类型 |
| createdOn | string · date-time | 必需 | 自然人创建日期 |
| modifiedOn | string · date-time | 必需 | 自然人最后修改日期 |
| verifiedOn | string · date-time | 可选 | 自然人验证日期 |
| isPep | boolean | 可选 | 是否为政治公众人物（PEP） |
| isPepRelated | boolean | 可选 | 是否与政治公众人物有直接关联 |
| isSanction | boolean | 可选 | 是否在制裁名单上 |
| riskLevel | string · enum | 可选 | 风险等级 |
| naturalPersonStatus | string · enum | 必需 | 自然人状态 |
| gender | string · enum | 必需 | 性别 |
| title | string · enum | 可选 | 称谓 |
| firstName | string · min: 1 · max: 255 | 必需 | 根据身份证明文件的所有名字。Pattern: `^\S+( \S+)*$` |
| lastName | string · min: 1 · max: 255 | 必需 | 自然人姓氏 |
| maritalStatus | string · enum | 可选 | 婚姻状况 |
| birthDay | string · date | 必需 | 出生日期 |
| birthPlace | string · min: 1 · max: 255 | 必需 | 出生地 |
| birthCountry | string · enum | 必需 | ISO 3166-1 alpha-2 标准国家代码 |
| language | string · enum | 可选 | ISO 639-1 双字母语言代码（仅限欧盟） |
| isUsNationality | boolean | 必需 | FATCA - 客户是否受美国纳税义务约束 |
| profession | string · min: 1 · max: 255 | 可选 | 职业 |
| professionGroup | string · enum | 可选 | 职业群组 |
| annualIncomeNet | number | 可选 | 年净收入 |
| availableAssets | number | 可选 | 可用资产 |
| externalId | string · min: 1 | 可选 | 合作方系统中的外部 ID，此值必须唯一 |

**400** Bad Request

**404** Not Found

---

## PATCH `/entities/natural-persons/{naturalPersonId}`

更新自然人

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

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 可选 | UUID 格式的文件 ID，用于需要文件上传的参数（title, lastName, deathDay） |

### 响应

**202** Accepted

**400** Bad Request
