> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/onboarding)

# Onboarding

## Onboarding 流程概述

平台支持三种可以准备和管理的实体类型：

- 自然人
- 法人实体
- 联名人

Onboarding 流程遵循结构化方法：

1. 实体准备 - 创建和准备实体所需的所有数据和文档
2. 角色分配 - 为实体分配适当的角色（客户、proxy）
3. Onboarding 启动 - 根据实体类型和业务需求启动适当的 onboarding 流程

平台提供三种不同的 onboarding 流程：

- **客户 Onboarding（角色）** - 处理客户角色及所有相关实体（proxy、受益所有人）onboarding 的综合流程。这是使用 `POST /roles/onboardings` 为新客户 onboarding 的主要方法。
- **Proxy Onboarding（角色）** - 用于向已活跃客户添加新 proxy 的专门流程，使用 `POST /roles/onboardings` 并设置适当的 type 参数。
- **受益所有人 Onboarding（实体）** - 用于向已活跃法人实体客户添加新受益所有人的专门流程，使用 `POST /entities/onboardings`。

每个 onboarding 流程都是异步的，包括：

- 验证实体和角色数据及必需文档
- 验证参考账户 IBAN（用于客户）
- 执行附加检查如 KYC（了解你的客户）

每个流程完成后，通过 webhook 向合作伙伴发送通知：

- Onboarding Notification
- Customer Notification
- Natural Person Notification
- Joint Person Notification
- Legal Entity Notification
- Beneficial Owner Notification
- Proxy Notification
- Document Notification

已 onboarding 的客户默认不会激活任何产品。合作伙伴必须创建客户产品以允许客户创建转账和订单。合作伙伴应使用 Get Product Definitions API 获取可为其客户创建的活跃产品列表。

## 实体准备

在开始任何 onboarding 流程之前，必须创建和准备相关实体。

- 自然人和联名人准备：有关准备自然人（成人和儿童）和联名人的详细信息，包括身份识别验证方法，请参阅[自然人管理](/documentation/entity_role_management_after_refactor/natural_person_management)。
- 法人实体准备：有关准备法人实体的详细信息，包括受益所有人和法定代表人，请参阅[法人实体管理](/documentation/entity_role_management_after_refactor/legal_entity_management)。

## 角色分配

准备好实体后，可以为其分配角色。

有关角色管理、分配和 onboarding 流程的全面信息，请参阅[角色管理](/documentation/entity_role_management_after_refactor/roles_management)。

### 客户角色分配

要为实体分配客户角色，合作伙伴必须：

- 使用 `POST /roles/customers` 为实体分配客户角色，提供 entityId 和 entityType
- 使用 `POST /v2/documents/` 上传与客户角色相关的必需文档，resourceType 设置为 CUSTOMER

### Proxy 角色分配

要分配 proxy 角色，合作伙伴必须：

- 确保代表自然人和被代表的实体均已创建
- 使用 `POST /roles/proxies` 分配 proxy 角色，提供自然人的 ID 以及被代表实体的 entityId 和 entityType
- 使用 `POST /v2/documents/` 上传 proxy 特定的必需文档，resourceType 设置为 PROXY：
  - Guardian proxy：PROOF_OF_SINGLE_CUSTODY、PROOF_OF_CUSTODY
  - Liquidator proxy：INSOLVENCY_ORDER
  - 具有死亡有效性的 General Power of Attorney：INHERITANCE_LEGITIMATION
  - 其他 proxy 类型：通用文档（GENERAL、CONTRACTS 等）

## Onboarding 类型

### 客户 Onboarding

客户 onboarding 是处理客户角色及所有相关实体（proxy、受益所有人）onboarding 的综合流程。通过调用 `POST /roles/onboardings` 启动。

有关详细的角色管理信息，请参阅[角色管理](/documentation/entity_role_management_after_refactor/roles_management)。

