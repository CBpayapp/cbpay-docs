---
title: "Payins"
description: "Cobra en moneda local y acredita el activo principal de la cuenta"
slug: es/guides/payins
lang: es
source_url: https://docs.cbpayapp.com/es/guides/payins
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

> **Importante**
**Se requiere identidad aprobada antes de cobrar con la cuenta autenticada.**
Una cuenta persona necesita KYC aprobado y una cuenta empresa necesita KYB
aprobado antes de crear un payin. Aplica a `POST /v1/payins` (QR, `card`,
`checkout`, `bank_transfer` y `fintoc`), `POST /v1/payins/collect/otp`,
`POST /v1/payins/collect` y `POST /v1/payins/deposit-accounts`, además de
cobros con tarjeta guardada y `POST /v1/subscriptions`. Sin aprobación, estas
requests responden HTTP `403 verification_required`.
> **Nota**
Este gate aplica a la creación autenticada de la cuenta. Las páginas públicas
de links ya creados siguen cobrables, los abonos pasivos ya recibidos siguen
procesables, la asignación operativa de org-admin sigue disponible y los
instrumentos de depósito creados por el sistema no se bloquean.
Un payin es un cobro fiat: tu cliente paga en moneda local y una cuenta
nueva USD-principal se acredita directamente en USD con 2 decimales. Las cuentas
existentes con USDT explícito conservan USDT. Si se configura otro asset, el neto sigue
la conversión post-crédito con tu **tasa de payin** (`payin_rate` en `GET /v1/rates`)
menos la comisión fija. Consulta [Payins QR — Compartir un link de pago](https://docs.cbpayapp.com/es/guides/payins-qr#compartir-un-link-de-pago).
Sea cual sea la modalidad, todos los caminos terminan igual — abono
automático + webhook:

```mermaid
flowchart LR
    qr["QR de cobro<br/>(BO, BR·PIX)"] --> pago["Tu cliente paga<br/>en moneda local"]
    hosted["Página de pago hosted<br/>(CL: fintoc)"] --> pago
    card["Pago con tarjeta 3-D Secure<br/>(BO: card)"] --> pago
    anunciada["Transferencia anunciada<br/>(CL, PE, MX, PY, US)"] --> pago
    clabe["Cuenta dedicada CLABE / CVU<br/>(MX, AR)"] --> pago
    pago --> conv["Conversión FX a tu<br/>payin_rate − fee fijo"]
    conv --> credito(("Abono USD al saldo principal"))
    credito --> wh["Webhook payin_credited"]
```

## 1. Descubre los corredores disponibles
Los países, monedas y modalidades disponibles los define CBPay.
Consúltalos siempre por catálogo:

```bash
curl https://api.qbank.cl/platform/v1/payins/methods \
  -H "Authorization: Bearer <token>"
```

```json
{
  "items": [
    { "country": "BO", "currency": "BOB", "method": "qr", "delivery": "push" },
    { "country": "CL", "currency": "CLP", "method": "fintoc", "delivery": "push" },
    { "country": "MX", "currency": "MXN", "method": "bank_transfer", "delivery": "push" }
  ],
  "meta": { "retrieved": 3 }
}
```

`delivery` indica cómo se confirma el pago del lado de CBPay (notificación
del banco, sondeo o ambos) — no cambia nada en tu integración: tú siempre
recibes el webhook `payin_credited`.

Corredores y modalidades de cobro:

| País | Moneda | Modalidades |
|---|---|---|
| Chile | CLP | Página de pago hosted (`fintoc`), página de pago con tarjeta hosted (`card`), transferencia anunciada |
| Perú | PEN | Transferencia anunciada |
| México | MXN | Cuenta CLABE dedicada, transferencia anunciada |
| Bolivia | BOB / USD | Cuenta BOB dedicada (`bank_transfer`), QR de cobro, página de pago con tarjeta (`card`), cash anunciado presencial |
| Paraguay | PYG | Transferencia anunciada |
| Brasil | BRL o BOB (`qr`), BRL (`pix`) | QR PIX dinámico (BRL convierte a BOB); redirect PIX hosted |
| Argentina | ARS | Cuenta CVU dedicada, cash anunciado presencial |
| Venezuela | VES | Cobro activo (`c2p`), cash anunciado presencial |
| Ecuador | USD | Transferencia anunciada con despacho manual |
| Estados Unidos | USD | Página de pago con tarjeta internacional (`card`), transferencia anunciada, cash anunciado presencial (dos rieles: wire doméstico + SWIFT internacional) |

> **Nota**
**Venezuela (VES)**: el cobro activo está disponible mediante `c2p`. El
pagador genera una `claveDinamica` en la app de su banco y te la entrega; tu
integración la envía en el campo `otp` del collect. No existe una llamada
previa a `/collect/otp` para C2P. `debito_inmediato` no es un corredor vivo.
Los pagos salientes a Venezuela (`pago_movil`, `bank_transfer`) no cambian:
ver [payouts](https://docs.cbpayapp.com/es/guides/payouts-overview).
La disponibilidad puede variar; el catálogo (`GET /v1/payins/methods`) es siempre
la fuente de verdad. En una cuenta con USD como principal, el abono neto se registra
directamente en centavos USD. Los destinos no-USD configurados siguen la conversión posterior al crédito; el `payin_rate` cotizado y la comisión fija
siguen aplicándose. Los lotes payin se consumen
FIFO al aplicar el crédito. Si el
inventario habilitado no alcanza, la cotización existente sigue siendo
autoritativa y el faltante se registra como fallback spot con alerta operativa.
Si prefieres quedarte con tus cobros en otro saldo
(USDC, BTC o GOLD), configura `default_payin_asset` — ver
[el modelo de dinero](https://docs.cbpayapp.com/es/concepts/money-model#elige-en-que-saldo-se-acreditan-tus-payins).

- **Payins cash** - Entrega física anunciada con confirmación maker-checker.

## 2. Elige la modalidad y crea el cobro
Cada país tiene su propia modalidad de cobro. El request y la respuesta
real de cada una:

#### Chile

**Página de pago hosted (`fintoc`)** — recomendado: recibes una
`payment_url`; el pagador la abre y transfiere desde **cualquier banco o
billetera chilena** (Banco Estado, Santander, Mach, Tenpo, Mercado
Pago…). El pago se detecta y valida automáticamente — sin referencias
manuales.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "CL",
    "currency": "CLP",
    "method": "fintoc",
    "amount": "150000",
    "description": "Recarga pedido 8841",
    "idempotency_key": "topup-8841"
  }'
```

Respuesta `201`:

```json
{
  "payin_id": "7a2b…",
  "status": "pending",
  "reference": "7a2b…",
  "payment_url": "https://pay.fintoc.com/plink_K2zwNNSxPyx8w3GZ",
  "expires_at": "2026-07-08T18:48:25Z",
  "note": "share the payment_url with the payer; the deposit is credited automatically once the transfer is detected"
}
```

Comparte la `payment_url` con el pagador (link, redirección o WebView).
Cuando el pago se confirma, tu cuenta se acredita en USD y recibes el
webhook `payin_credited`. El monto CLP debe ser entero (el peso chileno no
usa decimales) y la sesión de pago vence en 24 horas por defecto. Un retry
con la misma `idempotency_key` devuelve el mismo payin y la misma URL —
nunca abre una segunda sesión de pago.

**Transferencia anunciada** (alternativa manual): anuncias el depósito
entrante y compartes la referencia con quien transfiere.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "CL",
    "currency": "CLP",
    "method": "bank_transfer",
    "amount": "500000"
  }'
```

Respuesta `201`:

```json
{
  "payin_id": "4f81…",
  "status": "pending",
  "reference": "CBJ6T3W9M2K5",
  "note": "include the reference in the transfer description so the deposit is credited automatically"
}
```

Cuando la transferencia llega, se matchea por la referencia en la glosa y tu
cuenta se acredita automáticamente. Si la referencia no viaja, el documento
del pagador la respalda — ver
[conciliación de una transferencia anunciada](#conciliaci%C3%B3n-de-una-transferencia-anunciada).

#### Perú

**Transferencia anunciada**, igual que Chile pero en soles:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "PE",
    "currency": "PEN",
    "method": "bank_transfer",
    "amount": "1800.00"
  }'
```

Respuesta `201`:

```json
{
  "payin_id": "6d20…",
  "status": "pending",
  "reference": "CBK7M2Q9X4T3",
  "note": "include the reference in the transfer description so the deposit is credited automatically"
}
```

La `reference` es un **código corto de 12 caracteres alfanuméricos** (cabe
en cualquier concepto bancario) y debe viajar en la descripción de la
transferencia para el match automático. Manda `payer_document` como
respaldo — ver
[cómo se concilia](#conciliaci%C3%B3n-de-una-transferencia-anunciada).

#### México

**Cuenta CLABE dedicada** (recomendado): creas una CLABE fija vinculada a
tu cuenta — todo SPEI que llegue a ella se acredita automáticamente, sin
referencias:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins/deposit-accounts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "country": "MX", "currency": "MXN" }'
```

Respuesta `201`:

```json
{
  "instrument_id": "a1d4…",
  "account_id": "…",
  "country": "MX",
  "currency": "MXN",
  "method": "bank_transfer",
  "instrument": "734180000151000006",
  "details": {
    "alias": "CBPay Example MXN Account",
    "bank_name": "Example Receiving Bank"
  },
  "status": "active"
}
```

`instrument` es la CLABE que compartes con tus pagadores. La creación es
gratis; cada depósito paga la comisión de payin normal. Los campos opcionales
`details.alias`, `details.bank_name` y `details.merchant_nit` aparecen cuando
los entrega el riel receptor (`merchant_nit` se usa en cuentas BO/BOB). Lista
tus cuentas con `GET /v1/payins/deposit-accounts`.
### Destinos de fondeo versus Banking

Cada destino de depósito tiene un `purpose` explícito:

- `fondeo` es el valor por defecto: convierte el fiat recibido a tu asset
  principal (USD es el saldo principal).
- `banking` mantiene el fiat local para pagos fiat y hoy solo funciona en
  `BO/BOB/bank_transfer`, `MX/MXN/bank_transfer` y
  `AR/ARS/bank_transfer`.

La respuesta de creación y `GET /v1/payins/deposit-accounts` incluyen
`purpose`. El slot es determinista por cuenta, corredor y propósito; repetir
la misma clave devuelve el recurso original con `idempotency_hit: true`.
`fiat_hold_local` es un fallback predeterminado para abonos sin instrumento asociado,
no un reemplazo del propósito explícito.
**Cuentas empresa y múltiples destinos de depósito.** Una cuenta empresa
puede crear múltiples cuentas de depósito inmutables en corredores
adicionales habilitados. Hoy los corredores adicionales son `MX`/`MXN`/`bank_transfer` (CLABE), `BO`/`BOB`/`bank_transfer` (cuenta receptora BOB) y `AR`/`ARS`/`bank_transfer` (CVU). Cada destino sigue ligado a la misma cuenta CBPay y las
transferencias entrantes se acreditan según el instrumento de destino. Las
cuentas persona conservan una cuenta por corredor, igual que los corredores
alternativos o anteriores.

La provisión de cuentas de fondeo empieza solo después de aprobar la
verificación propia: KYC para una persona o KYB para una empresa. El registro
no crea una cuenta de depósito. El alias que recibe el proveedor se genera en
el servidor a partir del nombre verificado de la cuenta.

Para crear una CLABE de empresa, envía una clave de idempotencia en el
body o en el header:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins/deposit-accounts \
  -H "Authorization: Bearer <token>" \
  -H "Idempotency-Key: company-clabe-001" \
  -H "Content-Type: application/json" \
  -d '{"country":"MX","currency":"MXN","method":"bank_transfer","idempotency_key":"company-clabe-001"}'
```

Una clave nueva responde `201` y crea un destino nuevo para el corredor
seleccionado. Repetir la
misma clave responde `200` con el instrumento original y
`idempotency_hit: true`; una repetición concurrente mientras sigue
en vuelo puede responder `409 idempotency_conflict`. Crear es gratis;
los payins posteriores conservan la comisión normal. El destino BOB es solo
receptor y se concilia push-first con sondeo de respaldo; no crea ni
selecciona una cuenta de origen
para el ruteo de payouts. Lista los
destinos con `GET /v1/payins/deposit-accounts?page=1&page_size=50`.

También puedes usar la **transferencia anunciada** puntual
(`POST /v1/payins` con `method: "bank_transfer"`, `country: "MX"`).

### Recuperar un claim ambiguo de cuenta de depósito

Si una solicitud de cuenta de depósito agotó el tiempo después de iniciar la
provisión, no crees una key nueva a ciegas. Consulta el claim durable con la
ruta del core usando la misma credencial con scope de cuenta:

```http
GET /v1/payins/deposit-accounts/idempotency?idempotency_key=<key>
```

La respuesta es `200` con `status: pending`, `not_found` o un claim completado
cuyo destino recuperado lleva `status: active` e
`idempotency_status: completed`. `pending` significa que la operación original
aún no está resuelta. Si falta la key de consulta responde
`400 invalid_payload`. La reconciliación de plataforma repite la key original
y nunca origina otro destino externo:

```http
POST /v1/org/payins/deposit-accounts/{instrumentID}/reconcile
```

Requiere credencial org-admin con `ops:write`. Si el claim no corresponde a un
instrumento MX/MXN/bank_transfer, la recuperación responde
`422 deposit_account_not_recoverable`. Una recuperación concurrente responde
`409 idempotency_conflict`. La adopción del platform-admin es una ruta separada
de último recurso, no un replay idempotente: si el instrumento ya no está
pending y es recuperable, responde el mismo `422`; para repetir el fence
verificado usa `reconcile`.

#### Bolivia

**Cuenta receptora BOB dedicada**: para el flujo de cuenta fija, usa la
[guía de Fondeo](https://docs.cbpayapp.com/es/guides/funding). Una cuenta
persona recibe un `instrument` estable por corredor; una empresa puede crear
instrumentos BOB adicionales con claves de idempotencia distintas. El pagador
transfiere BOB al número seleccionado y el abono se confirma push-first,
con el sondeo de extractos como respaldo. No
requiere anuncio ni referencia del pagador.

**QR de cobro** (estándar interoperable local): generas el QR y tu cliente
lo escanea con su app bancaria. Consulta la [guía de payins
QR](https://docs.cbpayapp.com/es/guides/payins-qr) para ver el request, la respuesta, los reintentos y
los errores.

**Página de pago con tarjeta (`card`)**: recibes una `payment_url` de un
checkout hosted con 3-D Secure — el pagador ingresa su tarjeta en una página
segura con la marca de tu organización y, si su banco lo exige, completa el
desafío de autenticación ahí mismo. Los datos de la tarjeta nunca pasan por
tu sistema ni por tu integración.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "card",
    "amount": "700.00",
    "description": "Recarga app",
    "customer": { "email": "pagador@ejemplo.com", "first_name": "Ana", "last_name": "Rojas" },
    "success_url": "https://tu-app.com/pago/ok",
    "failure_url": "https://tu-app.com/pago/error",
    "payer_reference": "cliente-7719",
    "idempotency_key": "recarga-7719"
  }'
```

Respuesta `201`:

```json
{
  "payin_id": "b41c…",
  "status": "pending",
  "reference": "b41c…",
  "payment_url": "https://api.qbank.cl/pay/cards/9f3XkT…",
  "expires_at": "2026-07-16T18:30:00Z",
  "note": "share the payment_url with the payer; the balance is credited automatically once the card payment is approved"
}
```

Comparte la `payment_url` (link, redirección o WebView). Para
`method: "card"`, `idempotency_key` es **obligatoria**: envíala en el body
JSON o como header `Idempotency-Key`. La plataforma registra la operación
antes de llamar al core; si la respuesta es ambigua, reintenta con la
**misma** clave para reconciliar el cobro original. Nunca crea un segundo
cobro en el core para ese retry: no generes una clave nueva para recuperar
el mismo pago.

Detalles del flujo:

- `customer` es un prefill **opcional** de los datos de facturación
  (`email`, `first_name`, `last_name`, `phone_number`, `address1`, `locality`,
  `administrative_area`, `postal_code`, `country` y `document` opcional — texto
  plano, máx. 50 para MDD 11; 120 para los demás campos); el pagador puede
  completarlos/corregirlos en la página. `administrative_area` es el estado/región
  de facturación: un código ISO 3166-2 (`US-CA`) o su sufijo (`CA`). `service_type`
  es un override top-level opcional de texto plano para MDD 90, máx. 120.

**Dirección de facturación — estado/región requerido según el país**: la
página hosted recolecta la **dirección de facturación completa** (nombre,
correo, calle, país, ciudad, estado/región y código postal). El campo
**estado/región** es **obligatorio siempre que el país de facturación tenga
subdivisiones ISO 3166-2** (por ejemplo Estados Unidos, Canadá, México,
Brasil o Chile): el pagador lo elige de una lista desplegable alimentada por
el catálogo de direcciones, y la página no envía el pago sin él. Si el país
no tiene subdivisiones en el catálogo, el campo se oculta. El valor viaja
como `administrative_area` (ISO 3166-2). La dirección de facturación se
valida **antes** de enviar el cargo a autorización: si está incompleta, o
falta el estado/región en un país que lo exige, el pago se rechaza con
`invalid_payload` y **no se crea ninguna autorización sobre la tarjeta**.

> **Nota**
Una autorización creada con una dirección de facturación incompleta puede
ser rechazada después al momento de la captura por el emisor. Recolecta
siempre la dirección de facturación completa — incluido el estado/región
cuando el país tiene subdivisiones — para que el pago pueda capturarse.
- `success_url` / `failure_url` (opcionales, https públicas) redirigen al
  pagador al terminar; sin ellas la página muestra el resultado final.
- `expires_at` (opcional, RFC3339, mínimo 5 minutos) define la vigencia de
  la sesión; el default es **60 minutos** y el máximo es **48 horas**. La
  API valida este valor antes de crear la sesión e incluye el vencimiento
  RFC3339 efectivo en las respuestas exitosas de tarjeta. Si vence sin pago,
  el payin pasa a `expired` y recibes el webhook `payin_expired`.
- El pagador tiene un número limitado de intentos; un rechazo del emisor le
  permite reintentar con otra tarjeta dentro de la misma sesión.

> **Nota**
**Clasificación estable de fallas de tarjeta.** La página hosted recibe
`failure_code` cuando falla un intento y lo traduce a un mensaje para el
pagador en inglés, español o chino. Los valores estables son `declined`,
`authentication_failed`, `provider_unavailable`, `invalid_data`,
`card_unavailable`, `expired`, `needs_review` y `unknown`. El texto histórico
`failure_reason` se conserva en la página por compatibilidad; las
integraciones deben usar el código estable y nunca el texto libre. Un resultado
`needs_review` es ambiguo: no envíes un pago nuevo ni inventes una clave de
idempotencia mientras sigue la conciliación.
- La aprobación es en línea: al aprobarse el cargo tu cuenta se acredita en
  USDT a tu `payin_rate` y recibes `payin_credited` — igual que cualquier
  otra modalidad.
- Un retry con la misma `idempotency_key` devuelve el mismo payin y la misma
  `payment_url`; nunca abre una segunda sesión de pago. Cuando se reutiliza
  una sesión abierta, la respuesta `200` incluye `session_reused: true`,
  la `payment_url` existente y su `expires_at`.
- **Reutilización de sesión de tarjeta**: cuando no envías
  `stored_card_id`, un nuevo `method: "card"` reutiliza una sesión abierta
  `pending` o `challenge` de la misma cuenta, país, moneda, monto y
  `payer_reference` normalizado. Si no envías `payer_reference`, se usa
  `customer.email` como identidad de respaldo. La respuesta es `200` con
  `session_reused: true`, la `payment_url` existente y su `expires_at`; no
  se crea otro cargo ni otra sesión hosted. Sin una referencia o email
  confiable, se crea una sesión nueva.
- Una cuenta puede tener como máximo **10,000 sesiones de tarjeta abiertas**.
  Al alcanzar el límite, solo se pueden desalojar sesiones `pending` sin
  intentos. Si no se puede liberar un cupo, la API responde
  `429 too_many_open_card_sessions`; es un límite de la cuenta, no una señal
  para reintentar al proveedor.
- La página hosted solicita el capture context del proveedor de forma
  diferida, cuando el pagador enfoca o hace clic en el campo del número de
  tarjeta, no al cargar la página. Así una página abandonada no consume un
  contexto del proveedor.
- Si el pagador ya guardó tarjetas contigo, la página se las ofrece sola:
  escribe su correo (primer campo), lo verifica con un código y paga con una
  de ellas sin re-digitarla — con "Recordar este dispositivo" no repite el
  código por 30 días. Detalle en
  [tarjetas guardadas](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions#el-pagador-descubre-sus-tarjetas-en-la-página-de-pago).
- Funciona también en USD (`currency: "USD"`).
- **Settlement diferido**: cuando la comisión de `payin_card` está
  configurada con `settlement_hours` sobre cero, un cobro aprobado confirma
  el payin como `credited` de inmediato — se emite el webhook
  `payin_credited` y el checkout cierra como pagado — pero el **saldo**
  queda disponible recién al llegar `settle_at` (RFC 3339, presente en las
  respuestas de create/GET/lista junto a `settlement_pending: true`), o
  antes si un org-admin lo libera manualmente; una vez liberado, el payin
  lleva `settled_at`. El webhook `payin_settlement_scheduled` se emite
  exactamente una vez al confirmarse el pago, con `status: "credited"` y
  los montos programados. La misma demora aplica cuando un
  [link de checkout](https://docs.cbpayapp.com/es/guides/checkout) o un
  [cobro POS](https://docs.cbpayapp.com/es/guides/qr-pos) se paga con tarjeta. Detalle en
  [comisiones — settlement de payins con tarjeta](https://docs.cbpayapp.com/es/concepts/fees#settlement-de-payins-con-tarjeta).

#### Paraguay

**Transferencia anunciada** en guaraníes: anuncias el depósito, tu pagador
transfiere (SIPAP interbancaria o transferencia interna del banco receptor)
con la referencia en el concepto, y el abono se detecta automáticamente.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "PY",
    "currency": "PYG",
    "method": "bank_transfer",
    "amount": "596000"
  }'
```

Respuesta `201`:

```json
{
  "payin_id": "8f41…",
  "status": "pending",
  "reference": "CBW4N8R2T6P9",
  "note": "include the reference in the transfer description so the deposit is credited automatically"
}
```

> **Nota**
Los guaraníes no usan decimales: anuncia el monto **entero exacto** que
transferirá tu pagador (ej. `"596000"`). La `reference` es un código corto
de 12 caracteres alfanuméricos — diseñado para el concepto SIPAP, que
acepta **máximo 20 caracteres sin caracteres especiales** — y ponerla en
el concepto asegura el match automático. Manda `payer_document` como
respaldo — ver
[conciliación de una transferencia anunciada](#conciliaci%C3%B3n-de-una-transferencia-anunciada).
#### Brasil
**QR PIX dinámico**: en Brasil, `qr` acepta `BRL` (recomendado) o `BOB`.
Con BRL, la plataforma convierte el monto del pagador a BOB con la tasa mid
vigente, sin spread en la cotización, y guarda la cotización para los replay.
BOB es la entrada directa avanzada.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BR",
    "currency": "BRL",
    "method": "qr",
    "amount": "120.00",
    "description": "Pedido 7719",
    "payer_document": "52998224725",
    "payer_phone": "+5511999990000",
    "payer_email": "payer@example.test",
    "expires_in": 1800
  }'
```

La respuesta trae `charge.qr_image` (PNG en base64), `charge.qr_image_url`, la
conversión BRL del pagador, `bob_charged` y `platform_quote`. No entrega
payload EMV para copiar y pegar:

```json
{"charge":{"our_reference":"77849505","qr_image":"<PNG en base64>","qr_image_url":"https://cdn.example.test/qr/77849505.png","conversion":{"amount":"120.00","currency":"BRL","rate":"0.50"},"expires_at":"2026-10-22T12:57:14.937Z","bob_charged":"240.00","platform_quote":{"quoted_currency":"BRL","quoted_amount":"120.00","charged_currency":"BOB","charged_amount":"240.00","rate_brl_per_usd":"5.0000000000","rate_bob_per_usd":"10.0000000000","rates_updated_at":"2026-10-22T20:00:00Z"},"status":"pending"}}
```

El pago llega a `credited` según el BOB recibido tras la confirmación autenticada
y la conciliación. Un monto BRL bajo `0.01 BOB` devuelve `422 amount_too_small`;
sin tasas devuelve `503 rates_unavailable`.

> **Nota**
El método `qr` genera un QR dinámico de un pago con el monto exacto embebido.
**Redirect PIX hosted**: crea un payin `pix` y redirige al pagador a
`payment_url`. El nombre y documento del pagador son obligatorios y el monto
mínimo es 1 BRL.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BR",
    "currency": "BRL",
    "method": "pix",
    "amount": "120.00",
    "payer_name": "Ana Torres",
    "payer_document": "52998224725",
    "idempotency_key": "br-pix-20261013-001"
  }'
```

La respuesta trae `payment_url` y parte en `pending`. Redirige al pagador a
la página hosted; la cuenta se acredita tras la confirmación firmada. Usa la
misma clave para recuperar el cobro original.

> **Nota**
Brasil admite ambos métodos: `qr` (QR PIX dinámico) y `pix` (redirect hosted).
El monto de `pix` usa BRL con hasta dos decimales y el mínimo es 1 BRL.
#### Argentina

**Cuenta CVU dedicada, cash anunciado presencial**: crea una CVU fija ligada a tu cuenta.
Para `AR/ARS/bank_transfer`, la plataforma exige el `bank_alias` direccionable
que quieres usar en el sistema bancario argentino:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins/deposit-accounts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "country": "AR", "currency": "ARS", "method": "bank_transfer", "bank_alias": "julieta.fernandez" }'
```

El alias debe tener 6–20 caracteres de `[A-Za-z0-9.-]` y al menos una letra.
El banco decide si está disponible; `422 alias_taken` es accionable, así que
elige otro alias. La respuesta incluye la CVU y, si el banco lo acepta,
`details.bank_alias`; `details.alias_error` explica por qué no se guardó el
alias solicitado.

Para fijar o renombrar el alias de una cuenta AR/ARS existente:

```bash
curl -X PUT https://api.qbank.cl/platform/v1/payins/deposit-accounts/<instrumentID>/bank-alias \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "bank_alias": "julieta.fernandez" }'
```

La respuesta devuelve `instrument_id`, `account_number`, `bank_alias` y
`updated`. Repetir el mismo valor devuelve `updated: false`. Un formato
inválido es `400 invalid_alias`; un riel no compatible es `422
alias_unsupported`; una provisión todavía pendiente es `409
deposit_account_not_recoverable`.

#### Ecuador

Para `EC/USD/bank_transfer`, sigue la guía específica de operaciones manuales:

- **Operaciones manuales USD de Ecuador** - Anuncia o confirma una transferencia USD, o confirma un payout pagado manualmente por un operador autorizado.
#### Estados Unidos

**Página de pago con tarjeta internacional (`card`)**: cobra en dólares con
tarjetas Visa, Mastercard, American Express, Discover y Diners emitidas en
cualquier país. Recibes una `payment_url` de un checkout hosted con 3-D
Secure y la marca de tu organización; los datos de la tarjeta se ingresan en
campos seguros del procesador embebidos en esa página y **nunca pasan por tu
sistema ni por tu integración**.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "US",
    "currency": "USD",
    "method": "card",
    "amount": "49.90",
    "description": "Plan Pro",
    "customer": { "email": "pagador@ejemplo.com", "first_name": "Ana", "last_name": "Rojas" },
    "success_url": "https://tu-app.com/pago/ok",
    "failure_url": "https://tu-app.com/pago/error",
    "save_card": true,
    "payer_reference": "cliente-7719",
    "idempotency_key": "plan-pro-7719"
  }'
```

Respuesta `201`:

```json
{
  "payin_id": "3ab7…",
  "status": "pending",
  "reference": "3ab7…",
  "payment_url": "https://api.qbank.cl/pay/cards/Kt9XmQ…",
  "expires_at": "2026-07-26T18:30:00Z",
  "note": "share the payment_url with the payer; the balance is credited automatically once the card payment is approved"
}
```

El contrato es el **mismo** que el de la página de tarjeta de Bolivia
(`customer` opcional, `success_url`/`failure_url`, `expires_at`, intentos
limitados, reutilización de sesión abierta por `payer_reference` o
`customer.email`, carga lazy del capture context y retry idempotente que
devuelve la misma `payment_url`). Diferencias propias del corredor internacional:

- El 3-D Secure lo ejecuta el procesador dentro de la página: si el emisor
  pide desafío, el pagador lo completa ahí mismo sin salir del checkout.
- La mayoría de los cargos se aprueba en línea; si el emisor deja el cargo
  en verificación, el abono se acredita en cuanto el rail lo confirma —
  recibes `payin_credited` igual, solo con unos minutos de diferencia.
- `save_card: true` + `payer_reference` guardan la tarjeta con el
  consentimiento del pagador para cobros posteriores (ver
  [tarjetas guardadas y suscripciones](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions)).
- Si el pagador ya tiene tarjetas guardadas, la página se las ofrece tras
  verificar su correo con un código (una sola vez por dispositivo si marca
  "Recordar este dispositivo", vigente 30 días) — paga con 3-D Secure sin
  re-digitar la tarjeta.

> **Nota**
El corredor de tarjetas internacionales se habilita por cuenta. Consulta
`GET /v1/payins/methods` — es la fuente de verdad de lo que tu cuenta
puede cobrar hoy.
**Transferencia anunciada (`bank_transfer`) — dos rieles: wire doméstico y SWIFT internacional**: cobra dólares
desde cualquier cuenta bancaria de EE. UU., con el mismo contrato de
transferencia anunciada de los otros países. El corredor US/USD publica
**dos instrucciones de depósito** a propósito — un riel doméstico (routing
number ABA) para pagadores que bancan dentro de EE. UU., y un riel
internacional (SWIFT/BIC a través de un banco corresponsal) para pagadores
que envían desde el extranjero. Anuncias el depósito una sola vez y la
respuesta trae ambos bloques — `deposit_instructions` (doméstico) y
`deposit_instructions_swift` (internacional) — cada uno con su propio QR
para copiar, así tu pagador elige el riel que su banco soporta:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "US",
    "currency": "USD",
    "method": "bank_transfer",
    "amount": "1250.00",
    "payer_name": "Acme Holdings LLC",
    "idempotency_key": "factura-1042"
  }'
```

Respuesta `201`:

#### Wire doméstico (ABA)

```json
{
  "payin_id": "8f4e…",
  "status": "pending",
  "reference": "CBM4X8Q2T7K9",
  "note": "incluye la referencia en la descripción de la transferencia para que el depósito se acredite automáticamente",
  "payer_source": "declared",
  "payer_name": "Acme Holdings LLC",
  "deposit_instructions": {
    "bank_name": "Partner Bank, N.A.",
    "account_number": "000123456789",
    "account_type": "checking",
    "holder_name": "CBPay Operations LLC",
    "holder_tax_id": "88-1234567",
    "routing_number": "021000021",
    "holder_address": "25 SW 9th Street, Suite 406, Miami, FL 33130, US",
    "reference_required": true,
    "qr_payload": "Bank: Partner Bank, N.A.\nAccount type: checking\nAccount number: 000123456789\nRouting number (ABA): 021000021\nHolder: CBPay Operations LLC\nHolder address: 25 SW 9th Street, Suite 406, Miami, FL 33130, US\nTax ID: 88-1234567\nAmount: 1250.00 USD\nReference: CBM4X8Q2T7K9",
    "qr_png_base64": "iVBORw0KGgoAAAANSUhEUgAA…"
  }
}
```

Para pagadores que bancan **dentro de EE. UU.**: un wire doméstico (o ACH)
con el `routing_number` (ABA). Este riel no tiene código SWIFT — las
transferencias domésticas de EE. UU. no lo necesitan.

#### SWIFT internacional (BIC)

```json
{
  "payin_id": "8f4e…",
  "status": "pending",
  "reference": "CBM4X8Q2T7K9",
  "note": "incluye la referencia en la descripción de la transferencia para que el depósito se acredite automáticamente",
  "payer_source": "declared",
  "payer_name": "Acme Holdings LLC",
  "deposit_instructions_swift": {
    "bank_name": "Partner Bank International",
    "account_number": "9870001234",
    "account_type": "checking",
    "holder_name": "CBPay Operations LLC",
    "holder_tax_id": "88-1234567",
    "swift": "PRTBPRI3",
    "bank_address": "200 Example Blvd, San Juan, PR 00901, PR",
    "intermediary_bank_name": "Intermediary Bank N.A.",
    "intermediary_bank_swift": "INTRUS33",
    "holder_address": "25 SW 9th Street, Suite 406, Miami, FL 33130, US",
    "notes": "Select Puerto Rico as the final beneficiary bank country",
    "reference_required": true,
    "qr_payload": "Bank: Partner Bank International\nAccount type: checking\nAccount number: 9870001234\nSWIFT: PRTBPRI3\nBank address: 200 Example Blvd, San Juan, PR 00901, PR\nIntermediary bank: Intermediary Bank N.A.\nIntermediary SWIFT: INTRUS33\nHolder: CBPay Operations LLC\nHolder address: 25 SW 9th Street, Suite 406, Miami, FL 33130, US\nTax ID: 88-1234567\nAmount: 1250.00 USD\nReference: CBM4X8Q2T7K9\nNote: Select Puerto Rico as the final beneficiary bank country",
    "qr_png_base64": "iVBORw0KGgoAAAANSUhEUgAA…"
  }
}
```

Para pagadores que envían **desde fuera de EE. UU.**: una transferencia
internacional SWIFT con el `swift` (BIC) y el banco corresponsal
(`intermediary_bank_name` / `intermediary_bank_swift`). El campo `notes`
lleva las indicaciones operativas que el banco emisor necesita para llenar
su formulario correctamente (aquí: qué país seleccionar como banco
beneficiario final) — muéstralo al pagador tal cual viene.

El pagador copia la `reference` (`CB…`) en el campo **memo / remittance**
de la transferencia, use el riel que use: es la señal que enlaza el abono
con tu anuncio (ver
[conciliación de una transferencia anunciada](#conciliaci%C3%B3n-de-una-transferencia-anunciada)).
En un wire de factura, usa `wire_reference`; la verificación pública devuelve sus bloques wire opcionales y payloads de QR.
`holder_address` es la dirección postal del titular de la cuenta — los
bancos de EE. UU. la piden en su formulario de wire, y el QR de cada riel la
incluye como línea "Holder address" cuando tiene valor (lo mismo para
`notes` como línea "Note"). `intermediary_bank_name` /
`intermediary_bank_swift` aparecen solo en el riel que recibe wires a través
de un banco corresponsal — muéstralos al pagador tal cual vienen; un wire
que los necesita y viaja sin ellos puede rebotar o llegar con monto menor.
Las instrucciones de depósito de EE. UU. son **obligatorias** en este
corredor: si tu organización todavía no las configuró, el anuncio responde
`422 deposit_instructions_unavailable` y no se crea nada (ver
[errores comunes](#errores-comunes)). Puedes previsualizar ambas cuentas de
destino sin anunciar con
`GET /v1/payins/deposit-instructions?country=US&currency=USD&method=bank_transfer`. Con el polling apagado o en `ManualOnly` sigue anunciado-only: el anuncio congela ambas instrucciones y `reference`; `confirm-received` registra evidencia sin abonar, otro god nombrado aprueba y cancelar nunca abona; admite `EC/USD` o `US/USD`.

## Cobro activo (pull)

Algunos corredores ofrecen un cobro pull donde el pagador autoriza un débito.
La cuenta debe tener su identidad aprobada antes del request.
### C2P de Venezuela

Para `VE/VES/c2p`, el pagador primero genera una `claveDinamica` en la app de
su banco. Tu integración envía ese valor como `otp`; no es un OTP que CBPay
devuelva y no existe un paso de solicitud de OTP:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payins/collect \
  -H "Authorization: Bearer <token>" \
  -H "Idempotency-Key: collect-2026-09-17-c2p-001" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "VE",
    "currency": "VES",
    "method": "c2p",
    "amount": "200.00",
    "payer_document": "V18184460",
    "payer_phone": "4244445566",
    "payer_bank": "0138",
    "otp": "123457",
    "idempotency_key": "collect-2026-09-17-c2p-001"
  }'
```

El request usa el contrato collect existente. `payer_document`, `payer_phone`,
`payer_bank` y `otp` son los datos que necesita el riel C2P; `otp` lleva la
clave dinámica generada por el banco. La respuesta conserva el shape actual y,
si se aprueba en forma síncrona, incluye `paid: true`, `provider_reference` y
los identificadores del payin acreditado. Al leer o listar después el payin, el campo top-level `payer_bank` aparece en este flujo collect (y en cargos checkout completados mediante pull) cuando el snapshot persistido del collect contiene un código bancario. En caso contrario se omite; resuelve el código al nombre visible con `GET /v1/payouts/banks`.

### Métodos pull basados en OTP

```bash
`POST /v1/payins/collect/otp` se usa solo cuando el método pull activo emite un
OTP antes del cobro. No forma parte del flujo C2P. Si lo llamas para C2P, la
API responde el `422 provider_rejected` público; no lo interpretes como un
cobro C2P fallido ni reemplaces C2P por `debito_inmediato`.
```

La plataforma evalúa al pagador antes de llamar al core. Un hold responde
`202 in_review` sin cobrar; reintenta el mismo request después de la
aprobación. Si la cuenta no está aprobada, el collect responde
`403 verification_required` antes de ejecutar el corredor. Un timeout o 5xx
no autoriza una operación nueva: conserva el mismo contexto de idempotencia y
sigue el estado de la operación. Revisa siempre
`GET /v1/payins/methods`, porque la disponibilidad puede cambiar.

## Link de cobro universal (`checkout`)

El link de cobro universal ahora tiene su propia guía, con el cotizador,
todos los rieles y los endpoints públicos:

- **Checkout** - Un solo link donde el pagador elige cómo pagar — fiat en todos los países activos, crypto, tarjeta o la app CBPay — liquidado en el saldo que elijas.

## Tarjetas guardadas y cobros recurrentes (tarjeta)

Las credenciales guardadas (COF) y las suscripciones agendadas ahora tienen
su propia guía:

- **Tarjetas guardadas y suscripciones** - Guarda tarjetas con consentimiento del pagador, cóbralas con un clic o sin el pagador presente, y agenda suscripciones recurrentes.

## Devoluciones (tarjeta)

Un cobro con tarjeta ya acreditado se devuelve total o parcialmente desde tu
saldo, con su asiento en la cartola, comprobante y webhook:

- **Devoluciones de cobros** - Devuelve total o parcialmente un cobro con tarjeta, anula un cargo del día y entiende cómo se aplica un contracargo.

## Conciliación de una transferencia anunciada
Una transferencia anunciada (`method: "bank_transfer"`) no tiene sesión de
pago: el pagador mueve la plata desde su propio banco, así que el depósito se
reconoce cuando llega. La conciliación corre en este orden y se detiene en el
primer acierto:
1. **`reference`** — el código de 12 caracteres en la glosa de la
   transferencia.
2. **Identidad verificada de la cuenta** — el documento reportado por el banco
   coincide con el RUT vigente verificado de la cuenta propia del anuncio.
3. **Rescate por documento declarado** — un `payer_document` declarado rescata
   un depósito del pool solo si coincide con ese RUT, monto y un único anuncio.
Las comparaciones de documentos ignoran puntos, guiones y dígitos verificadores.
En el match de cuenta pool, el nombre es solo informativo y el número de cuenta
queda fuera de esta regla de rescate; ninguno cambia las reglas normales.
> **Importante**
Si ninguna de estas reglas resuelve a **un** anuncio — por ejemplo, el
documento declarado no coincide con el RUT verificado, falta o es legacy, solo
coincide el monto o siguen existiendo dos anuncios posibles — el depósito
**no** se acredita por adivinanza: queda `unassigned` y tu operador CBPay lo
enruta. Nada se pierde; la plata ya está en la cuenta recaudadora.
### Identificar al pagador (opcional, recomendado)
`method: "bank_transfer"` acepta los datos del pagador. Todos los campos son
opcionales y aditivos — las integraciones existentes siguen funcionando igual:
| Campo | Se compara contra |
|---|---|
| `payer_document` | Documento declarado usado para el rescate por identidad verificada descrito arriba (puntos, guiones y dígito verificador se ignoran) |
| `payer_name` | Nombre del pagador, por tokens (`JUAN PEREZ` calza con `PEREZ JUAN SOTO`) |
| `payer_account` | Número de cuenta del pagador, por sus dígitos |
```bash Request
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "CL",
    "currency": "CLP",
    "method": "bank_transfer",
    "amount": "500000",
    "payer_document": "17438319-7"
  }'
```
```json Response 201
{
  "payin_id": "4f81…",
  "status": "pending",
  "reference": "CBJ6T3W9M2K5",
  "note": "include the reference in the transfer description so the deposit is credited automatically",
  "payer_source": "declared",
  "payer_document": "17438319-7"
}
```
`payer_source` viene SIEMPRE en la respuesta para que tu checkout sepa qué
pedirle al pagador:
| Valor | Significado |
|---|---|
| `declared` | Mandaste datos del pagador — el documento queda disponible para el match, pero el rescate automático exige que sea igual al RUT vigente verificado de la cuenta |
| `account_identity` | No mandaste pagador: se usa el RUT verificado de tu cuenta (el titular se deposita a sí mismo) |
| `none` | Sin identidad disponible — **insiste en la referencia**, es la única señal fuerte que queda |
> **Nota**
Un documento de menos de 5 caracteres o sin dígitos se descarta como señal
(no se puede distinguir de un monto o un código de banco). El anuncio se crea
igual y `payer_source` reporta la cobertura real.
> **Nota**
El banco de origen puede borrar la referencia. En un depósito propio, el RUT
verificado rescata solo si coincide con documento declarado, monto y un único
anuncio; si no, queda `unassigned` para ruteo manual.
### Monto mínimo viable para transferencias anunciadas — CBPay calcula por cuenta un mínimo local según la comisión fija y la tasa vigente. Bajo ese mínimo, `POST /v1/payins` responde `422 amount_below_minimum` e incluye el mínimo en el mensaje (por ejemplo, `amount must be at least 13.76 BOB for this corridor (fixed fee exceeds smaller deposits)`). Es el código reutilizado para payouts y transfers. Sin tasa, se omite la prevalidación y manda el guard del ledger. Un abono matcheado bajo el mínimo termina en `failed` con `failure.code: "amount_below_minimum"` visible y alerta a operaciones; un abono sin match queda `unassigned` para ruteo manual. Ambos resultados son idempotentes, sin reintento fútil ni webhook nuevo en v1.
### Reintentos e idempotencia
El anuncio acepta `idempotency_key` (en el body) o el header
`Idempotency-Key`. Un reintento con la MISMA clave devuelve el anuncio
**original** — misma `reference` — con `idempotency_hit: true` y HTTP `200`,
en vez de crear un segundo anuncio.

```bash Request (reintento)
curl -X POST https://api.qbank.cl/platform/v1/payins \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: topup-9912" \
  -d '{
    "country": "CL",
    "currency": "CLP",
    "method": "bank_transfer",
    "amount": "500000",
    "payer_document": "17438319-7"
  }'
```
```json Response 200
{
  "payin_id": "4f81…",
  "status": "pending",
  "reference": "CBJ6T3W9M2K5",
  "note": "include the reference in the transfer description so the deposit is credited automatically",
  "payer_source": "declared",
  "payer_document": "17438319-7",
  "idempotency_hit": true
}
```
> **Importante**
Dos anuncios vivos idénticos (misma cuenta, moneda, monto y pagador) son
justo el caso que la conciliación se niega a resolver: el depósito real
calza con ambos y queda `unassigned`. Por eso un POST **sin** clave reutiliza
un anuncio vivo idéntico en lugar de duplicarlo (también `200` con
`idempotency_hit: true`).
Para cobrar **dos pagos reales** del mismo monto al mismo pagador, manda una
`idempotency_key` distinta en cada uno — cada clave crea su anuncio con su
propia `reference`.
> **Nota**
Las claves son **únicas por cuenta y por operación lógica**: si reutilizas una
`idempotency_key` que ya usaste con OTRO método de payin (QR, checkout,
tarjeta), la API responde `409 idempotency_conflict` en vez de devolverte un
objeto que no corresponde.
### Instrucciones de depósito: a dónde transferir

En los corredores donde tu organización registró una cuenta de destino para
transferencias anunciadas (hoy Chile, Paraguay y Estados Unidos), la
respuesta del anuncio
incluye un bloque `deposit_instructions` — la cuenta bancaria exacta a la
que el pagador debe transferir, con el monto y la `reference` ya incrustados
en un QR para copiar:

```json Respuesta 201 (con instrucciones de depósito)
{
  "payin_id": "4f81…",
  "status": "pending",
  "reference": "CBJ6T3W9M2K5",
  "note": "incluye la referencia en la descripción de la transferencia para que el depósito se acredite automáticamente",
  "payer_source": "declared",
  "payer_document": "17438319-7",
  "deposit_instructions": {
    "bank_name": "Banco Ejemplo",
    "account_number": "001122334455",
    "account_type": "checking",
    "holder_name": "CBPay Operations SpA",
    "holder_tax_id": "77123456-7",
    "reference_required": true,
    "qr_payload": "Bank: Banco Ejemplo\nAccount type: checking\nAccount number: 001122334455\nHolder: CBPay Operations SpA\nTax ID: 77123456-7\nAmount: 500000 CLP\nReference: CBJ6T3W9M2K5",
    "qr_png_base64": "iVBORw0KGgoAAAANSUhEUgAA…"
  }
}
```

También puedes previsualizar la cuenta de destino **antes** de crear un
payin — útil para mostrarle al pagador a dónde tendrá que transferir una vez
que confirme:

```bash
curl "https://api.qbank.cl/platform/v1/payins/deposit-instructions?country=CL&currency=CLP&method=bank_transfer" \
  -H "Authorization: Bearer <token>"
```

```json Respuesta 200
{
  "deposit_instructions": {
    "bank_name": "Banco Ejemplo",
    "account_number": "001122334455",
    "account_type": "checking",
    "holder_name": "CBPay Operations SpA",
    "holder_tax_id": "77123456-7",
    "reference_required": true,
    "qr_payload": "Bank: Banco Ejemplo\nAccount type: checking\nAccount number: 001122334455\nHolder: CBPay Operations SpA\nTax ID: 77123456-7",
    "qr_png_base64": "iVBORw0KGgoAAAANSUhEUgAA…"
  }
}
```

En el corredor **US/USD** el preview devuelve **dos bloques**: el riel
doméstico bajo `deposit_instructions` y, cuando tu organización tiene
configurada la variante internacional, el riel SWIFT bajo
`deposit_instructions_swift` (mismo shape, con su propio QR). Los campos de
riel están ausentes (no vacíos) en los corredores que no los usan:

| Campo | Qué es |
|---|---|
| `routing_number` | Routing number ABA del banco destino — riel doméstico (`deposit_instructions`) |
| `swift` | SWIFT/BIC del banco destino — riel internacional (`deposit_instructions_swift`) |
| `bank_address` | Dirección registrada del banco destino |
| `intermediary_bank_name` | Banco corresponsal, cuando los wires llegan a través de uno |
| `intermediary_bank_swift` | SWIFT/BIC del banco corresponsal |
| `holder_address` | Dirección postal del titular de la cuenta (los formularios de wire de EE. UU. la piden) |
| `notes` | Nota operativa libre para el banco emisor (ej. qué país seleccionar como banco beneficiario final) |

```bash
curl "https://api.qbank.cl/platform/v1/payins/deposit-instructions?country=US&currency=USD&method=bank_transfer" \
  -H "Authorization: Bearer <token>"
```

```json Respuesta 200 (US)
{
  "deposit_instructions": {
    "bank_name": "Partner Bank, N.A.",
    "account_number": "000123456789",
    "account_type": "checking",
    "holder_name": "CBPay Operations LLC",
    "holder_tax_id": "88-1234567",
    "routing_number": "021000021",
    "holder_address": "25 SW 9th Street, Suite 406, Miami, FL 33130, US",
    "reference_required": true,
    "qr_payload": "Bank: Partner Bank, N.A.\nAccount type: checking\nAccount number: 000123456789\nRouting number (ABA): 021000021\nHolder: CBPay Operations LLC\nHolder address: 25 SW 9th Street, Suite 406, Miami, FL 33130, US\nTax ID: 88-1234567",
    "qr_png_base64": "iVBORw0KGgoAAAANSUhEUgAA…"
  },
  "deposit_instructions_swift": {
    "bank_name": "Partner Bank International",
    "account_number": "9870001234",
    "account_type": "checking",
    "holder_name": "CBPay Operations LLC",
    "holder_tax_id": "88-1234567",
    "swift": "PRTBPRI3",
    "bank_address": "200 Example Blvd, San Juan, PR 00901, PR",
    "intermediary_bank_name": "Intermediary Bank N.A.",
    "intermediary_bank_swift": "INTRUS33",
    "holder_address": "25 SW 9th Street, Suite 406, Miami, FL 33130, US",
    "notes": "Select Puerto Rico as the final beneficiary bank country",
    "reference_required": true,
    "qr_payload": "Bank: Partner Bank International\nAccount type: checking\nAccount number: 9870001234\nSWIFT: PRTBPRI3\nBank address: 200 Example Blvd, San Juan, PR 00901, PR\nIntermediary bank: Intermediary Bank N.A.\nIntermediary SWIFT: INTRUS33\nHolder: CBPay Operations LLC\nHolder address: 25 SW 9th Street, Suite 406, Miami, FL 33130, US\nTax ID: 88-1234567\nNote: Select Puerto Rico as the final beneficiary bank country",
    "qr_png_base64": "iVBORw0KGgoAAAANSUhEUgAA…"
  }
}
```

> **Nota**
El `qr_payload` del endpoint de preview no lleva las líneas `Amount`/
`Reference` (todavía no existe el payin); el que va embebido en un anuncio
real siempre las lleva, así el pagador puede pagar sin escribir nada a mano.
Ambos bloques del anuncio son una **fotografía congelada**: si tu operador
CBPay actualiza después una cuenta registrada, los anuncios ya vivos siguen
apuntando a la cuenta con la que se crearon — solo los nuevos toman el
cambio.
Los mismos bloques `deposit_instructions` (y `deposit_instructions_swift`,
cuando existe) se repiten en
`GET /v1/payins/{id}` y en el listado (`GET /v1/payins`), así tu front no
necesita cachearlo de la respuesta de creación. En corredores sin cuenta de
destino registrada, el campo simplemente está ausente — en ese caso muestra
la `reference` y pídele al pagador que use los datos bancarios habituales de
tu organización.

## Metadatos de cuenta dedicada e identidad del pagador

Los pushes acreditados en una cuenta de depósito dedicada exponen
`instrument_id`, un bloque `instrument` y el bloque `payer` del banco — forma
completa en la [guía de Fondeo](https://docs.cbpayapp.com/es/guides/funding#campos-de-instrumento-y-pagador-en-pushes-acreditados).
Filtra el historial con `?instrument_id=<uuid>`.
En payins `banking_funding` recibidos mediante un IBAN virtual, `GET /v1/payins/{id}` y `payin_credited` incluyen el `virtual_iban_id` receptor para atribución sin otra consulta; si no se resuelve, o es otro riel o legacy, se omite, y detalle y webhook llevan el mismo valor.
## 3. Recibe el abono

Cuando el pago llega (por cualquiera de las modalidades), tu cuenta se
acredita automáticamente y se emite el webhook `payin_credited`:

```json
{
  "payin_id": "9c2a…",
  "account_id": "…",
  "country": "BO",
  "currency": "BOB",
  "local_amount": "700.00",
  "fx_rate": "6.91",
  "rate_source": "lot",
  "usdt_credited": "100.302460",
  "fee": "1.000000"
}
```

`fx_rate` es tu `payin_rate` del momento del abono — la conversión se hace
exactamente a esa tasa: `usdt_gross = 700.00 / 6.91`. Cuando aparece,
`rate_source` indica el origen de la cotización (`lot`, `spot` o `rail`); un payin C2P de VE/VES usa `rail` cuando el mercado del riel configurado entrega la cotización. Los payins
históricos sin cotización cargada omiten el campo.

El objeto payin queda con el detalle completo:

```bash
curl https://api.qbank.cl/platform/v1/payins/9c2a… \
  -H "Authorization: Bearer <token>"
```

```json
{
  "payin_id": "9c2a…",
  "kind": "qr",
  "status": "credited",
  "payer_source": "bank_event",
  "match_method": "charge_link",
  "payer": {
    "name": "JUAN PEREZ",
    "document": "1234567",
    "account": "1000001"
  },
  "local_amount": "700.00",
  "fx_rate": "6.91",
  "rate_source": "lot",
  "usdt_gross": "101.302460",
  "fee": "1.000000",
  "usdt_credited": "100.302460"
}
```

## Estados

| Estado | Significado |
|---|---|
| `pending` | Cargo creado, esperando el pago |
| `credited` | Pago recibido y abonado en USD |
| `unassigned` | Depósito recibido sin match automático (lo asigna el administrador) |
| `expired` | El cargo venció sin pago |
| `failed` | El cobro falló |

> **Nota**
Un depósito que no se puede resolver a un único anuncio queda `unassigned`
hasta que el equipo de CBPay lo asigna a una cuenta (ver
[conciliación de una transferencia anunciada](#conciliaci%C3%B3n-de-una-transferencia-anunciada)).
Al asignarse, se acredita con la tasa y comisiones de la cuenta destino, y el
anuncio al que pertenecía se cierra.
> **Nota**
Cuando un cobro activo (QR o checkout) muere sin pago, el payin pasa de
`pending` a `expired` (o `failed`) automáticamente y recibes el webhook
[`payin_expired`](https://docs.cbpayapp.com/es/webhooks). No se mueve dinero: si quieres reintentar
el cobro, crea un payin nuevo.
## Consulta e historial

```bash
# Un payin
curl https://api.qbank.cl/platform/v1/payins/9c2a… \
  -H "Authorization: Bearer <token>"

# Historial con filtros: fechas, estado, país, método, tipo, devolución y búsqueda
curl "https://api.qbank.cl/platform/v1/payins?from=2026-07-01&to=2026-07-08&status=credited&country=BO&method=qr&kind=qr&refund_status=none&search=9c2a&page_size=50" \
  -H "Authorization: Bearer <token>"
```

`from`/`to` van en `YYYY-MM-DD` (zona horaria de tu organización); fecha inválida responde
`400 invalid_range`. `method` y `kind` acotan el riel y el tipo de payin,
`refund_status` acepta `none`, `partial` o `full`, y `search` hace una coincidencia
parcial sin distinguir mayúsculas/minúsculas sobre el ID del payin, la referencia
o la clave de idempotencia.

## Errores frecuentes

| HTTP | `error` | Qué hacer |
|---|---|---|
| 400 | `invalid_request` | Revisa `method` (qr, bank_transfer, fintoc, pix, card; collect va en su endpoint) |
| 400 | `idempotency_key_required` | El collect exige clave de idempotencia (débito real al pagador) |
| 403 | `service_disabled` | Payins no está habilitado para tu cuenta — ver [servicios](https://docs.cbpayapp.com/es/concepts/services) |
| 429 | `too_many_open_card_sessions` | La cuenta tiene 10,000 sesiones de tarjeta abiertas y no hay una sesión `pending` sin intentos que se pueda desalojar — completa o deja vencer una sesión existente antes de crear otra |
| 503 | `card_reuse_unavailable` | La plataforma no pudo verificar un cobro con tarjeta abierto existente — reintenta la misma solicitud con la misma clave de idempotencia; no crees otro cobro |
| 503 | `checkout_recovery_pending` | La opción de pago del checkout está en reconciliación — reintenta la misma materialización y no crees otra opción |
| 422 | `core_rejected` | El procesador rechazó el cargo; revisa el mensaje |
| 422 | `deposit_instructions_unavailable` | `bank_transfer` en un corredor que exige una cuenta de destino registrada (hoy CL, PY, US) y tu organización todavía no configuró una — contacta a tu operador CBPay |
| 502 | `core_unavailable` | No se pudo crear el cargo; reintenta la creación (no se cobró nada) |

> **Nota**
`GET /v1/payins/deposit-instructions` responde `404 not_found` cuando el
corredor no tiene una cuenta de destino activa configurada — trátalo igual
que el `422` de arriba: todavía no puedes mostrarle una cuenta al pagador.
## FAQ

#### ¿Cómo sé que un payin se acreditó?
Suscríbete a `payin_credited`: trae la tasa FX aplicada, la comisión y el
`usdt_credited` exacto. También puedes consultar `GET /v1/payins/{id}`.
#### Mi tarjeta no pudo verificarse con mi banco — ¿qué hago?
El pago puede haber fallado durante la verificación bancaria 3-D Secure. Se aceptan tarjetas internacionales emitidas en cualquier país en USD cuando el corredor de tarjetas está habilitado, incluidas Visa, Mastercard, American Express, Discover y Diners; no existe una lista de bloqueo por país emisor. Reintenta desde la misma sesión de pago. Si se agotan los tres intentos, solicita un nuevo enlace de pago. Selecciona el botón de información (i) junto al error para ver los detalles y revisa la [referencia de errores](https://docs.cbpayapp.com/es/errors).
#### ¿Qué tasa FX aplica a mi payin?
El `payin_rate` cotizado por `GET /v1/rates` y vigente al momento de
acreditar. Revisa `payin_rate_source`: `lot` significa que el inventario USDT payin habilitado respaldó la cotización, `spot` significa que se usó spot y `rail` significa que el riel C2P VE/VES configurado entregó la cotización ejecutable. Tu
spread acordado ya viene dentro de la tasa — nunca se itemiza.
#### ¿Los payins pueden caer en un saldo distinto de USDT?
Sí — configura `default_payin_asset` con `PUT /v1/settlement`. Las cuentas
nuevas acreditan directo en centavos USD. Las existentes con USDT explícito
conservan USDT; otro destino configurado usa el flujo de conversión post-crédito
y `conversion_status` reporta `done` o `pending_retry`.
#### ¿Qué pasa cuando un cobro (QR, checkout) expira sin pago?
Recibes `payin_expired` y el payin se cierra sin mover dinero. Crea un
cobro nuevo — nada se debitó ni acreditó.
#### El pagador transfirió un monto distinto al anunciado, ¿qué pasa?
La referencia sigue calzando con el anuncio, pero se acredita el monto que
llegó. Una transferencia que no resuelve a ningún anuncio queda `unassigned`
para conciliación; tu equipo CBPay puede asignarla manualmente al payin
correcto. Un anuncio bajo el mínimo responde `422 amount_below_minimum`; un abono matcheado termina `failed` con el mismo código en `failure`, mientras uno sin match queda `unassigned` para ruteo manual. No hay reintento fútil ni webhook nuevo.
#### Dos clientes anunciaron el mismo monto y ninguno puso la referencia, ¿a quién se le abona?
A nadie por azar. Si el documento del pagador no los distingue, ambos anuncios
quedan `pending` y el depósito queda `unassigned` para que el operador lo
enrute. Mandar `payer_document` en el anuncio es lo que convierte este caso en
un abono automático.
#### ¿Ahora tengo que mandar payer_document?
No — es opcional y nada se rompe sin él. Si lo omites, se usa el RUT
verificado de la cuenta (`payer_source: account_identity`), que cubre los
depósitos del propio titular. Mándalo cuando un tercero pague por tu cliente,
y muéstrale SIEMPRE la `reference` al pagador.
#### Reintenté el POST del anuncio, ¿creé dos anuncios?
No. Con `idempotency_key` (body o header `Idempotency-Key`) el reintento
devuelve el anuncio original con `idempotency_hit: true`. Incluso sin clave,
un POST idéntico a un anuncio vivo (misma cuenta, moneda, monto y pagador)
lo reutiliza — duplicarlo dejaría el depósito real `unassigned` por
ambigüedad. Manda claves distintas solo cuando de verdad quieras cobrar dos
veces.
#### ¿Cómo paga mi cliente de EE. UU. — wire doméstico o SWIFT internacional?
El corredor publica dos cuentas de destino a propósito, y tu pagador elige
el riel que su banco soporta: quienes bancan **dentro de EE. UU.** usan el
riel doméstico (`deposit_instructions`) con el `routing_number` (ABA) — un
Fedwire o ACH; quienes envían **desde fuera de EE. UU.** usan el riel
internacional (`deposit_instructions_swift`) con el `swift` (BIC), el banco
corresponsal (`intermediary_bank_name` / `intermediary_bank_swift`) y las
indicaciones de `notes` para el formulario del wire. Cualquiera sea el riel,
la `reference` (`CB…`) en el campo memo / remittance es lo que acredita el
depósito automáticamente. Un wire se reporta normalmente el mismo día hábil;
un ACH puede tardar de uno a tres días hábiles según el banco emisor — el
crédito y el webhook `payin_credited` ocurren en cuanto el banco reporta el
abono.
#### ¿Por qué el QR bancario es solo texto para copiar y no algo que mi app bancaria escanea?
Los bancos no comparten un estándar de QR común para cuentas de destino
arbitrarias (a diferencia de un QR de comercio en un checkout) — cada banco
codifica las transferencias de forma distinta, y la mayoría de las apps
bancarias no puede auto-completar una transferencia desde un QR de un
tercero. `qr_png_base64` renderiza los datos de la cuenta como QR
únicamente como **atajo de copiado en el celular**: el pagador lo escanea,
obtiene el texto multilínea (banco, cuenta, titular, monto, referencia) y lo
pega en el formulario de transferencia de SU banco — la transferencia la
confirma él mismo. No construyas un flujo de escanear-y-pagar alrededor de
esto; muéstralo junto a los campos en texto plano para que el pagador
siempre pueda escribirlos a mano.
## Plazo de liquidación de payins con tarjeta

En los payins con tarjeta, `settlement_hours` controla cuándo queda disponible el saldo después de confirmar el pago. Acepta `0` o un múltiplo de `24`: `0` deja el saldo disponible de inmediato, mientras `24` equivale a un día hábil de EE. UU. y `48` a dos. Los días hábiles son de lunes a viernes, excluyendo feriados federales observados de EE. UU., según la zona horaria de tu organización. Por ejemplo, viernes a las 15:00 más `48` horas liquida el martes a las 15:00 si no interviene un feriado; sábado más `48` horas también liquida el martes. Un valor como `27` se rechaza con HTTP `400 invalid_settlement_hours`. El pago se confirma de inmediato como `credited`; solo el saldo espera hasta `settle_at`. Los valores `settle_at` existentes y las configuraciones anteriores no múltiplo mantienen la semántica de horas calendario.

## Retención de fiat local

Activa `fiat_hold_local: true` con `PATCH /v1/accounts/{accountID}` para que los créditos futuros BOB, MXN o ARS permanezcan en su saldo local. Los créditos existentes no se modifican. `credit_asset` siempre aparece y `fiat_credited` solo para fiat local; `usdt_credited` sigue siendo el equivalente USDT. Las tarjetas liquidan en USD y las conversiones, swaps de checkout y ofertas OTC saltan los payins retenidos.

> **Importante**
`refunded_amount` usa las unidades de `credit_asset` (micro-USDT para USDT y
unidades minor de fiat para BOB/MXN/ARS). `usdt_credited` siempre está en
micro-USDT. Ramifica por `credit_asset`; jamás calcules
`usdt_credited - refunded_amount` cuando el crédito sea fiat.
## USD como activo principal del ledger

Las cuentas usan `USD` como valor predeterminado de `settlement_asset` y
`payin_settlement_asset`; cámbialo cuando quieras con `PUT /v1/settlement`.
Las operaciones en vuelo nunca se vuelven a cotizar.

Los montos del ledger en USD usan centavos (dos decimales). Los créditos y
d débitos directos, las comisiones y los flujos de payout, checkout, POS y
tarjetas usan USD solo cuando el campo de activo de ese flujo lo acepta. Los
swaps entre USD y USDT usan paridad 1:1 y no consultan un oráculo FX. BOB,
MXN y ARS siguen siendo activos fiat separados del ledger; los payouts
en la misma moneda debitan esos saldos directamente (ver
[payouts](https://docs.cbpayapp.com/es/guides/payouts-overview)).

Un payin acreditado directamente a una cuenta USD-principal expone
`credit_asset: USD` y el monto fiat acreditado en centavos; `usdt_credited`
sigue siendo el equivalente USD para reportes. El hold de una controversia
sigue el activo acreditado: los créditos USD usan `hold_asset: USD`. `disputed` y `held` usan las
unidades del activo retenido; `disputed_usdt` y `held_usdt` son equivalentes
normalizados. Revisa la [guía completa de payins cash](https://docs.cbpayapp.com/es/guides/cash-payins) para los 13 corredores, respuesta del anuncio, confirmación maker-checker, webhooks y errores.
