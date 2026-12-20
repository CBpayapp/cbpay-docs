---
title: "内部转账"
description: "在 CBPay 账户之间转移 USDT、USDC、BTC 或 GOLD，免费且即时"
slug: zh/guides/transfers
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/transfers
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

> **重要**
**破坏性变更 — 2026-11-13。** BOB、MXN、ARS 和 CLP 余额以及 `BANK_*` 镜像仅属于 Banking。平台 payout、swap、内部转账、银行卡、checkout、POS 和手续费拒绝法币结算并返回 HTTP `400`。已有账户保留明确设置的 `USDT` 默认值；新账户使用 `USD` 作为主余额。法币操作请使用 Banking。
内部转账在两个 **CBPay 账户**之间转移余额，在账本中原子完成且**始终免费** — 资金从不离开生态系统。它支持七种平台结算余额（`USD`、`USDT`、`USDC`、`BTC`、`GOLD`、`SILVER`、`PLATINUM`），并且始终**在同一资产余额之间**进行：你发送的 `asset` 就是目标账户收到的 `asset`，没有任何兑换。

```mermaid
sequenceDiagram
    participant A as 源账户
    participant CB as CBPay（账本）
    participant B as 目标账户
    A->>CB: POST /v1/transfers (idempotency_key)
    CB->>CB: 原子流水：<br/>transfer_out (A) + transfer_in (B)
    CB-->>A: 201 completed（同步）
    CB-->>B: Webhook transfer_received
```

它适用于**任意账户组合**：

| 从 | 到 | 手续费 |
|---|---|---|
| 个人 | 个人 | 0 |
| 个人 | 企业 | 0 |
| 企业 | 个人 | 0 |
| 企业 | 企业 | 0 |

## 创建转账

