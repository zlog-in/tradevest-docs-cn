> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/offboarding)

# Offboarding

## 流程概述

Offboarding 流程是异步的，涉及角色、角色关系和原因的验证。

流程成功完成后，通过 webhook 调用向合作伙伴发送通知。

Offboarding 流程支持以下类型：

- 角色：
  - 客户
  - Proxy
- 与角色相关的实体：
  - 受益所有人（与法人实体客户相关的实体）

无论类型如何，offboarding 的操作序列都是相似的。合作伙伴需要提供 offboarding 的原因，然后启动 offboarding 流程。

## Offboarding API

Offboarding API 遵循实体-角色关注点分离架构：

### 角色 Offboarding（roles.yaml）

- 角色 offboarding endpoint 定义在 roles.yaml 中
- 可在 `/roles/offboardings` 访问
- 用于 offboarding：
  - 客户，通过 `POST /roles/offboardings`，role type 为 CUSTOMER
  - Proxy，通过 `POST /roles/offboardings`，role type 为 PROXY

### 实体 Offboarding（entities.yaml）

- 受益所有人 offboarding endpoint 定义在 entities.yaml 中
- 可在 `/entities/offboardings` 访问
- 用于通过 `POST /entities/offboardings` offboarding 受益所有人，entity type 为 BENEFICIAL_OWNER
- 受益所有人必须与客户 offboarding 分开进行

## Offboarding 类型

### 客户 Offboarding

客户 offboarding 通过 roles API 处理：

- Endpoint：`POST /roles/offboardings`
- 请求体包括：
  - roleType: "CUSTOMER"
  - roleId: 客户的 UUID
  - reason: 客户类型的有效 offboarding 原因

当客户被 offboarding 时：

- 实体及其客户角色被 offboarding
- 其他实体角色被 offboarding
- 与客户关联的所有 proxy 和受益所有人自动被 offboarding（如果 proxy 或受益所有人的实体没有其他活跃角色，该实体也会被 offboarding）

### Proxy Offboarding

Proxy offboarding 通过 roles API 处理：

- Endpoint：`POST /roles/offboardings`
- 请求体包括：
  - roleType: "PROXY"
  - roleId: proxy 的 UUID
  - reason: proxy 的有效 offboarding 原因

此流程专门用于为活跃客户 offboarding 现有 proxy。

### 受益所有人 Offboarding

受益所有人 offboarding 通过 entities API 处理：

- Endpoint：`POST /entities/offboardings`
- 请求体包括：
  - entityType: "BENEFICIAL_OWNER"
  - entityId: 受益所有人的 UUID
  - reason: 受益所有人的有效 offboarding 原因

此流程专门用于为活跃法人实体客户 offboarding 受益所有人。

## 前提条件

- 合作伙伴负责在开始 offboarding 之前关闭所有客户产品。

## 状态

Offboarding 流程具有以下状态：

- **INVALID**：由于 offboarding 启动期间数据无效，流程未启动。
- **CREATED**：Offboarding 已创建但尚未开始。
- **PENDING**：流程已启动。对于即时类型，这意味着 offboarding 执行正在进行中。对于普通类型，流程等待调度程序在 offboarding 启动两个月后触发执行。
- **REJECTED**：流程启动后 offboarding 被拒绝。
- **CANCELED**：Offboarding 已取消；取消仅适用于普通类型的 offboarding。
- **APPROVED**：Offboarding 成功完成。

## 关闭类型

Offboarding 有两种关闭类型：普通和即时。关闭类型由 reason 字段决定：

- 普通：
  - CANCELLATION_BY_PARTNER_ORDINARY

- 即时：
  - CUSTOMER_REQUEST_IMMEDIATE
  - CANCELLATION_BY_PARTNER_IMMEDIATE
  - DEATH_IMMEDIATE
  - DISSOLUTION_IMMEDIATE
  - INSOLVENCY_IMMEDIATE
  - COMPANY_STRUCTURE_CHANGES_IMMEDIATE

## 流程中客户的变更

在 offboarding 过程中，客户经历以下变更：

- **临时状态：OFFBOARDING**
  - 在 offboarding 流程进行期间，客户被分配临时状态：OFFBOARDING。
  - 此状态防止在 offboarding 过程中向客户添加任何新产品。

- **取消日期**
  - 客户的取消日期按以下方式设置：
    - 对于即时 Offboarding：取消日期设置为 offboarding 流程开始的日期。
    - 对于普通 Offboarding：取消日期设置为 offboarding 启动日期两个月后，即流程计划执行的时间。

## 流程

- **即时：**
  - 所有验证立即执行，offboarding 立即执行。
  - 客户的取消日期设置为 offboarding 执行开始的日期。

- **普通：**
  - 执行初始数据正确性验证，不包括检查所有客户产品是否已关闭。
  - 客户的取消日期设置为 offboarding 启动日期两个月后。
  - 流程等待调度程序触发剩余验证和 offboarding 执行。
  - 在调度程序触发执行时，重新检查所有验证，包括验证所有客户产品是否已关闭。
  - 如果产品未关闭，流程保持 PENDING 状态。目前不支持流程恢复。

## 验证

Offboarding 流程涉及以下验证：

- **状态验证**

  在继续 offboarding 流程之前，系统必须验证要 offboarding 的角色或实体是否具有合格状态。

  角色 offboarding 允许的状态：
  - 客户：ACTIVE、ESTATE、SUSPENDED、SUSPENDED_COMPLIANCE
  - Proxy：ACTIVE、SUSPENDED、SUSPENDED_COMPLIANCE

  实体 offboarding 允许的状态：
  - 受益所有人：ACTIVE、SUSPENDED_COMPLIANCE

- **存在性验证**

  系统必须验证要 offboarding 的角色或实体是否存在于数据库中。

- **Offboarding 原因验证**

  必须为要 offboarding 的角色或实体提供有效的 offboarding 原因。

  有效原因如下表所示：

  | Offboarding 原因 | 自然人客户 | 联名人客户 | 法人实体客户 | Proxy | 受益所有人 |
  |---|---|---|---|---|---|
  | CUSTOMER_REQUEST_IMMEDIATE | 有效 | 有效 | 有效 | 有效 | 无效 |
  | CANCELLATION_BY_PARTNER_IMMEDIATE | 有效 | 有效 | 有效 | 有效 | 无效 |
  | CANCELLATION_BY_PARTNER_ORDINARY | 有效 | 有效 | 有效 | 无效 | 无效 |
  | DEATH_IMMEDIATE | 有效 | 无效 | 无效 | 有效 | 无效 |
  | DISSOLUTION_IMMEDIATE | 无效 | 无效 | 有效 | 无效 | 无效 |
  | INSOLVENCY_IMMEDIATE | 无效 | 无效 | 有效 | 无效 | 无效 |
  | COMPANY_STRUCTURE_CHANGES_IMMEDIATE | 无效 | 无效 | 有效 | 有效（signatory） | 有效 |

- **被 offboarding 监护人的客户相关剩余监护人的 Custody type**

  系统必须验证被 offboarding 监护人的客户相关剩余监护人的 custody type 是否设置为 SINGLE_CUSTODY。

- **Proxy 类型验证**

  系统必须验证 proxy 类型不是 LIQUIDATOR。

- **客户产品状态验证**

  系统必须验证所有客户产品的状态是否为 CANCELLED。

如果在验证阶段有任何数据无效，offboarding 流程将设置状态：

- **INVALID** - 如果流程尚未启动。
- **REJECTED** - 如果流程已经启动。