与实体创建流程不同，客户 onboarding 不在 API 层面执行任何静态验证。所有验证、核实和处理都在 onboarding 流程启动后通过内部系统处理异步进行。该流程由多个异步步骤组成：初始验证、KYC 核实和潜在的人工审核流程，所有这些都通过系统的内部流程框架协调。

#### 流程步骤

- 流程启动：通过调用 `POST /roles/onboardings` 并提供 customer ID 启动客户 onboarding。
- 异步处理：系统创建 onboarding 记录并开始异步处理。
- 数据获取：系统获取客户的所有相关实体、角色和文档。
- 验证执行：系统异步执行所有验证。
- 流程走向：根据验证结果，流程要么成功完成，要么路由到审核/拒绝。

#### 验证详情

客户 onboarding 中的所有验证都是异步的，由系统执行：

**客户和实体验证：**

- 客户状态核实（必须为 CREATED）
- 实体特定状态验证（自然人、法人实体、联名人）
- 自然人死亡日期验证
- 实体身份识别核实

**文档验证：**

- 基于实体类型的必需文档存在性验证
- 文档状态核实
- 文档签名验证
- 实体特定文档要求

**关系验证：**

- Proxy 验证和状态核实
- 未成年客户的监护人验证

**业务逻辑验证：**

- KYC 核实流程
- 法人实体的供应商数据核实

#### 实体类型特定验证

**自然人客户验证**

实体状态验证：

- 自然人状态必须为 CREATED 或 ACTIVE
- 客户状态必须为 CREATED
- Onboarding 期间不得设置死亡日期

文档验证：

- IDENTIFICATION_CERTIFICATE（必需）
- PROOF_OF_RESIDENCE（非德国主要地址必需 - 当主要地址国家不是 DE 时）
- 自然人身份识别必须完整有效
- 必需文档的签名必须存在
- 未成年人：BIRTH_CERTIFICATE（必需）

**法人实体客户验证**

实体状态验证：

- 法人实体状态必须为 CREATED 或 ACTIVE
- 客户状态必须为 CREATED

文档验证（基于法律形式）：

- CURRENT_REGISTRY_EXTRACT（大多数法律形式必需）
- SHAREHOLDER_LIST（某些法律形式必需）
- PARTNERSHIP_AGREEMENT（合伙企业必需）
- TRANSPARENCY_REGISTER_EXTRACT（特定情况必需）
- BUSINESS_REGISTRATION（某些法律形式必需）
- STATUTE（某些法律形式必需）
- 未知法律形式触发人工核实

供应商数据核实：

- 与外部法人实体数据提供商进行核实
- 提交数据与供应商记录的比对
- 检测需要人工审核的差异
- 自动为差异创建管理任务

**联名人客户验证**

实体状态验证：

- 两个自然人必须具有有效状态（CREATED 或 ACTIVE）
- 两个自然人必须具有不同的 ID（不能是同一人）
- 客户状态必须为 CREATED
- 两个自然人的死亡日期验证

文档验证：

- 两个自然人的 IDENTIFICATION_CERTIFICATE（必需）
- 两个自然人的 PROOF_OF_RESIDENCE（非德国主要地址必需 - 当主要地址国家不是 DE 时）
- 两个自然人的身份识别必须完整
- 两个自然人的文档签名必须存在
- 两个自然人必须是成年人（18 岁或以上）

**Proxy 特定验证**

Guardian Proxy：

- 18 岁以下自然人客户的监护人 proxy 验证：
  - 至少需要一名监护人。
  - 监护人必须达到法定年龄（18 岁或以上）且不能与客户为同一人。
  - Custody 验证：JOINT_CUSTODY 需要两名监护人，SINGLE_CUSTODY 只允许一名。
- Proxy 的自然人：
  - 状态必须为 CREATED 或 ACTIVE
  - 具有有效的身份识别
  - 具有 IDENTIFICATION_CERTIFICATE
  - 已签署合作伙伴文档
