> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/asset-management/trading/assets)

# 资产

## GET /traditional/assets {#get-traditional-assets}

获取资产列表

**认证**：OAuth2 clientCredentials（必填）

**查询参数**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 · max: 100 | 是 | 返回的最大条目数。默认值：20 |
| tradingStatus | string · enum | 否 | 资产交易状态 |
| exchangeCode | string · enum | 否 | 按交易所代码筛选列表（例如仅显示可在特定交易所交易的资产） |
| isin | string | 否 | 按特定 ISIN 筛选列表 |

**200 OK**

---

## GET /traditional/exchanges {#get-traditional-exchanges}

获取交易所列表

**认证**：OAuth2 clientCredentials（必填）

**200 OK**
