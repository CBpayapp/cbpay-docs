---
title: "智利银行卡收款"
description: "通过托管式 3-D Secure 结账页收取整数 CLP 银行卡付款"
slug: zh/guides/card-payins-chile
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/card-payins-chile
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

当智利付款人需要使用银行卡支付 CLP 时使用此通道。您的服务器创建
payin，CBPay 返回托管的 `payment_url`。请在弹窗或重定向中打开它。卡
数据留在托管字段中；发卡行要求时，3-D Secure 在结账模态框内完成。

```mermaid
sequenceDiagram
  participant S as 您的服务器
  participant C as CBPay
  participant P as 付款人
  S->>C: POST /platform/v1/payins (CL/CLP/card)
  C-->>S: payment_url
  S->>P: 打开托管页面
  P->>C: 卡字段和 3-D Secure
  C-->>S: payin_credited webhook
```

## 创建 payin

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Idempotency-Key: cl-card-order-8841" \
  -H "Content-Type: application/json" \
  -d '{"country":"CL","currency":"CLP","method":"card","amount":"150000","description":"订单 8841","idempotency_key":"cl-card-order-8841"}'
```

```json
{"payin_id":"7a2b…","status":"pending","country":"CL","currency":"CLP","method":"card","amount":"150000","payment_url":"https://api.qbank.cl/pay/cards/9f3XkT…"}
```

`idempotency_key` 必须放在 body 或 `Idempotency-Key` header 中。CLP
必须是整数；`"150000.50"` 返回 422 `core_rejected`。使用相同 key 重放
会返回原 payin，并带有 `idempotency_hit: true`；结果不明确时不要创建
新 key。

## 托管结账与已保存卡

在弹窗中打开 `payment_url`。结账页仅在 `CL/CLP/card` 下显示等待模态框，
提交前校验整数 CLP，并以状态指示器显示可用性。保存卡需要集成方提出
保存选项并取得付款人同意。之后的 one-click 和 MIT 扣款通过服务器端
已保存卡接口完成；PAN 不会发送到您的服务器。

通用 checkout 只有在目录报告可用时才会报价 `CL/CLP/card`。显示该选项
前请读取 `GET /platform/v1/payins/methods`。

### 付款人证件（可选）

对于银行卡收款，`customer` 会作为 `bill_to` 发送到核心服务。你可以提供
`document_type` 和 `document_number` 用于反欺诈评分。证件可选：省略两个字段
也有效。对于 `CL`，提供号码时 `document_type` 默认为 `RUT`，
`document_number` 必须是有效的智利 RUT（模 11，可带或不带标点）。无效
RUT 会在扣款 claim 前返回 `400 invalid_payload`。其他国家接受最多 50 个
字符的纯文本；不接受 markup 或更长的值。

```json
{
  "customer": {
    "first_name": "Ana",
    "last_name": "Rojas",
    "email": "payer@example.com",
    "country": "CL",
    "document_type": "RUT",
    "document_number": "11.111.111-1"
  },
  "save_card": true
}
```

### 确认银行卡是否已保存

当提供 `save_card: true` 且付款人同意保存时，已批准的 `complete` 响应会包含
`card_saved`。`true` 表示凭据已保存，可以通过已保存银行卡流程使用。`false`
表示付款成功但银行卡没有保存；应清楚提示付款人，不能再次扣款。未提供或未
请求保存时不会返回此字段。

## 发卡行分期

对于智利 CLP 银行卡收款，托管结账页可以提供发卡行分期。付款人先为新卡
完成 token 化；只有 token 返回延期付款选项时，页面才显示受理的期限
`3`、`6`、`12`、`24`、`36` 和 `48`，并按发卡行返回的最大期限限制。付款人
确认后，结账页在公开的 `complete` 请求中发送期限：

```json
{
  "payment_token": "tok_…",
  "months": 6
}
```

`months` 必须是整数。省略它，或发送 `0` 或 `1`，表示一次性付款。`2` 到
`48` 表示请求发卡行分期。该值会在扣款 claim 前校验；`-2` 或 `99` 返回
`400 invalid_payload`，且不会消耗尝试次数。

分期只适用于智利发卡行分期流程中通过 front-token 完成 token 化的新卡。
不适用于已保存银行卡的 MIT 扣款，且不包含 Commerce Installments Beta。
真实的 verify rail 会拒绝分期请求；支持的路径是 Kushki front-token rail
和模拟器。结果不明确时，绝不要提交第二笔扣款。

付款获批时，响应会在回单中包含获批期限；同一数值也会保存在扣款审计
payload 中：

```json
{
  "status": "paid",
  "transaction_id": "710000000000123",
  "months": 6
}
```

| HTTP | 代码 | 解决方法 |
|---:|---|---|
| 400 | `invalid_payload` | 发送 `0` 到 `48` 的整数；一次性付款使用 `0`、`1` 或省略。 |
| 200 | `failed_attempt` | 如果使用已保存银行卡请求分期，请改用新卡；该失败可以重新尝试。 |
| 200 | `review` | 如果真实 rail 中已有资金在途，请读取会话并对账；不要盲目重试。 |

> **重要**
UF 银行卡收款目前在生产环境中暂时禁用，等待该通道完成批准。下面的 UF 合约和示例保留作参考，通道获批后会恢复。当前请求会返回 `409 corridor_disabled` 或 `422 core_rejected`；生产环境的银行卡收款请使用 `CLP`。
## UF 银行卡收款

智利银行卡通道设计为接受 `currency: "UF"`。金额必须使用最多两位小数的
十进制字符串：

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Idempotency-Key: cl-uf-card-order-8842" \
  -H "Content-Type: application/json" \
  -d '{"country":"CL","currency":"UF","method":"card","amount":"1.50","description":"订单 8842","idempotency_key":"cl-uf-card-order-8842"}'
```