- Proxy 状态必须为 CREATED 或 ACTIVE。
- Guardian 的必需 proxy 文档：
  - PROOF_OF_CUSTODY 始终必需。
  - SINGLE_CUSTODY 类型还需要 PROOF_OF_SINGLE_CUSTODY。

Signatory Proxy：

- Proxy 的自然人：
  - 状态必须为 CREATED 或 ACTIVE
  - 具有有效的身份识别
  - 具有 IDENTIFICATION_CERTIFICATE
  - 已签署合作伙伴文档
- Proxy 状态必须为 CREATED 或 ACTIVE。
- 每个签署人 proxy 必须有匹配的法人实体法定代表人。
- 如果法定代表人 SoleSignatureAuthorized=true，则 proxy 的 scope type 必须设置为 INDIVIDUAL，否则应设置为 JOINT。
- Scope type 验证（INDIVIDUAL 用于独立签名，JOINT 用于联合签名）

Joint Account Holder 验证：

- Joint Account Holder proxy 在联名人客户 onboarding 期间自动创建
- 这些 proxy 以 ACTIVE 状态为联名人客户中的两个自然人创建
- Joint Account Holder proxy 不能手动创建 - 它们由系统生成
- Proxy 验证遵循标准自然人 proxy 规则（有效身份识别、文档等）

General Power of Attorney 验证：

- Proxy 的自然人：
  - 状态必须为 CREATED 或 ACTIVE
  - 具有有效的身份识别
  - 具有 IDENTIFICATION_CERTIFICATE
  - 已签署合作伙伴文档
- Proxy 状态必须为 CREATED 或 ACTIVE。
- 对于 validity type IN_CASE_OF_DEATH，proxy 必须具有 INHERITANCE_LEGITIMATION 文档

#### 验证流程

客户 onboarding 验证流程遵循以下步骤：

1. 初始化流程：Onboarding 以 CREATED 状态创建。
2. 获取客户数据：系统检索客户组合及所有相关实体。
3. 获取关系：系统获取所有处于 CREATED 状态的相关 proxy 和受益所有人。
4. 获取文档：系统检索客户和相关实体的所有必需文档。
5. 执行验证：针对获取的数据执行所有验证。
6. 处理结果：根据验证结果处理。

**验证结果**

即时拒绝：

- 关键验证失败（无效状态、设置了死亡日期等）导致 onboarding 和所有相关实体被拒绝。客户和实体设置为 REJECTED 状态。

仅 Onboarding 拒绝：

- 非关键验证失败仅导致 onboarding 被拒绝。客户和实体保持 CREATED 状态。

需要人工审核：

- 法人实体供应商核实差异或未知法律形式导致创建管理任务和 REVIEW 状态。

验证成功：

- 所有验证通过，实体设置为 PENDING 状态，KYC 核实流程自动启动。

#### KYC 集成

验证成功后，客户 onboarding 流程与 KYC 核实集成：

**KYC 核实流程：**

- 验证通过后自动启动 KYC 核实。
- 系统将客户和相关实体发送到自动化 KYC 筛查。
- 针对合规数据库和外部服务执行 KYC 核实。

**KYC 结果：**

- 有效：自动批准和激活实体。
- 需要人工审核：为人工核实创建管理任务。
- 重复 KYC：可能触发额外的核实轮次。
- 拒绝：实体可能基于 KYC 发现被拒绝。

**管理任务集成：**

- 为人工审核情况（数据差异、KYC）自动创建管理任务。
- 回调机制在管理决策后继续处理。

#### 错误处理

- 验证错误：失败导致带有错误详情的适当 Onboarding Notification。
- 流程监控：所有步骤都被跟踪，对瞬态失败有重试机制。
- 通知系统：合作伙伴在 onboarding、实体、文档和角色的所有状态变更中收到 webhook 通知。

### Proxy Onboarding

Proxy onboarding 专门用于向现有客户添加新 proxy。这个专门流程：

