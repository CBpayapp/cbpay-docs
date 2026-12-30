---
title: "Novedades"
description: "Historial de cambios de la API y de esta documentación"
slug: es/changelog
lang: es
source_url: https://docs.cbpayapp.com/es/changelog
---
## v2.366 · 1 versión - 30 de diciembre de 2026
### v2.366
**Cambiado**

- El historial de transacciones crypto ahora permite filtrar por estado, cadena,
  activo, texto y sección, además de exportar CSV/XLSX. Los depósitos
  acreditados también tienen un recurso de detalle.
## v2.365 · 4 versiones - 29 de diciembre de 2026
### v2.365
**Cambiado**

- Crear un payout SEPA/FPS ahora devuelve de inmediato `400 invalid_payload`
  con un mensaje claro cuando su descripción contiene caracteres fuera del
  charset wire. Las descripciones permiten letras, dígitos, espacios y
  `- . ' , ( )`. El shape de la API no cambia. Antes, el payout se creaba y
  fallaba minutos después con `core_rejected`, seguido de un reembolso.
### v2.364
**Cambiado**
- Se agregó una pregunta frecuente de pagos con tarjeta que explica los
  fallos de verificación 3-D Secure, las marcas y países emisores aceptados,
  los reintentos en la misma sesión, el límite de tres intentos, el botón de
  información junto al error y la alternativa de solicitar un nuevo enlace.
### v2.363
**Cambiado**
- Los payins `bank_transfer` anunciados ahora pueden acreditarse
  automáticamente cuando el documento declarado del pagador coincide con el
  RUT vigente verificado de la cuenta propia del anuncio, el monto coincide y
  el documento identifica un solo anuncio. La referencia sigue siendo lo
  primero; los datos ambiguos, faltantes, legacy o que no coinciden siguen en
  ruteo manual. No cambiaron campos de la API ni etiquetas de matching.
### v2.362
**Agregado**
- `POST /v1/payouts` y `POST /v1/banking/fiat-transfers` aceptan `beneficiary_destination_id` opcional para elegir la cuenta exacta dentro del contacto (un contacto puede guardar varias cuentas para el mismo país/método; usa su `destination_id` de `GET /v1/contacts?expand=destinations`). Vacío mantiene la conducta anterior (la más reciente). En blanco es `400`.
## v2.361 · 1 versión - 26 de diciembre de 2026
### v2.361
**Cambiado**

- El alta directa de miembros de empresa ahora exige una empresa activa con
  verificación aprobada, aplica el catálogo de dominios bloqueados, acepta solo
  un email simple y bien formado, y limita las altas a 10 por empresa y por hora.
