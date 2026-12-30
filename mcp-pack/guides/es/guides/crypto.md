---
title: "Crypto: wallets, depósitos y retiros"
description: "Crea wallets on-chain, deposita, transfiere y consulta movimientos"
slug: es/guides/crypto
lang: es
source_url: https://docs.cbpayapp.com/es/guides/crypto
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

Tus saldos crypto viven conectados a la blockchain. Combinaciones
soportadas:

| Red | Activo | Saldo que acredita |
|---|---|---|
| `tron` | `usdt` | USDT |
| `eth` | `usdt` | USDT |
| `eth` | `usdc` | USDC |
| `polygon` | `usdt` | USDT |
| `polygon` | `usdc` | USDC |
| `polygon` | `usdce` | **USDC.e** (USDC bridged) |
| `btc` | `btc` | BTC |

Cada depósito acredita el **saldo de su propio activo** (una wallet USDC
abona tu saldo USDC; una wallet Polygon USDT o USDC abona el saldo
correspondiente; una wallet Polygon USDC.e abona tu saldo **USDC.e**;
la wallet Bitcoin abona tu saldo BTC). `GOLD` es el
único saldo sin riel on-chain: se mueve solo por transferencias internas y
abonos del operador.

```mermaid
flowchart LR
    subgraph entrada [Depositar]
        wallet["Tu wallet CBPay<br/>(dirección estable)"] --> confirmado["Confirmación<br/>on-chain"]
        confirmado --> abono["Abono automático<br/>− fee funding"]
    end
    abono --> saldo(("Saldo del activo<br/>(USDT, USDC, USDC.e o BTC)"))
    subgraph salida [Retirar]
        saldo --> retiro["POST /v1/crypto/withdrawals<br/>debita amount + fee"]
        retiro --> onchain{"Resultado<br/>on-chain"}
        onchain -->|"completed"| txid["tx_id = tu comprobante"]
        onchain -->|"failed"| refund["Reembolso automático<br/>completo"]
    end
```

## Tu cuenta nace con sus wallets

Toda cuenta — persona y empresa — se crea con **una wallet de depósito por
cada combinación soportada** (`tron`/`usdt`, `eth`/`usdt`, `eth`/`usdc`,
`polygon`/`usdt`, `polygon`/`usdc`, `polygon`/`usdce` y `btc`/`btc`),
**sin costo** y de forma automática: apenas te registras ya tienes tus siete
direcciones listas para recibir fondos.

```bash
# Recién creada la cuenta, tus direcciones ya existen:
curl https://api.qbank.cl/platform/v1/crypto/wallets \
  -H "Authorization: Bearer <token>"
```

```json
{
  "page": 1,
  "page_size": 50,
  "wallets": [
    { "wallet_id": "9d68…", "chain": "tron", "asset": "USDT", "address": "TXMD…", "label": "", "type": "deposit", "receive_only": true, "created_at": "2026-07-11T23:33:20Z" },
    { "wallet_id": "a83d…", "chain": "eth", "asset": "USDT", "address": "0xefe0…", "label": "", "type": "deposit", "receive_only": true, "created_at": "2026-07-11T23:33:20Z" },
    { "wallet_id": "fb88…", "chain": "eth", "asset": "USDC", "address": "0xa072…", "label": "", "type": "deposit", "receive_only": true, "created_at": "2026-07-11T23:33:20Z" },
    { "wallet_id": "c1d4…", "chain": "btc", "asset": "BTC", "address": "bc1qf66…", "label": "", "type": "deposit", "receive_only": true, "created_at": "2026-07-11T23:33:20Z" }
  ]
}
```

