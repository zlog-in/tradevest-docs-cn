> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/proxy_update_process)

# Proxy 更新流程

本文档描述了在平台上更新现有 proxy 的完整流程，从初始数据提交、验证阶段，到最终更新 proxy 记录或处理异常情况。

## 概述

Proxy 更新流程通过执行全面的验证程序来确保 proxy 数据修改的完整性和合规性。该流程维护数据质量标准，确保监管合规，并在所有平台操作中高效处理 proxy 关系更新。注意：AML/KYC 合规验证在 proxy onboarding 流程中单独进行，不在更新流程中执行。

## 前提条件

合作伙伴需要：

- 有一个状态适当的现有 proxy 可供更新（CREATED 或 ACTIVE）
- 收集所有必需的更新信息
- 确保拥有更新 proxy 数据的适当授权
- 为某些类型的更新提供必需的文档（scope type、custody type 变更）

## 验证类型

Proxy 更新流程包括两种类型的验证：

### 1. 即时静态验证（同步）

这些验证在调用 endpoint 时立即执行，并直接向用户返回错误，无延迟。它们验证数据格式、结构和基本业务规则，以确保数据质量和完整性。

静态验证包括：

#### OpenAPI Schema 验证

所有在 OpenAPI schema 中为 ProxyUpdate 定义的字段级验证均自动执行，包括：

- 字段长度验证 - 验证更新字段的最小和最大字符限制
- 格式验证 - 使用正则表达式模式验证更新字段的格式
- 数据类型验证 - 确保所有更新字段的数据类型正确
- 枚举验证 - 验证枚举字段仅包含允许的值

有关详细的字段规范、长度限制和正则表达式模式，请参阅 reference/roles.yaml 中的 OpenAPI schema 定义。

#### 业务规则验证

- Proxy 类型更新验证 - 更新 proxy 类型时验证与实体类型的兼容性：
  - SIGNATORY 只能为 LEGAL_ENTITY 类型更新
  - GUARDIAN 只能为 NATURAL_PERSON 类型更新
  - Proxy 类型仅在 proxy 状态为 CREATED 时才能更新

- Scope Type 更新验证 - scopeType 只能为 SIGNATORY proxy 更新：
  - 必须是以下两个值之一：INDIVIDUAL 或 JOINT
  - 需要 documentId 指向 LEGAL_ENTITY 的 CURRENT_REGISTRY_EXTRACT 文档
  - 不能为非 SIGNATORY proxy 类型更新

- Custody Type 更新验证 - custodyType 只能为 GUARDIAN proxy 更新：
  - 必须是以下两个值之一：SINGLE_CUSTODY 或 JOINT_CUSTODY
  - 需要 documentId 指向 PROXY 的 PROOF_OF_SINGLE_CUSTODY 文档
  - 不能为非 GUARDIAN proxy 类型更新
  - 每个自然人同一时间只能有一个监护人持有 SINGLE_CUSTODY

- Validity Type 更新验证 - 验证更新后的 validity type 与 proxy 类型兼容：
  - 只能为 GENERAL_POWER_OF_ATTORNEY 和 INFORMATION_PROXY 类型更新
  - 必须匹配该 proxy 类型允许的 validity type

- 客户产品更新验证 - 验证客户产品只能为 GENERAL_POWER_OF_ATTORNEY 和 INFORMATION_PROXY proxy 类型更新（其他类型不能更新客户产品）

- Document ID 验证 - 确保在更新 scopeType 或 custodyType 时提供 documentId

### 2. 异步业务验证

这些验证在 endpoint 返回成功响应后异步执行。结果通过 webhook 或通知系统传递。包括复杂的业务逻辑和特定于 proxy 更新的合规检查。

异步验证包括：

- 现有 proxy 检索和状态验证
- Proxy 类型特定更新验证
- 必需文档的文档类型和资源类型验证
- Scope type 与法定代表人的匹配（用于签署人更新）
- Custody type 与现有监护人的一致性（用于监护人更新）
- 客户产品存在性验证

## 业务流程

更新流程遵循结构化的工作流：

1. Proxy 检索 - 获取并验证现有 proxy
2. 即时静态验证 - 格式和结构验证（同步）
3. Command Event 发布 - 发布 proxy 更新 command event
4. 异步业务验证 - 综合验证和路由决策
5. Proxy 更新 - 在系统中正式更新
6. 异常处理 - 管理被拒绝或有问题的情况

## 如何调用更新 Endpoint

更新请求通过调用以下 endpoint 执行：

`PUT /roles/proxies/{proxyId}`

## 验证框架

### 数据质量保证

