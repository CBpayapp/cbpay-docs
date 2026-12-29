---
title: "Contactos"
description: "Una persona por contacto, con todos sus destinos CBPay, payout y cripto reutilizables."
slug: es/guides/contacts
lang: es
source_url: https://docs.cbpayapp.com/es/guides/contacts
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

Un contacto representa a una persona, no a un destino. Cada persona puede tener varios destinos reutilizables: una cuenta CBPay vinculada, beneficiarios de payout por corredor y direcciones cripto por red. Los contactos se crean solos con los envíos exitosos y también se pueden crear o importar explícitamente.

```mermaid
flowchart LR
  send["Envío exitoso"] --> save["Guardar o actualizar contacto"]
  save --> book["Una persona + N destinos"]
  book --> profile["Perfil /contacts/{id}"]
  profile --> payout["/payouts/new?contact_id=&destination_id="]
  book --> dup["Sugerencias de duplicados"]
  dup --> preview["Vista previa de fusión"]
  preview --> merge["POST /v1/contacts/merge"]
```

## Agenda unificada

La plataforma agrupa los guardados automáticos por nombre visible normalizado cuando un envío no tiene teléfono, email ni cuenta vinculada para identificar a la persona. La normalización ignora mayúsculas, tildes y espacios repetidos. Si quedan varios candidatos, la plataforma no adivina: el envío conserva su comportamiento de destino y la persona puede elegir desde la agenda.

Un contacto puede tener:

- un destino CBPay vinculado;
- uno o más destinos de payout, cada uno con país, moneda y método;
- una o más direcciones cripto, cada una con red y dirección.

La agenda es privada de la cuenta. Los destinos quedan aislados por propietario y nunca se leen desde otra cuenta.

## Los destinos payout siguen el nombre del beneficiario

Cuando un payout usa un destino bancario guardado, el destino sigue el nombre del beneficiario. Si el IBAN o la cuenta guardada aparece bajo otro contacto y el nuevo nombre identifica a un contacto único, la plataforma reubica el destino payout en ese contacto en vez de actualizar el contacto anterior. Un nuevo envío con el mismo nombre conserva el destino existente y los homónimos ambiguos nunca se mueven automáticamente.

Este comportamiento aplica solo a destinos payout. Los destinos CBPay vinculados y los destinos cripto no cambian.

Los payouts que nacen en estado `compliance_pending` se guardan en el contacto del beneficiario después de aprobar el cumplimiento cuando `save_contact` está habilitado; en este flujo, `save_contact` tiene por defecto el valor `true`. Los payouts QR nunca se guardan automáticamente.

## Agenda en el portal

La pantalla `/contacts` tiene una barra de herramientas con búsqueda, origen, solo CBPay, favoritos, tipo de destino, país y orden. Muestra el total entregado por el servidor y permite paginar. La búsqueda también encuentra datos de destinos cuando la lista se expande: etiquetas, campos del corredor de payout y texto de red o dirección cripto. Los contactos creados por transferencias pueden omitir el correo y el teléfono del destinatario; usa el nombre o el `to_contact_id` vinculado.

Cada fila abre `/contacts/{id}`. El perfil tiene barra de herramientas con volver, editar y eliminar, estado favorito, cantidad de destinos y tarjetas agrupadas. Desde cada tarjeta se puede cambiar la etiqueta, eliminarla o usar **Enviar**. Ese botón abre `/payouts/new?contact_id=<contact_id>&destination_id=<destination_id>` para usar exactamente el destino guardado.

La acción de fusionar abre una vista previa con contactos, destinos y sobreviviente antes de enviar la operación; una sugerencia nunca fusiona por sí sola.

## Listar y filtrar contactos

Usa `expand=destinations` cuando necesites los destinos en la misma respuesta. Es una expansión en bloque, no una solicitud por contacto. `dest_type` y `dest_country` requieren esa expansión. Los filtros disponibles son `q`, `source`, `has_destinations`, `sort`, `has_cbpay`, `favorite`, `page` y `page_size`; la respuesta incluye `total`.

