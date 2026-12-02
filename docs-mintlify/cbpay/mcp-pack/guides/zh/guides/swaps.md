---
title: "兑换"
description: "在你的 USD、USDT、USDC、BTC、GOLD、SILVER 和 PLATINUM 余额之间即时兑换，可提前询价并按当下的执行汇率成交"
slug: zh/guides/swaps
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/swaps
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

> **重要**
**破坏性变更 — 2026-11-13。** BOB、MXN、ARS 和 CLP 余额以及 `BANK_*` 镜像仅属于 Banking。平台 payout、swap、内部转账、银行卡、checkout、POS 和手续费拒绝法币结算并返回 HTTP `400`。已有账户保留明确设置的 `USDT` 默认值；新账户使用 `USD` 作为主余额。法币操作请使用 Banking。
**兑换（Swaps）**在你的七种资产 — `USD`、`USDT`、`USDC`、`BTC`、`GOLD`、`SILVER` 和 `PLATINUM` — 之间**同步、即时**地转换余额，资金始终不离开你的账户。任意币对均可（包括 `BTC` ↔ `GOLD` 直接兑换，以及 `USD` ↔ `USDT` 精确 1:1）；本地法币（`BOB`、`MXN`、`ARS`）暂不支持兑换（`invalid_pair`）。你在报价中看到的汇率就是执行汇率：转换费用**已包含在汇率中**，不会作为额外的扣款；响应会显示每一边的费用和有效总额。

```mermaid
flowchart LR
    quote["GET /v1/swaps/quote<br/>（指示性，免费）"] --> swapNode["POST /v1/swaps<br/>（当下汇率）"]
    swapNode -->|"账本内原子操作"| balances["BTC 余额减少<br/>GOLD 余额增加"]
    swapNode --> history["GET /v1/swaps<br/>（历史 + 详情）"]
```

## 1. 询价（可选，免费）

```bash
curl "https://api.qbank.cl/platform/v1/swaps/quote?from_asset=USDT&to_asset=BTC&amount=1000" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "from_asset": "USDT",
  "to_asset": "BTC",
  "from_amount": "1000.000000",
  "to_amount": "0.01568419",
  "rate": "0.00001568",
  "fees": [
    {"leg": "from", "asset": "USDT", "percent": "0.20"},
    {"leg": "to", "asset": "BTC", "percent": "0.15"}
  ],
  "fee_total_pct": "0.3500",
  "fee_note": "included_in_rate",
  "indicative": true
}
```

报价是**指示性的**：兑换按 `POST` 时刻的汇率执行（BTC 和 GOLD 价格会波动）。稳定币币对（`USDT` ↔ `USDC`）保持稳定。门户的 Convert 页面会在每个资产旁显示费用和总额；`fee_note: included_in_rate` 表示不会再额外扣款。

## 2. 执行兑换

```bash USDT → BTC
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "USDT",
    "to_asset": "BTC",
    "amount": "1000",
    "idempotency_key": "swap-2026-07-10-a"
  }'
```

```bash BTC → GOLD (direct)
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "BTC",
    "to_asset": "GOLD",
    "amount": "0.01",
    "idempotency_key": "swap-2026-07-10-b"
  }'
```

```bash USDT → USDC
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "USDT",
    "to_asset": "USDC",
    "amount": "500",
    "idempotency_key": "swap-2026-07-10-c"
  }'
```

`amount` 以**源**货币（`from_asset`）计，最多可使用该币种的小数位数（USDT/USDC/GOLD/SILVER/PLATINUM 为 6 位，BTC 为 8 位）。

`201` 响应 — 兑换是同步的，你的余额即时变动：

```json
{
  "swap_id": "8a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "from_asset": "USDT",
  "to_asset": "BTC",
  "from_amount": "1000.000000",
  "to_amount": "0.01568419",
  "rate": "0.00001568",
  "fees": [
    {"leg": "from", "asset": "USDT", "percent": "0.20"},
    {"leg": "to", "asset": "BTC", "percent": "0.15"}
  ],
  "fee_total_pct": "0.3500",
  "fee_note": "included_in_rate",
  "status": "completed",
  "idempotency_key": "swap-2026-07-10-a",
  "created_at": "2026-07-10T15:00:00Z"
}
```

