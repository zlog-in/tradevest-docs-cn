> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/proxy_create_process)

# Proxy 创建流程

本文档描述了在平台上创建新 proxy 的完整流程，从初始数据提交、验证和审核阶段，到最终创建 proxy 记录或处理异常情况。

## 概述

Proxy 创建流程通过执行全面的验证和审核程序来确保 proxy 数据的完整性和合规性。该流程防止不当的 proxy 分配，维护数据质量标准，并确保所有平台操作的监管合规。Proxy 是被授予特定权利代表客户（自然人、法人实体或联名人）行事的个人。注意：AML/KYC 合规验证在 proxy onboarding 流程中单独进行，不在创建流程中执行。

## 前提条件

合作伙伴需要：

- 有一个将作为 proxy 的现有自然人
- 有一个 proxy 将代表的现有实体（自然人、法人实体或联名人）
- 收集所有必需的 proxy 信息，包括 proxy 类型、scope type（针对签署人）、custody type（针对监护人）和 validity type
- 确保拥有创建 proxy 的适当授权

## 验证类型

Proxy 创建流程包括两种类型的验证：

### 1. 即时静态验证（同步）

这些验证在调用 endpoint 时立即执行，并直接向用户返回错误，无延迟。它们验证数据格式、结构和基本业务规则，以确保数据质量和完整性。

静态验证包括：

#### OpenAPI Schema 验证

所有在 OpenAPI schema 中定义的字段级验证均自动执行，包括：

- 必填字段验证 - 确保提供所有必填字段（例如 naturalPersonId、entityId、proxyType、validityType）
- 字段长度验证 - 验证相关字段的最小和最大字符限制
- 格式验证 - 使用正则表达式模式验证字段格式
- 数据类型验证 - 确保所有字段的数据类型正确
- 枚举验证 - 验证枚举字段仅包含允许的值

有关详细的字段规范、长度限制和正则表达式模式，请参阅 reference/roles.yaml 中的 OpenAPI schema 定义。

#### 业务规则验证

- Proxy 类型验证 - 确保 proxy 类型有效且与实体类型兼容
- 实体类型兼容性 - 验证：
  - SIGNATORY proxy 只能为 LEGAL_ENTITY 类型创建
  - GUARDIAN proxy 只能为 NATURAL_PERSON 类型创建

- Scope Type 验证 - 对于 SIGNATORY proxy：
  - 字段必须提供（不能为空）
  - 必须是以下两个值之一：INDIVIDUAL 或 JOINT
  - 不能为非 SIGNATORY proxy 类型提供

- Custody Type 验证 - 对于 GUARDIAN proxy：
  - 字段必须提供（不能为空）
  - 必须是以下两个值之一：SINGLE_CUSTODY 或 JOINT_CUSTODY
  - 不能为非 GUARDIAN proxy 类型提供

- Validity Type 验证 - 验证 validityType 与 proxy 类型兼容：
  - GUARDIAN：仅限 UNTIL_LEGAL_AGE
  - SIGNATORY：仅限 UNLIMITED
  - GENERAL_POWER_OF_ATTORNEY：UNLIMITED、IN_CASE_OF_DEATH、UNTIL_CASE_OF_DEATH
  - INFORMATION_PROXY：UNLIMITED、UNTIL_CASE_OF_DEATH
  - LIQUIDATOR：仅限 UNLIMITED
  - JOINT_ACCOUNT_HOLDER：仅限 UNLIMITED

- 实体关系验证 - 确保 naturalPersonId 和 entityId 不同（proxy 不能作为自身的 proxy）

### 2. 异步业务验证

这些验证在 endpoint 返回成功响应后异步执行。结果通过 webhook 或通知系统传递。包括复杂的业务逻辑、状态检查和特定于 proxy 创建的关系验证。

异步验证包括：

- 自然人状态验证（proxy 自然人必须为 ACTIVE 或 CREATED）
- 关联实体状态验证（必须为 ACTIVE 或 CREATED）
- Proxy 类型特定业务逻辑验证
- 监护人特定验证（custody type、成年状态、监护人数量限制）
- 签署人特定验证（scope type 与法定代表人的匹配）
- 客户产品存在性验证

## 业务流程

创建流程遵循结构化的工作流：

