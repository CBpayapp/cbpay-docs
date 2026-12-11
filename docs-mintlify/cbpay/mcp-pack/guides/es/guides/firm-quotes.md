---
title: "Quotes firmes para payouts"
description: "Congela el precio de un payout BO/BOB antes de que el cliente lo acepte"
slug: es/guides/firm-quotes
lang: es
source_url: https://docs.cbpayapp.com/es/guides/firm-quotes
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

Un quote firme congela por tres minutos el precio exacto de un off-ramp de
Bolivia (`BO`/`BOB`). Úsalo cuando tu cliente deba ver y aceptar el débito
preciso antes de crear el payout. El quote se usa una sola vez y usa el mismo
resolver de pricing de la ejecución, por lo que el monto cotizado es el monto
cobrado.

En v1 los quotes firmes admiten `bank_transfer` y `qr`. Crear el quote no mueve
fondos. La cuenta debe tener saldo disponible suficiente en el activo de
settlement al ejecutar el payout.

```mermaid
sequenceDiagram
  autonumber
  participant App as Tu app
  participant CB as CBPay
  participant User as Cliente
  participant Rail as Riel local
  App->>CB: POST /v1/quotes
  CB-->>App: 201 quote open (TTL 3 minutos)
  App->>User: Muestra tasa, comisión y débito total
  User-->>App: Acepta el precio
  alt Transferencia bancaria
    App->>CB: POST /v1/payouts con quote_id
  else QR
    App->>CB: POST /v1/payouts/qr/confirm con quote_id
  end
  CB->>CB: Valida y consume el quote atómicamente
  CB->>Rail: Ejecuta el payout BOB
  CB-->>App: payout_status_changed con firm_quote_id
```

## Crear y mostrar un quote

Usa una clave de idempotencia única para el quote. El campo del request es
`amount`, el monto local en BOB; `local_amount` es el campo equivalente de la
respuesta. `settlement_asset` es opcional y debe ser un saldo virtual
soportado. Si lo omites, CBPay resuelve el activo predeterminado de tu cuenta.

### Pide un quote para transferencia bancaria

```bash
curl -X POST https://api.qbank.cl/platform/v1/quotes \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "bank_transfer",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "idempotency_key": "quote-2026-12-08-a"
  }'
```
### Pide un quote para QR

```bash
curl -X POST https://api.qbank.cl/platform/v1/quotes \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "qr",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "idempotency_key": "quote-2026-12-08-qr"
  }'
```
### Muestra el precio exacto

Ambos métodos devuelven la misma forma:

```json
{
  "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "idempotency_key": "quote-2026-12-08-a",
  "country": "BO",
  "currency": "BOB",
  "method": "bank_transfer",
  "local_amount": "700.00",
  "rate": "6.910000",
  "rate_source": "lot",
  "usdt_amount": "101.302460",
  "fee": "0.300000",
  "total_debit": "101.602460",
  "settlement_asset": "USDT",
  "settlement_amount": "101.602460",
  "settlement_rate": "1",
  "status": "open",
  "expires_at": "2026-12-08T18:03:00Z",
  "created_at": "2026-12-08T18:00:00Z"
}
```

Muestra `rate`, `fee`, `total_debit`, `settlement_amount` y `expires_at`. No
recalcules el precio desde `GET /v1/rates`.
## Ejecutar el precio aceptado

Los parámetros de ejecución deben coincidir exactamente con el quote: país,
moneda, método, monto y activo de settlement resuelto. El quote no reemplaza
la validación normal del beneficiario ni la idempotencia del payout.

### Transferencia bancaria

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "bank_transfer",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
    "beneficiary": {
      "name": "Maria Lopez",
      "bank_code": "001",
      "account_number": "1234567890"
    },
    "idempotency_key": "payout-2026-12-08-a"
  }'
```

La respuesta es el recurso normal de payout y conserva los montos del quote.
También incluye `firm_quote_id` con el ID del quote consumido.

### QR

Después de escanear el QR y obtener `provider_reference`, confírmalo con el
mismo monto y quote:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_reference": "QR-REF-889923",
    "amount": "700.00",
    "currency": "BOB",
    "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
    "description": "Pago QR almuerzo",
    "idempotency_key": "qr-2026-12-08-a"
  }'
```

