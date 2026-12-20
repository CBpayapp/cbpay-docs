---
title: "Transferencias internas"
description: "Mueve USDT, USDC, BTC, GOLD, SILVER o PLATINUM entre cuentas CBPay, gratis y al instante"
slug: es/guides/transfers
lang: es
source_url: https://docs.cbpayapp.com/es/guides/transfers
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

> **Importante**
**Cambio incompatible — 2026-11-13.** Los saldos BOB, MXN, ARS y CLP, junto con los espejos `BANK_*`, viven solo en Banking. Los payouts, swaps, transferencias internas, tarjetas, checkout, POS y comisiones de la plataforma rechazan la liquidación fiat con HTTP `400`. Las cuentas legacy conservan su default explícito `USDT`; las cuentas nuevas usan `USD` como saldo principal. Usa Banking para las operaciones fiat.
Las transferencias internas mueven saldo entre dos cuentas **CBPay**, de
forma atómica en el ledger y **siempre sin comisión** — el dinero nunca sale
del ecosistema. Funcionan con las seis monedas (`USDT`, `USDC`, `BTC`,
`GOLD`) y siempre **entre saldos de la misma moneda**: el `asset` que envías
es el `asset` que recibe el destino, sin conversión.

```mermaid
sequenceDiagram
    participant A as Cuenta origen
    participant CB as CBPay (ledger)
    participant B as Cuenta destino
    A->>CB: POST /v1/transfers (idempotency_key)
    CB->>CB: Movimiento atómico:<br/>transfer_out (A) + transfer_in (B)
    CB-->>A: 201 completed (síncrono)
    CB-->>B: Webhook transfer_received
```

Funcionan entre **cualquier combinación de cuentas**:

| Origen | Destino | Comisión |
|---|---|---|
| Persona | Persona | 0 |
| Persona | Empresa | 0 |
| Empresa | Persona | 0 |
| Empresa | Empresa | 0 |

## Crear una transferencia