1. 即时静态验证 - 格式和结构验证（同步）
2. Command Event 发布 - 发布 proxy 创建 command event
3. 数据存储 - 以 RECEIVED 状态存储 proxy 数据
4. 异步业务验证与审核 - 综合验证和路由决策
5. Proxy 创建 - 在系统中正式创建
6. 异常处理 - 管理被拒绝或有问题的情况

## 如何调用创建 Endpoint

创建请求通过调用以下 endpoint 执行：

`POST /roles/proxies`

## 验证框架

### 数据质量保证

验证流程执行全面检查以确保数据准确性和完整性：

#### 初始验证

- 确保提供所有必需的 proxy 信息
- 使用静态验证（即时）验证数据格式和完整性
- 确认合作伙伴授权
- 验证自然人和关联实体存在且可访问

#### 业务验证

- 自然人状态验证
  - 检索 proxy 自然人
  - 验证自然人状态为 ACTIVE 或 CREATED
  - 如果自然人状态不当，返回验证错误

- 关联实体状态验证
  - 检索关联实体（自然人、法人实体或联名人）
  - 验证实体状态为 ACTIVE 或 CREATED
  - 如果实体状态不当，返回验证错误

- Proxy 类型特定验证
  - 对于 GUARDIAN proxy：
    - 验证关联实体为自然人
    - 检查 proxy 自然人是否为成年人（监护人必须是成年人）
    - 验证 custody type 与现有监护人的一致性：
      - 如果已存在 SINGLE_CUSTODY 监护人，不允许添加额外监护人
      - 如果已存在 JOINT_CUSTODY 监护人，不能添加 SINGLE_CUSTODY 监护人
    - 确保不超过监护人数量限制（每个自然人最多 2 个监护人）
    - 验证 custody type 业务规则：
      - SINGLE_CUSTODY：每个自然人只允许一个监护人
      - JOINT_CUSTODY：每个自然人需要恰好 2 个监护人

  - 对于 SIGNATORY proxy：
    - 验证关联实体为法人实体
    - 验证已指定并提供 scope type
    - 检索法人实体的法定代表人并验证签署人自然人有可用的法定代表人
    - 验证 scope type 与法定代表人的签名授权匹配：
      - INDIVIDUAL scope：需要拥有独立签名授权的法定代表人（SoleSignatureAuthorized = true）
      - JOINT scope：需要没有独立签名授权的法定代表人（SoleSignatureAuthorized = false）
    - 确保签署人自然人是实体的活跃法定代表人

  - 对于其他 proxy 类型（GENERAL_POWER_OF_ATTORNEY、INFORMATION_PROXY、LIQUIDATOR、JOINT_ACCOUNT_HOLDER）：
    - 验证关联实体存在且状态适当
    - 验证 validity type 兼容性
    - 无额外类型特定业务逻辑验证

- 客户产品验证
  - 验证所有提供的客户产品 ID 在系统中存在
  - 如果任何客户产品未找到，返回验证错误

## 业务结果

### 1. 数据验证失败（即时拒绝）

发生条件：

- 不完整或格式不正确的 proxy 数据。包括以下检查：
  - 缺少必填字段（naturalPersonId、entityId、proxyType、validityType）
  - 无效的 proxy 类型和实体类型组合（例如 NATURAL_PERSON 的 SIGNATORY）
  - SIGNATORY proxy 缺少 scope type
  - GUARDIAN proxy 缺少 custody type
  - 给定 proxy 类型的无效 validity type
  - naturalPersonId 和 entityId 相同（proxy 不能作为自身的 proxy）

业务影响：

- Proxy 创建立即被拒绝
- 合作伙伴收到验证错误通知
- 合作伙伴必须更正提交的数据并重新提交

后续步骤：

- 审查并更正提交的数据
- 确保所有必填字段完整且格式正确
- 验证 proxy 类型与实体类型兼容
- 确保为 SIGNATORY proxy 提供 scope type
- 确保为 GUARDIAN proxy 提供 custody type
- 重新提交更正后的 proxy 数据

### 2. 异步验证失败

发生条件：

