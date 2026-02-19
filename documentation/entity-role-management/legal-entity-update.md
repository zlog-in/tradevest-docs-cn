> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/legal_entity_update_process)

# 法人实体更新流程

本文档描述了在平台上更新现有法人实体的全面流程，从初始数据提交和验证、审查阶段，到最终数据更新或异常处理。

## 概述

法人实体更新流程通过执行全面的验证和审查程序来确保法人实体数据修改的完整性和合规性。该流程防止未经授权的更改，维护数据质量标准，确保法规合规性，并在所有平台操作中高效处理法人实体关系更新。

## 前提条件

合作伙伴需要：

- 已创建状态为 `CREATED` 或 `ACTIVE` 的法人实体
- 在对某些字段发起更新之前上传必要的支持文档（仅适用于 `ACTIVE` 状态的法人实体）
- 为特定类型的更新提供适当的文档引用（`documentIds`）（仅适用于 `ACTIVE` 状态的法人实体）
- 如果要更新供应商提供的字段，确保法人实体创建时未使用供应商

## 必需文档

对于 `ACTIVE` 状态实体的特定类型法人实体数据更新，提供适当的支持文档是强制性的：

### 按字段划分的文档要求

- `legalName` - 需要文档：`CURRENT_REGISTRY_EXTRACT`、`SHAREHOLDER_LIST`、`TRANSPARENCY_REGISTER_EXTRACT`
- `legalForm` - 需要基于法律形式类型的文档（见下方法律形式文档要求）
- `mainAddress`、`correspondenceAddress`、`invoiceAddress` - 需要文档：`CURRENT_REGISTRY_EXTRACT`

### 法律形式文档要求

更新 `legalForm` 时，根据法律形式类型需要以下文档：

- `LIMITED_LIABILITY_COMPANY` - `CURRENT_REGISTRY_EXTRACT`、`SHAREHOLDER_LIST`
- `PUBLIC_LIMITED_COMPANY` - `CURRENT_REGISTRY_EXTRACT`、`TRANSPARENCY_REGISTER_EXTRACT`
- `FOUNDATION` - `CURRENT_REGISTRY_EXTRACT`、`STATUTE`
- `ASSOCIATION` - `STATUTE`
- `REGISTERED_BUSINESSMAN` - `CURRENT_REGISTRY_EXTRACT`
- `LIMITED_PARTNERSHIP` - `CURRENT_REGISTRY_EXTRACT`、`TRANSPARENCY_REGISTER_EXTRACT`
- `GENERAL_PARTNERSHIP` - `CURRENT_REGISTRY_EXTRACT`、`SHAREHOLDER_LIST`、`TRANSPARENCY_REGISTER_EXTRACT`
- `LIMITED_LIABILITY_COMPANY_AND_LIMITED_PARTNERSHIP` - `CURRENT_REGISTRY_EXTRACT`、`SHAREHOLDER_LIST`、`TRANSPARENCY_REGISTER_EXTRACT`
- `PARTNERSHIP` - `PARTNERSHIP_AGREEMENT`

对于 `ACTIVE` 状态的法人实体，上述字段的更新请求中必须提供文档标识符（`documentIds`）。

## 可更新字段

对于 `ACTIVE` 状态的法人实体，以下字段可以更新：

- `legalName`
- `legalForm`
- `naceSectors`
- `taxNumber`
- `vatId`
- `isListed`
- `listedAt`
- `legalEntityIdentifier`（LEI）
- `purpose`
- `fatcaCrsDeclaration`
- `mainAddress`、`correspondenceAddress`、`invoiceAddress`
- `averageProfit`、`averageRevenue`、`liquidAssets`
- `lastAnnualFinancialStatement`
- `externalId`

## 验证类型

法人实体更新流程包含两种类型的验证：

### 1. 即时静态验证（同步）

这些验证在调用 endpoint 时立即执行。

静态验证包括：

#### OpenAPI Schema 验证

OpenAPI schema 中为 `LegalEntityUpdate` 定义的所有字段级验证都会自动执行，包括：

- 字段长度验证
- 格式验证
- 数据类型验证
- 枚举验证

有关详细规格，请参阅 `reference/entities.yaml` 中的 OpenAPI schema 定义。

#### 业务规则验证

- 文档 ID 要求验证 - 验证需要文档的字段是否提供了 `documentIds`（仅适用于 `ACTIVE` 状态的法人实体）。对于 `CREATED` 状态，静态验证中不要求文档。
- 地址验证 - 验证地址格式和结构（如提供）：
  - 邮政编码验证 - 验证邮政编码长度（最少 3 个，最多 10 个字符）
  - 美国地址限制（仅 `CREATED` 状态）- 对于 `CREATED` 状态的法人实体，不允许美国地址，将返回验证错误。对于 `ACTIVE` 状态，允许美国地址并将触发合规审查。
  - 外国税务居住地要求 - 当主地址国家不是 DE 时，`fatcaCrsDeclaration.isForeignTaxResidency` 必须设置为 `TRUE`。
