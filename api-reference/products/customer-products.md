> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/products/customer-products)

# 客户产品

## GET /customers/{customerId}/products

获取客户产品。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerId | string · uuid | 是 | 客户 ID |

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| productType | string · enum | 否 | 产品类型 |
| productCode | string · enum | 否 | 产品代码 |
| status | string · enum | 否 | 账户状态 |
| iban | string | 否 | 现金账户的 IBAN |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | 给定客户的产品实例 ID |
| productCode | string · enum | 是 | 产品代码 |
| productType | string · enum | 是 | 产品类型 |
| currency | string · enum | 否 | 产品余额的货币。ISO 4217 货币代码 |
| status | string · enum | 是 | |
| proxyIds | string · uuid[] | 否 | |
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |
| openedOn | string · date-time | 否 | 只读 |
| closedOn | string · date-time | 否 | 只读 |

### 400 Bad Request

---

## POST /customers/{customerId}/products

创建客户产品。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerId | string · uuid | 是 | 合作伙伴为其创建产品的客户 ID |

**Headers**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| productCode | string · enum | 是 | 产品代码 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | |

### 400 Bad Request

---

## GET /products/{customerProductId}

获取客户产品。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | 给定客户的产品实例 ID |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | 给定客户的产品实例 ID |
| productCode | string · enum | 是 | 产品代码 |
| productType | string · enum | 是 | 产品类型 |
| currency | string · enum | 否 | 产品余额的货币。ISO 4217 货币代码 |
| status | string · enum | 是 | |
| proxyIds | string · uuid[] | 否 | |
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |
| openedOn | string · date-time | 否 | 只读 |
| closedOn | string · date-time | 否 | 只读 |

### 400 Bad Request

### 404 Not Found

---

## PATCH /products/{customerProductId}

更新客户产品。用于关闭客户产品。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | 给定客户的产品实例 ID |

**Headers**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 是 | UUID 格式的唯一请求者标识 |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| status | string · enum | 是 | |

**响应**

### 200 OK

无内容

### 400 Bad Request

### 404 Not Found

---

## POST /products/{customerProductId}/documents/securities-account-statement

创建证券账户对账单。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | 给定客户的产品实例 ID |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| securitiesAccountStatementId | string · uuid | 是 | |

### 400 Bad Request

### 404 Not Found

---

## GET /products/{customerProductId}/documents/securities-account-statement/{securityAccountStatementId}

获取证券账户对账单。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | 给定客户的产品实例 ID |
| securityAccountStatementId | string · uuid | 是 | 生成的证券账户对账单 ID |

**响应**

### 200 OK

string · binary（可选）

### 400 Bad Request

### 404 Not Found
