> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/natural-persons-directory/identification)

# 身份验证（Identification）

自然人的身份验证

## POST `/entities/natural-persons/{naturalPersonId}/identification`

创建新的自然人身份验证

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
| externalVerifier | string · enum | 必需 | 为该自然人执行身份验证的供应商/公司的法定名称 |
| identificationType | string · enum | 必需 | 用于识别客户的方法 |
| identificationDate | string · date | 必需 | 身份验证执行的日期。日期必须在过去 24 个月内 |
| identificationDocumentType | string · enum | 必需 | 用于自然人身份验证的证件类型 |
| documentNumber | string · min: 1 · max: 255 | 必需 | 身份证件的证件号码 |
| documentCountry | string · enum | 必需 | 身份证件的签发国家 |
| documentIssuer | string · min: 1 · max: 255 | 必需 | 身份证件的签发机构 |
| documentIssueDate | string · date | 必需 | 身份证件的签发日期 |
| documentExpiryDate | string · date | 必需 | 身份证件的到期日期。如果身份证件为出生证明，则必须输入该人成年的日期作为到期日期 |
| documentMotherFullName | string · min: 1 · max: 255 | 可选 | 母亲全名，仅在 identificationDocumentType = BIRTH_CERTIFICATE 时必需 |
| documentMotherResidenceCity | string · min: 1 · max: 255 | 可选 | 母亲居住城市，仅在 identificationDocumentType = BIRTH_CERTIFICATE 时必需 |
| documentFatherFullName | string · min: 1 · max: 255 | 可选 | 父亲全名，仅在 identificationDocumentType = BIRTH_CERTIFICATE 时必需 |
| documentFatherResidenceCity | string · min: 1 · max: 255 | 可选 | 父亲居住城市，仅在 identificationDocumentType = BIRTH_CERTIFICATE 时必需 |

### 响应

**202** Accepted

**400** Bad Request

---

## POST `/entities/identification-verifications`

创建身份验证请求

成功请求后，应通过"获取身份验证请求"endpoint 从响应的 identificationUrl 字段获取视频通话链接。

目前仅支持 externalVerifier = WEB_ID 和 identificationType = VIDEO_IDENT。

**认证：** OAuth2 clientCredentials（必需）

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |
| externalVerifier | string · enum | 必需 | 为该自然人执行身份验证的供应商/公司的法定名称 |
| identificationType | string · enum | 必需 | 用于识别客户的方法 |
| redirectUrl | string · min: 1 | 可选 | 传递给外部验证方的重定向 URL。身份验证流程完成后，用户将被重定向到此 URL。Pattern: `^https?://.+` |

### 响应

**200 OK**

| 字段 | 类型 | 说明 |
|------|------|------|
| identificationVerificationId | string · uuid | 身份验证请求 ID |

**400** Bad Request

---

## GET `/entities/identification-verifications`

获取身份验证请求列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |

### 响应

**200 OK**

**400** Bad Request

---

## GET `/entities/identification-verifications/{identificationVerificationId}`

获取单个身份验证请求

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| identificationVerificationId | string · uuid | 必需 | 身份验证请求 ID |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |
| identificationVerificationId | string · uuid | 必需（只读） | 身份验证请求 ID |
| externalVerifier | string · enum | 必需 | 为该自然人执行身份验证的供应商/公司的法定名称 |
| identificationType | string · enum | 必需 | 用于识别客户的方法 |
| identificationUrl | string · min: 1 | 必需 | 身份验证 URL |
| documentId | string · uuid | 可选 | 文件 ID |
| naturalPersonIdentificationId | string · uuid | 可选 | 自然人身份验证 ID |
| createdOn | string · date-time | 必需（只读） | 创建日期 |
| modifiedOn | string · date-time | 必需（只读） | 最后修改日期 |
| status | string · enum | 必需 | 状态 |

**400** Bad Request
