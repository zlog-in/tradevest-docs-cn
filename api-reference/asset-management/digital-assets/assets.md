> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/asset-management/digital-assets/assets)

# 资产

## GET /digital/assets

获取所有数字资产列表。

**认证**：OAuth2 clientCredentials（必填）

**200 OK**

application/json

```
GET /digital/assets HTTP/1.1
Host: tvda-api.platform-test.tradevest.ai
Authorization: Bearer YOUR_OAUTH2_TOKEN
Accept: */*
```

```json
{
  "data": [
    {
      "symbol": "text",
      "description": "text",
      "assetType": "CRYPTOCURRENCY",
      "decimalPlaces": 1,
      "availableFrom": "2026-02-19T10:46:42.721Z",
      "availableTo": "2026-02-19T10:46:42.721Z",
      "assetRiskScore": "0"
    }
  ]
}
```