验证流程执行全面检查以确保数据准确性和完整性：

#### 初始验证

- 验证 proxy 存在且可访问
- 使用静态验证（即时）验证更新数据格式和完整性
- 确认合作伙伴授权
- 验证 proxy 状态允许更新

#### 业务验证

- Proxy 存在性和状态验证
  - 通过 UUID 检索现有 proxy
  - 验证 proxy 存在且属于正确的合作伙伴
  - 验证 proxy 状态允许更新（CREATED 或 ACTIVE）
  - 如果 proxy 未找到、不可访问或状态不当，返回验证错误

- Proxy 类型更新验证（提供 proxyType 时）
  - 验证 proxy 只能在状态为 CREATED 时更改类型
  - 验证新 proxy 类型与实体类型的兼容性
  - 使用更新后的值执行 proxy 类型特定验证：
    - 更改为 GUARDIAN 时：需要 custodyType 并验证监护人业务规则
    - 更改为 SIGNATORY 时：需要 scopeType 并验证法定代表人规则

- 文档验证（提供 documentId 时）
  - 用于 Scope Type 更新：
    - 验证文档为 LEGAL_ENTITY 的 CURRENT_REGISTRY_EXTRACT
    - 确保文档与正确的法人实体关联
  - 用于 Custody Type 更新：
    - 验证文档为 PROXY 的 PROOF_OF_SINGLE_CUSTODY
    - 确保文档与正确的 proxy 关联

- Scope Type 更新验证（用于 SIGNATORY proxy）
  - 验证 scopeType 只能为 SIGNATORY proxy 类型更新
  - 使用 proxy 自然人的 global ID 检索法人实体的法定代表人，并验证有可用的法定代表人进行 scope type 更新
  - 验证 scope type 与法定代表人的签名授权匹配：
    - INDIVIDUAL scope：需要拥有独立签名授权的法定代表人（SoleSignatureAuthorized = true）
    - JOINT scope：需要没有独立签名授权的法定代表人（SoleSignatureAuthorized = false）
  - 确保法定代表人处于活跃状态

- Custody Type 更新验证（用于 GUARDIAN proxy）
  - 验证 custodyType 只能为 GUARDIAN proxy 类型更新
  - 确保每个自然人同一时间只能有一个监护人持有 SINGLE_CUSTODY
  - 验证 custody type 与业务规则的一致性：
    - 如果另一个监护人已持有 SINGLE_CUSTODY，不能变更为 SINGLE_CUSTODY
    - Offboarding 场景：当准备移除另一个监护人时，允许从 JOINT_CUSTODY 变更为 SINGLE_CUSTODY
    - 每个自然人最多允许 2 个监护人

- 客户产品验证
  - 验证所有提供的客户产品 ID 在系统中存在
  - 确保客户产品只能为允许的 proxy 类型更新

## 业务结果

### 1. 数据验证失败（即时拒绝）

发生条件：

- 不完整或格式不正确的 proxy 更新数据。包括以下检查：
  - 更新 proxy 类型时实体类型无效
  - scope type 或 custody type 更新缺少 documentId
  - proxy 类型的 validity type 无效
  - proxy 类型的客户产品无效
  - 状态非 CREATED 时尝试更新 proxy 类型

业务影响：

- Proxy 更新立即被拒绝
- 合作伙伴收到验证错误通知
- 合作伙伴必须更正提交的数据并重新提交

后续步骤：

- 审查并更正提交的更新数据
- 验证 proxy 类型与实体类型兼容
- 确保为 scope type 和 custody type 更新提供 documentId
- 验证 validity type 与 proxy 类型兼容
- 重新提交更正后的 proxy 更新数据

### 2. 异步验证失败

发生条件：

- Proxy 未找到或合作伙伴无法访问
- Proxy 状态不适合更新（非 CREATED 或 ACTIVE）
- 文档验证失败：
  - 文档类型不符合要求（scope 更新需要 CURRENT_REGISTRY_EXTRACT，custody 更新需要 PROOF_OF_SINGLE_CUSTODY）
  - 文档的资源类型不正确（scope 更新需要 LEGAL_ENTITY，custody 更新需要 PROXY）
- Scope type 验证失败：
  - 自然人不是法人实体的活跃法定代表人
  - Scope type 与法定代表人的签名授权不匹配：
    - 提供了 INDIVIDUAL scope 但法定代表人 SoleSignatureAuthorized = false
    - 提供了 JOINT scope 但法定代表人 SoleSignatureAuthorized = true
