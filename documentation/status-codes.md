> 📖 **原文链接：** [英文原版](https://docs.tradevest.ai/documentation/status_codes_for_financial_operations)

# 金融操作状态码

## 订单状态码

| 状态 | 描述 | 前置状态 | 后续状态 |
|------|------|----------|----------|
| RECEIVED | 订单请求已通过 API 层。 | N/A | N/A |
| INVALID | 订单请求未通过验证。 | N/A | N/A |
| PENDING | 此状态表示订单已被系统接收，现在在队列中等待处理。在此阶段，订单详情已注册，但尚未采取任何交易操作。 | N/A | FILLED、CANCELED、REJECTED |
| CANCELED | 订单已被用户或系统取消。这意味着订单将不再被处理或执行。取消可以在订单成交之前的任何时间发生。 | PENDING、CORRECTED | N/A |
| REJECTED | 此状态表示订单已被系统拒绝。拒绝可能因各种原因发生，如资金不足、无效的订单参数或系统错误。被拒绝的订单将不会被处理或执行。 | PENDING | N/A |
| FILLED | 订单已成功执行，交易完成。所有请求的数量已按指定或更优的价格成交。订单以此最终状态关闭。 | PENDING | SETTLED |
| CORRECTED | 此状态表示订单已进行更正。这可能由于交易后流程中发现差异并进行更正以确保交易记录的准确性。 | FILLED | CANCELED |
| SETTLED | 订单已完全结算，意味着与交易相关的所有金融交易均已完成。此状态表示交易已最终确定，资金或资产已相应转移。现在可以提取资金。 | FILLED | N/A |

序列图

## 转账状态码

| 状态 | 描述 |
|------|------|
| RECEIVED | 转账请求已通过 API 层。 |
| INVALID | 转账订单请求未通过验证。 |
| PENDING | 转账已创建但未处理，因为正在执行某些操作或检查。 |
| REJECTED | 转账被拒绝。请查看错误码以获取更多详情。 |
| PROCESSED | 转账已成功处理。 |

序列图

## 交易状态码

交易状态码列表：

| 状态 | 描述 |
|------|------|
| COMPLETED | 此状态表示交易已完全处理或（对于订单）成功执行。完成交易所需的所有步骤均已执行。 |
| MODIFIED | 此状态表示交易详情在初始完成后已被更改或更新。它反映了对交易参数所做的任何变更。 |

### 交易状态码映射

#### 订单

| 序号 | 订单状态 | 交易状态 |
|------|----------|----------|
| 1 | RECEIVED | N/A |
| 2 | INVALID | N/A |
| 3 | PENDING | N/A |
| 4 | CANCELED | N/A |
| 5 | REJECTED | N/A |
| 6 | FILLED | COMPLETED |
| 7 | CORRECTED | MODIFIED |
| 8 | SETTLED | COMPLETED |

#### 转账

| 序号 | 转账状态 | 交易状态 |
|------|----------|----------|
| 1 | RECEIVED | N/A |
| 2 | INVALID | N/A |
| 3 | PENDING | N/A |
| 4 | REJECTED | N/A |
| 5 | PROCESSED | COMPLETED |
