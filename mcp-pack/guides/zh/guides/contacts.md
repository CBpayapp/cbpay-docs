---
title: "联系人"
description: "每个人一个联系人，并集中保存 CBPay、出金和加密货币目的地。"
slug: zh/guides/contacts
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/contacts
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

联系人代表一个人，而不是一个目的地。同一个人可以拥有多个可复用目的地：已关联的 CBPay 账户、按通道保存的出金收款人，以及按链保存的加密货币地址。成功发送资金时会自动保存，也可以主动创建或导入联系人。

```mermaid
flowchart LR
  send["成功发送"] --> save["保存或更新联系人"]
  save --> book["一个人 + N 个目的地"]
  book --> profile["/contacts/{id} 资料页"]
  profile --> payout["/payouts/new?contact_id=&destination_id="]
  book --> dup["重复联系人建议"]
  dup --> preview["合并预览"]
  preview --> merge["POST /v1/contacts/merge"]
```

## 统一通讯录

当发送流程没有电话、邮箱或已关联账户可用于识别人时，平台会按规范化显示名称合并自动保存。规范化会忽略大小写、重音符号和重复空格。如果仍有多个候选联系人，平台不会猜测；发送流程保持原有目的地行为，用户可以稍后在通讯录中选择。

一个联系人可以包含：

- 一个已关联的 CBPay 目的地；
- 一个或多个出金目的地，每个目的地有国家、货币和方法；
- 一个或多个加密货币目的地，每个目的地有区块链和地址。

通讯录只属于当前账户。联系人和目的地按所有者隔离，不会跨账户读取。

## 出金目的地跟随受益人姓名

出金使用已保存的银行目的地时，目的地会跟随受益人姓名。如果已保存的 IBAN 或账户属于另一个联系人，而新的受益人姓名能够唯一匹配一个联系人，平台会把出金目的地重新归到该联系人，而不是更新原联系人。同名再次发送时保留现有目的地；姓名存在多个可能的联系人时，不会自动移动。

此行为仅适用于出金目的地。已关联的 CBPay 目的地和加密货币目的地不变。

以 `compliance_pending` 状态创建的出金，在合规审核通过后、且启用 `save_contact` 时会保存到受益人联系人；在此流程中 `save_contact` 默认值为 `true`。QR 出金永远不会自动保存。

## 门户中的联系人

门户的 `/contacts` 页面提供工具栏，可按搜索词、来源、仅 CBPay、收藏、目的地类型、国家和排序筛选。页面显示服务器返回的 `total`，并支持分页。展开目的地后，搜索也会匹配标签、出金通道字段以及加密货币网络或地址。转账创建的联系人可能省略收款人的邮箱和电话；请使用姓名或已关联的 `to_contact_id`。

每一行都可以打开 `/contacts/{id}`。资料页工具栏提供返回、编辑和删除，显示收藏状态、目的地数量以及按类型分组的目的地卡片。每张卡片都可以重命名标签、删除目的地，或点击 **发送**。该操作打开 `/payouts/new?contact_id=<contact_id>&destination_id=<destination_id>`，从而使用指定的已保存目的地。

合并操作会先打开预览，显示联系人、目的地和保留联系人，然后才提交；建议本身不会自动合并。

## 列出和筛选联系人

需要在同一列表响应中取得目的地时使用 `expand=destinations`。这是批量展开，不会为每个联系人单独发请求。`dest_type` 和 `dest_country` 必须同时使用该展开参数。支持的筛选项包括 `q`、`source`、`has_destinations`、`sort`、`has_cbpay`、`favorite`、`page` 和 `page_size`，响应会返回 `total`。

```bash
curl "https://api.qbank.cl/platform/v1/contacts?q=carlos&source=import&has_destinations=true&sort=recent&expand=destinations&dest_type=payout&dest_country=CL&page=1&page_size=50" \\
  -H "Authorization: Bearer <token>"
```

```json
{
  "page": 1,
  "page_size": 50,
  "total": 1,
  "contacts": [{
    "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
    "display_name": "Carlos Soto",
    "has_cbpay": true,
    "destinations": [{
      "destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
      "type": "payout",
      "country": "CL",
      "currency": "CLP",
      "method": "bank_transfer",
      "label": "Cuenta principal"
    }]
  }]
}
```

无效的布尔值、排序、来源或目的地筛选会安全失败并返回 `400 invalid_filter`。未知展开值返回 `400 invalid_expand`。

## 选择确切的已保存收款账户

一个联系人可以在同一国家和方式下保存多个出金账户。要让客户选择确切的账户，请先使用 `expand=destinations` 列出联系人，并使用相应目的地的 `destination_id`：

```bash
curl "https://api.qbank.cl/platform/v1/contacts?expand=destinations" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "contacts": [{
    "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
    "display_name": "Carlos Soto",
    "destinations": [{
      "destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
      "type": "payout",
      "country": "CL",
      "currency": "CLP",
      "method": "bank_transfer"
    }]
  }]
}
```

