> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/asset-management/wawex-tokenized-assets/tokenized-assets)

# 代币化资产

## GET /wawex/assets {#get-wawex-assets}

获取可用产品列表

**认证**：HTTP（必填）

**查询参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 · max: 100 | 否 | 返回的最大条目数。默认值：20 |

**200 OK**

**400** Bad Request

---

## GET /wawex/prices/{token} {#get-wawex-prices-token}

获取特定代币的当前价格

**认证**：HTTP（必填）

**路径参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| token | string | 是 | 代币符号 |

**200 OK**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| ask | number · decimal | 否 | 当前卖出价 |
| bid | number · decimal | 否 | 当前买入价 |
| currency | string | 否 | 货币代码 |

**400** Bad Request

**404** Not Found
