> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/natural-persons-directory/appropriateness-test)

# 适当性测试（Appropriateness Test）

## GET `/appropriateness-test/asset-types/{appropriatenessTestAssetType}`

获取特定资产类型的适当性测试。返回数据库中可用的最新版本测试。

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| appropriatenessTestAssetType | string · enum | 必需 | 适当性测试的资产类型 |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| TradingProfileLanguage | string · enum | 必需 | ISO 639-1 双字母语言代码 |

### 响应

**200 OK**

包含版本和问题的适当性测试

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| appropriatenessTestId | string · uuid | 必需 | 适当性测试 ID |
| version | integer | 必需 | 测试版本 |
| assetType | string · enum | 必需 | 适当性测试的资产类型 |
| createdOn | string · date-time | 必需 | 创建日期 |

**400** Bad Request

**404** Not Found

---

## POST `/entities/natural-persons/{naturalPersonId}/appropriateness-test/asset-types/{appropriatenessTestAssetType}/responses`

提交特定资产类型的适当性测试回答

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |
| appropriatenessTestAssetType | string · enum | 必需 | 适当性测试的资产类型 |

### 请求头

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| Requestor-ID | string · uuid | 必需 | UUID 格式的唯一请求方标识 |

### 请求体

提交适当性测试回答的数据

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| TradingProfileLanguage | string · enum | 必需 | ISO 639-1 双字母语言代码 |
| version | integer | 必需 | 适当性测试的版本 |

### 响应

**202** Accepted

**400** Bad Request

**404** Not Found

---

## GET `/entities/natural-persons/{naturalPersonId}/appropriateness-test/asset-types/{appropriatenessTestAssetType}/responses`

获取自然人特定资产类型的所有适当性测试回答

**认证：** OAuth2 clientCredentials（必需）

### 路径参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| naturalPersonId | string · uuid | 必需 | 自然人 ID |
| appropriatenessTestAssetType | string · enum | 必需 | 适当性测试的资产类型 |

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |
| TradingProfileLanguage | string · enum | 可选 | ISO 639-1 双字母语言代码 |

### 响应

**200 OK**

适当性测试回答的分页列表

**400** Bad Request

**404** Not Found
