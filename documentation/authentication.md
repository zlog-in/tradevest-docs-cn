> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/2_authentication)

# 合作伙伴 API 认证

本文档提供有关如何使用 OAuth 2.0 `client_credentials` 授权类型进行服务器到服务器认证来访问我们 API 的指导。

## 概述

- 接收 API 凭证：我们将为您提供 API client ID 和 client secret。
- 请求 access token：向我们的 token endpoint 发送 HTTP POST 请求以请求 access token。
- 接收并使用 access token：使用 access token 代表您的服务器发起经过认证的 API 请求。

## 分步指南

### 1. 接收 API 凭证

我们将为您提供以下 API 凭证：

- `client_id`：您的客户端（应用程序）在我们系统中的唯一标识符。
- `client_secret`：应保密并用于认证的密钥。

### 2. 请求 access token

要使用 `client_credentials` 授权类型进行认证，请向我们的 token endpoint（[Get Token](/api-reference/authorization#post-oauth2-token)）发送 HTTP POST 请求，请求头包含 `Content-Type: application/x-www-form-urlencoded`，并带有以下参数：

- `grant_type`：设置值为 `client_credentials`。
- `client_id`：您从我们这里收到的 client ID。
- `client_secret`：您从我们这里收到的 client secret。

### 3. 接收并使用 access token

如果请求成功，我们的认证服务将返回一个 JSON 对象，其中包含 access token、token 类型和过期时间（以秒为单位）。

要使用 access token，请在发起 API 请求时将其包含在 "Authorization" 请求头中作为 Bearer token。例如：

```
Authorization: Bearer your_access_token
```

将 `your_access_token` 替换为您在上一步中收到的实际 access token。

请注意，access token 有有限的生命周期，当前 token 过期后您需要请求新的 token。为避免不必要的 API 调用，您可以缓存 access token 并在即将过期时刷新它。

注意：`client_credentials` 授权类型专为服务器到服务器认证设计，不应用于认证终端用户。请保持您的 `client_secret` 机密和安全，因为它是认证过程的关键部分。

### 4. 请求者标识

除以下列出的命令外，所有命令都必须包含 `Requestor-ID` 请求头，以指示命令的请求者（自然人 ID）。验证执行特定命令权限的逻辑将在未来添加。

- 创建自然人 / 自然人向导
- 创建法人实体客户 / 准备法人实体
