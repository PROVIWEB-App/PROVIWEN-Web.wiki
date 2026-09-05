<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔌 API Reference — PROVIWEB Connect</h1><p>Referencia técnica de las interfaces públicas de <strong>PROVIWEB Connect</strong>, el sistema de autenticación y Single Sign-On (SSO) de PROVIWEB.</p><p>Esta página documenta los puntos de integración disponibles para aplicaciones externas y clientes oficiales que desean utilizar <strong>Iniciar sesión con PROVIWEB</strong>.</p><hr><h2>📌 Índice</h2><ul><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-descripci%C3%B3n-general">Descripción general</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-base-url">Base URL</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-authorization-endpoint">Authorization Endpoint</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-par%C3%A1metros-de-autorizaci%C3%B3n">Parámetros de autorización</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-ejemplo-de-autorizaci%C3%B3n">Ejemplo de autorización</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-callback">Callback</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-token-endpoint">Token Endpoint</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-intercambio-del-c%C3%B3digo">Intercambio del código</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-pkce">PKCE</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-scopes">Scopes</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-c%C3%B3digos-de-autorizaci%C3%B3n">Códigos de autorización</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-validaci%C3%B3n-de-clientes">Validación de clientes</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-errores">Errores</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-flujo-completo">Flujo completo</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-recomendaciones-de-seguridad">Recomendaciones de seguridad</a></p></li><li><p><a href="https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-checklist-de-integraci%C3%B3n">Checklist de integración</a></p></li></ul><hr><h1>📖 Descripción general</h1><p><strong>PROVIWEB Connect</strong> proporciona una infraestructura centralizada de autenticación para las aplicaciones que forman parte del ecosistema PROVIWEB.</p><p>El sistema utiliza un flujo basado en:</p><ul><li><p>OAuth 2.0</p></li><li><p>Authorization Code</p></li><li><p>PKCE</p></li><li><p><code inline="">client_id</code></p></li><li><p><code inline="">redirect_uri</code></p></li><li><p><code inline="">state</code></p></li><li><p>Scopes</p></li><li><p>Códigos de autorización de un solo uso</p></li></ul><p>La arquitectura permite que una aplicación delegue la autenticación del usuario a PROVIWEB sin tener que administrar directamente las credenciales principales del usuario.</p><hr><h1>🌐 Base URL</h1><p>La infraestructura pública de PROVIWEB Connect utiliza actualmente:</p><pre><code class="language-text">https://proviweb-d8764-c592e.web.app
</code></pre><p>Los principales endpoints son:</p>
Servicio | Endpoint
-- | --
Autorización | /oauth-authorize.html
Intercambio de token | /oauth/token
Documentación SSO | /docs-sso.html