- Custody type 验证失败：
  - 尝试为非 GUARDIAN proxy 类型更新 custodyType
  - Custody type 与现有监护人冲突：
    - 在另一个监护人已持有 SINGLE_CUSTODY 时尝试变更为 SINGLE_CUSTODY
  - Custody type 业务规则违规（每个自然人最多 2 个监护人）
- 客户产品验证失败：
  - 一个或多个提供的客户产品 ID 在系统中不存在
  - 为不支持更新的 proxy 类型提供了客户产品（只有 GENERAL_POWER_OF_ATTORNEY 和 INFORMATION_PROXY 可以更新客户产品）

业务影响：

- Proxy 更新被拒绝
- 合作伙伴通过 webhook/通知收到详细的验证错误通知
- Proxy 保持其原始状态

后续步骤：

- 根据 webhook 中收到的错误详情解决特定验证失败
- 确保 proxy 具有适当的更新状态（CREATED 或 ACTIVE）
- 对于 scope type 更新：确保自然人是具有匹配签名授权的法定代表人并提供正确的文档
- 对于 custody type 更新：确保 custody type 与现有监护人兼容并提供正确的文档
- 验证所有客户产品 ID 有效
- 解决验证问题后重新提交 proxy 更新请求

### 3. 成功更新

发生条件：

- 所有验证通过（即时和异步）
- 文档有效（如果提供）
- Scope type 和 custody type 验证通过（如适用）
- 客户产品有效（如果提供）

业务影响：

- Proxy 在系统中成功更新
- 合作伙伴通过 webhook/通知收到成功通知

## 业务规则

### 更新资格

- Proxy 只有在状态为 CREATED 或 ACTIVE 时才能更新
- Proxy 类型只有在状态为 CREATED 时才能更新
- 合作伙伴必须拥有更新 proxy 的适当授权

### 文档要求

- Scope Type 更新：需要 documentId 指向 LEGAL_ENTITY 的 CURRENT_REGISTRY_EXTRACT 文档
- Custody Type 更新：需要 documentId 指向 PROXY 的 PROOF_OF_SINGLE_CUSTODY 文档

### Proxy 类型更新规则

- 类型变更仅限 CREATED 状态：Proxy 类型只能在 proxy 状态为 CREATED 时更新
- 实体兼容性：更新后的 proxy 类型必须与实体类型兼容
- 特定验证：更新后的 proxy 类型适用类型特定验证

### Scope Type 更新规则（SIGNATORY proxy）

- Proxy 类型限制：scopeType 只能为 proxy 类型 SIGNATORY 更新
- 法定代表人验证：自然人必须是法人实体的活跃法定代表人
- 签名授权匹配：
  - INDIVIDUAL scope：法定代表人可以单独签署（SoleSignatureAuthorized = true）
  - JOINT scope：法定代表人需要联合签名（SoleSignatureAuthorized = false）
- 文档要求：必须通过 documentId 提供 LEGAL_ENTITY 的 CURRENT_REGISTRY_EXTRACT 文档

### Custody Type 更新规则（GUARDIAN proxy）

- 监护人类型限制：custodyType 只能为 proxy 类型 GUARDIAN 更新
- 单一监护限制：每个自然人同一时间只能有一个监护人持有 SINGLE_CUSTODY
- 业务规则执行：
  - 如果另一个监护人已持有 SINGLE_CUSTODY，不能变更为 SINGLE_CUSTODY
  - Offboarding 场景：当两个监护人均持有 JOINT_CUSTODY 时，可以将其中一个变更为 SINGLE_CUSTODY 以准备 offboard 另一个
  - Onboarding 场景：添加第二个监护人时，现有的 SINGLE_CUSTODY 监护人必须先变更为 JOINT_CUSTODY
- 文档要求：必须通过 documentId 提供 PROXY 的 PROOF_OF_SINGLE_CUSTODY 文档

### Validity Type 更新规则

- 允许的 proxy 类型：Validity type 只能为 GENERAL_POWER_OF_ATTORNEY 和 INFORMATION_PROXY 更新
- 类型兼容性：更新后的 validity type 必须与 proxy 类型兼容

### 客户产品更新规则

- 更新限制：客户产品只能为 GENERAL_POWER_OF_ATTORNEY 和 INFORMATION_PROXY proxy 类型更新
- 其他 proxy 类型：GUARDIAN、SIGNATORY、LIQUIDATOR 和 JOINT_ACCOUNT_HOLDER 不能更新客户产品
- 存在性验证：所有客户产品 ID 必须引用现有的客户产品

### 字段更新限制

- naturalPersonId：不可更新
- entityId：不可更新
- entityType：不可更新
- status：不可通过更新 endpoint 直接更新