La respuesta QR lleva `method: "qr"` y los campos de precio cotizados.
`beneficiary.qr_reference` identifica el QR escaneado.

> **Importante**
No reintentes una solicitud financiera ambigua creando o enviando un segundo
payout. Lee el payout original con la misma clave de idempotencia; si el
cliente reintenta, debe reutilizar esa clave.
## Ciclo de vida e historial

| Estado | Significado | Acción |
|---|---|---|
| `open` | Está dentro del TTL de tres minutos y no se ha usado. | Muéstralo y ejecútalo si el cliente acepta. |
| `expired` | Pasó `expires_at`. | Pide un quote nuevo. |
| `consumed` | Un payout o confirmación QR lo usó. | Concilia mediante el payout y su webhook. |

```bash
curl https://api.qbank.cl/platform/v1/quotes/q_k7m2x9p4v6bdh2s8t0w1z4e6 \
  -H "Authorization: Bearer <token>"

curl "https://api.qbank.cl/platform/v1/quotes?from=2026-12-08&to=2026-12-08&status=consumed&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"
```

Los quotes están aislados por cuenta. Un quote de otra cuenta responde `404`.
El historial es operativo; la conciliación corresponde al payout ejecutado.

## Webhook y conciliación

El webhook `payout_status_changed` incluye `firm_quote_id` cuando el payout
honró un quote:

```json
{
  "payout_id": "8e2a1b0c-9d8e-7f60-5a4b-3c2d1e0f9a8b",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "country": "BO",
  "currency": "BOB",
  "local_amount": "700.00",
  "usdt_amount": "101.302460",
  "total_debit": "101.602460",
  "status": "completed",
  "status_code": "",
  "status_message": "",
  "bank_reference": "00761123456",
  "settlement_asset": "USDT",
  "settlement_amount": "101.602460",
  "firm_quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
  "funds_debited": true,
  "compliance_pending": false,
  "predebit_failure": false,
  "idempotency_key": "payout-2026-12-08-a"
}
```

Guarda la respuesta del quote, la del payout y el webhook final. Usa
`firm_quote_id` para conciliar el precio congelado con la ejecución.

## Errores y solución

Consulta la [referencia completa de errores](https://docs.cbpayapp.com/es/errors).

| HTTP | Código | Solución |
|---|---|---|
| 400 | `idempotency_key_required` | Envía una clave no vacía en el body o en `Idempotency-Key`. |
| 422 | `quote_unsupported` | Cotiza solo BO/BOB `bank_transfer` o `qr`; omite `quote_id` en otros corredores. |
| 409 | `quote_mismatch` | Repite país, moneda, método, monto y activo de settlement exactos, o pide un quote nuevo. |
| 409 | `quote_consumed` | No crees otro payout con ese quote; concilia el original. |
| 422 | `quote_expired` | Pide un quote nuevo y ejecútalo antes de `expires_at`. |
| 422 | `too_many_open_quotes` | Ejecuta o espera el vencimiento; el límite es 20 quotes vivos por cuenta. |
| 422 | `currency_not_supported` | Usa `BO`/`BOB`; v1 solo admite este corredor. |
| 400 | `invalid_settlement_asset` | Usa un activo virtual soportado; el settlement fiat local no está disponible. |

## Preguntas frecuentes

#### ¿Cuánto dura un quote?
  Tres minutos desde `created_at`. `expires_at` es la autoridad; después pide
  un quote nuevo.
#### ¿Crear un quote bloquea fondos?
  No. Solo congela el precio. La cuenta debe estar prefondeada; los fondos se
  verifican y debitan atómicamente al ejecutar.
#### ¿Puedo usar un quote más de una vez?
  No. La primera ejecución exitosa lo consume atómicamente.
#### ¿Qué pasa si cambia la tasa viva?
  El payout honra la tasa y montos congelados mientras los parámetros calcen.
#### ¿Puedo usar quotes firmes para on-ramp?
  No. El on-ramp asíncrono queda fuera de v1; su tasa se resuelve al acreditar.
#### ¿Puedo usarlo para transferencias fiat?
  No. `POST /v1/banking/fiat-transfers` rechaza `quote_id` porque su settlement
  es 1:1 y no hay una tasa que congelar.