通道启用后，响应会在 payin 和回单中保留 `currency: "UF"` 与 `amount: "1.50"`。银行卡
通道原生收取 UF 金额，并在内部换算为 CLP；`1 UF` 约为 `41,274 CLP`，
准确值取决于适用的 UF 汇率。UF 金额可以与发卡行分期组合：在上面的
front-token `complete` 请求中使用相同的 `months` 字段。获批期限会返回在
回单中。

UF 最多接受两位小数。`"1.50"` 有效，而 `"1.501"` 会在扣款 claim 前返回
422 `core_rejected`(消息为 "amount has too many decimals for this currency")。CLP 仍然必须是整数，因此 `"150000.50"` 会返回同样
诚实且既有的预检拒绝。结果不明确时请读取资源，不要提交第二笔
扣款。

要读取当前换算上下文，请调用：

```bash
curl https://api.qbank.cl/v1/rates/usd/local \
  -H "Authorization: Bearer <token>"
```

响应包含来自 OXR `CLF` ISO 来源的 `uf` 键。结算会按适用的 spot 汇率将
UF 换算为 USDT；显示的 UF 汇率不保证固定的结算价格。

通道恢复后，获批的 UF webhook 会保留 UF 货币和金额：

```json
{
  "event": "payin_credited",
  "payin_id": "7a2b…",
  "country": "CL",
  "currency": "UF",
  "amount": "1.50",
  "status": "credited"
}
```

## 预授权收款（hold）

使用 `capture_method: "manual"` 时，托管结账页只授权（hold）不扣款。之后可通过集成或管理后台捕获（全额扣款）或作废（释放，不移动资金）：

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"country":"CL","currency":"CLP","method":"card","amount":"10000","capture_method":"manual","description":"Order 8843","idempotency_key":"cl-manual-order-8843"}'
```

hold 未关闭前，payin 保持 `pending` 并带有 `capture_method: "manual"`。发卡行会自动释放未捕获的 hold（借记卡 7 天、信用卡 28 天）；到期后 payin 关闭为 expired 并通知你。

```bash
# 按授权金额全额捕获。
curl -X POST https://api.qbank.cl/platform/v1/payins/7a2b…/captures \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"idempotency_key":"cap-order-8843"}'
# 或释放 hold，不移动资金。
curl -X POST https://api.qbank.cl/platform/v1/payins/7a2b…/voids \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"idempotency_key":"void-order-8843"}'
# 历史记录（分页）。
curl "https://api.qbank.cl/platform/v1/payins/7a2b…/captures?page_size=50" \
  -H "Authorization: Bearer <token>"
