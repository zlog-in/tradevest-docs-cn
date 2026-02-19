> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/natural_person_management)

# 自然人管理

本文档概述了自然人实体的准备和管理流程。有关具体操作的详细信息，请参阅相关文档。

## 自然人准备

### 自然人准备步骤

要准备自然人实体，合作伙伴必须根据该人是成人还是儿童执行不同的步骤。有关自然人创建和更新的详细验证规则和流程，请参阅[自然人创建流程](/documentation/entity_role_management_after_refactor/natural_person_create_process)。

#### 成年自然人

要准备成年自然人实体，合作伙伴必须：

- 使用 `POST /entities/natural-persons` endpoint 发送自然人数据
- 方案 A：使用 `POST /entities/natural-persons/{naturalPersonId}/identifications` 发送自然人身份识别数据
- 方案 A：使用 `POST /v2/documents` endpoint 上传验证文档，设置适当的 resourceType（NATURAL_PERSON）和 resourceId（naturalPersonId）
- 方案 B：使用外部验证方法（参见[身份识别验证](#身份识别验证)部分）：
  - 使用 `POST /entities/identification-verifications` 创建验证请求
  - 获取验证链接并完成流程
  - 系统自动创建身份识别文档和身份记录
- 使用 `POST /v2/documents/sign` endpoint 签署必需文档，提供 partnerDocumentId、naturalPersonId，以及可选的 customerId（用于条款和条件）

#### 未成年自然人

准备未成年自然人实体（18 岁以下）需要：

- 使用 `POST /entities/natural-persons` 创建儿童的自然人记录
- 使用 `POST /entities/natural-persons/{naturalPersonId}/identifications` 发送身份识别数据
- 在儿童的联系信息中，提供其中一位监护人的联系方式
- 使用 `POST /v2/documents` 上传儿童实体的必需文档，文档类型为 BIRTH_CERTIFICATE
- 对于儿童的监护人，执行 `POST /v2/documents/sign`，需要自然人 ID 和合作伙伴文档 ID。此外，还需要在客户上下文中签署条款和条件文档（请求体中应设置 customer ID），该客户即为 proxy 将要设置的客户。数据隐私政策仅在自然人尚未签署的情况下才需要签署（无客户上下文）

监护人将在角色分配期间通过 proxy 关系单独创建并关联到未成年自然人。

#### 身份识别验证

在 onboarding 过程中，每个自然人必须按照 KYC 要求进行身份识别。合作伙伴有两种身份识别验证选项：

- **文档上传方法：** 合作伙伴可以通过 `POST /v2/documents` endpoint 上传身份识别证书（成人使用文档类型 IDENTIFICATION_CERTIFICATE，未成年人使用 BIRTH_CERTIFICATE），并通过 `POST /entities/natural-persons/{naturalPersonId}/identifications` 创建身份记录。
- **外部验证方法：** 合作伙伴可以使用 `POST /entities/identification-verifications` endpoint 发起与外部服务提供商的身份识别验证流程（目前支持 WebID 的 VIDEO_IDENT 识别类型）。

使用外部验证方法时：

- 使用 `POST /entities/identification-verifications` 创建验证请求，提供自然人 ID、外部验证方类型和识别类型
- 从响应的 identificationUrl 字段获取验证链接，或使用 `GET /entities/identification-verifications/{identificationVerificationId}` 获取
- 验证流程成功完成后，系统将自动：
  - 创建附加到自然人的 IDENTIFICATION_CERTIFICATE 类型文档
  - 创建身份记录（包含护照或身份证等身份识别文档元数据）

可以使用 `GET /entities/identification-verifications/{identificationVerificationId}` 跟踪验证流程状态，使用 `GET /entities/identification-verifications` 获取所有验证尝试的列表。

## 自然人文档要求

### 成年自然人的文档要求

必需文档：

- IDENTIFICATION_CERTIFICATE - 所有成年自然人（18 岁及以上）必需
- PROOF_OF_RESIDENCE - 非德国主要地址必需（当主要地址国家不是 DE 时）
- TIN_NA_CONFIRMATION - 如果税务详情中 NoTinConfirmation 设置为 true 则必需

### 未成年自然人（未成年人）的文档要求

必需文档：

- BIRTH_CERTIFICATE - 所有未成年人（18 岁以下）必需
- PROOF_OF_RESIDENCE - 非德国主要地址必需（当主要地址国家不是 DE 时）
- TIN_NA_CONFIRMATION - 如果税务详情中 NoTinConfirmation 设置为 true 则必需

重要说明：

- IDENTIFICATION_CERTIFICATE 对未成年人无效 - 仅接受 BIRTH_CERTIFICATE
- 系统自动验证未成年人使用出生证明，成年人使用身份识别证书

### 文档签署流程

对于成年自然人：

- 使用 `POST /v2/documents/sign` endpoint，提供 partnerDocumentId 和 naturalPersonId
- 可选包含 customerId 用于条款和条件

对于未成年自然人：

- 监护人必须代表儿童执行文档签署
- 需要自然人 ID 和合作伙伴文档 ID
- 必须在客户上下文中签署条款和条件文档（需要 customer ID）
- 数据隐私政策仅在之前未在无客户上下文中签署时才需要签署

## 联名人准备

### 联名人准备步骤

要准备联名人实体，合作伙伴必须：

- 使用 `POST /entities/natural-persons` 创建第一个自然人
- 使用 `POST /entities/natural-persons/{naturalPersonId}/identifications` 发送第一个人的身份识别数据
- 使用 `POST /entities/natural-persons` 创建第二个自然人
- 使用 `POST /entities/natural-persons/{naturalPersonId}/identifications` 发送第二个人的身份识别数据
- 使用 `POST /entities/joint-persons` 创建联名人，提供自然人 ID（np1Id、np2Id）
- 使用 `POST /v2/documents` 为两个人上传验证文档，resourceType 设置为 NATURAL_PERSON
- 使用 `POST /v2/documents/sign` 为两个自然人签署必需文档

### 联名人文档要求

必需文档：

- IDENTIFICATION_CERTIFICATE - 两个自然人均需要（如果是成人）
- BIRTH_CERTIFICATE - 两个自然人均需要（如果是未成年人）
- PROOF_OF_RESIDENCE - 两个自然人均需要（非德国主要地址）
- TIN_NA_CONFIRMATION - 两个自然人均需要（如果税务详情中 NoTinConfirmation 设置为 true）

文档上传流程：

- 使用 `POST /v2/documents` 为两个人上传验证文档，resourceType 设置为 NATURAL_PERSON
- 使用 `POST /v2/documents/sign` 为两个自然人签署必需文档

有关自然人生命周期管理的全面信息，请参阅以下详细流程指南：

### 创建流程

- [自然人创建流程](/documentation/entity_role_management_after_refactor/natural_person_create_process) - 完整指南涵盖：
  - 验证框架（静态和异步验证）
  - 业务流程和结果
  - 重复检测和审核程序
  - 地理合规和 NACE 行业验证
  - 人工审核流程和管理任务处理

### 更新流程

- [自然人更新流程](/documentation/entity_role_management_after_refactor/natural_person_update_process) - 详细文档涵盖：
  - 不同字段更新的文档要求
  - 基于状态的更新规则（ACTIVE 状态要求）
  - 受限数据变更和人工审核触发
  - 死亡日期更新特殊流程
  - 地理和税务合规验证
