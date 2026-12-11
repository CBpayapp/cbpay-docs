---
title: "动态 PIX 二维码（COB 与 COBV）"
description: "安全解析并确认 BACEN 通用动态 PIX 收款。"
slug: zh/guides/pix-dynamic
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/pix-dynamic
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

BACEN 动态 PIX 二维码包含收款地址。CBPay 支持 `cob`（即时收款）和
`cobv`（带到期日、折扣、利息和罚金的收款）。扫描是只读操作；只有
confirm 才会移动资金。

> **重要**
动态引用只能使用一次。不要自行构造 `provider_reference`，也不要在
insert 后收到不明确结果时重复发送付款。
```mermaid
sequenceDiagram
  participant I as 集成方
  participant C as CBPay
  participant B as 收款银行
  I->>C: POST /v1/payouts/qr/scan
  C->>B: 解析 location 并验证 JWS
  B-->>C: ATIVA COB/COBV + txid + 金额
  C-->>I: 200 scanned + provider_reference#txid
  I->>C: POST /v1/payouts/qr/confirm
  C->>B: 重新解析并通过 DICT 携带 txid 付款
  B-->>C: 最终或暂时结果
  C-->>I: 202 或 502
```

## 1. 扫描

将完整 EMV 内容（“copia e cola”）发送到免费接口：

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/scan \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"country":"BR","currency":"BRL","qr_payload":"<完整 BACEN EMV>"}'
```

COBV 示例：

```json
{
  "scan_id": "PIXSCAN-9F2C41AA0B7D3E55",
  "provider_reference": "<EMV>#txid=a1b2c3d4e5f6478890abcdef12345678",
  "beneficiary_name": "GV EVENTOS LTDA",
  "destination_account": "contato@eventos.com",
  "amount": "103.00",
  "currency": "BRL",
  "status": "scanned",
  "qr_type": "dynamic",
  "cob_type": "cobv",
  "due_date": "2030-01-15",
  "expires_at": "",
  "amount_mutable": false,
  "amount_breakdown": {
    "original":"100.00","abatimento":"","discount":"0.00",
    "interest":"1.00","fine":"2.00","final":"103.00"
  }
}
```

完整保存 scan 返回的 `provider_reference`，confirm 时原样发送。`cob` 使用
当前金额并查看 `expires_at`；`cobv` 使用 `due_date` 和银行计算的
`amount_breakdown`。`amount_mutable: false` 时金额必须精确匹配最终金额；
为 `true` 时必须在 confirm 中发送正数金额。

只有状态为 `ATIVA` 且仍有效的收款可以付款。COBV 的 `DPP` 是圣保罗今天
的日期，当前版本不支持未来预约付款。

## 2. 确认

confirm 会再次解析地址，要求相同的 `txid`，并通过 DICT 使用真实 PIX
密钥付款：

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
    "country":"BR","currency":"BRL",
    "provider_reference":"<EMV>#txid=a1b2c3d4e5f6478890abcdef12345678",
    "amount":"103.00","description":"发票 4231",
    "idempotency_key":"pixdyn-4231-20261206-01"
  }'
```

所有金额均为十进制字符串；不要使用二进制浮点数。

## 通道矩阵

| 通道 | Scan | Confirm | 规则 |
| --- | --- | --- | --- |
| 支持 DICT 的通道 | 解析 COB/COBV 并验证签名响应 | 通过 DICT 携带密钥和 `txid` | `txid` 随 cashout 传递以便收款方对账。 |
| 仅支持读取的动态通道 | 支持只读解析 | 返回通道错误 | 无法传递 COB `txid` 时不能只支付裸密钥。 |

集成方不选择供应商，也不能删除 `#txid`。

## 状态、KYT 与错误

insert 前的 EMV、location 或引用错误返回 `400`，不会消耗幂等 key。
insert 后解析失败会先返回 `202 pending`，sweep 会变为 `failed` 并退款。
暂时性且结果未知的银行超时返回 `502`。

| 情况 | 响应 | 操作 |
| --- | --- | --- |
| 签名无效、过期、已付款或已移除 | `400 invalid_qr_payload` | 请求新的二维码。 |
| 银行暂时无响应 | `502 payout_provider_failed` | 先读取 payout，再重新扫描并使用新 key。 |
| `txid` 改变 | `pending` → `failed` + refund | 重新扫描新的引用。 |
| 金额改变 | failed + refund | 显示新金额并使用新 key。 |
| 不支持 passthrough 的动态 confirm | 通道错误 | 使用支持动态 txid 的通道。 |

暂时性故障必须使用“新 key + 重新扫描”；不要用同一个 key 重试
insert 后的付款。confirm 前使用 `#txid` 做 KYT 检查，并保存 scan、
JWS、金额、COB/COBV、分解金额和 payout ID。非终态时读取：

```bash
curl https://api.qbank.cl/platform/v1/payouts/<payoutID> \
  -H "Authorization: Bearer <token>"
```

| HTTP | Code | 解决办法 |
| ---: | --- | --- |
| 400 | `invalid_qr_payload` | 重新扫描完整 EMV，不要手工拼接引用。 |
| 400 | `invalid_request` | 补齐国家、货币和必填字段。 |
| 409 | `idempotency_conflict` | 保留原 key 和 payload。 |
| 422 | `core_rejected` | 读取失败 payout；扣款已退款。 |
| 400 | `invalid_qr_payload` | 通道无法传递 txid。该请求在 insert 前被拒绝，不会消耗幂等 key。请使用支持 DICT/txid 的通道；不要重试同一个 key。只有二维码本身损坏时才请求新的二维码。 |
| 502 | `payout_provider_failed` | 先读取状态，再按重新扫描流程处理。 |

## FAQ

#### COB 和 COBV 有什么区别？
COB 是即时收款；COBV 有到期日，银行可能加入利息和罚金或应用折扣。
#### 可以直接用二维码文本 confirm 吗？
不可以。动态 confirm 必须使用 scan 返回且带 `#txid` 的完整引用。
#### 502 后应该怎么办？
不要重复 confirm。先读取 payout；需要再次尝试时重新扫描并使用新 key。
#### 为什么一个通道能扫描但不能付款？
通道可以读取收款，但不能在 confirm 中传递 txid。拒绝是为了防止无法对账。
#### 可以在未来 COBV 到期日付款吗？
不可以。当前版本只按圣保罗今天的 DPP 解析。
