---
title: "费用"
description: "各项服务如何收费以及在哪里查看您的条款"
slug: zh/concepts/fees
lang: zh
source_url: https://docs.cbpayapp.com/zh/concepts/fees
---
> **受众**
需要了解 CBPay 每项服务如何收费以及每个费用界面位置的集成方。
费用由 CBPay 按**服务、国家和用途**配置。百分比和固定费用行以 **USD**
为规范货币；固定部分以 USD 分存储，并以 USD 十进制金额返回。对于这些
服务，新配置使用 USDT 或 USDC 会返回 `400 invalid_asset`。价差仍保留
自己的资产维度。

请参阅[费用感知结算与余额不足](https://docs.cbpayapp.com/zh/guides/fee-aware-settlement)，了解
standalone 顺序、payout 全额扣款以及带 `details` 的 402。

## 出款与收款如何收费

外汇定价体现在**您的汇率**中：您在 `GET /v1/rates` 看到的汇率就是
您的汇率，也正是执行时所使用的汇率 — 没有额外的百分比。每个国家
都包含两个方向：

- `rate` — 您的**出款**（付款分发）汇率。如果您分发等值 100 USD
  的金额，将从账户默认余额扣除等值金额和固定费用（若您的账户配置了该费用）。
- `payin_rate` — 您的**收款**（法币收款/入金）汇率。入账金额为按该
  汇率换算的本地金额，**减去固定费用**（若您的账户配置了该费用）。

```
payout:  default_balance_equivalent = local_amount / rate
         total_debit   = default_balance_equivalent + fixed_amount
payin:   usdt_gross    = local_amount / payin_rate
         usdt_credited = usdt_gross − fixed_amount
```

收款人收到的金额（出款）或您获得的入账金额（收款）取决于您账户在
该国家的汇率。入账资产可以是账户默认资产。报价即收费，始终如此。

## 收取固定或百分比费用的服务

| 服务 | 收费方式 | 收费时点 |
|---|---|---|
| `payout` | 每笔固定费用（外汇定价已包含在您的汇率中） | 创建出款时（包含在 `total_debit` 中） |
| `payin` | 每笔固定费用（外汇定价已包含在您的 `payin_rate` 中） | 入账时（您收到 `usdt_gross − fee`） |
| `payin_card` | 按收款金额的 `%` + 固定费用，可按处理币种设置不同的 `%`（例如 BOB 与 USD）。若您的账户未配置该服务，则适用通用的 `payin` 费用。可配置结算延迟（见[银行卡收款结算延迟](#银行卡收款结算延迟)） | 银行卡支付的收款入账时（`method: "card"` 直接收款、用卡支付的收款链接或订阅扣款）；配置了延迟时，在到达预定时间时入账 |
| `funding` | 按充值金额的 `%` + 固定费用 | 链上充值入账时 |
| `withdrawal` | 按提现金额的 `%` + 固定费用 | 创建时（包含在 `total_debit` 中） |
| `wallet_creation` | 每个钱包固定费用 | 每次创建钱包时（个人：每条网络 1 个；企业：不限）。查询已有钱包始终免费 |
| `wallet_import` | 每次导入固定费用 | 将外部钱包导入为[隔离钱包](https://docs.cbpayapp.com/zh/guides/segregated-wallets)时（`POST /v1/segregated-wallets/import`） |
| `wallet_export` | 每次导出固定费用 | 导出隔离钱包私钥时（`POST /v1/segregated-wallets/{id}/export`） |
| `wallet_send` | 每次发送固定费用 | 从隔离钱包发起链上转账时（`POST /v1/segregated-wallets/{id}/sends`）；网络 gas 由客户承担 |
| `compliance_person` | 每次调用固定费用 | 对个人进行 AML/CFT 筛查时（`POST /v1/aml/screenings`） |
| `compliance_company` | 每次调用固定费用 | 对企业进行 AML/CFT 筛查时 |
| `compliance_rescreen` | 每次调用固定费用 | 重新执行 AML/CFT 筛查时 |
| `compliance_monitoring` | 每次启用固定费用 | 启用持续 AML/CFT 监控时（停用免费） |
| `kyc_verification` | 每次验证固定费用 | 为第三方创建 KYC 链接或提交时（[身份验证](https://docs.cbpayapp.com/zh/guides/kyc-overview)）；您自己的开户验证免费 |
| `kyb_verification` | 每次验证固定费用 | 为第三方创建 KYB 链接或提交时 |
| `address_screening` | 每次扫描固定费用 | 评估区块链地址风险时（[钱包筛查](https://docs.cbpayapp.com/zh/guides/screenings)）；自动的提现/充值防护免费 |
| `banking_customer` | 每个档案固定费用 | 创建您的银行档案时（[银行服务](https://docs.cbpayapp.com/zh/guides/banking)） |
| `banking_account` | 每个账户固定费用 | 开立每个银行账户时 |
| `banking_deposit` | 按存款金额的 `%` + 固定费用，以操作币种计收，上限为存款金额 | 入账银行存款贷记时（见[按通道计收的银行费用](#按通道计收的银行费用)） |
| `banking_transfer_ach` | 按金额的 `%` + 固定费用，以操作币种计收 | 发出 ACH 转账时 |
| `banking_transfer_swift` | 按金额的 `%` + 固定费用，以操作币种计收 | 发出 SWIFT 转账时 |
| `banking_transfer_wire` | 按金额的 `%` + 固定费用，以操作币种计收 | 发出 wire（Fedwire）转账时 |
| `banking_transfer_sepa` | 按金额的 `%` + 固定费用，以操作币种计收 | 发出 SEPA 转账时 |
| `banking_operation` | 每笔付款固定费用 — 旧版兜底，仅当通道没有专属配置时收取 | 发送每笔银行付款时（用 `prepare` 报价免费） |
| `card_creation_virtual` | 每张卡固定费用 | 发行虚拟卡时（[卡片](https://docs.cbpayapp.com/zh/guides/cards)） |
| `card_creation_physical` | 每张卡固定费用 | 发行实体卡时 |
| `card_monthly` | 每月固定费用 | 每张有效卡的月费（无余额时卡片将被冻结 — 不产生欠款） |
| `card_cancellation` | 每张卡固定费用 | 注销卡片时 |
| `card_purchase_virtual` | 按消费美元金额的 `%` + 固定费用 | 每笔虚拟卡消费（授权时预估，清算时确定；冲正按比例退还） |
| `card_purchase_physical` | 按消费美元金额的 `%` + 固定费用 | 每笔实体卡消费（周期与虚拟卡相同） |
| `risk_report_person` | 每份报告固定费用 | 购买个人 Qscore 信用报告时([Qscore](https://docs.cbpayapp.com/zh/guides/qscore));报告失败时自动退款(`risk_report_refund`) |
| `risk_report_company` | 每份报告固定费用 | 购买企业 Qscore 信用报告时 |

对于按 `%` 收费的服务，公式为
`fee = ceil(amount × percent / 100) + fixed_amount`（向上取整到
微 USDT）。

> **注**
独立的固定收费（合规、KYC/KYB 验证、钱包创建与银行服务）在上游操作
失败时会自动退款
（`compliance_refund` / `verification_fee_refund` / `wallet_creation_refund`
/ `wallet_service_refund` / `banking_fee_refund`）。
## 银行卡收款结算延迟

银行卡收款可配置**结算延迟**（`settlement_hours`，整数小时数；`0` =
无延迟 — 默认值）。配置延迟后，已确认的银行卡收款会**立即确认该收款**：
状态变为 `credited`，`payin_credited` webhook 立即发出，用卡支付的
收银台链接随即关闭为已支付。等待的是**余额**：它在结算执行时进入您的
账本 —— 到达 `settle_at` 时（后台任务每分钟结算一次到期收款），或
机构管理员在面板中手动提前释放时。

该延迟适用于**所有以银行卡支付的收款**：直接 `method: "card"` 收款、
以卡支付的[收银台链接](https://docs.cbpayapp.com/zh/guides/checkout)以及以卡支付的
[POS 收款](https://docs.cbpayapp.com/zh/guides/qr-pos)都遵循相同的 `settle_at` 规则（包括自身
费用覆盖将 `settlement_hours` 设为 `0` 的账户——其银行卡收银台收款
也会立即入账）。通过任何其他通道（QR、加密货币、CBPay 应用、fintoc）
支付的收银台或 POS 收款仍立即入账，与以往相同。

余额待结算期间，收款响应（创建、查询和列表）携带 `settle_at`
（RFC 3339）和 `settlement_pending: true`；余额到账后则携带
`settled_at`。在付款确认时还会仅发出一次 `payin_settlement_scheduled`
webhook（幂等），携带 `status: "credited"`、计划的入账金额和
`settle_at`，便于您的集成区分"已付款、余额已排期"与"已付款、余额
已可用"。

```json
{
  "id": "pay_…",
  "status": "credited",
  "settle_at": "2026-08-10T15:04:05Z",
  "settlement_pending": true
}
```

`settle_at = created_at + settlement_hours` — 延迟从收款创建时开始计算
（≈ 处理商确认扣款时）。审批或分配时已超过期限的收款会立即结算（无
`settlement_pending`）。自动换汇（如已配置）在余额结算时执行，而非
在此之前。

> **重要**
结算仍待处理的收款**无法退款**：退款会借记您的余额，而这笔资金尚未
释放，因此请求将以 `422 settlement_pending` 被拒。请等待 `settle_at`
到期，或先请机构管理员手动释放结算 —— 之后退款即可正常进行。
> **注**
结算延迟由 CBPay 在您账户的 `payin_card` 费用中配置。您的确认信号不变
—— `payin_settlement_scheduled` 和 `payin_credited` 都在付款时送达；
只有余额的可用性等待 `settle_at`。
## 按通道计收的银行费用

银行业务收取**以操作币种计收的交易型费用**（即操作所动的
`BANK_USD` / `BANK_EUR` 余额）：

- **存款**（`banking_deposit`）：在入账的存款贷记时收取，上限为存
  款金额（`min(fee, amount)`）— 小额存款永远不会导致负余额。
- **转账**（`banking_transfer_ach`、`banking_transfer_swift`、
  `banking_transfer_wire`、`banking_transfer_sepa`）：在**发出时**收
  取；您的可用余额必须以操作币种覆盖 `金额 + 费用`，否则请求将以
  `402 insufficient_funds` 被拒。若转账随后被最终拒绝，费用将退还。
- **兜底**：没有专属配置（账户级和默认级都没有）的通道使用默认的
  `banking_operation` 固定费用（以 USD 规范配置，通过 standalone 扣款
  顺序收取）。配置为 `0%` + `0` 固定费用的通道为**明确免费** — 不会落入兜底。

当收取通道费用时，调度响应会暴露 `banking_fee` 和 `banking_fee_asset`（收取的金额及其 `BANK_*` 货币），因此每笔费用都可归属到其通道。

## 内部转账：始终免费

CBPay 账户之间的转账（`POST /v1/transfers`）**不收取任何费用**，
无论何种组合：个人↔个人、个人↔企业或企业↔企业。资金在生态系统
内部流转。

## 您的汇率

`GET /v1/rates` 返回**您账户自己的汇率**（按国家划分）— 与您操作
执行时使用的汇率完全一致，没有意外：出款使用 `rate`，收款使用
`payin_rate`（`local_amount / rate = USD 等值金额`；入账资产可以是账户默认资产）。

## 查看您的条款

`GET /v1/rates` 在返回您的汇率的同时，也返回当前应用于您账户的
费用配置：

```json
{
  "base": "USD",
  "rates": { "chile": { "currency": "CLP", "rate": "950.25", "payin_rate": "955.10" } },
  "asset_prices": {
    "USDT": { "currency": "USD", "unit": "usdt", "price": "1" },
    "USDC": { "currency": "USD", "unit": "usdc", "price": "1" },
    "BTC": { "currency": "USD", "unit": "btc", "price": "109853.24" },
    "GOLD": { "currency": "USD", "unit": "gram", "price": "107.5341" }
  },
  "fees": [
    {
      "service": "payout",
      "country": "CL",
      "asset": "USDT",
      "percent": "0",
      "fixed_amount": "0.30"
    }
  ]
}
```

`asset_prices` 是每个虚拟余额的 USD **参考**价格（用于在界面上估值）—
它不涉及任何换算，也不包含点差。响应中还包含一个 `settlement`
区块，提供当您用 USDT 之外的余额支付操作时每个资产的**有效价格**
（[资金模型](https://docs.cbpayapp.com/zh/concepts/money-model#选择用哪个余额付款)）：该价格
已包含换算差价，所见即所得。

实际收取的费用始终在每笔操作的响应中明确显示（`fee` 字段），
并记录在账本中。

## 完整示例

一笔等值 100 USDT 的出款，`fixed_amount: "0.30"`：

```
usdt_amount = 100 USDT           (local_amount / rate)
fee         = 0.30 USDT          (fixed)
total_debit = 100.30 USDT
```

收款人收到您指定的全部本地金额；您被扣除按您的汇率换算的等值金额
加上固定费用。

一笔等值 100 USDT 的收款，`fixed_amount: "0.30"`：

```
usdt_gross    = 100 USDT         (local_amount / payin_rate)
fee           = 0.30 USDT        (fixed)
usdt_credited = 99.70 USDT
```

付款人支付您指定的确切本地金额；您获得按您的 `payin_rate` 换算的
等值金额减去固定费用。

## 欺诈与身份评分

| `risk_fraud_score` | 每份欺诈与身份报告的固定费用；生成失败会退款 |

## RWA 版税代币

| `rwa_subscription` | 按认购 USDT 收取百分比+固定费用（额外收取，按净额计算代币） |
| `rwa_distribution` | 按每笔记入 USDT 分红收取百分比+固定费用（不超过份额） |
| `rwa_bridge` | 每次链上桥接的固定费用（锁定+铸造，或销毁+解锁）*(F2 —— 桥接流程待开发)* |
| `rwa_secondary` | 每次内部二级成交按受让方总额的百分比+固定费用（不超过总额） |

## EUR banking fee services

The following service identifiers are present in the product configuration:

| Service | Scope |
|---|---|
| `banking_funding` | Funding through an EUR virtual IBAN; charged only when configured |
| `banking_return` | 每次成功对账后收取银行退回或召回费用；按操作幂等 |
| `banking_monthly` | 具有活跃 banking 档案的账户月费；每日 worker 按 `YYYY-MM` 周期收取一次固定费用 |
| `banking_transfer_sepa_instant` | SEPA Instant transfer; charged only when configured |
| `banking_transfer_fps` | 英国 Faster Payments 出账转账；仅在配置后收取 |
| `banking_virtual_iban` | Virtual IBAN lifecycle service; charged only when configured |

Amounts, payer, settlement timing and provider onboarding terms remain
configuration-dependent. No fee is implied when the organization has no
matching configuration.

## 常见问题

#### 我在何处配置客户支付的费用？
在管理后台的费用部分：按服务设置百分比加固定费用，并使用各服务接受的维度（payouts 用资产，payins 用途）。
#### 失败的操作会收费吗？
不会。仅在操作创建并被接受时收费；失败的验证绝不会产生费用。
#### 我如何知道应用了哪项费用？
响应和 webhook 会公开费用明细，账单也会按操作逐项列出。
## 卡收款垂直维度与费用

卡收款的 `payin_card` 可按 `highrisk` 或 `servicios7372` 配置。CBPay 创建 payin 时记录垂直维度，非空时响应返回 `vertical`；未配置时依次回退到通用 `payin_card` 和 `payin`。`card_purchase_virtual` 与 `card_purchase_physical` 属于发卡业务，不使用该维度。
