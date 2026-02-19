> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/transfers/general)

# IBAN 验证器

## GET /transfers/iban-validate/{iban}

验证 IBAN。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| iban | string | 是 | IBAN。Pattern: `^[A-Z]{2}[0-9A-Z]{14,31}$` |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| iban | string | 是 | IBAN |
| valid | boolean | 是 | |

**响应示例**

```json
{
  "iban": "text",
  "valid": true,
  "bank_data": {
    "bic": "text",
    "bank": "text",
    "bank_code": "text",
    "country": "text",
    "country_iso": "text"
  },
  "sepa_data": {
    "SCT": "text",
    "SDD": "text",
    "COR1": "text",
    "B2B": "text",
    "SCC": "text"
  },
  "validations": {
    "chars": {
      "code": "text",
      "message": "text"
    },
    "account": {
      "code": "text",
      "message": "text"
    },
    "iban": {
      "code": "text",
      "message": "text"
    },
    "structure": {
      "code": "text",
      "message": "text"
    },
    "length": {
      "code": "text",
      "message": "text"
    },
    "country_support": {
      "code": "text",
      "message": "text"
    }
  },
  "errors": [
    {
      "code": "text",
      "message": "text"
    }
  ]
}
```

### 400 Bad Request
