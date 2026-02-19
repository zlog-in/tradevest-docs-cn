> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-guidelines/onboarding/natural-person-tradevest-ident-services)

# 自然人 - Tradevest 身份验证服务

## 自然人入驻 - Tradevest 身份验证服务 {#natural-person-onboarding-tradevest-ident-services}

本指南描述了使用 Tradevest API 和集成的 Tradevest 身份验证服务对自然人客户进行快乐路径入驻的流程。

入驻流程由一系列 API 调用组成，这些调用创建自然人实体、启动身份验证、分配客户角色、收集所需的法律同意书，并最终触发入驻。

Tradevest API 在设计上是异步的。资源状态可以通过相应的 GET endpoint 获取，也可以通过 webhook 进行监控。

## 所需步骤概览 {#overview-of-required-steps}

为了使用集成 WebID 身份验证服务的 Tradevest API 将自然人作为客户入驻，需要遵循以下主要步骤：

- 创建自然人（natural-persons）
- 创建自然人身份验证（identification-verifications）
- 创建客户（customers）
- 签署条款与条件及数据隐私政策（documents）
- 启动入驻（onboardings）

以上步骤（快乐路径）在下面通过各自的请求-响应对进行详细描述。每个示例包含成功入驻流程所需提供的最少数据。

需要注意的是，我们的 API 设计为异步模式，这意味着每个即时响应包含一个 UUID 或仅一个成功的 HTTP 响应代码。通过返回的 UUID，可以发送相应的 GET API 请求来获取资源的当前状态。

## 0. Webhook 设置 {#id-0.-webhook-setup}

在开始入驻流程之前，请确保已为以下事件类型配置了 webhook 订阅，这些是监控入驻流程生命周期所必需的：

- NATURAL_PERSON_NOTIFICATION
- CUSTOMER_NOTIFICATION
- IDENTIFICATION_VERIFICATION_NOTIFICATION
- DOCUMENT_NOTIFICATION
- ONBOARDING_NOTIFICATION

强烈建议使用 Webhook 通知。如果未配置 webhook，合作伙伴必须主动轮询相应的 GET endpoint 以获取状态更新。请注意，详细的错误原因仅通过 webhook 通知返回。

