> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/general)

# 通用（General）

## GET `/v2/partner-details`

获取合作方详情

**认证：** OAuth2 clientCredentials（必需）

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| businessName | string · min: 1 · max: 255 | 必需 | 实体的商业名称 |
| globalId | string · min: 12 · max: 12 | 必需（只读） | Global ID |
| createdOn | string · date-time | 必需（只读） | 创建日期 |
| modifiedOn | string · date-time | 必需（只读） | 修改日期 |
| activatedOn | string · date-time | 可选（只读） | 激活日期 |

**404** Not Found

---

## GET `/entities`

获取实体列表

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| cursor | string | 可选 | 用于分页的字符串值 |
| limit | integer · min: 1 | 必需 | 返回的最大条目数。默认：20 |
| entityType | string · enum | 可选 | ~~已弃用~~ 实体类型 |
| entityStatus | string · enum | 可选 | ~~已弃用~~ 实体状态。可用值取决于实体类型 |
| searchText | string | 可选 | 实体搜索文本，搜索将在以下字段上执行：<br>实体名称：<br>- 自然人、受益所有人、法定代表人：firstName, lastName<br>- 联名人：第一个自然人和第二个自然人的 firstName, lastName<br>- 法人实体：legalName<br>还有 entityId 和 globalId |
| globalId | string · min: 12 · max: 12 | 可选 | Global ID 筛选 |
| entityId | string · uuid | 可选 | 实体 ID 筛选 |
| role | string · enum | 可选 | 实体的角色：<br>- CUSTOMER - 实体为客户<br>- PROXY - 实体为代理人 |
| startDate | string · date-time | 可选 | 范围起始日期 |
| endDate | string · date-time | 可选 | 范围结束日期 |

### 响应

**200 OK**
