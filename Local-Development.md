# 🛠️ Local Development — PROVIWEB Web & Connect

Esta página explica cómo preparar y ejecutar localmente el proyecto **PROVIWEB Web & Connect**, así como las consideraciones necesarias para trabajar con Firebase, Cloud Functions y PROVIWEB Connect.

El objetivo es proporcionar un entorno reproducible para desarrollar, probar y mantener el proyecto de forma segura.

---

# 📋 Requisitos

Antes de comenzar, el entorno de desarrollo debe contar con las herramientas necesarias para trabajar con el proyecto.

Se recomienda disponer de:

* Git
* Node.js
* npm
* Firebase CLI
* Un editor de código
* Un navegador web moderno

Para comprobar las instalaciones:

```bash
git --version
```

```bash
node --version
```

```bash
npm --version
```

```bash
firebase --version
```

---

# 📥 Clonar el repositorio

El proyecto puede obtenerse mediante Git:

```bash
git clone https://github.com/PROVIWEB-App/PROVIWEN-Web.git
```

Después:

```bash
cd PROVIWEN-Web
```

---

# 📁 Estructura general

La estructura principal del proyecto se organiza aproximadamente de la siguiente manera:

```text
PROVIWEN-Web/
│
├── public/
│   ├── index.html
│   ├── oauth-authorize.html
│   ├── admin.html
│   └── docs-sso.html
│
├── functions/
│   └── index.js
│
├── firebase.json
├── database.rules.json
├── package.json
├── README.md
├── SECURITY.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── ...
```

La estructura puede evolucionar a medida que el proyecto incorpore nuevas funcionalidades.

---

# 🌐 `public/`

La carpeta `public/` contiene los recursos que Firebase Hosting publica como contenido web.

Entre las páginas principales se encuentran:

### `index.html`

Página pública principal de PROVIWEB.

Incluye elementos como:

* Presentación del proyecto.
* Identidad visual.
* Funcionalidades.
* Ecosistema.
* Juegos.
* QAV.
* Equipo.
* Capturas.
* Enlaces relacionados.

---

### `oauth-authorize.html`

Interfaz central de autorización de PROVIWEB Connect.

Se encarga de presentar al usuario la solicitud de autorización y participar en el flujo OAuth.

Entre otras funciones:

* Validación del cliente.
* Validación de parámetros.
* Solicitud de autenticación.
* Selección de scopes.
* Autorización.
* Generación/gestión del flujo de autorización.
* Redirección al cliente.

---

### `admin.html`

Consola destinada a la administración de clientes OAuth.

Permite trabajar con información relacionada con:

```text
client_id
redirect_uri
```

y realizar pruebas de autorización.

---

### `docs-sso.html`

Página visual de documentación para desarrolladores que desean integrar PROVIWEB Connect.

Explica:

* Flujo SSO.
* OAuth.
* PKCE.
* Callbacks.
* Pruebas.
* Integración.

---

# ⚙️ `functions/`

La carpeta `functions/` contiene la lógica backend ejecutada mediante Firebase Cloud Functions.

El archivo principal actualmente utilizado es:

```text
functions/index.js
```

Aquí se encuentra la lógica relacionada con PROVIWEB Connect y el intercambio de códigos de autorización.

Las operaciones sensibles deben permanecer en el backend.

---

# 🔥 Firebase

El proyecto utiliza infraestructura de Firebase para diferentes componentes del ecosistema.

Entre ellos:

* Firebase Hosting.
* Firebase Authentication.
* Cloud Functions.
* Realtime Database y/o servicios relacionados según la funcionalidad.

La configuración de Firebase se encuentra vinculada al proyecto correspondiente.

---

# 🔧 Firebase CLI

Si Firebase CLI no está instalado:

```bash
npm install -g firebase-tools
```

Después:

```bash
firebase login
```

El desarrollador deberá autenticarse con una cuenta que tenga los permisos correspondientes sobre el proyecto.

---

# 📂 Inicialización del proyecto

Desde la raíz del repositorio puede verificarse la configuración de Firebase:

```bash
firebase use
```

También puede utilizarse:

```bash
firebase projects:list
```

para comprobar los proyectos Firebase disponibles para la cuenta autenticada.

---

# 🧪 Desarrollo local

Para ejecutar el contenido web localmente pueden utilizarse las herramientas de Firebase.

