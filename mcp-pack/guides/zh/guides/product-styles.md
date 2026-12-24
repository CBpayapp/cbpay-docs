---
title: "Checkout 与 KYC/KYB 的产品样式"
description: "为托管式 Checkout 和 KYC/KYB 分别配置颜色以及浅色或深色主题"
slug: zh/guides/product-styles
lang: zh
source_url: https://docs.cbpayapp.com/zh/guides/product-styles
---
> **环境：** 测试 `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - 正式 `https://api.qbank.cl/platform` (`pk_...`).

## 此配置控制什么

企业账户可以为 Checkout 和 KYC/KYB 使用独立的视觉样式，同时共享品牌名称、徽标、网站、支持邮箱和页脚地址。你可以通过 API 配置；企业 owner 也可以在门户的**设置 → 样式**中配置。

API 和门户修改的是同一组账户设置：

- `styles.checkout` 控制通用 Checkout 页面和托管银行卡页面。
- `styles.kyc` 控制托管式 KYC/KYB 链接和验证向导。
- 每个产品有三个可选的基础颜色：`color_primary`、`color_header` 和 `color_accent`。
- 每个产品还可以在 `light` 和 `dark` 调色板中分别覆盖这些颜色。省略调色板块会保留已保存的值；调色板中的空字段会继续继承。
- `theme` 可为 `light`、`dark` 或 `""`，空值使用产品默认值：Checkout 浅色，KYC/KYB 深色。
- 徽标和符号属于共享账户品牌，不按产品重复上传。

> **注**
只有活跃企业账户可以读取这些设置，只有企业 owner 可以更新。个人账户返回 `403 company_account_required`；停用账户返回 `403 account_blocked`。
## 继承规则

渲染时，每个空值按以下顺序解析：

```mermaid
flowchart LR
  P[模式覆盖] --> B[产品基础值]
  B --> A[账户品牌]
  A --> O[组织品牌]
  O --> D[CBPay 默认值]
```

模式覆盖优先，然后是产品基础值、账户共享品牌、组织品牌，最后是 CBPay 默认值。此解析分别应用于 `color_primary`、`color_header`、`color_accent` 和 `theme`。`GET` 响应同时返回可编辑值和解析后的 `effective` 值，其中包含顶层颜色以及 `light`、`dark` 镜像。

在 `PUT /v1/account/branding` 中省略产品块表示保持不变。产品块中的基础颜色和 `theme` 会替换已保存的值。省略 `light` 或 `dark` 调色板会通过 read-modify-write 保留该模式；包含调色板会替换该模式，空字段只清除对应覆盖并恢复继承。

## 使用 API 配置

### 1. 保存共享品牌和产品样式

使用企业 owner 的凭证。以下示例让 Checkout 使用浅色主题，并让 KYC/KYB 使用其深色默认主题：

```bash
curl -X PUT https://api.qbank.cl/platform/v1/account/branding \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "brand_name": "ACME Corp",
    "website": "https://acme.example",
    "footer_address": "Av. Siempre Viva 123, Santiago, Chile",
    "support_email": "support@acme.example",
    "color_primary": "1A2B3C",
    "color_header": "2E2E2E",
    "color_accent": "A16207",
    "styles": {
      "checkout": {
        "color_primary": "1A2B3C",
        "color_header": "FFFFFF",
        "color_accent": "A16207",
        "theme": "light",
        "light": {
          "color_primary": "1A2B3C",
          "color_header": "FFFFFF",
          "color_accent": ""
        },
        "dark": {
          "color_primary": "0F172A",
          "color_header": "111827",
          "color_accent": "FBC140"
        }
      },
      "kyc": { "theme": "" }
    }
  }'
```

颜色必须是六位十六进制，可带或不带 `#`。文本限制为：`brand_name` 120 个字符、`website` 和 `footer_address` 各 200 个字符、`support_email` 254 个字符。PNG 徽标使用 base64，最大 512 KB、2000×2000 像素；省略字段表示保留，发送 `""` 表示删除。

成功的 `200` 响应返回完整的有效品牌：

```json
{
  "custom": true,
  "styles": {
    "checkout": {
      "color_primary": "1A2B3C",
      "color_header": "FFFFFF",
      "color_accent": "A16207",
      "theme": "light",
      "light": {
        "color_primary": "1A2B3C",
        "color_header": "FFFFFF",
        "color_accent": ""
      },
      "dark": {
        "color_primary": "0F172A",
        "color_header": "111827",
        "color_accent": "FBC140"
      },
      "custom": true,
      "effective": {
        "color_primary": "#1A2B3C",
        "color_header": "#FFFFFF",
        "color_accent": "#A16207",
        "theme": "light",
        "light": {
          "color_primary": "#1A2B3C",
          "color_header": "#FFFFFF",
          "color_accent": "#A16207"
        },
        "dark": {
          "color_primary": "#0F172A",
          "color_header": "#111827",
          "color_accent": "#FBC140"
        }
      }
    },
    "kyc": {
      "theme": "",
      "custom": false,
      "effective": {
        "color_primary": "#1A2B3C",
        "color_header": "#2E2E2E",
        "color_accent": "#A16207",
        "theme": "dark",
        "light": {
          "color_primary": "#1A2B3C",
          "color_header": "#2E2E2E",
          "color_accent": "#A16207"
        },
        "dark": {
          "color_primary": "#1A2B3C",
          "color_header": "#2E2E2E",
          "color_accent": "#A16207"
        }
      }
    }
  }
}
```

