<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔗 PROVIWEB Connect</h1><blockquote><p><strong>La capa de identidad y conexión que permite que PROVIWEB y sus aplicaciones compartan una experiencia de autenticación segura.</strong></p></blockquote><hr><h2>📌 What is PROVIWEB Connect?</h2><p><strong>PROVIWEB Connect</strong> es el sistema de identidad y conexión del ecosistema PROVIWEB.</p><p>Su objetivo es permitir que diferentes aplicaciones puedan utilizar una identidad PROVIWEB común sin que cada aplicación tenga que implementar y administrar su propio sistema de autenticación.</p><p>En términos simples:</p><pre><code class="language-text">                 ┌──────────────────────┐
                 │       PROVIWEB       │
                 │      Connect         │
                 │                      │
                 │   Central Identity   │
                 └──────────┬───────────┘
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
          NUNTI           PULSO          ADMIN
             │              │              │
             └──────────────┼──────────────┘
                            │
                      PROVIWEB User
</code></pre><p>Una cuenta PROVIWEB puede convertirse así en el punto de identidad común para múltiples experiencias.</p><hr><h1>🌐 The PROVIWEB Ecosystem</h1><p>PROVIWEB no está concebido únicamente como una aplicación aislada.</p><p>El ecosistema puede estar compuesto por:</p><ul><li><p>Plataforma web.</p></li><li><p>Aplicaciones móviles.</p></li><li><p>Aplicaciones administrativas.</p></li><li><p>Herramientas para músicos.</p></li><li><p>Servicios internos.</p></li><li><p>Aplicaciones de terceros.</p></li><li><p>Nuevos productos desarrollados alrededor de PROVIWEB.</p></li></ul><p>Cada aplicación puede tener una finalidad diferente, pero todas pueden compartir una misma identidad.</p><pre><code class="language-text">                         PROVIWEB
                            │
                      PROVIWEB ID
                            │
             ┌──────────────┼──────────────┐
             │              │              │
             ▼              ▼              ▼
         Plataforma       Apps           Servicios
             │              │              │
             └──────────────┼──────────────┘
                            │
                     Connected Ecosystem
</code></pre><hr><h1>🔐 Login with PROVIWEB</h1><p>Uno de los objetivos principales de PROVIWEB Connect es proporcionar una experiencia equivalente a:</p><blockquote><p><strong>Iniciar sesión con PROVIWEB</strong></p></blockquote><p>Una aplicación integrada puede enviar al usuario al sistema de autenticación de PROVIWEB.</p><p>El usuario se autentica allí y posteriormente regresa a la aplicación original.</p><p>La aplicación no necesita implementar nuevamente todo el proceso de autenticación de PROVIWEB.</p><pre><code class="language-text">Application
     │
     │ "Iniciar sesión con PROVIWEB"
     ▼
PROVIWEB Connect
     │
     │ Authentication
     ▼
PROVIWEB Identity
     │
     │ Authorization
     ▼
Application Callback
     │
     ▼
Authenticated Session
</code></pre><hr><h1>🎯 Why PROVIWEB Connect?</h1><p>Sin una identidad centralizada, cada aplicación tendría que resolver individualmente problemas como:</p><pre><code class="language-text">User registration
Password management
Authentication
Session management
Account recovery
Identity validation
Security controls
</code></pre><p>Esto genera duplicación y aumenta la superficie de mantenimiento.</p><p>PROVIWEB Connect propone otra arquitectura:</p><pre><code class="language-text">                 ┌─────────────────┐
                 │    PROVIWEB     │
                 │    Identity     │
                 └────────┬────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼
       App A            App B           App C
</code></pre><p>La identidad se centraliza mientras cada aplicación mantiene sus propias funcionalidades.</p><hr><h1>🧩 Separation of Identity and Application</h1><p>Un principio importante de PROVIWEB Connect es separar:</p><h3>Identity</h3><p>Quién es el usuario.</p><h3>Authorization</h3><p>Qué aplicación está autorizada a acceder y qué información puede utilizar.</p><h3>Application</h3><p>Qué funcionalidades ofrece la aplicación.</p><p>Por ejemplo:</p><pre><code class="language-text">PROVIWEB
   │
   ├── Identity
   │
   └── Authorization
          │
          ├── NUNTI
          ├── PULSO
          ├── ADMIN
          └── Third-Party Apps
</code></pre><p>Cada aplicación puede concentrarse en su propia funcionalidad mientras PROVIWEB mantiene la responsabilidad de identidad y autorización.</p><hr><h1>🔄 How Connect Works</h1><p>El flujo general de PROVIWEB Connect utiliza OAuth 2.0 con Authorization Code Flow y PKCE S256.</p><pre><code class="language-text">┌───────────────┐
│ Application   │
└───────┬───────┘
        │
        │ Authorization Request
        ▼
┌────────────────────┐
│ PROVIWEB Connect   │
└─────────┬──────────┘
          │
          │ Authenticate
          ▼
┌────────────────────┐
│ PROVIWEB Identity  │
└─────────┬──────────┘
          │
          │ User Authorization
          ▼
