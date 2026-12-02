---
title: "Swaps"
description: "Convierte entre tus saldos USD, USDT, USDC, BTC, GOLD, SILVER y PLATINUM al instante, con cotización previa y a la tasa de ejecución del momento"
slug: es/guides/swaps
lang: es
source_url: https://docs.cbpayapp.com/es/guides/swaps
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

> **Importante**
**Cambio incompatible — 2026-11-13.** Los saldos BOB, MXN, ARS y CLP, junto con los espejos `BANK_*`, viven solo en Banking. Los payouts, swaps, transferencias internas, tarjetas, checkout, POS y comisiones de la plataforma rechazan la liquidación fiat con HTTP `400`. Las cuentas legacy conservan su default explícito `USDT`; las cuentas nuevas usan `USD` como saldo principal. Usa Banking para las operaciones fiat.
Los **swaps** convierten saldo entre tus siete activos — `USD`, `USDT`, `USDC`,
`BTC`, `GOLD`, `SILVER` y `PLATINUM` — de forma **síncrona e instantánea**, sin que la plata salga
de tu cuenta. Cualquier par funciona (también `BTC` ↔ `GOLD` directo,
y `USD` ↔ `USDT` a 1:1 exacto); el fiat local (`BOB`, `MXN`, `ARS`) aún
no es intercambiable (`invalid_pair`). La
tasa que ves en la cotización es la tasa a la que se ejecuta: la comisión
de conversión está **incluida en la tasa**, no se debita como una línea
aparte. La respuesta expone la comisión de cada punta y el total efectivo.

```mermaid
flowchart LR
    quote["GET /v1/swaps/quote<br/>(indicativa, gratis)"] --> swapNode["POST /v1/swaps<br/>(tasa del momento)"]
    swapNode -->|"atómico en el ledger"| saldos["saldo BTC baja<br/>saldo GOLD sube"]
    swapNode --> historial["GET /v1/swaps<br/>(historial + detalle)"]
```

## 1. Cotiza (opcional, gratis)

```bash
curl "https://api.qbank.cl/platform/v1/swaps/quote?from_asset=USDT&to_asset=BTC&amount=1000" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "from_asset": "USDT",
  "to_asset": "BTC",
  "from_amount": "1000.000000",
  "to_amount": "0.01568419",
  "rate": "0.00001568",
  "fees": [
    {"leg": "from", "asset": "USDT", "percent": "0.20"},
    {"leg": "to", "asset": "BTC", "percent": "0.15"}
  ],
  "fee_total_pct": "0.3500",
  "fee_note": "included_in_rate",
  "indicative": true
}
```

La cotización es **indicativa**: el swap se ejecuta a la tasa del momento
del `POST` (los precios de BTC y GOLD se mueven). Para pares entre
stablecoins (`USDT` ↔ `USDC`) la tasa es estable. En el portal, Convertir
muestra la comisión junto a cada activo y el total; `fee_note:
included_in_rate` significa que no hay un débito adicional.

## 2. Ejecuta el swap

```bash USDT → BTC
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "USDT",
    "to_asset": "BTC",
    "amount": "1000",
    "idempotency_key": "swap-2026-07-10-a"
  }'
```

```bash BTC → GOLD (directo)
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "BTC",
    "to_asset": "GOLD",
    "amount": "0.01",
    "idempotency_key": "swap-2026-07-10-b"
  }'
```

```bash USDT → USDC
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "USDT",
    "to_asset": "USDC",
    "amount": "500",
    "idempotency_key": "swap-2026-07-10-c"
  }'
```

`amount` va en la moneda de **origen** (`from_asset`), con hasta sus
decimales (6 para USDT/USDC/GOLD/SILVER/PLATINUM, 8 para BTC).

Respuesta `201` — el swap es síncrono, tu saldo cambia al instante:

```json
{
  "swap_id": "8a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "from_asset": "USDT",
  "to_asset": "BTC",
  "from_amount": "1000.000000",
  "to_amount": "0.01568419",
  "rate": "0.00001568",
  "fees": [
    {"leg": "from", "asset": "USDT", "percent": "0.20"},
    {"leg": "to", "asset": "BTC", "percent": "0.15"}
  ],
  "fee_total_pct": "0.3500",
  "fee_note": "included_in_rate",
  "status": "completed",
  "idempotency_key": "swap-2026-07-10-a",
  "created_at": "2026-07-10T15:00:00Z"
}
```

Replay con la misma `idempotency_key` → `200` con el swap original y
`idempotency_hit: true` — **jamás se re-ejecuta**.

## 3. Consulta e historial

```bash
# Historial con paginación, fechas y filtro por moneda (matchea ambas puntas)
curl "https://api.qbank.cl/platform/v1/swaps?from=2026-07-01&to=2026-07-10&asset=BTC&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"

# Detalle
curl https://api.qbank.cl/platform/v1/swaps/{swap_id} \
  -H "Authorization: Bearer <token>"
```