- FATCA/CRS 声明验证：
  - `ACTIVE_NFE` 分类 - 如果 `fatcaClassification` 为 `ACTIVE_NFE`，则必须提供 `activeNfeType`。
  - 制裁国家限制（仅 `CREATED` 状态）- 对于 `CREATED` 状态，不允许 `isSanctionedCountries=true`。对于 `ACTIVE` 状态，此值允许并将触发合规审查。
  - `NON_PROFIT_ORGANISATION` 限制（仅 `CREATED` 状态）- 对于 `CREATED` 状态，不允许 `activeNfeType=NON_PROFIT_ORGANISATION`。对于 `ACTIVE` 状态，此值允许并将触发合规审查。
- NACE 行业验证：
  - 代码验证 - 验证 NACE 行业代码不为空
  - 部门验证 - 验证 NACE 行业部门格式（如提供）
  - 重复验证 - 验证没有重复的 NACE 行业
  - 注意：被禁止行业的验证不在静态验证中执行，而是在异步业务验证中处理。

### 2. 异步业务验证

这些验证在 endpoint 返回成功响应后异步执行。结果通过 webhook 或通知系统传递。

异步验证包括：

- 法人实体状态验证
- 文档存在性和类型验证
- LEI 验证 - 更新 `legalEntityIdentifier` 时通过供应商 API 验证和检索 LEI 数据
- NACE 行业业务有效性
- 地理合规检查
- FATCA/CRS 合规验证
- External ID 唯一性检查

## 如何调用更新 Endpoint

更新请求通过调用以下 endpoint 执行：

```
PUT /entities/legal-entities/{legalEntityId}
```

请求结构应包含 `LegalEntityUpdateCommandData` 对象：

```json
{
  "legalEntityUpdate": {
    // 要更新的数据
  },
  "documentIds": ["uuid-of-document-1", "uuid-of-document-2"]
  // 法人实体处于 ACTIVE 状态时特定字段需要
}
```

## 验证框架

### 数据质量保证

#### 即时验证

- 确保提供了所有必需的更新信息且格式正确
- 使用静态验证验证数据格式和完整性
- 确认适当的合作伙伴授权和法人实体存在
- 验证特定字段的文档 ID 要求（仅 `ACTIVE` 状态）
- 执行地址格式和结构验证
- 执行 FATCA/CRS 声明结构验证
- 执行 NACE 行业结构验证

#### 异步验证

- **法人实体状态验证** - 验证法人实体具有 `CREATED` 或 `ACTIVE` 状态

- **请求者 ID 验证** - 验证请求者 ID 对法人实体更新的授权（如提供）

- **供应商字段限制验证**
  - 检查法人实体创建时是否使用了供应商
  - 如果使用了供应商，验证供应商提供的字段未被更新
  - 供应商提供的字段：`legalName`、`legalForm`、`naceSectors`、`taxNumber`、`vatId`、`isListed`、`listedAt`、`legalEntityIdentifier`、`purpose`、`fatcaCrsDeclaration`

- **LEI 验证** - 更新 `legalEntityIdentifier` 时，通过供应商 API 验证 LEI

- **NACE 行业验证** - 获取有效 NACE 行业、验证和规范化

- **文档验证（仅 `ACTIVE` 状态）** - 检索文档、验证 `documentIds` 存在性和类型

- **地理合规验证** - 根据白名单居住地验证地址变更

- **FATCA/CRS 验证** - 验证 FATCA/CRS 声明变更和相关要求。对于 `PASSIVE_NFE` 分类：验证所有法定代表人和受益所有人具有完整的税务信息（`taxResidencies` 和 `taxIds`）

- **KYC 筛查与验证（仅 `ACTIVE` 状态）**
  - 外部提供商数据验证
  - 数据真实性验证
  - 合规筛查
  - 风险评估
  - 验证结果：有效（自动批准并继续更新）、需要人工审查、重复 KYC 或拒绝

### 审查检测机制

所有验证通过后，系统分析提议的变更以确定是否需要人工审查。此机制根据法人实体状态有不同的运作方式：

**`CREATED` 状态的法人实体：**
- 无审查要求 - 所有变更通过验证后直接进行更新
- 无论更新哪些字段，都不会创建管理员任务

