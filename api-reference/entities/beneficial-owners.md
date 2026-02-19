> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/beneficial-owners)

# 受益所有人（Beneficial Owners）

## POST `/entities/{legalEntityId}/beneficial-owners`

创建新的受益所有人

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
| uboRelationship | string · enum | 必需 | 此枚举用于指定个人与公司之间的关系类型，特别是在持股或控制方面。可能的值包括：<br>- DIRECTLY_HOLDING_25 - 个人直接持有公司资本或投票权的股份<br>- INDIRECTLY_HOLDING_25 - 个人通过中介实体或信托安排间接持有公司资本或投票权的股份<br>- DOMINANT_INFLUENCE_OVER_SHARE_CAPITAL - 个人以任何其他方式对公司行使控制权，例如通过投票协议、特殊权利或信托关系，即使没有（或仅有少量）直接或间接持股 |
| share | number · max: 100 | 必需 | 持股比例 |
| votingRights | number · max: 100 | 必需 | 投票权比例 |
| fatcaControllingPerson | boolean | 可选 | 是否为 FATCA 下的控制人。TRUE = 如果 fatcaClassification = PASSIVE_NFE |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| beneficialOwnerId | string · uuid | 只读，UUID 格式的唯一受益所有人标识号 |

**400** Bad Request

**409** Conflict

---

## GET `/entities/{legalEntityId}/beneficial-owners`

获取受益所有人列表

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
| beneficialOwnerStatus | string · enum | 可选 | 受益所有人状态筛选 |
| startDate | string · date-time | 可选 | 范围起始日期 |
| endDate | string · date-time | 可选 | 范围结束日期 |

### 响应

**200 OK**

**400** Bad Request

---

## GET `/entities/beneficial-owners/{beneficialOwnerId}`

获取单个受益所有人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| beneficialOwnerId | string · uuid | 必需 | 受益所有人 ID |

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
| uboRelationship | string · enum | 可选 | 个人与公司之间的关系类型 |
| share | number · max: 100 | 必需 | 持股比例 |
| votingRights | number · max: 100 | 必需 | 投票权比例 |
| fatcaControllingPerson | boolean | 可选 | 是否为 FATCA 下的控制人 |
| deathDay | string · date | 可选 | 死亡日期 |
| beneficialOwnerId | string · uuid | 必需（只读） | 受益所有人 ID |
| globalId | string · min: 12 · max: 12 | 必需 | 受益所有人的 Global ID |
| status | string · enum | 必需 | 状态 |
| boType | string · enum | 必需 | 受益所有人类型：<br>- REAL_UBO_25 = 持有公司 25% 以上股份的人<br>- FICTIVE_UBO = 法定代表人（当没有持有公司 25% 以上股份的人时） |
| isPep | boolean | 可选 | 是否为政治公众人物（PEP） |
| isPepRelated | boolean | 可选 | 是否与政治公众人物有直接关联 |
| isSanction | boolean | 可选 | 是否在制裁名单上 |
| riskLevel | string · enum | 可选 | 风险等级 |
| createdOn | string · date-time | 必需（只读） | 创建日期 |
| modifiedOn | string · date-time | 必需（只读） | 修改日期 |
| verifiedOn | string · date-time | 可选（只读） | 受益所有人验证日期 |

**400** Bad Request

**404** Not Found

---

## PATCH `/entities/beneficial-owners/{beneficialOwnerId}`

更新受益所有人

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| beneficialOwnerId | string · uuid | 必需 | 受益所有人 ID |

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
| uboRelationship | string · enum | 可选 | 个人与公司之间的关系类型 |
| share | number · max: 100 | 可选 | 持股比例 |
| votingRights | number · max: 100 | 可选 | 投票权比例 |
| fatcaControllingPerson | boolean | 可选 | 是否为 FATCA 下的控制人 |

### 响应

**202** Accepted

**400** Bad Request
