---
title: "Payout 固定报价"
description: "在客户接受前冻结 BO/BOB payout 的价格"
slug: zh/guides/firm-quotes
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/firm-quotes
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

固定报价会将玻利维亚（`BO`/`BOB`）off-ramp 的确切价格冻结三分钟。
当客户需要先看到并接受准确扣款，再创建 payout 时使用它。报价只能使用
一次，并使用与执行相同的定价解析器，因此报价金额就是实际扣款金额。

v1 的固定报价支持 `bank_transfer` 和 `qr`。创建报价不会移动资金。执行
payout 时，账户必须已在结算资产中预存足够的可用余额。

```mermaid
sequenceDiagram
  autonumber
  participant App as 您的应用
  participant CB as CBPay
  participant User as 客户
  participant Rail as 本地通道
  App->>CB: POST /v1/quotes
  CB-->>App: 201 open 报价（TTL 3 分钟）
  App->>User: 展示汇率、费用和总扣款
  User-->>App: 接受价格
  alt 银行转账
    App->>CB: POST /v1/payouts，带 quote_id
  else QR
    App->>CB: POST /v1/payouts/qr/confirm，带 quote_id
  end
  CB->>CB: 原子验证并消耗报价
  CB->>Rail: 执行 BOB payout
  CB-->>App: payout_status_changed，带 firm_quote_id
```

## 创建并展示报价

为报价使用唯一的幂等键。请求字段是 `amount`，即 BOB 本地金额；响应中
对应的字段是 `local_amount`。`settlement_asset` 可选，必须是受支持的
虚拟余额。不填写时，CBPay 使用账户默认资产。

### 请求银行转账报价

```bash
curl -X POST https://api.qbank.cl/platform/v1/quotes \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "bank_transfer",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "idempotency_key": "quote-2026-12-08-a"
  }'
```
### 请求 QR 报价

```bash
curl -X POST https://api.qbank.cl/platform/v1/quotes \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "qr",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "idempotency_key": "quote-2026-12-08-qr"
  }'
```
### 展示确切价格

两种方式返回相同的报价结构：

```json
{
  "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "idempotency_key": "quote-2026-12-08-a",
  "country": "BO",
  "currency": "BOB",
  "method": "bank_transfer",
  "local_amount": "700.00",
  "rate": "6.910000",
  "rate_source": "lot",
  "usdt_amount": "101.302460",
  "fee": "0.300000",
  "total_debit": "101.602460",
  "settlement_asset": "USDT",
  "settlement_amount": "101.602460",
  "settlement_rate": "1",
  "status": "open",
  "expires_at": "2026-12-08T18:03:00Z",
  "created_at": "2026-12-08T18:00:00Z"
}
```

展示 `rate`、`fee`、`total_debit`、`settlement_amount` 和 `expires_at`。
不要从 `GET /v1/rates` 重新计算价格。
## 执行客户接受的价格

执行参数必须与报价完全一致：国家、货币、方式、金额和解析后的结算资产。
报价不会替代 payout 原有的收款人校验和幂等要求。

### 银行转账

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "bank_transfer",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
    "beneficiary": {
      "name": "Maria Lopez",
      "bank_code": "001",
      "account_number": "1234567890"
    },
    "idempotency_key": "payout-2026-12-08-a"
  }'
```

响应是正常的 payout 资源，并保留报价中的价格字段。它还会返回被消耗的
报价 ID `firm_quote_id`。

### QR

扫描 QR 并获得 `provider_reference` 后，使用相同金额和报价确认：

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_reference": "QR-REF-889923",
    "amount": "700.00",
    "currency": "BOB",
    "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
    "description": "QR 午餐付款",
    "idempotency_key": "qr-2026-12-08-a"
  }'
```

QR 响应带有 `method: "qr"` 和报价中的价格字段。
`beneficiary.qr_reference` 标识扫描到的 QR。

> **重要**
不要通过创建或发送第二笔 payout 来重试不明确的金融请求。请使用同一幂等键
读取原 payout；客户端重试时也必须重复使用该键。
## 报价生命周期与历史

| 状态 | 含义 | 操作 |
|---|---|---|
| `open` | 在三分钟 TTL 内且尚未使用。 | 展示报价，并在接受后执行。 |
| `expired` | 已超过 `expires_at`。 | 请求新报价。 |
| `consumed` | 已被 payout 或 QR 确认使用。 | 通过 payout 和 webhook 对账。 |

```bash
curl https://api.qbank.cl/platform/v1/quotes/q_k7m2x9p4v6bdh2s8t0w1z4e6 \
  -H "Authorization: Bearer <token>"

curl "https://api.qbank.cl/platform/v1/quotes?from=2026-12-08&to=2026-12-08&status=consumed&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"
```

报价按账户隔离。其他账户的报价返回 `404`。历史记录用于操作查看；真正的
对账以已执行的 payout 为准。

## Webhook 与对账

当 payout 使用固定报价时，`payout_status_changed` webhook 会包含
`firm_quote_id`：

```json
{
  "payout_id": "8e2a1b0c-9d8e-7f60-5a4b-3c2d1e0f9a8b",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "country": "BO",
  "currency": "BOB",
  "local_amount": "700.00",
  "usdt_amount": "101.302460",
  "total_debit": "101.602460",
  "status": "completed",
  "status_code": "",
  "status_message": "",
  "bank_reference": "00761123456",
  "settlement_asset": "USDT",
  "settlement_amount": "101.602460",
  "firm_quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
  "funds_debited": true,
  "compliance_pending": false,
  "predebit_failure": false,
  "idempotency_key": "payout-2026-12-08-a"
}
```

保存报价、payout 和最终 webhook 的响应。使用 `firm_quote_id` 对账冻结
价格与实际执行。

## 错误与解决方案

请参阅完整的[错误参考](https://docs.cbpayapp.com/zh/errors)。

| HTTP | 代码 | 解决方案 |
|---|---|---|
| 400 | `idempotency_key_required` | 在 body 或 `Idempotency-Key` header 中发送非空键。 |
| 400 | `quote_unsupported` | 只为 BO/BOB 的 `bank_transfer` 或 `qr` 报价；其他通道省略 `quote_id`。 |
| 409 | `quote_mismatch` | 使用完全相同的国家、货币、方式、金额和结算资产，或请求新报价。 |
| 409 | `quote_consumed` | 不要用该报价创建第二笔 payout；先对账原 payout。 |
| 422 | `quote_expired` | 请求新报价，并在 `expires_at` 前执行。 |
| 422 | `too_many_open_quotes` | 执行或等待报价过期；每个账户最多 20 个 open 报价。 |
| 422 | `currency_not_supported` | 使用 `BO`/`BOB`；v1 仅支持该通道。 |
| 400 | `invalid_settlement_asset` | 使用受支持的虚拟结算资产；不支持本地法币结算。 |

## 常见问题

#### 报价有效多久？
  从 `created_at` 起三分钟。以 `expires_at` 为准，过期后请求新报价。
#### 创建报价会锁定资金吗？
  不会，只冻结价格。账户必须预存资金；执行时才会原子验证并扣款。
#### 报价可以使用多次吗？
  不可以。第一次成功执行会以原子方式消耗报价。
#### 实时汇率变化会怎样？
  只要参数匹配，payout 仍使用冻结的汇率和金额。
#### 固定报价支持 on-ramp 吗？
  不支持。v1 不包含异步 on-ramp；入账时才确定其汇率。
#### 可以用于法币转账吗？
  不可以。`POST /v1/banking/fiat-transfers` 拒绝 `quote_id`，因为该结算是
  1:1，没有需要冻结的汇率。