**`ACTIVE` 状态的法人实体：**
- 分析变更 - 将提议的变更与现有法人实体数据进行比较
- 检测审查要求 - 检查变更是否涉及需要人工审查的字段
- 生成差异补丁 - 创建差异摘要
- 确定审查类型：
  - 常规审查（`LEGAL_ENTITY_UPDATE` 原因）- 用于 `legalName` 或 `legalForm` 变更
  - 合规审查（`COMPLIANCE_REVIEW` 原因）- 用于合规相关变更（地址、NACE 行业、FATCA/CRS 标志）
- 如果检测到受限变更，法人实体状态变为 `REVIEW` 并创建管理员任务

## 业务流程

更新流程遵循结构化的工作流：

1. 即时静态验证 - 格式、结构和基本业务规则验证（同步）
2. 法人实体检索 - 获取现有法人实体数据并验证更新资格
3. 异步业务验证与审查 - 全面验证和路由决策
4. KYC 筛查与验证 - 外部提供商对数据真实性和合规性的验证（仅 `ACTIVE` 状态的法人实体）
5. 法人实体更新 - 在系统中正式更新或路由到审查
6. 异常处理 - 管理被拒绝或有问题的案例

### 流程详情

#### `CREATED` 状态的法人实体

- 验证 - 执行除文档要求和 KYC 检查之外的所有验证
- 更新 - 直接更新法人实体数据（无需审查或 KYC）

#### `ACTIVE` 状态的法人实体（无审查要求）

- 验证 - 执行包括文档要求在内的所有验证
- KYC 检查 - 将法人实体发送到外部 KYC 提供商进行验证
- KYC 结果 - 处理 KYC 验证结果
  - 如果有效 → 继续更新
  - 如果需要人工审查 → 创建 `KYC_SUSPICIONS` 原因的管理员任务
  - 如果重复 KYC → 进行重复 KYC 验证
- 更新 - 更新法人实体数据

#### `ACTIVE` 状态的法人实体（需要审查）

- 验证 - 执行所有验证
  - 如果需要审查 → 状态变为 `REVIEW` 并创建管理员任务
  - 等待管理员决策回调
- 验证继续 - 处理管理员决策
  - 如果 `APPROVED` → 回滚状态，继续 KYC 检查
  - 如果 `REJECTED_ENTITY` → 停止更新流程
  - 如果 `APPROVE_AND_SUSPEND_GLOBALLY` → 回滚状态，全局暂停，继续 KYC 检查
  - 如果状态为 `CREATED` → 跳过 KYC，直接更新
- KYC 检查 - 将法人实体发送到外部 KYC 提供商验证（如果状态为 `ACTIVE`）
- KYC 结果 - 处理 KYC 验证结果
- 更新 - 更新法人实体数据

## 业务结果

### 1. 数据验证失败（即时拒绝）

发生条件：

- 不完整或格式不正确的法人实体更新数据
- 需要文档的字段缺少必需的 `documentIds`（仅 `ACTIVE` 状态）
- 法人实体未找到或不具有 `CREATED` 或 `ACTIVE` 状态
- 无效的 NACE 行业代码结构
- `CREATED` 状态法人实体中的美国地址（`ACTIVE` 状态允许，触发合规审查）
- 主地址国家不是 DE 时 `isForeignTaxResidency` 未设置为 `TRUE`
- FATCA/CRS 验证失败

业务影响：

- 法人实体更新立即被拒绝
- 合作伙伴收到验证错误通知
- 合作伙伴必须更正提交的数据并重新提交

### 2. 需要人工审查（异步决策）

发生条件：

- 常规审查（原因：`LEGAL_ENTITY_UPDATE`）：对于 `ACTIVE` 状态的法人实体：
  - 更新 `legalName`
  - 更新 `legalForm`
  - 法人实体状态变为 `REVIEW`，创建 `LEGAL_ENTITY_UPDATE` 原因的管理员任务

- 合规审查（原因：`COMPLIANCE_REVIEW`）：对于 `ACTIVE` 状态的法人实体：
  - 地址更新为美国或禁止国家
  - NACE 行业更新包含被禁止代码
  - `sanctionedCountries` 变更为 `TRUE`
  - `activeNfeType` 变更为 `NON_PROFIT_ORGANISATION`
  - 法人实体状态变为 `REVIEW`，创建 `COMPLIANCE_REVIEW` 原因的管理员任务

业务影响：

- 法人实体更新状态设置为 `REVIEW`
- 管理员收到人工验证通知
- 法人实体更新暂时暂停

审查流程：

- 启动管理员任务流程进行人工审查
- 管理员审查提议的变更及其影响
- 管理员可以批准、拒绝或批准并全局暂停（用于合规审查）
- 管理员批准后，流程继续 KYC 验证（如果状态为 `ACTIVE`）或直接更新（如果状态为 `CREATED`）

### 3. 自动批准（直接更新）

发生条件：

- 所有验证通过
- 未检测到审查要求
- 法人实体具有 `CREATED` 或 `ACTIVE` 状态
- 所有必需文档已提供且有效
- 满足地理和合规要求