```bash
curl "https://api.qbank.cl/platform/v1/contacts?q=carlos&source=import&has_destinations=true&sort=recent&expand=destinations&dest_type=payout&dest_country=CL&page=1&page_size=50" \\
  -H "Authorization: Bearer <token>"
```

```json
{
  "page": 1,
  "page_size": 50,
  "total": 1,
  "contacts": [{
    "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
    "display_name": "Carlos Soto",
    "has_cbpay": true,
    "destinations": [{
      "destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
      "type": "payout",
      "country": "CL",
      "currency": "CLP",
      "method": "bank_transfer",
      "label": "Cuenta principal"
    }]
  }]
}
```

Un booleano, orden, origen o filtro de destino inválido falla cerrado con `400 invalid_filter`. Una expansión desconocida devuelve `400 invalid_expand`.

## Elegir una cuenta guardada exacta del beneficiario

Un contacto puede tener varias cuentas payout para el mismo país y método. Para que el cliente elija una cuenta exacta, primero lista el contacto con `expand=destinations` y usa el `destination_id` del destino correspondiente:

```bash
curl "https://api.qbank.cl/platform/v1/contacts?expand=destinations" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "contacts": [{
    "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
    "display_name": "Carlos Soto",
    "destinations": [{
      "destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
      "type": "payout",
      "country": "CL",
      "currency": "CLP",
      "method": "bank_transfer"
    }]
  }]
}
```

Envía ese `destination_id` junto con el contacto en cualquiera de los dos endpoints payout:

```json
{
  "country": "CL",
  "currency": "CLP",
  "method": "bank_transfer",
  "amount": "2000",
  "beneficiary_contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "beneficiary_destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
  "idempotency_key": "invoice-8841"
}
```

Este campo está disponible en `POST /v1/payouts` y `POST /v1/banking/fiat-transfers`. Si omites `beneficiary_destination_id` o lo envías vacío, se mantiene la conducta anterior y se usa el destino compatible más reciente. Un valor en blanco, como `"   "`, se rechaza con `400 invalid_request`; un destino inexistente, ajeno, incompatible o no utilizable devuelve `422 no_saved_destination`. El campo se ignora si falta `beneficiary_contact_id` (un valor en blanco igual se rechaza con `400`). Un `beneficiary` explícito sigue teniendo prioridad.

## Crear, consultar y editar

Puedes crear un contacto directamente:

```bash
curl -X POST https://api.qbank.cl/platform/v1/contacts \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"display_name":"Carlos Soto","phone":"+56987654321","favorite":true}'
```

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "phone": "+56987654321",
  "has_cbpay": true,
  "source": "manual",
  "favorite": true,
  "destinations": [],
  "created_at": "2026-11-13T12:00:00Z",
  "updated_at": "2026-11-13T12:00:00Z"
}
```

`GET /v1/contacts/{contact_id}` devuelve el perfil completo con destinos. `PATCH /v1/contacts/{contact_id}` acepta cambios parciales de nombre, alias, teléfono, email o favorito; cambiar el teléfono vuelve a ejecutar la coincidencia CBPay.

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"display_name":"Carlos Soto","alias":"Carlitos","favorite":true}'
```

`DELETE /v1/contacts/{contact_id}` elimina el contacto y sus destinos guardados.

## Agregar y etiquetar destinos

Agrega un destino payout, cripto o CBPay con `POST /v1/contacts/{contact_id}/destinations`. Los destinos se deduplican por su huella.

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b/destinations/bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"label":"Cuenta principal"}'
```

La respuesta devuelve el destino actualizado. `DELETE /v1/contacts/{contact_id}/destinations/{destination_id}` elimina solo ese destino.

## Duplicados y fusión con vista previa

Las sugerencias son de solo lectura y agrupan por nombre plegado. Son candidatas, no una fusión automática:

```bash
curl https://api.qbank.cl/platform/v1/contacts/duplicates \\
  -H "Authorization: Bearer <token>"