```

规则：v1 只捕获全额（否则返回 `partial_capture_unsupported`）；manual 要求交互式支付（已存卡直接扣款）且不可与分期叠加。`201` 表示完成（`verdict: completed`，捕获按常规流程入账）；`202` 表示不明确 —— 请使用相同 key 重试，绝不换新 key。不需要 OTP（捕获是给你入账，作废不移动资金）。并发的捕获+作废走 single-flight：一个成功，另一个返回 `409`。

## 查询、撤销和退款

```bash
curl https://api.qbank.cl/platform/v1/payins/7a2b… -H "Authorization: Bearer <token>"
curl "https://api.qbank.cl/platform/v1/payins?from=2026-11-01&to=2026-11-30&country=CL&currency=CLP&method=card&page=1&page_size=50" -H "Authorization: Bearer <token>"
```

结算前可以撤销已授权付款。退款是半自动的：创建后可能为 `pending`，
由签名通知完成。两者都要求幂等性；不明确的发送不会自动重试。

| 状态 | 含义 |
|---|---|
| `pending` | 托管结账等待付款人 |
| `credited` | 已确认并入账 |
| `failed` | 已明确拒付 |
| `refunded` | 已确认退款 |
| `review` | 需要对账；不要再次扣款 |

## 错误

| HTTP | 代码 | 解决方法 |
|---:|---|---|
| 400 | `invalid_amount` | 发送正数十进制金额（非数字或负数会在分发前被拒绝） |
| 400 | `idempotency_key_required` | 发送 body 字段或 header |
| 409 | `idempotency_conflict` | 使用原 payload 和原 key |
| 409 | `already_captured` / `hold_released` / `hold_expired` | hold 已关闭：读取其 captures/voids，不要换新 key 重试 |
| 422 | `core_rejected` | 显示托管页失败，不要盲目重试 —— 包括小数位数违规（CLP 必须为整数，UF 最多两位小数） |
| 422 | `payin_not_capturable` / `preauth_not_supported` | 只有待处理的手动银行卡 payin 可捕获或作废 |
| 422 | `partial_capture_unsupported` | v1 只捕获授权全额 |
| 202 | `action_pending` | 捕获/作废正在核对；使用相同 key 重试 |
| 503 | `core_unavailable` | 读取 payin，仅使用相同 key 重试 |

## Webhook

处理前必须验证签名。相关事件为 `payin_credited`、`payin_refunded`、
`dispute` 和 `card_stored`。

```json
{"event":"payin_credited","payin_id":"7a2b…","country":"CL","currency":"CLP","amount":"150000","status":"credited"}
```

## 常见问题

#### CLP 或 UF 可以发送小数吗？
CLP 必须是整数。UF 最多接受两位小数，例如 `"1.50"`；三位或更多小数会
返回 422 `core_rejected`。
#### 创建请求超时怎么办？
读取资源，或使用相同幂等 key 重复请求。不要发送新的扣款。
#### 退款什么时候完成？
在签名通知确认前，退款可能保持 `pending`。
#### hold 有效期多久？
借记卡 7 天、信用卡 28 天（发卡行政策）。请在此之前捕获或作废；到期的 hold 会自动关闭并通知。
#### 可以先捕获一半、之后再捕获一半吗？
v1 不支持：捕获按授权全额执行。部分捕获是已规划的未来阶段。
#### hold 可以与分期或已存卡叠加吗？
不可以：预授权要求在托管页使用新卡全额支付。已存卡直接扣款，分期一次性结算。
## 银行卡收款到隔离钱包

银行卡 payin 可以将净额发送到链上隔离钱包，而不是账户的普通余额。
银行卡结账和结算时间不变；只有 payin 入账后才开始链上资金转移。目标
钱包及其所有者资料会保留在 payin 中，用于对账和争议证据。

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Idempotency-Key: us-card-segregated-001" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "US",
    "currency": "USD",
    "method": "card",
    "amount": "49.90",
    "description": "订单 8841",
    "segregated_mode": "get_or_create",
    "segregated_chain": "tron",
    "segregated_asset": "USDT",
    "segregated_key": "merchant:user:123",
    "segregated_label": "客户钱包",
    "segregated_owner": {
      "name": "Ana Rojas",
      "document_type": "customer_id",
      "document_number": "customer-123",
      "country": "US",
      "email": "payer@example.com"
    },
    "idempotency_key": "us-card-segregated-001"
  }'
```

