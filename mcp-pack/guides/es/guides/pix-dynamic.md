---
title: "QR PIX dinámico (COB y COBV)"
description: "Resuelve y confirma cobranzas PIX dinámicas BACEN de forma segura."
slug: es/guides/pix-dynamic
lang: es
source_url: https://docs.cbpayapp.com/es/guides/pix-dynamic
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

Un QR PIX dinámico BACEN contiene una dirección de cobranza. CBPay soporta
`cob` (cobranza inmediata) y `cobv` (cobranza con vencimiento, descuento,
interés y multa). Escanear solo lee; el dinero se mueve al confirmar.

> **Importante**
La referencia dinámica se usa una sola vez. Nunca inventes
`provider_reference`, confirmes sin un scan exitoso ni reenvíes una operación
después de una respuesta ambigua posterior al insert.
```mermaid
sequenceDiagram
  participant I as Integrador
  participant C as CBPay
  participant B as Banco receptor
  I->>C: POST /v1/payouts/qr/scan
  C->>B: Resolver location + verificar JWS
  B-->>C: COB/COBV ATIVA + txid + monto
  C-->>I: 200 scanned + provider_reference#txid
  I->>C: POST /v1/payouts/qr/confirm
  C->>B: Resolver de nuevo + pagar por DICT con txid
  B-->>C: Resultado final o transitorio
  C-->>I: 202 completado/fallido o 502
```

## 1. Escanear

Envía el EMV completo (“copia e cola”) a la operación gratuita:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/scan \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"country":"BR","currency":"BRL","qr_payload":"<EMV BACEN completo>"}'
```

Ejemplo COBV:

```json
{
  "scan_id": "PIXSCAN-9F2C41AA0B7D3E55",
  "provider_reference": "<EMV>#txid=a1b2c3d4e5f6478890abcdef12345678",
  "beneficiary_name": "GV EVENTOS LTDA",
  "destination_account": "contato@eventos.com",
  "amount": "103.00",
  "currency": "BRL",
  "status": "scanned",
  "qr_type": "dynamic",
  "cob_type": "cobv",
  "due_date": "2030-01-15",
  "expires_at": "",
  "amount_mutable": false,
  "amount_breakdown": {
    "original":"100.00","abatimento":"","discount":"0.00",
    "interest":"1.00","fine":"2.00","final":"103.00"
  }
}
```

Guarda y reutiliza sin cambios el `provider_reference` entregado por el scan.
Para `cob`, usa el monto vigente y revisa `expires_at`. Para `cobv`, revisa
`due_date` y el desglose. `amount_mutable: true` significa que debes enviar
el monto elegido en la confirmación; si es `false`, debe coincidir exactamente
con el monto final resuelto.

Solo se pagan cobranzas `ATIVA` y vigentes. COBV calcula `DPP` como hoy en
São Paulo; no se agenda un pago futuro.

## 2. Confirmar

La confirmación vuelve a resolver la dirección, exige el mismo `txid` y paga
por DICT con la llave PIX real:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
    "country":"BR","currency":"BRL",
    "provider_reference":"<EMV>#txid=a1b2c3d4e5f6478890abcdef12345678",
    "amount":"103.00","description":"Factura 4231",
    "idempotency_key":"pixdyn-4231-20261206-01"
  }'
```

La respuesta es el payout normal, con `status: "completed"` o un estado que
debe reconciliarse. Los montos son strings decimales: no uses floating point.

## Matriz de rieles

| Riel | Scan | Confirm | Regla |
| --- | --- | --- | --- |
| Riel con DICT | Resuelve COB/COBV y verifica la respuesta firmada | Paga por DICT con llave y `txid` | El `txid` viaja en el cashout para conciliar. |
| Riel dinámico solo lectura | Resuelve para lectura | Rechaza con error del riel | Si no transmite el `txid`, no debe pagar la llave desnuda. |

El integrador no elige proveedor ni debe quitar `#txid`.

## Estados y recuperación

Un error estructural antes del insert responde `400` y no consume la clave.
Si falla la resolución después del insert, la operación queda `202 pending`;
el sweep la lleva a `failed` y devuelve el débito. Un timeout transitorio con
resultado desconocido responde `502`.

| Caso | Respuesta | Qué hacer |
| --- | --- | --- |
| Firma inválida, vencida, pagada o removida | `400 invalid_qr_payload` | Pide un QR fresco. |
| Banco no responde temporalmente | `502 payout_provider_failed` | Lee el payout; después escanea nuevamente con clave nueva. |
| Cambió el `txid` | `pending` → `failed` + refund | Reescanea y usa el nuevo `provider_reference`. |
| Cambió el monto | payout fallido + refund | Muestra el nuevo monto y confirma con clave nueva. |
| Confirm dinámico en riel sin passthrough | error de riel | Usa un riel compatible; nunca pagues la llave desnuda. |

Ante un transitorio, la regla es **clave nueva + re-scan**. No reintentes con
la misma clave una operación posterior al insert.

## KYT, consulta y errores

Vuelve a ejecutar KYT usando el `#txid` antes del confirm y conserva la
evidencia de scan, JWS, monto, desglose y payout. Para estados no terminales:

```bash
curl https://api.qbank.cl/platform/v1/payouts/<payoutID> \
  -H "Authorization: Bearer <token>"
```

| HTTP | Código | Solución |
| ---: | --- | --- |
| 400 | `invalid_qr_payload` | Escanea el EMV completo; no armes la referencia. |
| 400 | `invalid_request` | Completa país, moneda y campos obligatorios. |
| 409 | `idempotency_conflict` | Conserva la clave y payload originales. |
| 422 | `core_rejected` | Lee el payout; el débito fue devuelto. |
| 400 | `invalid_qr_payload` | El riel no puede llevar el txid. Se rechaza antes del insert y no consume la clave de idempotencia. Usa un riel compatible con DICT/txid; no reintentes la misma clave. Pide un QR fresco solo si el QR venía corrupto. |
| 502 | `payout_provider_failed` | Trátalo como desconocido, lee y sigue el flujo de re-scan. |

## FAQ

#### ¿Cuál es la diferencia entre COB y COBV?
COB es inmediata. COBV tiene vencimiento y el banco puede sumar interés y
multa o aplicar descuento; paga el `final` devuelto.
#### ¿Puedo confirmar directamente con el texto del QR?
No. El confirm dinámico exige la referencia exacta del scan, incluido
`#txid`, para impedir pagos a una location no verificada.
#### ¿Qué hago después de un 502?
No reenvíes el confirm. Lee el payout. Si el cliente debe intentar otra vez,
escanea de nuevo y usa una clave nueva.
#### ¿Por qué un riel puede escanear pero no confirmar?
Puede leer la cobranza, pero no pasar el txid al confirm. Rechazar es la
protección de conciliación.
#### ¿Puedo pagar en la fecha futura de COBV?
No. La versión actual calcula DPP como hoy en São Paulo.