```

```json
{
  "groups": [{
    "name": "juan perez",
    "contact_ids": ["3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b", "9c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f"],
    "display_names": ["Juan Pérez", "JUAN PEREZ"],
    "contacts_count": 2,
    "destinations_count": 3
  }]
}
```

Después de revisar la vista previa, fusiona de 2 a 20 IDs distintos:

```bash
curl -X POST https://api.qbank.cl/platform/v1/contacts/merge \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"contact_ids":["3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b","9c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f"],"surviving_contact_id":"3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b"}'
```

La respuesta `200` es el contacto sobreviviente completo e incluye `merged_contact_ids`. Los destinos pasan al sobreviviente en una transacción; un ID inexistente o ajeno devuelve `404` y no deja una fusión parcial.

> **Importante**
`POST /v1/contacts/merge` no es idempotente. Después de una fusión exitosa, los contactos fuente se eliminan y repetir ciegamente la solicitud devuelve `404`. No la reenvíes después de un timeout ambiguo: consulta el contacto y las sugerencias, y deja que el cliente decida.
## Límite de búsqueda por teléfono

Crear, editar o importar un contacto con teléfono te dice si ese teléfono es de una cuenta CBPay (`has_cbpay`). Cada cuenta puede consultar hasta **5.000 teléfonos nuevos por día** (día UTC).

- Un teléfono que ya está en tu libreta no cuenta: volver a enviar tu agenda completa es gratis.
- Borrar contactos no devuelve cupo.
- El cupo se renueva a las 00:00 UTC.

**Importación (`POST /v1/contacts/import`).** Los teléfonos nuevos se procesan en el orden en que los envías. Cuando el cupo se agota, los teléfonos nuevos que quedan vuelven como ítems omitidos con `reason: "daily_limit"`: traen solo `name` y `phone` (sin `contact_id` ni `has_cbpay`), no se consultan ni se guardan, y la respuesta agrega `daily_limit_reached: true`. Envíalos de nuevo al día siguiente.

```json
{
  "imported": 2,
  "matched": 1,
  "total": 3,
  "daily_limit_reached": true,
  "contacts": [
    { "name": "Ana Rojas", "phone": "+56911112222", "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b", "has_cbpay": true },
    { "name": "Luis Soto", "phone": "+56933334444", "contact_id": "7c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f", "has_cbpay": false },
    { "name": "Marta Diaz", "phone": "+56955556666", "skipped": true, "reason": "daily_limit" }
  ]
}
```

**Alta y edición (`POST /v1/contacts`, `PATCH /v1/contacts/{id}`).** Con un teléfono nuevo y sin cupo, la API responde `429 too_many_attempts` con la cabecera `Retry-After` (segundos hasta las 00:00 UTC). Las solicitudes sin teléfono, o con un teléfono que ya está en tu libreta, siguen funcionando.

```json
{
  "error": "too_many_attempts",
  "message": "daily limit of new phone numbers reached; try again tomorrow"
}
```

Si el cupo no se puede leer, los tres endpoints responden `503 temporarily_unavailable` (mensaje `the service is temporarily unavailable; try again`); no se consulta ni se guarda nada. Reintenta la misma solicitud.

## Errores y estados

| HTTP | Error | Significado | Solución |
|---|---|---|---|
| 400 | `invalid_filter` / `invalid_expand` | Filtro o expansión no soportado | Usa valores documentados y exige `expand=destinations` para filtros de destino |
| 400 | `batch_too_large` | Se enviaron más de 20 contactos | Divide la operación revisada por la persona |
| 404 | `not_found` | Contacto o destino ausente o de otra cuenta | Vuelve a consultar; nunca adivines otro ID |
| 409 | `duplicate` | Teléfono o email chocaría con otro contacto | Edita el existente o revisa duplicados |
| 429 | `too_many_attempts` | Se agotó el cupo diario de teléfonos nuevos | Espera `Retry-After`, o guarda el contacto sin un teléfono nuevo |
| 503 | `temporarily_unavailable` | No se pudo leer el cupo de teléfonos; no se consultó ni se guardó nada | Reintenta la misma solicitud |

Para el catálogo completo de errores y la guía de reintentos, consulta la referencia de [Errores](https://docs.cbpayapp.com/es/errors).

Las mutaciones son sincrónicas: `200` o `201` es final; `4xx` rechaza sin cambios parciales. No hay webhooks de contactos; el dinero iniciado desde un contacto conserva los estados e idempotencia normales de payout, transferencia o retiro.

## Preguntas frecuentes

#### ¿Una persona debe tener un contacto aunque tenga varias cuentas bancarias?Sí. Mantén un contacto y agrega un destino payout por país, moneda y método cuando corresponda.#### ¿Por qué dos personas con el mismo nombre no se fusionaron solas?Las sugerencias son conservadoras. Si hay más de un candidato, la plataforma no infiere identidad; usa la vista previa y elige el sobreviviente.#### ¿Puedo reintentar una fusión después de un timeout?No a ciegas. La fusión no es idempotente. Lee primero el contacto y las sugerencias; tras el éxito los IDs fuente ya no existen.#### ¿Cómo envío desde el perfil?Selecciona Enviar en la tarjeta del destino. El portal abre `/payouts/new?contact_id=...&destination_id=...` con ese contexto.#### ¿Otra cuenta puede leer mis destinos?No. Las lecturas y escrituras están limitadas a la cuenta autenticada.#### ¿Qué pasa si elimino un destino?Se elimina solo ese destino; el contacto y los demás permanecen.#### ¿Qué pasa cuando uso un destino payout guardado con un nombre nuevo?Si el nombre identifica a un solo contacto, el destino payout se mueve a ese contacto. Los envíos con el mismo nombre conservan el destino y los homónimos ambiguos no se mueven.#### ¿Los destinos cripto o CBPay se reubican?No. La reubicación aplica solo a destinos payout.#### ¿Cuándo se guarda un payout en revisión de cumplimiento?Después de aprobarse cuando `save_contact` está habilitado. Su valor predeterminado es `true`; los payouts QR nunca se guardan automáticamente.#### ¿Cómo elijo una cuenta exacta cuando un contacto tiene varias?Lista los contactos con `expand=destinations`, toma el `destination_id` del destino payout elegido y envíalo como `beneficiary_destination_id` junto con `beneficiary_contact_id`. Omitirlo usa la cuenta compatible más reciente; un valor en blanco se rechaza con `400` y una cuenta no disponible devuelve `422 no_saved_destination`.## Contactos creados por transferencias y privacidad

Cuando `POST /v1/transfers` guarda un contacto, conserva el nombre visible del
destinatario y el enlace a su cuenta. Incluye `email` o `phone` solo cuando ese
mismo dato identificó al destinatario en este pedido: `to_email`, `to_phone` o
un `to_contact_id` cuyo contacto propio tiene teléfono y no tiene enlace. Si
se usó `to_account_id`, alias, QR, un contacto enlazado o un link de cobro, el
contacto puede omitir ambos campos aunque el pedido los haya enviado. El
contacto sigue funcionando con `to_contact_id`.

Esto aplica a `GET /v1/contacts`, `GET /v1/contacts/{contactID}` y
`GET /v1/me/search`: un contacto creado por transferencia sin `email` ni
`phone` no se encuentra buscando el correo o teléfono del destinatario, pero
sí por nombre y sigue disponible para otra transferencia.

Los contactos creados por transferencias antes de esta regla conservan su
nombre y enlace a la cuenta, pero ya no muestran el correo ni el teléfono del
destinatario.

## Mantener enlazado un contacto

`PATCH /v1/contacts/{contactID}` mantiene el enlace creado por una transferencia
cuando editas el contacto. Enviar un teléfono nuevo puede cambiar el enlace si
ese teléfono coincide con una cuenta. Un teléfono vacío o sin coincidencia no
quita un enlace respaldado por el destino CBPay guardado en ese contacto.

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"display_name":"Carlos Soto","favorite":true}'
```

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "has_cbpay": true,
  "cbpay_account_id": "389d34a3-6c61-4782-b822-95ac173068dc",
  "source": "transfer",
  "favorite": true
}
```

#### ¿Puedo usar un contacto sin correo ni teléfono?
Sí. Usa su `cbpay_account_id` enlazado mediante `to_contact_id`; el contacto
no necesita mostrar el correo ni el teléfono del destinatario.