<p>Estos clientes utilizan la misma infraestructura centralizada de PROVIWEB Connect.</p><hr><h1>🌐 Aplicaciones de terceros</h1><p>PROVIWEB Connect también puede utilizarse como infraestructura de autenticación para aplicaciones externas autorizadas.</p><p>Una aplicación externa debe:</p><ol><li><p>Registrar su cliente.</p></li><li><p>Obtener un <code inline="">client_id</code>.</p></li><li><p>Registrar sus <code inline="">redirect_uri</code>.</p></li><li><p>Implementar OAuth Authorization Code.</p></li><li><p>Implementar PKCE S256.</p></li><li><p>Generar y validar <code inline="">state</code>.</p></li><li><p>Solicitar únicamente los scopes necesarios.</p></li><li><p>Procesar correctamente el callback.</p></li><li><p>Intercambiar el código con el backend.</p></li><li><p>Manejar errores y expiraciones.</p></li></ol><hr><h1>🔒 Recomendaciones de seguridad</h1><p>Las aplicaciones que integren PROVIWEB Connect deben:</p><h3>Nunca almacenar contraseñas de PROVIWEB</h3><p>La aplicación no necesita conocer ni almacenar la contraseña principal del usuario.</p><hr><h3>Nunca compartir el <code inline="">code_verifier</code></h3><p>El <code inline="">code_verifier</code> debe mantenerse protegido durante todo el flujo.</p><hr><h3>Validar siempre <code inline="">state</code></h3><p>No debe aceptarse un callback sin comprobar que:</p><pre><code class="language-text">state_recibido == state_generado
</code></pre><hr><h3>Utilizar HTTPS</h3><p>Las comunicaciones con PROVIWEB Connect deben realizarse mediante HTTPS.</p><hr><h3>No modificar <code inline="">redirect_uri</code></h3><p>El <code inline="">redirect_uri</code> utilizado durante el intercambio debe corresponder al utilizado durante la autorización y al registrado para el cliente.</p><hr><h3>No reutilizar códigos</h3><p>Una aplicación nunca debe intentar reutilizar un código de autorización después de haber sido intercambiado.</p><hr><h3>Minimizar los scopes</h3><p>Solicitar únicamente los permisos necesarios para la funcionalidad que se está implementando.</p><hr><h1>🧪 Checklist de integración</h1><p>Antes de publicar una integración con PROVIWEB Connect:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> El cliente está registrado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> El <code inline="">client_id</code> es correcto.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> El <code inline="">redirect_uri</code> está registrado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se utiliza <code inline="">response_type=code</code>.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> PKCE está implementado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">code_challenge_method=S256</code>.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se genera un <code inline="">code_verifier</code> seguro.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se genera un <code inline="">state</code> único.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se valida <code inline="">state</code> al regresar.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se validan correctamente los errores.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se utiliza HTTPS.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> No se almacenan contraseñas de PROVIWEB.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los scopes solicitados son los mínimos necesarios.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los códigos de autorización no se reutilizan.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> La aplicación funciona correctamente cuando el usuario cancela la autorización.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> La aplicación funciona correctamente cuando el código expira.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se probaron callbacks válidos e inválidos.</p></li></ul><hr><h1>🧭 Recursos relacionados</h1><ul><li><p><strong>Home</strong> — Introducción general a PROVIWEB Web &amp; Connect.</p></li><li><p><strong>Architecture</strong> — Arquitectura técnica del ecosistema.</p></li><li><p><strong>PROVIWEB Connect</strong> — Concepto y funcionamiento del sistema SSO.</p></li><li><p><strong>OAuth 2.0 + PKCE</strong> — Explicación detallada del protocolo.</p></li><li><p><strong>Third-Party Integration</strong> — Guía práctica para integrar aplicaciones externas.</p></li><li><p><strong>Security</strong> — Modelo de seguridad y reporte de vulnerabilidades.</p></li><li><p><strong>Local Development</strong> — Configuración del entorno de desarrollo.</p></li><li><p><strong>Official Apps</strong> — Clientes oficiales del ecosistema.</p></li><li><p><strong>FAQ</strong> — Preguntas frecuentes.</p></li><li><p><strong>Changelog</strong> — Historial de cambios.</p></li></ul><hr><h1>🚀 Filosofía de la API</h1><p>PROVIWEB Connect busca proporcionar una infraestructura de autenticación:</p><p><strong>Simple para el desarrollador.</strong></p><p><strong>Segura para el usuario.</strong></p><p><strong>Centralizada para el ecosistema.</strong></p><p><strong>Escalable para futuras aplicaciones.</strong></p><p>La identidad del usuario pertenece al ecosistema PROVIWEB, mientras que cada aplicación conserva el control sobre sus propias funcionalidades y datos.</p><blockquote><p><strong>Un usuario. Una identidad. Múltiples aplicaciones.</strong></p><p><strong>Iniciar sesión con PROVIWEB.</strong></p></blockquote></body></html><!--EndFragment-->
</body>
</html># 🔌 API Reference — PROVIWEB Connect

Referencia técnica de las interfaces públicas de **PROVIWEB Connect**, el sistema de autenticación y Single Sign-On (SSO) de PROVIWEB.

Esta página documenta los puntos de integración disponibles para aplicaciones externas y clientes oficiales que desean utilizar **Iniciar sesión con PROVIWEB**.

---

## 📌 Índice

