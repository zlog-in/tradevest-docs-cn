> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/taxes/exemption)

# 税务豁免

## POST /taxes/tax-exemption-orders

为给定实体创建新的税务豁免令。

**认证：** OAuth2 clientCredentials（必填）

**Headers**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| entityId | string · uuid | 是 | UUID 格式的唯一实体标识 |
| entityType | string · enum | 是 | 实体类型 |
| fsaType | string · enum | 是 | FSA 类型 |
| fsaAmount | number · decimal | 是 | 分配给 FSA 的金额（必须为正数） |
| fsaValidFrom | string · date | 否 | 分配生效的起始日期（可选，未提供时默认为 1 月 1 日） |
| fsaValidUntil | string · date | 否 | 分配有效的截止日期（可选，如提供则必须为 12 月 31 日） |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taxExemptionOrderId | string · uuid | 是 | UUID 格式的唯一税务豁免令标识 |

---

## PATCH /taxes/tax-exemption-orders/{taxExemptionOrderId}

更新税务豁免令。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taxExemptionOrderId | string · uuid | 是 | 税务豁免令 ID |

**Headers**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| fsaAmount | number · decimal | 否 | 分配给 FSA 的金额（必须为正数） |
| fsaValidUntil | string · date | 否 | 分配有效的截止日期（可选，如提供则必须为 12 月 31 日） |

**响应**

### 202 Accepted

### 400 Bad Request

---

## GET /taxes/tax-exemption-orders

获取税务豁免令列表。

**认证：** OAuth2 clientCredentials（必填）

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| taxExemptionOrderId | string · uuid | 否 | 税务豁免令 ID |
| entityId | string · uuid | 否 | UUID 格式的唯一实体标识 |
| status | string · enum | 否 | 税务豁免令的状态 |

**响应**

### 200 OK

### 400 Bad Request

---

## GET /taxes/tax-exemption-orders/{taxExemptionOrderId}

获取税务豁免令。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taxExemptionOrderId | string · uuid | 是 | 税务豁免令 ID |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taxExemptionOrderId | string · uuid | 是 | UUID 格式的唯一税务豁免令标识 |
| status | string · enum | 是 | 税务豁免令的状态 |
| createdOn | string · date-time | 是 | 税务豁免令的创建日期 |
| modifiedOn | string · date-time | 是 | 税务豁免令的最后修改日期 |
| entityId | string · uuid | 是 | UUID 格式的唯一实体标识 |
| entityType | string · enum | 是 | 实体类型 |
| fsaType | string · enum | 是 | FSA 类型 |
| fsaAmount | number · decimal | 是 | 分配给 FSA 的金额（必须为正数） |
| fsaValidFrom | string · date | 否 | 分配生效的起始日期（可选，未提供时默认为 1 月 1 日） |
| fsaValidUntil | string · date | 否 | 分配有效的截止日期（可选，如提供则必须为 12 月 31 日） |

### 400 Bad Request

### 404 Not Found