在任一出金接口中，将该 `destination_id` 与联系人一起发送：

```json
{
  "country": "CL",
  "currency": "CLP",
  "method": "bank_transfer",
  "amount": "2000",
  "beneficiary_contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "beneficiary_destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
  "idempotency_key": "invoice-8841"
}
```

`POST /v1/payouts` 和 `POST /v1/banking/fiat-transfers` 都支持此字段。省略 `beneficiary_destination_id` 或将其留空会保持原有行为，使用最近的兼容目的地。空白值（例如 `"   "`）会返回 `400 invalid_request`；不存在、属于其他账户、不兼容或不可用的目的地会返回 `422 no_saved_destination`。没有 `beneficiary_contact_id` 时，该字段会被忽略（空白值仍会返回 `400`）。显式提供的 `beneficiary` 仍然优先。

## 创建、读取和更新

也可以直接创建联系人：

```bash
curl -X POST https://api.qbank.cl/platform/v1/contacts \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"display_name":"Carlos Soto","phone":"+56987654321","favorite":true}'
```

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "phone": "+56987654321",
  "has_cbpay": true,
  "source": "manual",
  "favorite": true,
  "destinations": [],
  "created_at": "2026-11-13T12:00:00Z",
  "updated_at": "2026-11-13T12:00:00Z"
}
```

`GET /v1/contacts/{contact_id}` 返回完整资料及目的地。`PATCH /v1/contacts/{contact_id}` 支持部分更新名称、别名、电话、邮箱或收藏状态；修改电话会重新执行 CBPay 匹配。

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"display_name":"Carlos Soto","alias":"Carlitos","favorite":true}'
```

`DELETE /v1/contacts/{contact_id}` 会删除联系人及其已保存目的地。

## 添加和标记目的地

使用 `POST /v1/contacts/{contact_id}/destinations` 添加出金、加密货币或 CBPay 目的地。平台按指纹去重。

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b/destinations/bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"label":"Cuenta principal"}'
```

响应返回更新后的目的地。使用 `DELETE /v1/contacts/{contact_id}/destinations/{destination_id}` 只删除该目的地。

## 查找重复联系人并预览合并

建议接口只读，并按折叠后的名称分组。建议是候选项，不会自动合并：

```bash
curl https://api.qbank.cl/platform/v1/contacts/duplicates \\
  -H "Authorization: Bearer <token>"
