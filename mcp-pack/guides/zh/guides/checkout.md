---
title: "Checkout 收款链接"
description: "一个通用收款链接：覆盖所有已开通通道的法币、加密货币、银行卡与 CBPay 应用 — 自动结算到你选择的余额"
slug: zh/guides/checkout
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/checkout
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

> **重要**
**破坏性变更 — 2026-11-13。** BOB、MXN、ARS 和 CLP 余额以及 `BANK_*` 镜像仅属于 Banking。平台 payout、swap、内部转账、银行卡、checkout、POS 和手续费拒绝法币结算并返回 HTTP `400`。已有账户保留明确设置的 `USDT` 默认值；新账户使用 `USD` 作为主余额。法币操作请使用 Banking。
> **重要**
商户账户必须先通过身份审核，才能使用认证的 `POST /v1/payins` 创建 checkout
链接。个人账户需要 KYC 获批，企业账户需要 KYB 获批；否则 API 返回 HTTP
`403 verification_required`。
> **注**
这不会阻止公开的 `/pay/{token}` 页面，也不会阻止在关卡启用前已经创建的 checkout
链接收款。付款人不需要登录 CBPay。
创建一个**通用收款链接**：一次 `POST /v1/payins`（`method: "checkout"`）
即可返回一个带品牌的公开 URL，付款人在页面上自行选择支付方式。收款以
**你选择的虚拟余额**计价（`settlement_asset`：`USD`、`USDT`、`USDC`、`BTC`、`GOLD`、
`SILVER` 或 `PLATINUM`；省略时使用你的 `payin_settlement_asset`（`USD` 为主资产），每笔付款在入账时**自动转换**为该余额——除非付款
人用同一资产支付，此时不发生转换。本地法币（`BOB`、`MXN`、`ARS`、`CLP`）会被拒绝。

页面将支付方式组织为**四个标签页**：

- **CBPay** —— 使用应用直接支付：显示商户别名和二维码；用应用扫码
  即可通过内部转账即时付款，支持 11 种余额中的任意一种。
- **Crypto** —— 可用币种按网络分组（目前为 TRON 与以太坊上的 USDT、
  以太坊上的 USDC 以及 BTC；新网络启用后会自动出现），每笔收款专属
  充值地址，并附带**可扫描二维码**，兼容外部钱包（Trust Wallet、
  MetaMask、Binance 等）。
- **Fiat** —— 付款人在**所有有可用代收走廊的国家**中选择自己的国家，
  即可看到可用方式（二维码、银行转账、托管支付页）及即时报出的当地
  金额。
  被账户控制停用的走廊会从目录和报价中隐藏，因此不会向付款人展示
  无法物化的选项。
- **银行卡** —— 在安全的托管页面用信用卡或借记卡支付，按**扣款币种**
  列出（目前为 BOB 和 USD；未来收单机构的币种会自动出现）。每种币种
  都是独立的支付选项，各自有报出的金额。

```mermaid
flowchart LR
    M[创建链接：50 USDT 或 0.001 BTC] --> P[公开页面]
    P --> C1[加密货币：地址 + 含应付额的二维码]
    P --> C2[国家 + 法币方式：报出的当地金额]
    P --> C3[CBPay 应用：商户别名 + 二维码]
    P --> C4[银行卡：所选币种的托管支付页]
    C1 --> S{与 settlement 同一资产？}
    C2 --> S
    C3 --> S
    C4 --> S
    S -->|是| FIN[留在所选余额]
    S -->|否| SW[自动转换为 settlement_asset]
    SW --> FIN
```

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "method": "checkout",
    "amount": "50",
    "settlement_asset": "USDT",
    "description": "订单 8841",
    "country": "CL",
    "success_url": "https://your-app.com/payment/ok",
    "failure_url": "https://your-app.com/payment/error",
    "expires_in": 86400,
    "idempotency_key": "order-8841"
  }'
