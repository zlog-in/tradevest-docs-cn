> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/user-management/users)

# Users

## POST /users

创建用户。提供的 email 必须唯一。
提供的数据将用于创建访问 Partner Panel 的凭据。具体来说，提供的 email 将用于标识所创建的账户。这意味着 email 必须唯一。

**认证：** OAuth2 clientCredentials（必填）

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| gender | string · enum | 是 | 性别 |
| firstName | string · max: 255 | 是 | 根据身份证明文件的所有名字。Pattern: `^\S+( \S+)*$` |
| lastName | string · max: 255 | 是 | |
| birthDay | string · date | 是 | |
| birthPlace | string · max: 255 | 是 | |
| birthCountry | string · enum | 是 | ISO 3166-1 alpha-2 标准的国家代码 |
| type | string · enum | 是 | |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | string · uuid | 是 | 只读。UUID 格式的唯一用户标识号 |

### 400 Bad Request

---

## GET /users/{userId}/reset-password

如果初始密码已过期，重新发送包含初始密码的邮件。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | string · uuid | 是 | 用户 ID |

**响应**

### 200 OK

无内容

### 400 Bad Request

### 404 Not Found

---

## GET /user-onboardings

**认证：** OAuth2 clientCredentials（必填）

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | string · uuid | 是 | UUID 格式的已入职用户类型唯一标识号 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| onboardingId | string · uuid | 是 | 只读 |
| status | string · enum | 是 | 只读 |
| userId | string · uuid | 是 | |
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |

### 400 Bad Request

### 404 Not Found

---

## POST /user-onboardings

**认证：** OAuth2 clientCredentials（必填）

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | string · uuid | 是 | |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| onboardingId | string · uuid | 是 | 只读 |

### 400 Bad Request

---

## GET /user-onboardings/{onboardingId}

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| onboardingId | string · uuid | 是 | UUID 格式的唯一入职标识号 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| onboardingId | string · uuid | 是 | 只读 |
| status | string · enum | 是 | 只读 |
| userId | string · uuid | 是 | |
| createdOn | string · date-time | 是 | 只读 |
| modifiedOn | string · date-time | 是 | 只读 |

### 400 Bad Request

### 404 Not Found

---

## GET /users

获取用户列表。

**认证：** OAuth2 clientCredentials（必填）

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| cursor | string | 否 | 用于分页的字符串值 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| userType | string · enum | 否 | 用户类型过滤 |
| userStatus | string · enum | 否 | 只读。当前客户状态 |
| firstName | string | 否 | 用于 firstName 的字符串值 |
| lasttName | string | 否 | 用于 lastName 的字符串值 |
| email | string | 否 | 用于 email 的字符串值 |
| userId | string | 否 | 用于 userId 的 UUID 值 |
| globalId | string | 否 | 用于 globalId 的字符串值 |

> **译注：** 原文中查询参数 `lasttName` 疑为拼写错误，应为 `lastName`。

**响应**

### 200 OK

### 400 Bad Request

---

## GET /users/{userId}

获取用户。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | string · uuid | 是 | 用户 ID |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| mfaType | string · enum | 是 | |
| userId | string · uuid | 是 | 只读。UUID 格式的唯一标识号 |
| globalId | string · min: 12 · max: 12 | 是 | 用户的 Global ID |
| status | string · enum | 是 | 只读。当前客户状态 |
| createdOn | string · date-time | 是 | 只读。创建日期 |
| modifiedOn | string · date-time | 是 | 只读。最后修改日期 |
| gender | string · enum | 是 | 性别 |
| firstName | string · max: 255 | 是 | 根据身份证明文件的所有名字。Pattern: `^\S+( \S+)*$` |
| lastName | string · max: 255 | 是 | |
| birthDay | string · date | 是 | |
| birthPlace | string · max: 255 | 是 | |
| birthCountry | string · enum | 是 | ISO 3166-1 alpha-2 标准的国家代码 |
| type | string · enum | 是 | |

### 400 Bad Request

### 404 Not Found

---

## PATCH /users/{userId}

更新用户。

**认证：** OAuth2 clientCredentials（必填）

**路径参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| userId | string · uuid | 是 | 用户 ID |

**请求体**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| lastName | string · max: 255 | 否 | |
| status | string · enum | 否 | 更新为 INACTIVE 或 SUSPENDED 仅可从 ACTIVE 状态进行，将禁用用户对 API 的访问。更新为 ACTIVE 仅可从 SUSPENDED 状态进行，将启用用户对 API 的访问。 |
| mfaType | string · enum | 否 | 发送带有 SMS 的请求会将 MFA 切换为 SMS，直到用户下次登录。之后方式将重新切换为 TOTP。 |

**响应**

### 200 OK

无内容

### 400 Bad Request