┌────────────────────┐
│ Authorization Code │
└─────────┬──────────┘
          │
          │ Callback
          ▼
┌────────────────────┐
│ Application        │
└─────────┬──────────┘
          │
          │ Code + PKCE
          ▼
┌────────────────────┐
│ PROVIWEB Backend   │
└─────────┬──────────┘
          │
          │ Validation
          ▼
┌────────────────────┐
│ Authenticated      │
│ Application        │
└────────────────────┘
</code></pre><hr><h1>🔑 Identity</h1><p>La identidad PROVIWEB representa al usuario dentro del ecosistema.</p><p>Una aplicación conectada no necesita crear una identidad completamente independiente para el mismo usuario.</p><p>En cambio, puede recibir información autorizada relacionada con la identidad PROVIWEB.</p><p>Los datos disponibles dependen de los <strong>scopes</strong> autorizados.</p><p>Actualmente se contemplan:</p><pre><code class="language-text">profile
email
qav
</code></pre><hr><h1>🛂 Authorization</h1><p>Tener una identidad PROVIWEB no significa que todas las aplicaciones tengan acceso automático a toda la información del usuario.</p><p>PROVIWEB Connect utiliza autorización explícita.</p><p>Conceptualmente:</p><pre><code class="language-text">                    User
                     │
                     ▼
              PROVIWEB Identity
                     │
                     ▼
             Authorization Request
                     │
                     ▼
               User Consent
                     │
                     ▼
             Authorized Scopes
                     │
                     ▼
               Application
</code></pre><p>Esto permite mantener una separación entre:</p><p><strong>“Quién eres”</strong></p><p>y</p><p><strong>“Qué puede utilizar esta aplicación”.</strong></p><hr><h1>📦 Scopes</h1><p>Los scopes representan los permisos o áreas de información que una aplicación solicita.</p><p>Actualmente:</p>
Scope | Purpose
-- | --
profile | Información básica del perfil
email | Información relacionada con el correo electrónico
qav | Funcionalidades relacionadas con QAV

<p>Estas aplicaciones representan integraciones de primera parte.</p><p>La arquitectura también está preparada para aplicaciones externas.</p><hr><h1>🌍 Third-Party Applications</h1><p>PROVIWEB Connect puede extenderse a aplicaciones desarrolladas fuera del núcleo de PROVIWEB.</p><p>El concepto es:</p><pre><code class="language-text">Third-Party Application
          │
          │ Register OAuth Client
          ▼
      PROVIWEB
          │
          │ Authenticate
          ▼
      PROVIWEB User
          │
          │ Authorize
          ▼
Third-Party Application
</code></pre><p>Una aplicación externa debe cumplir los requisitos definidos por PROVIWEB Connect y utilizar correctamente el flujo OAuth.</p><hr><h1>🆔 OAuth Client</h1><p>Cada aplicación conectada se identifica mediante un <code inline="">client_id</code>.</p><p>El cliente representa a la aplicación ante PROVIWEB.</p><p>Conceptualmente:</p><pre><code class="language-text">Application
     │
     ▼
 client_id
     │
     ▼
PROVIWEB Client Registry
     │
     ├── Registered Client
     ├── Redirect URI
     └── Allowed Configuration
</code></pre><p>El <code inline="">client_id</code> no debe confundirse con una contraseña.</p><p>Su función principal es identificar al cliente OAuth.</p><hr><h1>🔗 Application Callback</h1><p>Después de que el usuario completa la autorización, PROVIWEB devuelve el resultado al <code inline="">redirect_uri</code> registrado.</p><p>El flujo simplificado es:</p><pre><code class="language-text">PROVIWEB
    │
    │ Authorization Code
    ▼
redirect_uri
    │
    ▼
Application
</code></pre><p>La aplicación debe verificar el parámetro <code inline="">state</code> y continuar con el intercambio seguro del código utilizando su <code inline="">code_verifier</code>.</p><hr><h1>🎟️ Authorization Code</h1><p>El authorization code funciona como una credencial temporal entre:</p><pre><code class="language-text">Authorization
      │
      ▼
Application Callback
      │
      ▼
Token Exchange
</code></pre><p>No debe tratarse como una sesión permanente.</p><p>Su propósito es permitir que la aplicación demuestre al backend que completó correctamente el flujo de autorización.</p><hr><h1>⚙️ Token Exchange</h1><p>Después de recibir el código, la aplicación realiza el intercambio con el backend de PROVIWEB.</p><p>Conceptualmente:</p><pre><code class="language-text">Application
     │
     ├── authorization_code
     ├── client_id
     ├── redirect_uri
     └── code_verifier
             │
             ▼
      PROVIWEB Backend
             │
             ├── Validate client
             ├── Validate redirect
             ├── Validate code
             ├── Validate PKCE
             └── Validate expiration
             │
             ▼
       Token / Identity
