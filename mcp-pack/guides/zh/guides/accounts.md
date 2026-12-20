---
title: "我的账户"
description: "在一个页面查看收款账户、银行目的地和加密货币钱包"
slug: zh/guides/accounts
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/accounts
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

> **重要**
**破坏性变更 — 2026-11-13。** BOB、MXN、ARS 和 CLP 余额以及 `BANK_*` 镜像仅属于 Banking。平台 payout、swap、内部转账、银行卡、checkout、POS 和手续费拒绝法币结算并返回 HTTP `400`。已有账户保留明确设置的 `USDT` 默认值；新账户使用 `USD` 作为主余额。法币操作请使用 Banking。
## 集中查看收款信息

**我的账户**是账户门户中的收款目的地目录。打开 `/accounts`，它位于
侧边栏 **存款** 的下方。页面会把账户身份、加密货币充值钱包、法币
收款账户和 Banking 目的地集中在一个视图中。

页面不会把含义不同的余额合并在一起。银行账户仍是银行账户，虚拟 IBAN
仍是路由工具，加密货币充值钱包仍是区块链地址。发送资金、提现和查看
对账单请继续使用对应产品页面。

如果目的地或读取操作返回错误，请查看[公开错误目录](https://docs.cbpayapp.com/zh/errors)，了解
错误代码和恢复动作。

## CBPAY hero 与三个账户选项卡

页面顶部显示账户的 **CBPAY** hero。账户有资料照片和姓名时会显示它们，
同时显示永久 alias 和账户 QR。Hero 使用现有的 `GET /v1/me/qr` 响应；
账户没有 QR 时不会伪造。

hero 下方有三个选项卡：

- **Crypto**（`?tab=crypto`）：先选择加密货币，再选择网络，只查看所选
  充值钱包，并显示带品牌标识的 QR。
-  将加密货币直接存入你每个网络的钱包。
- **法币到加密货币**（`?tab=fiat`）：选择国家，查看该国家每个账户的
  **转账资料卡**。法币到加密货币资料卡不会显示 QR。
-  将法币存入你的收款信息，自动转换为余额中的加密货币。
- **Banking**（`?tab=banking`）：选择国家，查看 Banking 账户。美国账户
  有 **ACH**、**Wire** 和 **SWIFT** 子选项卡；欧洲显示 Banking 虚拟
  IBAN 和企业 wallet。
-  以你名义开立的银行账户，余额为当地法币。

**这些账户只属于你：专属持有，不与他人共用。**

当图标表示网络时，页面使用网络自己的图标：TRON 使用红色 TRON 标志，
Ethereum 使用蓝色以太坊菱形；代币图标仍表示资产。

选项卡和目的地会反映在 URL 中：

- `/accounts?tab=crypto&sel=USDT:tron`
- `/accounts?tab=fiat&sel=BO`
- `/accounts?tab=banking&sel=US:<account_id>:ach`
- `/accounts?tab=banking&sel=EU`

未知或格式错误的值会安全地回退到默认值；不会暴露其他账户，也不会创建
新的目的地。

```mermaid
flowchart LR
  open["打开 /accounts"] --> hero["照片 + 姓名 + alias + 账户 QR"]
  open --> tabs["Crypto / 法币到加密货币 / Banking 选项卡"]
  tabs --> crypto["货币 → 网络 → 钱包资料卡"]
  tabs --> fiat["国家 → 转账资料卡"]
  tabs --> banking["国家 → 账户 → ACH/Wire/SWIFT"]
  crypto --> qr["品牌 QR / 复制 / 分享"]
  banking --> qr
  fiat --> copy["复制完整资料卡"]
```

### 打开我的账户

在门户侧边栏选择 **我的账户**。**Wallets** 是原来 **我的钱包** 的新
显示名称；底层钱包和地址不变。
### 选择选项卡和目的地

选择 **Crypto**、**法币到加密货币** 或 **Banking**，然后选择页面显示的货币、国家、
账户或美国通道。可以使用 `?tab=&sel=` deep-link 保存当前视图。
### 复制或分享正确的信息

Crypto 和 Banking 资料卡可以显示带组织品牌标识的 QR、复制单个字段或
分享所选通道。法币到加密货币资料卡没有 QR：使用**复制全部**复制完整的转账资料，
包括持有人、银行、可用时的 NIT 和收款号码。
> **注**
**EUR Banking 直接通过虚拟 IBAN 申请。** 不要先创建通用 Banking
customer/profile。在 Operar EUR 中请求 `banking_eur` vIBAN；即使尚无通用
Banking customer，也可以发起申请。通用 Banking onboarding 仍仅支持 USD。
## 每个选项卡显示什么

| 选项卡 | 包含内容 | 可以分享什么 |
|---|---|---|
| **Crypto** | 先选择资产，再选择网络。资料卡只显示所选钱包、地址、网络、只接收状态和创建时间。包括 TRON/USDT、Ethereum/USDT、Ethereum/USDC 与 Bitcoin/BTC。 | 所选区块链地址或带组织标识的 QR。 |
| **法币到加密货币** | 选择 **MX**、**BO** 或 **EU**。MX/BO 账户显示持有人、返回时的 `bank_name`、BO 返回时的 `merchant_nit`，以及 CLABE 或账户号码。EU 显示充值虚拟 IBAN（`purpose: funding_usdt`）。法币到加密货币选项卡**没有 QR**。 | 使用**复制全部**复制完整转账资料，或确认状态后分享充值 IBAN。 |
| **Banking** | 选择 **US** 或 **EU**。US 账户按 ACH、Wire 和 SWIFT 子选项卡显示可用的收款字段。EU 显示 Banking 虚拟 IBAN（`purpose: banking_eur`）和 EUR 企业 wallet。资料卡在有数据时显示账户/IBAN、routing 或 SWIFT、状态和激活信息。 | 所选 Banking 通道（有数据时包含品牌 QR），或已激活的 EUR 目的地。 |

QR 与 alias 仍显示在选项卡上方的 CBPAY hero 中。QR 用于识别账户并接收
转账，alias 是可选项。页面只显示 API 返回的字段，不会伪造持有人、银行、
NIT 或账户号码。

页面使用门户其他位置相同的账户范围资源：
`GET /v1/me/qr`、`GET /v1/payins/deposit-accounts`、
`GET /v1/banking/accounts`、`GET /v1/banking/virtual-ibans`、
`GET /v1/banking/company-wallets` 和 `GET /v1/crypto/wallets`。这是导航与
分享页面，不是新的 API contract。

## 搜索你的活动：360 操作搜索

如果你知道某个操作值，却不知道它属于哪个产品，可以使用限制在账户内的
搜索：

```bash
curl "https://api.qbank.cl/platform/v1/me/search?q=521287" \
  -H "Authorization: Bearer <account-token>"
```

`GET /v1/me/search` 是只读接口，并严格限制在已认证账户内。它不会接受
查询字符串中的 `account_id` 或 `org_id`，也不会返回其他账户的数据。它会搜索
你的 payout、payin、transfer、crypto 提现、swap、refund、ledger 条目、
Banking 操作、风险结果、卡交易、checkout 链接、webhook 投递、支持工单、
隔离钱包交易和联系人。

查询支持 ID、`CB…` 参考号、交易哈希、幂等键、带可选币种的精确金额、
部分银行参考号、姓名、收款人、交易对手和描述。银行参考号的分隔符会被标准化，
因此 `521287` 可以找到保存为 `000000521287` 的委内瑞拉 payout。结果只包含
可读字段，绝不暴露原始 JSON 或服务商身份。

```json
{
  "query": "521287",
  "matches": [
    {
      "type": "payout",
      "matched_by": "reference_partial",
      "id": "7c8614c4-9a1b-4c2d-8e3f-0a1b2c3d4e5f",
      "status": "completed",
      "created_at": "2026-11-14T13:22:00Z",
      "detail": { "country": "VE", "method": "bank_transfer" },
      "matched_value": "000000521287"
    }
  ]
}
```

搜索至少需要两个字符，最多接受 128 个字符；每分钟最多 60 次，超时为
六秒。`400 query_too_short` 和 `query_too_long` 是校验响应；`429
too_many_attempts` 表示应等待后再读取。读取超时绝不会重试或重新发送金融操作。

#### 可以搜索其他账户吗？
    不可以。接口使用已认证会话中的账户。`account_id` 和 `org_id` 参数不能
    扩大搜索范围。
#### 搜索会改变余额或重新发送付款吗？
    不会。它只定位现有资源，不会创建、重试、重新入队、重新投递或修改任何内容。
#### 为什么看不到支持工单？
    搜索只返回属于你的账户的资源。工单可见性仍受支持流程和账户 ownership
    约束，接口不会透露其他账户的工单。
## 诚实的空状态与处理中状态

- **没有 hero QR：**账户没有可用 QR token。页面不会伪造 QR，也不会把
  占位图当作可收款目的地。
- **法币到加密货币按设计没有 QR：**请使用转账资料卡和**复制全部**。法币到加密货币中没有
  QR 不代表配置失败。
- **没有 CLABE 或 BOB 账户：**本地收款目的地只有在个人 KYC 或企业 KYB
  审核通过后才会配置。审核进行中、走廊未启用或已有 claim 时，分区可能
  暂时为空，直到 reconcile 完成。
- **Banking USD 为空：**先完成 Banking profile 和 verification，再等待已
  启用的 USD 账户出现。账户缺失不等于余额为零。
- **EUR 为 `pending_approval` 或 `pending`：**请求仍在 reconcile。不要因
  第一次读取尚未 active 就创建第二个虚拟 IBAN 或企业 wallet。
- **加密货币地址不完整：**新审核通过的账户可能仍在配置充值钱包。刷新
  页面，等地址出现后再使用。额外的运营钱包属于独立的 segregated
  wallets 产品。

如果卡片暂时读取失败，请刷新该卡片并保留已有请求或目的地。不要为了猜测
一次不明确操作的结果而创建第二个账户、钱包或虚拟 IBAN。

## 常见问题

#### 这里列出的都是钱包吗？
不是。页面集中展示 QR 身份、银行账户、虚拟 IBAN、企业 Banking wallet
和链上充值地址。它们的余额和操作规则仍然分开。
#### 为什么注册后没有 CLABE 或 BOB 账户？
仅完成注册不会配置这些目的地。账户必须先通过 KYC 或 KYB。审核通过
后，正常审批流程会触发配置；现有账户也可以由运营人员进行 reconcile。
#### 可以分享这里显示的信息吗？
可以，分享所选 Crypto 或 Banking QR，或者使用**复制全部**复制 Fiat
转账资料卡。不要分享 session token、内部 ID，也不要从其他 CBPay 账户
复制目的地。付款人发送前请确认国家、币种和方式。
#### 为什么目的地显示 pending？
配置或与 provider 的 reconcile 仍在进行。保留原请求，不要使用新 key
创建第二个请求。目的地可用后页面才会显示收款值。
#### 把“我的钱包”改成 Wallets 会改变地址吗？
不会。这只是门户显示名称变化。钱包 ID、地址、资产和只接收行为都保持
不变。
#### 为什么没有显示银行名称或 BO 商户 NIT？
这些字段是可选的。MX 收款通道返回 `bank_name` 时页面才显示；BO/BOB
通道返回 `merchant_nit` 时页面才显示。字段缺失时不会猜测或伪造值，只
复制 API 实际返回的信息。
## 争议冻结余额

`GET /v1/balances` 的 USDT item 可能包含 `disputed`，表示开放争议当前
冻结的精确金额：

```json
{ "asset": "USDT", "available": "900.000000", "held": "100.000000", "disputed": "100.000000" }
```

## 本地保留标志

管理员可通过 `PATCH /v1/accounts/{accountID}` 发送 `{"fiat_hold_local":true}`。GET 返回该标志，只影响未来入账。

## USD 作为主账本资产

账户的 `settlement_asset` 与 `payin_settlement_asset` 默认值为 `USD`，可随时用
`PUT /v1/settlement` 更改；进行中的操作不会重新报价。

USD 账本金额使用美分（两位小数）。直接入账、扣账、费用以及支持 USD
资产字段的 payout、checkout、POS 和卡片流程使用 USD。USD 与 USDT 之间
的 swap 按 1:1 计价，不使用 FX 预言机。BOB、MXN、ARS 仍是独立的法币
账本资产；v1 中这些资产的 money-out 定价仍不可用。

USD 主账户的 payin 直接入账时，响应包含 `credit_asset: USD` 以及以美分
表示的 fiat 入账金额；`usdt_credited` 仍用于 USD 等值报表。争议 hold
跟随实际入账资产：USD 入账使用 `hold_asset: USD`。`disputed` 与 `held` 使用 hold 资产的单位；
`disputed_usdt` 与 `held_usdt` 是归一化后的等值字段。

## 转账联系人与账户搜索

`GET /v1/me/search` 返回的转账联系人可能没有 `email` 或 `phone`。按可见
名称搜索或使用 `to_contact_id`；收款账户的邮箱或电话不会复制到该联系人。
