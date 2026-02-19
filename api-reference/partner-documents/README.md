> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/partner-documents)

# 合作伙伴文档

## GET /partner-documents

获取不与单个客户关联的合作伙伴文档（例如报告）。默认返回最近 20 条文档。可以通过查询参数调整结果。

**认证：** OAuth2 clientCredentials（必填）

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| documentType | string · enum | 否 | 此列表将来可能会更改 |
| startDate | string · date-time | 否 | 范围的起始时间。文档创建日期时间在此参数之后。 |
| endDate | string · date-time | 否 | 范围的结束时间。文档创建日期时间在此参数之前。 |
| isValid | boolean | 否 | 用于筛选有效文档 |
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |

**响应**

### 200 OK

### 404 Not Found

---

## GET /partner-documents/{documentId}

获取给定 documentId 的单个合作伙伴文档。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 是 | 文档 ID |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 是 | 只读 |
| size | integer | 是 | 只读。文件大小（kB） |
| version | integer | 是 | 只读。文档版本 |
| validFrom | string · date | 否 | |
| validUntil | string · date | 否 | |
| name | string · max: 255 | 是 | |
| type | string · enum | 是 | 此列表将来可能会更改 |
| description | string · min: 1 · max: 255 | 否 | |
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |

### 404 Not Found

---

## GET /partner-documents/{documentId}/file

下载给定 documentId 的文档文件。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| documentId | string · uuid | 是 | 文档 ID |

**响应**

### 200 OK

string · binary（可选）

### 404 Not Found
