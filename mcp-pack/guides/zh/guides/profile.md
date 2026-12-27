---
title: "个人资料与安全"
description: "密码、已验证邮箱、用于收款的别名和二维码、头像、双重验证（短信/WhatsApp/邮箱/应用）、通行密钥，以及会话与安全活动管理"
slug: zh/guides/profile
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/profile
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

终端用户可管理的与**自己账户**相关的一切：登录凭据（密码和邮箱）、用于收款的公开身份（别名、二维码和头像）、双重验证（2FA）因子，以及对会话和安全活动的控制。这些功能全部位于 `/v1/me/*` 和 `/v1/auth/*` 下，并要求**用户会话**（JWT）；API key 不适用。

> **注**
本指南是用户 **2FA 因子与偏好**的归属页（短信/WhatsApp/邮箱、验证器应用、
恢复代码、通行密钥）。当 API 返回 `otp_required` 时您的集成需要处理的
**按操作 OTP 流程**（challenge → verify → `X-OTP-Token`）记录在
[安全与双因素认证（OTP）](https://docs.cbpayapp.com/zh/security-2fa)。
```mermaid
flowchart LR
    cred["登录凭据<br/>密码 · 邮箱"] --> acct["我的账户"]
    pub["公开身份<br/>别名 · 二维码 · 头像"] --> acct
    factors["2FA 因子<br/>短信 · WhatsApp · 邮箱 · 应用 · 通行密钥"] --> acct
    sessions["会话与活动"] --> acct
```

## 档案数据与已验证身份

`PATCH /v1/me` 用于更新档案数据（`display_name`、`tax_id`、`phone`、
`country`、`locale`）。`locale` 在 KYC 之后仍可编辑。见[语言与 locale](https://docs.cbpayapp.com/zh/guides/locale)。
但身份验证（KYC/KYB）**获批**后，姓名、税号和国家会
**自动由已验证的身份填充**——以验证确认的信息为准，而非自行申报的内容——
并且通过此端点变为**不可修改**：

```json
{
  "error": "identity_locked",
  "message": "display_name, tax_id and country come from your approved identity verification and cannot be changed here; contact support to update your verified identity"
}
```

如需更正已验证的数据（例如公司名称变更），请联系平台支持：需要重新验证
或由管理员执行运营层面的覆盖。`phone` 随时可通过其专属验证流程修改
（政策要求时会向旧号码发送 OTP）。

### 获批前更改国家

如果你的账户仍有开放的自有验证案件，调用 `PATCH /v1/me` 更改
`country` 会返回 `409 verification_in_progress`。请先完成或关闭该验证；
API 不会丢弃已经提交的证据。

如果只有尚未创建 submission 的开放托管链接，改为非空国家会成功。平台会
自动撤销旧链接并免费为新国家重新签发链接。清空国家会撤销开放链接，但不
会重新签发。响应返回更新后的账户；不要继续使用已撤销的 URL。

## 密码

### 修改密码（有会话时）

使用 `current_password` 和 `new_password` 调用 `POST /v1/me/password`。如果你的账户是通过社交登录创建、尚未设置过密码，将 `current_password` 留空即可设置第一个密码。修改密码会**撤销所有其他会话**，响应中会携带一个新的会话。

```bash
curl -X POST https://api.qbank.cl/platform/v1/me/password \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"current_password":"old-pass","new_password":"my-new-strong-pass"}'
```
### 找回密码（无会话时）

使用 `org` 和 `email` 调用 `POST /v1/auth/password/forgot`。无论账户是否存在，它**始终**返回 200 且响应体相同（绝不透露该邮箱是否已注册）。验证码发送到邮箱；若指定 `channel:"sms"`，则发送到已验证的手机号。

```bash
curl -X POST https://api.qbank.cl/platform/v1/auth/password/forgot \
  -d '{"org":"cbpay","email":"taylor@example.com"}'
```

然后使用 `code` 和 `new_password` 调用 `POST /v1/auth/password/reset`。该操作会撤销所有会话。
### 使用管理员发送的恢复链接

如果你是企业账户成员，且管理员发起了恢复流程，请使用发送到你邮箱的
链接。它会打开门户的 `/reset-password` 页面；将 URL 中的 `token`、组织
slug 和新密码提交到 `POST /v1/auth/password/reset-link`。链接只能使用
一次，60 分钟后过期。成功兑换后会验证邮箱、清除待注册状态并吊销所有会话。

```bash
curl -X POST https://api.qbank.cl/platform/v1/auth/password/reset-link \
  -H "Content-Type: application/json" \
  -d '{"org":"cbpay","token":"<token-from-email-link>","new_password":"my-new-strong-pass"}'
```
## 登录邮箱

邮箱可以更换，但**新邮箱始终需要验证**：验证码发送到新地址，只有确认后更换才会生效。这可以防止任何人将登录指向一个他并不控制的邮箱。

### 发起更换

使用一个最多 254 字节的简单 `new_email` 地址调用 `POST /v1/me/email/change`：
不得含显示名称、注释、引号或多地址，且域名必须包含点并格式正确。如果
2FA 策略要求，还需为 `email_change` 操作附带 `X-OTP-Token` 请求头。API
会在告诉你新邮箱是否可用**之前**先校验第二因素。使用已被占用的邮箱多次
尝试后，该接口会对任何邮箱返回 `429 too_many_attempts` 并带有
`Retry-After` 响应头，直到该时间过去。
### 用验证码确认

使用在新邮箱收到的 `code` 调用 `POST /v1/me/email/confirm`。旧邮箱会收到更换通知。
> **注**
更换邮箱**不会**影响你已绑定的社交登录（Google、Apple 等）：它们以提供方标识，而非邮箱。
## 用于收款的别名和二维码

每个账户都有两个**永久性**的公开标识，方便他人在 CBPay 账户之间向你转账：

- **个人资料别名** — `PUT /v1/me/alias` 会根据 KYC/KYB 已验证的显示姓名一次性生成永久别名。request body 可选；如果提供 `alias`，必须匹配由该已验证姓名派生的候选值。不能自由选择或重命名。它不同于阿根廷 CVU 的 `bank_alias`。
- **个人资料二维码** — `GET /v1/me/qr` 返回 `qr_token`、载荷 `cbpay:pay?to=<token>` 以及可直接渲染的 PNG。它只允许他人**向你转入**资金，因此永不变化。

即将付款的人可以先通过 `GET /v1/resolve?alias=taylor.code`（或 `?qr=<token>`）确认你的身份，该接口返回你的姓名、类型和头像。转账也可以直接使用该目标：

```bash
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"to_alias":"taylor.code","amount":"10.00","idempotency_key":"t-001"}'
```

`to_qr_token` 的用法相同（接受 token 或 `cbpay:pay?to=…` 载荷）。

## 头像

使用图片字节流调用 `PUT /v1/me/avatar`（JPEG、PNG 或 WebP，最大 512 KB；类型从内容自动识别）。`DELETE /v1/me/avatar` 可删除头像，`GET /v1/avatars/{accountID}` 用于预览展示。

响应包含 `avatar_url`：当图片已发布到公共 CDN 时，它是一个**无需认证即可加载的绝对 URL**（非常适合前端 — 直接放入 `` 使用）；此时 `GET /v1/avatars/{accountID}` 会以 `302` 重定向到同一 URL。

```json
{
  "status": "avatar_updated",
  "content_type": "image/png",
  "size_bytes": 20481,
  "avatar_url": "https://cdn.cbpayapp.com/public/avatars/1fa63bd1-…/9b1deb4d-…"
}
```

## Android 应用的设备完整性

Android 应用可以使用 **Google Play Integrity**，证明完整性报告属于预期的
组织和成员。nonce 只能使用一次，与 `org|email` 绑定，并在 5 分钟后过期。

```mermaid
sequenceDiagram
    participant App as Android 应用
    participant API as CBPay API
    participant Google as Google Play Integrity
    App->>API: POST /v1/auth/integrity-nonce {org,email}
    API-->>App: nonce + expires_in: 300
    App->>Google: 使用 nonce 请求完整性令牌
    Google-->>App: integrity_token
    App->>API: POST /v1/me/device-integrity {token, nonce}
    API-->>App: verdict + bound
```

### 获取 nonce

在向 Google 请求令牌前调用 `POST /v1/auth/integrity-nonce`。该接口不需要会话：

```bash
curl -X POST https://api.qbank.cl/platform/v1/auth/integrity-nonce \
  -H "Content-Type: application/json" \
  -d '{"org":"cbpay","email":"ana@example.com"}'
```

```json
{
  "nonce": "dGhpcyBpcyBhIGZha2Utbm9uY2UtZXhhbXBsZQ",
  "expires_in": 300
}
```

缺少 `org` 或 `email` 时返回 `400 invalid_request`；未知组织统一返回
`401 invalid_credentials`；同一 IP 每小时超过 60 次后返回 `429 rate_limited`。
### 向 Google 请求令牌

从 Android 应用的 Google Play Integrity 请求中发送 nonce。请将返回的令牌
与 nonce 一起保存；nonce 只能使用一次。
### 上报结果

使用用户会话调用 `POST /v1/me/device-integrity`：

```bash
curl -X POST https://api.qbank.cl/platform/v1/me/device-integrity \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"integrity_token":"integrity-token-from-play-api","integrity_nonce":"nonce-from-integrity-nonce-endpoint"}'
```

```json
{
  "checked": true,
  "verdict": "ok",
  "device_ok": true,
  "bound": true
}
```

每个成员每小时最多上报 12 次。只有 nonce 验证成功时 `bound` 才为 `true`。
没有 nonce 时报告仍会审计，但不能通过 enforcement 门禁。
### Verdict 对照表

| Verdict | 含义 | 处理方式 |
|---|---|---|
| `ok` | 令牌通过完整性检查 | 继续；enforcement 还要求 `bound: true` 且报告新鲜 |
| `device_basic` | 设备仅达到基本完整性级别 | 在受保护 payout 前使用受支持的应用/设备重新认证 |
| `app_unknown` | 无法识别应用 | 使用预期的 Android 应用重新认证 |
| `mismatch` | 令牌与预期应用或请求不匹配 | 使用新的 nonce 和令牌重新开始流程 |
| `error` | 无法评估令牌 | 获取新的 nonce 并重试认证流程 |
| `unchecked` | 报告未被检查 | 视为未验证并获取已检查的报告 |
| `nonce_invalid` | nonce 缺失、过期、已使用或不匹配 | 获取新的 nonce，并与新令牌一起提交 |

### 受保护的 payout

有 bound 认证历史的成员会话必须拥有最近 15 分钟内的新鲜
`verdict: ok`。API key，以及没有 bound 认证历史的 iOS、Web 或旧版应用会话
不受此要求影响。

如果 payout 返回：

```json
{
  "error": "integrity_required",
  "message": "fresh device attestation required: attest and retry"
}
```

不要创建新的 payout 或新的幂等键。重新执行 `/v1/me/device-integrity` 流程，
并使用**相同的幂等键**重试原 payout。

> **注**
Google quota 的默认上限是每天 10,000 次检查。达到 70% 和 90% 时通知 war
room；这些告警不会阻止请求。
## 双重验证（2FA）

CBPay 通过一次性验证码保护敏感操作。你可以按操作选择是否要求验证，以及通过**哪个渠道**：

| 渠道 | 验证码送达方式 | 说明 |
|---|---|---|
| `sms` / `whatsapp` | 发送到手机的消息 | 取决于渠道可用性 |
| `email` | 发送到已验证邮箱的邮件 | 要求邮箱已验证 |
| `totp` | 身份验证器应用（Google Authenticator、Authy） | 免疫 SIM 卡劫持；不发送任何消息 |

`GET /v1/otp/preferences` 显示你的生效策略（以及你所在组织的要求，后者是**下限**：你可以更严格，但不能低于它）。`PUT /v1/otp/preferences` 用于调整策略。**削弱** 2FA（关闭某个操作或降低渠道等级）需要先验证你当前的因子。

> **重要**
通过 `sms` 或 `whatsapp` 启用**登录** 2FA 前，你的手机号必须已**验证**（先完成任意
SMS/WhatsApp OTP 挑战：`POST /v1/otp/challenges` + verify）。号码未验证时 API 返回
`409 phone_verification_required` — 这样输错的号码不会把你锁在账户外。
### 身份验证器应用（TOTP）

### 注册

`POST /v1/me/totp/enroll` 返回 `otpauth://` 链接和二维码。在你的应用中扫描它。
### 确认

使用第一个验证码调用 `POST /v1/me/totp/confirm`。它会发给你 **10 个一次性备用码** — 请妥善保存，它们只显示这一次。
通过 `POST /v1/me/totp/recovery-codes` 可重新生成备用码，通过 `DELETE /v1/me/totp` 可移除该应用（两者均需要有效验证码）。

### 通行密钥（Passkeys）

**通行密钥**让你无需密码即可登录，使用设备的生物识别（Face ID、Touch ID、Windows Hello 或安全密钥）。

### 注册

`POST /v1/me/passkeys/register/begin` → 将 `options.publicKey` 传给 `navigator.credentials.create()` → 使用结果和一个名称（"Taylor's MacBook"）调用 `POST /v1/me/passkeys/register/finish`。
### 登录

使用 `org` 调用 `POST /v1/auth/passkey/login/begin` → `navigator.credentials.get()` → `POST /v1/auth/passkey/login/finish`。由于通行密钥本身已包含两个因子（设备 + 生物识别），此登录不再要求第二个验证码。
使用 `GET`/`DELETE /v1/me/passkeys` 可列出和移除你的通行密钥。你无法移除自己**唯一**的登录方式。

> **注**
通行密钥及其注册依赖于你所在组织已配置其域名；否则会返回 `passkeys_unavailable`。
## 会话与活动

- `GET /v1/me/sessions` 列出你的活跃会话（设备、IP、登录方式、当前会话标识）。`DELETE /v1/me/sessions/{id}` 关闭某一个会话；`POST /v1/me/sessions/revoke-all` 关闭除当前之外的所有会话。
- `GET /v1/me/security/events?from=&to=` 是你账户的安全历史记录：登录、密码或邮箱更换、因子的添加或移除。

此外，当你的密码或邮箱发生更改，或某个因子被添加/移除时，CBPay 会**向你发送邮件通知** — 这是你防范未授权访问的安全网。

## 常见错误

| 代码 | HTTP | 处理方式 |
|---|---|---|
| `invalid_password` | 403 | 当前密码不匹配 |
| `alias_already_set` | 409 | 别名已设定；它是永久性的 |
| `alias_taken` | 409 | 已验证姓名的所有候选别名都被占用；请联系支持，不要自行编造别名 |
| `invalid_request` | 400 | 提供的值不匹配已验证姓名派生的候选值；省略 body 或发送派生值 |
| `email_in_use` | 409 | 另一个登录已使用该邮箱 |
| `too_many_attempts` | 429 | 使用已被占用的邮箱尝试更改次数过多；等待 `Retry-After` 后重试 |
| `no_pending_email` | 409 | 没有待确认的邮箱更换；请重新发起 |
| `policy_locked_by_org` | 403 | 你所在组织强制要求该操作/渠道；无法削弱 |
| `totp_enrollment_required` | 409 | 在要求 `totp` 渠道之前需先注册应用 |
| `phone_verification_required` | 409 | 通过 SMS/WhatsApp 启用登录 2FA 前需先验证手机号（OTP 挑战） |
| `last_login_method` | 409 | 无法移除你唯一的登录方式 |
| `passkeys_unavailable` | 503 | 你所在组织未配置通行密钥 |
| `image_too_large` / `unsupported_image` | 413 / 415 | 头像最大 512 KB，JPEG/PNG/WebP |

#### 以后可以更改我的别名或二维码吗？
不可以。两者在设计上都是永久性的：它们是你用于收款的稳定身份。二维码只允许收款，因此分享它没有风险。
#### 我丢失了装有身份验证器应用的手机
在任何验证或登录中使用你的一个**备用码**（确认 TOTP 时获得的那些）。如果没有备用码，请使用另一个因子（通行密钥或密码 + 其他渠道）恢复访问，然后重新生成所有内容。
#### 更换邮箱会断开我与 Google/Apple 的连接吗？
不会。社交登录以提供方标识，而非邮箱，因此它们会继续正常工作。
### 首个因子在注册时完成

新注册必须使用[身份验证](https://docs.cbpayapp.com/zh/authentication)中的 `pending_token` 向导。
TOTP（`begin` → `confirm`）返回 10 个恢复码；短信（`begin` → `confirm`）
验证 E.164 手机号并创建首个会话。现有 `/v1/me/totp/*` 和
`/v1/me/passkeys/register/*` 仍用于后续管理。

## 可见名称的隐私

其他账户可以看到 `display_name`，因此它必须是名称。API 会拒绝本身是或
包含邮箱地址的值，也会拒绝仅为号码（例如电话或证件号码，可带常见标点，如
`+56 9 0000 0000` 或 `11.111.111-1`），且数字不少于七位的值。包含字母和
数字的名称，例如 `Taller Juan 912345678`，可以接受。

规则适用于 `POST /v1/auth/register`、值发生变化时的 `PATCH /v1/me`，
以及管理员的 `POST /v1/accounts` / `PATCH /v1/accounts/{accountID}`。
PATCH 重新发送已经保存的同一个名称不会失败。

```json
{
  "error": "invalid_display_name",
  "message": "display_name must be a name; an email address or a phone number is not allowed"
}
```

收到此 `400` 时，请向用户索取其姓名（或公司名称），然后用该值重试。
账户的 `display_name` 可以为空；集成不应假定名称总是存在，应显示
`Account` 等中性文本。

个人资料别名从可见名称派生。邮箱形式的名称或仅为电话/证件号码的名称不会
用于派生别名。