- 仅处理 proxy 角色，不处理整个客户档案
- 需要状态适当的现有客户：
  - 大多数 proxy 类型需要 ACTIVE 客户
  - IN_CASE_OF_DEATH validity type 的 General Power of Attorney 需要 ESTATE 客户
- 用于现有客户需要添加新 proxy 的情况

要启动 proxy onboarding 流程，使用 `POST /roles/onboardings` 并在请求中指定适当的 onboarding 类型。

#### 验证

Proxy onboarding 中的所有验证都是异步的，由系统执行：

**实体状态验证：**

- 自然人状态必须为 CREATED 或 ACTIVE
- 特殊情况：对于 IN_CASE_OF_DEATH validity type 的 GPoA：
  - 自然人状态必须为 DECEASED
  - 客户状态必须为 ESTATE（必需）
- 所有其他 proxy 类型需要客户存在且为 ACTIVE
- 死亡日期验证（IN_CASE_OF_DEATH validity type 的 GPoA 除外）

**Proxy 状态验证：**

- Proxy 状态必须为 CREATED 或 ACTIVE

**文档验证：**

- IDENTIFICATION_CERTIFICATE（自然人必需）
- 自然人身份识别必须完整有效
- 必需合作伙伴文档的签名必须存在
- 基于 proxy 类型的 proxy 特定文档：
  - Guardian：PROOF_OF_CUSTODY、PROOF_OF_SINGLE_CUSTODY（用于单一监护）
  - 具有死亡有效性的 GPoA：INHERITANCE_LEGITIMATION

**业务逻辑验证：**

- Proxy 类型特定验证（Guardian custody 逻辑、Signatory scope 匹配）
- 未成年客户的监护人验证（custody type 要求）
- 签署人与法定代表人的匹配（用于法人实体客户）
- KYC 核实流程

有关详细的 proxy 角色管理信息，请参阅[角色管理](/documentation/entity_role_management_after_refactor/roles_management)。

### 受益所有人 Onboarding

受益所有人 onboarding 专门用于向已活跃的法人实体客户添加新受益所有人。这个专门流程：

- 仅处理受益所有人实体
- 需要已活跃的法人实体客户
- 用于现有法人实体客户需要添加新受益所有人的情况

要启动受益所有人 onboarding 流程，使用 `POST /entities/onboardings`。

#### 验证

受益所有人 onboarding 中的所有验证都是异步的，由系统执行：

**实体状态验证：**

- 受益所有人状态必须为 CREATED
- 法人实体状态必须为 ACTIVE
- Onboarding 期间不得设置死亡日期

**业务逻辑验证：**

- 受益所有人类型验证（REAL_UBO_25 等）
- 股份和投票权验证：
  - 股份 > 0 时，类型必须为 REAL_UBO_25
  - 投票权 > 0 时，类型必须为 REAL_UBO_25
- REAL_UBO_25 类型的 UBO 关系验证
- 法人实体所有权结构验证
- FATCA 控制人验证
- KYC 核实流程
- 受益所有权要求的合规检查

**文档验证：**

- 文档要求取决于受益所有人的个人数据：
  - IDENTIFICATION_CERTIFICATE（成人必需）
  - BIRTH_CERTIFICATE（18 岁以下未成年人必需）
  - PROOF_OF_RESIDENCE（非德国主要地址必需 - 当主要地址国家不是 DE 时）
  - TIN_NA_CONFIRMATION（如果 NoTinConfirmation 为 true 则必需）
- 必需合作伙伴文档的签名必须存在
- 地址的白名单居住地验证

## 文档管理

有关文档管理的全面信息，包括文档 endpoint、文档类型、上传流程、验证方法和实体特定要求，请参阅[文档管理](/documentation/entity_role_management_after_refactor/document_management)。

## Onboarding 场景和序列图

### 自然人客户 Onboarding 序列

自然人 onboarding 流程可能遇到几种不同的场景：

