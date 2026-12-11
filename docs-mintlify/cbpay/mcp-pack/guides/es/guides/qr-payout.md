---
title: "Payout QR"
description: "Escanea un QR de cobro (Bolivia, PIX de Brasil) y pagalo en dos pasos: escaneo gratis, confirmacion con cobro"
slug: es/guides/qr-payout
lang: es
source_url: https://docs.cbpayapp.com/es/guides/qr-payout
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

En Bolivia (QR interoperable local) y en Brasil (**QR PIX**, incluido el
código "copia e cola") también puedes **pagar a un QR de cobro** en dos
pasos: escanear y confirmar. El escaneo es **gratis**; solo se cobra al
confirmar, igual que un payout normal (tu tasa + fijo). Si no envías
`country`/`currency`, se asume Bolivia (BOB); para Brasil envía
`country: "BR"` y `currency: "BRL"`.

```mermaid
flowchart LR
    scan["1. POST qr/scan<br/>(gratis)"] --> datos["Datos del destinatario<br/>+ provider_reference"]
    datos --> confirmaUsuario{"¿El usuario<br/>confirma?"}
    confirmaUsuario -->|"Sí"| confirm["2. POST qr/confirm<br/>(se cobra: tu tasa + fijo)"]
    confirmaUsuario -->|"No"| fin["Nada se cobró"]
    confirm --> resultado{"Resultado<br/>síncrono"}
    resultado -->|"completed"| pagado["Pagado — débito consumido"]
    resultado -->|"failed"| refund["Reembolso automático<br/>completo"]
```

## 1. Escanea el QR (gratis)

#### Bolivia

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/scan \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "qr_payload": "<contenido del QR>",
    "currency": "BOB"
  }'
```

Devuelve los datos del destinatario para que el usuario confirme a quién le
paga:

```json
{
  "scan_id": "…",
  "provider_reference": "…",
  "beneficiary_name": "Juan Quispe",
  "destination_account": "…",
  "amount": "700.00",
  "currency": "BOB",
  "glosa": "",
  "status": "…"
}
```

#### Brasil (QR PIX)

`qr_payload` acepta el contenido crudo del QR PIX (BR Code EMV) **o el
código "copia e cola"** — son el mismo string:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/scan \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BR",
    "currency": "BRL",
    "qr_payload": "00020126360014br.gov.bcb.pix0114+5511998765432520400005303986540575.005802BR5913LOJA DA MARIA6009SAO PAULO62110507PED423163040BF9"
  }'
```

El escaneo decodifica el BR Code localmente (valida su checksum) y
devuelve la llave PIX de destino, el nombre del comercio y el monto si el
QR lo trae fijo:

```json
{
  "scan_id": "PIXSCAN-…",
  "provider_reference": "<el mismo payload EMV>",
  "beneficiary_name": "LOJA DA MARIA",
  "destination_account": "+5511998765432",
  "amount": "75.00",
  "currency": "BRL",
  "glosa": "",
  "status": "scanned"
}
```

- `amount` vacío = QR de **monto abierto**: tú decides cuánto pagar en el
  confirm. Con monto fijo, el confirm debe enviar exactamente ese monto.
- Se soportan QR PIX **estáticos** y QR dinámicos BACEN COB/COBV. El dinámico
  se resuelve durante el scan y devuelve una referencia terminada en `#txid`;
  usa la [guía de PIX dinámico](https://docs.cbpayapp.com/es/guides/pix-dynamic).
- Un payload alterado o incompleto responde `400` (checksum CRC inválido).

## 2. Confirma el pago (se cobra aquí)

#### Bolivia

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_reference": "<del scan>",
    "amount": "700.00",
    "currency": "BOB",
    "description": "Pago QR almuerzo",
    "idempotency_key": "qr-2026-07-07-a"
  }'
```

#### Brasil (QR PIX)

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BR",
    "currency": "BRL",
    "provider_reference": "<del scan>",
    "amount": "75.00",
    "description": "Pedido 4231",
    "idempotency_key": "qr-br-2026-07-16-a"
  }'
```