响应包含目标和资金状态：

```json
{
  "payin_id": "7a2b…",
  "status": "pending",
  "segregated_wallet_id": "9e3f8a52-3333-4444-5555-666677778888",
  "segregated_mode": "get_or_create",
  "segregated_address": "TEvJ9y4qW8xN2mK6pR5sT7uV3wX1yZ4aB6c",
  "funding_status": "pending"
}
```

支持的模式为 `existing`（必须提供 `segregated_wallet_id`）、
`get_or_create`（必须提供 `segregated_chain` 和 `segregated_key`）以及
`new_per_payin`（必须提供 `segregated_chain`）。支持的组合包括
TRON/USDT、ETH/USDT、ETH/USDC、Polygon/USDT、Polygon/USDC 和 Base/USDC。
银行卡隔离 payin v1 只接受 USDT 和 USDC 资金目标；BTC/BTC 虽然是钱包组合，
但不适用于此 payin 流程。当 `segregated_creation_fee_defer` 关闭
（默认）时，创建钱包会从普通余额预先收取 `wallet_creation`。开启后，
`get_or_create` 和 `new_per_payin` 会不预先收费地配置钱包（钱包在扣费前返回
`creation_fee_pending: true`）；首次链上资金转入会按处理该笔资金时的
价格扣除 `wallet_creation`。首次资金转入必须同时覆盖资金转入费用和
创建费。资金转入前退款不收取这两项费用，并在适用时恢复待收取状态。
手动创建钱包始终预先收费。默认上限为每个账户每天 50 个钱包；您的运营方
可以为您的组织提高该上限。达到上限时，接口返回
`429 too_many_segregated_wallets`；请勿使用新幂等键创建第二笔 payin。

付款获批后，读取 payin 直到 `funding_status` 为 `completed`。最终对象
包含 `funding_tx_id` 和 `funded_at`；`payin_credited` webhook 包含
`funding_tx_id`，而 `funded_at` 需要从 payin 读取。发生
超时或 5xx 时结果不明确：读取 payin 并保留幂等上下文。不要创建新的
payin，也不要使用新 key 重新发送资金转移。

| HTTP | 代码 | 解决方法 |
|---:|---|---|
| 404 | `not_found` | 确认 `segregated_wallet_id` 属于当前账户。 |
| 402 | `insufficient_funds` | 关闭延后时，为钱包创建费用补充普通余额后创建新操作；开启延后时，确保首次资金转入覆盖资金转入费用和创建费。 |
| 400 | `invalid_asset` | 选择受支持的网络/资产组合和 USDT 或 USDC 目标。 |
| 429 | `too_many_segregated_wallets` | 等待账户滚动 24 小时限制重置，或请运营方检查您组织配置的上限。 |

#### 隔离银行卡 payin 会入普通余额吗？
不会。银行卡金额仍遵循正常结算流程，但净额会转入所选隔离钱包。适用
的钱包创建费用在延后关闭时从普通余额收取；开启后则从首次链上资金
转入中扣除，钱包在扣费前返回 `creation_fee_pending: true`。
