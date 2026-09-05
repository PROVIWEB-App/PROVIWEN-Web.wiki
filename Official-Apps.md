<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📱 Official Apps — Ecosistema PROVIWEB</h1><p>Las aplicaciones oficiales de PROVIWEB forman parte del ecosistema conectado mediante <strong>PROVIWEB Connect</strong>.</p><p>Cada aplicación cumple una función específica, pero puede utilizar la infraestructura centralizada de identidad y autenticación de PROVIWEB.</p><p>El objetivo es mantener una experiencia coherente de autenticación entre las diferentes aplicaciones sin obligar al usuario a crear y administrar una identidad independiente para cada servicio.</p><hr><h1>🌐 Ecosistema</h1><p>La arquitectura puede representarse de la siguiente manera:</p><pre><code class="language-text">                         ┌─────────────────────┐
                         │      PROVIWEB       │
                         │  Identidad central  │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │  PROVIWEB Connect   │
                         │       SSO/OAuth     │
                         └──────────┬──────────┘
                                    │
             ┌──────────────────────┼──────────────────────┐
             │                      │                      │
             ▼                      ▼                      ▼
      ┌──────────────┐       ┌──────────────┐       ┌──────────────┐
      │ ISRAVIO LINK │       │ ISRAVIO Admin│       │    Nunti      │
      └──────────────┘       └──────────────┘       └──────────────┘
                                    │
                                    ▼
                             ┌──────────────┐
                             │    Pulso     │
                             └──────────────┘
</code></pre><p>PROVIWEB Connect actúa como la capa central de autenticación.</p><hr><h1>🎵 ISRAVIO LINK</h1><p><strong>ISRAVIO LINK</strong> es una de las aplicaciones oficiales conectadas a PROVIWEB Connect.</p><p>Su identificador de cliente es:</p><pre><code class="language-text">com.israviolink.app
</code></pre><p>Callback:</p><pre><code class="language-text">proviweb://oauth/callback/app
</code></pre><p>La aplicación utiliza el sistema centralizado de autenticación para permitir que el usuario inicie sesión mediante PROVIWEB.</p><hr><h2>🔐 Integración OAuth</h2><p>El flujo conceptual es:</p><pre><code class="language-text">ISRAVIO LINK
     │
     │ OAuth + PKCE
     ▼
PROVIWEB Connect
     │
     │ Autenticación
     ▼
Usuario
     │
     │ Autoriza
     ▼
PROVIWEB Connect
     │
     │ Authorization Code
     ▼
ISRAVIO LINK
</code></pre><p>El código de autorización se procesa posteriormente mediante el backend correspondiente.</p><hr><h1>🛠️ ISRAVIO Admin</h1><p><strong>ISRAVIO Admin</strong> es otra aplicación oficial del ecosistema.</p><p>Identificador:</p><pre><code class="language-text">com.israviolink.admin
</code></pre><p>Callback:</p><pre><code class="language-text">israviolink-admin://oauth/callback
</code></pre><p>Su integración con PROVIWEB Connect permite utilizar la identidad centralizada de PROVIWEB sin implementar un sistema independiente de credenciales.</p><hr><h1>🔔 Nunti</h1><p><strong>Nunti</strong> forma parte del ecosistema de aplicaciones conectadas.</p><p>Identificador:</p><pre><code class="language-text">com.israviolink.nunti
</code></pre><p>Callback:</p><pre><code class="language-text">proviweb-nunti://oauth/callback
</code></pre><p>Nunti utiliza PROVIWEB Connect como parte de su infraestructura de autenticación.</p><hr><h1>💓 Pulso</h1><p><strong>Pulso</strong> es otra aplicación integrada con la infraestructura de PROVIWEB Connect.</p><p>Identificador:</p><pre><code class="language-text">com.israviolink.pulso
</code></pre><p>Callback:</p><pre><code class="language-text">proviweb-pulso://oauth/callback
</code></pre><p>Su integración sigue el mismo modelo general de OAuth 2.0 + PKCE.</p><hr><h1>📋 Registro de aplicaciones</h1><p>Las aplicaciones conectadas deben disponer de una configuración registrada.</p><p>Como mínimo, el sistema necesita conocer:</p><pre><code class="language-text">client_id
redirect_uri
</code></pre><p>La relación conceptual es:</p><pre><code class="language-text">Aplicación
    │
    ├── client_id
    │
    └── redirect_uri
</code></pre><p>Esta información permite a PROVIWEB Connect determinar qué aplicación está solicitando autorización y hacia dónde puede regresar la respuesta.</p><hr><h1>🔗 Callbacks</h1><p>Cada aplicación utiliza un callback específico.</p>
Aplicación | client_id | Callback
-- | -- | --
ISRAVIO LINK | com.israviolink.app | proviweb://oauth/callback/app
ISRAVIO Admin | com.israviolink.admin | israviolink-admin://oauth/callback
Nunti | com.israviolink.nunti | proviweb-nunti://oauth/callback
Pulso | com.israviolink.pulso | proviweb-pulso://oauth/callback

<hr><h1>🔐 Principio fundamental</h1><p>Las aplicaciones oficiales comparten una infraestructura de identidad, pero no comparten automáticamente todos sus permisos o responsabilidades.</p><pre><code class="language-text">                 PROVIWEB
                    │
             Identidad central
                    │
             PROVIWEB Connect
                    │
       ┌────────────┼────────────┐
       │            │            │
       ▼            ▼            ▼
     LINK          Admin        Nunti
                                  │
                                  ▼
                                Pulso
</code></pre><p>Cada cliente debe ser tratado como una aplicación independiente dentro del sistema de autorización.</p><hr><h1>📚 Documentación relacionada</h1><ul><li><p><strong>Home</strong> — Visión general del proyecto.</p></li><li><p><strong>Architecture</strong> — Arquitectura técnica.</p></li><li><p><strong>PROVIWEB Connect</strong> — Sistema central de identidad.</p></li><li><p><strong>OAuth 2.0 + PKCE</strong> — Flujo de autenticación.</p></li><li><p><strong>Third-Party Integration</strong> — Integración de aplicaciones externas.</p></li><li><p><strong>API Reference</strong> — Referencia de interfaces.</p></li><li><p><strong>Security</strong> — Modelo de seguridad.</p></li><li><p><strong>Local Development</strong> — Desarrollo local.</p></li><li><p><strong>FAQ</strong> — Preguntas frecuentes.</p></li><li><p><strong>Changelog</strong> — Historial de cambios.</p></li></ul><hr><h1>🎵 Un ecosistema, una identidad</h1><p>PROVIWEB Connect permite que diferentes aplicaciones formen parte de un mismo ecosistema tecnológico manteniendo una infraestructura de identidad centralizada.</p><blockquote><p><strong>Una identidad PROVIWEB.</strong></p><p><strong>Múltiples aplicaciones.</strong></p><p><strong>Un ecosistema conectado.</strong></p><p><strong>PROVIWEB Connect.</strong></p></blockquote></body></html><!--EndFragment-->
</body>
</html>