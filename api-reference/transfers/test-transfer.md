> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/transfers/create-incoming-test-transfer)

# 创建入账测试转账

## POST /transfers-test/incoming-transfer

创建测试入账付款。此 endpoint 仅在测试环境中有效，在生产环境中已禁用。

**认证：** OAuth2 clientCredentials（必填）

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerProductId | string · uuid | 是 | UUID 格式的唯一客户产品标识号。示例：`3d07c219-0a88-45be-9cfc-91e9d095a1e9` |
| amount | number | 是 | 转账金额。示例：`750.55` |
| reference | string · max: 140 | 是 | 转账参考信息。示例：`This is a test SEPA transfer` |

**响应**

### 202 Accepted

### 400 Bad Request