Por ejemplo:

```bash
firebase serve
```

o las herramientas de emulación disponibles en la configuración del proyecto.

Para un entorno más completo:

```bash
firebase emulators:start
```

Los emuladores permiten probar determinados servicios localmente sin depender directamente de los servicios de producción.

---

# 🧩 Firebase Emulator Suite

Cuando una modificación afecta componentes backend o servicios de Firebase, se recomienda utilizar los emuladores siempre que sea posible.

Conceptualmente:

```text
┌─────────────────────┐
│ Desarrollo local    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Firebase Emulator   │
│ Suite               │
└──────────┬──────────┘
           │
     ┌─────┼─────┐
     ▼     ▼     ▼
  Hosting Auth Functions
```

Esto permite reducir el riesgo de realizar pruebas directamente sobre producción.

---

# 🔐 Configuración sensible

Los datos sensibles nunca deben incorporarse directamente al repositorio público.

No deben almacenarse en archivos versionados:

```text
Passwords
Private keys
API secrets
Service account credentials
Access tokens
Private credentials
```

Si una configuración depende de información sensible, debe utilizarse el mecanismo apropiado de configuración/secretos del entorno correspondiente.

---

# 🚫 No utilizar credenciales de producción localmente

El entorno local debe mantenerse separado del entorno de producción siempre que sea posible.

Especialmente durante pruebas destructivas o experimentales.

Antes de ejecutar una operación potencialmente peligrosa, comprobar:

```text
¿Estoy conectado a producción?
```

Esta comprobación debe formar parte del flujo normal de desarrollo.

---

# 🔄 Modificación del frontend

Los cambios realizados en:

```text
public/
```

pueden probarse localmente antes de desplegarse.

El flujo recomendado es:

```text
Modificar
   ↓
Probar localmente
   ↓
Revisar consola del navegador
   ↓
Probar funcionalidades
   ↓
Revisar cambios Git
   ↓
Commit
   ↓
Pull Request / revisión
   ↓
Deploy
```

---

# ⚙️ Modificación del backend

Los cambios realizados en:

```text
functions/
```

requieren especial atención.

Una modificación backend puede afectar:

* Autenticación.
* OAuth.
* Tokens.
* Validaciones.
* Usuarios.
* Clientes externos.
* Seguridad.

Por ello, antes de desplegar cambios backend se recomienda realizar pruebas específicas.

---

# 🔐 Desarrollo de OAuth

Cuando se trabaje sobre PROVIWEB Connect, deben mantenerse las siguientes reglas:

```text
PKCE S256
client_id
redirect_uri
state
scope
authorization code
```

No se debe desactivar una validación de seguridad simplemente para facilitar las pruebas.

Si se necesita una configuración especial para desarrollo, debe mantenerse separada del entorno de producción.

---

# 🧪 Pruebas del flujo OAuth

Un flujo de prueba típico es:

```text
Aplicación de prueba
        │
        ▼
Authorization Endpoint
        │
        ▼
Inicio de sesión
        │
        ▼
Autorización
        │
        ▼
Callback
        │
        ▼
Authorization Code
        │
        ▼
Token Endpoint
        │
        ▼
Resultado
```

Durante las pruebas deben comprobarse tanto los casos correctos como los casos de error.

---

# ❌ Pruebas negativas

No basta con probar únicamente una autenticación exitosa.

También deben probarse escenarios como:

```text
client_id inválido
redirect_uri inválida
scope inválido
code inválido
code expirado
code reutilizado
code_verifier incorrecto
state incorrecto
solicitud incompleta
usuario cancela autorización
```

Esto ayuda a detectar errores de seguridad y problemas de integración antes de producción.

---

# 🧹 Verificación antes de Commit

Antes de realizar un commit:

```bash
git status
```

Revisar los archivos modificados.

Después:

```bash
git diff
```

Comprobar que no se hayan incluido accidentalmente:

* Contraseñas.
* Tokens.
* Claves.
* Archivos temporales.
* Configuraciones privadas.
* Información de prueba sensible.

---

# 📝 Commits

Los commits deben describir claramente el cambio realizado.

Ejemplos:

```text
feat: improve OAuth authorization flow
```

```text
fix: validate redirect URI
```

```text
docs: update SSO integration guide
```

```text
security: harden OAuth code validation
```