请参阅 [API Reference – Webhooks](https://docs.tradevest.ai/api-reference/webhooks) 部分了解如何创建、更新和删除 webhook 订阅，以及 [Partner Webhooks](https://docs.tradevest.ai/api-reference/webhooks) 部分了解 webhook 负载详情。

## 1. 自然人 {#id-1.-natural-person}

### 创建自然人

在向待入驻人员请求所需信息后，发送请求以创建自然人记录。

实现时需要考虑以下业务规则：

- 如果 taxDetails.taxResidency = DE，则不需要 taxId。Tradevest 从当地政府机构获取税务 ID。
- 对于所有其他 taxResidency 值，必须提供 taxId。
- 如果 mainAddress.country = CA，则 mainAddress.state 字段为必填。

**请求**

```
POST /entities/natural-persons

{
  "gender": "MALE",
  "title": "PROFESSOR",
  "firstName": "John",
  "lastName": "Doe",
  "birthDay": "2005-11-19",
  "birthPlace": "Berlin",
  "birthCountry": "DE",
  "nationalities": [
    {
      "countryCode": "DE"
    }
  ],
  "taxDetails": [
    {
      "taxResidency": "DE"
    }
  ],
  "isUsNationality": false,
  "profession": "text",
  "professionGroup": "EMPLOYED",
  "mainAddress": {
    "street": "Doe Street",
    "streetNumber": "24",
    "city": "Berlin",
    "zip": "12345",
    "country": "DE"
  },
  "contact": {
    "phone": "123456789",
    "email": "john@doe.com"
  },
  "externalId": "0e03cbb8-91ea-484f-ae3c-bc665e05b5b6"
}
```

**响应**

```
200 OK

{
  "naturalPersonId": "2ef8762d-5128-44f3-86ef-10fc2312b7e9"
}
```

### 获取自然人

为获取自然人信息，发送以下请求。

**请求**

```
GET /entities/natural-persons/{naturalPersonId}
```

**响应**

```
200 OK

{
  "naturalPersonId": "fb2fab01-48cc-408b-8fec-56522cd75c91",
  "globalId": "509782378852",
  "createdOn": "2025-11-19T13:47:53.418576Z",
  "modifiedOn": "2025-11-19T13:47:53.418576Z",
  "naturalPersonStatus": "CREATED",
  "gender": "MALE",
  "title": "PROFESSOR",
  "firstName": "John",
  "lastName": "Doe",
  "birthDay": "2005-11-19",
  "birthPlace": "Berlin",
  "birthCountry": "DE",
  "nationalities": [
    {
      "countryCode": "DE"
    }
  ],
  "taxDetails": [
    {
      "taxResidency": "DE",
      "noTinConfirmation": false
    }
  ],
  "isUsNationality": false,
  "profession": "text",
  "professionGroup": "EMPLOYED",
  "mainAddress": {
    "street": "Doe Street",
    "streetNumber": "24",
    "city": "Berlin",
    "zip": "12345",
    "country": "DE"
  },
  "contact": {
    "phone": "123456789",
    "email": "john@doe.com"
  },
  "externalId": "0e03cbb8-91ea-484f-ae3c-bc665e05b5b6"
}
```

以下响应包含了 Tradevest 系统生成的一些变量（除时间戳外）：

- globalId：globalId 是与该自然人关联的唯一 ID。Tradevest 系统会验证自然人的匹配数据，并可能将其合并到同一自然人档案中。
- naturalPersonStatus：创建时，naturalPersonStatus 设置为 CREATED。

## 自然人身份验证 {#natural-person-identification}

### 创建身份验证

通过 Tradevest API 创建身份验证会启动与选定提供商（externalVerifier）的视频身份验证流程。

Tradevest API 目前支持：

- externalVerifier: WEB_ID
- identificationType: VIDEO_IDENT

您应提供一个 redirectUrl，自然人在身份验证流程完成后（无论成功还是失败/中止）将被重定向到该 URL。这可以是您应用/平台中的唯一 URL。

请注意，要成功创建身份验证，自然人必须年满 18 岁。

**请求**

```
POST /entities/identification-verifications

Requestor-ID: 123e4567-e89b-12d3-a456-426614174000

{
  "naturalPersonId": "fb2fab01-48cc-408b-8fec-56522cd75c91",
  "externalVerifier": "WEB_ID",
  "identificationType": "VIDEO_IDENT",
  "redirectUrl": "https://www.tradevest.ai"
}
```

**响应**

```
200 OK

{
  "identificationVerificationId": "b4414702-1a12-4554-b2b9-3e53a7e95f9d"
}
```

### 获取身份验证

为获取身份验证详情（最重要的是 identificationUrl），发送带有 identificationVerificationId 的请求。

**请求**

```
GET /entities/identification-verifications/{identificationVerificationId}
```

**响应**

```
200 OK

{
  "naturalPersonId": "9b29cd58-3105-4e18-ab4d-f4970ea29d4a",
  "identificationVerificationId": "4d18fa87-b233-4990-88cc-5a288828b8e8",
  "externalVerifier": "WEB_ID",
  "identificationType": "VIDEO_IDENT",
  "identificationUrl": "https://test.webid-solutions.de/service/index/cn/000792/aid/145588703",
  "createdOn": "2025-11-19T14:06:35.008247Z",
  "modifiedOn": "2025-11-19T14:06:35.008247Z",
  "status": "PENDING"
}
```

响应包含 identificationUrl。您应将客户重定向到给定 URL 以完成身份验证。

注意：在 sandbox 环境中，可以在 WebID 流程中手动点击完成此身份验证。

### Webhook 通知

通过订阅 webhook eventType: IDENTIFICATION_VERIFICATION_NOTIFICATION，您将收到状态变更的通知。

一旦 identification-verification 状态发生变更，webhook 通知将发送到 webhook 订阅中配置的 URL。

```
POST http://client-api-address/identification-verification-notification

{
  "identificationVerificationId": "4d18fa87-b233-4990-88cc-5a288828b8e8",
  "naturalPersonId": "9b29cd58-3105-4e18-ab4d-f4970ea29d4a",
  "modifiedOn": "2025-11-19T14:06:35.008247Z",
  "status": "APPROVED",
  "notificationType": "UPDATED"
}
```

### 验证完成

再次请求 identification-verifications endpoint 将返回状态为 APPROVED 的完整 identificationVerification 记录。

**响应**

```
200 OK

{
  "naturalPersonId": "9b29cd58-3105-4e18-ab4d-f4970ea29d4a",
  "identificationVerificationId": "4d18fa87-b233-4990-88cc-5a288828b8e8",
  "externalVerifier": "WEB_ID",
  "identificationType": "VIDEO_IDENT",
  "identificationUrl": "https://test.webid-solutions.de/service/index/cn/000792/aid/145588703",
  "documentId": "5395550f-9856-4d9f-8607-6cc2434fc4fe",
  "naturalPersonIdentificationId": "1ac56561-6aa4-4ad9-84cb-d25f238ce6bf",
  "createdOn": "2025-11-19T14:06:35.008247Z",
  "modifiedOn": "2025-11-19T14:06:35.008247Z",
  "status": "APPROVED"
}
```

## 客户 {#customer}

### 创建客户

一旦自然人已被我们的 KYC 提供商成功验证，即可创建客户档案。

在此步骤中，必须提供参考银行账户。该银行账户的 IBAN 将用于验证入账付款，也是可以触发出账付款的银行账户。

创建客户角色不会启动入驻。它只是为自然人准备入驻流程。

**请求**

```
POST /roles/customers

{
  "entityId": "9b29cd58-3105-4e18-ab4d-f4970ea29d4a",
  "entityType": "NATURAL_PERSON",
  "refAccounts": [
    {
      "bankName": "Test Bank",
      "iban": "DE75512108001245126199",
      "bic": "SOGEDEFFXXX",
      "type": "PRIMARY",
      "ownerName": "Test TesterqRwXkkwAs"
    }
  ],
  "labels": []
}
```

**响应**

```
200 OK

{
  "customerId": "5b5c7296-4782-4669-83c9-125b98b9ed4a"
}
```

### 获取客户

**请求**

```
GET /roles/customers/5b5c7296-4782-4669-83c9-125b98b9ed4a
```

**响应**

```
200 OK

{
  "customerId": "5b5c7296-4782-4669-83c9-125b98b9ed4a",
  "customerStatus": "CREATED",
  "createdOn": "2025-11-19T14:20:35.623181Z",
  "modifiedOn": "2025-11-19T14:20:35.623181Z",
  "entityId": "9b29cd58-3105-4e18-ab4d-f4970ea29d4a",
  "entityType": "NATURAL_PERSON",
  "refAccounts": [
    {
      "bankName": "Test Bank",
      "iban": "DE75512108001245126199",
      "bic": "SOGEDEFFXXX",
      "type": "PRIMARY",
      "ownerName": "Test TesterqRwXkkwAs"
    }
  ],
  "labels": []
}
```

customerStatus 最初为 CREATED，表示现在可以启动入驻。

## 条款与条件 {#terms-and-conditions}

除了您和客户同意的条款外，我们还要求客户签署 Tradevest 条款与条件以及数据隐私政策。

注意：条款与条件签名必须关联到特定客户。数据隐私政策签名记录在自然人层面，因此不需要 customerId。

文件由 Tradevest 团队上传，可以通过 GET /partner-documents endpoint 获取。

这些文件需要下载并展示给客户，客户接受后，该信息通过我们的 API 转发。

### 签署条款与条件

**请求**

```
POST /v2/documents/sign

{
  "partnerDocumentId": "{{documentId_TERMS_AND_CONDITIONS}}",
  "naturalPersonId": "{{naturalPersonId}}",
  "customerId": "{{customerId}}"
}
```

请求不仅必须包含 naturalPersonId 以识别签名人，还必须包含 customerId 以指明签署条款的客户。

**响应**

```
202 Accepted

null
```

### 签署数据隐私政策

**请求**

```
POST /v2/documents/sign

{
  "partnerDocumentId": "{{documentId_DATA_PRIVACY_POLICY}}",
  "naturalPersonId": "{{naturalPersonId}}"
}
```

**响应**

```
202 Accepted

null
```

## 入驻 {#onboarding}

完成上述所有步骤后，可以启动与我们平台的正式入驻。

入驻流程是异步的，通常在几秒内完成。在此阶段，将执行背景检查并验证提供的数据和文档签名的完整性。

我们强烈建议订阅 Webhook eventType: ONBOARDING_NOTIFICATION，以接收入驻状态更新以及入驻失败的原因。后者对于了解在触发另一次入驻尝试之前需要采取的措施非常重要。

### 启动入驻

在此场景中，待入驻客户的 roleType 设置为 CUSTOMER。理论上，自然人也可以以其他角色入驻（例如法人实体的代理或未成年人账户）。

**请求**

```
POST /roles/onboardings

{
  "roleType": "CUSTOMER",
  "roleId": "5b5c7296-4782-4669-83c9-125b98b9ed4a"
}
```

**响应**

```
200 OK

{
  "onboardingId": "9473f691-de72-486a-ae6b-8e46c3771c19"
}
```

### 获取入驻状态

除了监听 webhook 通知外，GET /roles/onboardings/{{onboardingId}} endpoint 将返回入驻的当前状态。

以下是有效的可能状态：

| 状态 | 含义 |
|------|------|
| CREATED | 入驻已启动。无需操作。 |
| PENDING | 背景检查进行中。无需操作。 |
| APPROVED | 客户已激活。可以为客户提供创建产品的选项。 |
| REJECTED | 可修复的验证问题。请查看收到的所有 webhook 错误以了解错误原因。 |
| INVALID | 阻塞性数据问题。请查看收到的所有 webhook 错误以了解错误原因。 |

**请求**

```
GET /roles/onboardings/{onboardingId}
```

**响应**

```
200 OK

{
  "onboardingId": "905050b4-e19c-4d0b-9d47-94611d1728d2",
  "status": "APPROVED",
  "roleType": "CUSTOMER",
  "roleId": "65f4dca7-b03e-423c-a32f-c04a7a7323d0",
  "createdOn": "2026-01-23T09:42:39.593204Z",
  "modifiedOn": "2026-01-23T10:00:08.256311Z"
}
```

成功入驻（状态：APPROVED）后，客户已完全激活，可以请求创建余额或托管账户和钱包。