</code></pre><p>La lógica sensible permanece en el backend.</p><hr><h1>🧱 Trust Model</h1><p>PROVIWEB Connect diferencia claramente entre:</p><h3>Public Client Environment</h3><p>Puede incluir:</p><ul><li><p>Android applications.</p></li><li><p>Web applications.</p></li><li><p>Browser JavaScript.</p></li><li><p>External applications.</p></li></ul><h3>Trusted Backend</h3><p>Incluye:</p><ul><li><p>Cloud Functions.</p></li><li><p>Token exchange.</p></li><li><p>Authorization-code validation.</p></li><li><p>PKCE verification.</p></li><li><p>Firebase integration.</p></li><li><p>Security-sensitive operations.</p></li></ul><pre><code class="language-text">┌──────────────────────────────┐
│        CLIENT SIDE           │
│                              │
│ App / Browser / Web          │
│                              │
└──────────────┬───────────────┘
               │
               │ HTTPS
               ▼
┌──────────────────────────────┐
│        PROVIWEB BACKEND      │
│                              │
│ OAuth / Validation / Tokens  │
│                              │
└──────────────────────────────┘
</code></pre><p>Nunca debe asumirse que una validación realizada exclusivamente en el cliente constituye una barrera de seguridad suficiente.</p><hr><h1>🚀 Benefits for Developers</h1><p>Integrar PROVIWEB Connect permite que una aplicación pueda:</p><ul><li><p>Utilizar una identidad PROVIWEB existente.</p></li><li><p>Evitar implementar un sistema de autenticación completamente independiente.</p></li><li><p>Integrarse con otras aplicaciones del ecosistema.</p></li><li><p>Utilizar OAuth 2.0.</p></li><li><p>Utilizar PKCE S256.</p></li><li><p>Solicitar scopes específicos.</p></li><li><p>Mantener una arquitectura de autenticación centralizada.</p></li><li><p>Beneficiarse de futuras mejoras del sistema de identidad.</p></li></ul><hr><h1>🎵 Benefits for the PROVIWEB Ecosystem</h1><p>Para PROVIWEB, Connect crea una base para construir un ecosistema conectado.</p><pre><code class="language-text">             ONE PROVIWEB IDENTITY
                       │
       ┌───────────────┼───────────────┐
       │               │               │
       ▼               ▼               ▼
    Music           Services        Apps
       │               │               │
       └───────────────┼───────────────┘
                       │
                 PROVIWEB Connect
</code></pre><p>Esto permite que diferentes productos puedan coexistir sin perder la identidad común del ecosistema.</p><hr><h1>🛣️ Future Possibilities</h1><p>La arquitectura de PROVIWEB Connect permite evolucionar progresivamente.</p><p>Algunas posibilidades futuras incluyen:</p><ul><li><p>Nuevas aplicaciones oficiales.</p></li><li><p>Integraciones web.</p></li><li><p>Aplicaciones de terceros.</p></li><li><p>Nuevos scopes.</p></li><li><p>Nuevos servicios conectados.</p></li><li><p>Herramientas para desarrolladores.</p></li><li><p>Ecosistema ampliado de aplicaciones.</p></li><li><p>Experiencias compartidas entre productos PROVIWEB.</p></li></ul><p>Estas extensiones deben mantener los principios fundamentales de seguridad y separación de responsabilidades.</p><hr><h1>📚 Developer Resources</h1><p>Para comenzar una integración, consulta:</p><ul><li><p><strong>Architecture</strong> — Arquitectura general de PROVIWEB Web &amp; Connect.</p></li><li><p><strong>OAuth 2.0 + PKCE</strong> — Implementación detallada del protocolo.</p></li><li><p><strong>Third-Party Integration</strong> — Guía de integración.</p></li><li><p><strong>API Reference</strong> — Endpoints y funciones disponibles.</p></li><li><p><strong>Security</strong> — Modelo de seguridad.</p></li><li><p><strong>Official Apps</strong> — Aplicaciones oficiales conectadas.</p></li></ul><hr><h1>🎯 The Vision</h1><p>PROVIWEB Connect no pretende ser simplemente un botón de login.</p><p>Es la base para una arquitectura donde:</p><pre><code class="language-text">                  PROVIWEB
                     │
              ┌──────┴──────┐
              │   Identity  │
              └──────┬──────┘
                     │
       ┌─────────────┼─────────────┐
       │             │             │
       ▼             ▼             ▼
     Apps         Services      Platforms
       │             │             │
       └─────────────┼─────────────┘
                     │
              Connected Ecosystem
</code></pre><p>El objetivo es construir un ecosistema donde una identidad PROVIWEB pueda acompañar al usuario a través de diferentes aplicaciones y servicios, manteniendo <strong>seguridad, control y una experiencia consistente</strong>.</p><hr><h2>🔗 PROVIWEB Connect</h2><blockquote><p><strong>One identity. Multiple applications. One connected ecosystem.</strong></p></blockquote><p>PROVIWEB Connect es el puente entre la identidad PROVIWEB y las aplicaciones que forman parte de su ecosistema.</p></body></html><!--EndFragment-->
</body>
</html>