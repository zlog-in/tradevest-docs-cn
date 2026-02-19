> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/11_user_management)

# 用户管理

## 用户创建

为了拥有完整功能的用户账户，需要完成以下几个步骤：

- 使用 [Create User](/api-reference/user-management/users#post-users) 创建用户。请求体中发送的电子邮件地址必须唯一，且其域名必须与合作伙伴的域名相同。
- 使用 [Upload Document](/api-reference/documents/new-documents#post-v2-documents) 为该用户上传 `IDENTIFICATION_CERTIFICATE` 文档。
- 使用 [Start Onboarding](/api-reference/user-management/users#post-user-onboardings) 启动入驻流程。入驻成功后，您将收到一封包含一次性密码的电子邮件。
- 登录合作伙伴面板并将密码更改为永久密码。
- 配置 MFA 认证器应用程序。

## 停用用户

要停用用户并阻止进一步登录，请使用 [Update User](/api-reference/user-management/users#patch-users-userid) 并将 `status` 字段设置为 `INACTIVE`。

## 重置 MFA

如果无法访问认证器应用程序，则需要重置 MFA 设置。

为此，请使用 [Update User](/api-reference/user-management/users#patch-users-userid) 并将 `mfaType` 字段设置为 `SMS`。

用户下次登录时，SMS 将发送到为该用户指定的电话号码。

成功登录后，用户将被要求设置新的认证器应用程序，MFA 方法将再次更改回来。

> **译注：** 原文 "I order to deactivate" 应为 "In order to deactivate"，为拼写错误。