- **需要人工审核：** 如果通过 `POST /entities/natural-persons` 提供的数据需要人工审核，自然人状态设置为 REVIEW，合作伙伴收到通知。
- **自然人核实失败：** 如果通过 `POST /entities/natural-persons` 提供的数据被认为无效，自然人状态设置为 REJECTED，合作伙伴收到通知。
- **客户核实失败：** 如果客户角色创建期间提供的数据无效，客户状态设置为 REJECTED，合作伙伴收到通知。
- **Onboarding 验证失败：** 如果 `POST /roles/onboardings` 期间数据验证失败，所有相关角色和实体的状态从 PENDING 变更为 REJECTED，合作伙伴收到通知。
- **KYC 核实失败：** 如果任何实体或角色的 KYC 核实失败，启动人工核实流程并设置 REVIEW 状态。审核流程等待管理员操作，管理员可以接受或拒绝实体或角色。

### 法人实体客户 Onboarding 序列

对于法人实体客户，onboarding 流程将：

- 核实并激活客户角色
- 核实并激活基础法人实体
- 核实并激活与法人实体关联的所有受益所有人
- 核实并激活与客户关联的所有 proxy 角色（例如签署人）
- 核实并激活与 proxy 角色关联的所有自然人
- 核实并批准所有必需文档

法人实体 onboarding 流程可能遇到几种不同的场景：

- **需要人工审核：** 如果通过 `POST /entities/legal-entities` 提供的数据需要人工审核，法人实体状态设置为 REVIEW，合作伙伴收到通知。在这种情况下，合作伙伴必须等待管理员审核并批准数据。管理员批准后，onboarding 流程将自动继续。如果管理员拒绝数据，不仅法人实体状态将设置为 REJECTED，onboarding 和所有相关实体（客户角色、proxy、受益所有人等）的状态也将变更为 REJECTED，有效地终止整个 onboarding 流程。

- **Onboarding 验证失败：** `POST /roles/onboardings` 期间验证失败时可能出现两种不同场景：
  - a) 可修复的验证问题：如果验证失败与可修复的问题相关（如缺少文档或 proxy），仅 onboarding 状态设置为 REJECTED，所有相关元素返回 CREATED 状态。合作伙伴收到特定验证错误通知，必须在发起新 onboarding 请求之前进行必要的更正（添加缺失的文档或 proxy）。
  - b) 关键验证问题：如果验证失败涉及无法更正的敏感数据，或出于合规原因实体不应在系统中 onboarding，onboarding 的所有元素将被拒绝：
    - Onboarding
    - 法人实体
    - 客户角色
    - 与法人实体相关的所有受益所有人
    - 与法人实体相关的所有 Proxy
    - 与 Proxy 相关的所有自然人

  合作伙伴在两种情况下都会收到验证结果通知。

- **KYC 核实失败：** 如果任何角色或实体（客户、proxy、受益所有人）的 KYC 核实失败，启动人工核实流程并设置 REVIEW 状态。审核流程等待管理员操作，管理员可以接受或拒绝角色或实体。
  - 如果管理员接受角色或实体，流程继续激活：
    - Onboarding
    - 法人实体
    - 客户角色
    - 法人实体文档
    - 与法人实体相关的所有受益所有人
    - 与法人实体相关的所有 Proxy
    - 与 Proxy 相关的所有自然人
  - 如果任何角色或实体被管理员拒绝，onboarding 流程停止，onboarding 状态变更为 REJECTED，以下将被全局拒绝：
    - 法人实体
    - 客户角色
    - 与法人实体相关的所有 Proxy
    - Proxy 客户（当 proxy 类型不是 General_Power_of_Attorney/Liquidator/Information_Proxy 时）
    - 与法人实体相关的所有受益所有人

  合作伙伴收到所有变更的通知。