* [[Descripción general](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-descripci%C3%B3n-general)](#-descripción-general)
* [[Base URL](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-base-url)](#-base-url)
* [[Authorization Endpoint](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-authorization-endpoint)](#-authorization-endpoint)
* [[Parámetros de autorización](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-par%C3%A1metros-de-autorizaci%C3%B3n)](#-parámetros-de-autorización)
* [[Ejemplo de autorización](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-ejemplo-de-autorizaci%C3%B3n)](#-ejemplo-de-autorización)
* [[Callback](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-callback)](#-callback)
* [[Token Endpoint](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-token-endpoint)](#-token-endpoint)
* [[Intercambio del código](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-intercambio-del-c%C3%B3digo)](#-intercambio-del-código)
* [[PKCE](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-pkce)](#-pkce)
* [[Scopes](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-scopes)](#-scopes)
* [[Códigos de autorización](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-c%C3%B3digos-de-autorizaci%C3%B3n)](#-códigos-de-autorización)
* [[Validación de clientes](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-validaci%C3%B3n-de-clientes)](#-validación-de-clientes)
* [[Errores](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-errores)](#-errores)
* [[Flujo completo](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-flujo-completo)](#-flujo-completo)
* [[Recomendaciones de seguridad](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-recomendaciones-de-seguridad)](#-recomendaciones-de-seguridad)
* [[Checklist de integración](https://chatgpt.com/c/6a9bb08c-b438-83e9-bf5d-a8164c8ce137#-checklist-de-integraci%C3%B3n)](#-checklist-de-integración)

---

# 📖 Descripción general

**PROVIWEB Connect** proporciona una infraestructura centralizada de autenticación para las aplicaciones que forman parte del ecosistema PROVIWEB.

El sistema utiliza un flujo basado en:

* OAuth 2.0
* Authorization Code
* PKCE
* `client_id`
* `redirect_uri`
* `state`
* Scopes
* Códigos de autorización de un solo uso

La arquitectura permite que una aplicación delegue la autenticación del usuario a PROVIWEB sin tener que administrar directamente las credenciales principales del usuario.

---

# 🌐 Base URL

La infraestructura pública de PROVIWEB Connect utiliza actualmente:

```text
https://proviweb-d8764-c592e.web.app
```

Los principales endpoints son:

| Servicio             | Endpoint                |
| -------------------- | ----------------------- |
| Autorización         | `/oauth-authorize.html` |
| Intercambio de token | `/oauth/token`          |
| Documentación SSO    | `/docs-sso.html`        |

Por lo tanto:

```text
Authorization:
https://proviweb-d8764-c592e.web.app/oauth-authorize.html
```

```text
Token:
https://proviweb-d8764-c592e.web.app/oauth/token
```

---

# 🔐 Authorization Endpoint

## `GET /oauth-authorize.html`

Este endpoint inicia el proceso de autenticación y autorización.

La aplicación cliente debe enviar al usuario a:

```text
https://proviweb-d8764-c592e.web.app/oauth-authorize.html
```

El usuario podrá:

1. Iniciar sesión en PROVIWEB.
2. Crear una cuenta si corresponde.
3. Revisar la solicitud de permisos.
4. Autorizar o cancelar el acceso.
5. Ser redirigido nuevamente a la aplicación cliente.

---

# 🧩 Parámetros de autorización

La solicitud de autorización utiliza los siguientes parámetros:

| Parámetro               | Obligatorio | Descripción                                          |
| ----------------------- | ----------: | ---------------------------------------------------- |
| `client_id`             |           ✅ | Identificador único de la aplicación                 |
| `redirect_uri`          |           ✅ | URI registrada para recibir la respuesta             |
| `response_type`         |           ✅ | Debe utilizar `code`                                 |
| `scope`                 |           ✅ | Permisos solicitados                                 |
| `state`                 |           ✅ | Valor generado por el cliente para proteger el flujo |
| `code_challenge`        |           ✅ | Challenge generado mediante PKCE                     |
| `code_challenge_method` |           ✅ | Actualmente debe ser `S256`                          |

---

## `client_id`

Identifica a la aplicación que está solicitando autenticación.

Ejemplo:

```text
client_id=com.israviolink.app
```

El `client_id` debe estar registrado en PROVIWEB Connect.

---

## `redirect_uri`

Es la dirección a la que PROVIWEB devolverá el resultado de la autorización.

Debe coincidir exactamente con una URI previamente registrada para el cliente.

Ejemplo:

```text
redirect_uri=proviweb://oauth/callback/app
```

No se recomienda utilizar redirecciones dinámicas o no registradas.

---

## `response_type`

PROVIWEB Connect utiliza:

```text
response_type=code
```

El sistema utiliza un código de autorización temporal en lugar de entregar directamente credenciales sensibles en la URL de autorización.

---

## `scope`

Define qué información o capacidades solicita la aplicación.

Actualmente se contemplan:

```text
profile
email
qav
```

Los scopes deben solicitarse únicamente cuando sean necesarios para el funcionamiento de la aplicación.

---

## `state`

`state` es un valor generado por la aplicación cliente antes de iniciar el proceso.

Ejemplo:

```text
state=abc123xyz
```

La aplicación debe guardar el valor original y comprobar que el valor recibido en el callback sea exactamente el mismo.

Esto ayuda a proteger el flujo contra ataques de tipo CSRF y respuestas OAuth no solicitadas.

---

## `code_challenge`

Es el challenge utilizado por PKCE.

Ejemplo conceptual:

```text
code_challenge=XXXXXXXXXXXXXXXX
```

El challenge debe generarse a partir de un `code_verifier`.

---

## `code_challenge_method`

PROVIWEB Connect utiliza:

```text
code_challenge_method=S256
```

PKCE mediante `S256` es obligatorio.

---

# 🔗 Ejemplo de autorización

Una solicitud conceptual puede tener la siguiente estructura:

```text
https://proviweb-d8764-c592e.web.app/oauth-authorize.html
?client_id=com.israviolink.app
&redirect_uri=proviweb://oauth/callback/app
&response_type=code
&scope=profile%20email
&state=ABC123
&code_challenge=XYZ789
&code_challenge_method=S256
```

La aplicación debe construir esta URL dinámicamente utilizando valores generados para cada sesión.

---

# ↩️ Callback

Después de completar correctamente la autorización, PROVIWEB redirige al usuario hacia el `redirect_uri` registrado.

La respuesta contiene un código de autorización.

Ejemplo conceptual:

```text
proviweb://oauth/callback/app
?code=AUTHORIZATION_CODE
&state=ABC123
```

La aplicación debe:

1. Recibir el callback.
2. Validar `state`.
3. Extraer el `code`.
4. Enviar el código al endpoint de token.
5. Proporcionar el `code_verifier` correspondiente.

---

# 🎟️ Token Endpoint

## `POST /oauth/token`

Endpoint utilizado para intercambiar un código de autorización válido por las credenciales de autenticación correspondientes.

Endpoint:

```text
https://proviweb-d8764-c592e.web.app/oauth/token
```

Método:

```text
POST
```

El intercambio debe realizarse mediante HTTPS.

---

# 🔄 Intercambio del código

La aplicación debe proporcionar la información necesaria para validar el código.

Los elementos principales son:

```text
code
client_id
redirect_uri
code_verifier
```

Ejemplo conceptual:

```text
POST /oauth/token
```

```json
{
  "code": "AUTHORIZATION_CODE",
  "client_id": "com.israviolink.app",
  "redirect_uri": "proviweb://oauth/callback/app",
  "code_verifier": "ORIGINAL_CODE_VERIFIER"
}
```

> Los nombres y valores exactos deben corresponder con la implementación actual del cliente y del backend de PROVIWEB Connect.

---

# 🔑 PKCE

PKCE constituye una parte fundamental de la seguridad de PROVIWEB Connect.

El flujo comienza cuando el cliente genera un valor aleatorio:

```text
code_verifier
```

A partir de este valor genera:

```text
code_challenge
```

utilizando SHA-256 y codificación Base64 URL-safe.

Conceptualmente:

```text
code_challenge =
BASE64URL(
    SHA256(code_verifier)
)
```

Durante la autorización se envía:

```text
code_challenge
```

Mientras que durante el intercambio del código se envía:

```text
code_verifier
```

PROVIWEB verifica que ambos valores correspondan.

Esto evita que una aplicación o proceso que intercepte el código pueda utilizarlo sin disponer también del `code_verifier`.

---

# 🛡️ Scopes

Los scopes representan los permisos solicitados por una aplicación.

## `profile`

Permite solicitar información básica del perfil del usuario.

---

## `email`

Permite solicitar información relacionada con el correo electrónico de la cuenta, cuando corresponda.

---

## `qav`

Permite solicitar acceso relacionado con el ecosistema QAV de PROVIWEB.

---

## Principio de mínimo privilegio

Las aplicaciones deben solicitar únicamente los scopes que realmente necesitan.

Ejemplo:

```text
scope=profile
```

es preferible a solicitar:

```text
scope=profile email qav
```

si la aplicación únicamente necesita información básica del perfil.

---

# ⏱️ Códigos de autorización

Los códigos de autorización utilizados por PROVIWEB Connect son temporales.

Un código está asociado al contexto de la autorización que lo generó.

Entre las propiedades de seguridad del sistema se encuentran:

* Uso limitado.
* Expiración.
* Uso de una sola vez.
* Asociación con el cliente.
* Asociación con el `redirect_uri`.
* Validación mediante PKCE.

Un código utilizado correctamente no debe poder reutilizarse posteriormente.

---

# 🧾 Validación de clientes

Antes de aceptar una autorización, PROVIWEB Connect valida el cliente solicitado.

La validación incluye, entre otros elementos:

```text
client_id
redirect_uri
response_type
scope
code_challenge
code_challenge_method
```

La aplicación únicamente puede utilizar las URI que hayan sido registradas para su cliente.

---

# 🚫 Redirect URI

La validación de `redirect_uri` es estricta.

Por ejemplo, si se registró:

```text
proviweb://oauth/callback/app
```

no debe considerarse automáticamente equivalente a:

```text
proviweb://oauth/callback
```

ni:

```text
proviweb://oauth/callback/app/
```

ni a otra URI diferente.

Esta validación evita que un atacante pueda registrar o utilizar una dirección alternativa para interceptar respuestas OAuth.

---

# ⚠️ Errores

Durante el proceso pueden producirse errores relacionados con:

* Cliente desconocido.
* `redirect_uri` inválido.
* `response_type` no soportado.
* Scope no permitido.
* PKCE ausente.
* `code_challenge_method` incorrecto.
* Código inválido.
* Código expirado.
* Código ya utilizado.
* `code_verifier` incorrecto.
* Solicitud OAuth incompleta.
* Autorización cancelada por el usuario.

La aplicación debe tratar los errores de autenticación de forma controlada y nunca asumir que una solicitud fue autorizada únicamente porque recibió una redirección.

---

# 🔄 Flujo completo

El flujo completo puede resumirse de la siguiente manera:

```text
┌──────────────────────┐
│ Aplicación cliente   │
└──────────┬───────────┘
           │
           │ 1. Genera state
           │ 2. Genera code_verifier
           │ 3. Genera code_challenge
           │
           ▼
┌──────────────────────┐
│ PROVIWEB Connect     │
│ Authorization        │
└──────────┬───────────┘
           │
           │ 4. Usuario inicia sesión
           │
           │ 5. Usuario autoriza
           │
           ▼
┌──────────────────────┐
│ redirect_uri         │
│ ?code=...&state=...  │
└──────────┬───────────┘
           │
           │ 6. Cliente valida state
           │
           ▼
┌──────────────────────┐
│ POST /oauth/token    │
│ code                 │
│ client_id            │
│ redirect_uri         │
│ code_verifier        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ PROVIWEB Backend     │
│ Validación OAuth     │
│ + PKCE               │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Resultado de         │
│ autenticación        │
└──────────────────────┘
```

---

# 📱 Aplicaciones oficiales

Actualmente el ecosistema PROVIWEB contempla clientes oficiales como:

| Aplicación    | `client_id`             | Callback                             |
| ------------- | ----------------------- | ------------------------------------ |
| ISRAVIO LINK  | `com.israviolink.app`   | `proviweb://oauth/callback/app`      |
| ISRAVIO Admin | `com.israviolink.admin` | `israviolink-admin://oauth/callback` |
| Nunti         | `com.israviolink.nunti` | `proviweb-nunti://oauth/callback`    |
| Pulso         | `com.israviolink.pulso` | `proviweb-pulso://oauth/callback`    |

Estos clientes utilizan la misma infraestructura centralizada de PROVIWEB Connect.

---

# 🌐 Aplicaciones de terceros

PROVIWEB Connect también puede utilizarse como infraestructura de autenticación para aplicaciones externas autorizadas.

Una aplicación externa debe:

1. Registrar su cliente.
2. Obtener un `client_id`.
3. Registrar sus `redirect_uri`.
4. Implementar OAuth Authorization Code.
5. Implementar PKCE S256.
6. Generar y validar `state`.
7. Solicitar únicamente los scopes necesarios.
8. Procesar correctamente el callback.
9. Intercambiar el código con el backend.
10. Manejar errores y expiraciones.

---

# 🔒 Recomendaciones de seguridad

Las aplicaciones que integren PROVIWEB Connect deben:

### Nunca almacenar contraseñas de PROVIWEB

La aplicación no necesita conocer ni almacenar la contraseña principal del usuario.

---

### Nunca compartir el `code_verifier`

El `code_verifier` debe mantenerse protegido durante todo el flujo.

---

### Validar siempre `state`

No debe aceptarse un callback sin comprobar que:

```text
state_recibido == state_generado
```

---

### Utilizar HTTPS

Las comunicaciones con PROVIWEB Connect deben realizarse mediante HTTPS.

---

### No modificar `redirect_uri`

El `redirect_uri` utilizado durante el intercambio debe corresponder al utilizado durante la autorización y al registrado para el cliente.

---

### No reutilizar códigos

Una aplicación nunca debe intentar reutilizar un código de autorización después de haber sido intercambiado.

---

### Minimizar los scopes

Solicitar únicamente los permisos necesarios para la funcionalidad que se está implementando.

---

# 🧪 Checklist de integración

Antes de publicar una integración con PROVIWEB Connect:

* [ ] El cliente está registrado.
* [ ] El `client_id` es correcto.
* [ ] El `redirect_uri` está registrado.
* [ ] Se utiliza `response_type=code`.
* [ ] PKCE está implementado.
* [ ] `code_challenge_method=S256`.
* [ ] Se genera un `code_verifier` seguro.
* [ ] Se genera un `state` único.
* [ ] Se valida `state` al regresar.
* [ ] Se validan correctamente los errores.
* [ ] Se utiliza HTTPS.
* [ ] No se almacenan contraseñas de PROVIWEB.
* [ ] Los scopes solicitados son los mínimos necesarios.
* [ ] Los códigos de autorización no se reutilizan.
* [ ] La aplicación funciona correctamente cuando el usuario cancela la autorización.
* [ ] La aplicación funciona correctamente cuando el código expira.
* [ ] Se probaron callbacks válidos e inválidos.

---

# 🧭 Recursos relacionados

* **Home** — Introducción general a PROVIWEB Web & Connect.
* **Architecture** — Arquitectura técnica del ecosistema.
* **PROVIWEB Connect** — Concepto y funcionamiento del sistema SSO.
* **OAuth 2.0 + PKCE** — Explicación detallada del protocolo.
* **Third-Party Integration** — Guía práctica para integrar aplicaciones externas.
* **Security** — Modelo de seguridad y reporte de vulnerabilidades.
* **Local Development** — Configuración del entorno de desarrollo.
* **Official Apps** — Clientes oficiales del ecosistema.
* **FAQ** — Preguntas frecuentes.
* **Changelog** — Historial de cambios.

---

# 🚀 Filosofía de la API

PROVIWEB Connect busca proporcionar una infraestructura de autenticación:

**Simple para el desarrollador.**

**Segura para el usuario.**

**Centralizada para el ecosistema.**

**Escalable para futuras aplicaciones.**

La identidad del usuario pertenece al ecosistema PROVIWEB, mientras que cada aplicación conserva el control sobre sus propias funcionalidades y datos.

> **Un usuario. Una identidad. Múltiples aplicaciones.**
>
> **Iniciar sesión con PROVIWEB.**