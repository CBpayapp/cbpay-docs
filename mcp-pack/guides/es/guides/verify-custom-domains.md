---
title: "Dominios propios para links KYC/KYB"
description: "Sirve links alojados de verificación KYC y KYB desde el dominio de tu empresa con verificación automática de DNS y TLS"
slug: es/guides/verify-custom-domains
lang: es
source_url: https://docs.cbpayapp.com/es/guides/verify-custom-domains
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

## Qué hace

Una cuenta empresa activa puede usar un subdominio verificado para sus links alojados de KYC/KYB. El host propio reemplaza solo el host del link; la marca y el estilo del producto quedan congelados en la invitación al crear el link. Así puedes enviar un link como `https://verify.acme.example/...` sin mover el flujo de verificación ni exponer infraestructura del proveedor.

La función es self-serve para el owner de la empresa en el portal, en **Ajustes → Estilos → Dominio** (`/settings/styles?tab=domain`). La pestaña **Dominio** muestra un badge de “sin configurar” hasta que se configure un dominio propio. El mismo owner puede gestionarla por API.

> **Nota**
Usa un subdominio que controles, por ejemplo `verify.acme.example`. El dominio apex no está soportado porque la verificación exige un CNAME y la mayoría de los proveedores DNS no permite registros CNAME en el apex. Tampoco se soportan direcciones IP, hostnames privados ni dominios bajo sufijos propios de CBPay.
## Ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> pending: POST /v1/account/verify-domains
    pending --> active: TXT + CNAME DNS-only correctos
    active --> active: probe TLS exitoso
    active --> suspended: falla la revisión DNS
    suspended --> active: TXT + CNAME correctos nuevamente
    active --> [*]: DELETE domain
    suspended --> [*]: DELETE domain
```

| Estado | `tls_status` | Significado | Qué hacer |
|---|---|---|---|
| `pending` | `pending` | El dominio está registrado, pero DNS aún no pasa. | Agrega ambos registros y llama a `verify`. |
| `active` | `pending` | TXT y CNAME pasaron; se está emitiendo el certificado. | Espera al agente TLS y consulta con `GET`. |
| `active` | `active` | DNS y HTTPS están listos. | Los links nuevos usan el host propio. |
| `suspended` | `pending` | Falló un check DNS definitivo. | Corrige DNS y llama a `verify` otra vez. Mientras tanto los links usan el host canónico. |
| `active` | `failed` | TLS no pudo emitirse o servirse. | La emisión se reintenta automáticamente; corrige TLS/DNS y llama a `verify` otra vez. |

## Configura DNS

### Registra el subdominio

Usa la credencial del owner:

```bash
curl -X POST https://api.qbank.cl/platform/v1/account/verify-domains \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"domain":"verify.acme.example"}'
```

La respuesta `201` incluye el target y token TXT exactos:

```json
{
  "id": "vd_3f2b1a09",
  "domain": "verify.acme.example",
  "status": "pending",
  "tls_status": "pending",
  "instructions": {
    "cname_target": "custom-verify.cbpayapp.com",
    "cname_host": "verify.acme.example",
    "txt_host": "_cbpay-verify.verify.acme.example",
    "txt_value": "a1b2c3d4e5f60718293a4b5c6d7e8f90",
    "note": "Point the CNAME (DNS-only, no proxy) and publish the TXT, then call verify. Propagation may take a few minutes."
  },
  "hint": "add the DNS records, wait for propagation, then call verify"
}
```
### Publica ambos registros DNS

Crea exactamente estos registros:

| Tipo | Nombre | Target/valor | Importante |
|---|---|---|---|
| CNAME | `verify.acme.example` | El `cname_target` devuelto | Solo DNS; no lo publiques detrás de un proxy. |
| TXT | `_cbpay-verify.verify.acme.example` | El `txt_value` devuelto | Conserva el token completo. |

Algunos proveedores muestran el nombre sin el sufijo de zona. Confirma el nombre completo antes de verificar.
### Verifica ownership y routing

Llama al endpoint:

```bash
curl -X POST https://api.qbank.cl/platform/v1/account/verify-domains/vd_3f2b1a09/verify \
  -H "Authorization: Bearer <token>"
```

Devuelve `200` con resultados independientes:

```json
{
  "id": "vd_3f2b1a09",
  "domain": "verify.acme.example",
  "status": "active",
  "tls_status": "pending",
  "checks": {
    "txt": {"ok": true, "detail": "token found"},
    "cname": {"ok": true, "detail": "points to origin"}
  },
  "hint": "domain verified; TLS is being provisioned"
}
```
### Espera HTTPS y confirma

TLS se provisiona automáticamente. Solo queda `tls_status: active` después de un probe HTTPS real:

```bash
curl https://api.qbank.cl/platform/v1/account/verify-domains \
  -H "Authorization: Bearer <token>"
