---
title: "Perfil y seguridad"
description: "Contraseña, email verificado, alias y QR para recibir, foto de perfil, 2FA (SMS/WhatsApp/email/app), passkeys, y gestión de sesiones y actividad de seguridad"
slug: es/guides/profile
lang: es
source_url: https://docs.cbpayapp.com/es/guides/profile
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

Todo lo que un usuario final gestiona sobre **su propia cuenta**: credenciales
(contraseña y email), su identidad pública para recibir dinero (alias, QR y
foto), los factores de doble autenticación (2FA) y el control de sus sesiones
y actividad de seguridad. Todo vive bajo `/v1/me/*` y `/v1/auth/*`, y requiere
una **sesión de usuario** (JWT); las API keys no aplican.

> **Nota**
Esta guía es la casa de los **factores y preferencias 2FA** del usuario
(SMS/WhatsApp/email, app autenticadora, códigos de recuperación, passkeys).
El **flujo OTP por acción** que tu integración maneja cuando la API responde
`otp_required` (challenge → verify → `X-OTP-Token`) está documentado en
[Seguridad y 2FA (OTP)](https://docs.cbpayapp.com/es/security-2fa).
```mermaid
flowchart LR
    cred["Credenciales<br/>contraseña · email"] --> cuenta["Mi cuenta"]
    pub["Identidad pública<br/>alias · QR · foto"] --> cuenta
    factores["Factores 2FA<br/>SMS · WhatsApp · email · app · passkey"] --> cuenta
    sesiones["Sesiones y actividad"] --> cuenta
```

## Datos del perfil e identidad verificada

`PATCH /v1/me` actualiza los datos del perfil (`display_name`, `tax_id`,
`phone`, `country`, `locale`). `locale` sigue editable tras el KYC. Ver [Idioma y locale](https://docs.cbpayapp.com/es/guides/locale).
Pero con la verificación de identidad (KYC/KYB)
**aprobada**, el nombre, el tax ID y el país se **rellenan automáticamente
desde la identidad verificada** — lo que confirmó la verificación, no lo
autodeclarado — y quedan **inmutables** por este endpoint:

```json
{
  "error": "identity_locked",
  "message": "display_name, tax_id and country come from your approved identity verification and cannot be changed here; contact support to update your verified identity"
}
```

Para corregir un dato verificado (un cambio de razón social, por ejemplo)
contacta al soporte de tu plataforma: requiere una nueva verificación o un
override operativo de un administrador. `phone` sigue editable en todo
momento con su propio flujo de verificación (OTP al número anterior cuando
la política lo exige).

### Cambiar el país antes de aprobar

Si cambias `country` mientras tu verificación propia tiene un expediente
abierto, `PATCH /v1/me` responde `409 verification_in_progress`. Termina o
cierra esa verificación primero; la API no descarta la evidencia enviada.

Si solo existe un link alojado abierto y todavía no hay expediente, cambiar a
un país no vacío revoca automáticamente el link anterior y emite gratis otro
para el país nuevo. Vaciar el país revoca los links abiertos sin reemisión. La
respuesta trae la cuenta actualizada; no sigas usando una URL revocada.

## Contraseña

### Cambiarla (con sesión)

`POST /v1/me/password` con `current_password` y `new_password`. Si tu cuenta
se creó por login social y aún no tiene contraseña, dejas `current_password`
vacío para fijar la primera. Al cambiarla se **revocan todas las demás
sesiones** y la respuesta trae una sesión nueva.

```bash
curl -X POST https://api.qbank.cl/platform/v1/me/password \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"current_password":"clave-vieja","new_password":"mi-nueva-clave-fuerte"}'
```
### Recuperarla (sin sesión)

`POST /v1/auth/password/forgot` con `org` y `email`. **Siempre** responde 200
con el mismo cuerpo, exista o no la cuenta (no filtra si el email está
registrado). El código llega al email; con `channel:"sms"` llega al teléfono
verificado.

```bash
curl -X POST https://api.qbank.cl/platform/v1/auth/password/forgot \
  -d '{"org":"cbpay","email":"taylor@example.com"}'
```

Luego `POST /v1/auth/password/reset` con `code` y `new_password`. Revoca todas
las sesiones.
### Usar un link de recuperación del admin

Si eres member de una cuenta empresa y tu admin inició la recuperación, usa el
link enviado a tu email. Abre `/reset-password` en el portal y envía el
`token` de la URL junto con el slug de la org y tu nueva contraseña a
`POST /v1/auth/password/reset-link`. El link es de un solo uso y expira en
60 minutos. Al canjearlo se verifica tu email, se limpia el registro pendiente
y se revocan todas las sesiones.

```bash
curl -X POST https://api.qbank.cl/platform/v1/auth/password/reset-link \
  -H "Content-Type: application/json" \
  -d '{"org":"cbpay","token":"<token-del-link-del-email>","new_password":"mi-nueva-clave-fuerte"}'
```
## Email de login

El email se puede cambiar, pero **siempre se verifica el email nuevo**: el
código llega a la dirección nueva y solo al confirmarlo se aplica el cambio.
Esto evita que alguien apunte el login a un buzón que no controla.

### Iniciar el cambio

`POST /v1/me/email/change` con una dirección `new_email` simple de máximo 254
bytes: sin nombre visible, comentarios, comillas ni varias direcciones, y con
un dominio con puntos bien formado. Si la política 2FA lo exige, envía
también el header `X-OTP-Token` de la acción `email_change`. El segundo factor
se comprueba **antes** de que la API te diga si el email nuevo está disponible.
Después de varios intentos con un email que ya está en uso, el endpoint
responde `429 too_many_attempts` con la cabecera `Retry-After` para cualquier
email hasta que pase ese tiempo.
### Confirmar con el código

`POST /v1/me/email/confirm` con el `code` recibido en el email nuevo. Se avisa
al email anterior del cambio.
> **Nota**
Cambiar tu email **no rompe** tus inicios de sesión sociales ya vinculados
(Google, Apple, etc.): se identifican por el proveedor, no por el email.
## Alias y QR para recibir

Cada cuenta tiene dos identificadores públicos **permanentes** para que te
envíen dinero entre cuentas CBPay:

- **Alias del perfil** — `PUT /v1/me/alias` fija un alias permanente derivado del nombre verificado por KYC/KYB. El body es opcional; si envías `alias`, debe coincidir con un candidato derivado de ese nombre verificado. No puedes elegirlo libremente ni renombrarlo. Es distinto del `bank_alias` de una CVU argentina.
- **QR de perfil** — `GET /v1/me/qr` devuelve el `qr_token`, el payload
  `cbpay:pay?to=<token>` y un PNG listo para mostrar. Solo sirve para
  **recibir**, por eso no cambia nunca.

Quien te va a enviar puede confirmar tu identidad antes con
`GET /v1/resolve?alias=taylor.code` (o `?qr=<token>`), que devuelve tu nombre,
tipo y avatar. Y las transferencias aceptan el destino directo:

```bash
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"to_alias":"taylor.code","amount":"10.00","idempotency_key":"t-001"}'
```

`to_qr_token` funciona igual (acepta el token o el payload `cbpay:pay?to=…`).

## Foto de perfil

`PUT /v1/me/avatar` con los bytes de la imagen (JPEG, PNG o WebP, máx 512 KB;
el tipo se detecta del contenido). `DELETE /v1/me/avatar` la quita y
`GET /v1/avatars/{accountID}` la sirve para las vistas previas.

La respuesta trae `avatar_url`: cuando la imagen queda publicada en el CDN
público es una **URL absoluta que carga sin autenticación** (ideal para el
front — úsala directo en un ``); `GET /v1/avatars/{accountID}` responde
en ese caso con un `302` hacia la misma URL.

```json
{
  "status": "avatar_updated",
  "content_type": "image/png",
  "size_bytes": 20481,
  "avatar_url": "https://cdn.cbpayapp.com/public/avatars/1fa63bd1-…/9b1deb4d-…"
}
```

## Integridad del dispositivo para apps Android

Las apps Android pueden usar **Google Play Integrity** para demostrar que el
reporte de integridad corresponde a la organización y al miembro esperados.
El nonce es de un solo uso, queda ligado a `org|email` y vence en 5 minutos.

```mermaid
sequenceDiagram
    participant App as App Android
    participant API as API CBPay
    participant Google as Google Play Integrity
    App->>API: POST /v1/auth/integrity-nonce {org,email}
    API-->>App: nonce + expires_in: 300
    App->>Google: Solicitar token con el nonce
    Google-->>App: integrity_token
    App->>API: POST /v1/me/device-integrity {token, nonce}
    API-->>App: verdict + bound
```

### Pedir un nonce

Llama `POST /v1/auth/integrity-nonce` antes de pedir el token a Google. No
requiere sesión:

```bash
curl -X POST https://api.qbank.cl/platform/v1/auth/integrity-nonce \
  -H "Content-Type: application/json" \
  -d '{"org":"cbpay","email":"ana@example.com"}'
```

```json
{
  "nonce": "dGhpcyBpcyBhIGZha2Utbm9uY2UtZXhhbXBsZQ",
  "expires_in": 300
}
```

Responde `400 invalid_request` si falta `org` o `email`, `401
invalid_credentials` uniforme si la organización no existe, y `429
rate_limited` después de 60 solicitudes por hora desde una IP.
### Pedir el token a Google

Envía el nonce en el request de Google Play Integrity desde la app Android.
Conserva juntos el token y el nonce: el nonce se usa una sola vez.
### Reportar el resultado

Con la sesión del usuario, llama `POST /v1/me/device-integrity`:

```bash
curl -X POST https://api.qbank.cl/platform/v1/me/device-integrity \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"integrity_token":"integrity-token-from-play-api","integrity_nonce":"nonce-from-integrity-nonce-endpoint"}'
```

```json
{
  "checked": true,
  "verdict": "ok",
  "device_ok": true,
  "bound": true
}
```

Hay un máximo de 12 reportes por hora por miembro. `bound` es `true` solo si
el nonce fue validado. Sin nonce, el reporte se audita, pero nunca pasa un
gate de enforcement.
### Veredictos

| Veredicto | Significado | Qué hacer |
|---|---|---|
| `ok` | El token pasó los controles | Continúa; el enforcement además exige `bound: true` y frescura |
| `device_basic` | El dispositivo solo cumple el nivel básico | Re-attesta con una app/dispositivo compatible antes del payout protegido |
| `app_unknown` | No se reconoció la app | Usa la app Android esperada y attesta de nuevo |
| `mismatch` | El token no coincide con la app o el request esperado | Reinicia con un nonce y token nuevos |
| `error` | No se pudo evaluar el token | Pide un nonce nuevo y repite el flujo |
| `unchecked` | El reporte no fue revisado | Trátalo como no verificado y obtén un reporte revisado |
| `nonce_invalid` | El nonce falta, venció, ya se usó o no coincide | Pide un nonce nuevo y envíalo con un token nuevo |

### Payouts protegidos

Las sesiones de miembro con historial de attestation bound necesitan un
`verdict: ok` fresco de los últimos 15 minutos. Las API keys y las sesiones de
iOS, web o apps antiguas sin historial bound están exentas.

Si un payout responde:

```json
{
  "error": "integrity_required",
  "message": "fresh device attestation required: attest and retry"
}
```

No crees otro payout ni otra idempotency key. Ejecuta nuevamente el flujo de
`/v1/me/device-integrity` y reintenta el mismo payout con la **misma
idempotency key**.

> **Nota**
La cuota de Google tiene un límite default de 10.000 comprobaciones diarias.
Se alerta al war room al 70% y 90%; esas alertas nunca bloquean solicitudes.
## Doble autenticación (2FA)

CBPay protege acciones sensibles con un código de un solo uso. Tú eliges, por
acción, si se exige y por **qué canal**:

| Canal | Cómo llega el código | Notas |
|---|---|---|
| `sms` / `whatsapp` | Mensaje al teléfono | Sujeto a disponibilidad del canal |
| `email` | Correo al email verificado | Requiere el email verificado |
| `totp` | App autenticadora (Google Authenticator, Authy) | Inmune a SIM swap; no envía nada |

Con `GET /v1/otp/preferences` ves tu política efectiva (y qué exige tu
organización, que es el **piso**: puedes endurecer, no bajar de ahí). Con
`PUT /v1/otp/preferences` la ajustas. **Relajar** tu 2FA (desactivar una acción
o bajar de canal) pide primero verificar tu factor actual.

> **Importante**
Activar el 2FA del **login** por `sms` o `whatsapp` exige tu teléfono ya
**verificado** (completa antes cualquier desafío OTP por SMS/WhatsApp:
`POST /v1/otp/challenges` + verify). Si el número no está verificado la API
responde `409 phone_verification_required` — así un número mal escrito no te
deja fuera de tu cuenta.
### App autenticadora (TOTP)

### Enrolar

`POST /v1/me/totp/enroll` devuelve el `otpauth://` y un QR. Escanéalo en tu app.
### Confirmar

`POST /v1/me/totp/confirm` con el primer código. Te entrega **10 códigos de
respaldo** de un solo uso — guárdalos, se muestran una sola vez.
Regenera los códigos con `POST /v1/me/totp/recovery-codes` o quita la app con
`DELETE /v1/me/totp` (ambos piden un código vigente).

### Passkeys

Los **passkeys** te dejan entrar sin contraseña usando la biometría del
dispositivo (Face ID, Touch ID, Windows Hello, o una llave de seguridad).

### Registrar

`POST /v1/me/passkeys/register/begin` → pasa `options.publicKey` a
`navigator.credentials.create()` → `POST /v1/me/passkeys/register/finish` con
el resultado y un nombre ("MacBook de Taylor").
### Iniciar sesión

`POST /v1/auth/passkey/login/begin` con `org` → `navigator.credentials.get()`
→ `POST /v1/auth/passkey/login/finish`. Como el passkey ya son dos factores
(dispositivo + biometría), este login no pide un segundo código.
Lista y quita tus passkeys con `GET`/`DELETE /v1/me/passkeys`. No puedes quitar
tu **único** método de acceso.

> **Nota**
Los passkeys y el registro de passkeys dependen de que tu organización tenga
configurado su dominio; si no, responden `passkeys_unavailable`.
## Sesiones y actividad

- `GET /v1/me/sessions` lista tus sesiones activas (dispositivo, IP, método de
  login, cuál es la actual). `DELETE /v1/me/sessions/{id}` cierra una;
  `POST /v1/me/sessions/revoke-all` cierra todas menos la actual.
- `GET /v1/me/security/events?from=&to=` es el historial de seguridad de tu
  cuenta: logins, cambios de contraseña o email, factores agregados o
  quitados.

Además, CBPay te **avisa por email** cuando cambia tu contraseña o email o se
agrega/quita un factor — tu red de seguridad ante un acceso no autorizado.

## Errores frecuentes

| Código | HTTP | Qué hacer |
|---|---|---|
| `invalid_password` | 403 | La contraseña actual no coincide |
| `alias_already_set` | 409 | El alias ya se fijó; es permanente |
| `alias_taken` | 409 | No se pudo derivar el alias del perfil porque todos los candidatos del nombre verificado están ocupados; contacta soporte en vez de inventar un alias |
| `invalid_request` | 400 | El valor enviado no coincide con un candidato derivado del nombre verificado; omite el body o envía el valor derivado |
| `email_in_use` | 409 | Otro login ya usa ese email |
| `too_many_attempts` | 429 | Demasiados intentos de cambio de email con un email que ya está en uso; espera `Retry-After` y vuelve a intentar |
| `no_pending_email` | 409 | No hay cambio de email pendiente; inícialo de nuevo |
| `policy_locked_by_org` | 403 | Tu organización exige esa acción/canal; no se puede relajar |
| `totp_enrollment_required` | 409 | Enrola la app antes de exigir el canal `totp` |
| `phone_verification_required` | 409 | Verifica tu teléfono (desafío OTP) antes de activar el 2FA de login por SMS/WhatsApp |
| `last_login_method` | 409 | No puedes quitar tu único método de acceso |
| `passkeys_unavailable` | 503 | Tu organización no tiene passkeys configuradas |
| `image_too_large` / `unsupported_image` | 413 / 415 | Avatar máx 512 KB, JPEG/PNG/WebP |

#### ¿Puedo cambiar mi alias o mi QR más adelante?
No. Ambos son permanentes por diseño: son tu identidad estable para recibir
dinero. El QR solo permite recibir, así que compartirlo no es un riesgo.
#### Perdí el teléfono con mi app autenticadora
Usa uno de tus **códigos de respaldo** (los que recibiste al confirmar TOTP)
en cualquier verificación o login. Si no los tienes, recupera el acceso con
otro factor (passkey o contraseña + otro canal) y regenera todo.
#### ¿Cambiar el email me desconecta de Google/Apple?
No. Los inicios de sesión sociales se identifican por el proveedor, no por el
email, así que siguen funcionando.
### El primer factor se enrola durante el registro

Los registros nuevos usan el wizard con `pending_token` descrito en
[Autenticación](https://docs.cbpayapp.com/es/authentication). TOTP (`begin` → `confirm`) devuelve 10
`recovery_codes`; SMS (`begin` → `confirm`) verifica el teléfono E.164 y crea
la primera sesión. Los endpoints `/v1/me/totp/*` y
`/v1/me/passkeys/register/*` siguen disponibles para administrar factores
después.

## Privacidad del nombre visible

`display_name` lo ven otras cuentas, por lo que debe ser un nombre. La API
rechaza un valor que sea o contenga una dirección de correo y rechaza un valor
que sea solo un número —como un teléfono o un documento, con o sin su
puntuación habitual (por ejemplo `+56 9 0000 0000` o `11.111.111-1`)— de siete
o más dígitos. Un nombre con letras y un número, como `Taller Juan 912345678`,
sí se acepta.

Aplica a `POST /v1/auth/register`, `PATCH /v1/me` cuando cambia el valor y,
para administradores, `POST /v1/accounts` / `PATCH /v1/accounts/{accountID}`.
Reenviar en un PATCH el mismo valor ya guardado sí se acepta.

```json
{
  "error": "invalid_display_name",
  "message": "display_name must be a name; an email address or a phone number is not allowed"
}
```

Cuando recibas este `400`, pide a la persona su nombre (o el de su empresa) y
reintenta con ese valor. Una cuenta puede tener `display_name` vacío; las
integraciones no deben asumir que siempre existe y deben mostrar un texto
neutro como `Account`.

Los alias de perfil se derivan del nombre visible. Un nombre con forma de correo
o que es solo un número de teléfono o de documento no se usa como fuente del
alias.