- **资源验证失败：** 在准备过程中，任何正在创建的资源可能无法通过验证检查。包括自然人、法人实体、受益所有人、法定代表人、客户角色、proxy 角色或文档。在这种情况下，资源状态设置为 INVALID，合作伙伴收到包含特定验证错误的通知。合作伙伴必须更正数据并重试创建步骤，然后才能继续 onboarding 流程。此类验证失败的示例包括：
  - 缺少必填字段
  - 无效的数据格式
  - 业务规则违规
  - 相关资源间的数据不一致

### 联名人客户 Onboarding 序列

联名人 onboarding 流程可能遇到几种不同的场景：

- **需要人工审核：** 如果通过 `POST /entities/natural-persons` 为任一个人提供的数据需要人工审核，自然人状态设置为 REVIEW，合作伙伴收到通知。
- **自然人核实失败：** 如果通过 `POST /entities/natural-persons` 为任一个人提供的数据被认为无效，自然人状态设置为 REJECTED，合作伙伴收到通知。
- **客户核实失败：** 如果客户角色创建期间提供的数据无效，客户状态设置为 REJECTED，合作伙伴收到通知。
- **Onboarding 验证失败：** 如果 `POST /roles/onboardings` 期间数据验证失败，所有相关角色和实体的状态从 PENDING 变更为 REJECTED，合作伙伴收到通知：
  - Onboarding
  - 联名人
  - 客户角色
  - 所有联名人自然人文档
- **KYC 核实失败：** 如果任何角色或实体的 KYC 核实失败，启动人工核实流程并设置 REVIEW 状态。审核流程等待管理员操作，管理员可以接受或拒绝角色或实体。
  - 如果管理员接受角色或实体，流程继续激活：
    - Onboarding
    - 客户
    - 第一个自然人
    - 第二个自然人
    - 自然人文档
    - 所有客户 Proxy 角色
    - 所有客户 Proxy 文档
  - 如果任何角色或实体被管理员拒绝，onboarding 流程停止，onboarding 状态变更为 REJECTED，以下将被全局拒绝：
    - 第一个自然人
    - 第二个自然人
    - 联名人
    - 客户角色
    - 与联名人相关的 Proxy
    - Proxy 客户（当 proxy 类型不是 General_Power_of_Attorney/Liquidator/Information_Proxy 时）

  合作伙伴收到所有变更的通知。

### Proxy Onboarding 序列

Proxy onboarding 流程可能遇到几种不同的场景：

- **自然人核实失败：** 如果通过 `POST /entities/natural-persons` 提供的数据被认为无效，自然人状态设置为 REJECTED，合作伙伴收到通知。
- **Proxy 创建失败：** 如果通过 `POST /roles/proxies` 提供的数据被认为无效，Proxy 状态设置为 REJECTED，合作伙伴收到通知。
- **Onboarding 验证失败：** 如果 `POST /roles/onboardings` 期间数据验证失败，onboarding 流程停止，以下的状态从 PENDING 变更为 REJECTED：
  - Onboarding
  - Proxy 角色
  - 所有自然人和 Proxy 文档

  合作伙伴收到这些变更的通知。

- **KYC 核实失败：** 如果 KYC 核实失败，启动人工核实流程并设置 REVIEW 状态。审核流程等待管理员操作，管理员可以接受或拒绝角色或实体。

### 受益所有人 Onboarding 序列

受益所有人 onboarding 流程可能遇到几种不同的场景：

- **受益所有人创建失败：** 如果通过 `POST /entities/{legalEntityId}/beneficial-owners` 提供的数据被认为无效，受益所有人状态设置为 REJECTED，合作伙伴收到通知。
- **Onboarding 验证失败：** 如果 `POST /entities/onboardings` 期间数据验证失败或 KYC 核实失败，onboarding 流程停止，以下的状态从 PENDING 变更为 REJECTED：
  - Onboarding
  - 受益所有人

  合作伙伴收到这些变更的通知。

- **KYC 核实失败：** 如果 KYC 核实失败，启动人工核实流程并设置 REVIEW 状态。审核流程等待管理员操作，管理员可以接受或拒绝实体。
