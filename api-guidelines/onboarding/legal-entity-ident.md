> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-guidelines/onboarding/legal-entity-partner-ident-service)

# 法人实体 - 合作伙伴身份验证服务

## 法人实体入驻 - 合作伙伴身份验证服务 {#legal-entity-onboarding-partner-ident-service}

本指南描述了使用 Tradevest API 对法人实体客户进行快乐路径入驻的流程，其中合作伙伴在外部执行自然人的身份验证。

入驻流程由一系列定义好的 API 调用组成，这些调用创建和关联所需的实体、角色、文档和授权，然后触发最终入驻。

Tradevest API 在设计上是异步的。大多数创建或更新操作会立即返回 UUID 或 HTTP 成功状态。资源的当前状态可以随时通过相应的 GET endpoint 获取。此外，Tradevest 会为相关的生命周期事件发出 webhook 通知。

## 所需步骤概览 {#overview-of-required-steps}

要将法人实体作为客户入驻，必须按以下顺序完成以下步骤：

- 前提条件（订阅 Webhooks）
- 创建法人实体（POST /entities/legal-entities）
- 创建法定代表人（POST /entities/{legalEntityId}/legal-representatives）
- 创建受益所有人（POST /entities/{legalEntityId}/beneficial-owners）
- 为法人实体创建客户角色（POST /roles/customers）
- 上传法人实体文档（POST /v2/documents）
- 创建自然人（代理）（POST /entities/natural-persons）
- 创建自然人身份验证（POST /entities/natural-persons/{naturalPersonId}/identification）
- 上传自然人身份验证证书（POST /v2/documents）
- 创建代理（POST /roles/proxies）
- 签署 Tradevest 法律文件（POST /v2/documents/sign）
- 将法人实体作为客户入驻（POST /roles/onboardings）
- 监控入驻状态（GET /roles/onboardings/{onboardingId}）

## 0. 前提条件 {#id-0.-prerequisites}

### Webhook 事件 {#webhook-event}

在开始入驻流程之前，请确保已为以下事件类型配置了 webhook 订阅，这些是监控入驻流程生命周期所必需的：

- LEGAL_ENTITY_NOTIFICATION
- LEGAL_REPRESENTATIVE_NOTIFICATION
- BENEFICIAL_OWNER_NOTIFICATION
- PROXY_NOTIFICATION
- CUSTOMER_NOTIFICATION
- NATURAL_PERSON_NOTIFICATION
- DOCUMENT_NOTIFICATION
- ONBOARDING_NOTIFICATION

强烈建议使用 Webhook 通知。如果未配置 webhook，合作伙伴必须主动轮询相应的 GET endpoint 以获取状态更新。需要注意的是，错误原因仅通过 webhook 通知返回。

