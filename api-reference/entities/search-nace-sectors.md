> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/entities/search-nace-sectors)

# 搜索 NACE 行业分类（Search Nace Sectors）

## GET `/entities/natural-persons/search/nace-sectors`

搜索自然人的 NACE 行业分类

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| description | string | 可选 | NACE 行业分类描述 |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| section | string · min: 1 · max: 1 | 必需 | 行业分类代码。Pattern: `^[A-V]$` |
| description | string · max: 255 | 可选 | 描述 |

**400** Bad Request

---

## GET `/entities/legal-entities/search/nace-sectors`

搜索法人实体的 NACE 行业分类

**认证：** OAuth2 clientCredentials（必需）

### 查询参数

| 参数 | 类型 | 必需 | 说明 |
|------|------|------|------|
| description | string | 可选 | NACE 行业分类描述 |

### 响应

**200 OK**

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| section | string | 可选 | 行业分类代码 |
| code | string · min: 2 | 必需 | 行业代码 |
| description | string · max: 255 | 可选 | 描述 |

**400** Bad Request
