> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/entity_role_management_after_refactor/document_management)

# 文档管理

## 概述

文档管理系统已经重构，以与实体-角色架构分离保持一致，根据关联的实体或角色类型提供更精确的文档分类。

## 文档 Endpoint

文档管理 API 使用以下关键 endpoint：

- 上传文档：`POST /v2/documents/` - 用于为实体和角色上传文档，设置适当的 resourceType 和 resourceId
- 签署文档：`POST /v2/documents/sign` - 用于自然人签署文档
- 获取文档：`GET /v2/documents/{documentId}` - 用于获取文档元数据
- 下载文档文件：`GET /v2/documents/{documentId}/file` - 用于下载文档文件内容

上传或管理文档时，始终指定与文档所属实体或角色匹配的正确资源类型。

## 文档类型

### 完整文档类型概览

| 分类 | 文档类型 | 资源类型 |
|------|----------|----------|
| 公司文档 | CURRENT_REGISTRY_EXTRACT | LEGAL_ENTITY |
| 公司文档 | CHRONOLOGICAL_REGISTRY_EXTRACT | LEGAL_ENTITY |
| 公司文档 | SHAREHOLDER_LIST | LEGAL_ENTITY |
| 公司文档 | PARTNERSHIP_AGREEMENT | LEGAL_ENTITY |
| 公司文档 | TRANSPARENCY_REGISTER_EXTRACT | LEGAL_ENTITY |
| 公司文档 | STATUTE | LEGAL_ENTITY |
| 公司文档 | BUSINESS_REGISTRATION | NATURAL_PERSON, LEGAL_ENTITY |
| KYC 文档 | IDENTIFICATION_CERTIFICATE | NATURAL_PERSON, PARTNER_USER |
| KYC 文档 | PROOF_OF_RESIDENCE | NATURAL_PERSON, PARTNER_USER |
| KYC 文档 | KYC | NATURAL_PERSON, PARTNER_USER |
| KYC 文档 | BIRTH_CERTIFICATE | NATURAL_PERSON（未成年人） |
| KYC 文档 | DEATH_CERTIFICATE | NATURAL_PERSON |
| 税务文档 | TIN_NA_CONFIRMATION | NATURAL_PERSON |
| 税务文档 | W_8BEN_E | LEGAL_ENTITY |
| 财务状况文档 | SOURCE_OF_INCOME | CUSTOMER |
| 财务状况文档 | SOURCE_OF_FUNDS | CUSTOMER |
| Proxy 文档 | PROOF_OF_SINGLE_CUSTODY | PROXY（Guardian） |
| Proxy 文档 | PROOF_OF_CUSTODY | PROXY（Guardian） |
| Proxy 文档 | INSOLVENCY_ORDER | PROXY（Liquidator） |
| Proxy 文档 | INHERITANCE_LEGITIMATION | PROXY（死亡情况下的授权委托书） |
| 通用文档 | OTHER | NATURAL_PERSON, JOINT_PERSON, LEGAL_ENTITY, PARTNER_USER, CUSTOMER, PROXY |

## 文档状态和通知

在 onboarding 过程中，文档经历各种状态变更：

- **CREATED** - 文档已上传
- **PENDING** - 文档正在 onboarding 过程中处理
- **APPROVED** - 文档已审批并验证通过
- **REJECTED** - 文档验证失败

合作伙伴在整个文档生命周期的所有状态变更中都会收到 Document Notification webhook。