业务影响：

- 法人实体数据在系统中成功更新
- 合作伙伴通过 webhook/通知收到成功通知
- 更新后的数据立即可用

### 4. KYC 筛查失败（`ACTIVE` 状态的法人实体）

发生条件：

- KYC 筛查识别出更新的法人实体数据存在合规问题
- 外部提供商将数据标记为可疑或需要额外验证

业务影响：

- 法人实体更新被拒绝或根据严重程度路由到人工审查
- 创建 `KYC_SUSPICIONS` 原因的管理员任务
- 法人实体可能被标记为加强监控或全局拒绝

## 业务规则

### 基于状态的更新规则

- `CREATED` 或 `ACTIVE` 状态：只有这些状态的法人实体可以更新
- 所有其他状态：无论状态如何，不允许更新
- `CREATED` 状态：无文档要求，无 KYC 检查，无审查要求
- `ACTIVE` 状态：文档要求适用，执行 KYC 检查，可能需要审查

### 供应商限制规则

当法人实体创建时使用了供应商，以下供应商提供的字段不能更新：

- `legalName`、`legalForm`、`naceSectors`、`taxNumber`、`vatId`
- `isListed`、`listedAt`、`legalEntityIdentifier`（LEI）、`purpose`、`fatcaCrsDeclaration`

即使使用了供应商也可以更新的字段：

- `mainAddress`、`correspondenceAddress`、`invoiceAddress`
- `averageProfit`、`averageRevenue`、`liquidAssets`
- `lastAnnualFinancialStatement`、`externalId`

### 文档要求

- `ACTIVE` 状态的法人实体必须为以下字段提供文档 ID：`legalName`、`legalForm`、地址
- 文档类型必须与字段要求匹配
- 文档必须存在且与法人实体关联
- 可通过多个 `documentIds` 提供多种文档类型

### NACE 行业规则

静态验证（同步）：
- NACE 行业代码不能为空
- 验证 NACE 行业部门格式
- 不允许重复的 NACE 行业

业务验证（异步）：
- 仅接受有效的法人实体 NACE 行业
- 行业在验证期间自动规范化
- `CREATED` 状态：不允许被禁止的行业（验证错误）
- `ACTIVE` 状态：允许被禁止的行业但触发合规审查

### 地理规则

静态验证（同步）：
- `CREATED` 状态：不允许美国地址
- `ACTIVE` 状态：允许美国地址但触发合规审查
- 主地址变更为非德国国家需要将 `fatcaCrsDeclaration.isForeignTaxResidency` 设置为 `TRUE`

业务验证（异步）：
- 地址更新需要 `CURRENT_REGISTRY_EXTRACT` 文档（`ACTIVE` 状态）
- 非白名单居住地国家触发合规审查（`ACTIVE` 状态）

### FATCA/CRS 规则

静态验证（同步）：
- FATCA 分类为 `ACTIVE_NFE` 时，必须提供 `activeNfeType`
- 主地址国家不是 DE 时，`isForeignTaxResidency` 必须设置为 `TRUE`
- `CREATED` 状态：不允许 `isSanctionedCountries=true` 和 `activeNfeType=NON_PROFIT_ORGANISATION`
- `ACTIVE` 状态：允许这些值但触发合规审查

业务验证（异步）：
- FATCA 分类为 `PASSIVE_NFE` 时，所有法定代表人和受益所有人必须具有完整的税务信息

### LEI（法人实体标识符）规则

- 更新 `legalEntityIdentifier` 时通过供应商 API 验证 LEI
- 从供应商 API 检索 LEI 数据（状态、有效期至）
- 验证 LEI 格式和结构
- 无效或未找到的 LEI 返回验证错误

### 审查要求

常规审查（`LEGAL_ENTITY_UPDATE` 原因）：
- 由 `legalName` 或 `legalForm` 更新触发（`ACTIVE` 状态）
- 法人实体状态变为 `REVIEW`

合规审查（`COMPLIANCE_REVIEW` 原因）：
- 由以下情况触发：地址更新为美国或禁止国家、被禁止的 NACE 行业代码、`sanctionedCountries` 变更为 `TRUE`、`activeNfeType` 变更为 `NON_PROFIT_ORGANISATION`（`ACTIVE` 状态）

### KYC 验证规则（仅 `ACTIVE` 状态）

- 更新应用前触发 KYC 重新验证
- 如果需要审查，KYC 验证在管理员批准后执行
- 如果不需要审查，KYC 验证在验证后直接执行
- `CREATED` 状态：跳过 KYC 检查
- KYC 结果：有效 → 继续更新、需要人工审查 → 创建管理员任务、重复 KYC → 触发重复验证、拒绝 → 停止更新流程
