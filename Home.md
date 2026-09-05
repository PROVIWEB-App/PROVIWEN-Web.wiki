# 🎵 PROVIWEB Web & Connect

Bienvenido a la documentación oficial de **PROVIWEB Web & Connect**.

Este proyecto constituye la capa web y de servicios que conecta el ecosistema PROVIWEB con usuarios, artistas, aplicaciones y desarrolladores externos.

Además de proporcionar la experiencia web pública de PROVIWEB, el proyecto incorpora **PROVIWEB Connect**, nuestro sistema de identidad y autenticación que permite a aplicaciones y sitios web integrados ofrecer:

> **“Iniciar sesión con PROVIWEB”**

---

## 🌐 ¿Qué es PROVIWEB Web & Connect?

PROVIWEB Web & Connect combina:

* 🌐 Plataforma web pública de PROVIWEB.
* 🔐 Sistema centralizado de identidad.
* 🔑 Autenticación mediante PROVIWEB.
* 🔗 SSO (Single Sign-On).
* 🔒 OAuth 2.0 Authorization Code.
* 🛡️ PKCE con `S256`.
* 👤 Integración con Firebase Authentication.
* ⚙️ Cloud Functions para operaciones backend.
* 📚 Documentación para desarrolladores.
* 🧩 Integración con aplicaciones y servicios de terceros.

La arquitectura está diseñada para que una aplicación externa pueda solicitar autenticación utilizando una cuenta PROVIWEB sin tener que implementar su propio sistema de identidad.

---

# 🚀 PROVIWEB Connect

El objetivo de PROVIWEB Connect es proporcionar una experiencia de autenticación centralizada:

```text
┌───────────────────────────────┐
│           USUARIO             │
│                               │
│       Cuenta PROVIWEB         │
└───────────────┬───────────────┘
                │
                │ Iniciar sesión
                ▼
┌───────────────────────────────┐
│       PROVIWEB CONNECT        │
│                               │
│  Autenticación + Consentimiento│
└───────────────┬───────────────┘
                │
                │ OAuth 2.0
                │ + PKCE S256
                ▼
┌───────────────────────────────┐
│      APLICACIÓN / SITIO       │
│                               │
│    Integración de terceros    │
└───────────────────────────────┘
```

El usuario mantiene su identidad en PROVIWEB mientras las aplicaciones integradas reciben únicamente los permisos autorizados mediante los scopes correspondientes.

---

# 🔐 Seguridad desde el diseño

Los flujos de autenticación utilizan mecanismos destinados a reducir riesgos comunes en integraciones OAuth.

Entre ellos:

* Authorization Code Flow.
* PKCE `S256` obligatorio.
* Validación estricta de `client_id`.
* Validación estricta de `redirect_uri`.
* Validación de scopes.
* Authorization codes con expiración.
* Uso único de authorization codes.
* Validación durante el token exchange.
* Consentimiento explícito del usuario.
* Integración con Firebase Authentication.

La seguridad es especialmente importante porque PROVIWEB Connect puede actuar como proveedor de identidad para aplicaciones externas.

---

# 🧩 Arquitectura general

A nivel conceptual, el ecosistema puede representarse así:

```text
                         PROVIWEB
                            │
                            ▼
                 ┌─────────────────────┐
                 │ PROVIWEB Web &       │
                 │ Connect              │
                 └──────────┬──────────┘
                            │
            ┌───────────────┼────────────────┐
            │               │                │
            ▼               ▼                ▼
       Web pública       OAuth / SSO     Backend
                            │                │
                            │                ▼
                            │        Cloud Functions
                            │                │
                            ▼                ▼
                    Aplicaciones       Firebase Auth
                    de terceros
```

El proyecto utiliza servicios de Firebase para proporcionar diferentes componentes de la plataforma y del backend.

---

# 📚 Documentación

Puedes comenzar por cualquiera de estas áreas:

### 🏗️ Arquitectura

Conoce cómo están organizados los diferentes componentes de PROVIWEB Web & Connect.

→ **Architecture**

### 🔐 PROVIWEB Connect

Comprende el sistema de identidad, SSO y autenticación centralizada.

→ **PROVIWEB Connect**

### 🔑 OAuth 2.0 + PKCE

