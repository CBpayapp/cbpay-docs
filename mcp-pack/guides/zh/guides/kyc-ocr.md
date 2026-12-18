---
title: "KYC 与 KYB 验证 — operations"
description: "通过托管向导完成身份验证：表单、OCR 校验的证件与视频活体检测——适用于您自己的账户以及您的客户"
slug: zh/guides/kyc-ocr
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/kyc-ocr
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

## 一次验证通行所有产品（可复用身份）

客户已批准的验证就是其在 CBPay 内的**唯一身份**：在任何其他产品中，您都无需重新录入其数据或重新上传其证件。

```mermaid
flowchart LR
    verif["已批准的验证<br/>(submission_id)"] -->|"verification_id"| banking["第三方银行用户<br/>POST /v1/banking/third-parties"]
    verif -->|"cardholder.verification_id"| card["为指定人员发卡<br/>POST /v1/cards"]
    verif -.->|"同一模式"| future["未来产品"]
```

- **第三方银行服务**：`POST /v1/banking/third-parties` 需要该第三方一条**已批准**验证的 `verification_id`。类型（`INDIVIDUAL`/`COMPANY`）由验证种类决定（KYC ⇒ 个人，KYB ⇒ 企业），数据（姓名、邮箱、地址）会从已验证的档案自动填充，且已校验的证件会自动重新递交给银行服务提供方（响应中的 `documents_synced`）。详见[银行服务](https://docs.cbpayapp.com/zh/guides/banking#third-party-banking-users-companies-only)。
- **为指定人员发卡**：`POST /v1/cards` 使用个人 `cardholder` 时，需要该人员**已批准 KYC** 的 `cardholder.verification_id`。持卡人的身份和证件来自该验证；您只需补充发卡方专属字段（`occupation`、`salary_usd`）。详见[卡片](https://docs.cbpayapp.com/zh/guides/cards)。
- **您自己的账户**：您已批准的入驻验证同样可以复用——在创建您的银行客户档案或首张卡片时，缺失的数据和证件会从您的验证中自动填充。

请求中显式提供的字段**始终优先于**自动填充。

> **重要**
若第三方没有已批准的验证，银行注册和指定人员发卡都会返回 `422 verification_required`。请先完成验证（托管链接或 API 数据方式），再将已批准的 `submission_id` 作为 `verification_id` 使用。
## 合规报告（仅 KYB）

对于每一条 KYB 验证，您都可以下载**签名的合规报告**（PDF，可作为提供给您自己审计方的证据）：

```bash
curl -o report.pdf https://api.qbank.cl/platform/v1/kyb/submissions/{submission_id}/report \
  -H "Authorization: Bearer <token>"
```

该报告免费（该服务在创建验证时已计费）。

## 验证报告（PDF + JSON）

除处理方的报告外，每条已决定的 KYC 或 KYB 提交件都有由平台生成的**验证报告**。它是完整的档案，而不是摘要：已验证身份（个人或企业）、申报的经济概况、风险声明、脱敏的银行账户、决定生命周期、带证件校验结果的证件、活体检测、**带各自筛查的关联方**（KYB）以及含每一条匹配明细的 AML/CFT 筛查——全部附完整性哈希和公开验证码。支持两种格式（`?format=pdf|json`，默认 `pdf`）和三种语言（`?lang=en|es|zh`，默认 `en`）。它是免费的：这是对您已付费验证的读取。

报告章节：

| 章节 | 内容 |
|---|---|
| 主体 | 已验证身份：个人（证件、国籍、税务居住地、职业）或企业（注册、成立、司法辖区、ISIC 行业、网站） |
| 经济概况 | 资金来源、业务关系目的、预期交易量与收入、预期链 |
| 声明 | 申报的风险问答（货币服务、第三方资金、高风险活动、禁止国家） |
| 银行账户 | 银行、持有人及**在来源处即已脱敏**的账号（绝不完整展示） |
| 证件 | 类别、文件、状态、校验结果、评分、校验时间与拒绝原因。当提供商交付证件照片时，PDF 会加入**身份证件照片**（若无则省略该区块） |
| 活体检测 | 按角色（持有人、UBO N）：结果、门槛、活体 / 防伪 / 人脸相似度评分。**每个会话一行** —— 同一主体可能既有开通门槛检测 `gate`，也有一次或多次后续证据补录 `media_recapture`，每个会话都有各自的 `session_id` 与 `purpose`。存在可用媒体时 PDF 嵌入自拍/手势帧；JSON 仅声明元数据（`has_selfie`、`has_video`、`frame_gestures`、哈希），不含 URL |
| 关联方 | 仅 KYB：UBO、控制人与签署人，每位均含身份、持股、其证件、**其全部活体检测会话**（`liveness_sessions[]`）以及**各自的 AML/CFT 筛查** |
| AML/CFT 筛查 | 风险等级、指标、含别名的匹配项、带来源与有效期的制裁名单、PEP 职位、RCA 关联与负面媒体。存在筛查时 PDF 结尾包含完整 AML/CFT 附录（归属声明与数据源） |

> **注**
**活体检测按会话计数，而不是按主体计数。** `gate` 会话是开通入驻的门槛检测——
通常只带自拍照。`media_recapture` 会话是后续的证据补录，携带完整素材包
（自拍 + 每个手势一帧 + 视频）。以 `outcome: "FAIL"` 结束的 `media_recapture`
依然重要——它可能是唯一带可用视频的会话——因此请**遍历整个 `liveness[]`
数组**，而不是只读取 `liveness[0]`；主体当前的判定始终以 `gate` 会话的
`outcome` 为准。在 KYB 中，`parties[].liveness`（单数）出于兼容性保留，
始终指向该关联方的 `gate` 会话，而 `parties[].liveness_sessions[]` 携带该
关联方的全部会话。对于已获批但会话从未获得服务方结论的档案（历史流程），
会话显示 `status: "completed"`、`outcome: "approved"`，原因 `admin_decision`
（即案件决定），不虚构评分或 gate 结果。
> **注**
**如何阅读该 PDF。** 报告首页为**可导航封面**：索引卡片包含图标、标题与页码，
**可点击**并跳转到对应章节。每个章节都带有自己的图标与强调条（与 AML/CFT 报告一致的
视觉语言），证件照片与活体检测照片保持真实比例，任何标题都不会单独留在页面底部。
AML/CFT 附录中的负面媒体条目带有**“查看来源”**标签，结尾处的公开验证链接可点击——
出于安全考虑**仅嵌入 `http` 与 `https` 链接**，其他协议一律丢弃，文本保持不可
点击。
### 您的第三方（企业账户）

```bash
# 西班牙语 PDF
curl -o report.pdf "https://api.qbank.cl/platform/v1/kyb/submissions/{submission_id}/verification-report?lang=es" \
  -H "Authorization: Bearer <token>"

# JSON（与 PDF 内容相同）
curl "https://api.qbank.cl/platform/v1/kyc/submissions/{submission_id}/verification-report?format=json" \
  -H "Authorization: Bearer <token>"
```

第三方的报告是**完整的**：AML/CFT 部分包含风险等级、指标和匹配项（名称、制裁名单、PEP、负面媒体）。您对客户执行尽职调查，这份报告就是您的证据。

`format=json` 响应（结构摘要——PDF 由同一模型渲染）：

```json
{
  "report_id": "IDR-C3D4E5F6A7B8",
  "kind": "kyb",
  "scope": "third_party",
  "generated_at": "2026-07-27T19:04:11Z",
  "generated_by": "CBPay",
  "language": "es",
  "aml_detail": true,
  "submission_id": "c3d4e5f6-a7b8-4c9d-0e1f-2a3b4c5d6e7f",
  "external_customer_id": "cust_789",
  "status": "approved",
  "risk_band": "low",
  "aml_decision": "no_match",
  "subject": {
    "type": "company",
    "name": "Importadora Andina SpA",
    "company": {
      "legal_name": "Importadora Andina SpA",
      "registration_number": "77.123.456-7",
      "incorporation_date": "2019-04-12",
      "incorporation_country": "CHL",
      "website": "https://andina.example",
      "countries_of_operation": ["CL", "PE"]
    },
    "address": { "city": "Santiago", "country": "CL" },
    "registered_address": { "line1": "Av. Apoquindo 1234", "city": "Santiago", "country": "CL" },
    "industry": { "code": "G4690", "label": "批发贸易" },
    "economic_profile": {
      "source_of_funds": "business_revenue",
      "primary_purpose": "supplier_payments",
      "annual_revenue_usd": "250000",
      "monthly_payments_usd": "40000",
      "expected_chains": ["tron", "ethereum"]
    },
    "attestations": [
      { "key": "att_money_services", "value": false },
      { "key": "att_high_risk_activities", "items": [] }
    ],
    "bank_account": {
      "bank_name": "Banco de Chile",
      "account_holder": "Importadora Andina SpA",
      "account_masked": "****4321",
      "country": "CL",
      "currency": "CLP"
    }
  },
  "parties": [
    {
      "source": "ubo",
      "index": 0,
      "kind": "ubo",
      "name": "Javier Villablanca",
      "person": {
        "first_name": "Javier",
        "last_name": "Villablanca",
        "date_of_birth": "1985-03-04",
        "nationality": "CL",
        "id_type": "national_id",
        "id_number": "12345678-9"
      },
      "address": { "city": "Santiago", "country": "CL" },
      "ownership_percent": "60",
      "has_ownership": true,
      "has_control": true,
      "documents": [
        { "category": "uboIdentity:0", "status": "validated", "outcome": "MATCH", "party_index": 0 }
      ],
      "liveness": {
        "role": "ubo:0",
        "session_id": "lv_e763e3465bf34f1dab826a263c1eaaaa",
        "purpose": "gate",
        "status": "completed",
        "outcome": "PASS",
        "passed_gate": true,
        "liveness_score": "0.86",
        "media": { "has_selfie": true, "has_video": false, "expires_in_sec": 900 }
      },
      "liveness_sessions": [
        {
          "role": "ubo:0",
          "session_id": "lv_e763e3465bf34f1dab826a263c1eaaaa",
          "purpose": "gate",
          "status": "completed",
          "outcome": "PASS",
          "passed_gate": true,
          "liveness_score": "0.86",
          "media": { "has_selfie": true, "has_video": false, "expires_in_sec": 900 }
        },
        {
          "role": "ubo:0",
          "session_id": "lv_4cdd3a82903940cebd8cc95a77cdacb3",
          "purpose": "media_recapture",
          "status": "completed",
          "outcome": "FAIL",
          "passed_gate": false,
          "liveness_score": "0.98",
          "reasons": ["challenge_review"],
          "media": {
            "has_selfie": true,
            "has_video": true,
            "frame_gestures": ["center", "turn_right", "smile"],
            "video_mime_type": "video/mp4",
            "expires_in_sec": 900
          }
        }
      ],
      "aml": {
        "screening_id": "d5f6a7b8-9c0d-4e1f-2a3b-4c5d6e7f8a9b",
        "risk_level": "no_risk",
        "sanctions": "clear",
        "pep": "clear",
        "adverse_media": "clear",
        "monitor": true,
        "matches_total": 0
      }
    }
  ],
  "documents": [
    {
      "category": "registration",
      "filename": "deed.pdf",
      "status": "validated",
      "outcome": "MATCH",
      "score": "0.97",
      "validated_at": "2026-07-26T14:02:00Z"
    }
  ],
  "liveness": [
    {
      "role": "ubo:0",
      "session_id": "lv_e763e3465bf34f1dab826a263c1eaaaa",
      "purpose": "gate",
      "status": "completed",
      "outcome": "PASS",
      "passed_gate": true,
      "liveness_score": "0.86",
      "media": { "has_selfie": true, "has_video": false, "expires_in_sec": 900 }
    },
    {
      "role": "ubo:0",
      "session_id": "lv_4cdd3a82903940cebd8cc95a77cdacb3",
      "purpose": "media_recapture",
      "status": "completed",
      "outcome": "FAIL",
      "passed_gate": false,
      "liveness_score": "0.98",
      "reasons": ["challenge_review"],
      "media": {
        "has_selfie": true,
        "has_video": true,
        "frame_gestures": ["center", "turn_right", "smile"],
        "video_mime_type": "video/mp4",
        "expires_in_sec": 900
      }
    }
  ],
  "aml": {
    "screening_id": "b7e1c2d3-4f5a-6b7c-8d9e-0f1a2b3c4d5e",
    "risk_level": "no_risk",
    "status": "no_hits",
    "monitor": true,
    "screened_at": "2026-07-26T14:05:12Z",
    "sanctions": "clear",
    "pep": "clear",
    "adverse_media": "clear",
    "screening_result": "no_hits",
    "indicators": [
      { "key": "ind_sanctions", "hit": false },
      { "key": "ind_pep", "hit": false },
      { "key": "ind_adverse_media", "hit": false }
    ],
    "subject_rows": [
      { "key": "legal_name", "value": "Importadora Andina SpA" }
    ],
    "matches_total": 0
  },
  "content_sha256": "9f2b4c…",
  "verification_code": "Bc3d4e5f6a7b84c9d0e1f2a3b4c5d6e7f9f2b4c6d8e0a1b3c5d7",
  "verification_url": "https://api.qbank.cl/platform/verify/reports/Bc3d4e5f6a7b84c9d0e1f2a3b4c5d6e7f9f2b4c6d8e0a1b3c5d7"
}
```

> **注**
如果该验证尚未关联 AML/CFT 筛查（较早的验证），首次下载会自动**免费**执行筛查。若此时筛查不可用，报告仍会生成，并带有 `"partial": ["aml_unavailable"]` —— 该部分绝不会被虚构。
### 关联方及其筛查（KYB）

在企业验证中，档案里的每一位 UBO、控制人与签署人都会作为一条 `parties[]` 记录输出，包含其完整身份、持股比例、归属于其的证件与活体检测，以及**开启持续监控的独立 AML/CFT 筛查**。`(source, index)` 组合是该关联方在档案内的稳定标识：它用于关联其证件（`uboIdentity:0`），也确保无论您下载多少次报告，其筛查始终是同一条。

关联方筛查是**免费**的（这是尽职调查义务，而非可计费产品），并处于持续监控之下：若某位 UBO 在入驻之后进入制裁名单，告警会自动出现。

> **注**
若下载时某关联方尚无筛查结果，报告仍会生成并带有 `"partial": ["party_aml_unavailable"]`，缺失的筛查会在后台执行：下一次下载即会包含。
### 您自己的入驻验证

```bash
curl -o report.pdf "https://api.qbank.cl/platform/v1/me/verification/report?lang=zh" \
  -H "Authorization: Bearer <token>"
```

在您自己验证的报告中，AML/CFT 部分为**汇总形式**（`aml_detail: false`）：您会看到每个类别的状态——`sanctions`、`pep` 和 `adverse_media` 为 `clear` 或 `under_review`——但不含匹配项明细。关联方的筛查同样如此：其 AML/CFT 部分也是汇总形式。档案的其余内容（身份、经济概况、证件、活体检测、关联方）均为完整版。

### 报告的公开验证

每份报告都带有 `verification_code`（印在 PDF 上，旁边有二维码）。任何人无需凭证即可确认其真实性：

```bash
curl "https://api.qbank.cl/platform/verify/reports/Bc3d4e5f6a7b84c9d0e1f2a3b4c5d6e7f9f2b4c6d8e0a1b3c5d7"
```

```json
{
  "valid": true,
  "type": "verification_report",
  "kind": "kyb",
  "status": "approved",
  "decision": "approved",
  "date": "2026-07-27",
  "issued_by": "CBPay"
}
```

公开页面仅确认类型、决定的当前状态、日期和签发品牌——绝不会显示主体数据。在浏览器中它会返回带有您品牌的 HTML 页面。

## 经典 OCR 证据与类别

文档校验仍采用保守的 fail-closed 规则。完成的条目可能包含 `ocr` 对象，
其中有逐字段值与置信度、检测日期、质量和欺诈信号，以及：

- 当存在 MRZ 证据时提供 `mrz.line1`、`mrz.line2`、`mrz.line3` 和
  `mrz.valid_checksum`。TD1 行会先针对 OCR 的补位或截断做长度规范化，
  然后仍执行 ICAO 校验。
- `failed_checks`：不含 PII 的 MRZ 失败校验列表；为空时省略。
- `engine_summary` 和提取出的 `fields` 映射。

引擎会规范化身份证正面/背面、居住证明以及 `uboIdentity:0` 这样的
UBO 索引类别。wealth/KYB v0 类别包括 `sourceOfWealth`、
`legalPresence`、`certificateOfGoodStanding`、`registerShareholder`、
`ownershipStructure`、`controlStructure`、`dividendEvidence`、
`financialStatements`、`compliance_report`、`amlPolicy` 和 `mlroCV`。
未知类别保持 `REVIEW`，绝不会变成 `MATCH`。补件时
`proofOfAddress`、`proofOfResidence`、`residenceProof` 和
`uboProofOfAddress` 属于同一个居住证明要求。

居住证明提取现在也识别城市行后面的州/ZIP 格式、以数字开头的街道，
以及地址、城市或国家标签在下一行继续的值。若文档提供签发方，结果
优先使用明确的银行或公司标签；否则才采用保守的信头匹配。持有人
RUT/姓名以及银行或文档标题不会被当作签发方。只有相邻地址支持时，
中等置信度的持有人结果才会升级。

日期只有通过日历范围和年份校验才会接受，因此带点的 RUT 不会被返回
为日期。数字日期有歧义时，LATAM 文档优先日-月；只有该解释不可能时
才使用月-日。只有一个明确、且不是到期日或出生日期的 PoA 日期可以
以 `0.8` 的置信度返回 `issue_date`；多日期、交易日期、到期日和出生
日期保持保守。复合标题中的日期标签以及后续的标签-值对也会被识别。

别名处理会把 `utility_bill` 映射为 `proofOfAddress`，并把已测量的
企业文档别名映射到规范的 KYB 类别。`DIRECTORS_REGISTRY` 和
`SHAREHOLDER_REGISTRY` 有意保持未知，因此仍处于 `REVIEW`。

资金来源函复用同样的保守规则：街道行与持有人的 RUT 配对时归属地址，
中等置信度的持有人仅在有相邻地址时升级，单一一义函件日期可返回 `0.8`
的 `issue_date`。`Mar 15 2026` 这类英文月份日期会被识别并做完整日历
校验。城市/州/ZIP 解析和签发方归属仍仅适用于居住证明。

KYC/KYB 仍只使用 `MATCH`、`REVIEW` 和 `NO_MATCH`。sidecar 不可用、证据
不可读、MRZ 校验失败以及任何 antispoof 帧失败，都会保持 `REVIEW` 或
按现有流程要求补件。OCR 完成会发送现有文档校验 webhook；不会新增公共
端点，也不会暴露提供方身份。

## Webhooks

| 事件 | 触发时机 |
|---|---|
| `kyc_verification_status_changed` / `kyb_verification_status_changed` | 提交件状态发生变化（覆盖整个生命周期：已接收、审核中、要求修改、已批准、已拒绝…） |
| `kyc_link_completed` / `kyb_link_completed` | 您的客户完成了一个托管链接 |
| `kyc_document_validated` / `kyb_document_validated` | 通过 API 上传的证件完成了 OCR 校验 |
| `kyc_liveness_completed` | 通过活体检测链接完成了活体检测 |

示例载荷（`kyc_verification_status_changed`）：

```json
{
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "kind": "kyc",
  "event": "approved",
  "submission_id": "c3d4e5f6-a7b8-4c9d-0e1f-2a3b4c5d6e7f",
  "external_customer_id": "cust_789",
  "status": "approved",
  "risk_band": "low",
  "decision": "approved"
}
```

您自己的入驻验证事件会带 `"self_onboarding": true` 而不是 `external_customer_id`。订阅方式与其他事件相同（参见 [Webhooks](https://docs.cbpayapp.com/zh/webhooks)）。

## 费用（由您的运营方配置，可以为 0）

| 服务 | 计费时机 |
|---|---|
| `kyc_verification` | 创建第三方 KYC 链接或提交件时 |
| `kyb_verification` | 创建第三方 KYB 链接或提交件时 |

费用从您的默认结算余额中扣除，创建失败时会退款，且**您自己的入驻验证永不计费**。重新发送处于开放状态的提交件以及活体检测链接均不会再次扣费。

## 错误

| HTTP | `error` | 原因 | 解决方案 |
|---|---|---|---|
| 400 | `idempotency_key_required` | 创建类 POST 未携带 key | 发送 `idempotency_key`（请求体或请求头） |
| 400 | `invalid_payload` | 缺少 `external_customer_id` 或其他必填字段 | 检查请求体 |
| 400 | `liveness_already_completed` | 活体检测已通过 | 无需处理 |
| 400 | `invalid_format` | 请求验证报告时 `format` 无效 | 使用 `pdf` 或 `json` |
| 400 | `invalid_language` | 请求验证报告时 `lang` 无效 | 使用 `en`、`es` 或 `zh` |
| 402 | `insufficient_funds` | 余额不足以支付费用 | 为账户充值后重试 |
| 403 | `verification_requires_2fa` | 新申请需要已确认的 TOTP 或已注册的通行密钥 | 注册一个因子后重试 `POST /v1/me/verification/link` |
| 403 | `verification_rejected_requires_admin` | 合规团队已拒绝该账户的 KYC/KYB | 联系管理员重新开放验证；不提供自助重新提交 |
| 403 | `verification_required` | 您的账户尚未通过自身的验证 | 完成您的[入驻](#your-own-verification-onboarding) |
| 403 | `company_account_required` | 个人账户尝试验证第三方 | 仅限企业账户 |
| 403 | `service_disabled` | 您的账户已禁用 `kyc` 服务 | 联系您的运营方 |
| 404 | `not_found` | 链接/提交件不存在或不属于您 | 检查 id |
| 410 | `invite_expired` | 托管邀请已过期 | 请求新链接；不要重试已过期的 bearer URL |
| 409 | `remediation_link_missing` | 同一 submission 没有可用的补件链接 | 为同一 submission 请求链接并使用新的幂等键 |
| 409 | `already_decided` | submission 已有最终决定 | 读取 submission；不要用新链接重新打开 |
| 409 | `idempotency_key_reused` | 幂等键属于其他 submission | 使用专属于此 submission 的键 |
| 422 | `company_docs_pending` | KYB 母案件没有企业文件，但关联方审核已完成 | 上传企业证据；案件会在规定等待后转人工审核 |
| 409 | `source_of_wealth_required` | 新 KYC submission 没有资金来源证据 | 上传证据后重新批准 |
| 404 | `verification_not_found` | 在没有已登记验证的情况下请求自己的报告 | 请先完成您的入驻验证 |
| 409 | `already_verified` / `self_verification_in_progress` | 已批准的账户又申请入驻链接，或已有验证进行中 | 无需处理，或完成该验证 |
| 503 | `verifications_unavailable` | 身份验证暂时不可用 | 稍后重试 |

## 常见问题

#### 为什么注册后不能立即创建付款？
每个账户在向外转出资金前都必须先通过身份验证（监管要求）。在此期间您可以入金（收款、加密货币充值、转入的内部转账）并探索 API。使用 `POST /v1/me/verification/link` 申请您的链接并完成它——批准后所有功能会自动解锁。
#### 为什么验证会要求我联系管理员？管理员可能停用了或关闭了账户，或者拒绝了账户的 KYC/KYB。在这些状态下，`POST /v1/me/verification/link` 不会重新提供或创建自助链接。必须先由管理员恢复账户或重新开放验证。#### 托管链接与通过 API 提交数据——该选哪个？
使用链接时，您的客户在向导中完成全部流程（表单 + 证件 + 活体检测），您完全不接触敏感数据。使用 API 数据方式时，您提交字段并通过预签名上传证件——如果您有自己的表单会很有用——但活体检测仍需要一个活体检测链接（它是摄像头流程，无法在服务器之间完成）。
#### 费用在什么时候计收，什么时候不计收？
在创建第三方链接或提交件时计费（正式模式）。不计费的情形：您自己的入驻验证、重新发送处于开放状态的提交件（相同的 external_customer_id）、活体检测链接、查询和证件操作。若创建失败，费用会自动退款。
#### 为什么我的个人账户不能创建链接？
第三方验证是面向集成方（企业账户）的 B2B 工具。个人账户只需要自己的入驻验证，它是免费的，位于 /v1/me/verification。
#### 合规团队要求补充更多证件——如何提交？
您会收到 `more_info_required`，提交件详情中带有 `pending_documents`。按本页的预签名 → 上传 → 确认流程上传每份证件；确认后提交件会返回审核队列。
#### 这能替代 AML/CFT 筛查吗？
不能：两者互为补充。身份验证用证据（证件、视频）证明身份；[AML/CFT 筛查](https://docs.cbpayapp.com/zh/guides/aml)则将该身份与制裁/PEP/负面媒体名单比对，并可对其进行持续监控。
#### 我可以在其他产品中复用客户的验证吗？
可以——这正是设计初衷：一条已批准的验证即为唯一身份。在注册第三方银行用户或为指定人员发卡时，将其 `submission_id` 作为 `verification_id` 传入：数据和证件会自动填充。参见[可复用身份](#one-verification-for-everything-reusable-identity)。
#### 验证通过或被拒绝时，我会收到邮件通知吗？
如果该验证是您自己账户的验证（自助入驻——如果您是从企业账户验证第三方，则不适用），当决定结果为已批准、已拒绝或需要补充材料时，您会在注册邮箱收到一封自动邮件。该邮件使用您所属机构的品牌样式（默认为 CBPay 品牌），出于安全和隐私考虑不会包含拒绝的具体合规原因，操作按钮会跳转到该机构的网站。如果您是在验证第三方（例如您的企业在验证某个客户或供应商），该第三方**不会**收到此邮件——此时的通知仍然是您已接入的 `kyc_status_changed`/`kyb_status_changed` webhook。
## 经典 OCR v2.13–v2.29 变更

本版本加强了经典 OCR 提取器，但不改变公共 API、webhook 名称或决定
词汇。`MATCH`、`REVIEW` 和 `NO_MATCH` 仍是唯一结果；不确定的证据仍会
进入 `REVIEW`。

| 版本 | 已验证的行为 |
|---|---|
| v2.13 | 当相邻地址支持同一持有人时，银行对账单中置信度中等的持有人可以升级。 |
| v2.14 | 可信的 MRZ 必须包含数字或填充符号签名，才会触发严格的 MRZ 校验。只有字母的单行不会被当作 MRZ 证据。 |
| v2.15 | 金融文件可以读取标签下一行的已验证值，单独成行的标签也可以与下一行配对。身份类别仍不使用此续行回退。 |
| v2.16 | 仅由文件标题、银行词或连接词组成的 `bank_name` 会被拒绝。仍要求至少一个真实词，因此 `Banco Estado` 等真实名称不会被误拒。 |
| v2.18 | 美国月在前的日期范围在两端日期有效且结束日不早于开始日时，可以提供结束日期。 |
| v2.19 | 仅含城市和 ZIP、没有州的单一居住证明行，可以以保守置信度提供 `city` 和 `postal_code`。 |
| v2.20 | 对账单中的孤立 `issue_date` 仅在缺少 `statement_date` 时复制到后者；明确的期间或范围优先。 |
| v2.21 | 对账单和资金来源文件中的带 `TOTAL` 锚点金额，在通过数字长度限制后可以提供 `balance`。 |
| v2.22 | 日期加固始终启用：识别带重音的到期/出生标签，遇到多种货币形式的交易金额时阻止日期加分，严格验证月份和闰年，并对美国日期范围使用相同保护。 |
| v2.23 | 城市/ZIP 提取会拒绝类似档案编号的词，以及西班牙语、英语和葡萄牙语中的完整月份 token。 |
| v2.24 | 当文本包含 `expired`、`expirado`、`expirada` 或 `birthday` 时，日期加分会被拒绝；交易金额还识别 `₹` 和 `INR`。这些拒绝规则始终启用（测试 110–111）。 |
| v2.25 | 城市/ZIP 候选会拒绝完整月份缩写 `JAN`、`OUT`、`DEZ`、`FEV` 和 `MAI`（测试 112）。 |
| v2.26 | 与持有人姓氏相同的单词姓氏后接七位 ZIP 时，不作为城市证据。会排除名字；复合候选、五位 ZIP、没有持有人以及姓氏优先顺序均不在该拒绝范围内（测试 113–114）。 |
| v2.27 | `ACCOUNTHOLDER`、`ACCOUNTOWNER` 和 `CUSTOMERNAME` 标签映射到 `holder_name`。仅在持有人类别中，缺失的 `holder_name` 可在 `V227` tuning flag 下继承 `full_name`；身份类别不适用（测试 115–117）。 |

| v2.28 | 三重持有人升级包含 R1：`holder_name` 置信度为 `0.65`，干净行中有唯一有效证件号，并有账户/地址证据且没有银行或金额文本时，持有人升至 `0.8`；R2 使用缺失持有人、账户以及 ±2 行区块中的唯一候选，并在同一窗口找到证件号，仅适用于银行文件。企业类别不适用。Flag `V228`；测试 119–123。 |
| v2.29 | 只有金额旁的货币符号与对应 ISO 代码一致，且没有其他竞争符号或代码时，货币置信度才升至 `0.8`。单独 `$`、竞争证据和无符号的 `CLP` 保持 `0.65`；tier-1 非 ISO 行为不变。Flag `V229`；测试 124–128。 |

运行手册中记录的 tuning flag 只会关闭附加加分。拒绝规则和校验始终
启用，因此关闭 flag 只会保持保守模式，不会恢复误报。OCV Unknown Watch
会统计低置信度、near-miss、人工 override 和单一阻断项。F3 回测结论为
**NO-MOVE**：测得数量和准确度不足以移动阈值；持有人改进项转入
F2-holder。城市误报计数和持有人取证信号仅属于内部监控细节。flag 矩阵
和回滚流程由内部 OCR 监控手册维护。

KYB v0 `wolfsberg` schema 要求 `legal_name` 和 `issue_date`（测试 118）。其银行信头
例外允许从银行函件信头提取机构名称作为 `legal_name`；不会把银行标题
当作客户或账户持有人。该内部 schema 不改变公共 endpoint、webhook、结果
或提供方身份。
