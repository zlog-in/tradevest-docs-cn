> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/roles_management)

# 角色管理

## 概述

平台实施了一套复杂的角色管理系统，遵循实体-角色关注点分离架构。本文档涵盖客户和 proxy 角色的角色分配和管理。

有关实体类型及其关系的详细信息，请参阅[实体和角色管理](/documentation/entity_role_management_after_refactor)。

## 角色类型

#### 客户角色

- 可以分配给自然人、法人实体或联名人
- 代表主要的银行业务关系
- 需要全面的 onboarding 和验证

有关实体准备信息，请参阅相关文档。

#### Proxy 角色

- 只能分配给自然人
- 代表代表其他实体行事的授权
- 支持多种 proxy 类型：
  - Guardian（监护人，用于未成年人）
  - Signatory（签署人，用于法人实体）
  - Joint Account Holder（联名账户持有人）
  - General Power of Attorney（一般授权委托书）
  - Liquidator（清算人）
  - Information Proxy（信息代理）

有关自然人准备信息，请参阅[自然人管理](/documentation/entity_role_management_after_refactor/natural_person_management)。

## 角色分配

准备好实体后，可以为其分配角色。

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

## 角色 Onboarding

平台支持客户和 proxy 角色的全面 onboarding 流程。有关 onboarding 流程、验证、KYC 集成和序列图的详细信息，请参阅 [Onboarding](/documentation/entity_role_management_after_refactor/onboarding)。

## 角色特定文档要求

有关角色特定文档要求的详细信息，包括客户角色文档、proxy 角色文档以及不同 proxy 类型的具体要求，请参阅[法人实体管理](/documentation/entity_role_management_after_refactor/legal_entity_management)。

## 总结

角色管理系统为平台内的客户和 proxy 角色处理提供了全面的框架。实体和角色的分离确保了清晰的架构，同时支持复杂的业务流程。

灵活的 proxy 系统支持不同业务需求所需的各种授权场景，而角色分配流程确保满足适当的文档和授权要求。

有关 onboarding 流程、验证和序列图的详细信息，请参阅 [Onboarding](/documentation/entity_role_management_after_refactor/onboarding)。