En tu historial de movimientos (`GET /v1/movements`) y en la
[cartola](https://docs.cbpayapp.com/es/guides/statement) el swap aparece como `swap_out` en la moneda
de origen y `swap_in` en la de destino, cada uno cuadrando en su sección.

## Reglas y límites

### Topes para activos volátiles

BTC, GOLD, SILVER y PLATINUM usan un pozo propio por cuenta:

| Tope | Valor | Ventana |
|---|---:|---|
| Por operación | 100.000 USDT equivalente | Cada swap que toca un activo volátil |
| Volumen móvil | 500.000 USDT equivalente | 24 horas por cuenta |

Estos topes son independientes del pozo de payouts/tarjetas, que conserva
10.000 USDT por operación y 50.000 USDT de volumen móvil en 24 horas. El
control usa el valor equivalente en USDT de la operación. Por ejemplo, un swap
por exactamente 100.000 USDT está dentro del tope; uno por 100.000,01 USDT
responde `422 settlement_limit_exceeded`. `GET /v1/settlement` muestra tus
topes.

- **Misma cuenta**: la plata nunca sale de tu cuenta — solo cambia de
  moneda. Por eso no pide OTP.
- **Cualquier par** entre `USDT`, `USDC`, `BTC` y `GOLD` (origen ≠ destino).
- **Tasa de ejecución del momento**: para BTC y GOLD se usa el precio de
  ejecución en vivo; si el precio no está disponible o está desactualizado,
  el swap se rechaza con `503 pricing_unavailable` (nunca se ejecuta con un
  precio viejo).
- **Límites para monedas volátiles** (BTC/GOLD/SILVER/PLATINUM, pozo propio de swaps:
  100.000 USDT por operación y 500.000 USDT móviles en 24 h por cuenta; payouts y
  tarjetas conservan su pozo separado de 10.000 / 50.000): `GET /v1/settlement`
  muestra los tuyos. USDT ↔ USDC no tiene límite.
- Requiere tu [verificación de identidad](https://docs.cbpayapp.com/es/guides/kyc-overview) aprobada y el
  servicio `swaps` habilitado.

### Protección de precio BTC

Para swaps BTC de USD 1,000 o más, CBPay compara la referencia de ejecución
con el libro de mercado antes del swap. La cotización del mercado se pide con
la cantidad real de BTC del swap, no con una muestra pequeña fija. Así el guard
es representativo para operaciones grandes y conserva el umbral de divergencia
del 1%. Si la divergencia supera el umbral
configurado, responde `422 guard_diverged`; espera la convergencia o divide la
operación y reintenta con la misma `idempotency_key`. Si el mercado no está
disponible temporalmente, el swap puede continuar con una alerta operativa y
siguen aplicando las protecciones del precio de ejecución. Esta protección no
aplica a conversiones internas de checkout/payin ni a flujos OTC.

## Errores

| HTTP | `error` | Causa | Solución |
|---|---|---|---|
| 400 | `invalid_asset` | Moneda fuera de USDT/USDC/BTC/GOLD/SILVER/PLATINUM | Revisa `from_asset`/`to_asset` |
| 400 | `invalid_pair` | Origen y destino son la misma moneda | Elige monedas distintas |
| 400 | `invalid_amount` | Monto inválido o demasiados decimales | Respeta los decimales de la moneda origen |
| 400 | `amount_too_small` | El monto no alcanza ni la unidad mínima del destino | Sube el monto |
| 400 | `swap_asset_disabled` | Una de las monedas está deshabilitada para tu organización | Contacta a tu operador |
| 400 | `idempotency_key_required` | Falta la clave de idempotencia | Envíala en el body o header |
| 402 | `insufficient_funds` | Saldo insuficiente en la moneda origen | Fondea o baja el monto |
| 403 | `verification_required` / `service_disabled` | Cuenta sin verificar o servicio apagado | Completa tu onboarding / contacta a tu operador |
| 422 | `settlement_limit_exceeded` | El swap supera el tope por operación de monedas volátiles | Divide la operación |
| 422 | `settlement_daily_limit_exceeded` | Superaste tu volumen 24 h en monedas volátiles | Reintenta más tarde |
| 422 | `guard_diverged` | La referencia BTC superó el umbral de divergencia pre-trade | Espera la convergencia o divide la operación; reintenta con la misma idempotency key |
| 503 | `pricing_unavailable` | Precio de ejecución no disponible o viejo | Reintenta en unos minutos |

## Preguntas frecuentes

#### ¿Dónde veo la comisión de conversión?
La pantalla Convertir muestra una comisión para cada punta y el
`fee_total_pct` efectivo. Los mismos valores vienen en `fees` en las
respuestas de quote y swap; `fee_note` es `included_in_rate`.
#### ¿Por qué la tasa incluye la comisión de conversión?
La tasa cotizada es la tasa **de ejecución** de tu cuenta: incluye el costo
de proveer la conversión instantánea y garantizada (liquidez inmediata, sin
slippage, sin salir de tu cuenta). Es la misma filosofía de las tasas de
payouts y payins: lo cotizado es exactamente lo que recibes, sin comisiones
lo que recibes. La comisión queda incorporada a esa tasa para que el monto
de destino sea final y no exista un segundo débito.
#### ¿Por qué la comisión tiene dos puntas?
La conversión aplica el spread configurado al activo que entregas y al que
recibes. `fee_total_pct` es la suma efectiva para el par; es informativo y
no crea una segunda entrada en el ledger.
#### ¿La cotización del quote está garantizada?
No — es indicativa. BTC y GOLD se mueven, así que la ejecución usa el
precio del momento del POST. Entre stablecoins (USDT ↔ USDC) la diferencia
es imperceptible. Si necesitas certeza absoluta del monto recibido, revisa
el `to_amount` de la respuesta del swap (esa es la cifra final, ya
acreditada).
#### ¿Puedo deshacer un swap?
No hay "deshacer": un swap ejecutado es final (tu saldo ya cambió). Puedes
hacer el swap inverso cuando quieras, a la tasa vigente de ese momento.
#### ¿Cuáles son los topes de activos volátiles?
BTC, GOLD, SILVER y PLATINUM tienen un tope propio de 100.000 USDT
equivalente por operación y 500.000 USDT de volumen móvil en 24 horas por
cuenta. Payouts y tarjetas conservan su pozo separado de 10.000 / 50.000 USDT.
El control usa el valor real de la operación.
#### ¿Por qué mi swap BTC→GOLD fue rechazado por límite si era mi primer swap del día?
Los swaps tienen su propio pozo de 24 h (500.000 USDT por cuenta), separado de
payouts y tarjetas — solo otros swaps pudieron haberlo llenado. Lee el error:
`settlement_limit_exceeded` significa que esta operación sola superó los 100.000 USDT;
`settlement_daily_limit_exceeded` significa que tus swaps de las últimas 24 horas
superaron los 500.000 USDT. Ojo que al revés no es simétrico: el pozo de
payouts/tarjetas todavía cuenta el volumen de swaps, así que operar mucho puede
bloquear un payout posterior por 24 horas. Consulta tus topes en
`GET /v1/settlement`.
#### ¿Qué gano teniendo saldo en GOLD o BTC?
GOLD representa gramos de oro fino y BTC bitcoin: exposición al precio del
activo sin salir del ecosistema. Puedes pagar payouts, comisiones y compras
con tarjeta directo desde esos saldos (settlement multi-asset), y volver a
USDT/USDC cuando quieras con un swap.
## USD como activo principal del ledger

Las cuentas usan `USD` como valor predeterminado de `settlement_asset` y
`payin_settlement_asset`; cámbialo cuando quieras con `PUT /v1/settlement`.
Las operaciones en vuelo nunca se vuelven a cotizar.

Los montos del ledger en USD usan centavos (dos decimales). Los créditos y
d débitos directos, las comisiones y los flujos de payout, checkout, POS y
tarjetas usan USD solo cuando el campo de activo de ese flujo lo acepta. Los
swaps entre USD y USDT usan paridad 1:1 y no consultan un oráculo FX. Los saldos y operaciones money-out fiat ahora pertenecen a [Banking](https://docs.cbpayapp.com/es/guides/banking); el comportamiento anterior del ledger fiat queda solo como referencia histórica.

Un payin acreditado directamente a una cuenta USD-principal expone
`credit_asset: USD` y el monto fiat acreditado en centavos; `usdt_credited`
sigue siendo el equivalente USD para reportes. El hold de una controversia
sigue el activo acreditado: los créditos USD usan `hold_asset: USD`. `disputed` y `held` usan las
unidades del activo retenido; `disputed_usdt` y `held_usdt` son equivalentes
normalizados.

El swap puede tener una cobertura interna de back-office. Esto no cambia el
request ni la respuesta de `POST /v1/swaps`, la tasa de ejecución ni el
contrato del ledger de la cuenta.

## Referencia para checkout y ledger

El mismo significado de tasa se usa fuera de swaps: checkout expone `due_rate`, `rate_pair` y los campos de comisión incluida antes del pago, mientras `GET /v1/movements` registra `executed_rate`, `rate_pair` y `rate_source` después de ejecutar. La cotización es indicativa; el movimiento o la respuesta del swap completado es el registro histórico.
