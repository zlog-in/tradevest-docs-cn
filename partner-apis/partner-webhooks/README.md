> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/partner-apis/partner-webhooks)

# Partner Webhooks

## POST /customer-notification {#post-customer-notification}

关于客户变更的通知，相关事件为 CUSTOMER_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| customerId | string · uuid | 是 | |
| modifiedOn | string · date-time | 否 | |
| status | string · enum | 否 | |
| notificationType | string · enum | 是 | |

**200 OK** — 无内容

**400** Bad Request

---

## POST /legal-entity-notification {#post-legal-entity-notification}

关于法人实体变更的通知，相关事件为 LEGAL_ENTITY_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| legalEntityId | string · uuid | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /legal-representative-notification {#post-legal-representative-notification}

关于法定代表人变更的通知，相关事件为 LEGAL_REPRESENTATIVE_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| legalRepresentativeId | string · uuid | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /corporate-action-notification {#post-corporate-action-notification}

关于公司行为更新的通知，相关事件为 CORPORATE_ACTION_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| type | string · enum | 是 | 公司行为通知类型 |
| eventId | string · uuid | 是 | |
| caev | string · enum | 是 | 公司行为事件类型 |
| isin | string | 是 | |
| status | string · enum | 是 | 公司行为事件状态 |

**200 OK** — 无内容

---

## POST /natural-person-notification {#post-natural-person-notification}

关于自然人变更的通知，相关事件为 NATURAL_PERSON_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| naturalPersonId | string · uuid | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /joint-person-notification {#post-joint-person-notification}

关于联合人变更的通知，相关事件为 JOINT_PERSON_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| jointPersonId | string · uuid | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /identification-verification-notification {#post-identification-verification-notification}

关于身份验证变更的通知，相关事件为 IDENTIFICATION_VERIFICATION_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| identificationVerificationId | string · uuid | 是 |
| naturalPersonId | string · uuid | 是 |
| modifiedOn | string · date-time | 是 |
| status | string · enum | 是 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /labels-update-notification {#post-labels-update-notification}

关于标签更新的通知，相关事件为 LABELS_UPDATE_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| updatedCustomers | string · uuid[] | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /onboarding-notification {#post-onboarding-notification}

关于入驻更新的通知，相关事件为 ONBOARDING_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| onboardingId | string · uuid | 是 |
| modifiedOn | string · date-time | 是 |
| status | string · enum | 是 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /proxy-notification {#post-proxy-notification}

关于代理更新的通知，相关事件为 PROXY_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| proxyId | string · uuid | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /beneficial-owner-notification {#post-beneficial-owner-notification}

关于受益所有人更新的通知，相关事件为 BENEFICIAL_OWNER_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| beneficialOwnerId | string · uuid | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /partner-document-notification {#post-partner-document-notification}

关于合作伙伴文档更新的通知，相关事件为 PARTNER_DOCUMENT_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| documentId | string · uuid | 是 |
| modifiedOn | string · date-time | 是 |

**200 OK** — 无内容

---

## POST /document-notification {#post-document-notification}

关于文档更新的通知，相关事件为 DOCUMENT_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| documentId | string · uuid | 是 |
| modifiedOn | string · date-time | 是 |
| status | string · enum | 是 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /customer-product-notification {#post-customer-product-notification}

关于客户产品更新的通知，相关事件为 CUSTOMER_PRODUCT_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| customerId | string · uuid | 是 |
| customerProductId | string · uuid | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /legal-entity-search-notification {#post-legal-entity-search-notification}

关于法人实体搜索变更的通知，相关事件为 LEGAL_ENTITY_SEARCH_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| searchId | string · uuid | 是 | |
| modifiedOn | string · date-time | 是 | |
| status | string · enum | 是 | 搜索状态 |

**200 OK** — 无内容

---

## POST /strategy-notification {#post-strategy-notification}

关于策略更新的通知，相关事件为 STRATEGY_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| strategyId | string · uuid | 是 |
| subscriberId | string · uuid | 否 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /transfer-notification {#post-transfer-notification}

关于转账更新的通知，相关事件为 TRANSFER_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| customerId | string · uuid | 是 |
| customerProductId | string · uuid | 是 |
| transferId | string · uuid | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /digital-asset-order-notification {#post-digital-asset-order-notification}

关于数字资产订单更新的通知，相关事件为 DIGITAL_ASSET_ORDER_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| orderId | string · uuid | 是 |
| customerProductId | string · uuid | 是 |
| externalId | string | 是 |
| status | string · enum | 是 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /traditional-asset-order-notification {#post-traditional-asset-order-notification}

关于传统资产订单更新的通知，相关事件为 TRADITIONAL_ASSET_ORDER_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| orderId | string · uuid | 是 | |
| customerProductId | string · uuid | 是 | |
| externalId | string | 是 | |
| exAnteId | string · uuid | 否 | 对于 RECEIVED 状态的订单返回 ex ante ID |
| executionId | string · uuid | 否 | 对于 FILLED 和 PARTIALLY_FILLED 状态的订单返回交易执行 ID |
| status | string · enum | 是 | |
| notificationType | string · enum | 是 | |

**200 OK** — 无内容

---

## POST /user-notification {#post-user-notification}

相关事件为 USER_NOTIFICATION 的通知

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| userId | string | 是 |
| modifiedOn | string · date-time | 否 |
| status | string · enum | 否 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容

---

## POST /re-token-prices {#post-re-token-prices}

相关事件为 RE_TOKEN_PRICES 的通知

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| regularToken | number · currency | 是 |
| premiumToken | number · currency | 是 |

**200 OK** — 无内容

---

## POST /offboarding-notification {#post-offboarding-notification}

关于离场更新的通知，相关事件为 OFFBOARDING_NOTIFICATION

**请求体**

| 参数 | 类型 | 必填 |
|------|------|------|
| offboardingId | string · uuid | 是 |
| modifiedOn | string · date-time | 是 |
| status | string · enum | 是 |
| notificationType | string · enum | 是 |

**200 OK** — 无内容