```

```json
{
  "groups": [{
    "name": "juan perez",
    "contact_ids": ["3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b", "9c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f"],
    "display_names": ["Juan Pérez", "JUAN PEREZ"],
    "contacts_count": 2,
    "destinations_count": 3
  }]
}
```

确认预览后，可以提交 2 到 20 个不同的联系人 ID，并在需要时指定保留联系人：

```bash
curl -X POST https://api.qbank.cl/platform/v1/contacts/merge \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"contact_ids":["3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b","9c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f"],"surviving_contact_id":"3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b"}'
```

`200` 响应是完整的保留联系人，并包含 `merged_contact_ids`。目的地在一个事务中移动；缺失或属于其他账户的 ID 返回 `404`，不会产生部分合并。

> **重要**
`POST /v1/contacts/merge` 不是幂等操作。成功合并后源联系人已被删除，盲目重试会返回 `404`。遇到不明确的 timeout 不要重新发送；先读取联系人和建议，再由客户端决定。
## 电话号码查询限制

创建、编辑或导入带电话号码的联系人时，系统会告诉你该号码是否属于某个 CBPay 账户（`has_cbpay`）。每个账户每天（UTC 日）最多可查询 **5,000 个新电话号码**。

- 已在你通讯录中的号码不计入额度，因此重新发送整个通讯录不消耗额度。
- 删除联系人不会返还额度。
- 额度在 UTC 00:00 重置。

**导入（`POST /v1/contacts/import`）。** 新号码按你发送的顺序处理。额度用完后，其余新号码作为被跳过的条目返回，带有 `reason: "daily_limit"`：只包含 `name` 和 `phone`（没有 `contact_id`，也没有 `has_cbpay`），不会被查询或保存，响应中会增加 `daily_limit_reached: true`。请在第二天重新发送。

```json
{
  "imported": 2,
  "matched": 1,
  "total": 3,
  "daily_limit_reached": true,
  "contacts": [
    { "name": "Ana Rojas", "phone": "+56911112222", "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b", "has_cbpay": true },
    { "name": "Luis Soto", "phone": "+56933334444", "contact_id": "7c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f", "has_cbpay": false },
    { "name": "Marta Diaz", "phone": "+56955556666", "skipped": true, "reason": "daily_limit" }
  ]
}
```

**创建和编辑（`POST /v1/contacts`、`PATCH /v1/contacts/{id}`）。** 使用新号码且额度已用完时，API 返回 `429 too_many_attempts`，并带有 `Retry-After` 响应头（距 UTC 00:00 的秒数）。不带电话号码的请求，或号码已在你通讯录中的请求，仍可正常使用。

```json
{
  "error": "too_many_attempts",
  "message": "daily limit of new phone numbers reached; try again tomorrow"
}
```

如果无法读取额度，这三个接口返回 `503 temporarily_unavailable`（消息为 `the service is temporarily unavailable; try again`）；不会查询或保存任何内容。请重新发送同一请求。

## 错误和状态

| HTTP | 错误 | 含义 | 处理 |
|---|---|---|---|
| 400 | `invalid_filter` / `invalid_expand` | 筛选或展开不支持 | 使用文档中的值；目的地筛选先加 `expand=destinations` |
| 400 | `batch_too_large` | 合并超过 20 个联系人 | 拆分并逐次人工确认 |
| 404 | `not_found` | 联系人或目的地不存在或属于其他账户 | 重新读取资料，不要猜测 ID |
| 409 | `duplicate` | 电话或邮箱会与其他联系人冲突 | 编辑已有联系人或检查重复建议 |
| 429 | `too_many_attempts` | 当日新电话号码额度已用完 | 等待 `Retry-After`，或保存不带新号码的联系人 |
| 503 | `temporarily_unavailable` | 无法读取电话号码额度；未查询也未保存任何内容 | 重新发送同一请求 |

完整错误目录和重试说明请参阅[错误](https://docs.cbpayapp.com/zh/errors)参考页。

联系人变更是同步的：成功的 `200` 或 `201` 是最终结果；`4xx` 表示拒绝且没有部分修改。联系人没有 webhook；从联系人发起的资金操作继续遵循 payout、转账或提现本身的状态和幂等规则。

## 常见问题

#### 一个人有多个银行账户时需要多个联系人吗？不需要。保留一个联系人，按国家、货币和方法添加多个出金目的地。#### 为什么同名联系人没有自动合并？建议机制是保守的。如果存在多个候选，平台不会推断身份；请使用预览并选择保留联系人。#### timeout 后可以重试合并吗？不要盲目重试。合并不是幂等的；先读取联系人和建议，成功后源 ID 已不存在。#### 如何从资料页发送？在目的地卡片上点击发送。门户会打开 `/payouts/new?contact_id=...&destination_id=...` 并带上目的地上下文。#### 其他账户能读取我的目的地吗？不能。读取和写入只允许当前已认证账户。#### 删除目的地后会怎样？只删除该目的地；联系人和其他目的地仍然保留。#### 使用新受益人姓名调用已保存的出金目的地时会怎样？如果姓名唯一匹配一个联系人，出金目的地会移动到该联系人。同名再次发送会保留现有目的地；重名不明确时不会移动。#### 加密货币或 CBPay 目的地会重新归类吗？不会。重新归类仅适用于出金目的地。#### 合规审核中的出金何时保存？启用 `save_contact` 后，在审核通过时保存。默认值为 `true`；QR 出金永远不会自动保存。#### 联系人有多个账户时如何选择确切账户？使用 `expand=destinations` 列出联系人，取得所选出金目的地的 `destination_id`，并将其作为 `beneficiary_destination_id` 与 `beneficiary_contact_id` 一起发送。省略该字段会使用最近的兼容账户；空白值返回 `400`，不可用账户返回 `422 no_saved_destination`。## 转账创建的联系人与隐私

`POST /v1/transfers` 自动保存联系人时，会保留收款人的可见名称和账户
链接。只有在本次请求中使用同一个值识别收款人时，才会保存 `email` 或
`phone`：`to_email`、`to_phone`，或一个自身有电话号码且没有账户链接的
`to_contact_id`。如果使用 `to_account_id`、别名、二维码、已链接联系人或
收款链接，联系人可以不包含这两个字段，即使请求正文带有它们。联系人仍
然可以用 `to_contact_id` 转账。

这适用于 `GET /v1/contacts`、`GET /v1/contacts/{contactID}` 和
`GET /v1/me/search`：没有 `email` 或 `phone` 的转账联系人不能用收款人的
邮箱或电话搜索，但仍可按名称搜索并用于下一次转账。

在此规则之前由转账创建的联系人保留名称和账户链接，但不再显示收款人的
邮箱或电话。

## 保持联系人链接

编辑联系人时，`PATCH /v1/contacts/{contactID}` 会保留转账创建的账户链接。
发送新的电话号码时，如果该号码匹配账户，链接可能会改变。空号码或没有
匹配的号码不会删除由该联系人已保存的 CBPay 目的地支持的链接。

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"display_name":"Carlos Soto","favorite":true}'
```

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "has_cbpay": true,
  "cbpay_account_id": "389d34a3-6c61-4782-b822-95ac173068dc",
  "source": "transfer",
  "favorite": true
}
```

#### 没有邮箱或电话的联系人还能使用吗？
可以。通过 `to_contact_id` 使用其链接的 `cbpay_account_id`；联系人不需要
暴露收款人的邮箱或电话。
