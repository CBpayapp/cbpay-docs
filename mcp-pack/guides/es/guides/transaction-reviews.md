---
title: "Revisiones de operaciones"
description: "Consulta y responde las revisiones del firewall transaccional sobre tus operaciones de dinero"
slug: es/guides/transaction-reviews
lang: es
source_url: https://docs.cbpayapp.com/es/guides/transaction-reviews
---
Cuando tu organización tiene el **firewall transaccional** activado, algunas operaciones de dinero (payouts, retiros crypto, payins o transferencias banking) pueden quedar **retenidas para revisión manual** antes de ejecutarse — y si tu organización además activó la **revisión de solicitudes**, crear un perfil banking, registrar un tercero bancario o emitir una tarjeta puede quedar retenido de la misma forma. Esta guía te muestra cómo consultar esas revisiones y responder cuando te pidan información.

> **Nota**
¿Pruebas de integración? En el ambiente de test (`https://cryptobank.qbank.cl/platform`, keys `pk_test_`) el firewall se comporta igual que en producción cuando tu org lo activa. Detalles en [Ambientes y pruebas](https://docs.cbpayapp.com/es/environment-testing).
## Qué verás

Cuando una operación tuya queda retenida:

1. **El estado cambia a `in_review`** — la operación no se ejecuta todavía. El `POST` que la creó responde **`202 Accepted`** con `review_id`.
2. **Recibes un webhook** `txn_review_status_changed` con el estado nuevo.
3. **Si te piden información**, recibes un email con el motivo y un enlace para subir documentos.

> **Nota**
**Esto es normal.** El firewall transaccional es una capa de control que tu organización activó para cumplir con políticas de compliance. La mayoría de las revisiones se resuelven en minutos u horas.
## Consulta tus revisiones

Lista las operaciones tuyas que están o estuvieron en revisión:

```bash
curl "https://api.qbank.cl/platform/v1/me/txn-reviews?from=2026-07-01&to=2026-08-06" \
  -H "Authorization: Bearer pk_..."
```

Respuesta:

```json
{
  "reviews": [
    {
      "id": "7a3f2b1c-0000-4000-8000-000000000001",
      "kind": "payout",
      "resource_id": "8b4c3d2e-1111-4111-8111-111111111111",
      "status": "info_requested",
      "amount_label": "1500.00",
      "asset": "USD",
      "country": "MX",
      "method": "spei",
      "counterparty": "Juan Pérez",
      "info_request": "Please upload the invoice that justifies this payment",
      "info_requested_at": "2026-08-06T15:20:00Z",
      "created_at": "2026-08-06T14:32:00Z",
      "updated_at": "2026-08-06T15:20:00Z"
    }
  ],
  "page": 1,
  "page_size": 50,
  "total": 1
}
```

Cuando `status` es `info_requested`, el portal muestra en la tarjeta de la
revisión la fecha del pedido tomada de `info_requested_at`. El plazo para
subsanar es de 24 horas desde ese momento: la tarjeta muestra el tiempo
restante mientras está vigente y marca el pedido como vencido después del
plazo. Si no hay un pedido activo, `info_requested_at` se omite; nunca se
inventa una fecha.

### Filtros

- `?status=` — `in_review`, `info_requested`, `pending_provider`, `released`, `rejected`, `dispatch_failed` o `all` (vacío = abiertas: `in_review` + `info_requested`). `pending_provider` significa que una solicitud banking fue enviada al proveedor bancario y espera su respuesta; no requiere acción. `dispatch_failed` lista reviews liberadas cuyo despacho posterior falló mientras el recurso subyacente sigue siendo accionable; sin `kind`, la vista de cuenta solo incluye `banking_application` y `card_application`. Otro valor ⇒ `400 invalid_status`.
- Un payout, payin o retiro cripto liberado cuyo recurso subyacente ya está en estado terminal (`completed`, `failed`, `credited`, `rejected` o `expired`) no es accionable: queda fuera de la cola por defecto, de los resultados `dispatch_failed` y de los contadores, con `needs_action` y `dispatch_failed` en `false`. Usa `status=all` para conservar la historia completa. Las reviews de banking y de solicitudes siguen siendo accionables.
- `?from=` / `?to=` — rango de fechas (`YYYY-MM-DD`, zona horaria de tu organización, ambos inclusive). Fecha inválida ⇒ `400 invalid_range`.
- `?page=` / `?page_size=` — paginación (default 50, máximo 200).

La bandeja de la cuenta incluye `pending_provider` para seguir la solicitud.
La cola predeterminada de la organización lo excluye porque el siguiente paso
depende del proveedor bancario. Usa `status=pending_provider` en cualquiera de
las superficies o en la exportación para consultar esos casos. Las acciones
sobre una revisión `pending_provider` responden `409`; no vuelvas a enviar la
solicitud.

## Detalle de una revisión

```bash
curl https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001 \
  -H "Authorization: Bearer pk_..."
```

Respuesta:

```json
{
  "review": {
    "id": "7a3f2b1c-0000-4000-8000-000000000001",
    "kind": "payout",
    "resource_id": "8b4c3d2e-1111-4111-8111-111111111111",
    "status": "info_requested",
    "amount_label": "1500.00",
    "asset": "USD",
    "country": "MX",
    "method": "spei",
    "counterparty": "Juan Pérez",
    "info_request": "Please upload the invoice that justifies this payment",
    "info_requested_at": "2026-08-06T15:20:00Z",
    "files": [
      {
        "id": "f1e2d3c4-0000-4000-8000-0000000000aa",
        "review_id": "7a3f2b1c-0000-4000-8000-000000000001",
        "file_name": "invoice-221.pdf",
        "content_type": "application/pdf",
        "size_bytes": 482110,
        "uploaded_by": "account",
        "created_at": "2026-08-06T15:40:00Z"
      }
    ],
    "created_at": "2026-08-06T14:32:00Z",
    "updated_at": "2026-08-06T15:40:00Z"
  }
}
```

El detalle usa el mismo timestamp `info_requested_at` que aparece en la
lista. Es una fecha RFC 3339 del último pedido de información y se omite
cuando no existe un pedido activo. Un nuevo pedido reinicia el plazo de
subsanación de 24 horas; al subir evidencia, la revisión vuelve a
`in_review`.

Una revisión de otra cuenta responde `404 not_found` (nunca `403`, para no filtrar existencia). Cuando la revisión fue rechazada, el detalle incluye `decision_note` (el mismo texto del email de rechazo) y `decided_at`.

> **Importante**
**El motivo interno nunca se expone.** Por seguridad y para no comprometer las investigaciones de compliance, la vista del usuario final solo muestra el estado y el mensaje de la solicitud de información — jamás el motivo interno de la retención ni las notas del equipo.
## Estados de una revisión

| Estado | Significado | Qué hacer |
|---|---|---|
| `in_review` | La operación está siendo revisada por el equipo de compliance | Espera — no necesitas hacer nada |
| `info_requested` | Te pidieron información adicional | Sube los documentos solicitados lo antes posible |
| `pending_provider` | La solicitud banking fue enviada al proveedor y espera su resultado | Espera la respuesta del proveedor; no requiere acción |
| `released` | La revisión aprobó la operación | La operación ya se ejecutó (o está en camino) — para una solicitud, el perfil banking o la tarjeta ya fueron creados |
| `rejected` | La revisión rechazó la operación | La operación se canceló; los fondos retenidos vuelven a tu saldo — y una solicitud rechazada reembolsa su fee |

> **Nota**
**Rechazo automático por plazo.** Si tu organización configuró un plazo de revisión, una revisión que nadie decide dentro de esa ventana (contada desde su último cambio de estado — subir evidencia reinicia el reloj) queda **automáticamente rechazada** por un barrido horario: la operación se cancela, los fondos retenidos vuelven a tu saldo y recibes el mismo email y webhook `txn_review_status_changed` que con un rechazo manual. En el detalle, el `decision_note` lleva el aviso estándar de plazo vencido. **Las revisiones de solicitudes jamás se auto-rechazan**: una solicitud banking o de tarjeta retenida siempre espera una decisión humana, sin plazo.
## Solicitudes retenidas (banking y tarjetas)

Si tu organización activó la **revisión de solicitudes** (dos toggles separados, uno para banking y otro para tarjetas), estas llamadas también pueden quedar retenidas antes de procesarse:

- `POST /v1/banking/customer` — apertura de tu propio perfil banking
- `POST /v1/banking/third-parties` — registro de un tercero para banking
- `POST /v1/cards` — emisión de una tarjeta (virtual o física)

Una solicitud retenida responde **`202 Accepted`** en vez de `201`:

```json
{
  "status": "in_review",
  "kind": "card_application",
  "review_id": "7a3f2b1c-0000-4000-8000-000000000001",
  "message": "application received; it is pending review by our compliance team"
}
```

Un reintento con la misma `idempotency_key` devuelve el mismo `202` con `idempotency_hit: true` — jamás abre una segunda revisión.

- **El fee de la solicitud se cobra al retenerla.** Si la revisión se rechaza, el fee se **reembolsa automáticamente**; si se aprueba, el perfil o la tarjeta se crean en ese momento.
- **Sigue el resultado** con el webhook `txn_review_status_changed` (el `kind` será `banking_application` o `card_application`) o consultando `GET /v1/me/txn-reviews`.
- La revisión también puede pedir información (`info_requested`) — sube los documentos igual que en una revisión transaccional.

## Sube documentos cuando te los pidan

Si tu revisión está en `info_requested`, sube los archivos de respaldo. El body es el **binario crudo** del archivo, el nombre viaja en el query param `name` y el tipo en el header `Content-Type`:

```bash
curl -X POST "https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001/files?name=invoice-221.pdf" \
  -H "Authorization: Bearer pk_..." \
  -H "Content-Type: application/pdf" \
  --data-binary "@invoice-221.pdf"
```

Respuesta `201` — al subir un archivo la revisión **vuelve a `in_review`** para que el equipo la re-evalúe:

```json
{
  "file": {
    "id": "f1e2d3c4-0000-4000-8000-0000000000aa",
    "review_id": "7a3f2b1c-0000-4000-8000-000000000001",
    "file_name": "invoice-221.pdf",
    "content_type": "application/pdf",
    "size_bytes": 482110,
    "uploaded_by": "account",
    "created_at": "2026-08-06T15:40:00Z"
  },
  "status": "in_review"
}
```

**Límites:**
- Tipos permitidos: PDF, PNG, JPEG, WEBP, TXT, CSV, DOC(X), XLS(X) — se valida por el header `Content-Type`.
- Tamaño máximo: **50 MB** por archivo.
- Máximo **20 archivos** por revisión.

### Pedidos dirigidos de documentos

Cuando el detalle de la revisión incluye `requested_documents`, esos son los
documentos que la cuenta todavía debe entregar. Sube cada archivo con su
categoría correspondiente en el query param `category`:

```bash
curl -X POST "https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001/files?name=estado-de-cuenta.pdf&category=bankStatement" \
  -H "Authorization: Bearer pk_..." \
  -H "Content-Type: application/pdf" \
  --data-binary "@estado-de-cuenta.pdf"
```

Mientras quede alguna categoría pedida pendiente, omitir `category` o enviar
una categoría que no esté pendiente responde `400 invalid_category`, con el
mensaje `category must be one of the requested documents for this review: ...`.
El servidor incluye en ese mensaje la lista pendiente vigente. Cuando todas
las categorías pedidas ya están cubiertas, se aceptan archivos adicionales
con cualquier categoría banking válida. `bankStatement` significa estado de
cuenta (extracto bancario); no se relabela.

## Enviar datos solicitados

Para una solicitud de cuenta bancaria o tarjeta, el administrador puede pedir
datos tipados además de documentos. El detalle de la revisión entrega la lista
cerrada `requested_fields`. Completa solo esas claves; el portal valida cada
valor antes de enviarlo:

```bash
curl -X POST "https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001/fields" \
  -H "Authorization: Bearer pk_..." \
  -H "Content-Type: application/json" \
  -d '{"fields":{"first_name":"Juan","nationality":"CL","address":{"line1":"Avenida Siempre Viva 123","city":"Santiago","country":"CL"}}}'
```

La respuesta muestra `fields_submitted` y `fields_remaining`:

```json
{
  "fields_submitted": ["first_name", "nationality", "address"],
  "fields_remaining": [],
  "status": "in_review"
}
```

El primer envío devuelve la revisión de `info_requested` a `in_review`; los
siguientes agregan evidencia. Los valores quedan solo en esta revisión y se
funden en su checklist y solicitud de aprobación. Nunca modifican el
expediente KYC/KYB de la cuenta. Una clave fuera de `requested_fields`
responde `400 field_not_requested`; un valor con tipo incorrecto responde
`400 invalid_field_value`. Los tipos incluyen texto, email, teléfono, país ISO,
fecha `YYYY-MM-DD`, monto USD positivo, sí/no, dirección, moneda de tres
letras, propósito de vIBAN y códigos de catálogo de tarjetas. En tarjetas,
`occupation` y `kind_of_business` deben ser códigos del catálogo, no etiquetas.

Puedes enviar datos cuando la revisión está en `info_requested` o en
`in_review` después de un pedido anterior. Si la revisión no pertenece a tu
cuenta, la API responde `404 not_found`.

## Descarga tus propios archivos

```bash
curl "https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001/files/f1e2d3c4-0000-4000-8000-0000000000aa" \
  -H "Authorization: Bearer pk_..." \
  -o invoice-221.pdf
```

Devuelve el binario crudo con su `Content-Type` original (los archivos de otras cuentas responden `404 not_found`).

## Webhook `txn_review_status_changed`

Cada vez que el estado de una revisión tuya cambia, recibes este webhook. En
solicitudes banking, `pending_provider` también puede aparecer en la respuesta
de cuenta y en el webhook: indica que el caso está con el proveedor bancario,
no que la cuenta deba actuar.

```json
{
  "event": "txn_review_status_changed",
  "account_id": "ae8cf540-1234-5678-9abc-def012345678",
  "review_id": "7a3f2b1c-0000-4000-8000-000000000001",
  "kind": "payout",
  "resource_id": "8b4c3d2e-1111-4111-8111-111111111111",
  "status": "released",
  "previous_status": "in_review",
  "amount": "1500.00",
  "asset": "USD",
  "timestamp": "2026-08-06T16:30:00Z"
}
```

> **Nota**
El payload del webhook es **neutro** por diseño: incluye el estado y el resumen de la operación, pero jamás el motivo interno de la revisión ni notas de compliance.

Para revisiones de solicitudes (`kind`: `banking_application` / `card_application`) el payload omite `amount` y `asset`; `method` lleva el flujo de la solicitud (`self`/`third_party`) o el tipo de tarjeta (`virtual`/`physical`).
## Errores propios

| HTTP | Código | Solución |
|---|---|---|
| 400 | `invalid_status` | El filtro `status` debe ser `in_review`, `info_requested`, `pending_provider`, `released`, `rejected` o `all` |
| 400 | `invalid_range` | Revisa el formato `YYYY-MM-DD` de `from`/`to` |
| 400 | `invalid_name` | Envía el nombre del archivo en el query param `name` (máx. 200 caracteres, sin separadores de ruta) |
| 400 | `empty_file` | El body del archivo llegó vacío |
| 404 | `not_found` | La revisión (o el archivo) no existe o no pertenece a tu cuenta |
| 409 | `not_awaiting_info` | La revisión no está en `info_requested` — solo puedes subir archivos cuando te los pidieron |
| 413 | `file_too_large` | El archivo supera los 50 MB |
| 415 | `unsupported_file_type` | Usa PDF, PNG, JPEG, WEBP, TXT, CSV, DOC(X) o XLS(X) con su `Content-Type` |
| 422 | `file_limit_reached` | La revisión ya tiene 20 archivos |
| 503 | `storage_unavailable` | El almacenamiento no está disponible; reintenta en unos segundos |

Catálogo completo en [Errores](https://docs.cbpayapp.com/es/errors).

## Aprobado, pero esperando fondos

Un retiro crypto puede llegar a `approved_unfunded` cuando compliance ya lo
aprobó, pero la hot todavía no cubre el monto. No es una nueva retención de
compliance: una cobertura fondea el faltante y libera el retiro sin pedir otra
aprobación.

```bash
curl "https://api.qbank.cl/platform/v1/me/txn-reviews?status=approved_unfunded&from=2026-11-25&to=2026-11-25" \
  -H "Authorization: Bearer pk_..."
```

Trata `approved_unfunded` como abierto y sigue consultando la revisión o
consumiendo `txn_review_status_changed`. Cuando la cobertura termina, la
revisión pasa a `released`. Si un god rechaza la cobertura, no se crea otra
propuesta automática; coordina fondeo manual o rechaza el retiro.

| Estado | Significado | Acción del integrador |
|---|---|---|
| `in_review` | Falta la decisión de compliance | Espera el webhook o consulta |
| `approved_unfunded` | Aprobado, pero falta cubrir la hot | Espera; no re-apruebes ni crees otro retiro |
| `released` | El retiro fue liberado | Concilia el estado normal del retiro |
| `rejected` | El retiro fue rechazado | Detén el procesamiento y muestra el resultado final |

#### ¿Debo aprobar o reintentar un retiro approved_unfunded?
No. Compliance ya lo aprobó. La cobertura lo libera automáticamente. Si
reintentas la solicitud original, usa la misma idempotency key; nunca crees
otro retiro mientras la revisión original siga abierta.
#### ¿Qué significa una respuesta 409 de cobertura?
El retiro sigue retenido de forma segura mientras la cobertura está pendiente.
Lee la referencia `coverage_proposal` de la respuesta y sigue consultando la
revisión.
## Preguntas frecuentes

#### ¿Por qué mi operación quedó retenida?
Tu organización activó el firewall transaccional, una capa de control que retiene ciertas operaciones para revisión manual antes de ejecutarlas. Los criterios exactos dependen de la política de compliance de tu organización.
#### ¿Cuánto tarda la revisión?
La mayoría de las revisiones se resuelven en minutos u horas. Si tu revisión lleva más de 24 horas sin respuesta, tu organización recibe una alerta automática. Si tu organización configuró un plazo de decisión, la revisión se rechaza automáticamente cuando el plazo vence — subir la evidencia pedida reinicia ese reloj.
#### ¿Qué pasa si rechazan mi operación?
La operación se cancela. Si había fondos retenidos (por ejemplo, en un payout), se devuelven automáticamente a tu saldo disponible. Recibes un email con el motivo del rechazo.
#### ¿Puedo cancelar una operación que está en revisión?
No directamente. Si necesitas cancelarla, contacta al equipo de compliance de tu organización — ellos pueden rechazarla desde su panel.
#### ¿Por qué no veo el motivo de la retención?
Por seguridad y para no comprometer investigaciones de compliance, el motivo interno nunca se expone al usuario final. Solo verás el mensaje de información solicitada cuando te pidan documentos.
#### Creé un perfil banking o una tarjeta y recibí un 202 — ¿qué pasó?
Tu organización activó la revisión de solicitudes: la llamada quedó retenida antes de procesarse. Todavía no se crea nada — cuando compliance apruebe la revisión, el perfil o la tarjeta se crean automáticamente y recibes el webhook `txn_review_status_changed` con `status: released`. El fee de la solicitud se cobró al retenerla; si la revisión se rechaza, el fee se reembolsa a tu saldo automáticamente.
#### ¿Por qué recibí un pedido de datos y no solo de documentos?
En algunas solicitudes de banking y tarjetas, el revisor puede pedir campos
tipados además de archivos. El detalle lista los `requested_fields` exactos;
envíalos desde el portal con el formato esperado. Se usan solo para esta
solicitud y no sobrescriben tu expediente KYC/KYB.
#### ¿Por qué mi envío volvió a in_review?
Enviar datos solicitados o subir un archivo pedido devuelve la revisión a
`in_review` para que el revisor evalúe la evidencia nueva. No crea otra
solicitud ni vuelve a cobrar la comisión.