- `amount` siempre es obligatorio: si el QR trae monto fijo debe coincidir
  exacto — si no, recibes `422` con el payout en `status: failed`
  (`status_message: "amount mismatch: the qr requires exactly 75.00 BRL"`)
  y el **reembolso ya aplicado**; corrige el monto y reintenta con clave
  nueva. Si es de monto abierto, el que envíes es el que se paga.
- Un QR PIX **estático es reutilizable por diseño** (el QR impreso de un
  comercio se paga muchas veces): puedes pagarlo de nuevo con una
  `idempotency_key` distinta. Un intento fallido **no inutiliza el QR**.
- El pago sale por el mismo riel PIX del método `pix` (24/7); el `txid`
  del QR viaja con el pago para que el comercio concilie automático.

- Se debita el equivalente del saldo predeterminado más el fijo a **tu tasa**, igual que un
  `bank_transfer`.
- El resultado es **síncrono**: la respuesta ya trae el estado final
  (`completed` o `failed` con reembolso automático) — sin esperas.
- Reintentos con la misma `idempotency_key` devuelven el payout original.
  En Bolivia la referencia del scan es de un solo uso (un QR escaneado solo
  puede pagarse una vez); en Brasil el QR PIX estático es reutilizable y
  cada pago lleva su propia clave.
El confirm también acepta `settlement_asset` (`USDT`, `USDC`, `BTC`, `GOLD`,
`SILVER` o `PLATINUM`) para elegir el saldo virtual que se debita; si se omite,
se usa el activo predeterminado de la cuenta. El servidor genera los
identificadores internos del pago: el integrador solo envía la referencia
devuelta por `scan` y el monto con dos decimales.

### Seleccionar una fuente bancaria BO/BOB

En un payout BO/BOB, `source_instrument_id` es el selector explícito del
origen para un instrumento de depósito activo con `purpose: "banking"`. Solo
es válido cuando el settlement efectivo es `BOB`. Si envías el campo mientras
el payout liquida en `USD` (u otro activo distinto de BOB), la API responde
`422 invalid_source_instrument` **antes de cualquier débito**; nunca vuelve en
silencio a la cuenta madre.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_reference": "<del scan BO>",
    "amount": "700.00",
    "currency": "BOB",
    "settlement_asset": "USD",
    "source_instrument_id": "a1d4b7c0-1234-5678-9abc-def012345678",
    "idempotency_key": "qr-bo-source-usd-001"
  }'
