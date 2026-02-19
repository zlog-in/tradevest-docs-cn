> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/products/product-definitions-and-fees)

# 产品定义与费用

## GET /products

获取已对合作伙伴可用或可能可用的产品定义。

**认证：** OAuth2 clientCredentials（必填）

**响应**

### 200 OK

---

## GET /products/fees/instances

获取费用实例。如果未提供 productCode，则返回所有产品的费用。

**认证：** OAuth2 clientCredentials（必填）

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| productCode | string · enum | 否 | 产品代码 |
| feeInstanceStatus | string · enum | 否 | 费用实例的状态 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| feeInstanceId | string · uuid | 是 | 只读。UUID 格式的唯一标识号 |
| productCode | string · enum | 是 | 产品代码 |
| category | string · enum | 是 | 费用类别 |
| status | string · enum | 是 | 费用实例的状态 |
| currency | string · enum | 是 | 产品余额的货币。ISO 4217 货币代码 |
| feeType | string · enum | 是 | 费用类型 |
| feeTrigger | string · enum | 是 | 费用触发条件 |
| feeFrequency | string · enum | 否 | 费用频率 |
| feeCollection | string · enum | 是 | 费用收取方式 |
| partnerId | string · uuid | 是 | UUID 格式的唯一标识号 |
| feeTriggerEvent | string · enum | 否 | 费用触发事件，仅在 feeTrigger = EVENT_BASED 时适用 |
| fixedFeeAmount | number | 否 | 以货币计的费用金额，仅在 feeType = FIXED 时适用 |
| inducementAmount | number | 否 | 激励金额，仅在 feeType = FIXED 时适用 |
| feeRatio | number | 否 | 以百分比计的费用金额，仅在 feeType = VARIABLE 时适用 |
| minFeeAmount | number | 否 | 收取的最低费用金额，仅在 feeType = VARIABLE 时适用 |
| maxFeeAmount | number | 否 | 收取的最高费用金额，仅在 feeType = VARIABLE 时适用 |
| validFrom | string · date | 是 | |
| validUntil | string · date | 否 | |
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |

### 400 Bad Request
