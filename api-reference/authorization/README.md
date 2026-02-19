> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/authorization)

# 授权

## /oauth2/token

获取用于授权 API 操作的 token。

**Headers**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| Content-Type | string | 是 | 必须始终为 `application/x-www-form-urlencoded` |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| client_id | string | 是 | 为合作伙伴提供的 client_id |
| client_secret | string | 是 | 为合作伙伴提供的 client secret |
| grant_type | string | 是 | 授权类型，始终使用 `client_credentials` |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| access_token | string | 是 | 只读 |
| expires_in | integer | 是 | 只读。默认值：`3600` |
| token_type | string | 是 | 只读。默认值：`Bearer` |

### 400 Bad Request