Aprende cómo funciona el flujo de autenticación y autorización.

→ **OAuth 2.0 + PKCE**

### 🧩 Integración de terceros

Guía para desarrolladores que desean incorporar:

**“Iniciar sesión con PROVIWEB”**

→ **Third-Party Integration**

### ⚙️ API Reference

Consulta endpoints, parámetros, respuestas y errores.

→ **API Reference**

### 🛡️ Seguridad

Conoce las medidas de seguridad y las recomendaciones para integradores.

→ **Security**

### 💻 Desarrollo local

Configura el proyecto y ejecuta sus componentes en un entorno de desarrollo.

→ **Local Development**

### 📱 Aplicaciones oficiales

Consulta las aplicaciones oficiales que utilizan PROVIWEB Connect.

→ **Official Apps**

### ❓ Preguntas frecuentes

Respuestas a las preguntas más comunes de usuarios y desarrolladores.

→ **FAQ**

---

# 👨‍💻 Para desarrolladores

Si estás desarrollando una aplicación que desea utilizar PROVIWEB como proveedor de identidad, el flujo general es:

```text
1. Registrar aplicación
        ↓
2. Obtener client_id
        ↓
3. Configurar redirect_uri
        ↓
4. Generar PKCE verifier/challenge
        ↓
5. Enviar usuario a PROVIWEB
        ↓
6. Usuario inicia sesión
        ↓
7. Usuario concede permisos
        ↓
8. PROVIWEB devuelve authorization code
        ↓
9. Aplicación realiza token exchange
        ↓
10. Aplicación autentica al usuario
```

La integración utiliza:

```text
response_type = code
code_challenge_method = S256
```

y requiere validación adecuada del parámetro `state` por parte de la aplicación cliente.

---

# 🔗 Ecosistema PROVIWEB

PROVIWEB Web & Connect forma parte de un ecosistema más amplio.

```text
                         🎵 PROVIWEB
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
          ▼                   ▼                   ▼
       Web & Connect       Android Apps       Servicios
          │                   │                   │
          │                   │                   │
          └───────────────────┼───────────────────┘
                              │
                              ▼
                       PROVIWEB Identity
                              │
                              ▼
                    OAuth 2.0 + PKCE S256
                              │
               ┌──────────────┼──────────────┐
               ▼              ▼              ▼
             Web          Android        Terceros
```

El objetivo a largo plazo es proporcionar una infraestructura de identidad que permita ampliar el ecosistema PROVIWEB de manera segura y escalable.

---

# 📌 Inicio rápido

Si eres nuevo en el proyecto:

### ¿Solo quieres conocer PROVIWEB?

Comienza por:

→ **Architecture**

### ¿Quieres entender el inicio de sesión?

Comienza por:

→ **PROVIWEB Connect**

### ¿Quieres integrar tu aplicación?

Comienza por:

→ **Third-Party Integration**

### ¿Quieres entender el protocolo?

Comienza por:

→ **OAuth 2.0 + PKCE**

### ¿Encontraste un problema de seguridad?

Consulta:

→ **Security**

No publiques vulnerabilidades sensibles en Issues o Discussions públicas.

---

# 🛠️ Proyecto abierto

PROVIWEB Web & Connect se desarrolla como parte del ecosistema tecnológico de PROVIWEB.

Las contribuciones son bienvenidas siempre que respeten las reglas de desarrollo, seguridad y convivencia del proyecto.

Antes de contribuir, consulta:

* `CONTRIBUTING.md`
* `CODE_OF_CONDUCT.md`
* `SECURITY.md`

---

# 🎯 Objetivo

PROVIWEB Web & Connect busca construir una base tecnológica que permita que diferentes aplicaciones y servicios puedan conectarse al ecosistema PROVIWEB de forma:

**🔐 Segura
🔗 Interoperable
🚀 Escalable
👤 Centrada en el usuario
🎵 Orientada a la comunidad musical**

---

## Bienvenido a PROVIWEB

> **Una identidad. Un ecosistema. Nuevas posibilidades.**

Explora la documentación, conoce la arquitectura y descubre cómo integrar PROVIWEB en tu propia aplicación.

**PROVIWEB Web & Connect**
*Tecnología al servicio de la música.*