El destino se identifica por `to_account_id`, `to_email`, **`to_phone`**
(teléfono verificado) o **`to_contact_id`** (un
[contacto](https://docs.cbpayapp.com/es/guides/contacts) de tu libreta):

```bash Por teléfono (verificado)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_phone": "+56987654321",
    "amount": "25.000000",
    "description": "Almuerzo",
    "idempotency_key": "alm-2026-07-10-a"
  }'
```

```bash Por contacto
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_contact_id": "3f8a1b2c-…",
    "amount": "10.000000",
    "idempotency_key": "t-991"
  }'
```

```bash Por email (persona → persona)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "carlos@ejemplo.com",
    "amount": "25.000000",
    "description": "Split de gastos",
    "idempotency_key": "split-2026-07-06-a"
  }'
```

```bash Por account_id (persona → empresa)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_account_id": "ae8cf540-22a9-414d-82cc-8ac04732be4f",
    "amount": "120.500000",
    "description": "Pago servicio mensual",
    "idempotency_key": "serv-2026-07-a"
  }'
```

```bash Empresa → persona (nómina)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token de la empresa>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "empleado@ejemplo.com",
    "amount": "850.000000",
    "description": "Sueldo julio",
    "idempotency_key": "nomina-2026-07-emp01"
  }'
```

```bash En otra moneda (GOLD, gramos de oro)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "carlos@ejemplo.com",
    "asset": "GOLD",
    "amount": "2.500000",
    "description": "Regalo en oro",
    "idempotency_key": "oro-2026-07-09-a"
  }'
```

La forma del request es idéntica en todas las combinaciones (persona o
empresa, en cualquier dirección) — cambia solo la credencial que llama.
`asset` es opcional y por defecto usa el **settlement asset del emisor**
(`USD` es el saldo principal); acepta los siete activos de settlement de la plataforma
(`USD`, `USDT`, `USDC`, `BTC`, `GOLD`, `SILVER`, `PLATINUM`) y el destino recibe
**el mismo activo**. Los saldos y transferencias fiat se operan en
[Banking](https://docs.cbpayapp.com/es/guides/banking), no en este endpoint de plataforma.

Respuesta `201` — la transferencia es **síncrona e inmediata**:

```json
{
  "transfer_id": "77b1…",
  "from_account_id": "…",
  "to_account_id": "…",
  "asset": "USDT",
  "amount": "25.000000",
  "description": "Split de gastos",
  "status": "completed",
  "created_at": "2026-07-06T20:10:00Z"
}
```

Reintenta con la misma `idempotency_key` — `200` con la transferencia original.
El reintento devuelve la respuesta original con `idempotency_hit: true` sin
volver a revisar el saldo ni el destinatario. Los links de cobro mantienen sus
propias validaciones (`already_paid`, `checkout_expired`,
`checkout_amount_mismatch`, `idempotency_conflict`). En una transferencia
normal, el orden es reintento idempotente, saldo disponible, límite de abuso y
recién después resolución del destinatario. Por eso `402 insufficient_funds`
se evalúa antes de los errores del destinatario, `self_transfer`,
`contact_not_linked`, `invalid_phone` y `recipient_required`.

Tras varios destinatarios no resueltos en un período corto, la API responde
`429 too_many_attempts` y una cabecera `Retry-After` en segundos. Respeta esa
cabecera antes de volver a intentar. Los reintentos idempotentes y los pagos
de links de cobro no están sujetos a este límite.

```json
{
  "transfer_id": "77b1…",
  "amount": "25.000000",
  "status": "completed",
  "idempotency_hit": true
}
```

El receptor puede enterarse por el webhook `transfer_received` y ambos ven
el movimiento en su historial (`transfer_out` / `transfer_in`).

> **Nota**
Cada transferencia guarda automáticamente al destinatario como [contacto](https://docs.cbpayapp.com/es/guides/contacts)
(envía `"save_contact": false` para omitirlo). Por seguridad, `to_phone` solo
resuelve cuentas con teléfono **verificado por OTP**. Si el destino no se
puede resolver por ningún identificador compatible (email, alias, QR, teléfono
o ID de cuenta), incluso si el teléfono es ambiguo o la cuenta no puede recibir
transferencias, la API responde `404 recipient_not_found` con
`recipient not found or unable to receive transfers`.
## Consultar transferencias

Lista las transferencias de tu cuenta (enviadas y recibidas), con
paginación y filtros de fecha:

```bash
curl "https://api.qbank.cl/platform/v1/transfers?from=2026-07-01&to=2026-07-07&page_size=50" \
  -H "Authorization: Bearer <token>"
```

O una en particular por su ID (solo visible para las dos partes):

```bash
curl https://api.qbank.cl/platform/v1/transfers/77b1… \
  -H "Authorization: Bearer <token>"
```

Cada fila trae `direction` (`sent` o `received`) desde tu perspectiva.

## Reglas

- Solo entre cuentas CBPay **activas**; las cuentas internas del sistema no
  pueden recibir.
- Siempre **misma moneda en origen y destino**: no hay conversión entre
  saldos (`USDT`→`USDT`, `GOLD`→`GOLD`, …).
- No puedes transferirte a ti mismo (`400 self_transfer`).
- Requiere `idempotency_key` (body o header `Idempotency-Key`); el replay
  devuelve `200` con `idempotency_hit: true`.
- `amount` acepta hasta los decimales de la moneda: 2 para `USD`, 6 para `USDT`/`USDC`/`GOLD`/`SILVER`/`PLATINUM` y 8 para `BTC`.

## Errores

| HTTP | `error` | Causa |
|---|---|---|
| 400 | `recipient_required` | Falta `to_account_id`, `to_email`, `to_phone` y `to_contact_id` |
| 400 | `invalid_amount` | Monto inválido, demasiados decimales o `asset` no soportado |
| 400 | `invalid_phone` | `to_phone` no se pudo normalizar a E.164 |
| 400 | `self_transfer` | Origen y destino son la misma cuenta |
| 402 | `insufficient_funds` | Saldo disponible insuficiente en esa moneda |
| 404 | `recipient_not_found` | El destino no se puede resolver por email, alias, QR, teléfono o ID de cuenta; también cubre teléfonos ambiguos y cuentas que no pueden recibir |
| 422 | `contact_not_linked` | El contacto no tiene cuenta CBPay asociada |
| 429 | `too_many_attempts` | Se intentaron varios destinatarios no resueltos en un período corto; espera los segundos indicados en `Retry-After` antes de reintentar |
| 429 | `rate_limited` | Más de 60 solicitudes en un minuto o 600 en una hora, o demasiadas transferencias tuyas buscando a su destinatario al mismo tiempo. Espera `Retry-After` y reintenta con la misma `idempotency_key` |

### Límite de ritmo y orden de las comprobaciones

`POST /v1/transfers` acepta hasta **60 solicitudes por minuto y 600 por hora por cuenta**. Sobre eso responde `429 rate_limited` con la cabecera `Retry-After`; espera esos segundos y reintenta con la misma `idempotency_key`. Los límites de todos los endpoints están en [Errores → Límites de solicitudes](https://docs.cbpayapp.com/es/errors#límites-de-solicitudes-429).

En una transferencia común (que no paga un link de cobro), las comprobaciones corren en este orden, así que la respuesta no depende de si el destinatario existe hasta el final:

1. **Reintento.** Una `idempotency_key` que ya usaste devuelve la transferencia original (`200`, `idempotency_hit: true`).
2. **Saldo.** Sin saldo suficiente la respuesta es `402 insufficient_funds`.
3. **Tus límites.** Un monto fuera de tu mínimo, tu máximo o tus límites de velocidad responde `422` (`amount_below_minimum`, `amount_above_maximum` o `velocity_limit_exceeded`).
4. **Destinatario.** Recién entonces se busca al destinatario; todo destinatario que no se puede resolver responde `404 recipient_not_found`.

Si muchas de tus transferencias están buscando a su destinatario al mismo tiempo, la API responde `429 rate_limited` con `Retry-After: 1` y el mensaje `too many transfers in progress for this account; retry in a moment`. Reintenta de inmediato con la misma `idempotency_key`.

## FAQ

#### ¿Las transferencias internas tienen costo?
No — las transferencias entre cuentas de tu organización son gratis e
instantáneas.
#### ¿Puedo transferir entre assets distintos?
No — ambos lados mueven el **mismo** asset (USDT a USDT, USDC a USDC…).
Para cambiar de asset, convierte primero con [Swaps](https://docs.cbpayapp.com/es/guides/swaps).
#### ¿Una transferencia se puede reversar?
No — las transferencias son instantáneas e irreversibles. Si enviaste a la
cuenta equivocada, coordina la devolución con la contraparte.
#### ¿Cómo funciona el envío por teléfono?
`to_phone` solo resuelve números **verificados** de tu organización. Un teléfono no verificado, desconocido o ambiguo responde `404 recipient_not_found`.
Usa `to_alias` o el ID de cuenta cuando conozcas el destino.
#### ¿Qué son to_alias y to_qr_token?
Destinatarios alternativos: el alias inmutable de la cuenta y el token de
su QR de perfil (`GET /v1/me/qr`). Todos resuelven solo dentro de tu
organización.
#### ¿Para qué sirve checkout_token?
Liquida un [link de cobro](https://docs.cbpayapp.com/es/guides/checkout) por transferencia interna:
el destino se fuerza a la cuenta del link y el monto debe cubrir el due
cotizado (si no, `checkout_amount_mismatch`, 422).
Los errores de límites money-out están en la referencia pública de errores.

## Privacidad del contacto al guardar una transferencia

Con `save_contact` activado (valor predeterminado), el contacto guardado
contiene el nombre visible del destinatario y su cuenta enlazada. Contiene
`email` o `phone` solo cuando ese mismo dato identificó al destinatario en este
pedido: `to_email`, `to_phone` o un `to_contact_id` cuyo contacto propio tiene
teléfono y no tiene enlace. Identificar por ID de cuenta, alias, QR, contacto
enlazado o link de cobro no copia el correo ni el teléfono del destinatario.
El contacto sigue disponible mediante `to_contact_id`.

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "phone": "+56900000000",
  "cbpay_account_id": "389d34a3-6c61-4782-b822-95ac173068dc",
  "source": "transfer"
}
```

`GET /v1/contacts`, `GET /v1/contacts/{contactID}` y `GET /v1/me/search`
pueden devolver un contacto creado por transferencia sin `email` ni `phone`.
Búscalo por nombre o usa su `to_contact_id`; buscar el correo o teléfono de la
cuenta destinataria no encontrará ese contacto. Los contactos creados por
transferencias antes de esta regla conservan nombre y enlace, pero ya no
exponen el correo ni el teléfono del destinatario.