> **Nota**
La provisión corre en segundo plano al crear la cuenta: si consultas en el
mismo segundo del registro puede faltar alguna dirección — reintenta a los
pocos segundos.
Las wallets de depósito son **puertas de entrada**, no billeteras
operativas: solo sirven para **recibir** crypto que se abona a tu saldo
virtual. No envían fondos, no se exportan ni se importan (para eso están
las [wallets segregadas](https://docs.cbpayapp.com/es/guides/segregated-wallets)).

> **Nota**
Dos productos, dos rutas: las wallets de depósito viven en
`/v1/crypto/wallets` y las segregadas en `/v1/segregated-wallets`. Toda
respuesta de wallet trae el discriminador `type` (`deposit` /
`segregated`) para distinguirlas siempre.
| Tipo de cuenta | Wallets de depósito por combinación red+activo |
|---|---|
| Persona | **1** (las de nacimiento ya ocupan el cupo) |
| Empresa | **1** (las de nacimiento ya ocupan el cupo) |

## ¿Puedo crear más wallets de depósito?

No. Toda cuenta — persona y empresa — tiene exactamente **una wallet de
depósito por combinación** red+activo, y nacen todas con la cuenta.
`POST /v1/crypto/wallets` existe solo para reponer un par que falte (caso
excepcional): con las siete wallets ya provisionadas responde
`422 wallet_limit_reached`.

### Polygon USDT, USDC y USDC.e

Polygon soporta tres saldos separados de seis decimales. `polygon:usdt` usa
el contrato USDT PoS
`0xc2132D05D31c914a87C6611C10748AEb04B58e8F`; `polygon:usdc` usa USDC
nativo en `0x3c499c542cEF5E3811e1192ce70d8cC03d5c3359`; y `polygon:usdce`
usa el contrato USDC bridged documentado abajo. No envíes un token al flujo
de dirección de otro token.

Los depósitos se detectan rápido, pero se acreditan después de **128
confirmaciones de Polygon** (aproximadamente 4–5 minutos) para cubrir
reorgs de Bor. Los retiros usan el ciclo asíncrono normal y reconcilian por
`tx_id` (la consulta de reconciliación es exacta); el gas de Polygon se paga en POL y no es un saldo
del ledger del cliente.

La respuesta incluye una wallet de recepción por cada par Polygon. Usa
`chain: "polygon"` con `asset: "usdt"`, `"usdc"` o `"usdce"` al crear o
restaurar una wallet faltante. Los saldos Polygon permanecen separados en
balances, movimientos, historial y retiros.

### Polygon USDC.e

USDC.e es el token USDC bridged de Polygon y es un activo separado del USDC
de Polygon. Usa `chain: "polygon"` y `asset: "usdce"` para sus wallets,
depósitos y retiros. El contrato bridged es
`0x2791Bca1f2de4661ED88A30C99A7a9449Aa84174`; los montos usan seis
decimales y se abonan al saldo **USDC.e**, nunca a USDC.

En v1, USDC.e está disponible para wallets, depósitos, retiros,
transferencias, saldos segregados, historial y vistas de saldo. No está
disponible en swaps, tarjetas, checkout/QR PoS ni OTC. Las conversiones
automáticas hacia USDC.e que no terminan quedan en `pending_retry`; consulta
la operación existente y no crees un reemplazo.

> **Importante**
**Sunset de USDC.e:** la red Polygon `polygon:usdce` está desactivada
globalmente. No se pueden crear nuevas wallets ni enviar nuevos USDC.e. Los
saldos USDC.e existentes siguen visibles con una insignia de red apagada y la
exportación está siempre disponible. Para mover un saldo existente al riel
Polygon USDC habilitado, contacta a soporte; el saldo no se elimina.
#### ¿Qué pasa con mi saldo USDC.e existente?
No se pierde ni se debita por el sunset. El saldo sigue visible como USDC.e con
la insignia de red apagada y puedes exportarlo. Contacta a soporte para
migrarlo al riel Polygon USDC habilitado.
#### ¿Qué pasa si deposito en mi dirección USDC.e antigua?
La dirección de depósito Polygon USDC.e existente sigue reconocida. Un depósito
enviado a esa dirección se acredita al saldo separado USDC.e después de las
confirmaciones on-chain normales; usa el token y la red correctos, y no envíes
Polygon USDC nativo a esa dirección.
```bash
curl -X POST https://api.qbank.cl/platform/v1/crypto/wallets \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "chain": "eth", "asset": "usdc" }'
```

Con el par ya provisionado — `422`:

```json
{
  "error": "wallet_limit_reached",
  "message": "accounts hold one deposit wallet per network/asset pair (created automatically with the account); use segregated wallets for additional wallets"
}
```

- Las wallets **de nacimiento son siempre gratis**; el fee `wallet_creation`
  solo aplicaría a una reposición manual (con comisión 0, el default, es
  gratis; si la creación falla, el cargo se reembolsa automáticamente).
- ¿Necesitas **varias wallets** con saldo propio (por cliente, por
  proyecto, por unidad de negocio)? Ese es el producto
  [wallets segregadas](https://docs.cbpayapp.com/es/guides/segregated-wallets): empresas sin límite,
  personas 1 por combinación red+activo.

## Ver mis wallets

```bash
curl https://api.qbank.cl/platform/v1/crypto/wallets \
  -H "Authorization: Bearer <token>"
```

```json
{
  "wallets": [
    {
      "wallet_id": "b7e3…",
      "chain": "tron",
      "asset": "USDT",
      "address": "TQmZ…",
      "label": "",
      "type": "deposit",
      "receive_only": true,
      "created_at": "2026-07-07T12:00:00Z"
    },
    {
      "wallet_id": "a1c9…",
      "chain": "eth",
      "asset": "USDT",
      "address": "0x8f3B…",
      "label": "",
      "type": "deposit",
      "receive_only": true,
      "created_at": "2026-07-07T12:00:00Z"
    },
    {
      "wallet_id": "fb88…",
      "chain": "eth",
      "asset": "USDC",
      "address": "0xa072…",
      "label": "",
      "type": "deposit",
      "receive_only": true,
      "created_at": "2026-07-07T12:00:00Z"
    },
    {
      "wallet_id": "c1d4…",
      "chain": "btc",
      "asset": "BTC",
      "address": "bc1qf66…",
      "label": "",
      "type": "deposit",
      "receive_only": true,
      "created_at": "2026-07-07T12:00:00Z"
    }
  ]
}
```

> **Nota**
Las direcciones Bitcoin son **bech32 nativas** (`bc1q…`): cualquier wallet
o exchange moderno puede enviarles fondos. Los montos BTC usan 8 decimales
(`"0.00050000"`).
## Depositar

Envía el activo de la wallet a su dirección, **por la red correcta**.
Cuando el depósito se confirma on-chain, el saldo de ese activo se acredita
automáticamente (neto de la comisión de `funding` si CBPay la configuró) y
se emite el webhook `crypto_deposit_credited`:

```json
{
  "account_id": "…",
  "chain": "tron",
  "asset": "USDT",
  "tx_id": "b1946ac9…",
  "event_index": 0,
  "amount": "499.000000",
  "fee": "1.000000",
  "from_address": "TX9a…",
  "deposit_id": "dep_8813…",
  "receipt_url": "https://api.qbank.cl/platform/v1/crypto/deposits/dep_8813…/receipt"
}
```

`tx_id` identifica la transacción on-chain. Una transacción por lotes puede
contener varias transferencias, por lo que la identidad completa del depósito
es `tx_id:event_index`; cada transferencia emite su propio webhook y asiento
de ledger. `event_index` es el índice de la transferencia (el índice del log
ERC-20 en redes EVM). `from_address` identifica al remitente, `deposit_id`
identifica el asiento acreditado y `receipt_url` es el comprobante brandeado
de ese depósito.

> **Importante**
No concilies un lote solo por `tx_id`: dos transferencias de una misma
transacción pueden pertenecer a cuentas distintas o tener montos distintos.
Persiste el par `tx_id` + `event_index` y deduplica el webhook con
`X-Webhook-Event-ID`.
> **Importante**
Envía **solo el activo de la wallet y por su red** (USDT a una wallet
USDT, USDC a una wallet USDC, USDC.e a una wallet USDC.e, BTC a la wallet
Bitcoin). USDT y USDC de Polygon son contratos separados. Las direcciones
son tuyas y estables: puedes reutilizarlas para todos tus depósitos.
### Tiempos de confirmación

| Red | Detección | Abono (confirmación de la red) |
|---|---|---|
| TRON | Casi inmediata | **~1 minuto** (19 confirmaciones) |
| Ethereum | Casi inmediata | **Algunos minutos** según congestión |
| Polygon | Casi inmediata | **~4–5 minutos** (128 confirmaciones por seguridad ante reorgs de Bor) |
| Bitcoin | Al primer bloque (~10 min) | **~30 minutos** (3 confirmaciones) |

El abono siempre llega con el webhook y el `tx_id` para verificarlo en el
explorador de la red.

## Transferir (retiros on-chain)

Envía USDT, USDC, USDC.e o BTC desde su saldo a cualquier dirección externa
(`asset` siempre debe ser explícito para Polygon).

```bash USDT por TRON
curl -X POST https://api.qbank.cl/platform/v1/crypto/withdrawals \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "chain": "tron",
    "to_address": "TVJ6…",
    "amount": "100.000000",
    "idempotency_key": "retiro-2026-07-07-b"
  }'
```

```bash USDC por Ethereum
curl -X POST https://api.qbank.cl/platform/v1/crypto/withdrawals \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "chain": "eth",
    "asset": "USDC",
    "to_address": "0x8f3B…",
    "amount": "50.000000",
    "idempotency_key": "retiro-usdc-2026-07-09-a"
  }'
```

```bash BTC por Bitcoin
curl -X POST https://api.qbank.cl/platform/v1/crypto/withdrawals \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "chain": "btc",
    "to_address": "bc1qw50…",
    "amount": "0.00050000",
    "idempotency_key": "retiro-btc-2026-07-15-a"
  }'
```

```bash USDC.e por Polygon
curl -X POST https://api.qbank.cl/platform/v1/crypto/withdrawals \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "chain": "polygon",
    "asset": "USDCE",
    "to_address": "0x8f3B…",
    "amount": "50.000000",
    "idempotency_key": "retiro-usdce-polygon-2026-11-06-a"
  }'
```

> **Nota**
En Bitcoin el destino puede ser una dirección bech32 (`bc1q…`), taproot
(`bc1p…`) o legacy (`1…` / `3…`). El **fee de red** de Bitcoin lo cubre la
propia operación — recibes el estado final por webhook como en cualquier
otro retiro.
Respuesta `202` — se debita `amount + fee` y la transacción se transmite:

```json
{
  "withdrawal_id": "5e8c…",
  "chain": "tron",
  "asset": "USDT",
  "to_address": "TVJ6…",
  "amount": "100.000000",
  "fee": "1.000000",
  "total_debit": "101.000000",
  "status": "processing",
  "tx_id": "…"
}
```

> **Nota**
Cada retiro guarda la dirección como [contacto](https://docs.cbpayapp.com/es/guides/contacts)
automáticamente — nómbralo con `"contact_name"` en el body, o desactívalo
con `"save_contact": false`. Para repetir un envío, usa
`"to_contact_id"` en vez de `to_address` (se usa la dirección guardada del
contacto para esa `chain`).
El estado final llega por el webhook `crypto_withdrawal_status_changed`:
**`completed`** (el `tx_id` es tu comprobante) o **`failed`** (se reembolsa
el débito completo).

También puedes consultar el retiro en cualquier momento:

```bash
curl https://api.qbank.cl/platform/v1/crypto/withdrawals/5e8c… \
  -H "Authorization: Bearer <token>"
```

```json
{
  "withdrawal_id": "5e8c…",
  "chain": "tron",
  "asset": "USDT",
  "to_address": "TVJ6…",
  "amount": "100.000000",
  "fee": "1.000000",
  "total_debit": "101.000000",
  "status": "completed",
  "status_code": "confirmed",
  "status_message": "confirmed on-chain",
  "tx_id": "7d1f…"
}
```

> **Nota**
Para mover saldo a **otra cuenta CBPay** no uses la blockchain: las
[transferencias internas](https://docs.cbpayapp.com/es/guides/transfers) son instantáneas y
gratis.
### Detalle del retiro y resumen final

Después de crear un retiro, el portal abre
`/crypto/withdrawals/{withdrawal_id}` y carga
`GET /v1/crypto/withdrawals/{withdrawal_id}`. Esta página es el resumen final
de la operación. Muestra el estado actual, activo, monto, comisión y débito
total, dirección de destino, red, ID de transacción cuando existe y las
acciones de recibo y tracking cuando viene `receipt_url`. La red se muestra
como `TRON`, `Ethereum`, `Polygon` o `Bitcoin`, y el ID de transacción abre el
enlace del explorador correspondiente.

La página se actualiza mientras el estado es `pending` o `processing` y deja
de hacerlo en un estado final. Un retiro completado incluye `tx_id`; uno
fallido muestra el estado final y el reembolso automático descrito arriba.
Un error 400, 403 o 404 se considera definitivo para la consulta y no se
reintenta indefinidamente.

```json
{
  "withdrawal_id": "5e8c…",
  "chain": "tron",
  "asset": "USDT",
  "to_address": "TVJ6…",
  "amount": "100.000000",
  "fee": "1.000000",
  "total_debit": "101.000000",
  "status": "completed",
  "tx_id": "7d1f…",
  "receipt_url": "https://business.cbpayapp.com/t/example"
}
```

La descarga del recibo y el enlace de tracking aparecen en el encabezado
cuando la respuesta incluye `receipt_url`. El botón para volver regresa a la
wallet de la misma red y activo.

### Espera transitoria de proceso (`waiting_funds`)

Un retiro puede mantenerse en el flujo de proceso mientras la plataforma completa un paso transitorio de proceso. La API lo expone como `status: "pending"` con `status_code: "waiting_funds"`; es un **estado transitorio de proceso**, no un error de saldo de tu cuenta ni un fallo final. El débito y el hold siguen asociados al mismo retiro, y la plataforma lo reanuda automáticamente con el mismo contexto de idempotencia.

La respuesta visible para la cuenta usa un mensaje corporativo neutral y nunca expone términos de tesorería, hot wallet o corredor:

```json
{
  "status": "pending",
  "status_code": "waiting_funds",
  "status_message": "Your withdrawal is being processed and will complete automatically. No action is needed.",
  "expected_funds_at": "2026-11-11T20:00:00Z",
  "tx_id": ""
}
```

`expected_funds_at` es una estimación RFC3339 y puede cambiar. Suscríbete a `crypto_withdrawal_status_changed` o consulta el retiro con `GET /v1/crypto/withdrawals/{withdrawalID}`. **No crees un retiro de reemplazo ni reintentes con una clave nueva**: la operación existente se reanuda sola. Si vuelves a enviar la solicitud, usa el `idempotency_key` original para que la API devuelva la operación existente.
### Travel Rule (retiros sobre el umbral)

Por regulación internacional (FATF R.16, "Travel Rule"), los retiros
on-chain **desde 1,000 USD** exigen declarar quién recibe los fondos antes
de mover el dinero. Bajo el umbral nada cambia. Hay dos caminos:

#### Wallet propia (self-hosted)

Si el destino es una wallet del propio titular (no un exchange), declara
`wallet_type` y el nombre del beneficiario:

```bash
curl -X POST https://api.qbank.cl/platform/v1/crypto/withdrawals \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "chain": "tron",
    "to_address": "TVJ6…",
    "amount": "1500.000000",
    "wallet_type": "self_hosted",
    "beneficiary_name": "Maria Perez",
    "idempotency_key": "retiro-2026-07-12-a"
  }'
```

La respuesta incluye `"travel_rule_status": "self_hosted_attested"`.

#### Otra institución (travel address)

Si el destino es una cuenta en otra institución compatible, pide al
beneficiario su **travel address** (código que empieza con `ta…`) y
envíala junto con su nombre — la dirección de pago la entrega la
institución receptora, por lo que `to_address` puede omitirse:

```bash
curl -X POST https://api.qbank.cl/platform/v1/crypto/withdrawals \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "chain": "tron",
    "amount": "1500.000000",
    "travel_address": "ta2AQSjBotWQf38c8sxYYK2Kfis…",
    "beneficiary_name": "Maria Perez",
    "idempotency_key": "retiro-2026-07-12-b"
  }'
```

El intercambio con la institución receptora ocurre en línea. Si aprueba,
el retiro sale hacia la dirección que ella entregó y la respuesta incluye
`"travel_rule_status": "approved"`. Si la institución rechaza
(`travel_rule_rejected`) o aún no responde (`travel_rule_pending`), el
retiro no se ejecuta y no se debita nada — reintenta más tarde con la
**misma** `idempotency_key`.

| Error | Qué significa | Qué hacer |
|---|---|---|
| `travel_rule_required` | Retiro sobre el umbral sin datos del beneficiario | Agrega `travel_address` o `wallet_type: "self_hosted"` + `beneficiary_name` |
| `travel_rule_beneficiary_required` | Falta `beneficiary_name` | Envía el nombre del titular del destino |
| `travel_rule_address_mismatch` | Tu `to_address` no coincide con la dirección aprobada por la institución receptora | Omite `to_address` o usa la dirección del intercambio aprobado |
| `travel_rule_rejected` | La institución receptora rechazó la transferencia | Verifica los datos del beneficiario con el destinatario |
| `travel_rule_pending` | La institución receptora aún no resuelve | Reintenta más tarde con la misma `idempotency_key` |
| `travel_rule_unavailable` | Intercambio temporalmente no disponible | Reintenta con la misma `idempotency_key` |

## Detalle del depósito acreditado

La lista de transacciones devuelve valores `deposit_id` como
`dep_8813c1b2-1d3e-4f5a-9b7c-2a6d8e0f1234`. Usa ese valor como parámetro de
ruta `depositID`; `depositID` es el nombre del parámetro, no otro identificador:

```bash
curl "https://api.qbank.cl/platform/v1/crypto/deposits/dep_8813c1b2-1d3e-4f5a-9b7c-2a6d8e0f1234" \
  -H "Authorization: Bearer <token>"
```

La respuesta está disponible solo después de acreditar el depósito e incluye
la cuenta, monto, referencia, estado, recibo, timestamps, cadena, hash y
dirección de origen. Los depósitos retenidos no aparecen como acreditados.

## Movimientos

```bash
# Actividad on-chain: depósitos + retiros, con tx_id y filtros de fecha
curl "https://api.qbank.cl/platform/v1/crypto/transactions?from=2026-07-01&to=2026-07-08" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "page": 1,
  "page_size": 50,
  "deposits": [
    {
      "chain": "tron",
      "asset": "USDT",
      "tx_id": "b1946ac9…",
      "reference": "b1946ac9…:0",
      "from_address": "TX9a…",
      "amount": "499.000000",
      "deposit_id": "dep_8813…",
      "receipt_url": "https://api.qbank.cl/platform/v1/crypto/deposits/dep_8813…/receipt",
      "created_at": "2026-07-07T12:10:00Z"
    }
  ],
  "withdrawals": [
    {
      "withdrawal_id": "5e8c…",
      "chain": "tron",
      "asset": "USDT",
      "to_address": "TVJ6…",
      "amount": "100.000000",
      "fee": "1.000000",
      "total_debit": "101.000000",
      "status": "completed",
      "tx_id": "7d1f…",
      "created_at": "2026-07-07T15:00:00Z"
    }
  ]
}
```

Para conciliar todas las transferencias de una misma transacción on-chain,
filtra por su hash exacto. Los depósitos calzan tanto con el hash simple como
con la referencia `tx_id:event_index`, por lo que un lote devuelve una fila
por transferencia:

```bash
curl "https://api.qbank.cl/platform/v1/crypto/transactions?from=2026-07-01&to=2026-07-08&tx_id=b1946ac92492d2347c6235b4d2611184e0f0f8c9d3a1e2b3c4d5e6f708192a3b&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"
```

Los depósitos retenidos están intencionalmente ausentes de
`GET /v1/crypto/transactions` porque todavía no fueron acreditados. Recupera
su notificación desde el log durable:

```bash
curl "https://api.qbank.cl/platform/v1/events/history?from=2026-07-01&to=2026-07-08&event_type=crypto_deposit_held&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"
```

El evento held contiene el mismo `tx_id` y `event_index` para identificar la
transferencia. Si compliance la libera, el evento posterior
`crypto_deposit_credited` lleva el mismo `hold_id`; si la rechaza, no se crea
una fila de crédito. El log de eventos se conserva 90 días: después de un
crédito, usa como fuente financiera los movimientos inmutables y el
comprobante.

```bash
# Saldo actual (available + held)
curl https://api.qbank.cl/platform/v1/balances \
  -H "Authorization: Bearer <token>"

# Historial contable completo (funding, retiros, comisiones de wallet…)
curl "https://api.qbank.cl/platform/v1/movements?type=funding&from=2026-07-01&to=2026-07-08" \
  -H "Authorization: Bearer <token>"
```

Cada depósito acredita el **saldo del activo de su wallet** (USDT, USDC o
BTC); las wallets son puertas de entrada, el saldo por moneda es uno solo.

## Errores

| HTTP | `error` | Causa |
|---|---|---|
| 400 | `invalid_chain` | Red no soportada (usa `tron`, `eth`, `polygon` o `btc`) |
| 400 | `invalid_asset` | Combinación red/activo sin riel on-chain (soportadas: `tron`/`usdt`, `eth`/`usdt`, `eth`/`usdc`, `polygon`/`usdt`, `polygon`/`usdc`, `polygon`/`usdce`, `btc`/`btc` — `GOLD` no opera on-chain) |
| 400 | `invalid_filter` | Un filtro está mal formado o supera su tope; corrígelo y reintenta |
| 400 | `invalid_tx_id` | `tx_id` no es un hash válido; envía el hash sin caracteres adicionales |
| 400 | `invalid_format` | El formato de exportación debe ser `csv` o `xlsx` |
| 400 | `invalid_section` | El filtro `section` debe ser `all`, `deposits` o `withdrawals`; corrige el valor y reintenta |
| 400 | `invalid_filter_combination` | `tx_id` no se puede combinar con `status`, `chain`, `asset` ni `search`; deja solo `tx_id` o elimínalo |
| 400 | `to_address_required` | Falta la dirección destino del retiro |
| 402 | `insufficient_funds` | Saldo insuficiente en ese activo (para el retiro o la comisión de creación) |
| 409 | `crypto_disabled` | La red o el par crypto está deshabilitado global o administrativamente; no crees una operación de reemplazo |
| 422 | `wallet_limit_reached` | La cuenta ya tiene su wallet de depósito de esa combinación red+activo (aplica a personas y empresas) |
| 422 | (retiro con `status: failed`) | Rechazado al transmitir; débito reembolsado |
| 503 | `withdrawals_unavailable` | Retiros no habilitados aún para este corredor |
| 503 | `crypto_controls_unavailable` | No se pudo leer el estado de controles crypto; repite el mismo request idempotente cuando se recupere el storage de controles |
## FAQ

#### ¿Tengo que crear las wallets de depósito?
No. Toda cuenta nace con sus wallets de depósito para todos los pares
soportados (`tron:usdt`, `eth:usdt`, `eth:usdc`, `polygon:usdt`, `polygon:usdc`, `polygon:usdce`, `btc:btc`), sin costo. El
endpoint de creación solo auto-repara un par faltante — una segunda wallet
del mismo par responde `wallet_limit_reached` (422).
#### ¿Cuándo se acredita un depósito a mi saldo?
La detección es casi en tiempo real (`pending`); el crédito ocurre cuando la
red alcanza las confirmaciones requeridas de esa chain. Síguelo con
`GET /v1/crypto/transactions` o los webhooks de `crypto_deposit`.
#### ¿Qué pasa si mi retiro falla?
El monto debitado (incluida la comisión) se reembolsa a tu saldo
automáticamente. Reintenta con la **misma** `idempotency_key` — la
plataforma jamás re-transmite por su cuenta.
#### ¿Por qué mi retiro pide datos del beneficiario?
Los retiros sobre el umbral USD de Travel Rule de tu organización exigen
`wallet_type: self_hosted` más `beneficiary_name`, o una `travel_address`
(los errores 422 `travel_rule_*` te guían campo a campo).
#### ¿Puedo retirar GOLD on-chain?
No — GOLD es un saldo solo de ledger sin riel on-chain. Conviértelo primero
con [Swaps](https://docs.cbpayapp.com/es/guides/swaps) a un asset retirable.
#### ¿Por qué mi retiro se bloqueó con compliance_hold?
El retiro quedó retenido para revisión y **no** fue procesado: no se movieron
fondos y tu `idempotency_key` no se consumió. El portal muestra una línea de
referencia copiable con hora UTC, código del error y request corto. Inclúyela
al contactar a soporte; la razón exacta de compliance no se informa.
Los errores de límites money-out están en la referencia pública de errores.

## Visibilidad AML/CFT de los retiros crypto

La respuesta del retiro para la cuenta sigue siendo neutral respecto del
proveedor. Un hold de compliance no expone el motivo interno: el retiro queda
fallido o retenido según su estado, y la API no muestra los detalles del caso a
la cuenta. No crees un retiro de reemplazo después de un 5xx o timeout; lee el
recurso existente y reintenta con la misma `idempotency_key`.

Los administradores de la organización pueden revisar los campos restringidos
en el detalle de la review de la organización. Consulta la guía del firewall transaccional de CBPay Admin para
`screening_state`, `compliance_hold` y `dispatch_outcome`.