Se recomienda evitar mensajes ambiguos como:

```text
update
changes
test
fix
```

cuando no describen realmente qué cambió.

---

# 🌿 Flujo de desarrollo recomendado

Una metodología sencilla:

```text
main
 │
 ├── feature/oauth-improvement
 │
 ├── fix/redirect-validation
 │
 ├── docs/api-reference
 │
 └── security/pkce-hardening
```

Cada cambio importante puede desarrollarse en una rama independiente.

Después:

```text
Branch
   ↓
Development
   ↓
Testing
   ↓
Review
   ↓
Pull Request
   ↓
Merge
```

---

# 🚀 Deploy

El despliegue debe realizarse únicamente después de comprobar los cambios.

Para Firebase Hosting, el proceso puede realizarse mediante Firebase CLI.

Ejemplo:

```bash
firebase deploy --only hosting
```

Para Functions:

```bash
firebase deploy --only functions
```

También pueden desplegarse componentes específicos cuando sea necesario.

> Antes de ejecutar un deploy, comprobar siempre el proyecto Firebase seleccionado.

---

# ⚠️ Deploy de producción

El despliegue de producción debe considerarse una operación sensible.

Antes de desplegar:

* Revisar cambios.
* Ejecutar pruebas.
* Revisar configuración.
* Comprobar reglas.
* Revisar funciones.
* Confirmar el proyecto Firebase.
* Confirmar que no existen secretos en el repositorio.
* Comprobar OAuth.
* Verificar los endpoints críticos.

---

# 🔎 Verificación posterior al deploy

Después de un despliegue se recomienda comprobar:

### Sitio web

```text
https://proviweb-d8764-c592e.web.app
```

### Autorización

```text
/oauth-authorize.html
```

### Token

```text
/oauth/token
```

### Documentación

```text
/docs-sso.html
```

También deben comprobarse las funciones relacionadas con OAuth y las aplicaciones que dependen de PROVIWEB Connect.

---

# 📊 Monitoreo

Después de cambios importantes en producción se recomienda revisar:

* Logs de Functions.
* Errores de Firebase.
* Errores JavaScript del navegador.
* Fallos de autenticación.
* Errores OAuth.
* Problemas de callbacks.
* Comportamiento de clientes externos.

Una modificación aparentemente pequeña en OAuth puede afectar múltiples aplicaciones del ecosistema.

---

# 🔄 Actualización del proyecto

Antes de comenzar una nueva tarea:

```bash
git pull origin main
```

Después revisar el estado:

```bash
git status
```

Y mantener el entorno actualizado con las dependencias necesarias.

---

# 📦 Dependencias

Las dependencias del proyecto deben mantenerse actualizadas de forma controlada.

Antes de actualizar una dependencia crítica:

1. Revisar cambios.
2. Revisar compatibilidad.
3. Ejecutar pruebas.
4. Comprobar Firebase.
5. Comprobar OAuth.
6. Revisar posibles cambios de seguridad.

No se recomienda actualizar múltiples componentes críticos simultáneamente sin una estrategia de validación.

---

# 🧰 Entorno recomendado

Un entorno de desarrollo típico:

```text
Windows / macOS / Linux
        │
        ├── Git
        ├── Node.js
        ├── npm
        ├── Firebase CLI
        └── Editor
              │
              ▼
       PROVIWEN-Web
              │
       ┌──────┴──────┐
       ▼             ▼
    Frontend       Functions
       │             │
       └──────┬──────┘
              ▼
           Firebase
```

---

# 🛡️ Regla fundamental

El entorno local debe considerarse un espacio de desarrollo, no una copia insegura de producción.

La regla principal es:

> **Desarrollar localmente, validar antes de desplegar y mantener los secretos fuera del repositorio.**

---

# 📚 Documentación relacionada

* **Architecture** — Arquitectura general.
* **PROVIWEB Connect** — Sistema de identidad y SSO.
* **OAuth 2.0 + PKCE** — Flujo de autorización.
* **Third-Party Integration** — Integración de aplicaciones externas.
* **API Reference** — Interfaces públicas.
* **Security** — Modelo de seguridad.
* **Official Apps** — Aplicaciones oficiales.
* **CONTRIBUTING.md** — Guía para colaboradores.
* **SECURITY.md** — Política de seguridad.
* **README.md** — Documentación principal del repositorio.
