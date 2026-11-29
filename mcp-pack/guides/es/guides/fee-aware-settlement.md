---
title: "Liquidación consciente de comisiones y fondos insuficientes"
description: "Configura comisiones canónicas en USD y procesa respuestas 402 con detalles"
slug: es/guides/fee-aware-settlement
lang: es
source_url: https://docs.cbpayapp.com/es/guides/fee-aware-settlement
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

Esta guía resume el contrato que debe implementar un integrador:

- las comisiones porcentuales y fijas se configuran de forma canónica en USD;
- solo las comisiones de servicios standalone prueban una cascada de débito;
- un payout, retiro crypto, transferencia o transferencia bancaria debe cubrir
  el total desde un solo saldo.

La API responde siempre en inglés. Los montos son strings decimales: no uses
floating point para dinero.

Para el catálogo completo de errores normalizados, revisa [Errores](https://docs.cbpayapp.com/es/errors).

```mermaid
sequenceDiagram
  participant App as Integrador
  participant API as CBPay
  participant Ledger as Ledger atómico
  App->>API: Solicitud con idempotency_key
  API->>Ledger: Débito completo
  alt Fondos suficientes
    Ledger-->>API: Cargo aceptado
    API-->>App: Operación creada
  else Fondos insuficientes o race
    Ledger-->>API: 402 insufficient_funds
    API-->>App: 402 + details opcional
  end
```

## Pricing canónico en USD

En las comisiones con porcentaje y fijo, configura `asset: "USD"`. El fijo
se expresa en centavos USD en la superficie administrativa y vuelve como
decimal USD. Configurar `USDT` o `USDC` para estas filas responde
`400 invalid_asset`. Las filas antiguas pueden seguir visibles durante la
migración, pero la vista efectiva y las filas nuevas son USD-canónicas.

Los spreads conservan su dimensión `asset` y no se transforman en filas de
comisión. Consulta la vista efectiva:

```bash
curl "https://api.qbank.cl/platform/v1/rates" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "base": "USD",
  "fees": [
    {
      "service": "payout",
      "country": "CL",
      "asset": "USD",
      "percent": "1.50",
      "fixed_amount": "0.30",
      "status": "active"
    }
  ],
  "settlement": {
    "default_asset": "USD",
    "assets": [
      { "asset": "USD", "available": true, "settlement_rate": "1" },
      { "asset": "USDT", "available": true, "settlement_rate": "1" }
    ]
  }
}
```

Para USD 100,00 la comisión es
`ceil(100,00 × 1,50 %) + 0,30 = 1,80 USD`. El asset de la comisión y el
saldo usado para liquidar una operación son dimensiones distintas.

## Cascada standalone y payouts

Las comisiones standalone usan este orden, sin mezclar saldos:
`default → USD → USDT → USDC`. Un default inválido o deshabilitado se omite,
los duplicados se eliminan y el cargo final es atómico e idempotente.

Los payouts **no** usan cascada: debitan el 100% del settlement asset elegido
o responden `402 insufficient_funds`. Lo mismo aplica al retiro crypto,
transferencia interna y transferencia fiat bancaria. Un race entre el
pre-check advisory y el ledger también termina en 402; no crees una segunda
operación.

| Estado/respuesta | Acción |
|---|---|
| `402 insufficient_funds` | Fondea el saldo y reintenta con la misma `idempotency_key` |
| `202 pending` o `processing` | Consulta el recurso y espera; no crees un reemplazo |
| `completed` o `failed` | Concilia el débito final y cualquier reembolso registrado |

## Respuesta 402 fee-aware

El sobre histórico se mantiene y `details` es aditivo y opcional:

```json
{
  "error": "insufficient_funds",
  "message": "account balance is not enough for this operation",
  "details": {
    "asset": "USDT",
    "need": "103.930000",
    "available": "80.000000",
    "missing": "23.930000",
    "need_amount": "100.000000",
    "need_fee": "3.930000",
    "need_usd": "103.930000",
    "available_usd": "80.000000",
    "missing_usd": "23.930000",
    "need_amount_usd": "100.000000",
    "need_fee_usd": "3.930000"
  }
}
```

`need_amount` y `need_fee` aparecen solo cuando el split es exacto. Los twins
USD aparecen solo para USD, USDT y USDC 1:1; nunca para BTC, metales, RWA o
assets desconocidos. Si no hay números confiables, la respuesta no trae
`details`. Los valores de payout pueden mostrar solo el total; crypto y
`BANK_*` pueden mostrar monto y fee separados.

Ejemplo de payout:

```json
{
  "error": "insufficient_funds",
  "message": "account balance is not enough for this operation",
  "details": {
    "asset": "USD",
    "need": "86.01",
    "available": "80.00",
    "missing": "6.01",
    "need_usd": "86.01",
    "available_usd": "80.00",
    "missing_usd": "6.01"
  }
}
```

Ejemplo crypto:

```json
{
  "error": "insufficient_funds",
  "message": "account balance is not enough for this operation",
  "details": {
    "asset": "USDT",
    "need": "103.930000",
    "available": "100.000000",
    "missing": "3.930000",
    "need_amount": "100.000000",
    "need_fee": "3.930000",
    "need_usd": "103.930000",
    "available_usd": "100.000000",
    "missing_usd": "3.930000",
    "need_amount_usd": "100.000000",
    "need_fee_usd": "3.930000"
  }
}
```

Ejemplo transferencia BTC (sin twins USD):

```json
{
  "error": "insufficient_funds",
  "message": "account balance is not enough for this operation",
  "details": {
    "asset": "BTC",
    "need": "0.00150000",
    "available": "0.00100000",
    "missing": "0.00050000"
  }
}
```

## Cartola, estados y reintentos

Un cargo standalone exitoso aparece como débito con su servicio, referencia,
asset cobrado y su tasa registrados en la metadata del movimiento; los
candidatos omitidos son solo log operativo, no movimiento de dinero. Un
payout deja un único débito en el settlement asset.

```bash
curl "https://api.qbank.cl/platform/v1/movements?from=2026-11-29&to=2026-11-29&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"
```

Ante `402`, fondea el saldo y reintenta la misma solicitud con la misma
`idempotency_key`. Ante timeout o 5xx, lee el estado; nunca reenvíes ni
reencoles la transacción por tu cuenta.

## FAQ

#### ¿Puedo configurar la comisión en USDT?
No para servicios USD-canónicos. Usa `asset: "USD"`; las filas USDT/USDC son
legacy.
#### ¿Un payout usa otro saldo si falta USD?
No. Solo las comisiones standalone usan default → USD → USDT → USDC.
#### ¿details siempre viene en un 402?
No. Es opcional; primero procesa `error` y `message`.
#### ¿Dónde veo la comisión efectiva?
En `GET /v1/rates`, dentro de `fees`; `asset_prices` y `settlement` describen
precios y spreads de saldos por separado.