- 自然人状态不当（非 ACTIVE 或 CREATED）
- 关联实体状态不当（非 ACTIVE 或 CREATED）
- 监护人特定验证失败：
  - 监护人非成年人（监护人必须年满 18 岁）
  - 超过监护人数量限制（每个自然人最多 2 个监护人）
  - Custody type 与现有监护人冲突：
    - 在已有 JOINT_CUSTODY 监护人时尝试添加 SINGLE_CUSTODY
    - 在已有 SINGLE_CUSTODY 监护人时尝试添加第二个监护人
    - 在已有 SINGLE_CUSTODY 时尝试添加 JOINT_CUSTODY
- 签署人特定验证失败：
  - Scope type 与法定代表人的签名授权不匹配：
    - 提供了 INDIVIDUAL scope 但法定代表人 SoleSignatureAuthorized = false
    - 提供了 JOINT scope 但法定代表人 SoleSignatureAuthorized = true
  - 自然人不是法人实体的活跃法定代表人
- 客户产品验证失败：
  - 一个或多个提供的客户产品 ID 在系统中不存在

业务影响：

- Proxy 创建被拒绝
- 合作伙伴通过 webhook/通知收到详细的验证错误通知
- 系统中不会创建 proxy 记录

后续步骤：

- 根据 webhook 中收到的错误详情解决特定验证失败
- 确保自然人和关联实体具有适当的状态
- 对于监护人 proxy：验证监护人为成年人且 custody type 适当
- 对于签署人 proxy：确保自然人是具有匹配签名授权的法定代表人
- 验证所有客户产品 ID 有效
- 解决验证问题后重新提交 proxy 创建请求

### 3. 成功创建

发生条件：

- 所有验证通过（即时和异步）
- 自然人和关联实体具有适当的状态
- Proxy 类型特定验证通过
- 客户产品有效（如果提供）

业务影响：

- Proxy 在系统中成功创建
- Proxy 状态设置为 CREATED
- 合作伙伴通过 webhook/通知收到成功通知

## 业务规则

### 实体要求

- Proxy 将自然人与实体（自然人、法人实体或联名人）关联
- 自然人（proxy）必须具有 ACTIVE 或 CREATED 状态
- 关联实体必须具有 ACTIVE 或 CREATED 状态
- 自然人和关联实体必须不同

### Proxy 类型规则

#### GUARDIAN（监护人）

- 实体兼容性：只能为 NATURAL_PERSON 实体创建
- Custody type：必需 - SINGLE_CUSTODY 或 JOINT_CUSTODY
- 监护人要求：监护人必须是成年人
- 监护人限制：每个自然人最多 2 个监护人
- Custody 规则：
  - 如果已存在 SINGLE_CUSTODY 监护人，不允许添加额外监护人
  - 如果已存在 JOINT_CUSTODY 监护人，不能添加 SINGLE_CUSTODY 监护人
  - JOINT_CUSTODY 需要恰好 2 个监护人
- Validity type：必须为 UNTIL_LEGAL_AGE
- 客户产品：可以分配客户产品

#### SIGNATORY（签署人）

- 实体兼容性：只能为 LEGAL_ENTITY 实体创建
- Scope type：必需 - INDIVIDUAL 或 JOINT
- 法定代表人匹配：自然人必须是法人实体的活跃法定代表人
- Scope type 规则：
  - INDIVIDUAL scope：法定代表人可以单独签署（SoleSignatureAuthorized = true）
  - JOINT scope：法定代表人需要联合签名（SoleSignatureAuthorized = false）
- Validity type：必须为 UNLIMITED
- 客户产品：可以分配客户产品

#### GENERAL_POWER_OF_ATTORNEY（一般授权委托书）

- Validity type：UNLIMITED、IN_CASE_OF_DEATH、UNTIL_CASE_OF_DEATH
- 客户产品：可以分配客户产品

#### INFORMATION_PROXY（信息代理）

- Validity type：UNLIMITED、UNTIL_CASE_OF_DEATH
- 客户产品：可以分配客户产品

#### LIQUIDATOR（清算人）

- Validity type：必须为 UNLIMITED
- 客户产品：可以分配客户产品

#### JOINT_ACCOUNT_HOLDER（联名账户持有人）

- Validity type：必须为 UNLIMITED
- 客户产品：可以分配客户产品

### 客户产品规则

- 客户产品 ID 必须引用系统中现有的客户产品
- 在创建时可以为任何 proxy 类型分配客户产品

### 状态规则

- 新 proxy 初始以 RECEIVED 状态创建
- 成功验证后，状态变更为 CREATED