### 2. 读取设置后再显示预览

```bash
curl https://api.qbank.cl/platform/v1/account/branding \
  -H "Authorization: Bearer <token>"
```

使用 `styles.<product>.effective` 显示实际渲染结果，或使用 `effective.light` 和 `effective.dark` 镜像预览两种模式。编辑时使用同级基础颜色、`light`、`dark` 和 `theme` 字段。此 endpoint 不返回 PII。

## 在企业门户中配置

1. 使用企业 owner 账户登录。
2. 打开**设置 → 样式**，或直接打开 `/settings/styles`。页面默认打开**品牌**标签页，并支持 `/settings/styles?tab=checkout`、`/settings/styles?tab=kyc` 和 `/settings/styles?tab=domain` 等 deep-link。
3. 编辑共享品牌：名称、徽标、符号、网站、支持邮箱和页脚地址。
4. 使用**品牌**、**Checkout**、**KYC/KYB**和**域名**四个标签页。在对应标签页设置产品颜色，然后展开**浅色**和**深色**配置可选的模式调色板。域名尚未配置时，**域名**标签页显示未配置 badge。
5. 查看每个产品和模式的合并预览，然后保存。

此标签页仅对企业账户显示，并且更新权限仅限 owner。服务器始终负责最终授权判断。

验证向导的**完成**页面以及法律**条款**和**隐私**页面会继承验证流程中的 `?theme=`。不支持的值会 fail-closed 到深色；向导的浅色 tokens 会重新固定在 `.dark` 覆盖下，避免意外反转所选调色板。

## 变更何时生效

Checkout 在托管体验渲染时读取有效样式。因此，再次打开通用 Checkout URL 或托管银行卡页面时，会使用当前账户样式。

KYC/KYB 链接在创建时冻结有效品牌和产品样式。之后更新账户不会改变已经签发的链接；如果待验证客户需要新主题，请创建新链接。这样可以避免验证流程中途改变。

固定的 **Powered by CBPay** 披露始终显示，不能删除或重新着色。

## 状态与安全更新

| 状态 | 含义 | 操作 |
|---|---|---|
| `custom: true` | 账户至少有一个产品覆盖。 | 编辑原始字段，或清空字段以恢复继承。 |
| `custom: false` | 没有启用账户级产品覆盖。 | 查看 `effective` 了解继承结果。 |
| `theme: light` | 明确的浅色主题。 | 用于明亮的托管体验。 |
| `theme: dark` | 明确的深色主题。 | 用于深色的托管体验。 |
| `theme: ""` | 产品默认主题。 | Checkout 浅色；KYC/KYB 深色。 |

此 endpoint 不执行金融操作，也不会自动重试。请求超时时先读取资源，再发送更新。这是 read-modify-write API：省略某个模式可保留该模式，使用空字段发送该模式可只清除对应覆盖。

## 错误

| HTTP | 代码 | 解决方案 |
|---:|---|---|
| 400 | `invalid_color` | 发送六位十六进制，可带 `#`。 |
| 400 | `invalid_theme` | 发送 `light`、`dark` 或空字符串。 |
| 400 | `text_too_long` | 将指定文本缩短到文档限制。 |
| 400 / 413 | `invalid_logo`、`unsupported_logo`、`logo_too_large` | 发送不超过 512 KB、2000×2000 像素的 PNG。 |
| 401 | `unauthorized` | 更新凭证并以 Bearer token 发送。 |
| 403 | `company_account_required` | 使用活跃企业账户。 |
| 403 | `account_blocked` | 请授权运营人员恢复账户。 |

参阅[错误](https://docs.cbpayapp.com/zh/errors)了解通用响应 envelope。

## 常见问题

#### 可以让 Checkout 和 KYC/KYB 使用不同样式吗？
    可以。分别设置 `styles.checkout` 和 `styles.kyc` 即可；共享名称和徽标仍可用于两个产品。
#### 省略产品或其浅色/深色调色板会怎样？
    省略产品块不会改变它。省略 `light` 或 `dark` 块也会保留它。请包含对应块，并只将需要继承的字段设为空字符串。
#### 为什么空 theme 在两个产品中显示不同？
    空值表示产品默认值，而不是全局主题：Checkout 默认浅色，KYC/KYB 默认深色。
#### 修改样式会更新已经发送的 KYC 链接吗？
    不会。KYC/KYB 链接创建时会冻结快照。要使用新样式，请创建新链接。
#### 个人账户可以使用样式标签页吗？
    不可以。产品样式仅适用于活跃企业账户，门户更新权限仅限 owner。
#### 完成页面和法律页面会跟随所选主题吗？
    会。向导会把 `?theme=` 传给完成、条款和隐私页面。未知或无效值会 fail-closed 到深色。
#### 创建链接时需要发送 branding 吗？
    不需要。平台根据链接所属账户解析样式。创建 KYC/KYB 链接前，请先更新账户品牌。