```

- `amount` 以 **`settlement_asset`** 计价：配 `USDT` 的 `"50"` 表示 50
  USDT；配 `BTC` 的 `"0.001"` 表示 0.001 BTC；配 `GOLD` 的 `"2"` 表示
  2 克黄金。不要发送 `currency`——那是旧契约，会返回 `400`（收款不再
  绑定当地货币）。
- `country` 为**可选**，仅用于页面上的国家预选；付款人可以更改。
- `GOLD` 没有自己的支付轨道：收款始终通过自动转换达成，无论客户用什么
  方式付款。

响应 `201`：

```json
{
  "payin_id": "d0135ed5-8e9c-4f8b-a522-8ec100470426",
  "kind": "checkout",
  "status": "pending",
  "settlement_asset": "USDT",
  "asset_amount": "50",
  "country": "CL",
  "description": "订单 8841",
  "reference": "CB68JZCT46QE",
  "checkout_url": "https://api.qbank.cl/platform/pay/fc4981b8e7c7…",
  "expires_at": "2026-07-17T17:57:44Z",
  "receipt_url": "https://api.qbank.cl/platform/v1/payins/d0135ed5-…/receipt"
}
```

把 `checkout_url` 分享给付款人（链接、邮件、WhatsApp、打印二维码均可）。
页面无需登录，带有你组织的品牌，并会自动刷新：任一方式确认付款后，页面
显示"已支付"，如设置了 `success_url` 则自动跳转。

## 各支付轨道的工作方式

- **多国家法币**：付款人选择国家和方式；当地金额即时报价（目标金额 →
  美元 → 当地货币，按你走廊的 `payin_rate`，向上取整），在选定方式时
  **冻结**。入账按正常 payin 汇率与手续费结算，随后转换为
  `settlement_asset`。付款金额**小于**冻结报价时照常入账（钱是真实的），
  但**不会**将链接标记为已支付。当一个国家以**多种币种**提供同一方式
  （例如玻利维亚同时提供 BOB 和 USD 的二维码、巴西同时提供 BRL 和 BOB 的二维码）时，页面把每种币种列为
  独立选项。墨西哥的银行转账会为该链接生成一个**专属 CLABE（仅限本次
  收款）**：付款人只需转账准确金额，**无需填写任何参考号** —— 账户本身
  即可识别链接，存款自动检测并结算。若当时无法签发专属账户，页面会降级
  为经典方式（商户通用账户 + 转账附言中必须填写参考号）。
- **银行卡（多币种）**：标签页按扣款币种列出每个可用选项及其报价金额；
  选择后打开该币种的托管支付页面。每种币种是独立的物化（同一链接可
  同时以 BOB 和 USD 报价；最先完成支付的生效）。在支付页面上，付款人
  可以使用**已保存的卡片**：输入邮箱、用验证码完成验证后选择卡片 ——
  勾选"记住此设备"后 30 天内无需再次验证（参见
  [已保存卡片](https://docs.cbpayapp.com/zh/guides/stored-cards-subscriptions#付款人在支付页面上发现自己的卡片)）。
- **银行卡链接有效期**：物化银行卡付款时，checkout 链接必须至少剩余
  **5 分钟**。如果剩余时间不足，公开端点会返回
  `422 checkout_expiring_soon`；请在付款前向商户索取新的链接。
- **加密货币（每笔收款一个钱包）**：选择币种后生成专属地址及其
  `qr_payload` 和 `qr_png_base64`——二维码始终为裸地址（BTC bech32、
  TRON base58、ETH hex），以兼容钱包与交易所（Binance 等会拒绝
  BIP-21/EIP-681 URI）；精确金额显示在旁边可复制。若支付资产与
  `settlement_asset` 不同，报出的应付额**已包含转换成本**（由付款人
  承担；你收到精确的目标金额）。部分支付会累加，页面显示剩余金额。
  涉及 BTC/GOLD/SILVER/PLATINUM 的报价每 15 分钟刷新。
- **CBPay 应用**：商户二维码内嵌链接
  （`cbpay:pay?to=…&checkout=…`）。应用通过内部转账以 11 种余额中的
  任意一种付款：同一资产 ⇒ 精确目标金额；不同 ⇒ 含转换的应付额。金额
  在服务端按新报价校验——不足以覆盖收款时返回
  `422 checkout_amount_mismatch` 及当前应付额。集成方：
  `POST /v1/transfers` 接受可选字段 `checkout_token`（或在
  `to_qr_token` 中使用扩展二维码）；目标账户强制为链接所属账户。

## 企业品牌在托管页面上的显示

对于企业账户，通用 checkout 页面（`/pay/{token}`）和银行卡页面
（`/pay/cards/{token}`）都会使用收款所属账户的有效品牌。企业 owner
可以在门户的**设置 → 样式 → 品牌**（`/settings/styles?tab=brand`）中配置：

1. 填写显示名称，以及可选的网站和支持邮箱。
2. 使用有效的十六进制值设置主色、页眉色和强调色。
3. 上传 PNG 横向 logo 和方形符号，然后保存。
4. 在同一面板查看 checkout 预览，再分享链接。

有效品牌按以下顺序回退：**账户 → 组织 → CBPay 默认品牌**。账户字段
为空时继承下一级。固定的 **由 CBPay 提供支持** pill 始终显示，作为
平台披露信息；企业品牌不能删除或重新着色。创建 payin 时不需要发送
品牌字段：页面会从链接所属账户解析品牌。

## 银行卡页面改版

托管银行卡页面现在与 checkout 链接使用相同的账户品牌，并提供品牌
页眉、更新后的图标、更清晰的银行卡网络徽章，以及带国旗和搜索功能的
国家选择器。表单仍使用安全的托管字段；有可用卡片时支持选择已保存的
卡片，也保留账单信息和 3-D Secure。固定的 **由 CBPay 提供支持** pill
仍然可见。

地址自动补全是银行卡页面的可选增强功能。部署配置
`GOOGLE_MAPS_PUBLIC_KEY` 后，地址字段可以显示 Google Places API (New)
建议，并填写城市、地区、邮政编码和国家。付款人仍可手动编辑字段。没有
key 或 Places 不可用时，手动表单会完整保留。启用此功能需要在 Google
Cloud Console 中启用 **Places API (New)**，并使用 HTTP referrers
限制浏览器 key，覆盖每个公开 checkout 来源；该 key 按设计是公开的，
不能当作秘密。此设置由平台部署控制，不是 checkout API 字段。

## 自动转换到所选余额

任何与 `settlement_asset` 不同资产的入账都会经你账户的转换引擎转换
（与 `POST /v1/swaps` 相同的点差与限额）。汇总状态通过
`conversion_status` 传递：

| `conversion_status` | 含义 |
|---|---|
| _（缺省）_ | 未发生转换（用同一资产支付） |
| `done` | 链接的所有转换均已执行 |
| `pending_retry` | 某次转换暂时失败（价格不可用或限额）；资金留在收到的资产中并自动重试 |

## 链接的公开端点（免认证，有限流）

- `GET {checkout_url}/state`——链接状态：`status`、`paid_method`、
  `settlement_asset`、`asset_amount`、冻结的法币物化
  （`fiat_methods`）、加密进度（`crypto`，含 `due`/`received`）及
  `conversion_status`。
- `GET {checkout_url}/quote`——选择前的报价：`countries`（按国家的
  目录；每个国家在 `options[]` 中列出其通道——每个方式+币种一行）、
  `cards`（按国家与币种的银行卡选项，含 `local_amount`）、`crypto`
  （各币对的参考应付额）和 `cbpay`（别名 + 各资产应付额）。带
  `?country=XX` 时额外返回该国每个选项当地金额的 `country_quote`。
- `POST {checkout_url}/methods/{method}`——物化所选支付选项。法币方式
  要求 `?country=XX`；当国家以多种币种提供该方式时（银行卡、玻利维亚
  的 QR BOB/USD、巴西的 QR BRL/BOB）还须传 `&currency=YYY`；加密货币使用
  `crypto:<chain>:<asset>`（如 `crypto:tron:usdt`），不带国家。对同一
  组合重复 POST 返回**同一个**物化结果。
- `POST {checkout_url}/collect/otp` / `POST {checkout_url}/collect`——
  拉取式收款端点。该方式必须先物化；金额始终使用物化时冻结的金额，
  不由付款人提供。

对于支持的 wallet pull 选项，托管页面会收集付款人的姓名、证件和电话，
并仅在所选方式需要时显示银行或 OTP 字段。付款人在钱包或银行中批准请求；
成功的 pull 会结算链接，待处理的 pull 会保持链接开启，审核中的 pull
会返回带有 `review_id` 的 `202`。

对于已物化的 `VE/VES` C2P 选项，付款人会将银行生成的
`claveDinamica` 放在 `POST {checkout_url}/collect` 的 `otp` 字段中。
不要为 C2P 调用 `/collect/otp`；该端点只适用于会在扣款前签发 OTP 的方式。

如果你想在同一链接上渲染自己的支付页面，这些端点会很有用。

### Collect 暂留与安全重试

平台会在调用 core/通道前对付款人执行 screening。PEP 或防火墙暂留会在
不扣款的情况下返回 `202`、`status: "in_review"` 和 `review_id`。管理员
批准只会释放审核；使用相同的 `idempotency_key` 重试同一个 collect 请求
才能执行扣款。托管 checkout 会根据链接及不变的付款人/扣款数据派生稳定
的内部密钥，因此安全重试是相同请求，而不是新链接。

如果 core/通道超时或返回 5xx，payin 会保持 `pending`，由 payin webhook
进行对账。平台绝不会自动重新发送扣款。如果另一次尝试已经决定该 payin，
端点会返回 `409 checkout_not_pending`；读取链接状态，不要创建第二个链接。

只有证件的付款人会作为独立身份被 screening：`document_value` 发送为
`idNumber`，`name` 保持为空。证件不会复制到姓名字段，只有证件的
screening 不符合仅按姓名的 PEP 快速通道。

## 链接规则

- **一个链接 = 一笔收款**：最先完成支付的方式生效；之后经其他轨道的
  付款不会入账（在无人付款前，选择某个方式不会锁定其他方式）。
- `expires_in` 取值 600 到 604800 秒（10 分钟到 7 天；默认 24 小时）。
  到期未支付时 payin 变为 `expired`，你会收到 `payin_expired` Webhook。
- 使用相同 `idempotency_key` 重试会返回**同一个链接**（URL 不变），
  绝不会开启第二笔收款。
- `settlement_asset` 必须已为你的组织启用；若被停用，创建请求返回
  `422 settlement_asset_disabled`。

收款完成后你会收到 `payin_credited`，附带 `settled_via`（如
`crypto:tron:usdt`、`qr`、`cbpay`）、`settlement_asset` 和
`asset_amount`；加密支付额外附带 `crypto_amount`，CBPay 应用支付额外
附带 `transfer_id`、`asset` 和 `amount`。

> **注**
以**银行卡**支付的收款遵循您组织的银行卡结算延迟（`payin_card` 费用的
`settlement_hours`）：收款立即确认为 `credited`，链接随即关闭为已支付，
但**余额**要到 `settle_at` 才到账 —— 在此之前收款携带
`settlement_pending: true`。通过任何其他方式（QR、加密货币、CBPay 应用、
fintoc）支付的收款仍立即入账，与以往相同。详见
[费用——银行卡收款结算延迟](https://docs.cbpayapp.com/zh/concepts/fees#银行卡收款结算延迟)。
在 `GET /v1/payins` 和 `GET /v1/payins/{payin_id}` 中，checkout 收款在
所有状态（待支付、已过期、已入账）都会返回其计价 —
`settlement_asset` + `asset_amount`；在使用本地支付方式之前
`currency`/`local_amount` 保持为空。以加密货币或 CBPay 应用结算的收款
会返回 `usdt_credited` 而没有 `fx_rate`（不适用外汇报价）。
如果付款人通过 pull 方式完成 checkout，且 collect snapshot 中包含银行代码，
列表和详情还可能返回顶层目录代码 `payer_bank`；请使用
`GET /v1/payouts/banks` 解析该代码。否则省略此字段。

链接专属错误（由打开页面的人看到）：

| HTTP | `error` | 含义 |
|---|---|---|
| 404 | `not_found` | 令牌无效或链接不存在 |
| 400 | `country_required` | 法币方式缺少 `?country=XX` |
| 400 | `currency_required` | 该国家以多种币种提供此方式；缺少 `?currency=YYY` |
| 409 | `already_paid` | 链接已通过其他方式支付 |
| 409 | `checkout_not_pending` | collect 尝试已不能再接受付款人数据，因为另一次尝试已决定该 payin；读取状态，不要创建第二个链接 |
| 409 | `corridor_disabled` | 所选走廊已停用；请从当前目录或报价中选择其他选项 |
| 410 | `checkout_expired` | 链接到期未支付 |
| 422 | `method_unavailable` | 该方式对此链接或国家不可用 |
| 422 | `country_unavailable` | 该国家没有可用的支付方式 |
| 422 | `checkout_expiring_soon` | checkout 链接将在不到 5 分钟后过期；使用银行卡付款前，请向商户索取新的链接 |
| 422 | `checkout_amount_mismatch` | CBPay 转账不足以覆盖收款的当前应付额 |
| 422 | `collect_otp_failed` | 通道拒绝发送 OTP（请检查数据） |
| 422 | `collect_rejected` | 通道拒绝了拉取式扣款（OTP 无效或数据错误）；链接保持待支付 |
| 429 | `too_many_attempts` | 公开页面的按 IP 限流 |
| 503 | `pricing_unavailable` | 报价暂时不可用；请稍后重试 |

## 语言

托管 checkout 页面遵循公开 locale 链：`?lang=` / `?locale=`（无效值会被忽略），然后是付款人 cookie `cbpay_pay_locale`，然后是商户账户，然后是组织 `default_locale`，然后是 `Accept-Language`，最后是英语。
API 的 JSON 仍为英语。详见[语言与 locale](https://docs.cbpayapp.com/zh/guides/locale)。

## 常见问题

#### 企业品牌如何被选择？
托管页面会从 checkout 链接所属账户解析品牌，依次回退到账户、组织和
CBPay 默认品牌。企业 owner 可以在**设置 → 样式 → 品牌**
（`/settings/styles?tab=brand`）中配置账户品牌。固定的
**由 CBPay 提供支持** pill 始终保留。
#### 未配置 Places 时 checkout 还能使用吗？
可以。`GOOGLE_MAPS_PUBLIC_KEY` 和 Places API (New) 只为托管银行卡页面
增加地址建议。如果缺少 key、HTTP referrer 未获允许或 Places 不可用，付款人
仍可手动填写相同字段。
#### 同一个链接可以被支付两次吗？
不可以。一个链接 = 一次收款：第一个完成支付的通道胜出（`already_paid`，
409）。在链接已被其他通道结算之后到达的加密货币入金**不会**入账 ——
它会被保留等待对账。
#### 付款人转的加密货币比报价少（或多）怎么办？
部分加密支付会**累加**：页面会显示距报价金额还差多少。链接过期后到达的
迟到付款仍会记入你的账户。
#### 链接的有效期是多久？
`expires_in` 介于 600 秒和 7 天之间（默认 24 小时）。过期时你会收到
`payin_expired` webhook，公开页面返回 `checkout_expired`（410）。
#### 转换到我的结算资产失败了会怎样？
资金安全地保留在收到时的资产中，payin 报告
`conversion_status: pending_retry`；平台会自动重试直到兑换成功 ——
你的钱不会丢失，也不会被重复转换。
#### 付款人选定支付方式后还能更换吗？
可以。每种方式独立物化；重复请求同一方式会返回相同的物化结果。哪个
通道先支付，哪个就结算该链接。
#### 创建链接可以安全重试吗？
可以 —— 用**相同**的 `idempotency_key` 重试 `POST /v1/payins` 会返回同一个
链接。新的 key 会创建一个全新的独立链接。
## 卡支付入账时间

对于卡支付，`settlement_hours` 决定付款确认后余额何时可用。该字段只能是 `0` 或 `24` 的倍数：`0` 表示余额立即可用，`24` 表示一个美国工作日，`48` 表示两个美国工作日。工作日按组织时区计算，为周一至周五，并排除已调整日期的美国联邦假日。例如，周五 15:00 加 `48` 小时会在没有假日时于周二 15:00 入账；周六加 `48` 小时也会在周二入账。`27` 等值会返回 HTTP `400 invalid_settlement_hours`。付款会立即确认并变为 `credited`，只有余额等待 `settle_at`。已经计算出的 `settle_at` 和旧的非 24倍数配置继续按日历小时处理。

## USD 作为主账本资产

账户的 `settlement_asset` 与 `payin_settlement_asset` 默认值为 `USD`，可随时用
`PUT /v1/settlement` 更改；进行中的操作不会重新报价。

USD 账本金额使用美分（两位小数）。直接入账、扣账、费用以及支持 USD
资产字段的 payout、checkout、POS 和卡片流程使用 USD。USD 与 USDT 之间
的 swap 按 1:1 计价，不使用 FX 预言机。BOB、MXN、ARS、CLP 仍是独立的法币
账本资产；v1 中这些资产的 money-out 定价仍不可用。

USD 主账户的 payin 直接入账时，响应包含 `credit_asset: USD` 以及以美分
表示的 fiat 入账金额；`usdt_credited` 仍用于 USD 等值报表。争议 hold
跟随实际入账资产：USD 入账使用 `hold_asset: USD`。`disputed` 与 `held` 使用 hold 资产的单位；
`disputed_usdt` 与 `held_usdt` 是归一化后的等值字段。

## 公共支付页面中的汇率和费用

`GET /pay/{token}/quote` 为每个 crypto 选项和 CBPay 余额返回可执行信息。每个选项读取 `due`、`due_rate` 和 `rate_pair`；发生转换费用时，`fees[]`、`fee_total_pct` 和 `fee_note: "included_in_rate"` 说明该汇率。

```json
{
  "crypto": [{
    "method": "crypto:btc:btc",
    "asset": "BTC",
    "due": "0.00046120",
    "due_rate": "108474.32744506",
    "rate_pair": "BTC/USDT",
    "fee_total_pct": "0.6000",
    "fee_note": "included_in_rate"
  }],
  "cbpay": {"rates": {"USDC": {"due_rate": "0.99800399", "rate_pair": "USDC/USDT", "fee_total_pct": "0.2000", "fee_note": "included_in_rate"}}}
}
```

相同资产支付不发生转换：例如 pair 为 `USDT/USDT`，due rate 为 `1`，不需要 `fees`。页面会显示汇率；费用包含在汇率中时会显示提示。due 仍是付款人必须发送的金额。
