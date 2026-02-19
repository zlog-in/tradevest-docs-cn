> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/changelogs/new-changelogs)

# Changelogs v2

## GET /entities-changelog

获取指定时间范围内的实体变更日志，按时间顺序排列。可选择按指定的条目类型和 ID 获取。

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| itemId | string · uuid | 否 | UUID 格式的唯一条目标识号，用于添加变更日志 |
| ChangelogItemType | string · enum | 否 | 按变更日志条目类型的可选筛选 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| cursor | string | 否 | 用于分页的字符串值 |
| orderDirection | string · enum | 否 | 排序方向。默认值：`ASC` |
| startDate | string · date-time | 否 | 变更日志条目日期时间范围 [startDateTime - endDateTime] 的左边界。示例：`2019-04-12T23:20:50.52Z` |
| endDate | string · date-time | 否 | 变更日志条目日期时间范围 [startDateTime - endDateTime] 的右边界。示例：`2019-05-12T23:20:50.52Z` |

**响应**

### 200 OK

### 400 Bad Request

---

## GET /roles-changelog

获取指定时间范围内的角色变更日志，按时间顺序排列。可选择按指定的条目类型和 ID 获取。

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| itemId | string · uuid | 否 | UUID 格式的唯一条目标识号，用于添加变更日志 |
| ChangelogItemType | string · enum | 否 | 按变更日志条目类型的可选筛选 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| cursor | string | 否 | 用于分页的字符串值 |
| orderDirection | string · enum | 否 | 排序方向。默认值：`ASC` |
| startDate | string · date-time | 否 | 变更日志条目日期时间范围的左边界。示例：`2019-04-12T23:20:50.52Z` |
| endDate | string · date-time | 否 | 变更日志条目日期时间范围的右边界。示例：`2019-05-12T23:20:50.52Z` |

**响应**

### 200 OK

### 400 Bad Request

---

## GET /digital-changelog

获取指定时间范围内的数字资产变更日志，按时间顺序排列。可选择按指定的条目类型和 ID 获取。

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| itemId | string · uuid | 否 | UUID 格式的唯一条目标识号，用于添加变更日志 |
| ChangelogItemType | string · enum | 否 | 按变更日志条目类型的可选筛选 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| cursor | string | 否 | 用于分页的字符串值 |
| orderDirection | string · enum | 否 | 排序方向。默认值：`ASC` |
| startDate | string · date-time | 否 | 变更日志条目日期时间范围的左边界。示例：`2019-04-12T23:20:50.52Z` |
| endDate | string · date-time | 否 | 变更日志条目日期时间范围的右边界。示例：`2019-05-12T23:20:50.52Z` |

**响应**

### 200 OK

### 400 Bad Request

---

## GET /products-changelog

获取指定时间范围内的产品变更日志，按时间顺序排列。可选择按指定的条目类型和 ID 获取。

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| itemId | string · uuid | 否 | UUID 格式的唯一条目标识号，用于添加变更日志 |
| ChangelogItemType | string · enum | 否 | 按变更日志条目类型的可选筛选 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| cursor | string | 否 | 用于分页的字符串值 |
| orderDirection | string · enum | 否 | 排序方向。默认值：`ASC` |
| startDate | string · date-time | 否 | 变更日志条目日期时间范围的左边界。示例：`2019-04-12T23:20:50.52Z` |
| endDate | string · date-time | 否 | 变更日志条目日期时间范围的右边界。示例：`2019-05-12T23:20:50.52Z` |

**响应**

### 200 OK

### 400 Bad Request

---

## GET /documents-changelog

获取指定时间范围内的文档变更日志，按时间顺序排列。可选择按指定的条目类型和 ID 获取。

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| itemId | string · uuid | 否 | UUID 格式的唯一条目标识号，用于添加变更日志 |
| ChangelogItemType | string · enum | 否 | 按变更日志条目类型的可选筛选 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| cursor | string | 否 | 用于分页的字符串值 |
| orderDirection | string · enum | 否 | 排序方向。默认值：`ASC` |
| startDate | string · date-time | 否 | 变更日志条目日期时间范围的左边界。示例：`2019-04-12T23:20:50.52Z` |
| endDate | string · date-time | 否 | 变更日志条目日期时间范围的右边界。示例：`2019-05-12T23:20:50.52Z` |

**响应**

### 200 OK

### 400 Bad Request

---

## GET /traditional-changelog

获取指定时间范围内的传统资产变更日志，按时间顺序排列。可选择按指定的条目类型和 ID 获取。

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| itemId | string · uuid | 否 | UUID 格式的唯一条目标识号，用于添加变更日志 |
| ChangelogItemType | string · enum | 否 | 按变更日志条目类型的可选筛选 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| cursor | string | 否 | 用于分页的字符串值 |
| orderDirection | string · enum | 否 | 排序方向。默认值：`ASC` |
| startDate | string · date-time | 否 | 变更日志条目日期时间范围的左边界。示例：`2019-04-12T23:20:50.52Z` |
| endDate | string · date-time | 否 | 变更日志条目日期时间范围的右边界。示例：`2019-05-12T23:20:50.52Z` |

**响应**

### 200 OK

### 400 Bad Request

---

## GET /taxes-changelog

获取指定时间范围内的税务变更日志，按时间顺序排列。可选择按指定的条目类型和 ID 获取。

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| itemId | string · uuid | 否 | UUID 格式的唯一条目标识号，用于添加变更日志 |
| ChangelogItemType | string · enum | 否 | 按变更日志条目类型的可选筛选 |
| limit | integer · min: 1 | 是 | 返回的最大条目数。默认值：`20` |
| cursor | string | 否 | 用于分页的字符串值 |
| orderDirection | string · enum | 否 | 排序方向。默认值：`ASC` |
| startDate | string · date-time | 否 | 变更日志条目日期时间范围的左边界。示例：`2019-04-12T23:20:50.52Z` |
| endDate | string · date-time | 否 | 变更日志条目日期时间范围的右边界。示例：`2019-05-12T23:20:50.52Z` |

**响应**

### 200 OK

### 400 Bad Request
