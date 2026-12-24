---
title: "Estilos por producto para Checkout y KYC/KYB"
description: "Configura colores y temas claro u oscuro separados para las experiencias alojadas de Checkout y KYC/KYB"
slug: es/guides/product-styles
lang: es
source_url: https://docs.cbpayapp.com/es/guides/product-styles
---
> **Ambientes:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

## Qué controla esta configuración

Las cuentas empresa pueden dar una presentación propia a Checkout y KYC/KYB, manteniendo una marca compartida con nombre, logo, sitio web, correo de soporte y dirección del pie. Puedes configurarlo por API o, si eres owner de la empresa, en el portal en **Ajustes → Estilos**.

La API y el portal modifican la misma configuración:

- `styles.checkout` controla la página Checkout universal y la página alojada de tarjeta.
- `styles.kyc` controla los links alojados de KYC/KYB y el wizard de verificación.
- Cada producto tiene tres colores base opcionales: `color_primary`, `color_header` y `color_accent`.
- Cada producto también puede sobrescribir esos colores de forma independiente en las paletas `light` y `dark`. Si omites un bloque de paleta, se conserva; los campos vacíos heredan.
- `theme` acepta `light`, `dark` o `""` para usar el default del producto: claro para Checkout y oscuro para KYC/KYB.
- El logo y el símbolo pertenecen a la marca compartida; no se duplican por producto.

> **Nota**
Solo las cuentas empresa activas pueden leer esta configuración. Solo el owner de la empresa puede actualizarla. Las cuentas persona reciben `403 company_account_required`; las cuentas inactivas reciben `403 account_blocked`.
## Cómo funciona la herencia

Cada valor vacío se resuelve al renderizar siguiendo este orden:

```mermaid
flowchart LR
  P[Override del modo] --> B[Base del producto]
  B --> A[Marca de la cuenta]
  A --> O[Marca de la organización]
  O --> D[Default de CBPay]
```

Gana el override del modo, luego la base del producto, la marca compartida de la cuenta, la marca de la organización y finalmente el default de CBPay. Esta resolución se aplica por separado a `color_primary`, `color_header`, `color_accent` y `theme`. La respuesta de `GET` muestra los valores editables y un `effective` resuelto con colores top-level y espejos `light` y `dark`.

En `PUT /v1/account/branding`, un bloque de producto omitido queda sin cambios. Dentro del bloque, los colores base y `theme` reemplazan sus valores guardados. Una paleta `light` o `dark` omitida se conserva mediante read-modify-write; una paleta incluida reemplaza ese modo y un campo vacío limpia solo ese campo para volver a heredar.

## Configurar por API

### 1. Guardar la marca y los estilos

Usa la credencial del owner de la cuenta empresa. Este ejemplo deja Checkout claro y KYC/KYB en su default oscuro:

```bash
curl -X PUT https://api.qbank.cl/platform/v1/account/branding \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "brand_name": "ACME Corp",
    "website": "https://acme.example",
    "footer_address": "Av. Siempre Viva 123, Santiago, Chile",
    "support_email": "support@acme.example",
    "color_primary": "1A2B3C",
    "color_header": "2E2E2E",
    "color_accent": "A16207",
    "styles": {
      "checkout": {
        "color_primary": "1A2B3C",
        "color_header": "FFFFFF",
        "color_accent": "A16207",
        "theme": "light",
        "light": {
          "color_primary": "1A2B3C",
          "color_header": "FFFFFF",
          "color_accent": ""
        },
        "dark": {
          "color_primary": "0F172A",
          "color_header": "111827",
          "color_accent": "FBC140"
        }
      },
      "kyc": { "theme": "" }
    }
  }'
```

Los colores son hexadecimales de seis dígitos, con o sin `#`. Los límites son 120 caracteres para `brand_name`, 200 para `website` y `footer_address`, y 254 para `support_email`. Los logos PNG van en base64, con máximo 512 KB y 2000×2000 píxeles; omite el campo para conservarlo o envía `""` para borrarlo.

La respuesta `200` devuelve toda la marca efectiva:

```json
{
  "custom": true,
  "styles": {
    "checkout": {
      "color_primary": "1A2B3C",
      "color_header": "FFFFFF",
      "color_accent": "A16207",
      "theme": "light",
      "light": {
        "color_primary": "1A2B3C",
        "color_header": "FFFFFF",
        "color_accent": ""
      },
      "dark": {
        "color_primary": "0F172A",
        "color_header": "111827",
        "color_accent": "FBC140"
      },
      "custom": true,
      "effective": {
        "color_primary": "#1A2B3C",
        "color_header": "#FFFFFF",
        "color_accent": "#A16207",
        "theme": "light",
        "light": {
          "color_primary": "#1A2B3C",
          "color_header": "#FFFFFF",
          "color_accent": "#A16207"
        },
        "dark": {
          "color_primary": "#0F172A",
          "color_header": "#111827",
          "color_accent": "#FBC140"
        }
      }
    },
    "kyc": {
      "theme": "",
      "custom": false,
      "effective": {
        "color_primary": "#1A2B3C",
        "color_header": "#2E2E2E",
        "color_accent": "#A16207",
        "theme": "dark",
        "light": {
          "color_primary": "#1A2B3C",
          "color_header": "#2E2E2E",
          "color_accent": "#A16207"
        },
        "dark": {
          "color_primary": "#1A2B3C",
          "color_header": "#2E2E2E",
          "color_accent": "#A16207"
        }
      }
    }
  }
}
```