## v2.359 · 2 versiones - 24 de diciembre de 2026
### v2.359
**Cambiado**
- Pedir tu link KYB propio sin país en la cuenta ahora responde `409 country_required` en vez de abrir en silencio el wizard de USA. Fija el país primero con `PATCH /v1/me`.
### v2.358
**Corregido**
- Cambiar el portal de prod a dev ya no falla para cuentas cuya copia de prueba es anterior a su verificación o enrolamiento 2FA: el ambiente de test ahora sincroniza la copia vieja al cambiar, en vez de rechazarla.
## v2.357 · 1 versión - 20 de diciembre de 2026
### v2.357
**Cambiado**
- Los contactos creados por transferencias conservan solo el dato usado para identificar al destinatario en ese pedido; siguen disponibles sin exponer correo ni teléfono.
- Los nombres visibles no pueden ser un correo ni un número de teléfono o de documento (siete o más dígitos, con o sin puntuación), y la bandeja del invitado muestra el nombre visible de quien invitó.
## v2.356 · 6 versiones - 18 de diciembre de 2026
### v2.356
**Cambiado**
- **Cambiado** — Las credenciales de cuenta tienen un límite de ritmo en los endpoints que crean operaciones (`429 rate_limited` con `Retry-After`; ver [Errores](https://docs.cbpayapp.com/es/errors)). El `callback_url` de los webhooks debe ser HTTPS, un nombre de dominio y puerto 443 u 8443, y las entregas no siguen redirecciones (ver [Webhooks](https://docs.cbpayapp.com/es/webhooks)). La libreta de contactos consulta hasta 5.000 teléfonos nuevos por cuenta y por día UTC (ver [Contactos](https://docs.cbpayapp.com/es/guides/contacts)). `POST /v1/me/email/change` comprueba el segundo factor antes de informar si el correo está disponible.
### v2.355
**Cambiado**

- Los datos enviados para una revisión bancaria o de tarjeta ahora
  satisfacen y limpian automáticamente las claves solicitadas conocidas por
  el sistema que la entrega completa. Las claves legacy fuera de la gramática
  soportada no se tocan y las claves limpiadas quedan registradas en el
  historial de eventos de la revisión.
- Una revisión de operaciones ahora acepta hasta 50 archivos.
- Las verificaciones aprobadas con sesiones de liveness antiguas o sin
  veredicto del proveedor ahora muestran esas sesiones como completadas y
  aprobadas, con motivo `admin_decision`, sin inventar scores ni resultados
  de gate.
### v2.354
**Agregado**

- Las entregas Batch ahora validan las restricciones jurisdiccionales al
  enviar y devuelven `422 prohibited_jurisdiction` cuando la nacionalidad
  enviada está restringida para ese flujo Batch. La revisión de la cuenta
  sigue visible para el rechazo y reembolso humano normal; esto no desactiva
  la plataforma para esas nacionalidades.
- Se agregaron límites del cliente antes del commit de Batch, con respuestas
  accionables `422 batch_limits`: 100 referencias documentales por fila,
  200 MiB totales por fila, manifiestos de 32 MiB, imágenes de 20 MP y
  50 MiB por archivo.
### v2.353
**Agregado**

- Cuando una revisión bancaria se reabre porque el proveedor solicita cambios,
  el sistema puede pedir automáticamente al cliente la información que todavía
  falta. El pedido reutiliza los campos y documentos ya emitidos por la
  revisión, envía el aviso en el idioma de la cuenta (inglés, español o chino)
  y no repite la solicitud dentro de 24 horas. Los motivos de texto libre del
  proveedor quedan solo en la historia operativa de la revisión.
### v2.352
**Agregado**

- Se documentó con mayor claridad el resultado de compliance en retiros crypto. Los administradores de la organización pueden revisar el estado del screening del destino, los holds de compliance y el resultado terminal del despacho; los detalles sensibles del hold siguen restringidos a `compliance:read`.
- Se agregó la guía del error `screening_unavailable` para fallas del screening de direcciones. Reintenta la misma solicitud idempotente cuando el servicio se recupere.
### v2.351
**Cambiado**
- `POST /v1/transfers` ahora revisa el saldo disponible antes de resolver al
  destinatario. Los destinos no resolubles usan `404 recipient_not_found`;
  los códigos retirados `recipient_unavailable` y `recipient_ambiguous` ya no
  se emiten. Tras varios destinatarios no resueltos en un período corto, el
  cliente recibe `429 too_many_attempts` y debe respetar `Retry-After`.
## v2.350 · 1 versión - 17 de diciembre de 2026
### v2.350
**Corregido**
- Las lecturas de disputas Qscore ahora quedan aisladas por cuenta: cada cuenta
  lista y lee solo las disputas que abrió. Una disputa de otra cuenta responde
  con el `404 not_found` estándar.
## v2.349 · 1 versión - 11 de diciembre de 2026
### v2.349
**Cambiado**

- El registro, la confirmación del email y el alta OAuth de cuentas nuevas aceptan el campo opcional `turnstile_token` de verificación humana. Cuando el gate antifarm está activo, un token ausente o inválido responde `400 turnstile_required`; reintenta la misma operación con un token nuevo.
## v2.348 · 1 versión - 9 de diciembre de 2026
### v2.348
**Cambiado**

- El OCR clásico v2.28 agrega el upgrade V228 de titular triple R1/R2:
  evidencia de identidad válida y única junto con contexto de cuenta/domicilio
  puede subir un titular a `0.8`; las categorías empresa quedan excluidas.
  Tests 119–123.
- El OCR clásico v2.29 agrega V229: una marca monetaria con monto y su código
  ISO correspondiente, sin rivales, puede subir la evidencia de moneda a
  `0.8`; el `$` pelado sigue siendo conservador. Tests 124–128.
- No cambian endpoints públicos, nombres de webhooks, resultados ni identidad
  del proveedor; los flags solo apagan boosts aditivos.
## v2.347 · 2 versiones - 8 de diciembre de 2026
### v2.347
**Cambiado**

- El OCR clásico v2.26 rechaza falsos positivos de ciudad por apellido del
  titular más ZIP de siete dígitos; v2.27 agrega etiquetas holder y el alias
  `full_name` cuando falta el titular.
- El esquema KYB v0 `wolfsberg` exige `legal_name` e `issue_date`, con un
  carve-out para el membrete de una carta bancaria. Los tests 113–118 cubren
  el delta verificado.
- OCV Unknown Watch sigue siendo la vía para conteos de baja confianza,
  near-miss, override humano y bloqueador único. F3 queda en **NO-MOVE** y
  el trabajo del titular se redirige a F2-holder. No cambian endpoints
  públicos ni webhooks.
### v2.346
**Agregado**
- Se agregaron quotes firmes de un solo uso para los métodos `bank_transfer` y `qr` de `BO`/`BOB`. `POST /v1/quotes` congela el precio de ejecución por tres minutos; los payouts y confirmaciones QR que calzan devuelven `firm_quote_id` para conciliar.
## v2.344 · 2 versiones - 6 de diciembre de 2026
### v2.344
**Cambiado**
- Los links directos de pago con tarjeta (`POST /v1/payins` con `method: card`) ahora se ven con la marca checkout de la empresa, igual que los links universales. Antes siempre salían con marca default. Los links ya emitidos no cambian; las cuentas sin marca no ven diferencia.
### v2.343
**Agregado**
- Soporte para QR PIX BACEN dinámico COB y COBV: el scan resuelve la cobranza
  firmada y el confirm la vuelve a resolver, conserva `#txid` y paga por el
  riel compatible. Los casos vencidos, pagados, removidos o con firma inválida
  se rechazan; los casos ambiguos posteriores al insert terminan fallidos con
  devolución.
## v2.342 · 1 versión - 4 de diciembre de 2026
### v2.342
**Cambiado**

- El OCR clásico v2.24–v2.27 agrega vetos y alias conservadores para fechas,
  ciudad/ZIP y evidencia del titular. No cambian endpoints públicos, webhooks,
  resultados ni identidad de proveedor.
- OCV Unknown Watch sigue siendo la vía de observabilidad para conteos de baja
  confianza, near-miss, override humano y bloqueador único. F3 queda en
  **NO-MOVE**; el trabajo del titular se redirige a F2-holder.
## v2.341 · 2 versiones - 3 de diciembre de 2026
### v2.341
**Corregido**
- Las solicitudes fallidas de IBAN virtual ahora conservan su motivo real del proveedor (por ejemplo el detalle del rechazo) en vez de mostrar un error de devolución de fee engañoso cuando no se cobró nada. Las filas ya afectadas se reparan solas la próxima vez que se lean.
### v2.340
**Cambiado**
- El checkout hosted de tarjetas (`/pay/cards/`) ahora aplica el estilo completo de marca: los tres colores visten header, botón de pago, focos, timer, links e iconos con contraste legible, y el formulario de tarjeta (incluidos los campos hosted de Kushki) hereda el tema del checkout.
## v2.339 · 2 versiones - 2 de diciembre de 2026
### v2.339
**Agregado**
- Los owners de empresas pueden verificar un subdominio propio para links KYC/KYB con checks TXT y CNAME solo-DNS, TLS automático, probe HTTPS, estados de ciclo de vida y fallback al host canónico.
### v2.338
**Cambiado**
- Los swaps volátiles (BTC/GOLD/SILVER/PLATINUM) ahora usan topes propios: 100.000 USDT equivalente por operación y 500.000 USDT de volumen 24h móvil por cuenta. Payouts y tarjetas conservan su pozo compartido aparte (10.000 / 50.000).
- El guard de precio pre-trade de BTC ahora cotiza el mercado al tamaño real de tu operación, así las conversiones grandes ya no se rechazan por costos de una muestra chica. La protección de divergencia 1% y la guía de reintento del `422 guard_diverged` no cambian.
## v2.337 · 1 versión - 1 de diciembre de 2026
### v2.337
**Cambiado**

- El OCR clásico v2.13–v2.23 mejora la evidencia del titular de cartolas, la
  plausibilidad MRZ, la continuación de etiquetas financieras, las fechas de
  cartola, los saldos y la extracción conservadora de ciudad/ZIP.
- El hardening de fechas rechaza boosts inseguros por calendario y texto
  transaccional.
- Las palabras de folio, tokens de meses y la limitación documentada de
  apellido más siete dígitos se manejan conservadoramente. No cambió ningún
  endpoint público, webhook ni identidad de proveedor.
## v2.336 · 1 versión - 29 de noviembre de 2026
### v2.336
**Agregado**
- Se agregó la guía de liquidación fee-aware y el contexto aditivo `details` en `402 insufficient_funds`.
- Se documentó pricing canónico en USD, cascada solo para comisiones standalone (`default → USD → USDT → USDC`) y débito completo de payouts.
- Se agregaron ejemplos de faltantes para payout, retiro crypto, transferencia interna, comisión standalone y transferencia fiat bancaria.

**Cambiado**
- Las vistas efectivas usan USD para filas canónicas; los spreads siguen siendo específicos del asset.
## v2.335 · 3 versiones - 28 de noviembre de 2026
### v2.335
**Agregado**
- Se agregaron estilos por producto para cuentas empresa mediante `PUT`/`GET /v1/account/branding`, con colores, temas, herencia y valores efectivos independientes para Checkout y KYC/KYB.
- Se agregaron overrides opcionales de paleta `light` y `dark` por producto, con preservación read-modify-write de paletas omitidas y valores efectivos mergeados top-level y por modo.
- Se agregó la pestaña owner-only `/settings?tab=styles` con previews de paleta mergeada para Checkout y KYC/KYB. Checkout lee el estilo actual al abrirse; los links KYC/KYB conservan el snapshot de creación.
- El wizard ahora hereda el tema en las páginas de gracias, Términos y Privacidad, y falla de forma cerrada hacia oscuro ante valores no soportados.
### v2.334
**Cambiado**
- Se agregó el diferido controlado por organización de `wallet_creation` para wallets segregadas provisionadas por payin. Con `segregated_creation_fee_defer` encendido, `get_or_create` y `new_per_payin` difieren el fee (la wallet expone `creation_fee_pending` hasta cobrarla); el primer fondeo on-chain debe cubrir ambos fees. La creación manual sigue siendo por adelantado.
### v2.333
**Cambiado**

- El OCR clásico KYC/KYB extrae más formatos de comprobante de domicilio,
  incluidas líneas ciudad/estado/ZIP, calles que parten con número, etiquetas
  continuadas y atribución conservadora del emisor.
- La extracción de fechas valida calendarios reales, resuelve ambigüedades con
  sesgo LATAM y reconoce más etiquetas, evitando fechas falsas desde
  identificadores.
- `utility_bill` y los aliases medidos de documentos de empresa ahora llegan
  a categorías canónicas; los registros deliberadamente multipersona siguen
  en revisión.
- Las cartas de origen de fondos reusan las reglas conservadoras de
  domicilio, titular y fecha única, y las fechas con mes en letras como
  `Mar 15 2026` validan contra el calendario real.
## v2.332 · 3 versiones - 27 de noviembre de 2026
### v2.332
**Cambiado**
- Las transferencias Banking fiat ahora resuelven el fee `payout` con `purpose: "banking"` para BO/BOB, MX/MXN, AR/ARS y CL/CLP. Una fila específica de Banking puede tener un precio distinto al payout genérico; sin ella, la fila genérica sigue siendo el fallback.
### v2.331
**Corregido**

- `GET /v1/payouts/banks?country=BO` vuelve a devolver el catálogo de
  bancos destino: el paso Beneficiario de Transferir Bolivia lista los
  bancos en vez de mostrar el reintento de catálogo no disponible.
### v2.330
**Cambiado**
- El OCR clásico KYC/KYB documenta aliases de categorías canónicas,
  normalización MRZ TD1, `failed_checks` estructurado y los esquemas
  documentales wealth/KYB v0. La evidencia de liveness sigue fail-closed:
  un antispoof fallido queda en revisión humana.
## v2.329 · 5 versiones - 26 de noviembre de 2026
### v2.329
**Corregido**

- Los payouts y confirmaciones QR BO/BOB ya no debitan la madre en silencio cuando se envía `source_instrument_id` sin settlement BOB: el request ahora se rechaza con `422 invalid_source_instrument` antes de cualquier débito. Con settlement USD (o cualquier no-BOB), omite el campo — el payout debita tu saldo de settlement desde la madre.
- `POST /v1/payouts/qr/confirm` ahora documenta `source_instrument_id` y el contrato corregido de `settlement_asset` (fiat devuelve 400).

**Cambiado**

- Las cuentas con varias fuentes banking BO/BOB activas ya no necesitan enviar `source_instrument_id` en payouts con settlement USD: la ambigüedad solo se exige cuando el source realmente elige el origen (settlement BOB).
### v2.328
**Cambiado**
- Las colas de reviews de cuenta ya no marcan como accionable un despacho posterior fallido cuando el payout, payin o retiro cripto subyacente ya está en estado terminal. La review sale de la cola por defecto y de los contadores relacionados, mientras `status=all` conserva la historia.
### v2.327
**Cambiado**

- `US/USD/bank_transfer` sigue disponible como fallback manual anunciado-only
  cuando el polling automático está apagado o en modo `ManualOnly`. Los
  anuncios congelan las instrucciones doméstica y SWIFT junto con la
  referencia, y la confirmación usa maker-checker tanto para `EC/USD` como
  `US/USD`.
### v2.326
**Agregado**
- Los payins de fondeo Banking ahora exponen el `virtual_iban_id` receptor en el detalle del payin y en el webhook `payin_credited`, para atribuir el depósito al cliente.
### v2.323
**Cambiado**
- Los links de checkout ahora muestran la marca configurada por la cuenta
  empresa dueña, tanto en la página universal como en la página hosted de
  tarjeta, con fallback cuenta → organización → CBPay y divulgación fija
  Impulsado por CBPay.
- La página de tarjeta fue renovada con señales de pago más claras, búsqueda
  y banderas de país, y sugerencias opcionales de dirección mediante Places
  API (New) cuando el despliegue las habilita.
## v2.325 · 6 versiones - 25 de noviembre de 2026
### v2.325
**Agregado**

- Las solicitudes de información en altas banking y tarjetas ahora llegan
  como campos y documentos mapeados, no texto libre: responde cada ítem con
  `POST /v1/me/txn-reviews/{reviewID}/fields` (validación tipada por ítem)
  o subiendo el archivo pedido. Los avisos llegan en el idioma de tu perfil
  y el portal muestra un input por cada ítem.
### v2.324
**Cambiado**

- Las altas banking ya no piden licencia, AML/CFT, Wolfsberg ni MLRO a
  empresas fuera de rubros financieros. En personas, la cartola o la
  evidencia de origen de fondos cubren el mismo requisito: basta un
  documento.
### v2.322
**Cambiado**

- Tu lista de revisiones por defecto (`GET /v1/me/txn-reviews` con
  `status` vacío) ahora incluye también las solicitudes con un fallo de
  despacho vigente, marcadas con `needs_action: true` y su
  `dispatch_error`: una tarjeta o cuenta aprobada que no pudo despacharse
  sigue visible en vez de desaparecer de la lista. Los filtros explícitos
  conservan su semántica exacta.
### v2.321
**Cambiado**

- Los payouts y cobros QR de Bolivia corren en un riel único fijo en BOB.
  Los payouts y cobros QR en `BO/USD` ya no se ofrecen; usa BOB para
  Bolivia.
- Los payouts de Ecuador ofrecen solo `bank_transfer`. Los métodos
  `deuna`, `cash_pickup` y `cnb` se retiraron con su riel; los contactos
  guardados siguen funcionando para `bank_transfer`.
- Los payouts de Chile se lotean automáticamente según el flag global de
  nómina. Ya no existe modo de despacho por organización.
- `PUT /v1/corridor-variants` acepta solo los aliases neutros etiquetados
  `rail_a`/`rail_b` para PY/PYG, EC/USD y BR/BRL. `BO/BOB` y `CL/CLP`
  se rechazan con `400 invalid_rail_variant`.
### v2.320
**Agregado**

- El owner de una empresa ahora puede invitar a una cuenta existente de la
  organización como operador o lector (`POST /v1/members/invite`, con OTP
  e idempotente). El invitado revisa sus pendientes en
  `GET /v1/me/invites` y acepta con el token del email
  (`POST /v1/me/invites/{inviteID}/accept`); al aceptar se crea un acceso
  vinculado que entra con la misma credencial y rol propio de la empresa.
- Switcher de cuentas para accesos multicuenta: `GET /v1/me/accounts`
  lista las cuentas vivas del acceso y `POST /v1/me/switch` emite una
  sesión fresca y auditada para otra.
- Los listados de miembros ahora exponen `linked` en los accesos
  gestionados por una cuenta primaria; las credenciales (clave, email,
  2FA, passkeys, vínculos sociales) se gestionan solo desde la primaria.
### v2.319
**Cambiado**

- Breaking: los endpoints nativos de cambios de red (`POST/GET /v1/crypto/network-moves*`) se retiran y responden 410 `network_moves_removed`; usar convert. El historial de retiros no cambia (los fondos siempre vivieron ahí) y los cambios pasados se siguen viendo por esa vía.
## v2.318 · 1 versión - 24 de noviembre de 2026
### v2.318
**Cambiado**

- La página pública de status ahora mide el impacto diario con cantidad de
  incidentes, minutos caídos/degradados, corredores afectados y peor
  severidad activa; los períodos resueltos se muestran en verde.
- Los corredores apagados por plataforma quedan fuera de los espejos,
  alertas, avisos y la página pública, mientras los rieles retirados del core
  pueden excluirse de las sondas mediante la skip-list operativa.

**Corregido**

- Los incidentes abiertos ahora siempre exponen un arreglo `updates`, incluso
  cuando todavía no tienen recuperación.
## v2.317 · 5 versiones - 23 de noviembre de 2026
### v2.317
**Cambiado**

- Los envíos SEPA nested ya no exigen vIBAN de fondeo: la identidad
  ordenante sale del perfil verificado KYC/KYB, con `422
  registrant_incomplete` fail-closed si falta la dirección. Los envíos
  legacy no cambian. El listado de vIBANes ahora incluye
  `nested_routing`, que indica si los SEPA de la cuenta van por nested.
### v2.316
**Cambiado**

- Los envíos SEPA ahora van por nested para todas las cuentas
  (identidad verificada, sin vIBAN de fondeo). Cuentas sin dirección
  verificada completa reciben `422 registrant_incomplete` honesto.
### v2.315
**Cambiado**

- Corregida la normalización del país nested: perfiles con país en
  texto (`Chile`) o alpha-3 (`CHL`) ahora resuelven a alpha-2 con
  fallback a la cuenta, en vez de fallar con `cj_ultimate_country must
  be a ISO alpha-2 country code`.
### v2.314
**Cambiado**

- `GET /v1/payouts/banks` acepta `currency` para una consulta completa de
  país/moneda/método. En corredores etiquetados, la plataforma devuelve el
  catálogo de creación efectivo de la organización sin exponer un
  identificador interno de riel.
### v2.313
**Cambiado**

- Los destinos de payout guardados ahora siguen el nombre del beneficiario: pagar a un IBAN o cuenta guardada con otro nombre mueve el destino al contacto correspondiente en vez de refrescar la entrada vieja. Los reenvíos con el mismo nombre, los envíos sin nombre y los nombres duplicados ambiguos conservan el comportamiento anterior.
- Los payouts creados mientras la verificación de cumplimiento está diferida ahora guardan el beneficiario al aprobarse (antes solo se guardaban los aprobados en forma sincrónica). Los payouts QR siguen sin guardarse automáticamente.
## v2.312 · 4 versiones - 22 de noviembre de 2026
### v2.312
**Agregado**
- Nuevo `GET /v1/payouts/beneficiary-schema?country=&method=&lang=`: descriptores de campos solo-datos para el formulario de beneficiario de cualquier corredor de payout (20 corredores más wildcards globales swift/sepa), en orden de render, con labels, placeholders, hints y errores en `en`/`es`/`zh`. Los campos condicionales (`show_if`, `required_if`, `validate_fn_when`) se evalúan contra el formulario vivo; `validator` nombra el set cerrado de validadores client-side.
### v2.311
**Cambiado**
- Firmar el Contrato Marco Grupo CB ya no pide código de un solo uso: `POST /v1/me/contracts/envelopes/{envelopeID}/sign` recibe nombre del firmante, consentimiento explícito y rúbrica, sin header `X-OTP-Token`. El cargo es opcional y se completa con el rol del miembro; las firmas nuevas devuelven `otp_channel` vacío. Los sobres firmados antes conservan su canal y cargo originales.
### v2.310
**Agregado**

- Las respuestas de cotización, detalle y listado de swaps ahora incluyen `coverage_exempt` (true cuando la conversión cotizó o ejecutó bajo exención al piso de cobertura BTC), y `GET /v1/swaps` acepta el filtro `coverage_exempt`. Sin cambios de conducta para cuentas no exentas.
### v2.309
**Cambiado**

- La validación previa a crear un payout ahora devuelve errores específicos y neutros para el proveedor en todos los corredores soportados, en vez del opaco `400 invalid_payload`. Por ejemplo, los datos inválidos del beneficiario devuelven `400 invalid_beneficiary` con el campo que debes corregir, mientras que un monto fuera del límite devuelve `422 amount_below_minimum` o `422 amount_above_maximum`. Una moneda o una opción de riel inválida devuelve `400 invalid_currency` o `400 invalid_options`; las decisiones de aceptación no cambian.
- Una falla de configuración del servidor se rechaza de forma segura como `500 internal_error` con un mensaje genérico. No repitas una solicitud corregida sin cambios; ante una falla de transporte ambigua, reintenta con la misma idempotency key.
## v2.308 · 2 versiones - 21 de noviembre de 2026
### v2.308
**Cambiado**
- Los comprobantes brandeados de payouts manuales EC/USD completados ahora incluyen la orden bancaria, la aprobación bancaria, la referencia bancaria y la fecha de liquidación cuando esos datos reales del banco están disponibles. Las filas sin esos datos mantienen el diseño anterior.
### v2.307
**Agregado**

- Se agregó el parámetro de consulta opcional `variant` a `GET /v1/payouts/banks`. Exige un `method` explícito y devuelve solo el catálogo de la variante seleccionada, para que los selectores de creación nunca mezclen catálogos incompatibles. Las solicitudes sin `variant` mantienen la respuesta histórica.
## v2.306 · 1 versión - 20 de noviembre de 2026
### v2.306
**Agregado**

- Se agregó el evento webhook `crypto_deposit_under_review`. Entrega a la cuenta una notificación redactada y neutral frente a proveedores cuando un depósito crypto entra a revisión de compliance, sin exponer el veredicto de riesgo. Suscríbete para reaccionar a depósitos retenidos usando solo los datos del contrato verificado.
## v2.305 · 5 versiones - 19 de noviembre de 2026
### v2.305
**Cambiado**
- Los webhooks de depósitos crypto ahora identifican cada transferencia de un lote con `tx_id` más `event_index` e incluyen remitente, depósito acreditado, comprobante y vínculo al hold para conciliar. Usa el filtro exacto `tx_id` en el historial on-chain; los depósitos retenidos se recuperan con `GET /v1/events/history`.
### v2.304
**Cambiado**
- El límite de creación de wallets para payins con tarjeta segregados es de 50 wallets por cuenta al día por defecto y el operador puede subirlo para una organización. Las requests que superan el límite configurado devuelven `too_many_segregated_wallets`.
### v2.303
**Agregado**
- Los payins con tarjeta pueden enviar su neto a una wallet segregada propia, existente, reutilizable o nueva por payin, con estado de fondeo on-chain y evidencia de transacción.
### v2.302
**Corregido**
- Las organizaciones ahora pueden recuperar claims atorados de cuentas de depósito `BO/BOB/bank_transfer` vía `POST /v1/org/payins/deposit-accounts/{instrumentID}/reconcile`: el core busca la cuenta del comercio por referencia en vez de fallar con `422 deposit_account_not_recoverable`. Los estados ambiguos siguen cerrados — reintenta con la misma key solo cuando la recuperación termine.
### v2.301
**Cambiado**
- Los informes AML y de verificación ahora explican decisiones de riesgo del modelo con la llave JSON `model_breakdown` y la sección PDF Desglose del modelo; los espejos legacy de solo overall siguen siendo compatibles.
## v2.300 · 3 versiones - 18 de noviembre de 2026
### v2.300
**Agregado**

- Se agregó la guía trilingüe del detalle de screening de billeteras:
  veredictos, rangos de triggers, exposiciones referenciales directas e
  indirectas, categorías de riesgo on-chain normalizadas y acción recomendada
  para resultados Low, Medium, High, Severe y Unknown.
### v2.299
**Cambiado**
- El portal de revisiones ahora expone la fecha del pedido de información como el campo RFC 3339 `info_requested_at` tanto en la bandeja como en el detalle. El portal muestra la cuenta regresiva de 24 horas para subsanar y marca el pedido como vencido después del plazo; el campo se omite cuando no existe un pedido activo.
### v2.298
**Cambiado**
- Las solicitudes merchant de verificación ahora rechazan los valores de `idempotency_key` con el prefijo sensible a mayúsculas `self:`, reservado para self-links de admin. La API devuelve `400 invalid_payload` con el mensaje `reserved namespace`; `SELF:` y los demás prefijos siguen siendo válidos.
## v2.297 · 2 versiones - 17 de noviembre de 2026
### v2.297
**Agregado**

- Nueva opción `is_remittance` en payouts (solo US/USD wire y SWIFT): pasar el string `"true"` cuando la transferencia va a nombre de un tercero. El operador elige el Ultimate Debtor de la lista viva antes de liberar; sin debtor el payout vuelve a la cola en vez de liberarse a ciegas. Se rechaza en ACH.
### v2.296
**Corregido**
- Los replays de payins QR ahora responden `422 previous_attempt_failed` cuando
  la clave de idempotencia apunta a un cobro fallido, expirado o cancelado. El
  mensaje es generalizado; usa el código, rota la clave y crea un QR fresco.
## v2.295 · 5 versiones - 16 de noviembre de 2026
### v2.295
#### Agregado
- Ofertas RFQ secundarias internas de RWA con bloqueo de títulos, liquidación de un solo ganador, comisiones exactas, vencimiento e idempotencia.
- Reportes mensuales aprobados, prealertas de default, cura y rescate final con remanente exacto.
### v2.294
**Agregado**
- El bridge-out de RWA ahora soporta el ciclo lock/mint/burn/unlock para
  billeteras autorizadas, con replay idempotente, validaciones OTP, límites,
  Travel Rule y KYT, más webhooks de éxito o falla.
### v2.293
**Agregado**

- La verificación pública (`GET /verify/invoices/{code}`) ahora devuelve
  el emisor legal (objeto `issuer`) junto a la marca, y la página brandeada
  muestra el bloque emisor. `GET /v1/branding` y `GET /v1/org/branding`
  exponen el mismo objeto `issuer`.

**Cambiado**

- El pie default de documentos CBPay ahora es la dirección fiscal de
  Orlando (GRUPO CB LLC, 7345 West Sand Lake Road STE 210 Office 1784,
  Orlando, FL 32819, USA).
### v2.292
**Mejorado**

- Los comprobantes de payout US/USD ahora imprimen los datos de ruteo
  bancario cuando el banco los reporta: número de ruta ABA (wire/ACH)
  o BIC SWIFT, el propósito declarado, las referencias bancarias
  IMAD/UETR y — para transferencias que el operador marcó a nombre de
  terceros — la marca remittance con el nombre del ordenante final.
### v2.291
**Corregido**

- La emisión del contrato marco vuelve a funcionar para empresas: los precios RWA (suscripción, distribución, puente) ahora son parte del apéndice de precios, partiendo de los ceros actuales. Los sobres de plantillas viejas también vuelven a recuperarse solos al firmar en vez de quedar sin salida.
## v2.290 · 4 versiones - 15 de noviembre de 2026
### v2.290
**Cambiado**
- Los swaps BTC ahora fallan cerrados con 503 `coverage_unavailable` cuando el spread efectivo cae bajo el piso de cobertura (la casa nunca cotiza a pérdida).
### v2.289
**Agregado**
- Tokens RWA de regalías (ledger-first): explora proyectos vía `GET /v1/rwa/projects`, suscribe con USDT (`POST /v1/rwa/subscriptions`), rescata a par (`POST /v1/rwa/redemptions`), sigue holdings y distribuciones USDT trimestrales, mueve tokens entre cuentas de tu org y descarga comprobantes PDF firmados. Webhooks `rwa_subscription_completed`, `rwa_distribution_credited` y `rwa_redeem_completed`.
### v2.288
**Agregado**
- Documentos tributarios en el portal: lista y consulta los DTE chilenos facturados a tu cuenta vía `GET /v1/me/billing/docs` y `.../docs/{docID}`, incluido el XML DTE firmado.
### v2.287
**Cambiado**
- El desglose por producto de la cartola ahora incluye swaps, transacciones de tarjeta, operaciones bancarias y devoluciones de cobros con montos en el asset del resumen (antes solo conteos en algunas vistas). Las operaciones bancarias se cuentan pero jamás se suman aquí (cuadran en sus secciones BANK_*).
## v2.286 · 4 versiones - 14 de noviembre de 2026
### v2.286
**Cambiado**
- Los payouts ahora mantienen en el flujo de revisión los faltantes
  temporales del canal o de tesorería cuando es posible, en vez de exponer un
  mensaje interno de fondos o devolver de inmediato un error de negocio. La
  cuenta ve mensajes neutros: el payout está en revisión y se completará solo
  al liberarse, o no se pudo completar y los fondos fueron devueltos.
- Si un payout revisado no puede continuar porque su clave de despacho ya se
  consumió, la aprobación responde `reissue_required`. El cliente crea un
  payout nuevo con una clave de idempotencia nueva; CBPay nunca vuelve a emitir
  la operación.
### v2.285
**Agregado**
- El portal de cuentas ahora documenta la búsqueda 360 de solo lectura para
  operaciones, fragmentos de referencias bancarias normalizados, montos exactos
  y coincidencias legibles acotadas a la cuenta autenticada.
### v2.284
**Cambiado**
- USD es el saldo principal predeterminado para las cuentas nuevas. Las cuentas legacy conservan un default USDT configurado explícitamente; los lados omitidos de un swap resuelven al principal de la cuenta.
- Payouts, comisiones, transferencias, swaps, cargos POS y selectores de tarjetas ahora documentan el comportamiento del saldo predeterminado, con ejemplos USD primero y errores legibles. Los overrides explícitos de activo siguen disponibles.
### v2.283
**Cambiado**
- El resumen de la cartola ahora reconcilia el saldo principal de la cuenta (`summary_asset`: USD en cuentas nuevas, USDT legacy explícito) en vez de siempre USDT. Los desgloses siguen el mismo asset; las cuentas legacy USDT quedan iguales.
- Los export PDF y Excel ahora listan solo operaciones completadas (sin filas fallidas ni en proceso, sin sección disputas), como una cartola bancaria. El JSON y la web siguen mostrando todo.
## v2.282 · 9 versiones - 13 de noviembre de 2026
### v2.282
**Cambiado**
- `GET /v1/rates` ahora devuelve la cotización ejecutable del riel VE/VES configurado, con `rate_source: rail` y `payin_rate_source: rail` cuando corresponde. La forma de la respuesta no cambia.
### v2.281
**Cambiado**
- Documentadas las tasas ejecutadas en movimientos, cotizaciones de checkout, swaps, cartolas y comprobantes; los pagos en el mismo activo quedan explícitamente sin conversión.
### v2.280
**Cambiado**
- Los tickets de soporte de cuenta tratan `resolved` como terminal para mensajes del portal y cargas de adjuntos, con `409 ticket_resolved`; las respuestas por correo a tickets resueltos se ignoran y dirigen al cliente a abrir un ticket nuevo.
### v2.279
**Agregado**
- Cambios de red explícitos (`/v1/crypto/network-moves/*`): cotizar, ejecutar, listar y obtener cambios de cadena del mismo activo. Un cambio es siempre un retiro con contexto `from_chain`: el dinero vive una sola vez, con los mismos límites, Travel Rule, KYT, screening, firewall y despacho que los retiros.
- Prueba de reservas crypto (`GET /v1/org/treasury/crypto-proof`, treasury:read): pasivos on-ledger vs inventario on-chain en hots por activo, auditada y fail-closed ante hots ilegibles.
### v2.278
**Cambiado**

- Firmar un contrato emitido con una plantilla vieja ya no queda sin salida: el servidor lo anula y emite uno fresco automáticamente, respondiendo `409 contract_reissued_fresh` con el id de reemplazo en `X-Contract-Envelope-ID` (sin consumir OTP). El portal recarga el documento nuevo para revisar y firmar.
- El wizard KYB ahora limpia caracteres invisibles (espacios duros, zero-width) del texto libre antes de validar, y los errores de validación marcan el campo exacto en vez de un mensaje genérico.
### v2.277
**Agregado**
- Agenda unificada: una persona puede mantener varios destinos CBPay, payout y cripto.
- Se agregaron sugerencias de duplicados, fusiones con vista previa, filtros pro y etiquetas de destinos.
- Se agregaron perfiles de contactos en el portal con enlaces contextuales al payout.
### v2.276
**Agregado**

- Las cartolas ahora incluyen `timeline[]` segura para cliente, con títulos
  traducibles, contexto de producto, montos por activo, saldos y tasas de
  ejecución estampadas.
- El PDF agrega el bloque “¿Qué pasó?”, gráficos por producto/mes, Timeline y
  Disputas. El XLSX agrega las hojas Movimientos y Disputas.
### v2.275
**Cambiado**
- **Incompatible:** Los saldos BOB, MXN, ARS y CLP y los espejos `BANK_*` viven solo en Banking. Los payouts, defaults, swaps, transferencias, tarjetas, checkout, POS y comisiones de plataforma rechazan la liquidación fiat con HTTP `400`; los defaults fiat existentes migran automáticamente a `USDT`. Usa Banking para operaciones fiat.
### v2.274
**Agregado**
- El portal de disputas documenta búsqueda, filtros de status múltiple y orden por vencimiento, además del chip de avance de evidencia.
- El comercio puede seguir el checklist `kontigo-std-v1` y saber qué ocurre al completar todos los bloques requeridos.
**Cambiado**
- La guía explica que el envío automático a ATC comienza solo con pack vigente y evidencia completa.
## v2.273 · 10 versiones - 12 de noviembre de 2026
### v2.273
**Cambiado**
- Las respuestas de verificación ahora explican invites expirados, subsanación sobre la misma submission, `company_docs_pending` y el gate de `source_of_wealth_required` al aprobar casos nuevos. Los links resucitados actualizan su expiración sin enviar avisos duplicados.
### v2.272
**Cambiado**

- Aclarado qué links de verificación quedaron fuera del backfill de
  expiración de remediación del 4 de noviembre: links revocados, sin
  expediente atado, no-nativos y casos no-subsanables conservaron su
  expiración. Abrir uno responde `410 invite_expired`: pide un link nuevo —
  las empresas ahora pueden re-emitir uno para sus casos terceros propios
  con el endpoint nuevo — en vez de reintentar el muerto. Ver la guía de
  remediación KYC.
### v2.271
**Agregado**

- Nueva re-emisión self-serve de links para casos terceros de empresas:
  `POST /v1/me/verifications/{kind}/third-party/{submissionID}/reissue-link`
  reutiliza el link usable de un caso propio sin uno (revocado, vencido más
  allá del resend, nunca emitido) o forja un link nuevo para el MISMO
  expediente — el caso jamás se duplica — y lo envía al email de la cuenta
  empresa. La URL nunca viaja en respuestas. Gratis, una re-emisión por caso
  al día (`429`), `idempotency_key` obligatoria (body o header
  `Idempotency-Key`; el retry devuelve el resultado previo con
  `idempotency_hit` sin re-forjar). Casos decididos responden
  `409 already_decided`; hijas UBO/director invitadas siguen one-way
  (`409 resend_only`, usa resend-link).
### v2.270
**Cambiado**

- Los emails de changes-requested a hijas UBO/director invitadas (sin login
  al portal) ahora traen el link del caso — reusado o recién emitido para el
  mismo expediente — o guía plana de subsanación cuando no se puede emitir
  un link, en vez de un muro de login. El barrido horario de remediación
  ahora incluye la nota del revisor y los documentos pendientes en las
  notificaciones rescatadas cuando el core responde (si no, degrada al email
  genérico).
### v2.269
**Agregado**

- Las lecturas de banking customer ahora incluyen feedback del proveedor con
  `raw_status`, `note` y `note_source`. El webhook
  `banking_customer_status_changed` también lleva el estado crudo y la nota
  de moderación correspondientes.
### v2.268
**Cambiado**
- Las sesiones liveness del perfil ahora exponen, cuando fueron medidos, campos forenses aditivos de face-match y antispoof, incluido el documento usado, la revisión del scorer, la hora del puntaje y el estado `scored`. Un pass con identidad atada puede informar `bound_pass` en `reasons[]`; la sonrisa opcional no convierte por sí sola la validación de identidad en fallida.
- El wizard distingue las caras frontal y posterior del documento (`identity_front`, `identity_back`) y el reverso de documentos UBO (`uboIdentityBack`).
### v2.267
**Agregado**

- La verificación pública de facturas ahora incluye las claves opcionales
  `wire_instructions`, `wire_instructions_swift` y `wire_reference` para
  facturas USD no pagadas. Los mismos datos están disponibles en el PDF y
  email brandeados, con un payload de QR por rail; se omiten sin rail
  configurado y en facturas `paid` o `void`.
### v2.266
**Cambiado**

- El contrato marco de empresas ahora se emite segundos después de aprobar
  el KYB (antes esperaba hasta 24h el barrido diario). La respuesta de
  aprobación no cambia y jamás espera al documento; si falta algún dato
  requerido, la emisión se omite con traza de auditoría y el barrido diario
  reintenta.
### v2.265
**Cambiado**
- Las operaciones de autenticación ahora devuelven `503 temporarily_unavailable` cuando no se puede leer el store de cuentas; no cambia el estado de autenticación y el cliente reintenta la misma request cuando se recupera.
- Después de verificar la identidad, las cuentas bloqueadas o cerradas devuelven `403 account_deactivated` con el mensaje de marca; los fallos pre-auth siguen siendo uniformes.
### v2.264
**Agregado**
- La subida de evidencia de disputas acepta `category` (kyc, kyb, screening, liveness, order, delivery, other) según el checklist de 6 bloques del correo de solicitud; cada evidencia reporta su categoría para ver cobertura por caso.
**Cambiado**
- El listado y detalle de disputas ahora muestran motivo, lote, marca, tarjeta enmascarada y vencimiento del archivo de contracargos.
## v2.263 · 5 versiones - 11 de noviembre de 2026
### v2.263
**Cambiado**
- Los assets apagados USDC.e (`USDCE`) y UF ya no se anuncian en cero:
  `GET /v1/balances`, `GET /v1/balances/history` (series toda-cero y snapshot
  `current`), `enabled_assets` en `GET /v1/settlement`, `assets` en el bloque
  `settlement` de `GET /v1/rates` y la fila UF en `rates` los omiten cuando
  el saldo es exactamente cero. Un saldo distinto de cero (o negativo) se
  sigue devolviendo — la plata real jamás se esconde. `PUT /v1/settlement`
  ahora rechaza `USDCE` como `default_settlement_asset` y
  `default_payin_asset` con `400 invalid_settlement_asset` / `invalid_asset`
  (los defaults existentes siguen funcionando).
### v2.262
**Cambiado**
- Campana del miembro curada por defecto: `corridor_status_changed` (salud
  global de rieles), `kyc_document_validated`, `kyb_document_validated` y
  `kyc_liveness_completed` (pasos intermedios de verificación) ya no aparecen
  en `GET /v1/events/history`, `GET /v1/me/notifications` ni en el stream en
  vivo del canal cuenta. El resumido `kyc/kyb_verification_status_changed` se
  queda. Pide cualquier tipo oculto explícitamente con `event_type` / `?types=`
  para seguir recibiéndolo; webhooks, suscripciones y el canal org-admin no
  cambian.
### v2.261
**Cambiado**
- Documentado el estado transitorio de proceso `waiting_funds` y `expected_funds_at` en RFC3339. Los mensajes visibles para la cuenta se mantienen corporativos y neutrales; no reintentes con una clave nueva ni crees una operación de reemplazo.
### v2.260
**Cambiado**
- `GET /v1/contacts` ahora puede incluir los destinos guardados con
  `expand=destinations`, con filtros opcionales `dest_type` y `dest_country`.
  Los destinos se cargan en una sola query bulk, en vez de una request por
  contacto.
### v2.259
**Cambiado**
- Entrar con la clave correcta (o un segundo factor verificado: OTP de login, OAuth verificado, passkey) a una cuenta desactivada ahora devuelve `403 account_deactivated` — "Account Deactivated. If you have any questions, please reach out to \<correo de compliance de la marca\>." — en vez del error genérico. Con clave mala sigue el error genérico.
## v2.258 · 6 versiones - 10 de noviembre de 2026
### v2.258
**Cambiado**
- Las cotizaciones y swaps de Convertir ahora exponen comisiones por punta,
  `fee_total_pct` y `fee_note: included_in_rate`; `/v1/rates` expone las
  filas efectivas de `swap_spread`. Las respuestas de soporte de la cuenta
  usan el label anónimo Soporte de CBPay, y el portal documenta el idioma
  inicial del navegador y la prioridad del idioma de la cuenta al iniciar sesión.
### v2.257
**Cambiado**
- Los totales de comisión de swaps y conversiones ahora suman exactamente
  las dos puntas (`0.20 + 0.15 = 0.3500`), y la comisión sigue incluida en
  la tasa cotizada.
- El portal de Convertir ahora incluye la vista **Mis Comisiones de
  Conversiones**, con detalle e historial de comisiones.
- El historial de soporte está anonimizado y usa el label público Soporte de
  CBPay.
### v2.256
**Cambiado**
- Polygon `polygon:usdce` (USDC.e) queda deshabilitado globalmente para nuevas
  wallets y envíos. Los saldos existentes siguen visibles con insignia de red
  apagada, la exportación sigue disponible y los depósitos a direcciones
  USDC.e existentes continúan abonando el saldo separado. Los controles
  apagados responden `409 crypto_disabled`; si el storage no está disponible,
  responden `503 crypto_controls_unavailable`.
### v2.255
**Cambiado**
- Los payins `CL/UF/card` y `CL/UF/cash` de Chile están temporalmente deshabilitados en producción mientras queda pendiente la aprobación del corredor. La documentación y los ejemplos UF se mantienen como referencia; las solicitudes actuales responden `409 corridor_disabled` o `422 core_rejected`. Usa `CLP` hasta que se apruebe el corredor.
### v2.254
**Cambiado**
- El login OTP ahora muestra una espera honesta mientras el challenge está
  pendiente.
### v2.253
**Cambiado**
- El envío de desafíos OTP ahora es todo-o-nada entre los presupuestos del
  miembro: un `429` nunca consume otro bucket, por lo que reintentar una
  solicitud bloqueada no alarga el bloqueo. Los envíos frescos tienen un
  límite de 10 por hora, 3 por 10 minutos y 30 por 24 horas, compartido entre
  acciones y canales. El reuso de un desafío activo y TOTP siguen exentos.
  `Retry-After` identifica el bucket excedido: 600 segundos para ráfaga,
  3600 segundos por hora u 86400 segundos por día. Las pantallas OTP ahora
  muestran la espera real en el idioma del usuario.
## v2.252 · 7 versiones - 9 de noviembre de 2026
### v2.252
#### Agregado

- Se agregó orientación operativa para el replay controlado de transacciones
  de tarjetas y el matching c11-first de liquidaciones, incluida la regla de
  que `chain: "0"` significa que no hay dato de chain.
### v2.251
**Agregado**
- Se agregó un flujo opcional de Google Play Integrity para apps Android: pedir un nonce de un solo uso, solicitar el token y reportarlo con `POST /v1/me/device-integrity`.

**Cambiado**
- Las sesiones de miembro con historial de attestation bound ahora necesitan un veredicto exitoso fresco para payouts protegidos. Re-attesta y reintenta con la misma idempotency key después de `integrity_required`; las API keys y sesiones sin historial bound siguen exentas.
- Se agregó monitoreo de cuota diaria con alertas al war room al 70% y 90%; las alertas no bloquean solicitudes.
### v2.250
**Cambiado**
- La confirmación manual ahora acepta payins push `pending` y `expired`. El claim reabre atómicamente un payin vencido a `pending`; `payin_expired` puede llegar antes que `payin_credited`.
### v2.249
**Cambiado**
- El endpoint de desafíos de prueba de trabajo ahora tiene un límite propio de
  200 solicitudes por hora por IP, por lo que el tráfico de challenges no
  consume el presupuesto de registro.
- Las solicitudes OTP repetidas devuelven de inmediato el desafío activo con
  `200` y no envían otro código.
- Los feeds de emails desechables ahora normalizan los dominios IDNA con
  procesamiento compatible con UTS46, en línea con la normalización del email.
- Cuando el monitoreo antiabuso está degradado, el aviso de modo de ataque
  explica que la señal de respaldo activó el latch.
### v2.248
**Seguridad**
- Se endureció el registro contra abuso de variantes del buzón: los puntos/`+` de Gmail (y sub-direcciones `+` en proveedores grandes) ahora resuelven al mismo buzón para detectar duplicados, así un buzón ya no puede abrir varias cuentas. Las respuestas no cambian (`201 pending_verification`).
### v2.247
**Seguridad**
- Las contraseñas ahora rechazan las 10.000 más comunes (`weak_password`, mismo código): además del mínimo de 8 caracteres, evita las predecibles. Los nombres visibles quedan topados en 120 caracteres. El login ya no filtra por tiempos si una cuenta existe.
### v2.246
**Cambiado**
- Los cambios de credenciales de administradores platform ahora usan maker-checker de dos god. Los resets TOTP limpian el secreto sin despacho de email después de aprobar; los cambios de email avisan a ambas casillas y mantienen pendiente el request ante `409 duplicate`. La administración de scope organización sigue siendo directa.
## v2.245 · 3 versiones - 8 de noviembre de 2026
### v2.245
**Agregado**
- Los links externos en los hilos de soporte del portal ahora muestran el aviso anti-phishing antes de abrirse (la misma protección del panel admin).
### v2.244
**Cambiado**
- Los envíos OTP por email mantienen la exención a nivel de tenant y ganan un techo de 6/hora por destino (mismo estándar anti-buzón que card sessions): frena pumps a una dirección sin bloquear logins legítimos. Cuotas SMS/WhatsApp sin cambios (30/hora por tenant, 6/hora por destino).
### v2.243
**Agregado**
- Se agregó documentación para los espejos de revisión de tarjetas: las
  señales `review` del core se convierten en payins `in_review` visibles y
  conciliables, con SLA de triage de 24 horas y resguardos de abono por
  charge-link.
## v2.242 · 8 versiones - 7 de noviembre de 2026
### v2.242
**Agregado**
- Se agregó el payload del webhook `warroom_outreach` con `subject`, `body` de texto plano, `from` y `at` en UTC.
### v2.241
**Cambiado**

- Las listas de revisiones aceptan `status=dispatch_failed` para solicitudes
  banking y de tarjetas aprobadas cuyo despacho de activación falló. Las
  respuestas de cuenta incluyen `dispatch_failed` y `dispatch_error`; reintenta
  el approve original de forma idempotente en vez de crear otra solicitud.
- Los uploads dirigidos aceptan varios archivos por cada categoría pedida
  originalmente, incluyendo imágenes de frente y dorso.
- La emisión de tarjetas para personas aplica atómicamente el límite de una
  tarjeta; una solicitud concurrente perdedora responde `409` y reembolsa el fee.
### v2.240
**Corregido**
- Los tickets con markup hostil, links de exfiltración o firma farm ahora
  nacen en `quarantined`: el hilo queda oculto hasta un reveal auditado
  (`POST /v1/org/support/tickets/{id}/reveal`, `409 not_quarantined` fuera
  de cuarentena) y las notificaciones salen redactadas.
- El `phone` de cuenta debe ser E.164 válido y el `tax_id` un charset
  cerrado en registro, perfil y writes admin (`400 invalid_phone` /
  `invalid_tax_id`). Asuntos/cuerpos con markup ejecutable se rechazan
  (`400 invalid_characters`); cuotas de envío por cuenta (10 tickets/día,
  30 mensajes/hora/ticket, `429 too_many_attempts`).
### v2.239
**Agregado**
- Los avisos de subsanación siempre llegan: un barrido en segundo plano
  notifica los casos `changes_requested` que perdieron su notificación
  (decisiones masivas y automáticas incluidas), por el mismo canal auditado.
- El email de reenvío de link ahora sigue el idioma de la cuenta (EN/ES/ZH)
  y cita la guía de compliance cuando el caso la tiene.
### v2.238
**Cambiado**

- Los anuncios push de payins `bank_transfer` y cash ahora permanecen
  pendientes durante 72 horas antes de que el flujo existente de expiración
  emita `payin_expired`.
### v2.237
**Corregido**
- Los códigos de un solo uso por email ya no están sujetos a la cuota horaria de envíos, así los correos de inicio de sesión y recuperación no se bloquean por volumen de SMS. SMS y WhatsApp mantienen sus límites estrictos.
### v2.236
**Corregido**
- `POST /v1/otp/challenges` en una cuenta bloqueada o cerrada ahora
  responde `403 account_blocked` sin enviar ningún código (antes una
  sesión viva podía seguir pidiendo SMS dentro de su ventana TTL). El
  gate 403 (`gateOTPChallenge`) mantiene su 403 pelado de siempre.
- El registro rechaza cuatro dominios farm observados más: `gmail10p.com`,
  `inboxes.com`, `rommiui.com` y `voewo.com` (`400 email_domain_blocked`).
### v2.235
**Cambiado**

- La validación de payouts de los corredores regionales PY/PYG, CO/COP,
  EC/USD y BR/BRL para `bank_transfer`/payouts locales ahora devuelve errores
  tipados en vez de la respuesta opaca `400 invalid_payload`.
  `invalid_beneficiary` identifica el campo exacto que debes corregir,
  `invalid_amount` cubre montos mal formados, `amount_below_minimum` devuelve
  HTTP `422`, `invalid_currency` identifica una moneda no soportada por el
  corredor e `invalid_options` identifica opciones de riel inválidas. Las
  decisiones de aceptación y rechazo no cambian.
## v2.234 · 7 versiones - 6 de noviembre de 2026
### v2.234
**Agregado**
- Polygon USDT, USDC y `USDC.e` (USDC bridged) están disponibles como
  activos separados `polygon:usdt`, `polygon:usdc` y `polygon:usdce` para
  wallets, depósitos, retiros, transferencias, saldos segregados, historial
  y vistas de saldo. Todos usan seis decimales; los contratos están en la
  guía crypto.
- Los depósitos Polygon se acreditan tras 128 confirmaciones (~4–5 minutos)
  y los retiros reconcilian de forma asíncrona por `tx_id`; el gas usa POL.
- Settlement, límites, Travel Rule, KYT y analytics valorizan USDC.e a 1:1.
**Cambiado**
- Las conversiones automáticas hacia USDC.e que no terminan quedan en
  `pending_retry`.
**No disponible en v1**
- Swaps, tarjetas, checkout/QR PoS y OTC no soportan `polygon:usdce`
  (USDC.e) en v1.
### v2.233
**Agregado**

- Las cuentas empresa pueden listar UBOs y directores invitados mientras el
  KYB está en curso, con el estado de submission y declaración.
- Se agregó una acción aislada por tenant para reenviar por email el mismo
  link hijo sin crear otro link ni verificación.
### v2.232
**Agregado**
- Las cuentas de empresa pueden administrar miembros humanos con roles
  `owner`, `operator` y `viewer` desde el portal o la API de Account. Los
  owners pueden agregar miembros, cambiar roles, bloquear o desbloquear
  logins y restablecer la contraseña de otro miembro. Estas acciones requieren
  el OTP `member_add`; los viewers siguen siendo de solo lectura.
### v2.231
**Agregado**
- Las empresas pueden leer sus propios casos KYC/KYB de terceros antes de la
  aprobación mediante endpoints de solo lectura acotados a la cuenta.
**Cambiado**
- Las solicitudes de subsanación conservan una checklist estructurada y solo
  notifican de nuevo cuando cambia el contenido solicitado.
### v2.230
**Agregado**
- El registro público ahora expone `POST /v1/auth/pow-challenge` para un
  desafío Hashcash de vida corta. Cuando se activa el modo de ataque, incluye
  el campo resuelto `pow: {challenge, suffix}` en las solicitudes de registro
  y confirmación del email. El tráfico normal sigue siendo compatible con
  clientes que lo omiten.
**Cambiado**
- Los controles antiabuso del registro ahora aplican límites de velocidad
  globales, un tope diario de OTP y un feed ampliado de dominios desechables.
**Corregido**
- Los intentos de registro con dominios bloqueados devuelven la respuesta
  documentada `400 email_domain_blocked`.
**Errores**
- El registro en modo de ataque sin una prueba de trabajo válida devuelve
  `400 pow_required`.
### v2.229
**Agregado**
- Las empresas pueden reenviar el mismo link de subsanación de sus casos
  terceros al email de la cuenta, una vez por caso al día y sin Bearer.
### v2.228
**Agregado**
- `GET /v1/me/txn-reviews` acepta `?kind=` (payout, payin,
  crypto_withdrawal, banking, crypto_deposit, banking_application,
  card_application) para seguir revisiones abiertas por flujo.
- WebPush por cuenta: `GET /v1/me/push/vapid-public-key`, suscribir/listar/
  dar de baja en `/v1/me/push/subscriptions`, y push en transiciones de
  revisión (`review_info_requested`, `review_released`,
  `review_rejected`) con deep-link y sin PII.
- El pedido de cambios en verificaciones avisa por mail al titular
  (cuenta o tercero) automáticamente, deduplicado; Remind manual
  sigue como re-envío explícito.
## v2.227 · 11 versiones - 5 de noviembre de 2026
### v2.227
**Corregido**
- Los formularios de verificación ahora rechazan contenido HTML/script en
  el servidor con un error claro, de modo que el marcado hostil ya no
  puede guardarse en las solicitudes. Sin cambios en la API.
### v2.226
**Agregado**
- El enrolamiento por teléfono acepta WhatsApp: `POST
  /v1/auth/register/2fa/sms/begin` recibe `channel` opcional (`sms` por
  defecto, `whatsapp` a pedido) y responde `400 invalid_channel` ante
  cualquier otro valor. La confirmación no depende del canal y los
  próximos inicios de sesión piden un código SMS al número verificado.
**Corregido**
- El mensaje de `invalid_phone` en transferencias y contactos ahora
  explica el formato E.164 requerido con un ejemplo concreto en vez del
  error genérico de proveedor.
### v2.225
**Corregido**
- Los links KYB con slug de país legacy alpha-3 (como `/on/usa/...`) ya no
  devuelven 404: redirigen al slug canónico preservando el invite, y los
  links nuevos siempre usan slugs canónicos. Sin cambios en la API.
### v2.224
**Agregado**
- Los payins con tarjeta pueden abrir una pre-autorización (hold) con `capture_method: "manual"`: el pagador autoriza en la página y el payin queda `pending` hasta que capturas (monto total vía `POST /v1/payins/{payinID}/captures`) o anulas (`POST /v1/payins/{payinID}/voids`, libera sin mover plata), con historial paginado en ambas rutas `GET`. Los holds no capturados se liberan solos (7 días débito, 28 crédito) con notificación.
**Cambiado**
- Captura/anulación son idempotentes por llave (`200` + `idempotency_hit` en replay, `409` en holds cerrados, `202` en conciliación — repite con la misma llave, nunca una nueva). Manual exige pago interactivo completo (sin guardadas, sin cuotas) y no requiere OTP.
### v2.223
**Agregado**
- Los payins con tarjeta de Chile aceptan `currency: "UF"`. El riel cobra el monto UF nativo (máximo dos decimales, ej. `"1.50"`) y lo convierte internamente; webhooks y recibos conservan `currency: "UF"`. UF se combina con cuotas Emisor (`months` 2–48) y también se acepta en anuncios de efectivo (`CL/UF`). La tasa `uf` (fuente OXR `CLF`) está disponible como contexto de conversión.
**Cambiado**
- Las violaciones de decimales ahora responden 422 `core_rejected` ("amount has too many decimals for this currency"): CLP sigue entero y UF acepta máximo dos decimales. UF es solo-payin — se rechaza como `settlement_asset` de checkout y no tiene saldo, swaps ni payouts.
### v2.222
**Agregado**
- Los payins con tarjeta CLP de Chile pueden solicitar cuotas Emisor con `months` entero de `2` a `48` durante `complete`. El checkout alojado muestra plazos curados según lo informado por el emisor y un pago aprobado devuelve `months` en el recibo.
**Cambiado**
- Omitir `months`, o enviarlo como `0` o `1`, significa pago único. Valores menores que `0` o mayores que `48` devuelven `400 invalid_payload` antes del claim. Se excluyen los cobros MIT con tarjeta guardada y Cuotas Comercio Beta.
### v2.221
**Cambiado**
- Los payins con tarjeta aceptan `document_type` y `document_number` opcionales en `bill_to`; Chile valida el RUT con módulo 11 y devuelve `400 invalid_payload` si es inválido. Los `complete` aprobados informan `card_saved` cuando se ofreció guardar la tarjeta y hubo consentimiento, para que el integrador indique al pagador si quedó guardada.
### v2.220
**Corregido**
- Los nombres y etiquetas de cuentas y contactos (`display_name`, `alias`
  de contacto, `label` de destino y de depósito, `label` de API keys)
  ahora rechazan contenido HTML/script en el servidor con
  `400 invalid_characters`, de modo que el marcado hostil ya no puede
  guardarse. Envía texto plano.
### v2.219
**Agregado**
- `GET /v1/cards/summary` expone `has_holder`: si la cuenta ya tiene titular
  creado, para que el asistente pida datos del emisor solo cuando falta.
  Solo lectura, acotado a la cuenta; el id interno jamás se expone.
### v2.218
**Agregado**
- Payouts Bre-B de Colombia en pesos COP enteros, con llaves de teléfono,
  alias, email y user ID, dirección y teléfono E.164 obligatorios, y
  validación exclusiva P2P.
- La confirmación de QR PIX de Brasil informa el tipo de llave escaneada y
  cuándo requiere un documento CPF/CNPJ para llaves email, teléfono o EVP.
  La tarjeta de payouts de Brasil en el portal expone TED y PIX, incluido el
  selector PIX por llave/QR.
### v2.217
**Agregado**
- `GET /v1/banking/operations` acepta `?scope=eur`: sin perfil bancario USD
  responde `200` con listas vacías (`banking_customer: none`) en vez de
  `409 no_banking_customer`, así la actividad EUR ya no falla para cuentas
  solo-EUR. Sin `scope` el comportamiento no cambia.
- `POST /v1/banking/virtual-ibans` acepta `document_no_expiry` (personas)
  y `ubo_{i}_no_expiry` (empresas): los documentos sin vencimiento (NIE
  español, IDs permanentes) ya no devuelven 422 — declara el flag y el riel
  recibe una fecha far-future, auditada en el payload. Un vencimiento
  válido del perfil o del request siempre gana al flag.
**Corregido**
- El registrante EUR ahora lee `id_expiry_date` / `id_issued_country` del
  perfil KYC nativo (antes solo claves `govId*` del proveedor), así los
  perfiles aprobados con vencimiento ya no piden la fecha de nuevo.
## v2.216 · 7 versiones - 4 de noviembre de 2026
### v2.216
**Agregado**
- Las cuentas empresa pueden configurar la marca de sus links KYC/KYB
  hosteados desde el portal, con preview, fallback cuenta → organización →
  CBPay y un pill fijo «Impulsado por CBPay» en el footer.
- Se agregaron ejemplos de `GET` y `PUT /v1/account/branding` a la guía
  KYC/KYB. Cada link congela un snapshot sanitizado de la marca al crearse.
### v2.215
**Agregado**
- Se agregó SMS como opción de segundo factor en el enrolamiento
  obligatorio del registro: `POST /v1/auth/register/2fa/sms/begin` envía
  el código y `POST /v1/auth/register/2fa/sms/confirm` verifica el
  teléfono, activa el 2FA por SMS y entrega la primera sesión. Los
  próximos inicios de sesión pedirán un código SMS, y
  `GET`/`DELETE /v1/me/sms-2fa` muestran o quitan el factor (quitarlo
  exige prueba de posesión del número).
**Cambiado**
- El enrolamiento del registro ahora ofrece app autenticadora o SMS. Los
  endpoints de enrolamiento con passkey responden `410
  passkey_not_offered`; el login con passkey y `/v1/me/passkeys` no
  cambian.
**Corregido**
- Se corrigió el mensaje de `invalid_phone` (PR #1774): ahora explica el
  formato E.164 requerido e incluye un ejemplo concreto.
### v2.214
**Agregado**
- Nuevo webhook `referral_credited`: se dispara una vez cuando un cierre de
  referidor se paga al saldo de la cuenta payout.
### v2.213
**Agregado**
- Se agregó la guía del Portal del referidor para perfil, clientes asignados,
  comisiones devengadas e informes JSON/PDF/XLSX.
- Se documentaron el acceso acotado a la cuenta, el cálculo sobre utilidad
  neta, la paginación, la localización y los reintentos de solo lectura.
### v2.212
**Cambiado**
- Los links KYC/KYB subsanables que vencen mientras su submission está en
  `changes_requested` o `more_info_required` se reabren automáticamente por 90
  días al abrirlos; los links terminales y revocados permanecen cerrados. La
  respuesta reporta `opened`, `changes_requested` y `next_step: resubmit`. Un
  backfill extendió 135 casos subsanables existentes (108 links en producción).
- Las tarjetas de revisión de UBO/directores invitados ahora permiten firmar
  inline la declaración jurada faltante sin salir de revisión. La pantalla de
  link vencido distingue el avance guardado y solicita un link nuevo. Sin
  cambios en el contrato de la API.
### v2.211
**Agregado**
- Se agregó la guía provider-agnóstica de payins con tarjeta en Chile para CLP entero, checkout alojado con 3-D Secure, reintentos idempotentes, consentimiento de tarjetas guardadas, anulaciones, reembolsos, disputas y webhooks firmados.
### v2.210
**Cambiado**
- Se agregó el resumen final del detalle de retiros crypto con estado, montos, dirección de destino, red, ID de transacción, recibo y tracking.
## v2.209 · 3 versiones - 3 de noviembre de 2026
### v2.209
**Cambiado**
- Los correos de soporte ahora incluyen badge del ticket, respuesta citada y
  deep-link al portal. Las respuestas por `Reply-To`
  `support+<token>` opaco de corta duración entran al hilo existente (tokens
  válidos por 90 días); los tokens inválidos o vencidos fallan cerrado.
- El listado de tickets acepta búsqueda `q` acotada. La
  asignación documenta administrador primario más hasta diez extras,
  notificaciones clicables y previews inline de imágenes.
### v2.208
**Cambiado**
- `PATCH /v1/me` ahora devuelve `409 verification_in_progress` cuando el
  expediente de verificación propia está abierto. Si solo existe un link
  alojado abierto, cambiar el país revoca ese link y emite gratis uno nuevo
  para el país nuevo.
### v2.207
**Cambiado**
- Los pedidos dirigidos de las revisiones transaccionales ahora exponen las
  categorías documentales solicitadas. Mientras quede un documento pendiente,
  la cuenta debe enviar su categoría; cubiertas todas, se aceptan categorías
  válidas adicionales. Los uploads dirigidos inválidos devuelven el error
  existente `400 invalid_category`.
## v2.206 · 1 versión - 2 de noviembre de 2026
### v2.206
**Cambiado**
- Checkout ahora omite del catálogo y de la cotización los corredores de pago
  deshabilitados, en vez de ofrecer una opción que después fallaría con HTTP
  `409`.
- La página hosted de checkout restaura el formulario pull/collect. Para los
  métodos wallet pull compatibles, el pagador ingresa sus datos; los campos de
  banco y OTP aparecen solo cuando el método elegido los exige.
- Las cotizaciones en COP de Colombia usan únicamente unidades enteras.
**Corregido**
- Los reintentos de materialización de checkout tienen un tope, y las
  respuestas `409` finales se muestran honestamente en vez de reintentarse como
  si la opción siguiera preparándose.
## v2.205 · 2 versiones - 1 de noviembre de 2026
### v2.205
**Cambiado**
- Las solicitudes de desafíos OTP ahora reutilizan el mismo desafío activo del miembro, acción, canal y destino, y responden `200` sin enviar otro código; los envíos frescos quedan limitados a 10 por miembro por hora (`429 too_many_attempts`, `Retry-After: 3600`). El edge ahora registra la IP real del cliente.
**Corregido**
- Reenviar una verificación tras un pedido de cambios ahora retoma siempre el mismo caso (antes un invite reabierto podía crear un duplicado vacío). Sin cambios en la API.
### v2.204
**Corregido**
- Se corrigió la documentación pública de remuneraciones y gastos a saldo para usar créditos directos de tesorería sin cuenta fondeadora de cliente.
### v2.203
**Cambiado**
- Se corrigió la documentación de remuneraciones y gastos a saldo para reflejar créditos directos de tesorería, referencias `payroll_credit:`/`org_expense_credit:`, eventos de cuenta y ausencia de cuenta fondeadora de cliente.
- El detalle de verificación sin lista explícita ahora trae `pending_documents` vacío en vez de pedir de nuevo los adjuntos; sigue `documents_gate` y los comentarios. Sin cambios en la API.
### v2.202
**Cambiado**
- Los archivos subidos en una subsanación ahora llegan a la verificación al instante y reabren la revisión al completar lo pedido. Sin cambios en la API.
### v2.201
**Cambiado**
- Pedir cambios en una verificación ahora extiende el link del invite por 90 días (reviviéndolo si acababa de vencer), para que los solicitantes siempre puedan completar la subsanación. Sin cambios en la API.
## v2.200 · 2 versions - 31 de octubre de 2026
- **Verticales de adquirencia**: las comisiones de payin con tarjeta y la respuesta pública del payin reflejan `highrisk` o `servicios7372` cuando corresponde; los productos issuing siguen sin dimensión.
### v2.199
**Agregado**
- Se agregaron `customer.document` opcional (texto plano, máx. 50) y `service_type` top-level (texto plano, máx. 120) a los payins con tarjeta para el perfil de adquirencia MDD 7372 shippeado.
- Se documentaron las automatizaciones visibles para la cuenta: acuse y datos verificados, avisos de avance, cierre automático a las 72 horas, encuesta de resolución, aviso de reasignación y opt-out por ticket controlado por el agente.
- Se documentaron los estados OCR nativos (`pending`/`running`/`completed`/`failed`), la evidencia por campo, los campos `score` y `summary`, y el comportamiento fail-closed cuando el sidecar autoalojado no está disponible.

### v2.200
**Agregado**
- Se agregó la guía del portal autenticado de liquidaciones: listado por período, detalle y descarga del PDF brandeado.
- Se documentaron los flujos de remuneraciones y gastos recurrentes en la referencia API enlazada.
- Agregada la guía de Analítica de producto: consentimiento opt-in, eventos allowlisted por bandas, identidades HMAC, replay enmascarado solo en portal, proxy first-party `/a` y endpoints de configuración.`n

## v2.198 · 2 versiones - 30 de octubre de 2026
### Documentation terminology
**Cambiado**
- Se renombraron las referencias visibles de AML a AML/CFT en las guías y descripciones de la API; las rutas, campos y operation IDs no cambiaron.

### v2.198
**Cambiado**
- Se aclaró `403 compliance_hold`: la operación quedó retenida para revisión,
  no fue procesada y no movió fondos. La respuesta ahora dirige a soporte a
  `X-Request-ID`; el portal muestra una referencia copiable con hora UTC,
  código del error y request corto.
- Se alinearon las guías de retiros crypto y payouts por QR con el mismo
  contrato: no se mueven fondos, la `idempotency_key` no se consume y la razón
  exacta de compliance no se informa.

### v2.197
**Cambiado**
- Se elevó a USD 100.000 por operación el límite del corredor de payouts
  `EC/USD` `bank_transfer`; el mínimo sigue siendo USD 1 y se mantienen
  hasta dos decimales.
- Se documentó el paso de firma de la declaración jurada para UBOs/directores
  invitados, el gate existente `409 declaration_required` y el ítem automático
  `swornDeclaration` del expediente en el flujo KYB alojado.
## v2.196 · 3 versiones - 29 de octubre de 2026
### v2.196
**Cambiado**
- Los links nativos de KYC/KYB, los links de prueba de vida y los invites relacionados de UBO/director ahora vencen por defecto en 90 días y aceptan `expires_in_days` explícito entre 1 y 90. Los reintentos conservan el vencimiento original. El simulador sigue separado: omitido significa sin expiración.

### v2.195
**Agregado**
- Soporte v2: un ticket puede iniciar con una transacción opcional y luego vincularla, cambiarla o desvincularla. Se agregan 11 categorías, `money_stuck`, prioridad automática first-match, buscador de transacciones, anti-duplicado, deduplicación SHA-256 de adjuntos, SLA visible de primera respuesta, seguimiento en tres pasos y CSAT después de resolver o cerrar.
- La submission propia de self-onboarding se puede consultar y subsanar antes
  de aprobar la cuenta en `pending_review`, `in_review`, `changes_requested`,
  `more_info_required` o `escalated`; terceros, productos y dinero conservan
  sus gates y `rejected` terminal sigue respondiendo `403`.
- Los payins QR pendientes ahora soportan un link público de pago compartible.
  `GET /v1/track-link?kind=payin&id=...` devuelve `{track_url, code}`; el
  tracker público expone el bloque `pay` visible para el pagador, con datos QR,
  conversión y expiración. El link está firmado y no es listable, y `pay` se
  omite fuera de los payins QR pendientes.

### v2.194
**Agregado**
- Las respuestas de payins QR ahora exponen la `reference` numérica pública,
  el `charge` sanitizado completo en el detalle y un `charge` liviano en los
  listados. En Brasil, `conversion.amount` es el monto exacto que debe pagar
  el cliente; también se incluyen `requested_expires_in` y `ttl_notice` si el
  riel devuelve una vida menor. Checkout vuelve a materializar automáticamente
  un QR vencido que tenía imagen.

## v2.193 · 1 versión - 28 de octubre de 2026
### v2.193
**Cambiado**
- Las solicitudes de vIBAN EUR y company wallet ahora aceptan los overrides
  opcionales `address_street`, `address_city` y `address_country`, además del
  existente `address_zip` (aliases snake_case y camelCase). El valor explícito
  sobrescribe el perfil KYC/KYB aprobado, incluso en perfiles migrados con
  dirección vacía; los valores inválidos o faltantes conservan el mismo path
  `registrant_incomplete`. `business_activity` corporativo ahora usa como
  último fallback la etiqueta de industria de la cuenta cuando no existe una
  etiqueta de actividad verificada.
## v2.192 · 4 versiones - 26 de octubre de 2026
### v2.192
**Cambiado**
- Los links KYB hosteados ahora cubren los perfiles dedicados `uk`, `es` y `vg`. Los países desconocidos usan el perfil genérico con ese ISO; `country: generic` exige `generic_country`. Las submissions KYC/KYB nativas ahora documentan los campos de identidad y empresa obligatorios completos.

### v2.191
**Agregado**
- Se agregó `GET /v1/me/search` para buscar dentro de la cuenta en operaciones, asientos de ledger y contactos guardados. Acepta IDs, montos numéricos exactos, nombres/emails, referencias parciales, hashes de transacción y claves de idempotencia; los resultados incluyen `matched_by`, `matched_value` y detalles por tipo. Nunca devuelve registros de cuenta ni datos de otras cuentas.

### v2.190
**Cambiado**
- Firmar en el Trust Center ahora deja los sobres en revisión de compliance en vez de abrir descargas: las respuestas de firma y estado traen `review_status` (`pending`/`approved`/`rejected`), `documents` lista los otorgados solo tras la liberación, y las descargas de sobres no liberados responden `409 review_pending`. Los clientes reciben email al liberarse (con la lista otorgada), al rechazarse (con el motivo) y al revocarse.
### v2.190
**Agregado**
- Se agregaron listados enriquecidos de tarjetas, resúmenes agregados y un feed de transacciones de tarjetas de toda la organización. Las lecturas soportan búsqueda libre, tarjeta física, tipo de titular, asset de gasto, cuenta, estado, fechas y paginación; el detalle expone el uso diario y mensual vigente.

### v2.189
**Corregido**
- Se corrigió el spam de emails con códigos 2FA de login: los logins seguidos reusan el código pendiente en vez de mandar un email cada vez, y los envíos se detienen tras 5 códigos sin completar en 24 horas (completar un código o restablecer la clave los reactiva). La respuesta `otp_required` no cambia.

## v2.188 · 2 versiones - 24 de octubre de 2026
### v2.188
**Agregado**
- Se agregó el flujo de tickets de soporte ligados a transacciones, cola de organización, SLA, notas internas, respuestas rápidas, CSAT y eventos firmados solo con identificadores.

### v2.187
**Agregado**
- Se agregaron payins `push` cash anunciados para 13 corredores activos país/moneda. La respuesta conserva `payer_name` y usa el note exacto de cash; la confirmación es maker-checker, el anuncio vence a las 24 horas con `payin_expired` y la solicitud maker no tiene TTL de sistema.

## v2.186 · 5 versiones - 23 de octubre de 2026
### v2.186
**Cambiado**
- Se documentó CLP como activo fiat del ledger con cero decimales:
  transferencias same-asset, hold Banking y saldo derivado por instrumento,
  settlement CLP same-currency con identidad y spreads cero, valorización por
  feed con fallback `unpriced` y gates fail-closed para swaps, conversiones,
  tarjetas, checkout/POS y `default_payin_asset`.

**Cambiado**
- Se agregó `CL/CLP/fintoc` a la documentación de cuentas adicionales de
  empresas y la segunda virtual Banking de personas. Banking recibe, retiene y
  exhibe saldo CLP derivado; los payouts CL siempre se originan en la cuenta
  root, sin barrido físico ni sweep-exempt. Banking empresa mantiene el tope de
  50 por corredor y usa idempotency keys.

### v2.185
**Cambiado**
- Tesorería para la fuente de depósitos CLP de Chile ahora muestra filas de
  movimientos liquidados con dirección crédito/débito, monto liquidado en
  unidad menor, nombre y número de cuenta de contraparte, comentario y flag de reversa
  cuando existen. El saldo mantiene `unsupported` porque no existe un endpoint
  de saldo actual.
**Agregado**
- Los checkout links ahora cotizan el QR de Brasil en BRL (para pagadores)
  y en BOB (directo). Las selecciones BRL se convierten a BOB al
  materializar con la misma tasa mid y snapshot `platform_quote` auditable
  del payin directo; la vista congelada sigue en BRL. Con dos monedas, el
  materialize envía `?currency=BRL` (o `BOB`); ambas opciones exigen el CPF
  del pagador (`payer_required`).

### v2.184
**Agregado**
- El `403 otp_required` de las acciones protegidas ahora puede traer
  `challenge_id`, `phone` (destino enmascarado) y `expires_at`: el gate
  reusa un desafío vivo o crea uno por ti. Verifica el código directo y
  reintenta con `X-OTP-Token`, saltándote el `POST /v1/otp/challenges`
  explícito (sigue disponible como respaldo).

### v2.183
**Cambiado**
- `GET /v1/payouts/banks` acepta el parámetro de consulta solo para display
  `include_variants` (`true`, `1` o `yes`) para incluir catálogos de variantes
  internas del riel. El catálogo predeterminado queda primero y gana códigos
  duplicados; omite el flag para conservar la respuesta histórica. Los
  selectores de creación deben seguir usando el catálogo predeterminado.
- Se aclara que el titular de una cuenta dedicada `CL/CLP/fintoc` es la
  empresa dueña del CPF usado para la cuenta, no el pagador ni el usuario
  final.

### v2.182
**Agregado**
- Las respuestas de lista y detalle de payins ahora exponen el código de
  catálogo opcional top-level `payer_bank` para cobros collect VE/VES y cargos
  checkout completados mediante pull. El código proviene del collect persistido;
  resuelve su nombre visible con `GET /v1/payouts/banks`. Se omite sin snapshot
  válido.

## v2.181 · 6 versiones - 22 de octubre de 2026
### v2.181
**Corregido**
- Los payins QR de Brasil impagos ahora se cierran solos: cuando el riel
  cancela el QR, el payin pendiente pasa a `expired` con un objeto `failure`
  visible y emite `payin_expired`, en vez de quedar en `pending`.

### v2.180
**Agregado**
- Los payins QR de Brasil aceptan ahora BRL como entrada recomendada además de
  BOB directo. BRL se convierte con tasa mid sin spread, se redondea half-up a
  centavos y devuelve `bob_charged` junto con `platform_quote`; el replay
  conserva la cotización original.

### v2.179
**Cambiado**
- Los payins anunciados `bank_transfer` ahora fallan rápidamente con el código
  reutilizado `amount_below_minimum` cuando el monto no cubre la comisión fija
  de la cuenta a su tasa vigente. Los abonos matcheados bajo ese mínimo terminan
  en `failed` con un objeto `failure` visible; los no matcheados quedan
  `unassigned` para ruteo manual. No hay reintento fútil ni webhook nuevo.
- Se aclaró el contrato de `expires_in` para payins QR: el servidor selecciona
  el riel, el máximo efectivo es 86.399 segundos en el riel legacy o 604.800
  segundos en el riel QR de 7 días, y los valores sobre el máximo seleccionado se
  recortan en vez de rechazarse.

### v2.178
**Corregido**
- Los payouts automáticos US/USD por wire ahora completan el alta del
  beneficiario bancario con el routing number y el account type requeridos.
  Si el banco rechaza un payout, `GET /v1/payouts/{payout_id}` y
  `payout_status_changed` ahora exponen el `status_message` accionable, para
  que los integradores distingan una revisión de compliance de campos
  faltantes sin reintentar a ciegas.

### v2.177
**Agregado**
- El enrolamiento 2FA obligatorio ahora aplica a registros, miembros invitados y cuentas OAuth nuevas: la confirmación del email devuelve `pending_2fa_enrollment` con token de 30 minutos y exige TOTP o passkey antes de la primera sesión.
- Login, refresh y handoff siguen bloqueados hasta completar el factor.
**Cambiado**
- Los payins QR de Brasil están denominados en BOB. La respuesta documenta la
  conversión BRL que ve el pagador (`conversion.amount`,
  `conversion.currency`, `conversion.rate`) y el `expires_at` entregado por
  el riel; el CPF y los contactos opcionales no cambian.
- Se agregó la guía de Business Accounts `CL`/`CLP`/`fintoc` para cuentas
  virtuales reutilizables, datos del titular, abonos y payouts en pesos
  enteros. El checkout `fintoc` y `bank_transfer` siguen separados.

### v2.176
**Corregido**
- Los payouts `EC/USD` con `bank_transfer` ahora validan el rango de USD
  1–10.000 y los campos requeridos del beneficiario antes de crear o debitar.
  Fuera del rango responden `amount_below_minimum` o
  `amount_above_maximum`; un beneficiario incompleto responde
  `invalid_beneficiary` con el campo exacto.

**Cambiado**
- Se agregó orientación de tiempos, agnóstica a proveedores, para retiros y payouts
  Banking de EE. UU. por ACH, Fedwire/wire y SWIFT: aproximadamente 24 a 48
  horas hábiles para ACH, mismo día hábil (hasta 24 horas) para Fedwire/wire y
  24 a 48 horas hábiles para SWIFT, que puede extenderse según el banco
  receptor. No cambió el contrato de la API.

**Agregado**
- **Subsanación KYC/KYB:** se documenta el 409
  `self_verification_in_progress`, el reuso del link vigente y la
  resubmisión en el mismo expediente. El detalle nativo expone
  `pending_documents`, `documents_received` y
  `changes_requested_comments`; al completar lo pedido vuelve a
  `pending_review`.
- El onboarding de empresas incorpora el cuestionario Wolfsberg CBDDQ v1.4,
  borrador local, preguntas condicionales, PDF brandeado y adjunto con
  categoría `wolfsberg`.
- Los payins QR de Brasil ahora documentan `method: "qr"` con `BR`/`BRL` y
  exigen el CPF del pagador en `payer_document`. Se incluyen teléfono y email
  opcionales, confirmación webhook-first, conciliación tardía segura,
  expiración y replay idempotente.
## v2.175 · 6 versiones - 20 de octubre de 2026
### v2.175
**Cambiado**
- **Breaking:** la sala NDA del Trust Center ahora exige cuenta CBPay con KYC/KYB aprobado. `POST /v1/trust/nda-requests` requiere sesión de miembro logueado (las API keys no piden ni firman); los campos de identidad deben coincidir con la cuenta verificada. Nuevos endpoints de miembro: listar/leer mis solicitudes, firma en portal con rúbrica, descargas por solicitud y PDFs de revisión/firmado. El flujo anónimo con token quedó cerrado para sobres nuevos; los accesos firmados existentes se revocaron.
### v2.174
**Agregado**
- La sala NDA del Trust Center ahora sirve 31 documentos: entraron 7 certificados de proveedores (Sophos ISO 27001, TX-RAMP Cloud/MDR, tarjetas NIST/CIS/PCI; Cloudflare ISO 27001). Todo PDF vendor ahora se solicita bajo NDA desde el Trust Center.
### v2.173
**Agregado**
- La sala NDA del Trust Center ahora sirve 24 documentos: entraron 10 reportes PCI DSS/SAQ-A y escaneos ASV (Aperia, septiembre 2026). La solicitud acepta `document_ids` opcional (omitido = todos; vacío explícito se rechaza); descargas, estado y email de completitud respetan la selección.
- La firma captura rúbrica dibujada o escrita, impresa en el NDA firmado y adjunta al email de completitud. El PDF brandeado pre-firma se ve y descarga desde la página (`GET /v1/trust/nda/sign/{token}/review.pdf`, copia firmada en `.../signed.pdf`).
### v2.172
**Corregido**
- Las lecturas de verificaciones migradas ahora devuelven los datos del caso vivo
  con `status: migrated`, trazas de migración y `migrated_to`; las escrituras
  sobre el ID congelado responden `409 superseded` con el ID vivo.

### v2.171
**Cambiado**
- Las subidas de documentos de verificación (`POST /v1/kyc|kyb/submissions/{id}/documents/upload`) ahora limitan el archivo a 15 MiB (+64 KiB de overhead del envelope), igualando el tope del core; el mensaje de `file_too_large` dice "file exceeds 15 MiB". Las subidas se stremean por el proxy sin cargar el archivo en memoria.

**Agregado**
- El número de compañía del KYB británico ahora se valida por forma y se normaliza en el formulario de empresa (formato Companies House de 8 caracteres, ej. `12345678`, `SC123456`).

**Corregido**
- Las firmas tipeadas rechazan `typed_name` sobre 120 caracteres con `422 invalid_signer` (mismo tope que `signer_name`).
- Re-firmar una declaración con distinto modo de firma (drawn vs typed) ahora crea una versión nueva en vez de devolver la anterior; el modo es parte del hash del documento firmado.

### v2.170
**Cambiado**
- La sala NDA del Trust Center ahora tiene 14 documentos: los registros FINTRAC y PSP de Canadá pasaron a ser totalmente públicos (descarga directa en el sitio) y 7 reportes de auditoría de proveedores (Sophos C5, SOC 2, PCI AOC, riesgo healthcare; Cloudflare C5, SOC 2, PCI AOC) entraron a la sala. Guía: [Trust Center y sala NDA](https://docs.cbpayapp.com/es/guides/trust-center-nda).

## v2.169 · 3 versiones - 19 de octubre de 2026
### v2.169
**Cambiado**
- Todos los números de dinero ahora se muestran en formato americano (miles con coma, decimales con punto: `1,234,567.89`) en el portal, comprobantes, trackers y cartola, para fiat y crypto en todos los países. Los valores de API, CSV y XLSX no cambian (formato máquina, sin separadores de miles).

**Agregado**
- Se agregó el Trust Center y la sala NDA agnósticos de proveedores: metadatos públicos, solicitudes idempotentes, firma tokenizada por correo, descargas restringidas por cinco años, consulta de estado y códigos accionables. Ver [Trust Center y sala NDA](https://docs.cbpayapp.com/es/guides/trust-center-nda).

### v2.168
**Agregado**
- Se agregó el endpoint de solo lectura
  `GET /v1/payouts/ar-alias/resolve` para aliases bancarios argentinos.
  Resuelve el alias, confirma el titular verificado y luego crea el payout
  normal con `account_number` igual al alias original, más el `tax_id` y
  nombre opcional devueltos; el dispatch vuelve a resolverlo y registra
  `destination_alias`. Las
  consultas tienen un límite de 10 por minuto y devuelven errores estables de
  validación, verificación, inexistencia, límite y disponibilidad temporal.

### v2.167
**Corregido**
- Los movimientos de cuentas de depósito banking aceptan límites de fecha `from`/`to` opcionales; omitir ambos lista todos los movimientos disponibles con paginación. Los formatos o rangos inválidos siguen respondiendo `400 invalid_range`.

## v2.166 · 4 versiones - 16 de octubre de 2026
### v2.166
**Agregado**
- Los payouts US/USD `ach`, `wire` y `swift` ahora exigen un valor explícito del catálogo de propósito, con `purpose_detail` solo para `Other`; wire también exige `beneficiary.account_type`. Se agregan errores accionables pre-débito y se documenta la eliminación incompatible del default al crear.
- Los pagos de gastos aceptan el propósito al pagar y las exportaciones de gastos soportan XLSX auditado y brandeado por organización, con los mismos filtros del listado.
**Corregido**
- Las fallas conocidas de beneficiario, monto, mínimo, país y propósito ya no salen como `invalid_payload` opaco: usan códigos estables y mensajes con el campo.
### v2.165
**Cambiado**
- La detección de payins `BO/BOB/bank_transfer` ahora es push-first: las
  notificaciones de transferencia confirman los abonos al llegar, con el
  sondeo de extractos como respaldo idempotente. `GET /v1/payins/methods`
  reporta `delivery: "push+polling"` en este corredor. No cambió ningún
  endpoint, campo, error ni webhook — las integraciones siguen recibiendo
  el mismo evento `payin_credited`.
### v2.164
**Cambiado**
- Las lecturas de vIBAN y wallets de empresa ahora conservan un `last_error`
  accionable y agnóstico del proveedor cuando existe de forma segura una causa
  upstream de autorización. No cambian el status HTTP, el código, la forma de
  la respuesta ni las reglas de reintento y reconciliación.
### v2.163
**Agregado**
- Multi-banking empresa para cuentas de depósito BO/BOB, MX/MXN y AR/ARS,
  con labels, tope blando de 50 por corredor, lecturas exactas de saldo y
  movimientos, e intents banking para KYC/KYB de terceros.
- Selección explícita de `source_instrument_id` para payouts y confirmaciones
  QR BO/BOB, con errores fail-closed de ownership y ambigüedad.
**Cambiado**
- Las CVU empresa AR pueden diferir el alias; las lecturas operativas quedan
  bloqueadas con `alias_pending` hasta definirlo.
## v2.162 · 1 versión - 14 de octubre de 2026
### v2.162
**Cambiado**
- Los swaps BTC de USD 1.000 o más ahora usan un price guard antes de
  ejecutar. Una divergencia responde `422 guard_diverged`; si el mercado no
  está disponible, la operación sigue con alerta y conserva las protecciones
  del precio de ejecución.
- Se documentó el guard y su error en la guía y el catálogo de errores. Las
  conversiones internas de checkout/payin y los flujos OTC quedan fuera.
## v2.161 · 2 versiones - 13 de octubre de 2026
### v2.161
**Cambiado**
- Se agregó la recuperación de contraseña de members iniciada por el admin:
  `POST /v1/auth/password/reset-link` canjea un link de un solo uso de 60
  minutos, verifica el email, limpia el registro pendiente y revoca todas las
  sesiones. El trigger admin devuelve `link_sent` con el portal configurado y
  conserva el fallback honesto `code_sent` cuando no lo está.
- El registro ahora devuelve `pending_verification` sin sesión; confirma el email con `POST /v1/auth/register/confirm`. Se documentaron también los límites por cuenta de login y recuperación.

## v2.160 ? 1 version - 12 de octubre de 2026
### v2.160
**Agregado**
- Nuevos corredores públicos provider-agnostic para PY/PYG, CO/COP y EC/USD:
  payouts bancarios y payins hosted o wallet; COP es entero y se documentan
  los campos de identidad del pagador.
- Las descargas PDF de sobres aceptan `?lang=es|en`; el detalle expone `available_langs`, las contrapartidas se renderizan desde el snapshot congelado sin hash aparte, el ingl?s exige counsel y se documentan filenames seg?n idioma y errores fail-closed de storage.
## v2.159 · 2 versiones - 10 de octubre de 2026
### v2.159
**Agregado**
- La confirmación de recepción de payins manuales EC/USD push `bank_transfer` ahora es maker-checker de dos pasos: `POST /v1/payins/{payinID}/confirm-received` abre una solicitud pendiente sin acreditar, `POST /v1/payins/{payinID}/confirm-approve` la aprueba (god distinto del maker) y acredita, y `POST /v1/payins/{payinID}/confirm-cancel` la descarta; nuevos códigos `confirm_request_conflict` y `confirm_account_mismatch` (HTTP 409).
### v2.158
**Agregado**

- `POST /v1/otp/challenges` acepta el campo opcional `channel` (`sms`, `whatsapp`, `email` o `totp`). Si se omite, el servidor lo resuelve desde tu preferencia OTP, el default de la organización o SMS. La respuesta devuelve el `channel` resuelto más el destino enmascarado en `phone` (email enmascara la dirección; TOTP devuelve el literal `authenticator_app`).
- La creación del challenge ahora puede responder `400 invalid_channel` para valores desconocidos y `403 channel_locked_by_org` cuando el canal explícito es más débil que el piso de la org para la acción (el piso solo eleva el canal, nunca lo baja). Elegir `channel` explícito además desactiva el fallback automático a otro canal.
## v2.157 · 1 versión - 7 de octubre de 2026
### v2.157
**Agregado**

- Se agregó soporte para payouts manuales `EC/USD/bank_transfer`. Los payouts elegibles nacen en `processing` con `status_code=manual_dispatch`; el operador confirma la liquidación bancaria mediante `POST /v1/org/treasury/manual-payouts/{payoutID}/confirm-manual-paid`, enviando `bank_reference`, `paid_amount`, `reason` e `idempotency_key`. El monto pagado debe coincidir exactamente y el replay con la misma clave es seguro.
- Se agregó soporte para payins anunciados `EC/USD/bank_transfer`. Operaciones puede confirmar la recepción mediante `POST /v1/payins/{payinID}/confirm-received`, enviando la referencia bancaria y el monto recibido; solo se confirman payins anunciados pendientes elegibles y un replay equivalente devuelve `idempotency_hit: true`.
## v2.156 · 3 versiones - 5 de octubre de 2026
### v2.156
**Agregado**

- Se agregó protección provider-agnostic ante rechazos recientes del destino: un rechazo bancario devuelve `422 destination_recently_rejected` antes de crear o debitar; un reintento deliberado usa una clave nueva y `options.destination_retry_ack`.

- Verificación pública de contratos: `GET /verify/contracts/{code}` devuelve una declaración de autenticidad firmada para un contrato marco de Grupo CB (JSON por defecto, página HTML humana con `Accept: text/html`). Sin credenciales; los códigos inválidos responden un 404 genérico; limitado por IP. Ver `/es/guides/contract-agreement`.
- El JSON del sobre del contrato (detalle de cuenta y de org) ahora expone `verify_code`: el código público impreso en el bloque de verificación del PDF final (QR + caption con el hash corto del documento).
### v2.154
**Agregado**

- Nuevo hub de Fondeo: una guía para cada cuenta de fondeo por moneda (ARS, BOB, MXN, EUR), con la separación fondeo-vs-banking, creación y lectura.
**Cambiado**

- Contenido de depósito de cuentas virtuales BO fusionado al hub de Fondeo; la sección de payouts BOB se movió a la guía de payouts. Removidas las guías standalone de BO y de company-wallets; los redirects apuntan a los nuevos hogares. Solo docs: ningún cambio de comportamiento en la API.
## v2.153 · 1 versión - 4 de octubre de 2026
### v2.153
**Cambiado**

- Reestructurada la guía Banking alrededor de los dos tipos de destino fiat local: cuentas de fondeo (purpose `fondeo`, conversión automática a tu saldo principal) versus cuentas Banking (purpose `banking`, que conservan saldos BOB, MXN y ARS para payouts), seguida de una sección por moneda (USD, EUR, BOB, MXN, ARS) con enlaces a payins, payouts, SEPA, vIBANs y las vistas de cuenta. USD se documenta en todas partes como el saldo principal, cambiable cuando quieras con `PUT /v1/settlement`. Solo docs: ningún cambio de comportamiento en la API.
- Corregidas guías y specs contra el comportamiento implementado: el estado de cuenta solo se pide con el parámetro `format` (sin header `Accept`); una conversión fallida conserva los fondos en el asset recibido; los cobros con tarjeta aprobados se liquidan en USD; y el tope de sesiones de tarjeta abiertas es 10.000. Solo docs: ningún cambio de comportamiento en la API.
## v2.152 · 3 versiones - 3 de octubre de 2026
### v2.152
**Cambiado**

- Reescritura del modelo de dinero y guías relacionadas en torno a USD como moneda principal: las cuentas nuevas liquidan en USD, las legacy conservan USDT, y los diez assets del ledger (USD, USDT, USDC, BTC, GOLD, SILVER, PLATINUM, BOB, MXN, ARS) se listan en orden canónico con sus decimales reales. Transfers, payins, checkout, refunds, swaps, cartola, fondeo banking, analytics y el FAQ describen ahora el comportamiento que implementa la API. Solo documentación: sin cambios de comportamiento de la API.
- Toda la temática euro consolidada en una sola sección Banking EUR: IBAN virtuales de fondeo (`funding_usdt`) y de banca (`banking_eur`), cómo solicitarlos y leerlos, solicitudes de terceros, el saldo `BANK_EUR`, envío y recepción SEPA, errores y FAQ. La página de payouts SEPA y la sección de saldo de company-wallets ahora apuntan a esa fuente única en vez de repetirla. Solo documentación: sin cambios de comportamiento de la API.
### v2.151
**Agregado**

- Índice de errores público ampliado con handoffs de ambiente
  (`invalid_handoff`, `handoff_replayed`), 2FA y passkeys
  (`channel_locked_by_org`, `passkey_exists`, `totp_already_enrolled`) y
  documentos de checkout/payouts (`materializing`, `invalid_file_name`,
  `unsupported_media_type`), cada uno con su status HTTP y solución.
  Solo documentación: sin cambios de comportamiento de la API.
### v2.150
**Agregado**

- Se agregaron firmas manuscritas del cliente a los sobres contractuales. El
  endpoint de firma acepta el PNG Base64 requerido `signature_png`, con prefijo
  opcional `data:image/png;base64,`, y devuelve `422 invalid_signature_image`
  para imágenes inválidas o en blanco y para incumplimientos de tamaño,
  dimensiones o píxeles con tinta. Las firmas válidas se incrustan en el
  bloque Cliente del PDF final; el detalle del sobre solo expone el booleano
  `has_client_signature` y los sobres legacy conservan su render textual.
## v2.149 · 6 versiones - 2 de octubre de 2026
### v2.149
**Agregado**

- Se incorporó la plantilla `v13.4` del Contrato Marco Grupo CB al flujo de
  contratos de cuenta. La versión en español es la vigente; la versión en
  inglés sigue como draft pendiente de revisión externa.
- El detalle del contrato expone `template_version` congelado y los `events`
  append-only del ciclo de vida. Firmar falla cerrado con
  `422 contract_template_superseded` si el sobre nació con una plantilla
  anterior; se debe anular y emitir un sobre nuevo, no firmarlo.

**Cambiado**

- El contrato legal en español elimina Colombia, agrega la fila PIX, documenta
  la latencia p95/p99 del acuse de recepción de instrucciones vía API y fija el
  corte diario en `00:00 UTC` para el día siguiente.

### v2.148
**Cambiado**

- Los payouts por transferencia bancaria CL/CLP ahora rechazan los montos no
  enteros con HTTP `400`, código `invalid_amount` y el mensaje
  `amount must be a whole number of CLP (this currency has no minor unit)`
  antes de cualquier débito, retención, recurso payout o despacho. Los montos
  enteros como `30000` y `30000.00` siguen siendo aceptados. Esto reemplaza el
  resultado anterior `core_rejected` / `invalid payload` posterior al débito
  para este caso de validación.

### v2.147
**Agregado**

- Se agregaron actualizaciones del banking intent para submissions KYC/KYB
  administradas por la organización.
- Se agregaron los errores públicos `unsupported_document_type` e
  `invalid_document_file` para cargas de documentos bancarios.
### v2.146
**Agregado**

- Se agregó idempotencia opcional para payins QR: la misma clave con un payload
  equivalente repite el cobro original con `idempotency_hit: true`, mientras
  que un payload distinto devuelve `409 idempotency_conflict`.
- Se documentaron `400 invalid_idempotency_key`, la precedencia entre body y
  header, y la consulta del estado vivo al repetir un cobro.

### v2.145
**Agregado**

- Se agregó la vista del Contrato Marco para empresas verificadas en el portal:
  las listas de sobres usan la colección existente `items` y el detalle expone
  la colección append-only `events`, con el nombre de cada evento en `event`.
- El email de notificación del sobre ahora incluye el botón **Ir a firmar** y
  el enlace del portal en texto plano `/contracts/{envelopeID}`; el PDF
  prefirmado sigue adjunto.

**Cambiado**

- Se rediseñaron los PDFs contractuales con branding de la organización,
  portada de página completa, badge de estado y pies de página.
- El Contrato Marco Grupo CB ahora usa la plantilla `v13.3`. El cuerpo ya no
  presenta una tabla plana de precios fijos; el Anexo A apunta al Programa de
  Comisiones vigente del Cliente y agrupa las entradas aplicables con labels
  localizados como Pagos fiat, Compliance, Tarjetas, Banking, Wallets y Otros.
- No cambiaron las rutas API, llaves de respuesta, códigos de error ni tipos
  de webhook.

### v2.144
**Cambiado**

- Se actualizó el Contrato Marco Grupo CB a la plantilla `v13.2`. La emisión
  org-admin falla cerrado con `422 contract_unfillable` y un array `missing`
  cuando falta cobertura de precios efectiva; el snapshot visible para la
  cuenta y el apéndice de precios del PDF omiten los spreads internos, mientras
  que la vista org-admin conserva el snapshot completo. Al completar la
  ceremonia del cliente también se registra automáticamente el hito
  `contract_signed`.
## v2.143 · 1 versión - 1 de octubre de 2026
### v2.143
**Agregado**

- Se agregó la ceremonia del Contrato Marco Grupo CB para cuentas empresa
  verificadas: lista/detalle/PDF/firma de sobres, sesión humana, consentimiento,
  OTP de un solo uso en `X-OTP-Token`, evento
  `contract_envelope_completed` y errores accionables.
## v2.142 · 3 versiones - 30 de septiembre de 2026
### v2.142
**Agregado**

- Se agregó metadata del instrumento de depósito dedicado (`instrument_id` e
  `instrument`) en las respuestas de lista/detalle de payins, el filtro de
  listado `instrument_id` y los webhooks `payin_credited`. Los nuevos pushes
  acreditados también pueden exponer la identidad `payer` reportada por el
  banco; los campos ausentes se mantienen honestamente omitidos. La identidad
  de una cuenta dedicada pasa por el flujo de screening existente y puede
  quedar en revisión.

### v2.141
**Agregado**

- Se documentó el `bank_alias` argentino elegido por el usuario y obligatorio
  al crear cuentas AR/ARS en la plataforma, la ruta de rename
  `PUT /v1/payins/deposit-accounts/bank-alias`, su formato y
  el `422 alias_taken` accionable, además del alias de perfil derivado del
  nombre verificado.

### v2.140
**Agregado**

- Se documentaron `direct` y `batched` como variantes de despacho con scope de
  organización para el corredor `CL/CLP/bank_transfer` en el schema público de
  variantes. `direct` sigue siendo el default efectivo cuando no existe una
  fila de selector; `batched` queda sujeto al gate global de ambiente.

## v2.139 · 3 versiones - 29 de septiembre de 2026

### v2.139

**Cambiado**

- Se documentó que un payin QR de Bolivia pagado puede exponer la identidad del pagador reportada por el banco en `GET /v1/payins/{payinID}` mediante `payer_source: bank_event` y los campos opcionales de `payer`. No se agregaron endpoints, códigos de error ni webhooks.

### v2.138

**Agregado**

- Los payouts ARS y USD aceptan un alias bancario en
  `beneficiary.account_number`; la plataforma lo resuelve antes de despachar
  y mantiene USD solo para CBU.
- Las respuestas de cuentas de depósito AR/ARS pueden incluir el campo
  opcional `details.bank_alias` junto al CVU de 22 dígitos.

### v2.137

**Cambiado**

- La documentación de emisión de tarjetas ahora incluye los overrides
  opcionales `cardholder.first_name` y `cardholder.last_name` para el nombre
  impreso. Si se omiten, los completa el perfil KYC/KYB aprobado; los valores
  explícitos ganan y su longitud UTF-8 combinada está limitada a 22 bytes.

## v2.136 · 4 versions - 28 de septiembre de 2026

### v2.136

**Cambiado**

- Se actualizó el esquema público de configuración de comisiones para incluir
  `banking_monthly` y eliminar el valor obsoleto `compliance_transaction`.
  El detalle del pricing de organizaciones sigue en la API privada de admin.
- El modelo de pricing admin ahora cobra `banking_return` tras la conciliación
  exitosa, con idempotencia por operación.

No se agregó ningún endpoint público, código de error ni migración.
### v2.135

**Agregado**

- Se aclaró que las operaciones de Client Journey pertenecen a la
  documentación privada de administradores de organizaciones; esta versión
  pública no agrega endpoints ni flujos para cuentas.
### v2.134

**Corregido**

- Los payouts SEPA y los retiros EUR Banking ahora debitan desde el vIBAN
  seleccionado del cliente; la cuenta de tesorería ya no se usa como origen.
### v2.133

**Agregado**

- Banking EUR ahora usa el flujo directo de vIBAN. Las cuentas pueden solicitar
  un vIBAN `banking_eur` sin crear primero un customer Banking genérico.
- El onboarding genérico de Banking es solo para USD; enviar `currency: "EUR"`
  devuelve `banking_eur_requires_viban` y dirige al integrador a Operar EUR.

## v2.132 · 1 versión - 27 de septiembre de 2026

### v2.132

**Cambiado**

- Las cuentas nuevas son USD-principal: `settlement_asset` y
  `payin_settlement_asset` usan `USD` por defecto. Las cuentas legacy con una
  configuración explícita en `USDT` no cambian y las operaciones en vuelo no
  se vuelven a cotizar.
- Se agregó `USD` a las superficies de settlement, payin, swap, checkout/POS
  y tarjetas donde el campo lo acepta. Los montos USD del ledger usan dos
  decimales y los swaps USD↔USDT usan paridad 1:1.
- Las respuestas de controversias distinguen el activo retenido de sus
  equivalentes normalizados mediante `hold_asset`, `disputed`, `held`,
  `disputed_usdt` y `held_usdt`.

Todos los cambios de la API de CBPay y de esta documentación, del más
reciente al más antiguo. Los cambios que rompen compatibilidad se anuncian
con anticipación y quedan marcados como **Breaking**.

## v2.131 · 2 versiones - 26 de septiembre de 2026

### v2.131

**Agregado**

- Se documentaron los errores de validación de payouts argentinos
  `invalid_cuit` e `invalid_cbu` (HTTP 400). Envía un CUIT/CUIL de 11 dígitos
  en `beneficiary.tax_id` y un CBU/CVU de 22 dígitos en
  `beneficiary.account_number`; para USD se exige CBU. Consulta los
  [errores de payouts](https://docs.cbpayapp.com/es/errors).

### v2.130

**Cambiado**

- Los retiros EUR Banking por SEPA ahora aceptan los campos estructurados de
  nivel superior `beneficiary_type`, `beneficiary_given_name`,
  `beneficiary_first_surname`, `beneficiary_middle_name` opcional y
  `beneficiary_name` para empresas. La plataforma los reenvía como parte del
  request de la operación para resolver la identidad del beneficiario antes
  del despacho; los demás rieles bancarios pueden omitirlos.

## v2.129 · 1 versión - 25 de septiembre de 2026

### v2.129

**Agregado**

- Los destinos de depósito ahora exponen `purpose`: `fondeo` (por defecto,
  convierte el fiat a USDT) o `banking` (conserva el fiat local para payouts).
  Banking se limita a BO/BOB, MX/MXN y AR/ARS `bank_transfer`; los valores
  inválidos devuelven `invalid_purpose`.

## v2.128 · 4 versions - 24 de septiembre de 2026

### v2.128

**Cambiado**

- Los payouts fiat en BOB, MXN y ARS ahora pueden debitar el saldo fiat local
  de la misma moneda. El settlement de la misma moneda usa tasa `1` y spread
  cero. El settlement cross-fiat responde `pricing_unavailable` y los montos
  con más de dos decimales fiat responden `invalid_amount`. `GET /v1/rates`
  marca estos assets con `same_currency_only: true`.

### v2.127

**Cambiado**

- Se documentaron los errores públicos de límites money-out: `amount_below_minimum`, `amount_above_maximum` y `velocity_limit_exceeded`. La organización configura estos controles; sin límites no hay restricciones nuevas.

### v2.126

**Agregado**

- Se agregaron retenciones de payins en fiat local por cuenta para BOB, MXN y ARS, con payloads conscientes del activo.

### v2.125

**Agregado**

- Se agregaron BOB, MXN y ARS como activos fiat del ledger con dos decimales. Balances, history y analytics los exponen; las transferencias del mismo asset siguen soportadas y swaps, tarjetas, checkout y POS mantienen sus rechazos explícitos de v1.

## v2.124 · 3 versiones - 23 de septiembre de 2026

### v2.124

**Cambiado**

- Las organizaciones ahora pueden habilitar, mediante su operador de
  plataforma, un nuevo riel interno de cobros QR BOB. El request público
  `POST /v1/payins`, la respuesta opaca `charge` y el webhook existente
  `payin_received` no cambian; la disponibilidad se controla por
  organización y el integrador no selecciona el riel.

### v2.123

**Cambiado**

- Se aclaró que este follow-up del OTC Desk es exclusivo para administradores
  de organización. No cambió ninguna guía pública de integración, contrato de
  endpoint ni comportamiento de webhook para clientes; la guía pública OTC
  Desk queda **N/A**.

### v2.122

**Agregado**

- Se agregó en la referencia API el callback del OTC Desk de Telegram
  (`POST /v1/public/telegram/otc-desk/{orgID}/webhook`). Lo llama Telegram;
  no es un webhook de integración para clientes y el Desk no emite un evento
  webhook nuevo.

## v2.121 · 3 versions - 22 de septiembre de 2026

### v2.121

**Cambiado**

- Corregida la puerta de origen SEPA: los payouts de clientes requieren un
  IBAN virtual `funding_usdt` asignado y activo, mientras los retiros EUR
  Banking usan `banking_eur`.
- Documentadas la selección determinista, la identidad ordenante server-side
  desde el registrant del vIBAN, el fallback de perfil legacy y los resultados
  `funding_account_unavailable` / `registrant_incomplete`.
### v2.120

**Cambiado**

- La documentación de tasas payin ahora expone `payin_rate_source` (`lot` o
  `spot`) y el `rate_source` opcional en create/detail de payin. El inventario
  FIFO USDT se consume al acreditar; un faltante cae a spot sin cambiar el
  crédito cotizado.

### v2.119

**Cambiado**

- Los payouts SEPA Instant ahora exigen un IBAN virtual `funding_usdt`
  asignado y activo para cuentas cliente. Usa el parámetro opcional
  `source_virtual_iban_id` cuando existan varias cuentas EUR activas; la
  identidad ordenante sale del registrant del vIBAN elegido.
- Se documentan los resultados `funding_account_required`,
  `ambiguous_source_viban` y `funding_account_unavailable`.

## v2.118 · 2 versiones - 21 de septiembre de 2026

### v2.118

**Cambiado**

- **Flujo deposit-first en el portal**: En `/payins/new`, Bolivia (`BO`) y
  México (`MX`) ahora muestran siempre la cuenta de depósito dedicada, igual
  que Mis cuentas. Si no existe un instrumento dedicado, el portal muestra
  un estado vacío honesto con instrucciones para crear la cuenta o completar
  la verificación; ya no ofrece las opciones de pagador de una transferencia
  anunciada para estos corredores. Las rutas y los shapes de la API no
  cambian, y los integradores todavía pueden usar el `POST /v1/payins`
  anunciado.
### v2.117

**Cambiado**

- La guía de payouts bancarios US/USD ahora exige un documento de respaldo en
  **PDF** para los flujos `ach`, `wire` y `swift`. La acción de liberación
  manual es exclusiva del operador y no forma parte de la API pública del
  integrador; la creación y el ciclo existente de estados/webhooks no cambian.

## v2.116 · 1 versión - 20 de septiembre de 2026

### v2.116

**Cambiado**

- Se aclaró el contenido de los packs de evidencia de disputas generados por
  la organización: incluyen detalles de la operación de tarjeta para payins
  `card`, destinos de gastos FIFO e identidad KYB/KYC verificada completa del
  comercio; el pagador permanece enmascarado y se excluyen payloads crudos/
  campos adyacentes al PAN.

## v2.115 · 6 versiones - 19 de septiembre de 2026

### v2.115

**Cambiado**

- **Etiquetas y orientación de Mis cuentas**: la pestaña Fiat ahora se llama
  **Fiat a Crypto**; conserva el slug `?tab=fiat`. Las pestañas Crypto, Fiat a
  Crypto y Banking ahora incluyen intros breves y una línea que indica que las
  cuentas receptoras son únicas de la cuenta y no compartidas. Cuando un icono
  representa una red, TRON y Ethereum usan sus iconos de red en vez del icono
  del activo. No cambian las rutas ni los shapes de la API.
### v2.114

**Cambiado**

- **Recuperación de verificación controlada por administrador**:
  `POST /v1/me/verification/link` ahora responde `403 account_blocked` si un
  administrador desactivó o cerró la cuenta, y
  `403 verification_rejected_requires_admin` si un administrador rechazó su
  KYC/KYB. El titular debe contactar al administrador para restaurar la
  cuenta o reabrir la verificación; las cuentas que aún esperan verificación
  (`none` o `pending`) no se ven afectadas, y las cuentas approved siguen
  respondiendo `409 already_verified`.
### v2.113

**Cambiado**

- La guía de payout QR ahora documenta el contrato sincronizado de dos pasos:
  lectura sin débito, confirmación idempotente, `settlement_asset` opcional y
  reconciliación por el payout existente cuando el estado queda transitorio.

### v2.112

**Cambiado**

- **Operaciones de disputas solo con payins acreditados**: la apertura
  individual y la vinculación manual de filas importadas ahora responden
  `409 payin_not_credited` si el payin no está `credited`; no se crea una
  retención. Batch e importación reportan la condición por ítem o fila.

### v2.111

**Agregado**

- Los administradores de la organización pueden previsualizar y confirmar la
  apertura de disputas desde una lista pegada de identificadores de payin. El
  flujo resuelve coincidencias exactas, muestra ambigüedades antes de retener,
  abre solo payins acreditados y devuelve resultados idempotentes por ítem.

### v2.110

**Agregado**

- Se agregó el panel de fraude y disputas: rutas de cuenta de solo lectura,
  operaciones org-admin, retenciones preventivas, cierres maker-checker,
  importación de planillas, packs inmutables y `dispute_status_changed`.
- Se agregaron analytics `disputes`, saldo `disputed` y cartola `disputes[]`.
  El worker de deadlines avisa T-7/T-3/expired sin mover dinero al vencer.

## v2.109 · 8 versiones - 18 de septiembre de 2026

### v2.109

**Cambiado**

- **Mis cuentas F2**: la página `/accounts` ahora usa selectores visuales para
  Crypto (moneda → red), Fiat (país → ficha de datos para transferir) y
  Banking (país → cuenta). Las cuentas Banking de Estados Unidos se agrupan
  en subpestañas ACH, Wire y SWIFT.
- El hero de la cuenta muestra foto/nombre del titular cuando están
  disponibles, el alias y el QR de la cuenta. Las fichas Crypto y Banking
  pueden mostrar un QR con el símbolo de branding de la organización; las
  fichas Fiat no tienen QR por diseño.
- Las fichas Fiat exponen titular, banco, NIT mercantil de BO y número
  receptor cuando la API los devuelve, con copia por campo y **Copiar todo**.
  La pestaña y el destino se pueden enlazar mediante `?tab=&sel=`.

**API**

- Las respuestas de cuentas de depósito agregan los campos opcionales
  `alias`, `merchant_nit` y `bank_name`. Solo aparecen cuando los entrega el
  riel receptor; el cliente no debe inferir valores faltantes.

### v2.108

**Agregado**

- Las integraciones de cuenta agregan `GET /v1/integration-status` y exigen
  KYB aprobado para empresas o grant vigente para personas. Se documentan la
  sesión humana y el OTP correspondiente.
- Registro, creación OAuth con email verificado y cambio de email documentan
  la política global `email_domain_blocked`.

### v2.107

**Agregado**

- Las respuestas de payouts, `payout_status_changed`, CSV y comprobantes
  ahora exponen `uetr` e `imad` como campos aditivos cuando están disponibles.
- La guía de payouts explica su relación con la confirmación bancaria y el
  tracker público de transacciones.

### v2.106

**Cambiado**

- **Navegación de Mis cuentas**: el hero CBPAY ahora lleva a tres pestañas con
  deep-link: **Crypto** para wallets de depósito, **Fiat** para MX/CLABE,
  BO/BOB e instrumentos EUR de fondeo, y **Banking** para cuentas bancarias
  USD/EUR, vIBANes Banking y wallets de empresa. La pestaña seleccionada se
  refleja mediante `?tab=`.

### v2.105
**Agregado**

- **Mis cuentas**: el portal ahora tiene una página única `/accounts` para
  el QR y alias de la cuenta, destinos receptores locales, cuentas Banking
  USD, vIBANes y wallets de empresa EUR, y wallets crypto de depósito. Cada
  sección conserva las acciones existentes de QR, copiar y compartir, y
  muestra estados vacíos o pendientes honestos.

**Cambiado**

- La etiqueta **Mis wallets** del portal ahora es **Wallets**. Los IDs,
  direcciones, activos y el comportamiento de solo recepción no cambian.
- Los destinos de depósito MX/CLABE y BO/BOB se provisionan solo después de
  aprobar el KYC/KYB de la cuenta. Las rutas y shapes de respuesta existentes
  no cambian.

### v2.104
**Cambiado**

- **Datos del emisor en la emisión de tarjetas**: `POST /v1/cards` ahora valida
  códigos de catálogo para `occupation` en personas, `place_of_work` y
  `salary_usd` no negativo; códigos de catálogo para `kind_of_business` en
  empresas; y `occupation`, `place_of_work`, `salary_usd` más `pep` explícito
  para personas designadas. El PEP del titular de cuenta se deriva del
  screening AML, y el contacto, la representación legal y las URLs
  documentales de empresa pueden completarse desde KYB. Los catálogos de
  ocupaciones y actividades económicas aceptan búsqueda `?q=`.

**Errores**

- Se documentan `422 issuer_data_incomplete`, `422 screening_required` y
  `422 cardholder_name_too_long`; este último aplica cuando el nombre y
  apellido impresos de una persona superan juntos 22 caracteres.
### v2.103

**Cambiado**

- **Seguridad de la verificación self-service**: las solicitudes nuevas de links KYC/KYB exigen un TOTP confirmado o un passkey registrado. Los links abiertos se re-sirven antes del gate y la automatización con API key sigue exenta. Un TOTP enrolado también fuerza el flujo OTP normal del login aunque la organización no haya activado OTP para `login`.

**Errores**

- Se agregó `403 verification_requires_2fa` con los pasos de enrolamiento de TOTP o passkeys.
### v2.102

**Cambiado**

- **Transferencias bancarias CLP en Chile** ahora pueden despacharse en
  ventanas agrupadas breves de aproximadamente cinco minutos. La respuesta
  de `POST /v1/payouts` sigue siendo `202` con
  `status: "processing"`, y cada payout conserva su propio webhook
  `payout_status_changed` y estado final.

## v2.101 · 8 versiones - 17 de septiembre de 2026

### v2.101

**Cambiado**

- **Cambio incompatible en la cartola cliente**: `GET /v1/reports/statement` ya no devuelve el ledger crudo `movements`, `assets[].movements` ni `summary.counts.movements`. Las descargas PDF/XLSX del cliente ya no incluyen la sección ni la hoja Movimientos. La cuadratura se hace por secciones de producto y `balance_after`; el org-admin conserva la cartola completa y `GET /v1/movements` sigue siendo la vía de auditoría profunda. Los cargos ahora incluyen su `asset`, `period.timezone` informa la zona IANA de la organización y los nombres de hojas XLSX siguen `lang`.

### v2.100

**Agregado**

- Las cuentas de depósito BOB están disponibles mediante `BO/BOB/bank_transfer`.

**Cambiado**

- Las cuentas persona reciben un destino por corredor. Las empresas pueden crear destinos adicionales con un `idempotency_key` distinto; repetir la misma clave es idempotente.
- La provisión comienza solo después de aprobar KYC/KYB. Los campos de presentación de la cuenta receptora son opcionales y no se infieren; las transferencias AR/ARS usan el `bank_alias` elegido por el caller y el ruteo de recepción permanece separado del ruteo de payouts.

### v2.99

**Cambiado**

- Los uploads de reviews de operaciones de la cuenta aceptan el query param
  opcional cerrado `category` y pueden recibir evidencia adicional después de
  un `request-info` previo mientras la review siga en `in_review`. Cada upload
  queda visible y reinicia la primera aprobación del maker-checker; las
  categorías desconocidas responden `400 invalid_category`. Los emails de
  request-info enlazan directamente a `/reviews/{reviewID}` cuando existe la
  base del portal.

### v2.98

**Agregado**
- Wallets EUR de empresa para negocios verificados: reserva durable, lecturas de cuenta y org-admin, saldo en vivo y operaciones por fecha.
- Rutas core de reserva/estado/wallet/statement y catálogo OTC Europa `EU`/`EUR`/`sepa`.

**Cambiado**
- El saldo del vIBAN Banking EUR ahora devuelve `received_total`, no un `available` inventado por IBAN; las empresas pueden crear más IBANes y las personas mantienen el límite por propósito.
- Los gastos de organización aceptan EUR y tesorería muestra la fuente operativa EUR.

**Errores**
- Se documentan `wallet_not_ready`, `wallet_reservation_failed`, `wallet_reservation_status_failed`, `wallet_read_failed`, `wallet_statement_failed` y `virtual_iban_limit_reached`.

### v2.97

**Cambiado**

- **Guardas de settlement para metales**: las referencias de ejecución de
  XPT/PLATINUM ahora usan una segunda referencia pública independiente cuando
  está disponible. Una divergencia superior al 2% deja la cotización fuera de
  settlement; si la referencia secundaria no está disponible, la guardia
  existente de frescura de la referencia sigue activa. Las rutas y los shapes de la API
  no cambian.
- **Frescura de tasas más veraz**: los timestamps de las tasas respaldadas por
  la referencia ahora reflejan el payload de origen, y los payloads con más de siete
  días de antigüedad se rechazan antes de publicarse.
- **Defaults de tarjetas para metales**: el colchón y el haircut degradado por
  defecto de SILVER son 3%; BTC se mantiene en 5%, GOLD en 2% y PLATINUM en
  2%. Los overrides por organización siguen disponibles.

### v2.96

**Cambiado**

- **SEPA Instant simplificado a un corredor Europa**: `sepa` ahora usa la
  única fila de enrutamiento `EU`/`EUR`. El país real del beneficiario sale del
  IBAN; los IBAN GB fallan rápido con HTTP 400 antes del despacho. Configura
  el pricing del payout con `country: "EU"`.

### v2.95

**Added**
- Se agreg? cobertura regional de Brasil: payouts BRL provider-agnostic con `pix` y `bank_transfer`, m?s payins hosted `BR/BRL/pix` con m?nimo de 1 BRL y nombre/documento del pagador obligatorios.
- Se documentaron montos BRL con dos decimales, formatos de llave PIX, campos TED y el selector neutro de riel por organizaci?n.

- **Activos ledger de plata y platino**: las cuentas ahora admiten `SILVER` y `PLATINUM` como saldos de metales finos en gramos, con seis decimales, junto a USDT, USDC, BTC y GOLD. Las superficies existentes de swaps, settlement, gasto con tarjetas, checkout, cartola y analytics reflejan el vocabulario ampliado. `asset_prices` informa XAG/XPT por onza troy y SILVER/PLATINUM por gramo. No se agrega ningún endpoint ni riel on-chain de metales.

### v2.94

**Cambiado**

- **Cobros C2P en Venezuela**: `VE/VES/c2p` está disponible mediante los
  endpoints collect existentes. El pagador entrega la `claveDinamica`
  generada por su banco en `otp`; no llames a
  `/v1/payins/collect/otp` para C2P. Los shapes de request y respuesta no
  cambian. `debito_inmediato` sigue sin estar disponible.

### v2.93

**Cambiado**

- **Emisión digital durante el corte temporal de físicas**:
  `POST /v1/cards` ahora devuelve `400 physical_temporarily_unavailable`
  para solicitudes nuevas con `physical: true`. Las tarjetas físicas ya
  emitidas siguen operativas. En cuentas persona, `409 card_limit_reached`
  significa que la cuenta ya tiene una tarjeta viva o una solicitud abierta.

## v2.92 · 4 versiones - 16 de septiembre de 2026

### v2.92

**Cambiado**

- **Validación de beneficiarios y descripción SEPA Instant**: la descripción
  SEPA se pliega al charset del proveedor, rechaza caracteres no admitidos con
  `400 invalid_payload` y queda limitada a 140 runas en el wire. Los nombres
  aplican el mapa europeo documentado y las personas deben tener nombre y
  apellido; los monónimos no se pueden pagar en V1.

### v2.91

**Agregado**

- **Payouts SEPA Instant en EUR**: el método `sepa` queda disponible en el
  catálogo de payouts para 35 países (AT, BE, BG, HR, CY, CZ, DK, EE, FI, FR,
  DE, GR, HU, IE, IT, LV, LT, LU, MT, NL, PL, PT, RO, SK, SI, ES, SE, IS, LI,
  NO, CH, MC, SM, AD y VA). El request exige un IBAN SEPA válido y
  `beneficiary_type`; el BIC es opcional. Reino Unido queda fuera de V1.
  El método es solo EUR y reutiliza el webhook `payout_status_changed`.

### v2.90

**Cambiado**

- **Vigencia mínima del checkout con tarjeta**: ahora la materialización de
  tarjeta acepta links de checkout con al menos 5 minutos restantes. Si queda
  menos tiempo, responde `422 checkout_expiring_soon` e indica pedir un link
  nuevo, en vez de fallar después con una validación genérica de la sesión.

### v2.89

**Cambiado**

- **Origen de la cotización ejecutable de payout**: cada país de
  `GET /v1/rates` ahora incluye `rate_source` junto a `rate`. `lot` significa
  que la punta de payout usa el lote FIFO abierto más antiguo; `spot` indica
  que usa spot. `payin_rate` sigue basado en spot y el `lot_quote` opcional por
  monto permanece sin cambios e indicativo.

## v2.88 · 3 versiones - 15 de septiembre de 2026

### v2.88

**Agregado**

- **Anuncios de organización**: las suscripciones webhook de cuenta pueden
  recibir el nuevo evento account-scoped `admin_announcement`, con el payload
  localizado de texto plano `{broadcast_id, subject, body}`.

### v2.87

**Agregado**

- **Origen de tasa FIFO**: las respuestas de payout pueden exponer
  `rate_source`, y `GET /v1/rates?currency=&amount=` puede devolver un
  `lot_quote` indicativo que muestra si usa lotes, spot o una mezcla.

### v2.86

**Corregido**

- **Los fallos de autenticación 3DS devuelven `failed_attempt`**: cuando el
  banco rechaza la autenticación, la sesión responde `failed_attempt` con
  `failure_code: authentication_failed` (antes: 500 genérico). La página
  hosted muestra el mensaje amable con los intentos restantes.

## v2.85 · 5 versiones - 14 de septiembre de 2026

### v2.85

**Cambiado**

- **Clasificación de fallos en tarjetas hosted**: las páginas de pago con
  tarjeta ahora exponen el enum estable `failure_code` (`declined`,
  `authentication_failed`, `provider_unavailable`, `invalid_data`,
  `card_unavailable`, `expired`, `needs_review`, `unknown`) y lo traducen
  para el pagador en EN/ES/ZH. El `failure_reason` histórico sigue
  compatible; los resultados ambiguos `needs_review` no deben reintentarse
  con un pago nuevo.

### v2.84

**Agregado**

- **Filtros en listados de payouts y payins**: los listados de payouts aceptan
  `method` y `search`; los listados de payins aceptan `method`, `kind`,
  `refund_status` y `search`.

### v2.83

**Cambiado**

- **Filtro por ciclo de vida en la página pública de status**: los corredores
  desactivados por controles administrativos del operador ya no aparecen en
  las filas ni en el historial de incidentes, ni afectan el estado general.
  Los corredores habilitados que están caídos siguen visibles.
- **Las señales KYC/KYB severas pasan a revisión humana**: el motor de decisión automática ya no emite `rejected` ante sanciones AML severas (incluidas partes KYB), países prohibidos o señales explícitas de fraude/rechazo del proveedor. Conserva los códigos originales en `auto_decision_reasons`; un `rejected` cerrado por el proveedor sigue siendo autoritativo.
- **Detalle del estado de verificación propia**: `GET /v1/me/verification` ahora expone dentro de `submission` los campos opcionales `pending_documents`, `changes_requested_comments`, `documents_received` y `documents_gate`.

### v2.82

**Breaking**

- **Identidad aprobada requerida para crear payins con la cuenta autenticada**:
  las cuentas persona deben tener KYC aprobado y las cuentas empresa KYB
  aprobado antes de crear payins o usar collect desde la cuenta. `POST
  /v1/payins` (QR, card, checkout, bank_transfer y fintoc), OTP/collect,
  creación de cuentas de depósito dedicadas, cobros con tarjeta guardada y
  suscripciones ahora responden `403 verification_required` hasta la
  aprobación. Los links públicos existentes, abonos pasivos ya recibidos,
  asignación operativa de org-admin e instrumentos de depósito creados por el
  sistema siguen disponibles.

**Changed**

- Las solicitudes de vIBAN de cuenta documentan los overrides opcionales de documento e incorporación (snake_case y camelCase), el autofill KYC/KYB y la respuesta `registrant_incomplete` (422).

### v2.81

**Cambiado**

- **Plazo de liquidación de payins con tarjeta**: `payin_card` ahora acepta
  `0` o múltiplos de `24` horas. Los valores positivos representan días hábiles
  de EE. UU. en la zona horaria de la organización, excluyendo feriados
  federales. Por ejemplo, `48` programa la liquidación dos días hábiles
  después; `27` se rechaza con `400 invalid_settlement_hours`. Los valores
  `settle_at` existentes y las configuraciones legadas no múltiplo conservan
  su comportamiento de horas calendario. La regla es independiente del
  proveedor.

## v2.80 · 3 versiones - 13 de septiembre de 2026

### v2.80
**Agregado**

- **Razón de emparejamiento para checkout expirado**: los payins recibidos
  contra un checkout expirado permanecen visibles como `unassigned` con
  `match_reason=checkout_link_expired`; el espejo del pago se cierra en vez
  de quedar en un estado de error que se reintenta indefinidamente.

### v2.79
**Cambiado**

- **Eventos de seguridad de miembros**: las entregas con alcance de cuenta
  redactan `ip` y `user_agent`; las vistas administrativas de alcance
  organizacional conservan el `user_agent` forense y los campos de procedencia
  del actor.
- **Documentación de la firma V2 de webhooks**: la guía ahora documenta
  `X-Webhook-Signature-V2`, que firma
  `timestamp.event_type.event_id.raw_body` con HMAC-SHA256 junto a la firma
  V1 heredada `timestamp.raw_body`. V1 sigue siendo válida y se continúa
  enviando.

### v2.78

**Cambiado**

- **Los fallos de screening antes del débito quedan explícitos**: un payout
  que falla durante el screening del beneficiario antes de completar el camino
  de débito puede terminar `failed` con `predebit_failure: true` y
  `funds_debited: false`. La respuesta y el payload `payout_status_changed`
  omiten `receipt_url`; es distinto de un fallo posterior al débito, cuyo
  débito exacto se reembolsa.
- **Las revisiones de estado del payout son durables**: el payout existente
  puede emitir `compliance_dispatch_pending`, `compliance_dispatching` y
  `core_unreachable` mientras sigue `pending`, con `funds_debited: true`.
  Conserva la misma clave de idempotencia y deduplica cada entrega por su
  event ID.
- **La disponibilidad del comprobante queda explícita para payouts
  pre-débito**: `GET /v1/payouts/{payoutID}/receipt` responde
  `409 receipt_not_available` mientras el screening técnico espera o después
  de un fallo de screening antes del débito; en esos estados no existe un
  comprobante financiero.
- **Las confirmaciones de payins con tarjeta vuelven a completar normalmente**:
  las notificaciones terminales `payin_charge_status_changed` ahora cierran
  correctamente el payin con tarjeta asociado, para que los pagos confirmados
  sigan el flujo normal de acreditación.
- **Los payins anunciados vencidos emiten `payin_expired` de forma confiable**:
  el procesamiento de expiración ahora maneja anuncios que todavía no tienen
  una cuenta asociada, permitiendo que las integraciones cierren cobros
  impagos sin depender del polling.

## v2.77 · 3 versions - 12 de septiembre de 2026

### v2.77

**Cambiado**

- **Las transiciones de compliance del payout son durables y explícitas**:
  después de que el screening técnico devuelve `process`, el mismo payout puede
  seguir en `pending` con `compliance_dispatch_pending`,
  `compliance_dispatching` o `core_unreachable` mientras
  `funds_debited: true`. Antes de aprobar el screening,
  `funds_debited` sigue en `false`; conserva la misma clave de idempotencia y
  espera `payout_status_changed` en vez de crear otro payout.

### v2.76

**Cambiado**

- **Cola de screening técnico de payouts**: cuando el screening del
  beneficiario está temporalmente no disponible pero la cola sí está
  disponible, `POST /v1/payouts` devuelve `202` con `status: pending`,
  `status_code: compliance_pending`, `compliance_pending: true` y
  `funds_debited: false`. Mientras espera no hay hold, asiento en el ledger,
  despacho al core ni `receipt_url`. El replay con la misma idempotency key
  devuelve el mismo payout. `process` continúa el flujo normal, un `hold`
  válido entra al firewall y `rejected` termina el payout encolado como
  `failed` sin débito.

### v2.75

**Cambiado**

- **Los webhooks de estado de payout** ahora incluyen el
  `status_message` opcional junto a `status` y `status_code`. El valor está
  normalizado y depurado, puede venir vacío si no hay detalle adicional y
  nunca expone la identidad de un proveedor upstream.

## v2.74 · 1 versión - 11 de septiembre de 2026

### v2.74

**Cambiado**

- **Holds de compliance en collect y checkout hosted** ahora ocurren antes del
  cargo al pagador. Aprobar solo libera la review; reintenta el mismo request
  de collect con el mismo contexto de idempotencia. Un timeout/5xx ambiguo
  queda pending para reconciliación por webhook y jamás se reenvía
  automáticamente. Se agrega el conflicto `checkout_not_pending` y se
  documenta el screening separado del pagador solo documental
  (`document_value`/`idNumber`, no `name`).
- **El screening transaccional distingue ahora las categorías AML reconocidas
  de los candidatos fuzzy**: una categoría reconocida sigue siendo accionable
  con `target=true` o `target=false`. Cuando `target=false` y la categoría AML
  no es reconocida, el resultado no es accionable y no genera un hold falso ni
  un error. Las respuestas legacy sin `target`, al igual que las respuestas
  incompletas o malformadas, mantienen el comportamiento fail-closed.

## v2.73 · 1 versión - 10 de septiembre de 2026

### v2.73

**Agregado**

- **vIBAN EUR**: las cuentas pueden solicitar un vIBAN durable de
  `funding_usdt` o `banking_eur` con idempotencia, aprobación manual, consulta
  de estado, listado con fechas y ownership. Los ingresos terminales entran
  ahora al camino financiero según el propósito.
- **Returns y recalls**: `returned`, `recalled` y `reversed` se reconcilian de
  forma idempotente. Los chargebacks/refunds de fondeo y los reverse entries
  de Banking EUR son append-only; un completion posterior no resucita una
  operación devuelta.

## v2.72 · 1 versión - 9 de septiembre de 2026

### v2.72

- **Contrato de recovery**: se agregaron la ruta durable de estado de
  idempotencia del core y la reconciliación org-ops para claims ambiguos de
  cuentas de depósito. El recovery es fail-closed con
  `deposit_account_not_recoverable`, `idempotency_conflict` y fence de lease.
  La adopción del platform-admin es una acción separada de último recurso, no
  un replay idempotente; usa la reconciliación para repetir un fence core
  verificado.

**Cambiado**

- **Múltiples CLABEs para empresas**: las cuentas empresa pueden
  crear múltiples destinos `MX`/`MXN`/`bank_transfer`. Cada destino
  sigue ligado a la misma cuenta y acredita por instrumento de

  destino. La creación empresa exige una clave de idempotencia: una
  clave nueva responde `201`, un replay completado responde `200` con

destino. La creación es idempotente: una clave nueva responde
  `201`, un replay completado responde `200` con
  `idempotency_hit: true` y un replay en vuelo puede responder
  `409 idempotency_conflict`. Las cuentas persona y los corredores
  legados conservan un destino por corredor; el listado ahora es
  paginado.

**Cuentas virtuales de depósito BOB**: el catálogo de payins documenta el
  flujo `BO/BOB/bank_transfer` con cuenta receptora dedicada, creación/listado,
  conciliación por polling, `payin_credited`, errores y el contrato
  provider-agnostic del payout BOB.

## v2.71 · 3 versiones - 6 de septiembre de 2026

### v2.71

**Cambiado**

- **La cobertura del buró en fraude e identidad ahora es explícita**: un
  informe puede quedar listo con `THIN_FILE` cuando no hay evidencia del buró,
  incluido el caso explícito sin fuente. El PDF declara la frescura de la
  fuente (`live` o `unavailable`) y la cantidad de registros. Las fallas de
  transporte, autenticación, storage, contrato inválido y `sources_failed` no
  vacío siguen fallando cerrado por el recovery/reembolso existente.

### v2.70

**Agregado**

- **Semántica final de recuperación bancaria**: documentados `400 idempotency_key_mismatch`, `401`/`403` del proveedor sin terminalizar, validación de titularidad por `ProviderID`, replay completado sin proveedor, locks estables y la clave del body público/plataforma que no se reenvía.

- **Informes de fraude e identidad**: `POST/GET /v1/qscore/fraud/reports`, detail y PDF autenticados, cuatro propósitos cerrados, cobro idempotente con reembolso ante falla, webhook firmado `risk_fraud_score_ready`, email best-effort y verificación pública `/verify/qscore-fraud/{code}`.
- **Qscore Index**: snapshots trimestrales públicos y autenticados en `/v1/qscore/index` y `/v1/qscore/index/account`, con filtros de país/industria y buckets anónimos de al menos cinco sujetos.

### v2.69

**Agregado**

- **Tu `idempotency_key` vuelve en los webhooks**. Los webhooks de cuenta
  de las operaciones de dinero que creaste con una clave de idempotencia
  ahora la traen de vuelta como `idempotency_key` en el payload —
  concilia la notificación contra tu propia referencia sin un GET extra.
  Eventos cubiertos: `payout_status_changed`, `payin_credited`,
  `payin_settlement_scheduled`, `payin_expired`, `payin_refunded`,
  `crypto_withdrawal_status_changed` y `wallet_send_status_changed`. El
  campo es opcional: se omite cuando la operación se creó sin clave, y las
  claves internas de la plataforma jamás se exponen. `transfer_received`
  no la lleva. El recurso payin también la devuelve en
  `GET /v1/payins/{id}`. Ver
  [webhooks](https://docs.cbpayapp.com/es/webhooks#tu-idempotency-key-vuelve-en-el-payload) e
  [idempotencia](https://docs.cbpayapp.com/es/concepts/idempotency).

## v2.68 - 4 de septiembre de 2026

### v2.68

**Breaking**

- **El cobro pull de Venezuela (`c2p` / `debito_inmediato`) ya no está
  disponible**. Crear un cobro pull en el corredor VE/VES ahora responde
  que el corredor no está soportado, y la cotización del checkout ya no
  lista ninguna opción `collect: true`. Los endpoints de collect se
  mantienen en la API marcados como deprecated. Los pagos salientes a
  Venezuela (`pago_movil`, `bank_transfer`) no cambian — y `pago_movil`
  sigue exigiendo `beneficiary.name` (sin cambios desde v2.66). Ver
  [payins](https://docs.cbpayapp.com/es/guides/payins) y [checkout](https://docs.cbpayapp.com/es/guides/checkout).

## v2.67 · 2 versiones - 3 de septiembre de 2026

### v2.67

**Corregido**

- **Los cobros de checkout y POS pagados con tarjeta ahora siguen la demora
  de settlement de tarjeta**. Cuando tu fee `payin_card` configura
  `settlement_hours` sobre cero, un link de checkout hosted o un cobro POS
  pagado **con tarjeta** se comporta igual que un payin directo con tarjeta:
  se confirma `credited` y cierra como pagado al instante, pero el **saldo**
  cae al llegar `settle_at` (`settlement_pending: true` hasta entonces, con
  liberación anticipada por un org-admin). Antes esos cobros pagaban el fee
  de tarjeta pero se acreditaban de inmediato. Los cobros por QR, crypto,
  app CBPay o fintoc siguen acreditándose al instante. No cambió ningún
  shape de API ni de webhook. Detalle en
  [comisiones — settlement de payins con tarjeta](https://docs.cbpayapp.com/es/concepts/fees#settlement-de-payins-con-tarjeta).

### v2.66

**Cambiado**

- **Los payouts de Venezuela `pago_movil` ahora exigen `beneficiary.name`**.
  El rail exige el nombre + primer apellido del beneficiario (tal como en la
  cédula) — un solo token es rechazado. La [guía de payouts](https://docs.cbpayapp.com/es/guides/payouts-overview)
  y los ejemplos de la referencia API ahora listan `name` primero entre los
  campos requeridos. Venezuela `bank_transfer` ya documentaba `name`; sin
  cambios ahí.

## v2.65 - 2 de septiembre de 2026

### v2.65

**Corregido**

- **Payouts Venezuela: el motivo de fallo del rail (`ERR-XXX`) ahora llega al
  `GET` aunque el payout ya haya nacido `failed`**. Cuando un payout
  `pago_movil` / `bank_transfer` de VE se marca `failed` de forma síncrona al
  crearlo y el rail informa después el motivo por webhook, la plataforma lo
  persiste: el `GET` del payout muestra `status_code` / `status_message` con
  el código `ERR-XXX` real (antes el webhook se descartaba al encontrar el
  payout ya `failed`). Es un enrich de metadata: no hay segundo refund ni
  cambio de estado.

## v2.64 - 21 de agosto de 2026

### v2.64

**Agregado**

- **Pruebas de firma — firma de mensajes con wallets (EIP-191 / TIP-191).** Prueba el control de una wallet con una firma criptográfica sobre un sobre estructurado anti-phishing (dominio, propósito, cuenta, nonce y una ventana de validez de 10 minutos — nunca un mensaje libre). Dos flujos: firma server-side de una **wallet segregada** con `POST /v1/segregated-wallets/{walletID}/signatures` (con gate de OTP para sesiones de miembro) y **vinculación de wallet externa** (MetaMask, TronLink) por challenge firmado con `POST /v1/wallet-links/challenges` + `POST /v1/wallet-links/verify`. Guía: [Pruebas de firma](https://docs.cbpayapp.com/es/guides/signature-proofs).
- **Gestión de proofs.** `GET /v1/signature-proofs` (paginado, filtros `from`/`to`/`status`/`purpose`), `GET /v1/signature-proofs/{proofID}` y `POST /v1/signature-proofs/{proofID}/revoke`. Las wallets vinculadas se listan con `GET /v1/wallet-links` y se revocan con `DELETE /v1/wallet-links/{linkID}`.
- **Verificación pública.** Cada proof lleva un `proof_code` y una `verify_url`; cualquiera puede verificarlo sin autenticación en `GET /v1/public/signature-proofs/{code}` — estado, ventana de validez, red, dirección y (cuando está firmado) la firma y el hash del mensaje.
- **Webhooks `wallet_signature_created` y `wallet_linked`.** Se emiten al crear un proof y al vincular una wallet externa. Referencia: [Webhooks](https://docs.cbpayapp.com/es/webhooks).
- **Email de seguridad en cada firma server-side.** El titular de la cuenta recibe un email brandeado con la wallet, la red, el propósito y la fecha de cada firma.

## v2.63 - 20 de agosto de 2026

### v2.63

**Corregido**

- **El mensaje de `verifications_unavailable` ya no afirma que se reembolsó una comisión.** Un 503 de verificación de identidad no implica reembolso: el endpoint de documentos de verificación nunca cobra comisión y el onboarding propio no tiene fee. El copy ahora solo pide reintentar más tarde. Referencia: [Errores](https://docs.cbpayapp.com/es/errors) y la [guía KYC](https://docs.cbpayapp.com/es/guides/kyc).

## v2.62 - 19 de agosto de 2026

### v2.62

**Cambiado**

- **El estado/región de facturación ahora es obligatorio en la página hospedada de tarjetas cuando el país de facturación lo exige.** Los países cuyas subdivisiones ISO 3166-2 son obligatorias para capturar el cobro (p. ej. Estados Unidos, Canadá, Brasil) ahora muestran al pagador un campo **Estado / Región** requerido alimentado por el catálogo de subdivisiones; el valor viaja como `administrative_area` de la dirección de facturación. En los países sin subdivisiones obligatorias el campo sigue opcional. Guía: [Pagos con tarjeta](https://docs.cbpayapp.com/es/guides/payins).
- **Los cargos con tarjeta guardada (MIT) validan la dirección de facturación antes de despachar el cobro.** Una tarjeta guardada con dirección completa sigue operando sin cambios. Si la tarjeta guardada no tiene una dirección utilizable en archivo, el cobro se rechaza con `422 core_rejected` y un mensaje que pide al pagador guardar la tarjeta de nuevo con `save_card: true` — sin mover plata. Guía: [Tarjetas guardadas y suscripciones](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions).

**Corregido**

- **Las transacciones con tarjeta autorizadas pero nunca capturadas por falta del estado/región de facturación ya no pueden ocurrir.** La dirección de facturación se valida por adelantado — en la página hospedada para el pagador y antes del despacho en los cargos con tarjeta guardada — y los nombres de subdivisión se normalizan al código ISO 3166-2 que el riel exige (p. ej. "California" → `CA`).

## v2.61 - 17 de agosto de 2026

### v2.61

**Agregado**

- **Locale de cuenta `en` / `es` / `zh`.** `GET /v1/me` ahora devuelve `locale`. `PATCH /v1/me` con `{ "locale": "en" | "es" | "zh" }` lo persiste; el string vacío guarda inglés; cualquier otro valor no vacío responde `400 invalid_locale` (`"locale must be en, es or zh"`). Las cuentas nuevas eligen locale al nacer (body, luego `Accept-Language`, luego el `default_locale` de la org, luego inglés). Guía: [Idioma y locale](https://docs.cbpayapp.com/es/guides/locale).

**Cambiado**

- **Las superficies humanas default a inglés.** Páginas hospedadas (checkout, tracker público, comprobantes, status, sello Qscore, informe de verificación), PDF de comprobantes/cartola y **encabezados** CSV resuelven `en` salvo que un `?lang=` / `?locale=` válido, el perfil de la cuenta, el default de la org o `Accept-Language` digan otra cosa. Un locale de query inválido se ignora (nunca `400`). El JSON de la API y los webhooks siguen en inglés.
- **Cookie del pagador `cbpay_pay_locale`** (30 días, `Secure`, `SameSite=Lax`) en páginas públicas; no traduce el JSON.
- **Las cuentas existentes se quedan en español.** Un paso one-shot de deploy estampa `locale=es` en las cuentas que no tenían locale para que los clientes hispanohablantes vivos no pasen a inglés. Las cuentas nuevas siguen naciendo en inglés.

## v2.60 - 12 de agosto de 2026

### v2.60

**Cambiado**

- **US ACH, wire y SWIFT devuelven `bank_reference` de inmediato.** El create queda `processing` y ya trae la referencia CBF con la que el beneficiario (y tu) cruzan el pago con el banco. El payout completa cuando el banco confirma — escucha `payout_status_changed`. En el resto de corredores `bank_reference` sigue vacio hasta que el rail lo reporta.

## v2.59 - 11 de agosto de 2026

### v2.59

**Cambiado**

- **Payouts USD por rail bancario: el beneficiario puede vivir en cualquier
  país** ([guía de payouts](https://docs.cbpayapp.com/es/guides/payouts-overview)): en transferencias `ach`,
  `wire` y `swift` el `country_code` del beneficiario ya no está fijo en
  `US` — por ejemplo, un ACH a una cuenta de banco de EE. UU. para alguien
  que vive en Alemania. El banco receptor sigue en EE. UU. para
  `ach`/`wire` (`bank_country: "US"` — los rails domésticos no pagan a
  bancos del exterior); para `swift` el banco puede estar en cualquier
  país. `state` se exige solo cuando el beneficiario vive en EE. UU. Las
  jurisdicciones del Anexo B (CU/IR/KP/SY) siguen bloqueadas tanto para el
  beneficiario como para el país del banco.
- **Documento de respaldo obligatorio en toda transferencia USD por rail
  bancario**: los payouts USD por `ach`, `wire` y `swift` siempre exigen un
  documento de respaldo (factura/recibo) subido primero con
  `POST /v1/payouts/documents`, sin importar el país del beneficiario —
  antes el requisito dependía del país. Si falta el documento, la API
  responde `400 supporting_document_required`.

## v2.58 · 3 versiones - 10 de agosto de 2026

### v2.58

**Cambiado**

- **Los payins con tarjeta con liquidación diferida se confirman `credited`
  de inmediato**
  ([comisiones](https://docs.cbpayapp.com/es/concepts/fees#settlement-de-payins-con-tarjeta)):
  con `settlement_hours > 0`, un cobro con tarjeta pagado ahora pasa a
  `status: credited` **al momento del pago** — el webhook `payin_credited`
  se emite de inmediato y un link de checkout pagado con tarjeta cierra como
  pagado. Lo que espera es solo el **saldo**: cae en tu ledger al llegar
  `settle_at` (el worker de liquidación corre cada minuto) o antes si un
  org-admin lo libera manualmente. Antes el payin quedaba `pending` y
  `payin_credited` recién se emitía al liquidarse.
- **Campos nuevos del payin**: mientras el saldo está programado, las
  respuestas de create/GET/lista llevan `settle_at` (RFC 3339) y
  `settlement_pending: true`; cuando el saldo cae, llevan `settled_at` en su
  lugar.
- **Payload de `payin_settlement_scheduled`**: el webhook ahora reporta
  `status: "credited"` (antes `pending`), en línea con la confirmación
  inmediata.

**Agregado**

- **Nuevo error `settlement_pending`** (`422`): devolver un cobro con
  tarjeta cuyo saldo sigue programado para settlement se rechaza hasta que
  los fondos se liberen (al llegar `settle_at`, o antes por liberación de un
  org-admin). Detalle en [devoluciones](https://docs.cbpayapp.com/es/guides/refunds).

### v2.57

**Agregado**

- **Nuevo evento de webhook `payin_settlement_scheduled`**: cuando tu
  organización tiene una liquidación diferida configurada para payins con
  tarjeta (`settlement_hours > 0`), un payin con tarjeta pagado queda
  `pending` con un `settle_at` futuro hasta que el worker de liquidación
  libera los fondos. Desde hoy, en el momento en que el pago se confirma
  recibes `payin_settlement_scheduled` exactamente una vez (idempotente —
  un reintento jamás lo re-emite) con la cotización completa: `usdt_gross`,
  `fee`, `usdt_net` (el monto que se acreditará al vencimiento),
  `settle_at` y `receipt_url`. Antes la única señal era el payin en
  `pending` sin confirmación. Al vencimiento, el worker acredita el saldo y
  emite `payin_credited` como siempre. Suscríbete con
  `event_type: "payin_settlement_scheduled"` como cualquier evento de
  cuenta.

### v2.56

**Cambiado**

- **Resumen neutro de saldo en los balances banking**: `GET
  /v1/banking/accounts/{bankAccountID}/balance` y `GET
  /v1/banking/third-parties/{thirdPartyID}/accounts/{bankAccountID}/balance`
  ahora devuelven tres campos opcionales de nivel superior junto al objeto
  `balance` (que no cambia): `available` y `held` como strings decimales
  planos (ej. `"1250.00"`, `"0.00"`) y `currency` (ISO 4217, ej. `"USD"`).
  Son la forma recomendada de leer el monto — antes el monto solo existía
  anidado dentro del objeto `balance` nativo del rail, cuya forma varía por
  rail. El objeto `balance` conserva el detalle completo de la cuenta
  (nombre visible, requisites para recibir fondos).

## v2.55 · 6 versiones - 9 de agosto de 2026

### v2.55

**Agregado**

- **Settlement configurable de payins con tarjeta**
  ([comisiones](https://docs.cbpayapp.com/es/concepts/fees#settlement-de-payins-con-tarjeta)):
  la configuración de comisión del servicio `payin_card` ahora acepta
  `settlement_hours` (entero ≥ 0, default `0` = acreditación inmediata,
  exactamente como antes). Con un plazo configurado, un cobro con tarjeta
  aprobado deja el payin `pending` con un timestamp nuevo `settle_at`
  (RFC 3339) en las respuestas de creación, detalle y lista — la
  acreditación del saldo, el webhook `payin_credited`, el cierre del link
  de checkout y la auto-conversión ocurren todos al `settle_at` (un worker
  acredita los payins vencidos cada minuto). Un payin cuyo plazo ya venció
  al aprobarse o asignarse se acredita de inmediato. Enviar
  `settlement_hours` para cualquier otro servicio (o un valor negativo)
  responde `400 invalid_settlement_hours`.
- **Comisiones banking por riel**
  ([comisiones](https://docs.cbpayapp.com/es/concepts/fees#comisiones-banking-por-riel)):
  cinco servicios de comisión transaccionales nuevos — `banking_deposit`,
  `banking_transfer_ach`, `banking_transfer_swift`,
  `banking_transfer_wire` y `banking_transfer_sepa` — porcentaje + fijo,
  cobrados en la moneda de la operación (`BANK_USD` / `BANK_EUR`). Los
  depósitos se cobran al acreditarse (con tope en el monto del depósito:
  un depósito chico nunca queda en negativo); las transferencias salientes
  se cobran al despacharse con un chequeo fail-closed
  `balance >= monto + comisión`, y la comisión se reembolsa si la
  transferencia es rechazada en definitivo. Un riel sin configuración
  específica cae al servicio legacy `banking_operation`; un riel
  configurado en 0% + 0 fijo es explícitamente gratis y nunca cae al
  fallback.

### v2.54

**Cambiado**

- **Los filtros de fecha ahora usan la zona horaria de tu organización**:
  cada filtro de fecha `from`/`to` (`YYYY-MM-DD`) de los listados de la
  plataforma (payouts, payins, retiros crypto, transferencias banking,
  gastos, cartola, analytics, revenue) ahora interpreta el día en la zona
  horaria de tu organización en vez de UTC. `from` es la medianoche de ese
  día en tu zona (inclusive) y `to` es la medianoche del día siguiente en
  tu zona (exclusive). La zona es una setting de la organización
  (`timezone`, nombre IANA) administrada por la plataforma — el default es
  `America/New_York` — y el valor vigente se expone en `GET /v1/branding`
  como `timezone`. Los buckets diarios de analytics y revenue también
  agrupan por el día civil de tu organización. No cambió ningún shape:
  solo el día calendario que cubre un filtro `YYYY-MM-DD`.

### v2.53

**Agregado**

- **Sello público verificable Qscore** ([guía del sello](https://docs.cbpayapp.com/es/guides/qscore-seal)):
  las cuentas empresa con banda A o B y una evaluación fresca (de no más de 90
  días) pueden activar un sello público verificable — `POST /v1/qscore/my-seal`
  (idempotente por diseño: un replay responde 200 con el sello vigente), lo
  consultas con `GET /v1/qscore/my-seal`, y luego compartes la página pública
  o embebes el badge SVG en vivo (`badge_url`). La página y el badge
  re-evalúan la elegibilidad en cada vista: si el score cae bajo la banda B o
  la evaluación supera los 90 días, el sello pasa a "no vigente" — jamás
  revela la razón ni el score numérico (anti-oráculo). El titular puede
  revocarlo en cualquier momento con `DELETE /v1/qscore/my-seal`; la
  revocación es permanente para ese sello y se puede activar uno nuevo de
  inmediato. Endpoints públicos nuevos: `GET
  /platform/verify/qscore/seal/{code}` (JSON, o página HTML brandeada para
  browsers) y `GET /platform/verify/qscore/seal/{code}/badge.svg` (badge en
  vivo embebible). Códigos de error nuevos: `seal_companies_only`,
  `seal_not_eligible` y `no_active_seal`. Sin webhooks nuevos.

### v2.52

**Agregado**

- **Links de consentimiento Qscore (autorización del titular)** ([guía de links de consentimiento](https://docs.cbpayapp.com/es/guides/qscore-consents)):
  pídele a un sujeto que autorice el acceso de lectura a sus datos bancarios
  con un link compartible — `POST /v1/qscore/consents` (idempotente, con envío
  opcional del link al correo del titular con tu branding), y luego sigue el
  estado con `GET /v1/qscore/consents` y `GET /v1/qscore/consents/{id}`, o
  cancélalo con `POST /v1/qscore/consents/{id}/revoke`. El titular decide en
  una página pública (sin login): conecta su banco a través del widget seguro
  y la identidad verificada del titular debe calzar EXACTAMENTE con el
  documento del sujeto (una cuenta de OTRO documento jamás otorga el
  consentimiento). Una vez otorgado, CBPay deriva hechos bancarios positivos
  (cuentas, saldos, actividad de ingresos/gastos de 90 días) hacia la ficha
  crediticia del sujeto — los informes Qscore los re-derivan en cada
  generación para mantener la data fresca. Webhooks nuevos:
  `risk_consent_granted` y `risk_consent_revoked`. Códigos de error nuevos:
  `purpose_required`, `invalid_purpose`, `invalid_doc_id`,
  `invalid_subject_type`, `invalid_email`, `already_decided`, `link_inactive`
  y `holder_mismatch`.

### v2.51

**Agregado**

- **Scoring Qscore por lote (portfolio scoring)** ([guía Scoring por lote](https://docs.cbpayapp.com/es/guides/qscore-batch)):
  sube un lote de sujetos con `POST /v1/qscore/batches` — un array JSON o un
  string CSV, hasta 5.000 sujetos por lote — y la plataforma emite un informe
  Qscore completo por sujeto de forma asíncrona. Las filas se validan al crear
  (los documentos inválidos, los `subject_type` no soportados y los duplicados
  dentro del lote se reportan en `rejected_items` y jamás se procesan); cada
  ítem cobra el fee standalone del informe al procesarse y se reembolsa
  automáticamente si falla de forma terminal. Al terminar el lote recibes UN
  webhook `risk_batch_completed` y UN email con los contadores — los informes
  individuales no emiten su propio webhook ni email. Lee los resultados por
  ítem con `GET /v1/qscore/batches/{batchID}/items` o descárgalos con `GET
  /v1/qscore/batches/{batchID}/results.csv`. Códigos de error nuevos:
  `no_valid_items` y `too_many_items`.

### v2.50

**Agregado**

- Los informes Qscore de empresa ahora pueden incluir el bloque `peer_benchmark`: la posición del score dentro de su segmento de industria (mismo país, misma industria ISIC). Reporta el código y nombre del segmento (`segment_code`/`segment_label`), el número de empresas comparables (`peers`), el `percentile` (porcentaje de pares con score menor) y el `median_score` del segmento. El bloque se publica solo con al menos 5 empresas comparables y únicamente en informes de empresa.

## v2.49 · 9 versiones - 8 de agosto de 2026

### v2.49

**Agregado**

- **Qscore — tu propio informe crediticio, gratis** ([guía Qscore](https://docs.cbpayapp.com/es/guides/qscore)):
  el titular de una cuenta verificada ahora puede generar SU PROPIO informe
  crediticio Qscore — el derecho de acceso ARCO / de protección de datos —
  con `POST /v1/qscore/my-report` (opcional `{"lang":"es"|"en"|"zh"}`),
  leer el más reciente con `GET /v1/qscore/my-report` y descargar el PDF
  brandeado con `GET /v1/qscore/my-report/pdf`. A diferencia del informe
  comprado, el informe self es **gratuito** (sin comisión), la identidad del
  sujeto sale del `tax_id` verificado de la cuenta (el request jamás acepta
  un `doc_id` — pedir el informe de un tercero por estos endpoints es
  imposible por diseño), se puede generar UN informe nuevo cada 30 días
  (dentro de la ventana se devuelve el existente con `idempotency_hit:
  true`), y los informes self quedan excluidos del conteo de consultas del
  sujeto, así que revisar tu propio informe jamás penaliza tu score. El
  webhook `risk_report_ready` de un informe self lleva `purpose:
  "self_access"`. El endpoint comercial `POST /v1/qscore/reports` ahora
  rechaza `purpose: "self_access"` con `400 invalid_purpose`. Nuevos códigos
  de error: `kyc_required`, `no_tax_id`, `invalid_tax_id`
  ([errores](https://docs.cbpayapp.com/es/errors)).

### v2.48

**Cambiado**

- **Las solicitudes de banking y tarjetas ahora pueden quedar retenidas para revisión** ([guía banking](https://docs.cbpayapp.com/es/guides/banking), [guía de tarjetas](https://docs.cbpayapp.com/es/guides/cards), [revisiones de operaciones](https://docs.cbpayapp.com/es/guides/transaction-reviews)): si tu organización activó la revisión de solicitudes, `POST /v1/banking/customer`, `POST /v1/banking/third-parties` y `POST /v1/cards` pueden responder **`202 Accepted`** con `{"status":"in_review","kind":"...","review_id":"..."}` en vez de crear el recurso de inmediato — nada se envía a procesamiento hasta que compliance apruebe la revisión. La comisión de apertura/emisión se cobra al retener la solicitud y se **reembolsa automáticamente** si se rechaza. Un reintento con la misma `idempotency_key` devuelve la misma revisión (`idempotency_hit: true`) y jamás cobra dos veces. Sigue el resultado con el webhook `txn_review_status_changed` o en [Revisiones de operaciones](https://docs.cbpayapp.com/es/guides/transaction-reviews) (kinds `banking_application` / `card_application`).

### v2.47

**Agregado**

- **Qscore — monitoreo continuo de sujetos** ([guía Qscore](https://docs.cbpayapp.com/es/guides/qscore)):
  cuando ya tienes un informe `ready` de un sujeto, suscríbelo con `PUT
  /v1/qscore/subjects/{docID}/monitoring` y la plataforma lo re-evalúa cada
  ~5 minutos, emitiendo el nuevo webhook `risk_monitoring_alert` cuando el
  score cae bajo tu umbral `monitor_since_score` (`score_drop_below`),
  cuando aparecen registros nuevos en el buró (`new_records`) o cuando se
  eliminan registros (`records_removed`) — con `only_material: true` solo
  disparan los triggers materiales. Administra las suscripciones con `GET
  /v1/qscore/subjects/{docID}/monitoring`, `GET /v1/qscore/monitoring`
  (todos los sujetos monitoreados de la cuenta) y `DELETE
  /v1/qscore/subjects/{docID}/monitoring` (desactiva con `active: false` —
  la historia jamás se borra). El monitoreo es gratuito pero exige un
  informe comprado del sujeto: sin él la API responde `403
  report_required`, la misma respuesta que recibe un sujeto inexistente
  (por diseño, para que la existencia del sujeto no se pueda sondear).
  Nuevo código de error: `report_required` ([errores](https://docs.cbpayapp.com/es/errors)).

### v2.46

**Agregado**

- **Referencia bancaria del payout, ahora visible en todas las superficies**
  ([guía de payouts](https://docs.cbpayapp.com/es/guides/payouts-overview)): todo payout expone
  `bank_reference` — el id de transacción asignado por el banco/rail de
  destino — en las respuestas de `POST /v1/payouts`, `GET /v1/payouts` y
  `GET /v1/payouts/{payoutID}`, en el payload del webhook
  `payout_status_changed`, en el comprobante PDF, en el export CSV de
  payouts y en la cartola (JSON y Excel). El campo viene vacío (`""`)
  mientras el payout está en tránsito y se completa cuando queda
  `completed` — es la referencia con la que el beneficiario puede cruzar el
  pago con su banco.

### v2.45

**Agregado**

- **Qscore — buró de crédito API-first** ([guía Qscore](https://docs.cbpayapp.com/es/guides/qscore)):
  compra informes crediticios de personas y empresas
  (`POST /v1/qscore/reports`), Chile primero. Cada informe agrega antecedentes
  negativos, laborales y previsionales, boletas impagas y publicaciones del
  diario oficial en un score 0–1000 con bandas A–E (`SC` cuando no hay datos),
  códigos de razón, un PDF brandeado y un código de verificación pública.
  `GET /v1/qscore/subjects/{docID}/score` lee el score vigente de un sujeto
  sobre el que ya emitiste un informe, `GET /v1/qscore/reports/{reportID}/pdf`
  descarga el PDF, y el flujo de rectificación del titular (ARCO) corre por
  `POST /v1/qscore/subjects/{docID}/disputes` +
  `GET /v1/qscore/disputes/{disputeID}`. Los informes se cobran por tipo de
  documento (`risk_report_person` / `risk_report_company`) y exigen declarar el
  `purpose` por la ley de protección de datos. Webhooks nuevos:
  `risk_report_ready` y `risk_score_changed`. Requiere el service flag `risk`.
- **Verificación pública de informes**: `GET /v1/verify/qscore/{code}` valida
  el código impreso en un informe Qscore y devuelve los hechos no sensibles
  (clase de sujeto, banda, fecha de emisión) — sin PII.
- Códigos de error nuevos: `purpose_required`, `invalid_purpose`,
  `invalid_doc_id`, `invalid_subject_type`, `no_score`, `pdf_not_ready`
  ([errores](https://docs.cbpayapp.com/es/errors)).

### v2.44

**Corregido**

- Los eventos `payin_received` ya no se generan para reversas bancarias
  internas de la cuenta de tesorería del operador (la reversa de un envío
  propio nunca fue un cobro de cliente).

### v2.43

**Cambiado**

- **Mejora de calidad del catálogo de ciudades** ([guía de catálogos AML](https://docs.cbpayapp.com/es/guides/aml)):
  las ciudades que sirve `GET /v1/aml/catalogs/cities?country=<CC>` fueron
  regeneradas con mejor cobertura y escritura correcta. Los nombres conservan
  su ortografía local (tildes, `ñ`, `ü` — "Alhué", "Coyoacán", "São Paulo"),
  los nombres locales reemplazan a los exónimos en inglés ("Ciudad de
  México", no "Mexico City") y las divisiones urbanas quedaron completas:
  todas las comunas de Santiago, los distritos de Lima, las alcaldías de
  Ciudad de México, municipios de toda la región. Se eliminó el ruido de los
  datos (sufijos censales de EE. UU. como "Abanda CDP", prefijos
  administrativos residuales, duplicados). Mismo shape de respuesta y mismos
  códigos de error — sin cambio de integración.

### v2.42

**Agregado**

- **Link de seguimiento desde la API** ([guía de seguimiento](https://docs.cbpayapp.com/es/guides/tracking)): el nuevo
  endpoint autenticado `GET /v1/track-link?kind=<kind>&id=<id>` devuelve el link público
  compartible de cualquier transacción de tu alcance de lectura — `{ "track_url", "code" }` —
  sin descargar el PDF del comprobante. Es la pieza base de un botón "Compartir link" en tu UI.
  El `code` es el mismo código HMAC determinista impreso en cada comprobante, así que el link
  es siempre el mismo para una transacción dada. Disponible para la propia cuenta, para admins
  de la organización y para admins de plataforma; una transacción fuera de tu alcance responde
  un `404 not_found` uniforme.

### v2.41

**Agregado**

- **Link de seguimiento público para cada transacción**
  ([guía de seguimiento](https://docs.cbpayapp.com/es/guides/tracking)): cada comprobante (payout, payin, refund,
  transferencia interna, swap, retiro o depósito crypto, operación banking, compra con tarjeta)
  tiene ahora un link público compartible — `https://business.cbpayapp.com/t/{code}`, con el
  mismo código firmado impreso en el comprobante — que abre una página de seguimiento estilo
  Wise con la línea de tiempo en vivo, la descarga del comprobante PDF y selector de idioma
  (EN/ES/ZH). La página es `noindex`, nunca se cachea y muestra los estados de revisión como
  `processing` (sin tipping-off).
- **Endpoints públicos de seguimiento**: `GET /v1/public/track/{code}?lang=` devuelve el estado
  público de la transacción en JSON y `GET /v1/public/track/{code}/receipt.pdf?lang=` regenera
  el comprobante PDF al vuelo. Ambos son sin autenticación, rate-limited por IP y responden un
  `404 not_found` uniforme ante códigos inválidos o alterados.
- **Comprobantes en chino**: los comprobantes PDF y la página de seguimiento ahora soportan
  `lang=zh` por completo.

**Cambiado**

- **Los `verify_url` de los comprobantes abren el tracker**: el `verify_url` de los comprobantes
  nuevos y de los correos de comprobante apunta ahora a la página de seguimiento. El legacy
  `GET /v1/verify/receipts/{code}` sigue vivo — el navegador se redirige (302) al tracker y los
  clientes API reciben el mismo JSON de siempre.

## v2.40 · 4 versiones - 7 de agosto de 2026

### v2.40

**Agregado**

- **Lookup del directorio bancario** ([guía de
  payouts](https://docs.cbpayapp.com/es/guides/payouts-overview)): el nuevo
  `GET /v1/payouts/bank-directory/lookup` autocompleta el banco
  beneficiario desde un directorio bancario público embebido — pasa
  exactamente uno de `routing_number` (9 dígitos, solo US) o `swift` (8 u
  11 caracteres; un sufijo `XXX` se normaliza a la casa matriz) y resuelve
  el nombre del banco, ciudad, estado y bloque de dirección, así los
  formularios de payout y contraparte pueden pre-llenar `bank_name` y los
  campos opcionales `bank_*` mientras el pagador escribe. Un `404
  bank_not_found` solo significa que el código no está en el directorio:
  el formulario sigue manual. Data estática con `Cache-Control: public,
  max-age=86400`.
- **Lookup por código postal** ([guía AML](https://docs.cbpayapp.com/es/guides/aml)): el nuevo
  `GET /v1/aml/catalogs/postal-code?country=US&code=33130` resuelve un ZIP
  de US a su `city` y `state`, así los formularios con dirección pueden
  autocompletar ambos campos mientras el usuario escribe el ZIP. Hoy solo
  US tiene dataset; un `404 postal_code_not_found` significa que el ZIP es
  desconocido (o el país no tiene dataset) y los campos siguen manuales.

**Corregido**

- **Limpieza de calidad del catálogo de ciudades**:
  `GET /v1/aml/catalogs/cities` ahora deduplica ciudades por su forma
  plegada (sin diacríticos, sin distinción de mayúsculas), unifica el
  okina hawaiano, elimina dos entradas corruptas pegadas, colapsa los
  espacios internos y sirve `Content-Type: application/json;
  charset=utf-8`.

### v2.39

**Agregado**

- **Catálogo de ciudades por país** ([guía AML](https://docs.cbpayapp.com/es/guides/aml)): el nuevo
  `GET /v1/aml/catalogs/cities?country=US` devuelve las ciudades de un
  país ISO 3166-1 alpha-2 agrupadas por subdivisión — las claves de
  `states` son los mismos códigos ISO 3166-2 de `country_subdivisions` del
  catálogo principal, y `country_cities` lista las ciudades cuya región no
  pudo mapearse (ningún campo es jamás `null`). Un país sin cobertura
  responde `200` con listas vacías (cae a un campo de ciudad de texto
  libre); un código mal formado recibe `400 invalid_country` y uno
  desconocido `404 country_not_found`. Data estática con
  `Cache-Control: public, max-age=86400` — una llamada por país y filtras
  por estado en el cliente.
- **Los payins US/USD ahora publican dos rieles de depósito** ([guía de
  payins](https://docs.cbpayapp.com/es/guides/payins)): el corredor de transferencia anunciada
  `bank_transfer` sirve una instrucción de **wire doméstico**
  (`routing_number` ABA) y una **SWIFT internacional** (BIC + banco
  corresponsal) lado a lado — el anuncio, las lecturas del payin y el
  preview `GET /v1/payins/deposit-instructions` exponen
  `deposit_instructions` (doméstico) y `deposit_instructions_swift`
  (internacional), cada una con su propio QR para copiar, así el pagador
  elige el riel que su banco soporta. Ambos bloques llevan los campos
  nuevos `holder_address` y `notes` cuando están configurados (el QR los
  imprime como líneas "Holder address" y "Note"). Fail-closed: un corredor
  US/USD sin su variante SWIFT responde `422
  deposit_instructions_unavailable` al anunciar.

### v2.38

**Agregado**

- **Rechazo automático por plazo de revisión** ([guía de revisiones](https://docs.cbpayapp.com/es/guides/transaction-reviews)) —
  si tu organización configuró un plazo de revisión para el firewall
  transaccional, una revisión que nadie decide dentro de esa ventana
  (contada desde su último cambio de estado — subir evidencia reinicia el
  reloj) es **rechazada automáticamente** por un barrido horario: la
  operación se cancela, los fondos retenidos vuelven a tu saldo y recibes
  el mismo email y webhook `txn_review_status_changed`
  (`status: "rejected"`) que con un rechazo manual. El detalle de la
  revisión lleva el aviso estándar de plazo en `decision_note`.

### v2.37

**Agregado**

- **Nuevo corredor de payin: Estados Unidos (USD) por transferencia
  bancaria anunciada (ACH / wire)**. La cuenta anuncia el depósito con
  `POST /v1/payins` `{method: "bank_transfer", country: "US", currency:
  "USD", amount, idempotency_key, payer_name?}` y la respuesta trae la
  referencia única `CB…`, `status: "pending"` y el bloque
  `deposit_instructions` completo — que ahora soporta los campos bancarios
  de EE.UU. `routing_number` (ABA), `swift` (BIC), `bank_address`,
  `intermediary_bank_name` e `intermediary_bank_swift`. El cliente
  transfiere desde su banco con la referencia `CB…` en la glosa/memo; cuando
  el abono llega a la cuenta de recaudación se matchea por referencia y se
  acredita en USDT (`status: "credited"` con `usdt_credited` y `fx_rate`).
  Un abono sin anuncio ni referencia queda `unassigned` — fail-closed, nunca
  se acredita solo. Puedes previsualizar la cuenta destino sin anunciar con
  `GET /v1/payins/deposit-instructions?country=US&currency=USD&method=
  bank_transfer`. Estados Unidos se suma a los corredores que EXIGEN que la
  organización tenga deposit instructions configuradas: anunciar sin ellas
  falla con `422 deposit_instructions_unavailable`. Tab de EE.UU. con
  ejemplos request/response completos, tabla de estados, errores y FAQ en la
  [guía de Payins](https://docs.cbpayapp.com/es/guides/payins); el bloque `deposit_instructions` y el
  endpoint de preview quedaron actualizados en la referencia de API.

## v2.36 · 3 versiones - 6 de agosto de 2026

### v2.36

**Agregado**

- **Firewall transaccional**: cuando tu organización tiene el firewall
  transaccional habilitado, las operaciones de dinero (payouts, retiros
  crypto, payins y transferencias banking) pueden quedar `in_review` a la
  espera de una decisión humana — la API responde `202 Accepted` con un
  `review_id`. Nuevos endpoints de cuenta `GET /v1/me/txn-reviews` (lista y
  detalle), `POST /v1/me/txn-reviews/{reviewID}/files` (sube los documentos
  solicitados) y `GET .../files/{fileID}/download` (descarga tus propios
  archivos), además del nuevo webhook `txn_review_status_changed` (payload
  neutro — las razones internas nunca viajan). Nueva guía:
  [Revisiones de operaciones](https://docs.cbpayapp.com/es/guides/transaction-reviews).

### v2.35

**Agregado**

- **Nuevo corredor de payouts: Estados Unidos (USD)** con tres métodos —
  `ach` (ACH al día siguiente a cuentas corrientes o de ahorro), `wire`
  (wire doméstico) y `swift` (wire internacional en USD vía SWIFT). El
  riel exige la **identidad y dirección postal completas del beneficiario
  en cada transferencia** (`name`, `email`, `account_number`,
  `country_code`, `address`, `city`, `postal_code`, `bank_name` y
  `bank_code` — routing ABA para `ach`/`wire`, BIC SWIFT para `swift`;
  `account_type` `CHECKING`/`SAVING` para `ach`), con el bloque de
  dirección del banco receptor y `bank_phone` como opcionales
  recomendados. `wire` y `swift` tienen **mínimo USD 25.00**. El primer
  payout a un beneficiario nuevo puede quedar `processing` con
  `status_code: "pending_aml"` mientras el riel revisa al beneficiario, y
  se ejecuta solo al aprobarse; un rechazo del riel termina el payout
  `failed` con `status_code: "counterparty_rejected"` y reembolso
  automático. Por operación puedes sobreescribir las declaraciones de
  propósito del riel en `options` (`purpose`, `crypto_activity`,
  `payment_gateway`). Tabla de corredores, tabla de campos por método,
  ejemplos reales y FAQ en [Payouts](https://docs.cbpayapp.com/es/guides/payouts-overview); ejemplos
  nombrados `us_ach`, `us_wire` y `us_swift` en la referencia API.

### v2.34

**Agregado**

- La página [Servidor MCP](https://docs.cbpayapp.com/es/mcp) ahora menciona el servidor MCP dedicado
  de la documentación de **administración de la organización**
  (`mcp-admin.cbpayapp.com`, en despliegue), para que los administradores de
  la organización sepan que existe un feed equivalente para la API
  org-admin — este servidor público sigue cubriendo la API de nivel cuenta.

## v2.33 · 2 versiones - 5 de agosto de 2026

### v2.33

**Agregado**

- **Más transparencia en las validaciones de documentos**: el listado de
  documentos de una submission (`GET /v1/{kyc,kyb}/submissions/{id}/documents`)
  ahora expone en cada validación su `id`, el `effective_outcome` (el veredicto
  vigente, que puede provenir de una revisión manual del operador) y el bloque
  `manual_review` con `outcome` y `reviewed_at` cuando una validación fue
  revisada a mano. El detalle de la submission además trae `documents_gate`,
  un resumen del estado de las validaciones (`ok`, `matched`, `total` y las
  categorías aún no resueltas). No cambia ningún flujo: son campos aditivos de
  solo lectura.

### v2.32

**Agregado**

- **Decisiones KYC/KYB automáticas**: las submissions de verificación ahora
  son decididas por un motor automático antes de llegar a un revisor
  humano. Un expediente **100% limpio** (documentos verificados, prueba de
  vida superada, sin coincidencias de sanciones ni PEP, geografía de bajo
  riesgo) se **aprueba en minutos** sin cola manual. Las zonas grises
  (coincidencias AML por homónimo, señales PEP, lectura parcial de
  documentos, riesgo medio, países de alto riesgo) van siempre a un
  **revisor humano**, y los expedientes claramente inválidos (sanciones
  severas confirmadas, documentos falsos o vencidos) se **rechazan
  automáticamente**. Las decisiones finales ahora incluyen
  `decision_source` (`auto` o `admin`) en los webhooks
  `kyc_verification_status_changed` y `kyb_verification_status_changed`
  para que sepas cómo se decidió cada expediente. Detalle en
  [KYC y KYB](https://docs.cbpayapp.com/es/guides/kyc).
- **Nuevo valor mágico `HOLDREVIEW` en el entorno de pruebas**: una
  submission KYC/KYB cuyo nombre del sujeto contiene `HOLDREVIEW` queda en
  revisión humana en vez de ser decidida automáticamente, para que puedas
  ejercitar la cola manual de punta a punta. El mágico complementario
  `MANUALREVIEW` mantiene todas las señales limpias pero jamás resuelve la
  submission por su cuenta, para probar de forma determinista los caminos
  automáticos de aprobación/rechazo del motor. Ver
  [entorno de pruebas](https://docs.cbpayapp.com/es/environment-testing).

## v2.31 · 4 versiones - 4 de agosto de 2026

### v2.31

**Agregado**

- **Campos enriquecidos en operaciones bancarias**: `GET /v1/banking/operations`
  y `GET /v1/banking/operations/{id}` ahora exponen los campos opcionales
  `direction` (`in` / `out`), `amount` neto, `currency`, `counterparty` y
  `reference` cuando el banco los reporta — incluidos los depósitos
  entrantes y las comisiones descubiertas automáticamente en el listado de
  operaciones. El webhook `banking_operation_status_changed` no cambia por
  diseño (liviano + consulta de detalle). Detalles en
  [banking](https://docs.cbpayapp.com/es/guides/banking).

### v2.30

**Cambiado**

- **Mensajes de error saneados en toda la API.** El `message` de un error nunca expone nombres de proveedores, detalles de infraestructura, URLs, bodies crudos del proveedor (JSON/HTML) ni configuración interna — ni en respuestas de la API, ni en webhooks, ni en los campos de estado persistidos. Los rechazos de negocio del procesador conservan su motivo accionable (por ejemplo, por qué se rechazó un documento o una cuenta); las fallas de infraestructura se reemplazan por el mensaje genérico fijo `"the payment provider could not process the request"` — reintenta esas operaciones con la misma `idempotency_key`. Sin cambios de shape: solo cambia el contenido de los mensajes.

### v2.29

**Agregado**

- **Comisión por compra con tarjeta**: las transacciones de tarjeta ahora
  pueden llevar una comisión transaccional (porcentaje + fijo) configurada
  por cuenta a través de dos servicios nuevos — `card_purchase_virtual` y
  `card_purchase_physical`. La comisión se **estima en la autorización**
  (incluida en la retención del saldo), se **recalcula en la liquidación**
  con la configuración vigente en ese momento, y se **devuelve prorrateada**
  en reversas y ajustes parciales o totales. Las transacciones de tarjeta
  ahora exponen `fee_asset`, `fee_amount` y `fee_refunded_amount` (se
  omiten cuando no hay comisión configurada — las cuentas sin
  configuración no ven cambios), el comprobante de compra muestra la línea
  de comisión, y el ledger registra los movimientos como `card_fee` /
  `card_fee_refund`. Detalles en
  [tarjetas](https://docs.cbpayapp.com/es/guides/cards#comisión-por-compra-ciclo-de-vida).

### v2.28

**Agregado**

- **Tarjetas guardadas con verificación del pagador en la página de pago**:
  toda página de pago con tarjeta (la `payment_url` de un payin `card` y la
  opción tarjeta del checkout universal) ahora pide el **correo del pagador
  como primer campo** y, si ese correo tiene tarjetas guardadas contigo, le
  envía un **código de verificación** antes de mostrarlas — la lista jamás
  se revela sin verificar. Con **"Recordar este dispositivo"** (marcado por
  defecto) el pagador no repite el código por **30 días** en ese navegador.
  Al elegir una tarjeta paga con 3-D Secure sin re-digitarla. Detalle en
  [tarjetas guardadas](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions#el-pagador-descubre-sus-tarjetas-en-la-página-de-pago).

**Cambiado**

- **El checkout universal ya no pide el correo del pagador**: la opción
  tarjeta materializa y redirige directo a la página de pago, donde vive el
  discovery de tarjetas guardadas. El endpoint público
  `GET /pay/{token}/saved-cards` fue **eliminado** (responde 404) — la
  lista de tarjetas ya no sale de ninguna superficie sin verificación.
  **Sin cambios de contrato**: `POST /v1/payins` (`card` y `checkout`)
  sigue igual, y `stored_card_id` server-to-server no exige código (ya
  conoces a tu cliente).

## v2.27 · 2 versiones - 3 de agosto de 2026

### v2.27

**Agregado**

- **Desactivar y reactivar suscripciones de webhook**: nuevo
  `PATCH /v1/webhooks/subscriptions/{subscriptionID}` con
  `{ "status": "active" | "disabled" }` — una suscripción `disabled` deja de
  recibir eventos nuevos sin borrarse (las entregas ya encoladas siguen
  saliendo) y puedes reactivarla cuando quieras. Idempotente: repetir el
  estado vigente es un no-op `200`. Ver la
  [guía de webhooks](https://docs.cbpayapp.com/es/webhooks#desactivar-y-reactivar-una-suscripción).

### v2.26

**Corregido**

- **Estado de verificación protegido ante eventos tardíos de intentos
  anteriores**: cuando una cuenta reintenta su verificación de identidad
  (por ejemplo, tras un rechazo), un evento de estado tardío de un intento
  anterior ya no puede cambiar el estado de verificación de la cuenta ni
  disparar el correo de decisión — solo el intento más reciente lo decide.
  Cada intento conserva su historial completo en el panel de
  administración.

## v2.25 · 3 versiones - 2 de agosto de 2026

### v2.25

**Cambiado**

- **Códigos de error de administración documentados**: se agregaron los
  códigos `global_treasury_access_disabled` e `invalid_value` al
  [catálogo de errores](https://docs.cbpayapp.com/es/errors). Provienen de superficies de
  administración de organización (el panel CBPay Admin), no de la API a
  nivel cuenta — ver la nueva sección "Panel de administración de
  organización".

### v2.24

**Agregado**

- **Instrucciones de depósito para transferencias anunciadas**
  ([guía de payins](https://docs.cbpayapp.com/es/guides/payins)): crear un payin con
  `method: "bank_transfer"` en los corredores soportados ahora devuelve
  un bloque `deposit_instructions` con la cuenta de destino exacta —
  `bank_name`, `account_number`, `account_type`, `holder_name`,
  `holder_tax_id`, `holder_email`, `reference_required`, un `qr_payload`
  para copiar (texto multilínea con la cuenta, el titular y tu
  referencia/monto) y un `qr_png_base64` brandeado. El mismo bloque se
  repite en el detalle y el listado del payin. El nuevo
  `GET /v1/payins/deposit-instructions?country=&currency=&method=`
  permite previsualizar la cuenta de destino antes de crear el payin.
  Revisa el FAQ de la guía para entender por qué el QR bancario es para
  copiar, no para autocompletar.

### v2.23

**Agregado**

- **Emails automáticos de decisión de verificación KYC/KYB** (onboarding
  propio): al quedar tu verificación en aprobada, rechazada o con cambios
  requeridos, recibes un correo brandeado con la organización avisando el
  resultado. No aplica a verificaciones de un tercero (por ejemplo, tu
  empresa verificando a un cliente o proveedor) — ahí sigue el webhook
  `kyc_status_changed`/`kyb_status_changed` que ya integraste. El correo no
  incluye el motivo detallado de un rechazo por razones de seguridad y
  privacidad.

## v2.22 · 1 versión - 1 de agosto de 2026

### v2.22

**Cambiado**

- **La prueba de vida ahora admite varias sesiones por sujeto**
  ([verificación de identidad](https://docs.cbpayapp.com/es/guides/kyc)): el array `liveness[]` del
  informe de verificación puede traer más de una entrada por persona — el
  check de onboarding `gate` más una o más recapturas de evidencia
  `media_recapture` posteriores. Cada sesión ahora trae su propio
  `session_id` y `purpose` (`gate` o `media_recapture`). En un KYB,
  `parties[].liveness` (singular) se conserva por compatibilidad y siempre
  apunta a la sesión `gate` de esa parte, mientras el nuevo
  `parties[].liveness_sessions[]` trae todas las sesiones de esa parte. La
  metadata de media sigue sin URLs (`has_selfie`, `has_video`,
  `frame_gestures`, hashes) — sin cambio de contrato ahí.

## v2.21 · 1 versión - 30 de julio de 2026

### v2.21

**Cambiado**

- **Informe de verificación con portada navegable**
  ([verificación de identidad](https://docs.cbpayapp.com/es/guides/kyc)): el PDF abre con un índice de
  tarjetas **clicables** (icono, título y número de página) que saltan a su
  sección. Cada sección lleva su icono y su barra de acento, con el mismo
  lenguaje visual del informe AML.
- **Enlaces clicables**: los medios adversos del anexo AML llevan un chip
  “ver fuente” y la URL de verificación pública del cierre es clicable. Por
  seguridad, **solo se embeben enlaces `http` y `https`** — cualquier otro
  esquema se descarta y el texto queda sin enlace.
- **Fotos con su proporción real**: las fotos del documento y de la prueba de
  vida se muestran sin deformarse, con su leyenda debajo.
- **Sin páginas en blanco ni títulos huérfanos**: cada encabezado de sección
  reserva el alto de su primer bloque, así que nunca queda solo al pie de una
  página.
- El estado agregado de medios adversos se lee **“Review”** (antes “In
  review”) en la versión en inglés.

## v2.20 · 2 versiones - 28 de julio de 2026

### v2.20

**Agregado**

- **Evidencia visual en el informe de verificación**
  ([verificación de identidad](https://docs.cbpayapp.com/es/guides/kyc)): cuando el proveedor publica
  media de liveness (selfie / frames) o fotos del documento de identidad, el
  **PDF embebe las fotos** best-effort. Si no hay media o el enlace expiró,
  la sección de fotos se omite. El JSON del informe solo declara metadata
  (`has_selfie`, gestos, `has_video`, hashes) — **jamás URLs firmadas**.
- **Anexo AML completo al cierre del PDF**: si hubo screening, el informe
  reutiliza el mismo cierre del informe AML (atribución, estadísticas de
  cobertura, bloques de fuentes y aviso legal). Sin screening queda el
  disclaimer genérico.

### v2.19

**Agregado**

- **Informe de verificación completo, sin datos descartados**
  ([verificación de identidad](https://docs.cbpayapp.com/es/guides/kyc)): el informe KYC/KYB pasó de
  resumen a expediente. Además de lo que ya traía, el JSON y el PDF ahora
  incluyen el **perfil económico declarado** (origen de fondos, propósito de
  la relación, volúmenes e ingresos esperados, cadenas esperadas), las
  **declaraciones de riesgo** (servicios monetarios, fondos de terceros,
  actividades de alto riesgo, países prohibidos), la **cuenta bancaria
  enmascarada en origen** (el número completo jamás entra al informe), la
  identidad de empresa extendida (constitución, jurisdicción, industria
  ISIC, sitio web, países de operación, dirección registrada) y el
  **residual del expediente**: todo campo verificado que no calce en una
  sección estructurada sale igual en el bloque de campos.
- **Partes relacionadas con su propio screening AML (KYB)**: cada UBO,
  persona de control y firmante del expediente sale como una entrada de
  `parties[]` con su identidad, su participación, los documentos y la prueba
  de vida que le corresponden y **su propio screening AML con monitoreo
  continuo activado**. Sin costo: es diligencia, no un producto facturable.
  El par `(source, index)` es la identidad estable de la parte, así que su
  screening es siempre el mismo por más veces que descargues el informe. Si
  una parte todavía no tiene screening al descargar, el informe sale con
  `"partial": ["party_aml_unavailable"]` y el faltante se ejecuta en
  segundo plano.
- **Screening AML con el detalle de cada coincidencia**: la sección AML del
  informe completo (terceros y lectura admin) trae ahora indicadores,
  alias, listas de sanciones con fuente y vigencia, cargos PEP, vínculos
  RCA y medios adversos — el mismo nivel de detalle del informe AML. En el
  informe de tu propio onboarding la sección sigue **agregada**
  (`clear` / `under_review`, sin coincidencias), y lo mismo aplica al
  screening de tus partes relacionadas.
- **Validación documental en el detalle de documentos**: cada documento del
  informe expone `validated_at` y, cuando corresponde, el motivo de rechazo,
  junto a categoría, archivo, estado, outcome y score.

## v2.18 · 3 versiones - 27 de julio de 2026

### v2.18

**Corregido**

- **Montos siempre en decimal plano** ([payins](https://docs.cbpayapp.com/es/guides/payins)): el campo
  `local_amount` de los payins (y el `amount` de los eventos de cobro) se
  devuelve siempre como texto decimal — por ejemplo `"5000000"` —, nunca en
  notación científica. En depósitos de montos altos en monedas sin decimales
  (CLP, PYG, COP) un abono podía quedar registrado como `"5e+06"`: el monto
  era ilegible para tu integración y el abono no lograba emparejarse con su
  transferencia anunciada, quedando sin acreditar. La corrección aplica
  también a los registros históricos: al consultarlos por la API se leen ya
  normalizados, sin que se altere ningún dato contable.

### v2.17

**Agregado**

- **Informe de verificación KYC/KYB descargable**
  ([verificación de identidad](https://docs.cbpayapp.com/es/guides/kyc)): cada submission de KYC/KYB
  tiene ahora su informe de verificación generado por la plataforma, en
  `?format=pdf|json` y `?lang=en|es|zh`. Terceros: `GET
  /v1/kyc/submissions/{submissionID}/verification-report` y `GET
  /v1/kyb/submissions/{submissionID}/verification-report` (cuenta empresa,
  informe completo: identidad verificada, ciclo de vida, documentos + OCR,
  liveness y screening AML con matches). Onboarding propio: `GET
  /v1/me/verification/report` (misma estructura con la sección AML
  agregada). Sin costo — es lectura de la verificación ya pagada.
- **Código de verificación pública del informe**: el PDF imprime un código
  HMAC + QR y cualquiera puede validar el documento en `GET
  /verify/reports/{code}` (JSON o página HTML, sin datos personales: solo
  tipo, estado vigente de la decisión, fecha y organización emisora).
- **Códigos de error nuevos**: `invalid_format` (400, `format` distinto de
  `pdf`/`json`) y `verification_not_found` (404, la cuenta aún no envió
  ninguna verificación); `invalid_language` aplica también a este informe.

### v2.16

**Corregido**

- **Los cobros QR se acreditan siempre solos** ([payins](https://docs.cbpayapp.com/es/guides/payins)):
  un QR pagado podía quedar `pending` mientras el dinero entraba como
  depósito sin asignar, porque la transferencia del banco no trae la
  referencia del cobro y la conciliación por monto está reservada a las
  transferencias anunciadas. Ahora el abono que liquida un cobro (QR, link
  de checkout o tarjeta) viaja con el vínculo al cobro pagado y se rutea
  uno a uno a su payin — sin heurística. El payin acreditado lo declara con
  `match_method: charge_link`, la señal de conciliación más fuerte de todas.
- **Enum documentado de `match_method`**: la referencia listaba
  `single_candidate` y `dedicated_instrument`, que no existen en la API. Los
  valores reales son `amount_single_candidate` y `dedicated_clabe`; se
  agregaron `charge_link` y `manual_assign` (un admin ruteó el depósito a
  mano) al spec.

## v2.15 · 1 versión - 26 de julio de 2026

### v2.15

**Corregido**

- **Las transferencias anunciadas ya respetan la idempotencia**
  ([payins](https://docs.cbpayapp.com/es/guides/payins)): `POST /v1/payins` con
  `method: "bank_transfer"` aceptaba `idempotency_key` y la ignoraba, así que
  un reintento (timeout, doble clic) abría un segundo anuncio. Dos anuncios
  vivos con el mismo monto son justo el caso que la conciliación se niega a
  resolver, por lo que el abono real quedaba `unassigned`. Ahora un reintento
  con la misma clave — campo del body o header `Idempotency-Key` — devuelve
  el anuncio original (misma `reference`, HTTP `200` con
  `idempotency_hit: true`). Un POST sin clave reutiliza un anuncio vivo
  idéntico (misma cuenta, moneda, monto y pagador) en vez de duplicarlo. Para
  cobrar dos pagos reales del mismo monto al mismo pagador, manda una clave
  distinta en cada anuncio. Reutilizar una clave que ya usaste con OTRO
  método de payin (QR, checkout, tarjeta) responde ahora
  `409 idempotency_conflict` en vez de devolver un objeto que no
  corresponde.

## v2.14 · 6 versiones - 25 de julio de 2026

### v2.14

**Agregado**

- **Identificación del pagador en transferencias anunciadas**
  ([payins](https://docs.cbpayapp.com/es/guides/payins)): `POST /v1/payins` con
  `method: "bank_transfer"` acepta los opcionales `payer_name`,
  `payer_document` y `payer_account`. Si no mandas `payer_document` y la cuenta
  es una persona verificada, se usa por defecto el documento del titular, así
  un depósito que llega sin referencia igual se reconoce por el ordenante que
  reporta el banco. La respuesta indica qué identidad quedó en juego con
  `payer_source` (`declared`, `account_identity` o `none`).
- **Auditoría del match en el payin**: `GET /v1/payins/{id}` expone
  `match_method` (`reference`, `payer_document`, `payer_account`,
  `payer_name`, `single_candidate`…) y el bloque `payer` que reportó el riel,
  para que veas exactamente por qué el depósito cayó en esa cuenta.

**Cambiado**

- **Las transferencias anunciadas ya no matchean "la más antigua" por monto**:
  si dos o más anuncios pendientes comparten monto y moneda y nada identifica
  al pagador, el depósito queda `unassigned` en vez de acreditarse a la cuenta
  equivocada (fail-closed). El match solo por monto sobrevive cuando hay
  exactamente UN candidato. Documentado en la sección nueva
  [Cómo se concilia una transferencia anunciada](https://docs.cbpayapp.com/es/guides/payins).

### v2.13

**Agregado**

- **Cuota del handshake del stream de eventos** ([errores](https://docs.cbpayapp.com/es/errors)): abrir
  `GET /v1/events` demasiadas veces seguidas ahora responde
  `429 rate_limited`. Es un limite distinto de `too_many_streams`:
  `rate_limited` cuenta *intentos* de conexion por IP (600 por hora, de sobra
  para reconexiones), mientras `too_many_streams` limita cuantos streams
  mantienes *abiertos* a la vez (5 por cuenta). Los dos se reintentan igual:
  esperas y reconectas con tu `Last-Event-ID`, no se pierde nada.

### v2.12

**Agregado**

- **Stream de eventos en tiempo real** ([guía](https://docs.cbpayapp.com/es/realtime-events)):
  `GET /v1/events` abre una conexión Server-Sent Events con todo lo que pasa
  en tu cuenta — los mismos eventos de los webhooks, entregados al navegador
  sin esperar un polling. Reconectas con el header `Last-Event-ID` y el
  servidor replaya lo que te perdiste, filtras con `?types=` y pides el estado
  actual absoluto con `?snapshot=true`.
- **Historial de eventos consultable**: `GET /v1/events/history` (con
  `from`/`to`, paginación y filtro por tipo) y `GET /v1/events/{eventID}` leen
  el mismo log que alimenta el stream, con retención de 90 días.
- **Tres eventos nuevos** ([webhooks](https://docs.cbpayapp.com/es/webhooks)): `balance_adjusted` (un
  administrador acreditó o debitó tu saldo), `account_status_changed` (tu
  cuenta fue suspendida o reactivada) y `member_security_event` (inicios de
  sesión, cambios de contraseña o 2FA, sesiones revocadas). Llegan por webhook
  y por el stream.
- **Códigos de error nuevos** ([errores](https://docs.cbpayapp.com/es/errors)): `too_many_streams`,
  `stream_unavailable` y `streaming_unsupported`.

### v2.11

**Agregado**

- **Devoluciones de cobros con tarjeta**
  ([guía](https://docs.cbpayapp.com/es/guides/refunds)): `POST /v1/payins/{payinID}/refunds`
  devuelve un cobro con tarjeta completo o parcial y descuenta el monto de tu
  saldo en el momento. La devolución exige clave de idempotencia (el reintento
  con la misma clave nunca devuelve dos veces) y código OTP cuando la pides
  con tu sesión. `GET /v1/payin-refunds` lista tus devoluciones con filtros
  por cuenta, estado, tipo y rango de fechas, `GET /v1/payin-refunds/{id}`
  trae el detalle y `GET /v1/payin-refunds/{id}/receipt` genera el
  comprobante PDF con código verificable.
- **Estado de devolución en el cobro**: los payins devueltos exponen
  `refund_status` (`partial` o `full`), `refunded_amount` (USDT acumulado
  descontado) y `refunded_local` (monto acumulado devuelto al tarjetahabiente).
- **Webhook `payin_refunded`** ([webhooks](https://docs.cbpayapp.com/es/webhooks)): notifica cada
  devolución, anulación y contracargo con su tipo, estado, montos y el saldo
  resultante.

**Cambiado**

- **La comisión y el margen de tasa no se reembolsan**: al devolver un cobro
  se descuenta el bruto acreditado; lo que cobramos por procesar el pago se
  mantiene. Un contracargo notificado por el emisor se aplica automático y
  puede dejar tu saldo en negativo hasta que lo fondees.
- **Códigos de error nuevos** ([errores](https://docs.cbpayapp.com/es/errors)):
  `payin_not_refundable`, `refund_not_supported`, `refund_exceeds_payin` e
  `invalid_amount`.

### v2.10

**Cambiado**

- **Página pública de estado del servicio rediseñada**
  ([guía](https://docs.cbpayapp.com/es/service-status)): la página que entrega
  `status_page_url` ahora muestra bandera por país, ícono por método de
  pago, una barra de disponibilidad día a día de los últimos 90 días, una
  tarjeta de resumen con el estado general y el uptime promedio, y una línea
  de tiempo de incidentes con los motivos redactados en lenguaje claro. Toma
  el logo, los colores y el sitio web de tu organización, sigue sin
  JavaScript ni recursos externos (se puede embeber o compartir con tus
  clientes) y el JSON de `/v1/status/{token}` no cambia.

### v2.09

**Agregado**

- **Tarjetas internacionales en dólares** ([guía](https://docs.cbpayapp.com/es/guides/payins)):
  `POST /v1/payins` con `country: "US"`, `currency: "USD"` y
  `method: "card"` devuelve una `payment_url` de checkout hosted con 3-D
  Secure y la marca de tu organización para cobrar con tarjetas Visa,
  Mastercard, American Express, Discover y Diners emitidas en cualquier
  país. El contrato es el mismo que el de la página de tarjeta de Bolivia
  (`customer` opcional, `success_url`/`failure_url`, `expires_at`, intentos
  limitados y retry idempotente que devuelve la misma URL) y el guardado de
  tarjeta también: `save_card` + `payer_reference` guardan la tarjeta con el
  consentimiento del pagador para
  [cobros posteriores y suscripciones](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions).
  El 3-D Secure se ejecuta dentro de la página (si el emisor pide desafío,
  el pagador lo completa ahí mismo) y los datos de la tarjeta se ingresan en
  campos seguros del procesador: nunca pasan por tu integración. El corredor
  se habilita por cuenta — `GET /v1/payins/methods` es la fuente de verdad
  de lo que puedes cobrar hoy.

## v2.08 · 6 versiones - 24 de julio de 2026

### v2.08

**Agregado**

- **Estado del servicio en tiempo real** ([guía](https://docs.cbpayapp.com/es/service-status)):
  cada método de `GET /v1/payouts/methods` y `GET /v1/payins/methods` ahora
  trae el campo aditivo `availability` (`operational` / `degraded` /
  `down`), el nuevo webhook broadcast `corridor_status_changed` notifica
  cada transición de disponibilidad, y cada organización tiene una página
  de status pública con su marca (HTML + JSON en `/status/{orgToken}` y
  `/v1/status/{orgToken}`) con uptime de 90 días e historial de
  incidentes. La URL de la página se expone en `GET /v1/branding` como
  `status_page_url`.

### v2.07

**Agregado**

- **Docs Knowledge Pack para IA/MCP**: esta documentación ahora se publica
  también como un paquete estructurado y versionado en
  [`/mcp-pack/manifest.json`](https://docs.cbpayapp.com/mcp-pack/manifest.json)
  (specs OpenAPI en 3 idiomas, guías por página en Markdown puro, catálogo
  de errores y webhooks, guía de pruebas con los valores mágicos del
  simulador, recetas end-to-end y chunks listos para RAG). Es la fuente
  oficial que alimenta el [servidor MCP](https://docs.cbpayapp.com/es/mcp) de la documentación.

**Eliminado**

- **Markdown compilado `CBPAY_DOCUMENTACION.md` retirado**: el documento
  único en español queda obsoleto — su reemplazo es el Docs Knowledge Pack
  (trilingüe, con specs completos) y el servidor MCP.

### v2.06

**Agregado**

- **FAQ ancla en todas las guías de producto**: payouts, payins, checkout,
  transferencias, crypto, banking, tarjetas, cartola, QR payout y tarjetas
  guardadas + suscripciones cierran ahora con preguntas frecuentes y el
  link directo al [catálogo de errores](https://docs.cbpayapp.com/es/errors).
- **Catálogo de errores y webhooks completado**: se documentaron códigos de
  error y eventos de webhook que existían en la API pero faltaban en las
  páginas de referencia. Sin cambio de contratos.

### v2.05

**Cambiado**

- **Overhaul de docs, fase 5 (solo referencia de API, sin cambio de
  código)**: la referencia de API agrupa las operaciones bajo tres tags
  nuevos — **Checkout** (páginas públicas `/pay/{token}` y cotizaciones),
  **Tarjetas guardadas** (`/v1/stored-cards` y consultas de tarjetas
  guardadas) y **Suscripciones** (`/v1/subscriptions`). Estas operaciones
  vivían apiladas bajo el tag genérico **Payins**; ningún path ni
  contrato cambió.

### v2.04

**Agregado**

- **Guías propias por producto**, extraídas de los monolitos de
  payins/payouts: [Checkout](https://docs.cbpayapp.com/es/guides/checkout),
  [Tarjetas guardadas y suscripciones](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions)
  y [Payout QR](https://docs.cbpayapp.com/es/guides/qr-payout). Las secciones originales conservan sus
  encabezados y enlazan a las guías nuevas, así los anchors históricos
  siguen resolviendo.
- **Flujos end-to-end nuevos** en [Flujos de integración](https://docs.cbpayapp.com/es/flows):
  checkout, tarjetas guardadas y suscripciones, cobros QR POS y swaps de
  saldos, cada uno con su diagrama de secuencia.

**Cambiado**

- **Navegación de Productos reorganizada por familia**: Cobrar (money in),
  Pagar (money out), Saldos y cuenta, Identidad y compliance, y
  Experiencia — en vez de una lista plana de 17 páginas.
- [Perfil y seguridad](https://docs.cbpayapp.com/es/guides/profile) y
  [Seguridad y 2FA (OTP)](https://docs.cbpayapp.com/es/security-2fa) ahora se cruzan y declaran sus
  roles: la guía de perfil es la casa de los factores 2FA del usuario; la
  página OTP cubre el flujo de desafíos por acción.

### v2.03

**Agregado**

- **Ambiente de pruebas visible en todo el sitio**: cada guía de producto
  ahora abre con las URLs base de test y live (snippet compartido), y el
  [FAQ](https://docs.cbpayapp.com/es/faq), el [inicio rápido](https://docs.cbpayapp.com/es/quickstart) y la
  [introducción](https://docs.cbpayapp.com/es/introduction) describen correctamente el ambiente de
  pruebas (`https://cryptobank.qbank.cl/platform`, keys `pk_test_`) —
  copias anteriores decían, erróneamente, que no había sandbox. Detalle
  completo en [Entorno y pruebas](https://docs.cbpayapp.com/es/environment-testing).

**Cambiado**

- **Catálogo de productos de la introducción completado**: checkout,
  tarjetas y suscripciones, QR POS, swaps, wallets segregadas, Bitcoin y
  analytics ahora aparecen con sus guías.

**Corregido**

- Descripciones del spec anteriores a los saldos multi-activo:
  descripciones de tags realineadas (Swaps, AML screening, Cards) y
  redacciones antiguas como "se acredita al saldo USDT" corregidas a la
  semántica de settlement asset (`default_payin_asset`,
  `settlement_asset`).

## v2.02 · 6 versiones - 23 de julio de 2026

### v2.02

**Cambiado**

- **La auto-conversión al `default_payin_asset` ejecuta al precio real,
  sin spread de swap** ([modelo de dinero](https://docs.cbpayapp.com/es/concepts/money-model)):
  el payin ya pagó su comisión y su tasa al acreditar, así que la
  conversión automática al saldo configurado no cobra un costo adicional
  — no existe doble conversión. Siguen aplicando los límites por
  operación/24 h de los assets volátiles (BTC/GOLD). Los swaps manuales
  (`POST /v1/swaps`) mantienen su spread normal.

### v2.01

**Agregado**

- **Código de error `reserved_idempotency_key` (400)** en `POST /v1/swaps`
  ([errores](https://docs.cbpayapp.com/es/errors)): las claves de idempotencia con prefijo
  `payin-convert:` o `checkout-swap:` están reservadas para las
  auto-conversiones del sistema (saldo predeterminado de payins y
  checkout) y se rechazan. Usa cualquier otra clave para tus swaps.

### v2.00

**Agregado**

- **Saldo predeterminado para payins (`default_payin_asset`)**
  ([modelo de dinero](https://docs.cbpayapp.com/es/concepts/money-model)): configura en qué
  saldo quieres quedarte con tus cobros. `PUT /v1/settlement` acepta
  ahora `default_payin_asset` (USDT, USDC, BTC o GOLD) y `GET
  /v1/settlement` lo expone. El payin sigue acreditando en USDT
  (pricing y comisiones intactos) y el neto se auto-convierte a tu
  asset con el motor de swaps (mismo spread y límites de un swap). Si
  la conversión falla queda `conversion_status: pending_retry` y se
  reintenta automático. `GET /v1/payins`, el detalle y el webhook
  `payin_credited` exponen `settlement_asset` y `conversion_status`
  cuando hay conversión.

**Cambiado**

- Un link de checkout creado **sin** `settlement_asset` ahora usa el
  `default_payin_asset` de la cuenta (antes siempre USDT).

### v1.99

**Agregado**

- **Comisión propia para cobros con tarjeta (`payin_card`)**
  ([comisiones](https://docs.cbpayapp.com/es/concepts/fees)): los cobros acreditados con
  tarjeta (payin directo `method: card`, links de checkout pagados con
  tarjeta y cobros recurrentes con tarjeta guardada) pueden llevar una
  comisión porcentual propia, configurable **por moneda** (ej. un % para
  BOB y otro para USD). Si tu cuenta no tiene `payin_card` configurado,
  sigue aplicando la comisión `payin` de siempre — nada cambia sin
  configuración explícita. Consulta tus comisiones vigentes en
  `GET /v1/fees` (las filas ahora incluyen el campo `currency`).

### v1.98

**Agregado**

- **`GET /v1/banking/accounts/{bankAccountID}`** ([guía banking](https://docs.cbpayapp.com/es/guides/banking)):
  detalle en vivo de una cuenta bancaria — nombre, moneda, estado y los
  requisitos para recibir fondos (rieles wire y locales) bajo `data`.
  Úsalo para mostrar las instrucciones de depósito de una cuenta
  específica sin recorrer el listado.

**Cambiado**

- **Listado de cuentas bancarias**: la API ahora expone solo las cuentas
  habilitadas para tu operación según la configuración del corredor. Las
  cuentas no habilitadas dejan de aparecer en `GET /v1/banking/accounts`
  y sus consultas por id responden `404`.

### v1.97

**Corregido**

- **Página de cobro — tarjeta guardada por defecto**: con tarjetas
  guardadas para el correo ingresado, el botón principal ahora paga con
  la tarjeta guardada (el texto cambia a "Pagar con VISA ···· 1234") en
  vez de iniciar un pago con tarjeta nueva. Usar una tarjeta distinta
  queda como acción explícita ("Usar otra tarjeta"). Antes, presionar el
  botón principal con la tarjeta listada llevaba a la página de pago
  pidiendo todos los datos de nuevo.

## v1.96 · 3 versiones - 22 de julio de 2026

### v1.96

**Agregado**

- **Nuevo corredor: Argentina** 🇦🇷 ([guía payouts](https://docs.cbpayapp.com/es/guides/payouts-overview) · [guía payins](https://docs.cbpayapp.com/es/guides/payins)):
  - **Payouts** en **ARS** y **USD** por `bank_transfer` a cualquier **CBU o CVU** de 22 dígitos (cuentas bancarias y billeteras virtuales; USD solo CBU→CBU). Beneficiario con `name`, `tax_id` (CUIT/CUIL) y `account_number` — sin `bank_code`.
  - **Payins** en **ARS** con **cuenta CVU dedicada** por cuenta (`POST /v1/payins/deposit-accounts` con `country: "AR"`): toda transferencia entrante se acredita automáticamente, sin referencias. Las CVU son receive-only: los intentos de débito directo se rechazan automáticamente.
  - Disponible ya en el **ambiente de pruebas** (staging) con el simulador; la activación en producción se anunciará al completarse la certificación bancaria — el catálogo (`GET /v1/payouts/methods` y `GET /v1/payins/methods`) es siempre la fuente de verdad.

### v1.95

**Agregado**

- **Facturación en archivo con la tarjeta guardada** ([guía payins](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions)): los datos de facturación que el pagador ingresa al guardar su tarjeta (nombre, dirección, ciudad, correo, teléfono) quedan guardados junto con la credencial. Al pagar de nuevo con esa tarjeta la página segura los aplica automáticamente — el pagador no re-tipea nada — y muestra solo un **resumen enmascarado** (nombre, correo parcial y ciudad) con un enlace "usar otros datos" por si quiere cambiarlos. Los datos completos jamás bajan al navegador: el servidor los aplica al autorizar.

**Cambiado**

- **Correo del titular obligatorio con tarjeta guardada**: en la página pública del checkout, usar una tarjeta guardada ahora exige presentar el mismo correo del titular con el que se guardó — si no calza, responde `404` (protección anti-enumeración de datos personales).

### v1.94

**Corregido**

- **Página de checkout — pago con tarjeta en 1 clic** ([guía payins](https://docs.cbpayapp.com/es/guides/checkout)): al continuar con tarjeta, la página pública ahora redirige directo a la página segura de pago — se eliminó el botón intermedio que exigía un segundo clic. Elegir una tarjeta guardada de la lista inicia el pago de inmediato.
- **Tarjeta guardada en el checkout**: elegir una tarjeta guardada ahora llega siempre a la página segura con la credencial aplicada (muestra marca y últimos 4 dígitos, sin pedir el número de nuevo). Antes, la re-validación del correo podía descartar la selección en silencio y la página pedía todos los datos otra vez. Además, cambiar la elección en el mismo link (guardada ↔ tarjeta nueva) regenera la sesión de pago correcta en vez de reusar la anterior.

## v1.93 · 3 versiones - 21 de julio de 2026

### v1.93

**Corregido**

- **Webhooks de banking para terceros** ([webhooks](https://docs.cbpayapp.com/es/webhooks), [guía banking](https://docs.cbpayapp.com/es/guides/banking)): el webhook `banking_customer_status_changed` ahora también se emite cuando cambia la verificación de un **tercero** registrado por tu cuenta (antes solo llegaba el del perfil propio). El payload agrega `customer_kind` (`self` | `third_party`) y, para terceros, `third_party_id` (el mismo id de `GET /v1/banking/third-parties/{id}`).

### v1.92

**Corregido**

- **Monto de los cobros checkout en el historial de payins** ([guía payins](https://docs.cbpayapp.com/es/guides/checkout)): `GET /v1/payins` y `GET /v1/payins/{payin_id}` ahora incluyen siempre la denominación de los payins de checkout y QR POS — `settlement_asset` + `asset_amount` (y `conversion_status` cuando aplica) — en todo estado, incluidos pendiente y vencido. Antes el monto solo aparecía al acreditarse y las filas pendientes salían sin monto. Además, un cobro liquidado en crypto o vía la app CBPay expone su `usdt_credited` aunque no lleve `fx_rate`. Los exports CSV/XLSX agregan las columnas `settlement_asset` y `asset_amount`.

### v1.91

**Agregado**

- **Suscripciones (cobros recurrentes agendados)** ([guía payins](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions#suscripciones-cobros-recurrentes-agendados)): la plataforma lleva el calendario de los cobros sobre una tarjeta guardada. `POST /v1/subscriptions` (`interval` daily/weekly/monthly/yearly, `start_at` opcional para trial, `idempotency_key` obligatoria) cobra el primer período al crear y dispara los siguientes solos. Recurso completo `GET /v1/subscriptions` (+`/{id}`, filtros status/stored_card_id/payer_reference) y ciclo de vida `POST .../pause` · `/resume` · `/cancel`. Dunning ante declines (reintento diario ×3 ⇒ `past_due`), sin catch-up al reanudar, y cancelación automática al revocar la tarjeta. Cada cobro exitoso acredita como payin de tarjeta (`payin_credited` con `subscription_id`). Webhook nuevo `subscription_status_changed`.

## v1.90 - 20 de julio de 2026

**Agregado**

- **Tarjetas guardadas y cobros recurrentes** ([guía payins](https://docs.cbpayapp.com/es/guides/stored-cards-subscriptions)): el método `card` ahora soporta credencial almacenada (mandato COF de las marcas). `POST /v1/payins` acepta `save_card` (checkbox de consentimiento en la página hosted), `payer_reference` (tu ID del cliente) y `stored_card_id` (pagar con una tarjeta guardada sin re-digitar el número; el 3-D Secure corre igual). Recurso nuevo `GET /v1/stored-cards` (+`/{id}`, `DELETE` para revocar) y **cobros iniciados por el comercio** sin el pagador presente: `POST /v1/stored-cards/{id}/charges` (`recurring` para suscripciones; `idempotency_key` obligatoria — un retry jamás cobra dos veces). El número de tarjeta jamás existe en la plataforma: solo display (marca, últimos 4, expiración). Webhooks nuevos `card_stored` y `stored_card_revoked`; error nuevo `422 stored_card_revoked` ([errores](https://docs.cbpayapp.com/es/errors)).

## v1.89 · 2 versiones - 18 de julio de 2026

### v1.89

**Agregado**

- **Controles de cumplimiento en pagos salientes** ([guía payouts](https://docs.cbpayapp.com/es/guides/payouts-overview), [errores](https://docs.cbpayapp.com/es/errors)): los payouts, los retiros crypto con nombre de beneficiario y los cobros collect ahora pasan por controles de cumplimiento adicionales **antes de mover fondos**. Errores documentados: `403 compliance_hold` (la operación fue retenida y NO se creó — sin débito; por política no se informa la razón exacta, contacta a soporte con el timestamp) y `503 compliance_check_unavailable` (la verificación no se pudo evaluar; la operación NO se creó — reintenta con la **misma** `idempotency_key`).

### v1.88

**Corregido**

- **Shapes de persona del screening AML** ([guía](https://docs.cbpayapp.com/es/guides/aml)): el motor
  de screening exige `date_of_birth` como objeto `{year, month, day}` (el
  string `"YYYY-MM-DD"` responde `422`), `nationality` como **array** de
  códigos ISO-3166 y `personal_identification[]` como
  `{ "issuing_country", "number" }` sin campo `type`. Guía y ejemplos del
  spec actualizados con los shapes verificados en vivo.

## v1.87 · 4 versiones - 17 de julio de 2026

### v1.87

**Agregado**

- **QR Crypto POS — cobros QR crypto con monto para procesadores** ([guía](https://docs.cbpayapp.com/es/guides/qr-pos)):
  las cuentas empresa con POS físicos registran a sus comercios como
  merchants verificados (KYB/KYC de terceros aprobado) y generan cobros
  crypto (USDT, USDC, BTC) con dirección exclusiva y QR por venta.
  Detección temprana del pago para el POS (`confirming` en segundos),
  crédito con conversión automática al settlement asset, atribución por
  merchant en cobros/webhooks, resumen de conciliación
  (`GET /v1/pos/summary`) con comisión informativa por merchant y neto a
  repartir, y devoluciones por el riel de retiro crypto con tope duro
  (jamás más de lo recibido). Rutas nuevas bajo `/v1/pos/*` (tag QR Crypto POS
  del API Reference); pagos parciales acumulan y los pagos tardíos a un
  cobro expirado se acreditan igual.

### v1.86

**Corregido**

- **QR crypto de Bitcoin**: el QR del checkout ahora lleva la dirección
  bech32 cruda (igual que TRON/ETH). Las apps de exchanges como Binance
  rechazaban el URI BIP-21 (`bitcoin:…?amount=…`) como "invalid QR"; el
  monto exacto sigue visible al lado con botón copiar.
- **Página de cobro**: favicon white-label (símbolo de la org) y el texto
  del panel ya no parte palabras a mitad ("momento" → "moment"/"o") —
  el `word-break` agresivo quedó solo en las direcciones monospace.

### v1.85

**Agregado**

- **CLABE dedicada por link de cobro (México)**: materializar
  `bank_transfer` MX en un link de cobro universal ahora emite (o toma de
  un pool reciclable) una CLABE **exclusiva de ese link**. El pagador
  transfiere el monto exacto **sin poner referencia**: el abono se detecta
  y rutea al link automáticamente por la cuenta de destino. El payload de
  la materialización lleva `destination` con `dedicated: true`; si la
  cuenta dedicada no puede emitirse, degrada al camino clásico (cuenta del
  comercio + `reference` obligatoria en la glosa). Las CLABEs se reciclan
  con período de enfriamiento al resolverse el link (pagado o expirado).

### v1.84

**Agregado**

- **Cobros pull en el link de cobro universal (Venezuela)**: la página del
  checkout ahora ofrece los métodos que cobran directo en la cuenta del
  pagador (`c2p` y `debito_inmediato` en VE). El pagador completa banco,
  documento, teléfono o cuenta y la clave OTP en la misma página; el monto
  siempre es el congelado en la cotización. Endpoints públicos nuevos:
  `POST /pay/{token}/collect/otp` (solicita la clave cuando el rail la
  envía a demanda) y `POST /pay/{token}/collect` (ejecuta el cobro; si el
  rail confirma síncrono el link queda pagado en la misma llamada). En el
  catálogo de `GET /pay/{token}/quote` estos métodos llegan con
  `collect: true`.
- **Fiat multi-moneda por país**: cada país del quote lista sus corredores
  en `options[]` — una fila por método+moneda (ej. Bolivia con QR en BOB
  **y** en USD) con su `local_amount` en `country_quote`. Materializar un
  método ofrecido en varias monedas exige `&currency=YYY` (el error
  `400 currency_required` ahora aplica a cualquier método, no solo
  tarjetas).
- **Cuenta de destino en transferencias bancarias**: cuando el corredor
  usa una cuenta de depósito dedicada (la CLABE en México), la
  materialización de `bank_transfer` incluye `destination` (tipo, número
  de cuenta y beneficiario) además de la referencia — el pagador ya sabe
  adónde transferir sin salir de la página.

**Cambiado**

- **Banderas SVG en la página de pago**: las banderas de países y monedas
  ahora son imágenes SVG (se ven igual en Windows, macOS y móviles; antes
  algunos sistemas mostraban el código del país en texto). En la pestaña
  Tarjeta, la bandera se deriva de la **moneda del cargo** (USD → bandera
  de Estados Unidos, aunque el adquirente sea de otro país).

**Corregido**

- La página del checkout ya no responde `429 too_many_attempts` por el
  solo hecho de estar abierta: los límites de tráfico de lectura,
  materialización, OTP y cobro ahora son independientes entre sí.

## v1.83 · 10 versiones - 16 de julio de 2026

### v1.83

**Agregado**

- **Pestaña Tarjeta en el link de cobro universal**: el pago con tarjeta
  sale de la pestaña Fiat y ahora tiene su propia pestaña, listada **por
  moneda de cargo** (hoy BOB y USD; monedas de adquirentes futuros
  aparecen solas). `GET /pay/{token}/quote` responde el catálogo nuevo
  `cards[]` (país, moneda y `local_amount` por opción) y `countries[]`
  deja de listar `card` entre los métodos. Materializar una tarjeta
  exige la moneda: `POST /pay/{token}/methods/card?country=XX&currency=YYY`
  — sin ella responde el error nuevo `400 currency_required`. Cada
  moneda es una materialización independiente con su propia página de
  pago hosted.

**Cambiado**

- **Página de pago con identidad visual reforzada**: logos de los assets
  (USDT, USDC, BTC, GOLD) junto al monto y en los grupos crypto,
  banderas por país en el selector Fiat y en las filas de tarjeta,
  íconos por método, y un **timer de expiración prominente** (pill con
  reloj; bajo 1 hora muestra cuenta regresiva y bajo 10 minutos cambia a
  rojo).

**Corregido**

- La página del checkout ya no se desplaza sola hacia el panel activo
  cada pocos segundos: el refresco automático re-renderiza solo cuando
  cambia la data y nunca mueve el scroll (solo la selección manual de un
  método lleva la vista al detalle).

### v1.82

**Cambiado**

- **Página de pago del checkout universal rediseñada**: las opciones ahora
  se organizan en tres pestañas — **CBPay** (QR + alias del comercio, con
  botón de copiar), **Crypto** (monedas agrupadas por red; las redes
  nuevas aparecen solas al habilitarse) y **Fiat** (selector de país +
  métodos con el monto local cotizado). Botones de copiar en alias,
  direcciones, montos y referencias. Sin cambios de API: la URL, el
  contrato de creación y los endpoints públicos (`/state`, `/quote`,
  `/methods/{method}`) son los mismos.

### v1.81

**Corregido**

- **Payout QR — validación antes de crear el payout**: un
  `POST /v1/payouts/qr/scan` con un QR ilegible o dinámico ahora responde
  `400 invalid_qr_payload` con el motivo concreto (antes devolvía un `502`
  genérico). En el confirm de Brasil, un monto que no coincide con un QR
  PIX de monto fijo responde `422` con el payout `failed` y el **reembolso
  ya aplicado** — y el QR queda intacto para reintentarlo con el monto
  correcto y una clave nueva.
- **QR PIX estático reutilizable**: el guard "un QR = un pago" ya no aplica
  a los QR PIX estáticos de Brasil (se pagan muchas veces por diseño); la
  protección por pago es tu `idempotency_key`, que en Brasil es
  obligatoria en cada confirm.

### v1.80

**Agregado**

- **Payout por QR PIX en Brasil (BR/BRL)**: el flujo de dos pasos
  `POST /v1/payouts/qr/scan` → `POST /v1/payouts/qr/confirm` ahora acepta
  QR PIX **estáticos** de Brasil (incluido el código "copia e cola") —
  envía `country: "BR"` y `currency: "BRL"`. El scan decodifica el BR Code
  localmente (sin costo) y devuelve nombre del comercio, llave PIX y monto;
  el confirm paga por PIX con el mismo pricing de un payout normal.
  `amount` es siempre obligatorio: los QR de monto fijo exigen coincidencia
  exacta (un mismatch responde `422` con el payout `failed` y reembolso
  automático — el QR **no** se inutiliza). Un QR PIX estático es
  **reutilizable**: cada pago lleva su propia `idempotency_key`. Los QR
  dinámicos o corruptos responden `400 invalid_qr_payload` — usa el método
  `pix` con la llave del beneficiario.
  Disponible en el ambiente de pruebas con QRs de ejemplo y valores mágicos
  (montos `.99` fallan) — ver
  [Entorno y pruebas](https://docs.cbpayapp.com/es/environment-testing#qrs-pix-de-ejemplo). Detalle en
  la [guía de payouts](https://docs.cbpayapp.com/es/guides/qr-payout).

### v1.79

**Cambiado**

- **Link de cobro universal v2 — multi-país + liquidación en el saldo
  elegido** (**Breaking** sobre el shape v1 de ayer): el cobro ahora se
  denomina en cualquiera de tus 4 saldos virtuales con
  `settlement_asset` (`USDT` default, `USDC`, `BTC`, `GOLD`) y `amount`
  EN ese asset ("50" USDT, "0.001" BTC, "2" g de oro); enviar `currency`
  responde `400` (los links v1 existentes siguen operando). El pagador ve
  **todos los países con corredor de payin vivo** (elige país → métodos con
  el monto local cotizado y congelado al materializar), las 4 opciones
  crypto con **QR escaneable** (`qr_payload` + `qr_png_base64`; BIP-21 en
  BTC, dirección cruda en tokens TRON/ETH — legible por Trust Wallet,
  MetaMask, Binance y wallets externas), y el **QR + alias CBPay del
  comercio** para pagar al instante desde la app (deeplink
  `cbpay:pay?to=…&checkout=…`; `POST /v1/transfers` acepta
  `checkout_token` y valida el due server-side). Todo pago se
  **auto-convierte** al `settlement_asset` al acreditar (mismo asset no
  convierte); `conversion_status` visible en `/state`. Endpoint público
  nuevo `GET {checkout_url}/quote` con el catálogo de países, dues crypto
  y dues CBPay. Errores nuevos `country_required`, `country_unavailable`,
  `settlement_asset_disabled` y `checkout_amount_mismatch`. Detalle en la
  [guía de payins](https://docs.cbpayapp.com/es/guides/checkout).

### v1.78

**Agregado**

- **Detalle del rechazo en cobros activos fallidos**: cuando un cobro
  activo (`collect`, C2P o débito inmediato) queda `failed`, el payin ahora
  incluye un objeto `failure` con el origen del rechazo (`provider` = el
  banco del pagador, `core` = la validación previa al cobro), el código y
  el mensaje concretos — visible en la respuesta síncrona del `POST`, en
  `GET /v1/payins/{id}` y en el webhook. Antes solo se veía el estado
  `failed` genérico. Detalle en la
  [guía de payins](https://docs.cbpayapp.com/es/guides/payins).

### v1.77

**Agregado**

- **Link de cobro universal (`checkout`)**: `POST /v1/payins` acepta
  `method: "checkout"` y devuelve `checkout_url` — una página pública
  brandeada donde el pagador elige cómo pagar: QR, tarjeta, transferencia
  bancaria o **crypto** (USDT en TRON, USDT/USDC en Ethereum y BTC) con una
  dirección de depósito exclusiva de ese cobro y acumulación de pagos
  parciales. Un link = un cobro: el primer método que completa el pago
  gana. Estado consultable sin auth en `GET {checkout_url}/state`; el
  `payin_credited` de un pago crypto agrega `settled_via` y
  `crypto_amount`. Soporta `success_url`, `failure_url`, `expires_in`
  (10 minutos a 7 días) e idempotencia (el retry devuelve el mismo link).
  Errores nuevos `already_paid`, `checkout_expired` y
  `method_unavailable`. Detalle en la
  [guía de payins](https://docs.cbpayapp.com/es/guides/checkout).

### v1.76

**Cambiado**

- **Filtro de autenticación previo a la captura en pagos con tarjeta**: los
  cargos con tarjeta solo se envían al procesador cuando la verificación
  3-D Secure terminó con autenticación exitosa o intentada y con los datos
  de autenticación completos; un intento sin autenticación real se rechaza
  antes de mover fondos y el pagador puede reintentar. La página de pago
  además extendió la recolección de datos del dispositivo (~11 s) para
  mejorar la tasa de aprobación de los bancos emisores. En el ambiente de
  test, el monto terminado en `.44` simula un intento rechazado por este
  filtro (tabla completa en
  [Ambiente de pruebas](https://docs.cbpayapp.com/es/environment-testing)).

### v1.75

**Agregado**

- **Pago con tarjeta (`card`) en payins**: `POST /v1/payins` acepta
  `method: "card"` (Bolivia, BOB o USD) y devuelve `payment_url` — una
  página de pago alojada con el branding de tu organización donde el
  pagador ingresa su tarjeta en campos seguros y pasa la verificación
  3-D Secure de su banco. Campos opcionales `customer`, `success_url`,
  `failure_url` y `expires_at`. El pago confirmado llega por el webhook
  `payin_received` y acredita el saldo como cualquier payin; si nadie paga,
  `payin_expired` cierra el cobro. Detalle en la
  [guía de payins](https://docs.cbpayapp.com/es/guides/payins).

### v1.74

**Agregado**

- **`account_id` en swaps y address screenings**: las respuestas de
  `POST/GET /v1/swaps` y `POST/GET /v1/screenings/addresses` ahora incluyen
  `account_id` (la cuenta dueña de la operación). Para integraciones de una
  sola cuenta es informativo; en vistas administrativas permite atribuir
  cada registro.

## v1.73 · 5 versiones - 15 de julio de 2026

### v1.73

**Agregado**

- **Bitcoin on-chain (`btc`/`btc`)**: cuarta red soportada del producto
  crypto. Toda cuenta nace ahora con **cuatro wallets de depósito**
  (se suma la de Bitcoin, dirección bech32 `bc1q…`); los depósitos BTC
  acreditan el saldo BTC (confirmación ~30 min, 3 bloques) y los retiros
  on-chain aceptan `chain: "btc"` (destinos bech32, taproot y legacy;
  el fee de red lo cubre la operación, el destinatario recibe el monto
  exacto). Las [wallets segregadas](https://docs.cbpayapp.com/es/guides/segregated-wallets) también
  soportan el par `btc`/`btc` (sin gas: el fee sale del saldo de la
  wallet). Travel Rule aplica igual que en las demás redes, valorando el
  monto a USD. Detalle en la [guía crypto](https://docs.cbpayapp.com/es/guides/crypto).

### v1.72

**Cambiado**

- **El login en dos pasos también respeta el cooldown del teléfono**: con
  2FA de login por SMS/WhatsApp y un número recién enlazado sin verificar,
  el código del login se emite por un factor más fuerte (app autenticadora,
  luego email de login) en vez del teléfono — el `channel` efectivo llega
  en la respuesta del login. Sin factor alternativo el login responde
  `403 phone_binding_cooldown` hasta que venza el cooldown. El código
  jamás viaja a un número enlazado desde la propia sesión. Detalle en la
  [guía de seguridad y 2FA](https://docs.cbpayapp.com/es/security-2fa).

### v1.71

**Cambiado**

- **Desafíos OTP con teléfono en cooldown caen a un factor más fuerte**:
  con el número recién enlazado (cooldown de 24 h), `POST /v1/otp/challenges`
  ya no bloquea si tienes la app autenticadora enrolada o tu email
  verificado — el desafío se emite automáticamente por ese canal (jerarquía
  totp > email) y la respuesta indica el canal efectivo. El
  `403 phone_binding_cooldown` queda solo para cuentas sin factor
  alternativo. Antes, el cooldown bloqueaba toda relajación del 2FA
  (incluso desactivar el canal email) aunque tuvieras factores más fuertes
  disponibles. Detalle en la [guía de seguridad y 2FA](https://docs.cbpayapp.com/es/security-2fa).

### v1.70

**Agregado**

- **Identidad verificada como fuente de verdad del perfil**: al aprobarse
  tu onboarding KYC/KYB, `display_name` (persona = nombre + apellido;
  empresa = razón social), `tax_id` y `country` se rellenan
  automáticamente desde la identidad verificada. Documentado en la
  [guía de KYC](https://docs.cbpayapp.com/es/guides/kyc) y la [guía de perfil](https://docs.cbpayapp.com/es/guides/profile).

**Cambiado**

- **`PATCH /v1/me` bloquea los campos de identidad tras verificar**: con
  `kyc_status: approved`, cambiar `display_name`, `tax_id` o `country`
  responde `409 identity_locked` (código nuevo en la página de
  [errores](https://docs.cbpayapp.com/es/errors)). `phone` sigue editable con su propio flujo de
  verificación.

### v1.69

**Agregado**

- **Informe PDF del screening AML**:
  `GET /v1/aml/screenings/{screeningID}/report` descarga cada screening de
  tu historial como informe PDF ejecutivo con tu branding — portada con la
  decisión y su semáforo de riesgo, indicadores (sanciones, watchlists,
  PEP, prensa adversa...), coincidencias consolidadas, alias, glosario y
  sección final de respaldo con las fuentes internacionales consultadas.
  Trilingüe vía `lang=en|es|zh` (default inglés). Lectura pura, sin
  comisión. Sección nueva en la [guía AML](https://docs.cbpayapp.com/es/guides/aml#informe-pdf-del-screening).
- **Nuevo código de error `invalid_language`** (HTTP 400): el `lang` del
  informe PDF no es `en`, `es` ni `zh`. Documentado en la página de
  [errores](https://docs.cbpayapp.com/es/errors).

**Corregido**

- **Campos de empresa en el AML screening**: los ejemplos y el spec
  documentaban `tax_id`/`registration_number`/`country_of_incorporation`
  como campos planos de `customer.company`, pero el motor de screening los
  rechaza con `422`. El identificador va en
  `registration_authority_identification`, el país en
  `place_of_registration` y `incorporation_date` es un objeto
  `{year, month, day}`. Guía y spec corregidos (verificado en producción).

## v1.68 · 7 versiones - 14 de julio de 2026

### v1.68

**Agregado**

- **Nuevo corredor: Ecuador (USD)** con cuatro métodos de payout —
  `bank_transfer` (transferencia bancaria), `deuna` (billetera DeUna),
  `cash_pickup` (retiro en ventanilla sin cuenta) y `cnb` (corresponsal no
  bancario). El beneficiario acepta nombres estructurados
  (`given_name`/`first_surname`/...) o el split automático desde `name`, y
  un bloque opcional de remitente (`sender_name` o sus campos
  estructurados). Ejemplos por método en la
  [guía de payouts](https://docs.cbpayapp.com/es/guides/payouts-overview) y en el spec.
- **Nuevo código de error `channel_unavailable`** (HTTP 503): el canal de
  pago del corredor no está disponible temporalmente. Reintenta más tarde
  con la misma `idempotency_key`. Documentado en la página de
  [errores](https://docs.cbpayapp.com/es/errors).

### v1.67

**Agregado**

- **Las cuentas de test nacen pobladas**: toda cuenta nueva del ambiente de
  test nace con ~6 meses de historia demo realista de todos los productos
  (payouts, payins, transfers, crypto, swaps, tarjetas, banking,
  contactos...), con saldos de juego, cartola conciliada y analytics listos
  para explorar. Aplica a todo camino de creación (registro, login social,
  creación por admin y el switch test/live del dashboard).

**Cambiado**

- **Ambientes 100% independientes**: los datos de test ya no se refrescan
  desde un snapshot de producción — nada se copia entre ambientes. Guía de
  [entornos y pruebas](https://docs.cbpayapp.com/es/environment-testing) actualizada.

### v1.66

**Agregado**

- **Servidor MCP oficial** en `https://mcp.cbpayapp.com`: conecta tu editor o
  asistente de IA (Cursor, VS Code, Claude, ChatGPT y cualquier cliente MCP)
  a esta documentación — búsqueda, endpoints con ejemplos reales y catálogo
  de errores, sin salir del editor. Solo lectura, sin autenticación. Página
  nueva [Servidor MCP](https://docs.cbpayapp.com/es/mcp) con instalación de un click e instrucciones
  por cliente.

### v1.65

**Cambiado**

- **Ambiente de test**: las cuentas nuevas ahora nacen con
  `kyc_status: approved` — puedes probar todos los productos de inmediato,
  sin pasar por el onboarding. Aplica a todo camino de creación (registro,
  login social, creación por admin y el switch test/live del dashboard);
  las cuentas de test existentes fueron aprobadas retroactivamente. En
  **live** nada cambia: las cuentas nacen sin verificar y el KYC/KYB sigue
  siendo obligatorio antes de que salga dinero. Para probar el flujo de
  verificación en test, usa las verificaciones KYC/KYB de terceros.

### v1.64

**Cambiado**

- `PUT /v1/otp/preferences`: activar el 2FA de la acción `login` por canal
  telefónico (`sms`/`whatsapp`) ahora exige el teléfono de la cuenta ya
  **verificado** (completa cualquier desafío OTP por SMS/WhatsApp antes).
  Si el número no está verificado, la API responde
  `409 phone_verification_required`. Este candado evita que un número mal
  escrito te deje fuera de tu cuenta al activar el 2FA de login.

### v1.63

**Corregido**

- `POST /v1/me/passkeys/register/begin` y `DELETE /v1/me/passkeys/{passkeyID}`
  ahora aceptan un request sin body, tal como lo documenta el spec (body
  opcional). Antes respondían `400 invalid_json`. La contraseña actual
  sigue siendo obligatoria para las cuentas que tienen contraseña
  (`403 invalid_password` si falta o es incorrecta); las cuentas que solo
  usan login social pasan con su sesión.

### v1.62

**Corregido**

- `POST /v1/me/totp/enroll` ahora acepta un request sin body, tal como lo
  documenta el spec (body opcional). Antes respondía `400 invalid_json`.
  La contraseña actual sigue siendo obligatoria para las cuentas que
  tienen contraseña (`403 invalid_password` si falta o es incorrecta);
  las cuentas que solo usan login social pasan con su sesión.
- `PUT /v1/otp/preferences` con canal `email` o `totp` respondía un error
  500; corregido — los cuatro canales (`sms`, `whatsapp`, `email`,
  `totp`) se guardan correctamente.

**Cambiado**

- Cartola PDF: los estados de las operaciones ahora aparecen coloreados
  (verde completado, ámbar pendiente, rojo fallido) para lectura rápida.

## v1.61 · 6 versiones - 13 de julio de 2026

### v1.61

**Agregado — Exportación CSV / Excel en los listados**

- Los listados de `movements`, `payouts`, `payins` y `transfers` aceptan
  ahora el parámetro `format=csv` o `format=xlsx` para descargar las
  filas como archivo listo para contabilidad (hasta 10.000 filas por
  descarga; los filtros `from`/`to`, `status` y demás aplican igual).

```bash
curl -o movimientos.xlsx "https://api.qbank.cl/platform/v1/movements?from=2026-07-01&to=2026-07-13&format=xlsx" \
  -H "Authorization: Bearer pk_…"
```

- Sin `format` la respuesta sigue siendo el JSON paginado de siempre —
  no hay cambios de compatibilidad.

### v1.60

**Breaking — Las wallets segregadas se mueven a `/v1/segregated-wallets`**

- Todas las rutas de wallets segregadas se renombran de `/v1/wallets*` a
  `/v1/segregated-wallets*`. Mismos métodos, parámetros, shapes de
  respuesta, comisiones y webhooks — solo cambia el prefijo del path. **No
  hay alias de compatibilidad**: las rutas viejas `/v1/wallets*` ahora
  responden `404`.
- Mapeo (las 15 rutas siguen el mismo patrón):

| Antes | Ahora |
|---|---|
| `POST/GET /v1/wallets` | `POST/GET /v1/segregated-wallets` |
| `POST /v1/wallets/import` | `POST /v1/segregated-wallets/import` |
| `GET /v1/wallets/{id}` (+ `/balance`, `/deposits`, `/transactions`) | `GET /v1/segregated-wallets/{id}` (+ mismas subrutas) |
| `POST/GET /v1/wallets/{id}/sends` (+ `/{sendID}`, `/receipt`) | `POST/GET /v1/segregated-wallets/{id}/sends` (+ mismas subrutas) |
| `GET /v1/wallets/{id}/deposits/{depositID}/receipt` | `GET /v1/segregated-wallets/{id}/deposits/{depositID}/receipt` |
| `POST /v1/wallets/{id}/export` · `GET/POST .../auto-forward` | `POST /v1/segregated-wallets/{id}/export` · `GET/POST .../auto-forward` |

- El `receipt_url` de respuestas, webhooks y emails de comprobantes de
  envíos/depósitos de wallets ahora apunta al path nuevo.
- Por qué: el prefijo genérico `/v1/wallets` se confundía constantemente
  con las **wallets de depósito** del producto [crypto](https://docs.cbpayapp.com/es/guides/crypto).
  Esas no cambian y siguen viviendo en `/v1/crypto/wallets`.

**Agregado — Discriminador `type` en toda respuesta de wallet**

- Las wallets de depósito (`/v1/crypto/wallets`) ahora incluyen
  `type: "deposit"` y `receive_only: true`.
- Las wallets segregadas incluyen `type: "segregated"`.
- Úsalo para distinguir los dos productos de forma defensiva — nunca solo
  por la ruta.

### v1.59

**Agregado — Webhook `payin_expired`: cierre automático de cobros no pagados**

- Cuando un cobro activo (QR o checkout hosteado) vence o falla sin recibir
  el pago, el payin ahora pasa automáticamente de `pending` a `expired`
  (o `failed`) — antes podía quedar pendiente indefinidamente.
- Nuevo evento de webhook **`payin_expired`** con el `payin_id`, el estado
  final, el corredor y la referencia, para que cierres el cobro en tu
  sistema sin polling. Suscribible en `POST /v1/webhooks/subscriptions`.
- No se mueve dinero en ningún caso: para reintentar el cobro se crea un
  payin nuevo.

### v1.58

**Cambiado — Comprobantes, cartola y emails con diseño renovado**

- Todos los comprobantes PDF (`GET .../receipt`) estrenan un diseño de nivel
  bancario: encabezado con logo y N° de comprobante, icono del producto,
  monto destacado, detalle en dos columnas, franja "Documento verificable"
  con QR y pie institucional. El símbolo de la marca aparece como marca de
  agua sutil; las operaciones no completadas conservan la marca de agua de
  estado.
- La cartola PDF (`GET /v1/reports/statement?format=pdf`) suma tarjetas de
  resumen con iconos, sello de cuadratura verificada e iconos por sección;
  el Excel mantiene su estructura.
- Los emails (comprobantes, códigos de verificación y avisos de seguridad)
  comparten ahora una plantilla brandeada con encabezado y pie
  institucionales de tu organización.
- En los comprobantes de envíos fiat el banco del beneficiario se muestra
  SIEMPRE por nombre: si la operación se creó con el `bank_code` del
  catálogo, se resuelve automáticamente al nombre del banco.
- Sin cambios de API: mismas rutas, mismos shapes. Solo cambia el diseño de
  los documentos y correos.

### v1.57

**Agregado — Refresh tokens para sesiones de usuario**

- Todo login (contraseña, OTP, social, passkey, handoff y registro) ahora
  devuelve, junto al `access_token` de 24 horas, un **`refresh_token`**
  (`rt_…`) de un solo uso para renovar la sesión sin re-login:
  `POST /v1/auth/refresh` entrega un par nuevo y rota el token (30 días por
  rotación, tope absoluto de 90 días desde el login original). Detalle y
  reglas de seguridad en
  [Autenticación → Renovación de sesión](https://docs.cbpayapp.com/es/authentication#renovacion-de-sesion-refresh-tokens).
- **Rotación estricta y detección de robo**: canjear revoca el access token
  anterior del dispositivo; presentar un refresh token ya canjeado revoca la
  cadena completa y registra el evento `refresh_token_reuse` en
  `GET /v1/me/security/events`. Cerrar sesión, revocar sesiones o cambiar la
  contraseña también invalida los refresh tokens.
- Código de error nuevo: `401 invalid_refresh_token`. Las API keys `pk_` no
  cambian: no expiran ni usan refresh.

### v1.56

**Agregado — Ambiente de test (sandbox) con dinero simulado**

- Nuevo ambiente de **test** en `https://cryptobank.qbank.cl/platform`:
  la misma API, con todos los corredores atendidos por un simulador propio
  determinista — siempre disponible, sin depender de terceros. Las
  operaciones completan solas en segundos y los **valores mágicos**
  (montos `.99`/`.77`, beneficiario `REJECT`, OTP `000000`, etc.) fuerzan
  cada resultado alternativo. Guía completa en
  [Ambientes y pruebas](https://docs.cbpayapp.com/es/environment-testing).
- **API keys por ambiente**: test emite y acepta solo keys `pk_test_`;
  live solo `pk_`. Una key del otro ambiente devuelve `401` — imposible
  cruzar ambientes por error.
- Toda respuesta lleva el header **`CBPay-Environment`** (`test` | `live`)
  y `GET /healthz` expone `livemode`.
- **Switch test/live de un click**: `POST /v1/auth/environment-handoff`
  (live) emite un token de un solo uso (60s) que se canjea en
  `POST /v1/auth/handoff` (test) por una sesión del ambiente de test, con
  auto-provisión de la cuenta espejo si no existe.

## v1.55 · 9 versiones - 12 de julio de 2026

### v1.55

**Agregado — Historial auditable de screenings AML**

- `GET /v1/aml/screenings` y `GET /v1/aml/screenings/{screeningID}` listan y
  consultan cada screening AML (persona, empresa y rescreen) guardado localmente
  para auditoría — sujeto, riesgo, comisión y resultado completo.
- `POST /v1/aml/screenings` y `POST /v1/aml/rescreen` ahora exigen
  `idempotency_key` (las operaciones cobran comisión). Repetir con la misma clave
  devuelve el registro original con `idempotency_hit: true` sin cobrar dos veces.
- `PATCH /v1/aml/monitoring` guarda cada activación/desactivación en el mismo
  historial (`kind: monitoring`); `idempotency_key` es obligatoria cuando el
  estado cambia (habilitar cobra comisión).

### v1.54

**Agregado — Travel Rule en retiros on-chain (FATF R.16)**

- Los retiros crypto sobre el umbral configurado (default 1.000 USD)
  ahora exigen declarar el beneficiario antes de mover fondos:
  `wallet_type: "self_hosted"` + `beneficiary_name` para wallets propias,
  o `travel_address` + `beneficiary_name` para destinos en otra
  institución (el intercambio de datos ocurre en línea y la dirección de
  pago la entrega la institución receptora). Bajo el umbral nada cambia.
- La respuesta del retiro incluye `travel_rule_status`
  (`not_required` / `self_hosted_attested` / `approved`).
- Códigos de error nuevos: `travel_rule_required`,
  `travel_rule_beneficiary_required`, `travel_rule_address_mismatch`,
  `travel_rule_rejected`, `travel_rule_pending`,
  `travel_rule_incomplete_approval`, `travel_rule_unavailable`. Detalle en
  la [guía crypto](https://docs.cbpayapp.com/es/guides/crypto) y la
  [página de errores](https://docs.cbpayapp.com/es/errors).

### v1.53

**Agregado — Series banking en el historial de saldos**

- `GET /v1/balances/history` ahora incluye en `assets` las series diarias
  de las cuentas banking (`BANK_USD`, `BANK_EUR`), cada una en su propia
  moneda (2 decimales), listas para graficarlas como un filtro más junto a
  USDT/USDC/BTC/GOLD. Siguen fuera del agregado `total_usd`, que cubre
  solo los saldos operativos. Guía de
  [analytics](https://docs.cbpayapp.com/es/guides/analytics) actualizada.

### v1.52

**Agregado — Filtro por país en envíos y depósitos**

- `GET /v1/payouts` y `GET /v1/payins` aceptan el filtro `country`
  (ISO 3166-1 alfa-2, ej. `?country=MX`), combinable con `status`,
  `from`/`to` y la paginación. Guías de [payouts](https://docs.cbpayapp.com/es/guides/payouts-overview) y
  [payins](https://docs.cbpayapp.com/es/guides/payins) actualizadas.
- El bloque `fees` de `GET /v1/rates` ahora devuelve la configuración
  de comisiones **efectiva** (defaults de la organización resueltos
  contra los overrides de la cuenta). Antes una cuenta sin overrides
  veía `fees: []` aunque sus operaciones tuvieran costo; usa este
  bloque para cotizar la comisión exacta antes de crear la operación.

### v1.51

**Cambiado — Límites de wallets por tipo de cuenta**

- **Wallets de depósito**: toda cuenta — persona y empresa — mantiene
  exactamente **una wallet de depósito por par** soportado (`tron`/`usdt`,
  `eth`/`usdt`, `eth`/`usdc`), creadas gratis al registrarse. `POST
  /v1/crypto/wallets` queda solo para restaurar un par faltante; con el par
  ya creado responde `422 wallet_limit_reached` para cualquier tipo de
  cuenta (antes las empresas podían crear más).
- **Wallets segregadas**: ahora también disponibles para cuentas persona,
  con límite de **1 por par** red/activo (la segunda responde `422
  wallet_limit_reached`). Las empresas siguen sin límite. El error `403
  company_required` ya no aplica a wallets segregadas.
- Guías de [crypto](https://docs.cbpayapp.com/es/guides/crypto) y [wallets
  segregadas](https://docs.cbpayapp.com/es/guides/segregated-wallets), página de [personas y
  empresas](https://docs.cbpayapp.com/es/concepts/persons-companies) y
  [errores](https://docs.cbpayapp.com/es/errors) actualizadas.

### v1.50

**Agregado — Monitoreo transaccional continuo (controles de cumplimiento)**

- La plataforma ahora monitorea todas las operaciones en tiempo real con
  controles de cumplimiento de estándar bancario. Para la gran mayoría de
  los clientes esto es invisible: no cambia ningún flujo ni agrega latencia
  perceptible.
- Códigos de error nuevos documentados en [errores](https://docs.cbpayapp.com/es/errors): `403
  compliance_hold` (operación retenida por cumplimiento), `403
  geo_restricted` (jurisdicción no soportada) y `503
  compliance_check_unavailable` (verificación temporalmente no disponible —
  la operación no salió; reintenta con la misma clave de idempotencia).

### v1.49

**Agregado — Documentación en 3 idiomas (inglés por defecto)**

- Esta documentación ahora está disponible completa en **inglés** (idioma
  por defecto), **español** y **chino simplificado**. Cambia de idioma con
  el selector en la parte superior del sitio.
- La API Reference también existe en los tres idiomas (mismos endpoints y
  ejemplos; solo cambian las descripciones).
- La colección Postman y la guía compilada en Markdown se mantienen al día
  desde cualquier idioma del sitio.

### v1.48

**Agregado — Screening de wallets (riesgo AML de direcciones blockchain)**

- Producto nuevo: `POST /v1/screenings/addresses` evalúa cualquier dirección
  blockchain contra inteligencia on-chain global — sanciones, exposición a
  fondos ilícitos — y devuelve un nivel de riesgo `Low`/`Medium`/`High`/
  `Severe` con la evidencia completa. Comisión fija por scan
  (`address_screening`, con reembolso automático si falla) e idempotencia
  obligatoria. Historial con `GET /v1/screenings/addresses` (+`/{id}`).
- **Protección automática gratis**: los retiros on-chain evalúan el destino
  antes de firmar (riesgo severo ⇒ rechazo con reembolso completo) y los
  depósitos entrantes evalúan al remitente antes de acreditar (severo ⇒
  retenido en revisión de compliance; alto ⇒ se acredita con alerta).
- Webhooks nuevos: `crypto_deposit_held` y `crypto_deposit_alert`.
- Guía nueva: [Screening de wallets](https://docs.cbpayapp.com/es/guides/screenings).

### v1.47

**Agregado — Assets públicos por CDN (avatares, branding, QR de cobro)**

- **Avatares por CDN**: `avatar_url` (en `PUT /v1/me/avatar`, `GET /v1/resolve`
  y contactos) ahora es una **URL pública absoluta** que carga sin
  autenticación cuando la imagen está publicada en el CDN;
  `GET /v1/avatars/{accountID}` responde con un `302` hacia esa URL (los
  avatares legados se siguen sirviendo directo).
- **Branding con URLs**: `GET /v1/branding` suma `logo_url` y `symbol_url` —
  URLs públicas de CDN de los logos, para tematizar el front sin decodificar
  base64 (los campos `*_png_base64` se mantienen).
- **QR de payins**: los cobros QR (`POST /v1/payins`, método `qr`) exponen
  `qr_image_url`, el PNG del QR publicado en el CDN, además del base64
  `qr_image` de siempre. Ideal para mostrarlo con un `` directo.

Nada se rompe: todos los campos existentes se conservan; las URLs son
aditivas. Guías: [Perfil](https://docs.cbpayapp.com/es/guides/profile) y [Payins](https://docs.cbpayapp.com/es/guides/payins).

## v1.46 · 7 versiones - 11 de julio de 2026

### v1.46

**Agregado — Catálogos de compliance**

- Nuevo `GET /v1/aml/catalogs`: todos los catálogos para construir
  formularios de compliance y verificación (géneros, formas jurídicas por
  país, fuentes de ingreso/patrimonio, estándares de industria, países y
  subdivisiones ISO-3166). Antes esta data no estaba disponible en la API.

**Cambiado**

- El bloque `asset_prices` de `GET /v1/rates` y `GET /v1/rates/history` ya
  no incluye el campo interno `source`; usa `settlement_grade` y
  `updated_at` para saber si un precio es ejecutable y qué tan fresco está.

Guía: [AML screening](https://docs.cbpayapp.com/es/guides/aml).

### v1.45

**Agregado — Toda cuenta nace con sus wallets de depósito**

- Al crear una cuenta (persona o empresa) se aprovisionan automáticamente y
  **sin costo** sus tres wallets de depósito crypto: `tron`/`usdt`,
  `eth`/`usdt` y `eth`/`usdc`. Apenas registrada, `GET /v1/crypto/wallets`
  ya devuelve las tres direcciones (la provisión corre en segundo plano;
  si consultas en el mismo segundo puede tardar unos instantes).
- `POST /v1/crypto/wallets` queda para wallets **adicionales** (empresas);
  las personas ya tienen ocupado el cupo de cada combinación desde el
  registro. Las cuentas creadas antes de este cambio fueron completadas con
  las wallets que les faltaban.

**Cambiado**

- El registro público de cuentas ahora tiene límite de velocidad por IP
  (`429 too_many_attempts`).

Guía: [crypto](https://docs.cbpayapp.com/es/guides/crypto).

### v1.44

**Agregado — Trazabilidad total: banking en la cartola, comisiones desglosadas y custodia de wallets**

- **Cartola más completa**: nuevas secciones `card_transactions` (compras
  con tarjeta), `swaps` (conversiones de saldo) y `banking_operations`
  (operaciones bancarias). Si usas Banking, tus cuentas bancarias cuadran
  como saldos espejo `BANK_USD`/`BANK_EUR` en la sección `assets`.
- **Comisiones desglosadas**: payouts, payins y retiros crypto ahora
  separan la comisión en `fee_percent` y `fee_fixed` (suman exacto el
  `fee`); los cargos standalone llevan `fee_model: "fixed"` y se etiquetan
  **Fixed Com** en el PDF/Excel.
- **Comprobantes nuevos**: `GET /v1/banking/operations/{id}/receipt`,
  `GET /v1/wallets/{walletID}/sends/{sendID}/receipt` y
  `GET /v1/wallets/{walletID}/deposits/{depositID}/receipt`. El webhook
  `banking_operation_status_changed` ahora incluye `receipt_url`.
- **Custodia de wallets segregadas**: campo `custody` (`cbpay` | `client`)
  en cada wallet; la plataforma sincroniza la actividad on-chain completa y
  emite los webhooks `wallet_external_movement` (movimiento firmado por
  fuera, esperable en custodia `client`) y
  `wallet_key_compromise_suspected` (alarma crítica).
- **Analytics**: `sections.banking.volume` (dinero movido por tus cuentas
  bancarias, que también suma al `gross_volume`),
  `sections.verifications.fees_by_kind` (gasto KYC vs KYB por separado),
  `sections.adjustments` y `deposits.wallet_fees_usd`.
- **Contabilidad garantizada por wallet** (custodia `cbpay`): cuadratura de
  vida completa en la cartola y `funding_sources` (atribución FIFO
  depósito→envío) en el detalle de cada envío. Los saldos espejo `BANK_*`
  también aparecen en `GET /v1/balances` con `custody: "banking"`.

Guías: [cartola](https://docs.cbpayapp.com/es/guides/statement), [banking](https://docs.cbpayapp.com/es/guides/banking),
[wallets segregadas](https://docs.cbpayapp.com/es/guides/segregated-wallets),
[comprobantes](https://docs.cbpayapp.com/es/guides/receipts) y [analytics](https://docs.cbpayapp.com/es/guides/analytics).

### v1.43

**Agregado — Series históricas para tu dashboard**

- **`GET /v1/rates/history`**: la evolución de las tasas de cambio de tu
  cuenta (punta payout y payin por punto), con granularidad `day` u `hour`,
  y `change_pct` con signo por moneda — listo para el gráfico de tasas con
  su badge "+3.4% / −3.0%". Incluye las series de referencia USD de BTC y
  GOLD.
- **`GET /v1/balances/history`**: la evolución diaria de tus saldos — una
  serie por asset con el saldo de cierre de cada día (sin huecos), la serie
  agregada en USD valorizada al precio histórico de cada día, las
  entradas/salidas del período y el snapshot actual — todo lo necesario
  para la tarjeta de saldo con gráfico.
- El historial de tasas nace con un backfill de ~90 días de tasas diarias y
  se registra continuamente hacia adelante.

Ejemplos completos en [analytics](https://docs.cbpayapp.com/es/guides/analytics).

### v1.42

**Agregado — Comprobantes PDF con verificación de autenticidad**

- Todo producto transaccional tiene su **comprobante PDF brandeado**:
  `GET .../receipt` en payouts, payins, transferencias, retiros y depósitos
  crypto (`deposit_id` nuevo en `GET /v1/crypto/transactions`), swaps y
  compras con tarjeta. Idiomas `?lang=es|en`.
- **`receipt_url`** en toda respuesta de esos productos y en los webhooks de
  estados finales: el front nunca construye la URL a mano.
- **Verificación pública de autenticidad**: cada PDF lleva un código firmado
  con QR que abre `GET /verify/receipts/{code}` (sin credenciales) — JSON
  para APIs y página web brandeada para navegadores, siempre con el estado y
  monto **reales y vigentes**, sin datos personales del beneficiario.
- Los comprobantes de operaciones **no completadas** llevan marca de agua
  diagonal ("EN PROCESO" / "FALLIDA"): un PDF en tránsito jamás pasa por
  prueba de pago.
- **Email automático** con el PDF adjunto al llegar la operación a estado
  final, con opt-out por cuenta (`PATCH /v1/me` con `receipt_emails: false`).

**Agregado — Branding**

- `GET /v1/branding`: el branding efectivo de la plataforma (logo, colores,
  nombre) para que el front white-label se auto-tematice desde la API.

**Cambiado**

- La [cartola](https://docs.cbpayapp.com/es/guides/statement) PDF ahora sale con el **logo real** de la
  marca y tipografía Inter (antes wordmark tipográfico), y el Excel incluye
  el logo en la hoja resumen.

Guía completa en [comprobantes](https://docs.cbpayapp.com/es/guides/receipts).

### v1.41

**Agregado — Wallets segregadas (solo cuentas empresa)**

- Wallets on-chain con **saldo propio** (fuera del ledger): crear
  (`POST /v1/wallets`), listar y ver detalle, **importar** una wallet externa
  con su llave (`POST /v1/wallets/import`), **exportar** la llave privada
  (`POST /v1/wallets/{id}/export`, custodia compartida) y **enviar** crypto
  directo desde la wallet (`POST /v1/wallets/{id}/sends`).
- Consulta on-chain en vivo: `GET .../balance` (incluye gas), `.../deposits`
  y `.../transactions`; **auto-forward** configurable (`GET`/`POST
  .../auto-forward`).
- El **gas** de los envíos corre por el cliente: sin gas el envío responde
  `422 insufficient_gas`. Import y export exigen sesión de usuario con 2FA.
- Fees nuevos: `wallet_import`, `wallet_export`, `wallet_send`.
- Webhooks nuevos: `wallet_deposit_received`, `wallet_send_status_changed`,
  `wallet_key_exported`. Service flag nuevo: `wallets`.
- La [cartola](https://docs.cbpayapp.com/es/guides/statement) y el [dashboard](https://docs.cbpayapp.com/es/guides/analytics)
  incluyen una sección de wallets segregadas.

Guía completa en [wallets segregadas](https://docs.cbpayapp.com/es/guides/segregated-wallets).

### v1.40

**Agregado — Perfil, credenciales y seguridad de la cuenta**

- **Contraseña**: cambio self-service (`POST /v1/me/password`, revoca las
  demás sesiones) y recuperación por código
  (`POST /v1/auth/password/forgot` → `POST /v1/auth/password/reset`) al email
  o al teléfono verificado. Forgot siempre responde 200 (no revela si la
  cuenta existe).
- **Email de login**: cambio verificado (`POST /v1/me/email/change` →
  `confirm` con el código enviado al email **nuevo**) y verificación del
  actual (`POST /v1/me/email/verify`).
- **Alias permanente** (`PUT /v1/me/alias`) y **QR de perfil**
  (`GET /v1/me/qr`): identifican tu cuenta para **recibir** transferencias.
  Las transferencias aceptan `to_alias` y `to_qr_token`; `GET /v1/resolve`
  muestra una vista previa del destinatario antes de enviar.
- **Foto de perfil**: `PUT`/`DELETE /v1/me/avatar` y `GET /v1/avatars/{id}`.
- **2FA self-service** (`GET`/`PUT /v1/otp/preferences`): activa y elige el
  canal por acción — ahora también **email** y **app autenticadora (TOTP)**
  además de SMS/WhatsApp. Puedes endurecer libremente; relajar exige
  verificación.
- **App autenticadora (TOTP)**: `POST /v1/me/totp/enroll` (QR) →
  `confirm` (entrega 10 códigos de respaldo de un solo uso), `DELETE`, y
  `POST /v1/me/totp/recovery-codes` para regenerarlos.
- **Passkeys (WebAuthn)**: inicio de sesión sin contraseña con la biometría
  del dispositivo (Face ID, Touch ID, Windows Hello, llaves). Registro
  (`/v1/me/passkeys/register/begin|finish`), gestión (`GET`, `DELETE`) y
  login (`/v1/auth/passkey/login/begin|finish`).
- **Sesiones y actividad**: `GET /v1/me/sessions` + revocar una o todas, y
  `GET /v1/me/security/events` (historial de seguridad de la cuenta).
- Avisos por email ante eventos sensibles (cambio de contraseña o email,
  alta/baja de un factor).

## v1.39 · 7 versiones - 10 de julio de 2026

### v1.39

**Agregado — Identidad verificada reutilizable (KYC/KYB unificado)**

- La verificación KYC/KYB aprobada de un cliente pasa a ser su **identidad
  única** dentro de CBPay: sus datos y documentos se reutilizan en los
  demás productos sin volver a tipearlos ni re-subirlos. Guía:
  [identidad reutilizable](https://docs.cbpayapp.com/es/guides/kyc#una-sola-verificacion-para-todo-identidad-reutilizable).
- **Tarjetas**: la primera emisión de tu cuenta completa la identidad y los
  documentos del titular **desde tu verificación aprobada** — solo envías
  `occupation` y `salary_usd`. Los campos explícitos siguen ganando.
- **Informe de compliance (KYB)**: `GET /v1/kyb/submissions/{id}/report`
  descarga el informe de compliance firmado (PDF) de la verificación.

**Cambiado — Breaking**

- **`POST /v1/banking/third-parties`** ahora exige `verification_id` de una
  verificación **aprobada** del tercero. El `type` sale del kind (KYC ⇒
  INDIVIDUAL, KYB ⇒ COMPANY), la identidad se completa sola y los
  documentos ya validados se re-entregan al proveedor bancario
  (`documents_synced`). Los terceros existentes siguen operando.
- **`POST /v1/cards`** para personas designadas (cuentas empresa) ahora
  exige `cardholder.verification_id` del KYC **aprobado** de esa persona;
  su identidad y documentos salen de la verificación.
- Errores nuevos: `422 verification_required`,
  `422 verification_not_approved`, `422 verification_kind_mismatch`,
  `422 verification_invalid`.

### v1.38

**Agregado — Resumen de cuenta (analytics) + usuarios banking de terceros**

- **`GET /v1/analytics/summary`**: en una sola llamada, todas las series y
  estadísticas de tu cuenta para armar tu dashboard — volumen bruto
  (in/out), transacciones y usuarios nuevos por período (día/semana/mes,
  con comparativa vs el período anterior), vista global por país, y una
  sección por CADA servicio (payouts, payins, depósitos, retiros,
  transferencias, swaps, tarjetas, banking, KYC/KYB, AML, contactos) con
  sus dimensiones (país, moneda, método, estado, chain, comercio). Además
  `spending` (lo que consumiste en fees por servicio) y `balances`
  valorizados en USD. Guía nueva: [Resumen de tu cuenta](https://docs.cbpayapp.com/es/guides/analytics).
- **Usuarios banking de terceros (solo empresas)**: `POST/GET
  /v1/banking/third-parties` (+documentos, submit, cuentas, saldo) para dar
  de alta a tus clientes finales como usuarios banking separados, con su
  identidad/KYC y cuentas a su nombre. Aislados por cuenta.
- **Límite nuevo**: las cuentas persona pueden tener máximo 1 cuenta
  bancaria (`409 banking_account_limit`).

### v1.37

**Cambiado — Tasas de Bolivia y Venezuela**

- Las tasas USD→BOB y USD→VES de `GET /v1/rates` ahora reflejan el mercado
  con el que realmente operamos tus pagos (antes se publicaba una tasa de
  referencia que no correspondía al valor aplicado).
- Si en algún momento una de esas tasas no está disponible, el país no
  aparece en `GET /v1/rates` y las operaciones en esa moneda responden
  `422 currency_not_supported` hasta que vuelva — nunca cotizamos con una
  tasa incorrecta. Te recomendamos consultar `GET /v1/rates` (o suscribirte
  al webhook de tasas) antes de cotizar pagos en `BOB` o `VES`.

### v1.36

**Agregado — Swaps: conversión entre tus saldos**

- Nuevo producto `swaps`: convierte entre `USDT`, `USDC`, `BTC` y `GOLD`
  al instante y sin que la plata salga de tu cuenta — cualquier par,
  incluido `BTC` ↔ `GOLD` directo. `POST /v1/swaps` (síncrono, con
  `idempotency_key`), `GET /v1/swaps/quote` (cotización indicativa gratis)
  y `GET /v1/swaps` (+`/{id}`) para el historial.
- La tasa cotizada es la tasa de ejecución de tu cuenta: cotizado =
  recibido, sin comisiones aparte. Precios de BTC/GOLD en vivo (si el
  precio no está fresco, el swap se rechaza con `503 pricing_unavailable`).
- Las conversiones que tocan BTC/GOLD comparten los límites por operación
  y de volumen 24 h con payouts y compras con tarjeta
  (`GET /v1/settlement`). Guía nueva: [Swaps](https://docs.cbpayapp.com/es/guides/swaps).

### v1.35

**Agregado — Contactos y envío por teléfono**

- **Libreta de contactos** (`/v1/contacts`): CRUD completo con búsqueda y
  favoritos. Cada envío (transferencia, payout, retiro crypto) **guarda su
  destino como contacto automáticamente** — deduplicado; opt-out con
  `"save_contact": false`.
- **Import de la agenda del celular** (`POST /v1/contacts/import`, hasta
  1.000 por request): normaliza los teléfonos a E.164 y te dice qué
  contactos **ya tienen CBPay** (`has_cbpay`, match solo dentro de tu
  operador).
- **Transferir por teléfono**: `POST /v1/transfers` acepta `to_phone`
  (solo cuentas con teléfono **verificado por OTP**; ambigüedad responde
  `422 recipient_ambiguous`) y `to_contact_id`.
- **Envío rápido a contactos**: `beneficiary_contact_id` en payouts (usa el
  beneficiario guardado del contacto) y `to_contact_id` en retiros crypto
  (usa su dirección guardada). Guía nueva:
  [Contactos](https://docs.cbpayapp.com/es/guides/contacts).

### v1.34

**Agregado — Verificación de identidad KYC/KYB (wizard hosteado, documentos con OCR y prueba de vida)**

- **Onboarding obligatorio**: toda cuenta nueva debe aprobar su verificación
  de identidad (persona ⇒ KYC, empresa ⇒ KYB) antes de operar. Hasta
  entonces solo puede **fondear** (payins, depósitos crypto, transferencias
  entrantes) y leer; el resto responde `403 verification_required`. Pide tu
  link con `POST /v1/me/verification/link` y consulta tu estado con
  `GET /v1/me/verification` — la aprobación actualiza tu `kyc_status`
  automáticamente. Las cuentas existentes quedaron aprobadas.
- **Verificación de terceros (solo cuentas empresa)**: genera links
  hosteados (`POST /v1/kyc/links`, `POST /v1/kyb/links`) o envía los datos
  por API (`POST /v1/{kyc,kyb}/submissions`), sube documentos con presign +
  OCR y cierra la prueba de vida con liveness links. Comisiones fijas
  nuevas `kyc_verification` / `kyb_verification` cobradas al crear (con
  `idempotency_key` obligatoria y reembolso automático si falla).
- 7 webhooks nuevos: `kyc/kyb_verification_status_changed`,
  `kyc/kyb_link_completed`, `kyc/kyb_document_validated`,
  `kyc_liveness_completed`. Guía completa en
  [Verificación KYC y KYB](https://docs.cbpayapp.com/es/guides/kyc).

**Cambiado (BREAKING) — El screening pasa a AML**

- `POST /v1/kyc`, `POST /v1/kyc/rescreen` y `PATCH /v1/kyc/monitoring` se
  **eliminaron**: el screening contra listas ahora vive en
  `POST /v1/aml/screenings`, `POST /v1/aml/rescreen` y
  `PATCH /v1/aml/monitoring` (misma semántica y comisiones `compliance_*`).
  El error `no_kyc` pasa a `no_screening` y el screening ya no toca tu
  `kyc_status`. Nuevo webhook `aml_screening_updated` y nuevo service flag
  `aml` (el flag `kyc` ahora gatea la verificación de identidad). Guía:
  [AML screening](https://docs.cbpayapp.com/es/guides/aml).

### v1.33

**Corregido — Catálogo de bancos sin `method` en países con varios métodos**

- `GET /v1/payouts/banks?country=VE` respondía `400` pidiendo `method`, y
  `?country=BO` respondía `400 payout_corridor_unsupported`. Ahora el
  catálogo **sin `method` devuelve la unión de los bancos de todos los
  métodos del país** (deduplicada por código), como promete esta
  documentación; con `method` se acota al canal específico (parámetro
  documentado en la referencia).

## v1.32 · 7 versiones - 9 de julio de 2026

### v1.32

**Agregado — Compras con tarjeta desde BTC y GOLD (conversión al momento)**

- `spending_asset` ahora acepta también **BTC y GOLD**: las compras se
  convierten con el **precio efectivo del momento de cada evento** (el
  mismo del bloque `settlement` de `GET /v1/rates`).
- **Autorización**: se reserva el equivalente más un pequeño colchón (no es
  un cobro; se devuelve al liquidar). Si el precio de ejecución no está
  disponible, la compra se declina con `pricing_unavailable` — nunca se
  convierte con un precio no confiable.
- **Liquidación**: el monto final se re-cotiza al precio del momento de la
  captura y el sobrante del colchón vuelve solo. **Anulación** de una
  autorización: devolución del monto exacto, sin conversión.
  **Devoluciones/ajustes** posteriores: re-convertidos al precio del
  momento del evento (tu saldo asume la variación del precio).
- Las compras BTC/GOLD comparten los límites de assets volátiles de la
  cuenta con los payouts: por operación (`settlement_limit_exceeded`) y
  volumen 24 h (`settlement_daily_limit_exceeded`).

### v1.31

**Agregado — Elige desde qué saldo gastan tus tarjetas (USDT o USDC)**

- Cada tarjeta ahora tiene un **asset de gasto** (`spending_asset`): sus
  compras se debitan del saldo USDT o USDC de la cuenta, 1:1 con el USD y
  sin comisión de conversión. USDT por defecto (comportamiento idéntico al
  histórico).
- Defínelo al crear la tarjeta (`spending_asset` en `POST /v1/cards`) o
  cámbialo cuando quieras con `PATCH /v1/cards/{cardID}`. El cambio aplica
  solo a compras futuras: las autorizaciones en vuelo conservan (y
  devuelven a) el asset con el que debitaron.
- Las transacciones de tarjeta ahora exponen `spend_asset` y
  `spend_amount` (el saldo y monto realmente debitados); `amount_usd` /
  `amount_usdt` siguen siendo el valor USD de referencia. Los límites por
  tarjeta siguen midiéndose en USD.
- Errores nuevos: `400 spending_asset_unavailable` (BTC/GOLD no están
  disponibles para compras con tarjeta) y rechazos de autorización
  `spending_asset_disabled` si tu operador deshabilita el asset.

### v1.30

**Cambiado — Endurecimiento del settlement multi-asset**

- Los pagos desde BTC/GOLD ahora tienen, además del límite por operación,
  un **tope de volumen en 24 h móviles por cuenta** (`422
  settlement_daily_limit_exceeded`). Lo ves en `GET /v1/settlement` como
  `volatile_daily_limit_usdt`.
- Las comisiones de **tarjetas** (emisión, cancelación y mensualidad) ahora
  también se debitan desde tu saldo de settlement predeterminado, igual que
  el resto de los servicios. Las **compras** con tarjeta siguen liquidando
  en USDT.

### v1.29

**Agregado — Paga payouts y servicios desde cualquier saldo (settlement multi-asset)**

- Los payouts y las comisiones de servicios (KYC, creación de wallets,
  banking) ahora pueden debitarse desde **cualquiera de tus cuatro saldos**
  (USDT, USDC, BTC, GOLD). El pricing sigue cotizándose en USDT; el total
  se traduce al asset elegido con el precio efectivo de settlement del
  momento. Detalle en el
  [modelo de dinero](https://docs.cbpayapp.com/es/concepts/money-model#elige-desde-que-saldo-pagas).
- Nuevo `GET/PUT /v1/settlement`: define el **saldo predeterminado** de tu
  cuenta (`default_settlement_asset`). Override puntual por operación con
  `settlement_asset` en `POST /v1/payouts` y en el confirm de QR.
- La respuesta del payout ahora registra `settlement_asset`,
  `settlement_amount` (el monto exacto debitado, que es también el que se
  reembolsa si falla — nunca se re-cotiza) y `settlement_rate`.
- `GET /v1/rates` suma un bloque `settlement` con el precio efectivo por
  asset habilitado, y `asset_prices` ahora trae `source`, `updated_at` y
  `settlement_grade` (si el precio está apto para ejecutar).
- Errores nuevos: `503 pricing_unavailable` (precio de ejecución de
  BTC/GOLD no disponible), `400 settlement_asset_disabled`,
  `400 invalid_settlement_asset` y `422 settlement_limit_exceeded`
  (límite por operación de los assets volátiles).

### v1.28

**Cambiado — Referencia corta en la transferencia anunciada**

- `POST /v1/payins` con `method: "bank_transfer"` ahora devuelve una
  `reference` **corta de 12 caracteres alfanuméricos** (ej.
  `CBW4N8R2T6P9`) en vez del UUID: los conceptos bancarios tienen límites
  duros (en Paraguay/SIPAP el máximo es 20 caracteres sin caracteres
  especiales) y el UUID no cabía.
- El match automático acepta la referencia nueva **y** sigue aceptando el
  UUID de los anuncios antiguos — los payins `pending` existentes no se
  ven afectados. El respaldo por monto+moneda no cambia.
- `GET /v1/payins` y el detalle muestran la referencia de anuncio en
  `reference` mientras el payin está `pending`.

### v1.27

**Agregado — Payins en Paraguay (transferencia anunciada)**

- Nuevo corredor de cobro `PY`/`PYG`/`bank_transfer`: anuncia el depósito
  con `POST /v1/payins`, tu pagador transfiere (SIPAP o transferencia
  interna del banco receptor) con la `reference` en el concepto, y el
  abono llega automático en USDT a tu `payin_rate`, como en todos los
  países. Guía en [payins](https://docs.cbpayapp.com/es/guides/payins).
- Los guaraníes no usan decimales: anuncia el **monto entero exacto**
  (ej. `"596000"`). El match de respaldo por monto+moneda aplica igual.
- El corredor aparece en `GET /v1/payins/methods` con `delivery: polling`.

### v1.26

**Agregado — Saldos virtuales multi-moneda (USDT, USDC, BTC, GOLD)**

- Cada cuenta ahora mantiene **cuatro saldos virtuales independientes**:
  `USDT` (la moneda operativa), `USDC`, `BTC` (8 decimales, satoshis) y
  `GOLD` (gramos de oro fino, 6 decimales, con respaldo en custodio).
  Nunca se mezclan ni se convierten automáticamente. Detalle en
  [modelo de dinero](https://docs.cbpayapp.com/es/concepts/money-model).
- **`GET /v1/balances`** devuelve siempre los cuatro saldos (con ceros si
  no has operado esa moneda) y `GET /v1/movements` filtra por moneda con
  `?asset=`.
- **Transferencias internas multi-moneda**: `POST /v1/transfers` acepta
  `asset` (`USDT` default, `USDC`, `BTC`, `GOLD`) — siempre entre saldos de
  la **misma moneda**, sin conversión y sin comisión.
- **USDC on-chain**: crea wallets `eth`/`usdc`, deposita y retira USDC por
  Ethereum. Cada depósito acredita el saldo de su propio activo. Guía en
  [crypto](https://docs.cbpayapp.com/es/guides/crypto).
- **Precios de referencia**: `GET /v1/rates` incluye `asset_prices` con el
  precio USD referencial de cada moneda (BTC por unidad, GOLD por gramo) —
  solo para valorizar, sin conversión ni spread.
- **Cartola multi-moneda**: nueva sección `assets` con la conciliación
  independiente de cada saldo no-USDT (inicial/entradas/salidas/final y su
  flag `balanced`), también en el PDF y el Excel.
- Los payouts, payins, tarjetas y comisiones de servicios siguen operando
  **exclusivamente contra el saldo USDT**.

## v1.25 · 8 versiones - 8 de julio de 2026

### v1.25

**Agregado — Login social (Google, Apple, Microsoft, Meta)**

- **Registro e inicio de sesión sin contraseña** con Google, Apple,
  Microsoft y Facebook por token exchange: tu front obtiene la credencial
  con el SDK del proveedor y la intercambias en `POST /v1/auth/oauth` por la
  sesión CBPay. Guía completa en [login social](https://docs.cbpayapp.com/es/guides/social-login).
- **Endpoints nuevos**: `POST /v1/auth/oauth` (login + registro unificado),
  `GET /v1/auth/oauth/providers` (proveedores habilitados, público),
  `GET/POST /v1/me/identities` y `DELETE /v1/me/identities/{provider}`
  (vincular/desvincular proveedores desde la sesión).
- **Integra el 2FA**: si la cuenta exige OTP en login, el login social
  también devuelve `otp_required` + `pending_token`.
- **Multi-método**: una misma cuenta puede tener contraseña y varios
  proveedores; el auto-vínculo por email solo ocurre si el proveedor lo
  entrega verificado.
- Códigos de error nuevos en el [catálogo](https://docs.cbpayapp.com/es/errors): `invalid_provider`,
  `provider_not_configured`, `invalid_credential`, `email_conflict`,
  `identity_taken`, `last_login_method`.

**Corregido**

- El sello de "Colección actualizada" en la página de Postman ahora muestra
  correctamente hace cuánto se actualizó (antes quedaba un indicador vacío).

### v1.24

**Agregado — OTP/2FA por SMS y WhatsApp**

- **Verificación en dos pasos para acciones sensibles**: tu operador puede
  exigir un código de un solo uso (por SMS o WhatsApp) antes de login,
  payouts, retiros crypto, transferencias, pagos bancarios, revelar una
  tarjeta, emitir API keys, agregar miembros o cambiar el teléfono. Guía
  completa en [seguridad y 2FA](https://docs.cbpayapp.com/es/security-2fa).
- **Endpoints nuevos**: `POST /v1/otp/challenges` (envía el código),
  `POST /v1/otp/challenges/{id}/verify` (devuelve el `otp_token` de un solo
  uso para el header `X-OTP-Token`), `GET /v1/otp/challenges` (+ detalle) y
  `GET /v1/otp/settings` (tu política efectiva).
- **Login en dos pasos**: con OTP activo en `login`, `POST /v1/auth/login`
  devuelve `otp_required: true` + `pending_token`, y la sesión se emite en
  `POST /v1/auth/login/otp`.
- **Solo sesiones de usuario**: las API keys `pk_` quedan exentas — tus
  integraciones server-to-server no cambian.
- Códigos de error nuevos en el [catálogo](https://docs.cbpayapp.com/es/errors): `otp_required`,
  `otp_invalid`, `phone_required`, `phone_binding_cooldown`,
  `too_many_attempts` y más.

### v1.23

**Documentación — persona vs empresa y guías unificadas**

- **Nueva página [personas y empresas](https://docs.cbpayapp.com/es/concepts/persons-companies)**:
  TODAS las diferencias entre los dos tipos de cuenta (wallets, tarjetas,
  miembros, KYC/KYB) en una sola tabla, con los errores que delata cada
  límite.
- **Guía de tarjetas reorganizada por tipo de cuenta**: pestañas
  "Cuenta persona" y "Cuenta empresa", cada una con su flujo completo
  (primera tarjeta, siguientes, y para empresas la emisión corporativa y
  para empleados) — ya no hay que armar el flujo leyendo notas sueltas.
- **Ejemplos por país de vuelta en sus guías**: los requests/responses por
  corredor de payouts y payins viven otra vez DENTRO de la guía de cada
  producto (una sola página por producto, sin saltar a una referencia
  aparte). Las URLs antiguas redirigen.
- **Postman con frescura en vivo**: la página Postman ahora muestra hace
  cuánto se actualizó la colección (segundos/minutos/días), además de la
  fecha y la versión.
- El [MD compilado](https://docs.cbpayapp.com) incluye ahora la referencia
  completa de endpoints y la versión de la documentación.

### v1.22

**Documentación — rediseño completo del sitio**

- **Navegación nueva**: Comenzar → Conceptos → Flujos de integración →
  Productos → Integración → Recursos, con icono por página y breadcrumbs.
- **Páginas nuevas**: [ambiente y pruebas](https://docs.cbpayapp.com/es/environment-testing) (túnel
  para webhooks en local + checklist de go-live),
  [servicios habilitados](https://docs.cbpayapp.com/es/concepts/services),
  [estados y ciclo de vida](https://docs.cbpayapp.com/es/concepts/statuses) (incluye el catálogo de
  `status_code` de payouts fallidos),
  [movimientos y conciliación](https://docs.cbpayapp.com/es/concepts/movements-reconciliation) y
  [flujos de integración](https://docs.cbpayapp.com/es/flows) con diagramas end-to-end.
- **Payouts y payins divididos**: guía general + referencia por país con el
  request y response real de cada corredor.
- **Guías ampliadas**: quickstart cierra el ciclo con webhooks; perfil
  (`PATCH /v1/me`) y miembros con roles; tabla completa de endpoints con
  idempotencia; schedule de reintentos de webhooks; tiempos de confirmación
  on-chain; cuentas banking en EUR; errores de banking en el catálogo; FAQ
  con límites, cancelaciones y conciliación.
- **Tarjetas: cuándo se envía el `cardholder`, aclarado.** La guía y el
  spec ahora explican que la **primera emisión** de una cuenta crea y
  verifica al titular (datos completos + documentos obligatorios) y que
  las tarjetas **siguientes** lo reutilizan sin pedir datos — antes el
  ejemplo mínimo daba a entender que nunca se pedían.

### v1.21

**Agregado**

- **`payin_rate` en `GET /v1/rates`**: cada país ahora entrega tus dos
  tasas — `rate` para payouts (dispersiones) y `payin_rate` para payins
  (cobros/depósitos fiat). Cotizado = acreditado, siempre.

**Cambiado**

- **Pricing de payins igual que payouts**: el pricing FX de un payin vive
  en tu `payin_rate` (la conversión del abono se hace exactamente a esa
  tasa) y la comisión de payin pasa a ser un **fijo por operación** — sin
  porcentajes aparte. El campo `fx_rate` de cada payin registra la tasa
  aplicada. Ver [comisiones](https://docs.cbpayapp.com/es/concepts/fees) y la
  [guía de payins](https://docs.cbpayapp.com/es/guides/payins).
- La conversión de abonos redondea hacia abajo al micro-USDT (los débitos
  siguen redondeando hacia arriba), con diferencia máxima de 1 micro-USDT.

**Documentación**

- **KYC/KYB: referencia completa de campos de identidad.** El objeto
  `customer` siempre aceptó muchos más campos opcionales de los que
  mostraban los ejemplos (fecha de nacimiento, nacionalidades, documentos
  con país emisor, alias, domicilios, datos registrales de empresa…) y
  enviarlos hace el screening más preciso. La
  [guía de KYC](https://docs.cbpayapp.com/es/guides/kyc) ahora documenta todos los campos, con
  ejemplos de identidad completa y la regla de deduplicación.

### v1.20

**Agregado**

- **Catálogo de tarjetas**: `GET /v1/cards/catalog/occupations` y
  `GET /v1/cards/catalog/business-activities` (buscables con `?q=`) para
  poblar selectores. Al designar una persona, `occupation` debe ser un
  **código** del catálogo; para empresa, `kind_of_business` también. Un valor
  fuera de catálogo se rechaza con `400 invalid_occupation` /
  `400 invalid_kind_of_business` antes de tocar el emisor. Ver la
  [guía de tarjetas](https://docs.cbpayapp.com/es/guides/cards).

### v1.19

**Agregado**

- **`GET /v1/services`**: mapa efectivo de los servicios habilitados para tu
  cuenta (`payouts`, `payins`, `transfers`, `crypto`, `banking`, `kyc`,
  `cards`) — úsalo para decidir qué mostrar en tu UI. Los servicios se
  habilitan por cuenta según tu acuerdo comercial; si uno está apagado, sus
  acciones responden el nuevo error `403 service_disabled` (las lecturas y
  el dinero en tránsito nunca se bloquean).

### v1.18

**Agregado**

- **Tarjetas virtuales y físicas** que gastan directo del saldo USDT de la
  cuenta, sin prefondeo: cada compra se autoriza en tiempo real contra el
  saldo disponible y los límites de la tarjeta. Personas: 1 virtual + 1
  física; empresas: ilimitadas, propias o para personas designadas (ej.
  empleados). Nuevos endpoints `POST/GET /v1/cards`,
  `GET/PATCH /v1/cards/{id}` (límites y congelar/descongelar),
  `POST /v1/cards/{id}/activate|cancel|reveal` y
  `GET /v1/cards/{id}/transactions`. Ver la
  [guía de tarjetas](https://docs.cbpayapp.com/es/guides/cards).
- **Nuevos servicios facturables** (fijos, configurables, pueden ser 0):
  `card_creation_virtual`, `card_creation_physical`, `card_monthly` (si no
  hay saldo, la tarjeta se congela — sin deuda) y `card_cancellation`.
- **Nuevos webhooks** `card_transaction` (autorizada/anulada/ajustada) y
  `card_status_changed` (cambios de estado, incluido el congelamiento
  automático).
- **Nuevos tipos de movimiento** en el ledger: `card_debit`, `card_refund`,
  `card_fee`, `card_fee_refund`.

## v1.17 · 16 versiones - 7 de julio de 2026

### v1.17

**Agregado**

- **Chile: página de pago hosted (`method: "fintoc"`)** en
  `POST /v1/payins`. La respuesta trae una `payment_url` que el pagador
  abre para transferir desde **cualquier banco o billetera chilena** (Banco
  Estado, Santander, Mach, Tenpo, Mercado Pago, entre otros); el
  depósito se detecta, valida y acredita automáticamente en USDT con el
  webhook `payin_credited` de siempre. Soporta `idempotency_key` opcional:
  un reintento devuelve el mismo payin y la misma URL sin abrir otra sesión
  de pago. Ver la [guía de payins](https://docs.cbpayapp.com/es/guides/payins).

### v1.16

**Agregado**

- **Filtros de fecha `from`/`to` en todos los listados**: `/v1/movements`,
  `/v1/payouts`, `/v1/payins` y `/v1/crypto/transactions` ahora aceptan
  `from`/`to` (YYYY-MM-DD, UTC, inclusive), además de la paginación de
  siempre (`page`, `page_size` hasta 200). Fechas inválidas devuelven
  `400 invalid_range`.
- **Consulta de transferencias**: `GET /v1/transfers` (lista con
  paginación y fechas) y `GET /v1/transfers/{id}` — antes solo se podían
  crear.
- **Listar suscripciones de webhook**: `GET /v1/webhooks/subscriptions`.
- **Idempotencia en cobros activos**: `POST /v1/payins/collect` ahora exige
  `idempotency_key` (ejecuta un cargo real; un reintento nunca vuelve a
  cobrar al pagador). Igual refuerzo en creación de wallet (no dobla el fee
  en reintentos) y en ajustes de administración.
- Paginación uniforme agregada a `members`, `crypto/wallets`,
  `deposit-accounts` y (admin) `orgs`.

- **Cartola / estado de cuenta** (`GET /v1/reports/statement`): consolida
  todos los movimientos del período — payouts, payins, crypto,
  transferencias y comisiones — en un solo documento auditable con
  cuadratura contable exacta (`saldo inicial + entradas − salidas = saldo
  final`, verificada contra el ledger). Tres formatos con el mismo
  endpoint: **JSON** para tu web, **PDF** con branding CBPay y **Excel**
  multi-hoja con celdas numéricas, filtros y hoja de movimientos para
  auditores (`format=json|pdf|xlsx`, `lang=es|en`). El org admin puede
  generar la cartola de cualquiera de sus cuentas. Ver la
  [guía](https://docs.cbpayapp.com/es/guides/statement).

### v1.15

**Mejorado**

- **Diagramas de flujo visuales en toda la documentación**: mapa del
  dinero en la introducción (todo lo que entra y sale del saldo USDT),
  ciclo de vida del payout con débito/hold/reembolso, flujo QR en dos
  pasos, las 4 modalidades de payin convergiendo al abono, depósito y
  retiro crypto, ciclo completo de banking, estados del KYC, entrega y
  reintentos de webhooks, y la regla de decisión de idempotencia
  ("¿con qué clave reintento?").

### v1.14

**Cambiado**

- **Nueva URL base: `https://api.qbank.cl/platform`** (antes
  `exchange.qbank.cl/platform`). El dominio anterior sigue funcionando
  como alias, así que ninguna integración existente se rompe — pero usa
  `api.qbank.cl` para todo lo nuevo. Toda la documentación, el spec y el
  Postman ya apuntan a la URL nueva.

### v1.13

**Agregado**

- **Banking**: cuentas bancarias reales para tu cuenta — recibe, mantén y
  envía dinero por rieles bancarios internacionales (SEPA, SWIFT, ACH
  según la moneda). 14 endpoints nuevos bajo `/v1/banking/*`:
  - Perfil bancario: crear, consultar, subir documentos y enviar a
    verificación.
  - Cuentas: abrir por moneda, listar y consultar saldo en vivo.
  - Beneficiarios: registrar, listar y agregar cuentas destino.
  - Pagos: cotizar (`prepare`, gratis) y ejecutar `TRANSFER`/`WITHDRAW`
    con idempotencia.
- Webhooks nuevos: `banking_customer_status_changed` y
  `banking_operation_status_changed`.
- Comisiones nuevas (fijas, configurables, reembolsables si la operación
  falla): `banking_customer`, `banking_account`, `banking_operation` — el
  campo `banking_fee` de cada respuesta muestra lo cobrado.
- Guía completa de [Banking](https://docs.cbpayapp.com/es/guides/banking) con el flujo end-to-end y
  ejemplos de cada operación.

### v1.12

**Mejorado**

- **API Reference completamente en español**: títulos, descripciones,
  campos y grupos del sidebar ahora están traducidos cuando navegas la
  documentación en español (antes solo la interfaz cambiaba de idioma).
- Guía de payouts reordenada: PIX de Brasil vive ahora solo en
  "Ejemplos por país" (se eliminó la sección duplicada); el QR quedó como
  única sección de flujo aparte por ser un flujo distinto (scan +
  confirm).
- Webhooks: payload de ejemplo de **cada uno de los 5 eventos**.
- Quickstart: registro con ejemplos de persona **y** empresa.
- **Colección Postman ampliada a 53 requests**: los endpoints con varios
  casos de uso ahora traen un request por caso (un payout por país y
  método, payins por modalidad, KYC persona/empresa, etc.), cada uno con
  su body listo para enviar.
- **Guía de payins reestructurada por país**, igual que payouts: matriz de
  corredores con la modalidad de cada país y pestañas Chile / Perú /
  México / Venezuela / Bolivia / Brasil con sus ejemplos completos.
- **Nueva página de [preguntas frecuentes](https://docs.cbpayapp.com/es/faq)**: sandbox, fondeo
  inicial, costos previos al payout, garantía de tasa, tiempos de llegada,
  reintentos seguros, depósitos sin referencia y más — las dudas del
  primer día respondidas en la misma docu.
- Quickstart abre con la tabla de **datos clave** (URL base, header de
  auth, slug, formato de montos, ambiente) y el ejemplo de respuesta de
  `GET /v1/rates` con la fórmula para estimar costos.
- Payouts: respuesta de ejemplo de los catálogos de métodos y bancos, y
  tabla de estados con el efecto en tu saldo. Payins: respuesta de ejemplo
  del catálogo con el significado de `delivery`.

### v1.11

**Mejorado**

- **Ejemplos completos por caso de uso en toda la documentación**:
  - Payouts: ejemplo de cada país y método con su `beneficiary` real y la
    respuesta (Chile, Perú CCI + Yape, México CLABE + tarjeta, Venezuela
    Pago Móvil + transferencia, Bolivia ACH, Brasil PIX, Paraguay).
  - Payins: QR de Bolivia y Brasil lado a lado, cobro activo `c2p` y
    `debito_inmediato` con la respuesta del OTP, cuenta de depósito
    dedicada.
  - KYC/KYB: requests de persona, empresa y mínimo autocompletado, con las
    respuestas de screening, rescreening y monitoreo (activar/desactivar).
  - Transferencias: por email, por `account_id`, empresa→persona (nómina) y
    replay idempotente.
  - Crypto: creación de wallet persona vs empresa, y el error
    `wallet_limit_reached`.
  - API Reference: ejemplos nombrados seleccionables en cada endpoint (10
    corredores en payouts, 3 modos en payins, persona/empresa en KYC…).

### v1.10

**Agregado**

- **Brasil (BRL) con PIX** documentado en payouts y payins:
  - Payout `pix` por llave (CPF/CNPJ, teléfono, email o llave aleatoria
    `evp`) vía `POST /v1/payouts`.
  - Payout a QR PIX (estático o "copia e cola") vía el flujo
    `qr/scan` + `qr/confirm` con `country: "BR"`.
  - Payin con QR PIX dinámico vía `POST /v1/payins` (`method: "qr"`,
    `country: "BR"`), con imagen del QR y código "copia e cola".
  - Payin por transferencia anunciada (`method: "bank_transfer"`).

La habilitación del corredor es gradual; el catálogo
(`GET /v1/payouts/methods`, `GET /v1/payins/methods`) refleja la
disponibilidad en cada momento.

### v1.9

**Agregado**

- **Todos los métodos de cobro (payins) disponibles por API**:
  - `POST /v1/payins` ahora acepta `method`: `qr` (cargo QR, como antes) o
    `bank_transfer` (anuncias un depósito entrante y recibes la referencia
    que debe incluir la transferencia para acreditarse sola).
  - `POST /v1/payins/collect` — cobro activo (pull) al pagador en los
    corredores que lo soportan (ej. Venezuela `c2p` / `debito_inmediato`),
    con acreditación síncrona; `POST /v1/payins/collect/otp` para el OTP
    previo cuando el método lo requiere.
  - `POST /v1/payins/deposit-accounts` — cuenta de depósito dedicada fija
    (ej. CLABE en México) vinculada a tu cuenta: todo lo que llega se
    acredita automáticamente. `GET /v1/payins/deposit-accounts` para
    listarlas.
- Matriz completa de corredores y métodos de payout en la guía (Chile,
  Perú con `yape`, México SPEI, Venezuela con `pago_movil`, Bolivia con
  `qr`, Paraguay).
- Venezuela (VES) se sumó a las tasas de `GET /v1/rates`.

### v1.8

**Agregado**

- **Payout QR Bolivia**: paga a cualquier QR de cobro boliviano en dos
  pasos — `POST /v1/payouts/qr/scan` (gratis, devuelve los datos del
  destinatario) y `POST /v1/payouts/qr/confirm` (se cobra igual que un
  payout: tu tasa + fijo, con resultado final síncrono y reembolso
  automático si falla).
- Bolivia (BOB) se sumó a las tasas de `GET /v1/rates`.

### v1.7

**Agregado**

- Nueva página **[Postman](https://docs.cbpayapp.com/es/postman)**: colección oficial descargable
  con los 25 endpoints, cuerpos de ejemplo y autenticación preconfigurada.
  Se regenera con cada versión de la API.

**Cambiado**

- La página de Comisiones y los ejemplos de payout reflejan el modelo de
  pricing vigente: los payouts se cobran **a tu tasa + fijo por operación**
  (sin porcentaje aparte). Si dispersas el equivalente a 100 USDT, se
  debitan 100 USDT más el fijo configurado.

### v1.6

**Mejorado**

- `GET /v1/rates` ahora entrega **el tipo de cambio propio de tu cuenta**
  por país: la misma tasa con la que se ejecutan tus operaciones
  (`monto_local / rate = USDT`), sin diferencias entre lo cotizado y lo
  cobrado.

### v1.5

**Eliminado (Breaking)**

- Se eliminó definitivamente `GET /v1/crypto/deposit-address` (el alias que
  quedó deprecado en v1.4). Usa `POST /v1/crypto/wallets` para crear
  wallets y `GET /v1/crypto/wallets` para consultarlas.

### v1.4

**Agregado**

- **Wallets múltiples para empresas**: las cuentas empresa ahora pueden
  crear wallets **ilimitadas por red** (las personas mantienen 1 por red).
- Nuevos endpoints: `POST /v1/crypto/wallets` (crear wallet, con `label`
  opcional para distinguirlas) y `GET /v1/crypto/wallets` (listar mis
  wallets). Cada creación cobra la comisión fija `wallet_creation` si está
  configurada.
- Nuevo error `422 wallet_limit_reached` cuando una persona intenta crear
  una segunda wallet en la misma red.
- Las respuestas de wallet ahora incluyen `wallet_id` y `label`.

**Cambiado**

- La guía de Crypto se reorganizó en: **crear wallet, ver mis wallets,
  depositar, transferir y movimientos**.
- `GET /v1/crypto/deposit-address` queda como alias legacy (deprecado):
  usa los endpoints de wallets.

**Corregido**

- Pulido de redacción y traducciones en ambos idiomas; la tabla de
  movimientos ahora incluye los tipos `wallet_creation_fee` y
  `wallet_creation_refund`.

### v1.3

**Mejorado**

- API Reference de nivel profesional: los 25 endpoints ahora incluyen
  ejemplos de request y de respuesta para **todos los casos** (éxito,
  replay de idempotencia, y cada error posible con su cuerpo real), listos
  para probar desde el playground de la documentación.
- Los 5 webhooks ahora están documentados dentro de la propia API Reference
  (sección Webhooks del estándar OpenAPI), con esquema y payload de ejemplo
  de cada evento.
- Catálogos de métodos y bancos documentados con las formas de respuesta
  reales del sistema.
- Endpoint `GET /healthz` documentado (estado del servicio).
- La guía de Crypto agrega **"Saldo y actividad de tu wallet"**: cómo ver el
  saldo, la actividad on-chain con `tx_id` y el historial contable.
- Redacción en voz de marca: toda la documentación habla como **CBPay**
  (antes usaba términos genéricos como "tu operador" o "la organización").
- La verificación de identidad ahora se nombra **KYC/KYB** en toda la
  documentación (KYC para personas, KYB para empresas).
- Transferencias internas: documentado explícitamente que funcionan entre
  **cualquier combinación** de cuentas (persona↔persona, persona↔empresa,
  empresa↔empresa) y son **siempre sin comisión**.

### v1.2

**Agregado**

- Nuevo servicio de comisión `wallet_creation`: la primera creación de una
  dirección de depósito en cada red puede tener un cargo fijo configurado
  por CBPay (0 = gratis, valor por defecto). La respuesta de
  `GET /v1/crypto/deposit-address` ahora incluye `creation_fee`, y el
  historial de movimientos incorpora los tipos `wallet_creation_fee` y
  `wallet_creation_refund`. Consultar una dirección existente sigue siendo
  siempre gratis; si la creación falla, el cargo se reembolsa
  automáticamente.
- Nueva página **Novedades** (esta página) con el historial de versiones de
  la API y la documentación.

**Cambiado**

- La guía de Crypto ahora tiene una sección explícita **"Crear tu wallet"**
  que explica la creación por red (201 primera vez con `creation_fee`, 200
  gratis después), y la API Reference renombra el endpoint a "Create or get
  my wallet (deposit address)".

## v1.1 · 2 versiones - 6 de julio de 2026

### v1.1

**Agregado**

- Comisiones de compliance por operación: `compliance_person`,
  `compliance_company`, `compliance_rescreen` y `compliance_monitoring`
  (cargo fijo por llamada; 0 = gratis). Las respuestas de KYC ahora incluyen
  `compliance_service` y `compliance_fee`.
- Endpoints `POST /v1/kyc/rescreen` y `PATCH /v1/kyc/monitoring`
  (desactivar monitoreo es gratis). Requieren un KYC previo (`409 no_kyc`).

**Cambiado**

- Identidad visual oficial de CBPay aplicada a toda la documentación.
- La documentación de administración se movió a un portal interno de CBPay;
  este sitio contiene solo la API de cuentas.

### v1.0

**Lanzamiento inicial**

- Documentación pública de la API de CBPay, bilingüe (español e inglés):
  autenticación (sesiones JWT y API keys `pk_`), modelo de dinero USDT,
  comisiones, idempotencia, payouts fiat multi-país, payins, transferencias
  internas, crypto (fondeo y retiros on-chain), KYC, webhooks firmados y
  catálogo completo de errores.
- API Reference interactiva generada desde OpenAPI 3.1.
