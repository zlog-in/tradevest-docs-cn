> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/documents/new-documents)

# Documents v2

## GET /v2/documents

获取文档。默认返回最近 20 条文档。可以通过查询参数调整结果。

**认证：** OAuth2 clientCredentials（必填）

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| startDate | string · date-time | 否 | 范围的起始时间 |
| endDate | string · date-time | 否 | 范围的结束时间 |
| searchText | string | 否 | 用于筛选文档名称的搜索字符串 |
| resourceType | string · enum | 是 | |
| resourceId | string · uuid | 是 | |
| docType | string · enum | 否 | 此列表将来可能会更改 |
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |

**响应**

### 200 OK

### 404 Not Found

---

## POST /v2/documents

上传文档。

以下是各类文档类型、适用的 resourceType 及说明：

**公司文档**

| 文档类型 | 适用 resourceType |
|----------|-------------------|
| CURRENT_REGISTRY_EXTRACT | LEGAL_ENTITY |
| CHRONOLOGICAL_REGISTRY_EXTRACT | LEGAL_ENTITY |
| SHAREHOLDER_LIST | LEGAL_ENTITY |
| PARTNERSHIP_AGREEMENT | LEGAL_ENTITY |
| TRANSPARENCY_REGISTER_EXTRACT | LEGAL_ENTITY |
| STATUTE | LEGAL_ENTITY |
| BUSINESS_REGISTRATION | NATURAL_PERSON, LEGAL_ENTITY |

**KYC 文档**

| 文档类型 | 适用 resourceType |
|----------|-------------------|
| IDENTIFICATION_CERTIFICATE | NATURAL_PERSON, PARTNER_USER |
| PROOF_OF_RESIDENCE | NATURAL_PERSON, PARTNER_USER |
| KYC | NATURAL_PERSON, PARTNER_USER |
| BIRTH_CERTIFICATE | NATURAL_PERSON（未成年人） |
| DEATH_CERTIFICATE | NATURAL_PERSON |

**税务文档**

| 文档类型 | 适用 resourceType |
|----------|-------------------|
| TIN_NA_CONFIRMATION | NATURAL_PERSON |
| W_8BEN_E | LEGAL_ENTITY |

**财务状况文档**

| 文档类型 | 适用 resourceType |
|----------|-------------------|
| SOURCE_OF_INCOME | CUSTOMER |
| SOURCE_OF_FUNDS | CUSTOMER |

**代理文档**

| 文档类型 | 适用 resourceType |
|----------|-------------------|
| PROOF_OF_SINGLE_CUSTODY | PROXY（监护人） |
| PROOF_OF_CUSTODY | PROXY（监护人） |
| INSOLVENCY_ORDER | PROXY（清算人） |
| INHERITANCE_LIGITIMATION | PROXY（死亡情况下的委托书） |

**通用文档**

| 文档类型 | 适用 resourceType |
|----------|-------------------|
| OTHER | NATURAL_PERSON, JOINT_PERSON, LEGAL_ENTITY, PARTNER_USER, CUSTOMER, PROXY |

**认证：** OAuth2 clientCredentials（必填）

**Headers**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | string · binary | 是 | 文件数据 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 是 | 只读 |

### 400 Bad Request

### 409 Conflict

---

## GET /v2/documents/{documentId}

获取文档。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 是 | UUID 格式的唯一文档标识号 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 是 | 只读 |
| size | integer | 是 | 只读。文件大小（kB） |
| status | string · enum | 是 | 只读 |
| validUntil | string · date-time | 否 | 只读 |
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |
| name | string · min: 1 · max: 255 | 是 | |
| resourceType | string · enum | 是 | |
| type | string · enum | 是 | 此列表将来可能会更改 |
| description | string · min: 1 · max: 255 | 否 | |
| resourceId | string · uuid | 是 | 由 resourceType 字段值标识的资源类型的 UUID 格式标识号 |
| externalId | string · min: 1 | 否 | 合作伙伴系统中的外部 ID。此值必须唯一 |

### 404 Not Found

---

## GET /v2/documents/{documentId}/file

获取文档文件。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 是 | UUID 格式的唯一文档标识号 |

**响应**

### 200 OK

string · binary（可选）

### 404 Not Found

---

## POST /v2/documents/sign

创建新的自然人文档签名。

**认证：** OAuth2 clientCredentials（必填）

**Headers**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| partnerDocumentId | string · uuid | 是 | 已签署的合作伙伴文档 ID |
| naturalPersonId | string · uuid | 是 | 签署文档的自然人 ID |
| customerId | string · uuid | 否 | 自然人所在客户的 ID。仅 TERMS_AND_CONDITIONS 文档类型必填。 |

**响应**

### 202 Accepted

### 400 Bad Request