请参阅 [API Reference – Webhooks](https://docs.tradevest.ai/api-reference/webhooks) 部分了解如何创建、更新和删除 webhook 订阅，以及 [Partner Webhooks](https://docs.tradevest.ai/api-reference/webhooks) 部分了解 webhook 负载详情。

## 1. 创建法人实体 {#id-1.-create-legal-entity}

在收集了待入驻法人实体的所有所需信息后，使用以下请求创建法人实体。

额外的必填参数包括：

- legalEntityIdentifier：如果您为客户创建 productCode 为 DEPOSITORY_ACCOUNT 的产品。

要获取有效的 naceSectors 值，请参阅 [API Reference](https://docs.tradevest.ai/api-reference/entities/search-nace-sectors#get-entities-legal-entities-search-nace-sectors) 中的相应部分。

**请求**

```
POST /entities/legal-entities

{
  "legalName": "TechNova Solutions GmbH",
  "legalForm": "LIMITED_LIABILITY_COMPANY",
  "naceSectors": [
    {
      "section": "C",
      "code": "26.40",
      "description": "Manufacture of consumer electronics"
    }
  ],
  "registerCountry": "DE",
  "registerNumber": "HRB123456",
  "registerCourt": "Amtsgericht München",
  "foundedOn": "2015-03-15",
  "mainAddress": {
    "street": "Maximilianstraße",
    "streetNumber": "12",
    "city": "Munich",
    "zip": "80333",
    "state": "Bavaria",
    "country": "DE"
  },
  "contact": {
    "phone": "+49 89 12345678",
    "email": "info@technova.de"
  },
  "taxNumber": "DE123456789",
  "fatcaCrsDeclaration": {
    "isForeignTaxResidency": false,
    "isSanctionedCountries": false,
    "fatcaClassification": "ACTIVE_NFE",
    "activeNfeType": "LE_BY_INCOME_ASSETS"
  }
}
```

**响应**

```json
{
  "legalEntityId": "90d741f0-f8ba-4f9b-9b87-18d4bff1a941"
}
```

随后的 GET /entities/legal-entities/{legalEntityId} 请求将返回完整的法人实体资源，包括以下系统生成的字段：

- globalId — 用于跨合作伙伴匹配法人实体的 Tradevest 全局唯一标识符
- createdOn
- modifiedOn
- legalEntityStatus

法人实体在明确触发入驻流程之前将保持 status: CREATED 状态。

## 2. 创建法定代表人 {#id-2.-create-legal-representatives}

法定代表人是被授权代表法人实体行事的自然人（例如执行交易）。每个法人实体至少需要一名法定代表人。

**关于代理的说明：** 法定代表人稍后可能被分配代理角色，以代表公司作为签署人行事。在入驻过程中，必须至少创建一个代理，该代理必须是法定代表人之一。在 Tradevest API 中，这被视为两个不同的资源。因此，我们建议您只收集一次自然人的数据，如果客户选择其中一位法定代表人作为代理，则重用之前收集的数据。需要注意的是，法定代表人和代理的数据集并不完全匹配。因此在请求客户输入时，需要同时收集两者的输入要求。

**关于受益所有人和法定代表人的说明：**

下表显示了每个 endpoint 所需的参数。所有字段的总和是作为代理的法定代表人所需的。

| Tradevest API 参数 | 法定代表人 | 作为代理的自然人 |
|---|---|---|
| gender | 不适用 | 必填 |
| firstName | 必填 | 必填 |
| lastname | 必填 | 必填 |
| birthDay | 必填 | 必填 |
| birthPlace | 必填 | 必填 |
| birthCountry | 必填 | 必填 |
| isUsNationality | 必填 | 必填 |
| nationalities | 必填 | 必填 |
| function | 必填 | 不适用 |
| soleSignatureAuthorized | 必填 | 不适用 |
| fatcaControllingPerson | 必填 | 不适用 |
| taxDetails.taxId | 如 fatcaControllingPerson: true 则必填 | 如 taxResidency 非 DE 则必填 |
| taxDetails.taxResidency | 如 fatcaControllingPerson: true 则必填 | 必填 |
| mainAddress{} | 非必填 | 必填 |
| contact.phone | 不适用 | 必填 |
| contact.email | 不适用 | 必填 |

**请求**

```
POST /entities/{legalEntityId}/legal-representatives

{
  "firstName": "Alexandra",
  "lastName": "Mueller",
  "birthDay": "1985-07-14",
  "birthPlace": "Munich",
  "birthCountry": "DE",
  "isUsNationality": false,
  "nationalities": [
    "DE"
  ],
  "function": "MANAGING_DIRECTOR",
  "soleSignatureAuthorized": true,
  "fatcaControllingPerson": false
}
```

**响应**

```json
{
  "legalRepresentativeId": "515e5964-b245-431b-9537-a56cf9bce899"
}
```

对于每个法定代表人，Tradevest 系统会自动生成以下字段：

- globalId
- createdOn
- modifiedOn
- status

创建完所有法定代表人后，继续下一步。

## 3. 创建受益所有人 {#id-3.-create-beneficial-owners}

必须为每个直接或间接拥有 25% 或以上以下权益的自然人创建受益所有人：

- 法人实体的股权
- 投票权

每个此类受益所有人被分配类型 REAL_UBO_25。

如果不存在满足此阈值的受益所有人，系统将根据与法人实体关联的法定代表人自动创建虚拟受益所有人（FICTIVE_UBO）。这确保了符合受益所有权的监管要求。

**请求**

```
POST /entities/{legalEntityId}/beneficial-owners

{
  "firstName": "Elena",
  "lastName": "Schneider",
  "birthDay": "1979-11-02",
  "birthPlace": "Hamburg",
  "birthCountry": "DE",
  "taxDetails": [
    {
      "taxId": "DE987654321",
      "taxResidency": "DE",
      "noTinConfirmation": false
    }
  ],
  "isUsNationality": false,
  "nationalities": [
    "DE"
  ],
  "uboRelationship": "DIRECTLY_HOLDING_25",
  "share": 35,
  "votingRights": 35
}
```

**响应**

```json
{
  "beneficialOwnerId": "b2e7cfa9-a912-472a-bee2-9ca7cd971b97"
}
```

相应的 GET /entities/beneficial-owners/{beneficialOwnerId} endpoint 返回完整的受益所有人资源，包括：

- globalId
- status
- boType
- createdOn
- modifiedOn

在触发入驻之前，必须创建所有必需的受益所有人。

## 4. 为法人实体创建客户角色 {#id-4.-create-customer-role-for-legal-entity}

要将法人实体明确标记为客户，必须创建客户角色。此步骤还定义了用于收款和付款的参考账户。

创建客户不会触发入驻。它只是分配 CUSTOMER 角色并为实体准备入驻。

**请求**

```
POST /roles/customers

{
  "entityId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "entityType": "LEGAL_ENTITY",
  "refAccounts": [
    {
      "bankName": "Deutsche Bank AG",
      "iban": "DE89370400440532013000",
      "bic": "DEUTDEFF",
      "type": "PRIMARY",
      "ownerName": "TechNova Solutions GmbH"
    }
  ]
}
```

**响应**

```json
{
  "customerId": "18320faf-b998-4fab-9912-a14eda099a26"
}
```

客户资源可通过 GET /roles/customers/{customerId} 获取。

Tradevest 系统创建的参数包括：

- customerId
- customerStatus
- createdOn
- modifiedOn

## 5. 上传法人实体文档 {#id-5.-upload-legal-entity-documents}

Tradevest 依赖合作伙伴执行 KYC/KYB 检查。为确保监管合规，必须上传特定的法人实体文档。

文档通过 POST /v2/documents 上传。每个文档必须包含元数据并关联到相关实体。所有文档上传请求必须包含 Requestor-Id 头，设置为上传文件的 naturalPersonId。

所需的文档类型取决于实体的法律形式：

| legalForm | documentType |
|---|---|
| LIMITED_LIABILITY_COMPANY | CURRENT_REGISTRY_EXTRACT, SHAREHOLDER_LIST |
| PUBLIC_LIMITED_COMPANY | CURRENT_REGISTRY_EXTRACT, TRANSPARENCY_REGISTER_EXTRACT |
| FOUNDATION | CURRENT_REGISTRY_EXTRACT, STATUTE |
| ASSOCIATION | STATUTE |
| REGISTERED_BUSINESSMAN | CURRENT_REGISTRY_EXTRACT |
| LIMITED_PARTNERSHIP | CURRENT_REGISTRY_EXTRACT, TRANSPARENCY_REGISTER_EXTRACT |
| GENERAL_PARTNERSHIP | CURRENT_REGISTRY_EXTRACT, SHAREHOLDER_LIST, TRANSPARENCY_REGISTER_EXTRACT |
| LIMITED_LIABILITY_COMPANY_AND_LIMITED_PARTNERSHIP | CURRENT_REGISTRY_EXTRACT, SHAREHOLDER_LIST, TRANSPARENCY_REGISTER_EXTRACT |
| PARTNERSHIP | PARTNERSHIP_AGREEMENT |

此外还需注意：

- 允许的文件 MIME 类型：仅 PDF
- 最大文件大小：6 MB

如果未上传所有必需的法人实体文档，入驻将失败。

**请求**

```
POST /v2/documents

{
  "document": {
    "name": "Registry Extract",
    "resourceType": "LEGAL_ENTITY",
    "type": "CURRENT_REGISTRY_EXTRACT",
    "resourceId": "90d741f0-f8ba-4f9b-9b87-18d4bff1a941"
  },
  "file": "binary"
}
```

**响应**

```json
{
  "documentId": "1a1e3a46-2b99-48b8-a8c8-15b747af2095"
}
```

成功完成此步骤后，法人实体的所有信息均已提供，接下来需要创建签署人的代理，以允许这些人代表公司行事。

## 6. 创建代理的自然人 {#id-6.-create-natural-person-for-proxy}

必须创建将被授权代表法人实体行事的自然人（签署人）。这些人可以是法定代表人或实体指定的其他个人。

**请求**

```
POST /entities/natural-persons

{
  "gender": "MALE",
  "firstName": "Lukas",
  "lastName": "Weber",
  "birthDay": "1997-10-20",
  "birthPlace": "Berlin",
  "birthCountry": "DE",
  "nationalities": [
    {
      "countryCode": "DE"
    }
  ],
  "taxDetails": [
    {
      "taxId": "4243882385647",
      "taxResidency": "DE"
    }
  ],
  "isUsNationality": false,
  "mainAddress": {
    "street": "Bakalarska",
    "streetNumber": "34",
    "city": "Berlin",
    "zip": "22-333",
    "country": "DE"
  },
  "contact": {
    "phone": "123456789",
    "email": "lukas@weber.com"
  }
}
```

**响应**

```json
{
  "naturalPersonId": "cc2a0ccd-734c-4ad9-bbbe-c27eab2fdd7a"
}
```

## 7. 创建自然人身份验证 {#id-7.-create-natural-person-identification}

由于合作伙伴在外部执行身份验证，身份验证结果必须传输到 Tradevest。

**请求**

```
POST /entities/natural-persons/{naturalPersonId}/identification

{
  "externalVerifier": "ID_NOW",
  "identificationType": "VIDEO_IDENT",
  "identificationDate": "2026-01-22",
  "identificationDocumentType": "ID",
  "documentNumber": "3859937928234",
  "documentCountry": "DE",
  "documentIssuer": "DE",
  "documentIssueDate": "2019-08-24",
  "documentExpiryDate": "2050-08-24"
}
```

**响应**

此请求返回 HTTP 状态码 202 Accepted。

## 8. 上传身份验证证书 {#id-8.-upload-identification-certificate}

对于每个作为代理的自然人，必须上传总结身份验证流程的身份验证证书。

**请求**

```
POST /v2/documents

{
  "name": "Identification Certificate",
  "type": "IDENTIFICATION_CERTIFICATE",
  "resourceType": "NATURAL_PERSON",
  "resourceId": "cc2a0ccd-734c-4ad9-bbbe-c27eab2fdd7a"
}
```

**响应**

```json
{
  "documentId": "c4ea16d1-322c-444d-9f72-f32b543ad7ed"
}
```

## 9. 创建代理 {#id-9.-create-proxies}

要授权自然人代表法人实体行事，创建 proxyType 为 SIGNATORY 的代理。目前仅支持 scopeType: INDIVIDUAL（个人代理）。

可以创建多个代理，也可以在后期[添加](https://docs.tradevest.ai/api-reference/roles/onboardings)或[停用](https://docs.tradevest.ai/api-reference/roles/offboarding)。

**请求**

```
POST /roles/proxies

{
  "proxyType": "SIGNATORY",
  "naturalPersonId": "cc2a0ccd-734c-4ad9-bbbe-c27eab2fdd7a",
  "entityId": "90d741f0-f8ba-4f9b-9b87-18d4bff1a941",
  "entityType": "LEGAL_ENTITY",
  "validityType": "UNLIMITED",
  "scopeType": "INDIVIDUAL"
}
```

**响应**

```json
{
  "proxyId": "16195271-d3da-4507-acc2-797b0236b37b"
}
```

## 10. 签署 Tradevest 法律文件 {#id-10.-sign-tradevest-legal-documents}

在入驻之前，Tradevest 法律文件（如条款与条件、数据隐私政策）必须展示给客户并获得接受。

只有 proxyType 为 SIGNATORY 的代理才有权签署这些文件。

签署流程包括：

- 获取有效文件
- 下载文件内容
- 向用户展示文件
- 用户接受
- 提交签名确认

### 获取有效的待签文件 {#request-valid-documents-to-be-signed}

对于每个合作伙伴，Tradevest 上传有效的法律文件，可通过合作伙伴文档 endpoint 访问。为确保您始终引用要向客户展示的有效文件，可以发送以下请求：

**请求**

- GET /partner-documents?isValid=true&documentType=DATA_PRIVACY_POLICY
- GET /partner-documents?isValid=true&documentType=TERMS_AND_CONDITIONS

**响应**（DATA_PRIVACY_POLICY 示例）

```json
{
  "data": [
    {
      "documentId": "09f7e302-be3b-4d4a-a654-95a872356dc7",
      "size": 136948,
      "version": 6,
      "validFrom": "2025-12-17",
      "name": "DPP",
      "type": "DATA_PRIVACY_POLICY",
      "createdOn": "2025-12-17T08:38:31.104169414Z",
      "modifiedOn": "2025-12-17T08:38:31.104169538Z"
    }
  ],
  "pagination": {
    "cursor": "",
    "limit": 20
  }
}
```

### 下载文件并展示给客户 {#download-document-and-show-to-customer}

要下载最新文件，发送以下请求：

**请求**

```
POST /partner-documents/{documentId}/file
```

**响应**

响应是 base64 解码的文件，必须由合作伙伴的应用进行编码。上面的示例中，响应通过中间的省略号进行了大幅缩短……

```
JVBERi0xLjMKJcTl8uXrp/O.....CiUlRU9GCg==
```

### 发送签名确认 {#send-signature-confirmation}

在客户有机会阅读文件并通过勾选复选框确认后，发送签名请求。

请求中的 naturalPersonId 应为签署文件的人的 ID。

**请求**（此处仅展示一个文件的示例）

```
POST /v2/documents/sign

{
  "partnerDocumentId": "a23097ae-214b-4083-8f85-f74aaa9993ef",
  "naturalPersonId": "8696b558-d043-4cc1-a872-8b27ea3272f4",
  "customerId": "18320faf-b998-4fab-9912-a14eda099a26"
}
```

**响应**

此请求仅返回 HTTP 状态码 202 Accepted。

## 11. 将法人实体作为客户入驻 {#id-11.-onboard-legal-entity-as-customer}

### 触发入驻流程 {#trigger-onboarding-process}

作为法人实体客户入驻的最后一步，需要为法人实体触发实际的入驻流程。请确保上述所有步骤均已正确执行（实体状态有效、文档已上传、必填字段已提供）。

触发此流程后，将启动一些异步处理，根据法人实体结构的数据量和复杂性，可能需要几秒到几分钟。

此流程可能的结果包括：

- **可修复的验证问题：** 如果验证失败与可修复的问题相关（如缺少文档或缺少代理），则仅将入驻状态设置为 REJECTED，而所有相关元素恢复为 CREATED 状态。合作伙伴将收到具体验证错误的通知，必须在发起新的入驻请求之前进行必要的更正（添加缺少的文档或代理）。
- **关键验证问题：** 如果验证失败涉及无法更正的敏感数据，或者出于合规原因不应将实体入驻系统，则入驻的所有元素都将被拒绝。

在两种情况下，合作伙伴都会收到验证结果的通知。

**请求**

```
POST /roles/onboardings

{
  "roleType": "CUSTOMER",
  "roleId": "{{customerId}}"
}
```

**响应**

```json
{
  "onboardingId": "c1e98eed-c7db-4453-8964-51819a8be6cd"
}
```

## 12. 监控入驻状态 {#id-12.-monitor-onboarding-status}

通过查询 onboardings endpoint 和订阅 ONBOARDING_NOTIFICATION webhook，您可以监控入驻流程。在初始 CREATED 状态后，以下状态可能出现：

- **INVALID：** 如果之前创建的任何实体的状态不正确。
- **PENDING：** 如果实体状态验证成功，入驻状态将在进行所有背景检查时变为 PENDING。
- **APPROVED：** 所有背景检查成功完成后。
- **REVIEW：** 对于非德国注册的公司，背景检查不完全自动化，因此状态将始终为 REVIEW。某些德国公司也需要 Tradevest 运营团队进行人工审查。
- **REJECTED：** 如果我们的合规和风险规则不批准该客户。

**请求**

```
GET /roles/onboardings/{onboardingId}
```

**响应**

```json
{
  "onboardingId": "c1e98eed-c7db-4453-8964-51819a8be6cd",
  "status": "APPROVED",
  "roleType": "CUSTOMER",
  "roleId": "18320faf-b998-4fab-9912-a14eda099a26",
  "createdOn": "2026-01-23T09:42:39.593204Z",
  "modifiedOn": "2026-01-23T10:00:08.256311Z"
}
```