目标账户可通过 `to_account_id`、`to_email`、**`to_phone`**（已验证的手机号）或 **`to_contact_id`**（你通讯录中的[联系人](https://docs.cbpayapp.com/zh/guides/contacts)）来标识：

```bash By phone (verified)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_phone": "+56987654321",
    "amount": "25.000000",
    "description": "Lunch",
    "idempotency_key": "lunch-2026-07-10-a"
  }'
```

```bash By contact
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_contact_id": "3f8a1b2c-…",
    "amount": "10.000000",
    "idempotency_key": "t-991"
  }'
```

```bash By email (person → person)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "carlos@example.com",
    "amount": "25.000000",
    "description": "Expense split",
    "idempotency_key": "split-2026-07-06-a"
  }'
```

```bash By account_id (person → company)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_account_id": "ae8cf540-22a9-414d-82cc-8ac04732be4f",
    "amount": "120.500000",
    "description": "Monthly service payment",
    "idempotency_key": "serv-2026-07-a"
  }'
```

```bash Company → person (payroll)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <company token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "employee@example.com",
    "amount": "850.000000",
    "description": "July salary",
    "idempotency_key": "payroll-2026-07-emp01"
  }'
```

```bash In another currency (GOLD, grams of gold)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "carlos@example.com",
    "asset": "GOLD",
    "amount": "2.500000",
    "description": "Gold gift",
    "idempotency_key": "gold-2026-07-09-a"
  }'
```

对于任何组合（个人或企业、任一方向），请求结构完全相同 — 只有调用凭据不同。`asset` 为可选，默认使用**发送方的 settlement 资产**（`USD` 为主资产）；它接受七种平台结算资产（`USD`、`USDT`、`USDC`、`BTC`、`GOLD`、`SILVER`、`PLATINUM`），目标账户会**收到同一资产**。法币余额和法币转账请使用 [Banking](https://docs.cbpayapp.com/zh/guides/banking)，而不是此平台接口。

响应 `201` — 转账是**同步且即时**的：

```json
{
  "transfer_id": "77b1…",
  "from_account_id": "…",
  "to_account_id": "…",
  "asset": "USDT",
  "amount": "25.000000",
  "description": "Expense split",
  "status": "completed",
  "created_at": "2026-07-06T20:10:00Z"
}
```

使用相同的 `idempotency_key` 重试 — `200` 返回原始转账。
重试会返回带有 `idempotency_hit: true` 的原始响应，不会再次检查余额或
收款人。收款链接保留自己的校验错误（`already_paid`、
`checkout_expired`、`checkout_amount_mismatch`、`idempotency_conflict`）。
普通转账的顺序是幂等重试、可用余额、滥用预算，最后才解析收款人。因此
`402 insufficient_funds` 会先于收款人错误、`self_transfer`、
`contact_not_linked`、`invalid_phone` 和 `recipient_required` 评估。

在短时间内出现多个无法解析的收款人后，API 返回 `429 too_many_attempts`
和以秒为单位的 `Retry-After` 响应头。再次尝试前请遵守该响应头。幂等
重试和收款链接支付不受此未解析收款人限制。

```json
{
  "transfer_id": "77b1…",
  "amount": "25.000000",
  "status": "completed",
  "idempotency_hit": true
}
```

收款方可通过 `transfer_received` webhook 收到通知，双方都会在各自的历史记录中看到这笔流水（`transfer_out` / `transfer_in`）。

> **注**
每笔转账都会自动将收款人保存为[联系人](https://docs.cbpayapp.com/zh/guides/contacts)（发送 `"save_contact": false` 可跳过）。出于安全考虑，`to_phone` 只解析手机号经过 **OTP 验证**的账户。如果通过任何支持的标识符（邮箱、别名、QR、手机号或账户 ID）都无法解析目标，包括手机号有多个匹配账户或账户无法收款，API 都返回 `404 recipient_not_found`，消息为 `recipient not found or unable to receive transfers`。
## 查询转账

列出你账户的转账记录（发出和收到），支持分页和日期筛选：

```bash
curl "https://api.qbank.cl/platform/v1/transfers?from=2026-07-01&to=2026-07-07&page_size=50" \
  -H "Authorization: Bearer <token>"
```

或按 ID 获取单笔（仅交易双方可见）：

```bash
curl https://api.qbank.cl/platform/v1/transfers/77b1… \
  -H "Authorization: Bearer <token>"
```

每一行都携带从你的视角出发的 `direction`（`sent` 或 `received`）。

## 规则

- 仅限**活跃**的 CBPay 账户之间；系统内部账户不能接收。
- 双方始终为**同一币种**：余额之间没有兑换（`USDT`→`USDT`、`GOLD`→`GOLD`……）。
- 不能给自己转账（`400 self_transfer`）。
- 需要 `idempotency_key`（请求体或 `Idempotency-Key` 请求头）；重放返回 `200` 及 `idempotency_hit: true`。
- `amount` 最多接受该币种的小数位数：`USD` 为 2 位，`USDT`/`USDC`/`GOLD`/`SILVER`/`PLATINUM` 为 6 位，`BTC` 为 8 位。

## 错误

| HTTP | `error` | 原因 |
|---|---|---|
| 400 | `recipient_required` | 缺少 `to_account_id`、`to_email`、`to_phone` 和 `to_contact_id` |
| 400 | `invalid_amount` | 金额无效、小数位过多或不支持的 `asset` |
| 400 | `invalid_phone` | `to_phone` 无法规范化为 E.164 格式 |
| 400 | `self_transfer` | 源账户与目标账户相同 |
| 402 | `insufficient_funds` | 该币种可用余额不足 |
| 404 | `recipient_not_found` | 无法通过邮箱、别名、QR、手机号或账户 ID 解析目标；也包括手机号有多个匹配账户及账户无法收款的情况 |
| 422 | `contact_not_linked` | 该联系人未关联 CBPay 账户 |
| 429 | `too_many_attempts` | 短时间内出现多个无法解析的收款人；请等待 `Retry-After` 指定的秒数后再试 |
| 429 | `rate_limited` | 一分钟内超过 60 次请求或一小时内超过 600 次，或你有过多转账同时在查找收款方。等待 `Retry-After` 后使用相同的 `idempotency_key` 重试 |

### 请求频率限制与校验顺序

`POST /v1/transfers` 每个账户每分钟最多接受 **60 次请求，每小时最多 600 次**。超过后返回 `429 rate_limited`，并带有 `Retry-After` 响应头；等待相应秒数后使用相同的 `idempotency_key` 重试。所有接口的限制见[错误 → 请求频率限制](https://docs.cbpayapp.com/zh/errors#请求频率限制429)。

对于普通转账（不是支付收款链接的转账），校验按以下顺序进行，因此在最后一步之前，响应不取决于收款方是否存在：

1. **重放。** 已使用过的 `idempotency_key` 返回原始转账（`200`，`idempotency_hit: true`）。
2. **余额。** 余额不足时返回 `402 insufficient_funds`。
3. **你的限额。** 金额超出你的最低、最高或速度限额时返回 `422`（`amount_below_minimum`、`amount_above_maximum` 或 `velocity_limit_exceeded`）。
4. **收款方。** 之后才查找收款方；任何无法解析的收款方都返回 `404 recipient_not_found`。

如果你有很多转账同时在查找收款方，API 返回 `429 rate_limited`，`Retry-After: 1`，消息为 `too many transfers in progress for this account; retry in a moment`。请立即使用相同的 `idempotency_key` 重试。

## 常见问题

#### 内部转账有费用吗？
没有 —— 你组织内账户之间的转账免费且即时。
#### 可以在不同资产之间转账吗？
不可以 —— 两端移动的是**同一**资产（USDT 对 USDT、USDC 对 USDC……）。
要更换资产，请先用[兑换](https://docs.cbpayapp.com/zh/guides/swaps)转换。
#### 转账可以撤销吗？
不可以 —— 转账即时且不可逆。如果转错了账户，请与对方协调退回。
#### 按手机号发送是如何运作的？
`to_phone` 只解析你组织内**已验证**的手机号。未验证或未知的号码返回
未验证、未知或有多个匹配账户的号码都返回 `404 recipient_not_found`。
如果知道目标，请改用 `to_alias` 或账户 ID。
#### to_alias 和 to_qr_token 是什么？
替代收款方式：账户的不可变别名和其个人资料 QR 令牌
（`GET /v1/me/qr`）。全部只在你的组织内解析。
#### checkout_token 有什么用？
通过内部转账结算一个[收款链接](https://docs.cbpayapp.com/zh/guides/checkout)：目标被强制为链接
所属账户，金额必须覆盖报价应付额（否则 `checkout_amount_mismatch`，
422）。
出金限额错误见公开错误参考。

## 保存转账联系人时的隐私

启用 `save_contact`（默认值）时，保存的联系人包含收款人的可见名称和
链接账户。只有在本次请求中使用同一个值识别收款人时，才包含 `email` 或
`phone`：`to_email`、`to_phone`，或一个自身有电话号码且没有账户链接的
`to_contact_id`。使用账户 ID、别名、二维码、已链接联系人或收款链接识别
时，不会把收款人的邮箱或电话复制到联系人。联系人仍可通过
`to_contact_id` 使用。

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "phone": "+56900000000",
  "cbpay_account_id": "389d34a3-6c61-4782-b822-95ac173068dc",
  "source": "transfer"
}
```

因此 `GET /v1/contacts`、`GET /v1/contacts/{contactID}` 和
`GET /v1/me/search` 返回的转账联系人可能没有 `email` 或 `phone`。按名称
搜索或使用其 `to_contact_id`；用收款账户的邮箱或电话搜索不会找到该联系人。
规则生效前由转账创建的联系人保留名称和账户链接，但不再显示收款人的
邮箱或电话。
