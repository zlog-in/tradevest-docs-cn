> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor)

# 实体与角色管理

## 概述

平台使用了一个复杂的实体管理系统，遵循实体-角色关注点分离架构。本文档概述了系统中不同的实体类型、关系和可用操作。

## 实体类型概述

平台支持以下主要实体类型：

### 自然人（Natural Persons）

自然人代表系统中的个人。他们可以：

- 直接成为客户
- 成为联名人的一部分
- 成为法人实体的受益所有人
- 作为其他实体的代理人
- 充当法人实体的法定代表人

有关自然人管理和准备的详细信息，请参阅[自然人管理](/documentation/entity_role_management_after_refactor/natural_person_management)。有关自然人可以拥有的角色的详细信息，请参阅[角色管理](/documentation/entity_role_management_after_refactor/roles_management)。

### 法人实体（Legal Entities）

法人实体代表公司、组织或其他非自然人实体。他们可以：

- 成为客户
- 拥有受益所有人
- 拥有法定代表人

有关法人实体管理和准备的详细信息，请参阅[法人实体管理](/documentation/entity_role_management_after_refactor/legal_entity_management)。

### 联名人（Joint Persons）

联名人代表作为单一实体行事的一对自然人，通常用于联名账户或共同所有权。他们可以：

- 成为客户

有关联名人准备的详细信息，请参阅[自然人管理](/documentation/entity_role_management_after_refactor/natural_person_management)。

### 受益所有人（Beneficial Owners）

受益所有人代表最终拥有或控制法人实体的实体。他们：

- 始终与法人实体关联
- 可以是不同类型（`REAL_UBO_25`、`FICTIVE_UBO`）
- 可以是自然人

有关受益所有人管理的详细信息，请参阅[法人实体管理](/documentation/entity_role_management_after_refactor/legal_entity_management)。有关作为受益所有人的自然人的信息，请参阅[自然人管理](/documentation/entity_role_management_after_refactor/natural_person_management)。

### 法定代表人（Legal Representatives）

法定代表人是被授权代表法人实体行事的实体。他们：

- 始终与法人实体关联
- 可以是自然人

有关法定代表人管理的详细信息，请参阅[法人实体管理](/documentation/entity_role_management_after_refactor/legal_entity_management)。有关作为法定代表人的自然人的信息，请参阅[自然人管理](/documentation/entity_role_management_after_refactor/natural_person_management)。

## 实体关系和引用

系统在不同实体之间建立了清晰的关系：

### 主要实体关系

- **自然人 → 联名人**：两个自然人可以组成一个联名人
- **自然人 → 代理人 → 客户**：自然人可以作为客户（自然人、联名人或法人实体）的代理人
- **法定代表人 → 法人实体**：法定代表人与法人实体相关联
- **受益所有人 → 法人实体**：受益所有人与法人实体相关联

### 实体-角色关系

实体和角色在系统架构中是分离的：

- 实体（自然人、法人实体、联名人、受益所有人）代表核心身份
- 角色（客户、代理人）代表实体执行的功能

这种分离允许：

- 单个实体拥有多个角色
- 对实体和角色进行清晰的状态管理
- 独立的入驻和退出流程

有关角色管理和分配的完整信息，请参阅[角色管理](/documentation/entity_role_management_after_refactor/roles_management)。

## 统一实体视图和搜索功能

平台为所有实体类型提供了统一视图和搜索功能：

### 统一实体接口

`/entities` endpoint 提供了一个一致的接口，用于搜索和检索所有类型的实体，包含：

- 通用字段如 `globalId`、`entityId`、`entityName`、`entityType`、`entityStatus`
- 附加到每个实体的角色信息

### 搜索功能

实体搜索支持：

- 跨实体名称、`entityId` 和 `globalId` 的全文搜索
- 按实体类型过滤
- 按实体状态过滤
- 按角色过滤
- 按 Global ID（12 位字符标识符）过滤
- 按 Entity ID（UUID 格式）过滤
- 分页支持（基于游标的可配置限制）

搜索查询示例：

```
GET /entities?searchText=Smith&entityType=NATURAL_PERSON&entityStatus=ACTIVE
GET /entities?globalId=ABC123DEF456
GET /entities?entityId=550e8400-e29b-41d4-a716-446655440000&role=CUSTOMER
GET /entities?limit=50&cursor=next_page_token
```

## 总结

平台的实体管理系统为处理各种实体类型及其关系提供了全面灵活的框架。实体-角色分离确保了清晰的架构，同时支持复杂的业务流程，如入驻和退出。

统一实体视图简化了集成并提供了对实体数据的一致访问，而特定类型的操作则为每种实体类型的独特需求提供了专门的功能。

有关角色管理和分配的详细信息，请参阅[角色管理](/documentation/entity_role_management_after_refactor/roles_management)。有关入驻流程的详细信息，请参阅[入驻](/documentation/entity_role_management_after_refactor/onboarding)。有关文档管理的完整信息，请参阅[文档管理](/documentation/entity_role_management_after_refactor/document_management)。