### 2. Leer antes de mostrar un preview

```bash
curl https://api.qbank.cl/platform/v1/account/branding \
  -H "Authorization: Bearer <token>"
```

Usa `styles.<producto>.effective` para mostrar el resultado real, o sus espejos `effective.light` y `effective.dark` para previsualizar ambos modos. Usa los campos hermanos base, `light`, `dark` y `theme` para editar solo el override de la cuenta. El endpoint no devuelve PII.

## Configurar en el portal empresa

1. Entra con el usuario owner de la empresa.
2. Abre **Ajustes → Estilos** o entra directo a `/settings/styles`. La página abre en la pestaña **Marca** y admite deep-links como `/settings/styles?tab=checkout`, `/settings/styles?tab=kyc` y `/settings/styles?tab=domain`.
3. Edita la marca compartida: nombre, logo, símbolo, sitio web, correo de soporte y dirección del pie.
4. Usa las pestañas **Marca**, **Checkout**, **KYC/KYB** y **Dominio**. Define los colores del producto en la pestaña correspondiente y abre **Claro** y **Oscuro** para configurar paletas opcionales por modo. **Dominio** muestra un badge de “sin configurar” hasta que se configure un dominio propio.
5. Revisa el preview mergeado de cada producto y modo, y guarda.

La pestaña solo aparece para cuentas empresa y es owner-only. El servidor sigue siendo la autoridad para autorización.

Las páginas de **gracias**, **Términos** y **Privacidad** del wizard heredan el valor `?theme=` del flujo de verificación. Los valores no soportados fallan de forma cerrada hacia oscuro, y los tokens claros del wizard quedan fijados bajo el override oscuro para no invertir accidentalmente la paleta elegida.

## Cuándo se aplican los cambios

Checkout lee el estilo efectivo al renderizar la experiencia alojada. Por eso un link Checkout universal y su página alojada de tarjeta usan el estilo actual cuando se vuelven a abrir.

Los links KYC/KYB congelan la marca y el estilo efectivo cuando se crean. Un cambio posterior no modifica un link ya emitido; crea uno nuevo para que el cliente reciba el tema actualizado. Así el flujo de verificación no cambia a mitad de camino.

La divulgación fija **Impulsado por CBPay** siempre permanece visible y no se puede quitar ni recolorear.

## Estados y actualizaciones seguras

| Estado | Significado | Qué hacer |
|---|---|---|
| `custom: true` | Hay al menos un override de producto en la cuenta. | Edita sus campos o límpialos para heredar. |
| `custom: false` | No hay override de producto activo. | Mira el bloque `effective` para conocer el resultado heredado. |
| `theme: light` | Tema claro explícito. | Úsalo para una experiencia luminosa. |
| `theme: dark` | Tema oscuro explícito. | Úsalo para una experiencia oscura. |
| `theme: ""` | Default del producto. | Checkout queda claro; KYC/KYB queda oscuro. |

No hay una operación financiera ni reintentos automáticos. Si una solicitud expira, lee el recurso antes de enviar otra actualización. Es una API read-modify-write: omite un modo para conservarlo e incluye el modo con campos vacíos para limpiar solo esos overrides.

## Errores

| HTTP | Código | Solución |
|---:|---|---|
| 400 | `invalid_color` | Envía seis dígitos hexadecimales, opcionalmente con `#`. |
| 400 | `invalid_theme` | Envía `light`, `dark` o string vacío. |
| 400 | `text_too_long` | Acorta el campo indicado al límite documentado. |
| 400 / 413 | `invalid_logo`, `unsupported_logo`, `logo_too_large` | Envía PNG de hasta 512 KB y 2000×2000 píxeles. |
| 401 | `unauthorized` | Renueva la credencial y envíala como Bearer token. |
| 403 | `company_account_required` | Usa una cuenta empresa activa. |
| 403 | `account_blocked` | Pide a un operador autorizado reactivar la cuenta. |

Consulta [Errores](https://docs.cbpayapp.com/es/errors) para el envelope común.

## FAQ

#### ¿Puedo dar estilos distintos a Checkout y KYC/KYB?
    Sí. Define `styles.checkout` y `styles.kyc` de forma independiente. El nombre y los logos compartidos quedan disponibles para ambos productos.
#### ¿Qué ocurre si omito un producto o su paleta clara/oscura?
    Un bloque de producto omitido queda sin cambios. Una paleta `light` o `dark` omitida también se conserva. Incluye el bloque y envía strings vacíos solo en los campos que deben heredar.
#### ¿Por qué un theme vacío no se ve igual en ambos productos?
    Vacío significa default del producto, no un tema global: Checkout usa claro y KYC/KYB usa oscuro.
#### ¿Cambiar el estilo actualiza un link KYC ya enviado?
    No. El link congela un snapshot al crearse. Crea un link nuevo para usar el estilo nuevo.
#### ¿Una cuenta persona puede usar la pestaña Estilos?
    No. Está disponible para cuentas empresa activas y las actualizaciones del portal están restringidas al owner.
#### ¿Las páginas de gracias y legales siguen el tema elegido?
    Sí. El wizard pasa `?theme=` a las páginas de gracias, Términos y Privacidad. Los valores desconocidos o inválidos fallan de forma cerrada hacia oscuro.
#### ¿Debo enviar branding al crear un link?
    No. La plataforma resuelve el estilo desde la cuenta dueña del link. Mantén actualizada la marca antes de crear links KYC/KYB.