```

```json
{
  "error": "invalid_source_instrument",
  "message": "source_instrument_id requires settlement in BOB"
}
```

Cuando `settlement_asset` es `USD` y omites `source_instrument_id`, el payout
usa el saldo de settlement de la cuenta madre aunque existan varios
instrumentos banking BO/BOB activos. La respuesta es el payout normal, con
`settlement_asset: "USD"` y su `status` final; no aparece un error de
ambigüedad. Selecciona una fuente bancaria explícitamente solo para un payout
con settlement BOB.

### Reconciliación del estado

Si la respuesta síncrona no puede demostrar un estado terminal, el payout
queda en `processing`. Consulta el recurso existente:

```http
GET /v1/payouts/{payoutID}
```

No crees otro payout ni uses una clave nueva. Repite la lectura hasta obtener
`completed` o `failed`; un `failed` de confirmación implica que el débito ya
fue reembolsado. Si el cliente repite el confirm con la misma clave, recibe
el payout original con `idempotency_hit: true`.

## Llaves PIX de Brasil que requieren documento

Para un QR PIX de Brasil, `POST /v1/payouts/qr/scan` devuelve `key_type` con
uno de estos valores: `tax_id`, `email`, `phone` o `evp`, además de
`requires_document`. Una llave `tax_id` es el propio CPF/CNPJ y puede
confirmarse sin otro documento. Para una llave email, teléfono o EVP,
confirma enviando `document_type` (`CPF` o `CNPJ`) y `document_id`:

```json
{
  "country": "BR",
  "currency": "BRL",
  "provider_reference": "<provider_reference del scan>",
  "amount": "75.00",
  "document_type": "CPF",
  "document_id": "52998224725",
  "idempotency_key": "qr-br-doc-001"
}
```

Los dos campos de documento son opcionales para `tax_id` y deben enviarse
juntos para cualquier otra llave. Si confirmas un QR no-`tax_id` sin ellos,
la API devuelve `422 core_rejected` con instrucciones para repetir el confirm
con el documento del beneficiario. Un documento distinto de la llave
`tax_id` se rechaza. Reutilizar la misma llave de idempotencia con otro
documento devuelve `409 idempotency_conflict`; conserva la llave y el payload
originales al reconciliar una respuesta ambigua.

## Errores

| HTTP | Código | Qué hacer |
|---|---|---|
| 400 | `invalid_qr_payload` | El QR es ilegible, corrupto, vencido, pagado, removido o tiene una firma inválida. Si el riel no puede llevar el `txid` dinámico, se rechaza antes del insert y no consume la clave; usa un riel compatible con DICT/txid y no reintentes la misma clave. Pide un QR fresco solo si el QR venía corrupto. |
| 400 | `idempotency_key_required` | Los QR estáticos reusables exigen `idempotency_key` explícita en el confirm |
| 402 | `insufficient_funds` | Fondea tu saldo y reintenta con la misma clave |
| 403 | `compliance_hold` | El payout quedó retenido para revisión y no fue procesado: no se movieron fondos y tu `idempotency_key` no se consumió. El portal muestra una línea de referencia copiable con hora UTC, código del error y request ID corto; la razón exacta de compliance no se informa |
| 422 | `invalid_source_instrument` | Enviaste `source_instrument_id`, pero el settlement efectivo no es BOB; elimina el campo para debitar la cuenta madre o usa settlement BOB al seleccionar una fuente bancaria. El rechazo ocurre antes del débito |
| 422 | `ambiguous_source_instrument` | Hay varios instrumentos banking BO/BOB activos cuando se debe elegir una fuente; envía el UUID seleccionado en `source_instrument_id` |
| 422 | payout `failed` + refund | El monto no calza con un QR de monto fijo, o el riel rechazó el pago — el débito se reembolsa automáticamente |
| 503 | `channel_unavailable` | Riel temporalmente no disponible; reintenta más tarde con la misma clave |

El catálogo general de errores vive en [Errores](https://docs.cbpayapp.com/es/errors).

## FAQ

#### ¿Escanear un QR tiene costo?
No — el scan es una lectura local gratuita. Solo se cobra cuando el confirm
crea el payout.
#### ¿Puedo pagar el mismo QR dos veces?
Los QR de un solo uso (referencia fija) admiten un único pago. Los QR
estáticos reusables pueden pagarse legítimamente más de una vez — por eso
el confirm exige una `idempotency_key` explícita por pago.
#### ¿Se soportan QR dinámicos?
Sí. COB y COBV se resuelven en scan y nuevamente en confirm. Usa la referencia
exacta con `#txid`; revisa la [guía de PIX dinámico](https://docs.cbpayapp.com/es/guides/pix-dynamic).
#### ¿Qué tasa FX aplica?
La misma que un payout normal: la tasa cotizada en el confirm, congelada
para esa operación, con tu spread ya incluido.
#### ¿Y si el monto escaneado difiere de lo que quiero pagar?
Los QR de monto fijo se pagan exacto; un descalce falla el payout con
reembolso automático. Los QR de monto abierto aceptan el monto que pases en
el confirm.
#### ¿Por qué falló mi payout con source al usar USD?
`source_instrument_id` selecciona un origen bancario BO/BOB solo para
settlement BOB. Con `settlement_asset: "USD"` se rechaza con
`422 invalid_source_instrument` antes de cualquier débito. Elimina el campo
para pagar desde la cuenta madre; aunque existan varios instrumentos banking
BO/BOB activos, omitir el source no genera ambigüedad para USD.
#### ¿Cómo reintento un confirm fallido sin riesgo?
Reintenta con la **misma** `idempotency_key` — el QR jamás se "quema" por
errores de validación: nada se crea hasta que el payload valida.