使用相同的 `idempotency_key` 重放 → 返回 `200`、原始兑换记录及 `idempotency_hit: true` — **绝不重复执行**。

## 3. 查询与历史

```bash
# History with pagination, dates and currency filter (matches both legs)
curl "https://api.qbank.cl/platform/v1/swaps?from=2026-07-01&to=2026-07-10&asset=BTC&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"

# Detail
curl https://api.qbank.cl/platform/v1/swaps/{swap_id} \
  -H "Authorization: Bearer <token>"
```

在你的流水（`GET /v1/movements`）和[对账单](https://docs.cbpayapp.com/zh/guides/statement)中，兑换以源货币的 `swap_out` 和目标货币的 `swap_in` 显示，各自在自己的分区中对账。

## 规则与限额

### 波动性资产限额

BTC、GOLD、SILVER 和 PLATINUM 使用每个账户独立的限额池：

| 限额 | 数值 | 窗口 |
|---|---:|---|
| 单笔操作 | 等值 100,000 USDT | 每笔涉及波动性资产的 swap |
| 滚动交易量 | 等值 500,000 USDT | 每个账户 24 小时 |

该限额独立于 payout/卡片池；后者仍保留单笔 10,000 USDT、24 小时滚动
50,000 USDT 的池。检查使用操作的实际 USDT 等值金额。例如，正好
100,000 USDT 的 swap 在单笔限额内；100,000.01 USDT 会返回
`422 settlement_limit_exceeded`。`GET /v1/settlement` 会显示账户限额。

- **同一账户**：资金始终不离开你的账户 — 只是更换币种。因此不需要 OTP。
- `USDT`、`USDC`、`BTC` 和 `GOLD` 之间的**任意币对**（源 ≠ 目标）。
- **按当下的执行汇率**：BTC 和 GOLD 使用实时执行价格；如果价格不可用或已过期，兑换会被拒绝并返回 `503 pricing_unavailable`（绝不按旧价格执行）。
- **波动性货币限额**（BTC/GOLD/SILVER/PLATINUM，swaps 独立池：单笔 100,000 USDT、每账户 24 小时滚动 500,000 USDT；出款和银行卡消费保留独立的 10,000 / 50,000 池）：`GET /v1/settlement` 可查看你的限额。USDT ↔ USDC 没有限额。
- 需要你已通过的[身份核验](https://docs.cbpayapp.com/zh/guides/kyc-overview)且已启用 `swaps` 服务。

### BTC 价格保护

对于金额达到 1,000 USD 的 BTC swap，CBPay 会在执行前将参考价格与当前
市场订单簿比较。市场报价使用该 swap 的实际 BTC 数量，而不是固定的小样本。
因此大额操作也能得到有代表性的保护，同时保留 1% 的偏离阈值。偏差超过配置阈值时返回 `422 guard_diverged`；请等待
价格收敛或拆分操作，并使用相同的 `idempotency_key` 重试。市场数据暂时
不可用时，swap 可能在产生运营告警的情况下继续执行，同时仍保留执行价格
保护。此保护不适用于 checkout/payin 内部转换或 OTC 流程。

## 错误

| HTTP | `error` | 原因 | 解决方案 |
|---|---|---|---|
| 400 | `invalid_asset` | 货币不在 USDT/USDC/BTC/GOLD/SILVER/PLATINUM 之内 | 检查 `from_asset`/`to_asset` |
| 400 | `invalid_pair` | 源货币与目标货币相同 | 选择不同的货币 |
| 400 | `invalid_amount` | 金额无效或小数位过多 | 遵守源货币的小数位数 |
| 400 | `amount_too_small` | 金额不足目标货币的最小单位 | 提高金额 |
| 400 | `swap_asset_disabled` | 你所在组织禁用了其中一种货币 | 联系你的运营方 |
| 400 | `idempotency_key_required` | 缺少幂等键 | 在请求体或请求头中发送 |
| 402 | `insufficient_funds` | 源货币余额不足 | 充值或降低金额 |
| 403 | `verification_required` / `service_disabled` | 账户未核验或服务已关闭 | 完成入驻流程 / 联系你的运营方 |
| 422 | `settlement_limit_exceeded` | 兑换超过波动性货币的单笔操作上限 | 拆分操作 |
| 422 | `settlement_daily_limit_exceeded` | 你超过了波动性货币的 24 小时交易量 | 稍后重试 |
| 422 | `guard_diverged` | BTC 参考价格超过交易前偏差上限 | 等待价格收敛或拆分操作，并使用相同幂等键重试 |
| 503 | `pricing_unavailable` | 执行价格不可用或已过期 | 几分钟后重试 |

## 常见问题

#### 在哪里可以看到转换费用？
Convert 页面会显示每一边的费用和有效的 `fee_total_pct`。报价和
兑换响应中的 `fees` 包含相同信息；`fee_note` 为 `included_in_rate`。
#### 为什么汇率包含转换费用？
报价汇率是你账户的**执行**汇率：它包含了提供即时、有保障兑换的成本（即时流动性、无滑点、无需资金离开账户）。与出款和入款汇率的理念相同：报价就是你实际收到的金额，事后没有任何意外费用。
#### 为什么费用分成两边？
兑换会对你交出的资产和收到的资产分别应用已配置的 spread。
`fee_total_pct` 是该币对的有效合计，仅用于说明，不会产生第二笔账本扣款。
#### 报价有保障吗？
没有 — 它是指示性的。BTC 和 GOLD 价格会波动，因此执行时使用 POST 时刻的价格。稳定币之间（USDT ↔ USDC）差异可忽略不计。最终数额以兑换响应中的 `to_amount` 为准（已入账）。
#### 我可以撤销一笔兑换吗？
无法撤销：已执行的兑换是最终的（你的余额已经变动）。你可以随时按当时的汇率换回来。
#### 波动性资产的限额是多少？
BTC、GOLD、SILVER 和 PLATINUM 每笔等值 100,000 USDT、每账户 24 小时
滚动等值 500,000 USDT。Payout 和卡片消费使用独立的 10,000 / 50,000 USDT
池。检查按操作的实际金额计算。
#### 为什么我当天的第一笔 BTC→GOLD 兑换就因限额被拒绝？
Swaps 拥有独立的 24 小时池（每账户 500,000 USDT），与出款和银行卡消费分开 — 只有其他 swaps 才可能将其用满。请查看错误码：`settlement_limit_exceeded` 表示本次操作单独超过 100,000 USDT；`settlement_daily_limit_exceeded` 表示过去 24 小时内的 swaps 超过 500,000 USDT。注意反向并不对称：出款/卡片池仍会计入 swap 交易量，因此大量兑换可能导致之后 24 小时内的出款被拒。通过 `GET /v1/settlement` 查看你的上限。
#### 持有 GOLD 或 BTC 余额有什么好处？
GOLD 代表足金克数，BTC 代表比特币：在不离开生态系统的情况下获得价格敞口。你可以直接用这些余额支付出款、手续费和银行卡消费（多资产结算），并随时换回 USDT/USDC。
## USD 作为主账本资产

账户的 `settlement_asset` 与 `payin_settlement_asset` 默认值为 `USD`，可随时用
`PUT /v1/settlement` 更改；进行中的操作不会重新报价。

USD 账本金额使用美分（两位小数）。直接入账、扣账、费用以及支持 USD
资产字段的 payout、checkout、POS 和卡片流程使用 USD。USD 与 USDT 之间
的 swap 按 1:1 计价，不使用 FX 预言机。法币余额和 money-out 操作现在属于 [Banking](https://docs.cbpayapp.com/zh/guides/banking)；平台旧法币账本行为仅保留为历史参考。

USD 主账户的 payin 直接入账时，响应包含 `credit_asset: USD` 以及以美分
表示的 fiat 入账金额；`usdt_credited` 仍用于 USD 等值报表。争议 hold
跟随实际入账资产：USD 入账使用 `hold_asset: USD`。`disputed` 与 `held` 使用 hold 资产的单位；
`disputed_usdt` 与 `held_usdt` 是归一化后的等值字段。

swap 可能有内部后台对冲流程。这不会改变 `POST /v1/swaps` 的请求、
响应、执行汇率或账户 ledger 合同。

## Checkout 和 ledger 的汇率参考

相同的汇率语义也用于 swap 之外：checkout 在付款前返回 `due_rate`、`rate_pair` 和包含费用的字段，`GET /v1/movements` 在执行后记录 `executed_rate`、`rate_pair` 和 `rate_source`。报价是 indicative；已完成 swap 的响应或 movement 才是历史执行记录。
