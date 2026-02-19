> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/api-reference/taxes/information)

# 税务信息

## GET /taxes/tax-information

获取给定实体在给定税务年度的税务计算数据。

**认证：** OAuth2 clientCredentials（必填）

**查询参数**

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| entityId | string · uuid | 是 | UUID 格式的唯一实体标识 |
| entityType | string · enum | 是 | 实体类型 |
| year | integer · min: 1900 · max: 2100 | 是 | 税务年度的日历年份 |

**响应**

### 200 OK

| 名称 | 类型 | 必填 | 说明 |
|------|------|------|------|
| taxYear | integer | 是 | 税务年度的日历年份 |
| lossPotEquities | number · decimal | 是 | STOCK 损失池余额 |
| lossPotGeneral | number · decimal | 是 | OTHER（通用）损失池余额 |
| incomeCoveredEquities | number · decimal | 是 | 本税务年度中由 STOCK 损失池抵消的收入 |
| incomeCoveredGeneral | number · decimal | 是 | 本税务年度中由 OTHER 损失池抵消的收入 |
| usedFsa | number · decimal | 是 | 本税务年度中由 FSA（储蓄者免税额）抵扣的收入 |
| withheldCapitalGainsTax | number · decimal | 是 | 本税务年度为纳税人计算的德国资本利得税总额 |
| withheldSolidarityTax | number · decimal | 是 | 本税务年度为纳税人计算的德国团结附加税总额 |
| withheldChurchTax | number · decimal | 是 | 本税务年度为纳税人计算的德国教会税总额 |
| creditedForeignWithholdingTax | number · decimal | 是 | 本税务年度为纳税人抵扣的外国预扣税总额 |

### 400 Bad Request

### 404 Not Found