```

```json
{
  "domains": [{
    "id": "vd_3f2b1a09",
    "domain": "verify.acme.example",
    "status": "active",
    "tls_status": "active",
    "verified_at": "2026-12-02T14:00:00Z",
    "tls_active_at": "2026-12-02T14:06:00Z"
  }]
}
```
## Cómo se comportan los links

- Los links nuevos usan el host propio solo cuando `status` y `tls_status` están en `active`.
- La invitación lleva el snapshot de marca y estilo creado con el link.
- Los links ya enviados conservan el host que tenían al crearse; no se reescriben retroactivamente.
- Si el dominio está pendiente, suspendido, eliminado, vencido por revalidación o sin TLS activo, el link vuelve al host canónico.
- Un fallo DNS ambiguo no activa el host propio. `503 dns_check_failed` deja el estado guardado sin cambios.
- En v1, `resend-link` sigue entregando el host canónico. Para usar el host propio crea nuevamente el link de KYC/KYB cuando el dominio esté activo.

## Límites y ownership

v1 permite **un dominio por cuenta empresa**. Elimina el dominio existente antes de reemplazarlo. Un dominio reclamado por otra cuenta devuelve `409 domain_claimed` sin revelar quién lo tiene.

Solo cuentas empresa activas pueden usar esta función. El owner puede crear, verificar y eliminar; otros roles reciben `403 owner_required`. Las cuentas persona y bloqueadas son rechazadas.

## Elimina o reemplaza un dominio

```bash
curl -X DELETE https://api.qbank.cl/platform/v1/account/verify-domains/vd_3f2b1a09 \
  -H "Authorization: Bearer <token>"
```

La respuesta es `204 No Content`. Los links vuelven de inmediato al host canónico y el virtual host TLS se elimina en la siguiente ejecución del agente.

## Errores

| HTTP | Código | Solución |
|---:|---|---|
| 400 | `invalid_domain` | Usa un hostname público con al menos dos labels; no uses IP, hostname privado ni underscore. Usa un subdominio porque la verificación exige un CNAME y los CNAME en el apex generalmente no están soportados. |
| 400 | `domain_not_allowed` | Quita el sufijo propio de CBPay o solicita un hostname de prueba allowlisted. |
| 401 | `unauthorized` | Renueva la credencial y envíala como Bearer. |
| 403 | `company_account_required` | Usa una cuenta empresa activa. |
| 403 | `account_blocked` | Solicita restaurar la cuenta a un operador autorizado. |
| 403 | `owner_required` | Usa la credencial del owner. |
| 404 | `domain_not_found` | Lista el dominio y usa su ID actual. |
| 409 | `domain_claimed` | Elige otro dominio; el ownership es exclusivo. |
| 409 | `domain_already_configured` | Elimina el dominio actual antes de reemplazarlo. |
| 429 | `too_many_requests` | Espera y vuelve a intentar más tarde; crear y verificar tienen límite de 10 por hora por cuenta. |
| 503 | `custom_domains_unavailable` | El ambiente no está provisionado para dominios propios. |
| 503 | `dns_check_failed` | DNS no respondió; espera, confirma nameservers y llama a `verify` nuevamente. |

Consulta [Errores](https://docs.cbpayapp.com/es/errors) para el envelope común.

## Preguntas frecuentes

#### ¿Cuánto demora la propagación DNS?
    Depende de los nameservers autoritativos y del TTL. Confirma TXT y CNAME con una consulta DNS pública y llama a `verify` otra vez. `GET` nunca hace una revisión DNS.
#### ¿Puedo usar el proxy naranja de Cloudflare?
    No. El CNAME debe ser DNS-only. Un proxy oculta el target requerido y puede impedir que el desafío TLS llegue al origen.
#### ¿Puedo configurar un dominio apex?
    Usa un subdominio como `verify.acme.example`. El flujo de verificación exige un CNAME y la mayoría de los proveedores DNS no soporta CNAME en el apex.
#### ¿Por qué Google Maps autocomplete funciona peor?
    La browser key usada por Places pertenece a CBPay. Pide a Soporte u Operaciones de CBPay que permita `https://verify.acme.example/*` para el host propio. Mientras CBPay no lo permita, autocomplete puede degradar a input manual; es independiente de DNS.
#### ¿El host propio cambia mis estilos?
    No. La invitación lleva el snapshot de estilo. El dominio cambia solo el host.
#### ¿Por qué el link usó el host canónico?
    El dominio puede estar pendiente, suspendido, con TLS pendiente, vencido por revalidación o eliminado. Solo un dominio activo con TLS activo es elegible.
Consulta también [Product styles](https://docs.cbpayapp.com/es/guides/product-styles).
