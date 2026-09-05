<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 OAuth 2.0 + PKCE</h1><blockquote><p><strong>Referencia técnica del sistema de autenticación y autorización de PROVIWEB Connect.</strong></p></blockquote><hr><h2>📌 Overview</h2><p><strong>PROVIWEB Connect</strong> utiliza <strong>OAuth 2.0 Authorization Code Flow con PKCE S256</strong> para permitir que aplicaciones externas y aplicaciones oficiales utilicen la identidad PROVIWEB de forma segura.</p><p>El flujo está diseñado para que:</p><ul><li><p>La aplicación nunca necesite conocer la contraseña del usuario.</p></li><li><p>El usuario se autentique directamente con PROVIWEB.</p></li><li><p>Las aplicaciones sean identificadas mediante <code inline="">client_id</code>.</p></li><li><p>Los <code inline="">redirect_uri</code> estén registrados y validados.</p></li><li><p>Las solicitudes utilicen PKCE S256.</p></li><li><p>Los authorization codes sean temporales y de un solo uso.</p></li><li><p>El intercambio del código sea realizado por el backend.</p></li><li><p>Los scopes limiten la información autorizada.</p></li></ul><hr><h1>🧭 Authorization Flow</h1><p>El flujo completo puede representarse así:</p><pre><code class="language-text">┌─────────────────┐
│   Application   │
└────────┬────────┘
         │
         │ 1. Authorization Request
         │
         ▼
┌────────────────────────┐
│ PROVIWEB Authorization │
│        Server          │
└───────────┬────────────┘
            │
            │ 2. Authenticate User
            ▼
┌────────────────────────┐
│  Firebase             │
│  Authentication        │
└───────────┬────────────┘
            │
            │ 3. User Authorization
            ▼
┌────────────────────────┐
│ Authorization Code     │
└───────────┬────────────┘
            │
            │ 4. Redirect
            ▼
┌─────────────────┐
│   Application   │
└────────┬────────┘
         │
         │ 5. Token Exchange
         │    + code_verifier
         ▼
┌────────────────────────┐
│ PROVIWEB Cloud         │
│ Functions              │
└───────────┬────────────┘
            │
            │ 6. Validation
            ▼
┌────────────────────────┐
│ Authenticated Identity │
└────────────────────────┘
</code></pre><hr><h1>🔗 Authorization Endpoint</h1><p>La interfaz de autorización de PROVIWEB está disponible en:</p><pre><code class="language-text">https://proviweb-d8764-c592e.web.app/oauth-authorize.html
</code></pre><p>Las aplicaciones utilizan esta URL para iniciar el proceso de autenticación.</p><hr><h1>📡 Token Endpoint</h1><p>El intercambio del authorization code se realiza mediante:</p><pre><code class="language-text">https://proviweb-d8764-c592e.web.app/oauth/token
</code></pre><p>El endpoint utiliza una solicitud HTTP <code inline="">POST</code>.</p><p>También existe la función callable:</p><pre><code class="language-text">oauthTokenExchange
</code></pre><p>en:</p><pre><code class="language-text">us-central1
</code></pre><hr><h1>🧩 Authorization Request</h1><p>Una aplicación inicia el flujo construyendo una solicitud de autorización.</p><p>Los parámetros principales son:</p><pre><code class="language-text">client_id
redirect_uri
response_type
scope
state
code_challenge
code_challenge_method
</code></pre><p>Ejemplo conceptual:</p><pre><code class="language-text">GET /oauth-authorize.html?
    client_id=YOUR_CLIENT_ID
    &amp;redirect_uri=YOUR_REDIRECT_URI
    &amp;response_type=code
    &amp;scope=profile%20email
    &amp;state=YOUR_STATE
    &amp;code_challenge=YOUR_CODE_CHALLENGE
    &amp;code_challenge_method=S256
</code></pre><hr><h1>🆔 <code inline="">client_id</code></h1><p>Identifica a la aplicación que solicita autenticación.</p><p>Ejemplo:</p><pre><code class="language-text">client_id=proviweb-example-app
</code></pre><p>El <code inline="">client_id</code> debe corresponder a un cliente previamente registrado.</p><p>Un <code inline="">client_id</code> <strong>no es una contraseña ni un secreto</strong>.</p><p>Su función principal es identificar al cliente OAuth.</p><hr><h1>🔗 <code inline="">redirect_uri</code></h1><p>Indica dónde debe regresar PROVIWEB al usuario después de completar la autorización.</p><p>Ejemplo:</p><pre><code class="language-text">redirect_uri=proviweb://oauth/callback/app
</code></pre><p>El URI solicitado debe coincidir con el URI registrado para el cliente.</p><h3>Importante</h3><p>No debe utilizarse un redirect URI arbitrario.</p><p>El backend debe validar la correspondencia:</p><pre><code class="language-text">Requested redirect_uri
          │
          ▼
Registered redirect_uri
          │
      ┌───┴───┐
      │       │
    Match   No Match
      │       │
      ▼       ▼
   Accept    Reject
</code></pre><hr><h1>📥 <code inline="">response_type</code></h1><p>PROVIWEB utiliza:</p><pre><code class="language-text">response_type=code
</code></pre><p>Esto indica que la aplicación solicita un <strong>authorization code</strong>.</p><p>No se utiliza el flujo implícito para devolver directamente credenciales sensibles a la aplicación.</p><hr><h1>📦 <code inline="">scope</code></h1><p>Define la información o capacidades que solicita la aplicación.</p><p>Actualmente están disponibles:</p><pre><code class="language-text">profile
email
qav
</code></pre><p>Ejemplo:</p><pre><code class="language-text">scope=profile email
</code></pre><p>Las aplicaciones deberían solicitar únicamente los scopes necesarios.</p><hr><h1>🎲 <code inline="">state</code></h1><p><code inline="">state</code> es un valor generado por la aplicación antes de comenzar el flujo.</p><p>Ejemplo:</p><pre><code class="language-text">state=abc123_random_value
</code></pre><p>La aplicación debe conservarlo durante el flujo y comprobar que el valor recibido en el callback sea exactamente el esperado.</p><p>Conceptualmente:</p><pre><code class="language-text">Application
    │
    │ state = RANDOM_A
    ▼
PROVIWEB
    │
    │ state = RANDOM_A
    ▼
Application
    │
    │ Compare
    ▼
RANDOM_A == RANDOM_A
</code></pre><p>Si el valor recibido no coincide, la aplicación debe detener el flujo.</p><hr><h1>🔐 PKCE</h1><p>PROVIWEB requiere:</p><pre><code class="language-text">code_challenge_method=S256
</code></pre><p>PKCE añade una prueba criptográfica que vincula la solicitud de autorización con el intercambio posterior del código.</p><hr><h1>🧮 Creating the <code inline="">code_verifier</code></h1><p>La aplicación genera un valor aleatorio denominado:</p><pre><code class="language-text">code_verifier
</code></pre><p>Debe mantenerse localmente durante todo el flujo.</p><p>No debe enviarse en la solicitud inicial de autorización.</p><hr><h1>🔢 Creating the <code inline="">code_challenge</code></h1><p>A partir del <code inline="">code_verifier</code>, la aplicación calcula:</p><pre><code class="language-text">SHA256(code_verifier)
</code></pre><p>y posteriormente codifica el resultado utilizando Base64URL.</p><p>Conceptualmente:</p><pre><code class="language-text">code_verifier
      │
      ▼
   SHA-256
      │
      ▼
 Base64URL
      │
      ▼
code_challenge
</code></pre><p>La aplicación envía únicamente el <code inline="">code_challenge</code> durante la autorización.</p><hr><h1>🔄 PKCE Verification</h1><p>Durante el intercambio del authorization code, la aplicación envía:</p><pre><code class="language-text">code_verifier
</code></pre><p>El backend puede reconstruir el challenge esperado:</p><pre><code class="language-text">SHA256(code_verifier)
          │
          ▼
      Base64URL
          │
          ▼
Expected code_challenge
</code></pre><p>y compararlo con el challenge asociado originalmente al authorization code.</p><pre><code class="language-text">Received code_verifier
          │
          ▼
      Calculate
          │
          ▼
Expected challenge
          │
          ▼
Compare
          │
     ┌────┴────┐
     │         │
   Match    No Match
     │         │
     ▼         ▼
 Continue     Reject
</code></pre><hr><h1>🎟️ Authorization Code</h1><p>Después de que el usuario se autentica y autoriza la aplicación, PROVIWEB genera un authorization code.</p><p>El código se devuelve mediante el <code inline="">redirect_uri</code>.</p><p>Ejemplo conceptual:</p><pre><code class="language-text">proviweb://oauth/callback/app?
    code=AUTHORIZATION_CODE
    &amp;state=YOUR_STATE
</code></pre><p>La aplicación debe comprobar primero el <code inline="">state</code>.</p><p>Después puede continuar con el intercambio del código.</p><hr><h1>⏱️ Authorization Code Lifecycle</h1><p>El authorization code es:</p><ul><li><p>Temporal.</p></li><li><p>De un solo uso.</p></li><li><p>Asociado al cliente.</p></li><li><p>Asociado al redirect URI.</p></li><li><p>Asociado al flujo PKCE.</p></li></ul><p>Conceptualmente:</p><pre><code class="language-text">Generated
    │
    ▼
Active
    │
    ├── Valid Exchange ──► Consumed
    │
    ├── Expired ─────────► Invalid
    │
    └── Reused ──────────► Reject
</code></pre><p>Un código que ya fue utilizado no debe poder utilizarse nuevamente.</p><hr><h1>📡 Token Exchange</h1><p>Después de recibir el código, la aplicación realiza una solicitud <code inline="">POST</code> al endpoint:</p><pre><code class="language-text">https://proviweb-d8764-c592e.web.app/oauth/token
</code></pre><p>La solicitud incluye los datos necesarios para validar el flujo.</p><p>Conceptualmente:</p><pre><code class="language-text">POST /oauth/token

{
    code,
    client_id,
    redirect_uri,
    code_verifier
}
</code></pre><p>El backend valida la información antes de completar el intercambio.</p><hr><h1>🔎 Backend Validation</h1><p>El backend debe comprobar los elementos críticos del flujo.</p><pre><code class="language-text">Authorization Code
        │
        ├── Exists?
        ├── Valid?
        ├── Expired?
        ├── Already used?
        ├── Correct client?
        ├── Correct redirect URI?
        └── Valid PKCE?
</code></pre><p>Si alguna validación crítica falla:</p><pre><code class="language-text">                Reject
                  │
                  ▼
             No Token
</code></pre><hr><h1>🔐 Client Binding</h1><p>El authorization code debe estar relacionado con el cliente que inició el flujo.</p><p>Por ejemplo:</p><pre><code class="language-text">Code A
 │
 └── client_id = application-A
</code></pre><p>Una aplicación diferente no debería poder utilizar ese código:</p><pre><code class="language-text">application-B
      │
      ▼
Code A
      │
      ▼
     Reject
</code></pre><hr><h1>🔗 Redirect Binding</h1><p>El authorization code también se valida respecto al redirect URI utilizado durante el flujo.</p><pre><code class="language-text">Authorization
      │
      ├── client_id
      └── redirect_uri
             │
             ▼
      Authorization Code
             │
             ▼
       Token Exchange
</code></pre><p>Una modificación del redirect URI debe provocar el rechazo del intercambio.</p><hr><h1>🛡️ Why PKCE Matters</h1><p>Sin PKCE, un authorization code interceptado podría ser potencialmente utilizado por otra entidad.</p><p>PKCE añade una segunda prueba:</p><pre><code class="language-text">Authorization
     │
     └── code_challenge
             │
             ▼
       Authorization Code
             │
             ▼
       Token Exchange
             │
     └── code_verifier
</code></pre><p>El atacante necesitaría también conocer el <code inline="">code_verifier</code>.</p><p>Por esta razón PROVIWEB requiere PKCE S256.</p><hr><h1>🌐 OAuth Callback</h1><p>La aplicación recibe el callback en el <code inline="">redirect_uri</code>.</p><p>Ejemplo:</p><pre><code class="language-text">proviweb://oauth/callback/app
</code></pre><p>El callback puede contener:</p><pre><code class="language-text">code
state
</code></pre><p>La aplicación debe:</p><ol><li><p>Recibir el callback.</p></li><li><p>Validar <code inline="">state</code>.</p></li><li><p>Extraer el <code inline="">code</code>.</p></li><li><p>Recuperar el <code inline="">code_verifier</code>.</p></li><li><p>Realizar el token exchange.</p></li><li><p>Procesar la identidad autenticada.</p></li></ol><hr><h1>❌ Error Response</h1><p>Las solicitudes inválidas deben ser rechazadas.</p><p>Ejemplos de condiciones de error:</p><pre><code class="language-text">invalid_client
invalid_redirect_uri
invalid_request
invalid_scope
invalid_grant
invalid_code
invalid_pkce
unsupported_response_type
</code></pre><p>La aplicación debe tratar cualquier error de autorización como una operación fallida y no crear una sesión autenticada.</p><hr><h1>🧱 Security Model</h1><p>El flujo completo sigue una arquitectura de confianza dividida.</p><pre><code class="language-text">┌──────────────────────────────────┐
│          APPLICATION             │
│                                  │
│ Generate state                   │
│ Generate code_verifier           │
│ Generate code_challenge          │
│                                  │
└───────────────┬──────────────────┘
                │
                │ OAuth
                ▼
┌──────────────────────────────────┐
│        PROVIWEB CONNECT           │
│                                  │
│ User Authentication              │
│ User Authorization               │
│ Authorization Code               │
│                                  │
└───────────────┬──────────────────┘
                │
                │ HTTPS
                ▼
┌──────────────────────────────────┐
│       CLOUD FUNCTIONS             │
│                                  │
│ Client validation                │
│ Redirect validation              │
│ Code validation                  │
│ PKCE validation                  │
│ Token exchange                   │
│                                  │
└──────────────────────────────────┘
</code></pre><hr><h1>🚫 What Applications Should Never Do</h1><p>Una aplicación integrada no debería:</p><ul><li><p>Solicitar directamente la contraseña PROVIWEB.</p></li><li><p>Implementar una copia del login de PROVIWEB.</p></li><li><p>Inventar sus propios authorization codes.</p></li><li><p>Saltarse PKCE.</p></li><li><p>Aceptar cualquier <code inline="">redirect_uri</code>.</p></li><li><p>Ignorar <code inline="">state</code>.</p></li><li><p>Reutilizar authorization codes.</p></li><li><p>Almacenar información sensible innecesariamente.</p></li><li><p>Exponer secretos en código público.</p></li></ul><hr><h1>📱 Official Client Example</h1><p>Uno de los clientes oficiales utiliza:</p><pre><code class="language-text">client_id:
com.israviolink.app
</code></pre><p>con callback:</p><pre><code class="language-text">proviweb://oauth/callback/app
</code></pre><p>El flujo conceptual es:</p><pre><code class="language-text">ISRAVIO LINK
      │
      │ Login with PROVIWEB
      ▼
PROVIWEB Connect
      │
      │ Authentication
      ▼
User Authorization
      │
      ▼
Authorization Code
      │
      ▼
proviweb://oauth/callback/app
      │
      ▼
ISRAVIO LINK
      │
      │ code + code_verifier
      ▼
PROVIWEB Token Endpoint
      │
      ▼
Authenticated Session
</code></pre><hr><h1>🌍 Third-Party Integration</h1><p>El mismo modelo puede utilizarse para aplicaciones externas.</p><pre><code class="language-text">Third-Party App
       │
       │ client_id
       │ redirect_uri
       │ PKCE
       ▼
PROVIWEB Connect
       │
       │ User Authentication
       ▼
Authorization
       │
       ▼
Authorization Code
       │
       ▼
Third-Party Callback
       │
       ▼
Token Exchange
</code></pre><p>La aplicación externa debe estar registrada y cumplir los requisitos establecidos por PROVIWEB.</p><hr><h1>🧪 Testing Checklist</h1><p>Antes de considerar una integración lista para producción, comprobar:</p><h3>Client</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">client_id</code> registrado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">redirect_uri</code> registrado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> URI utilizada exactamente coincide con la registrada.</p></li></ul><h3>OAuth</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">response_type=code</code>.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Scopes válidos.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> PKCE habilitado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">code_challenge_method=S256</code>.</p></li></ul><h3>Application</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">state</code> generado aleatoriamente.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">state</code> validado en el callback.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">code_verifier</code> almacenado de forma segura durante el flujo.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Authorization code procesado una sola vez.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Errores correctamente manejados.</p></li></ul><h3>Backend</h3><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Client validation.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Redirect URI validation.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Authorization code validation.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Expiration validation.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> One-time-use validation.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> PKCE validation.</p></li></ul><hr><h1>📚 Integration Sequence</h1><p>La secuencia recomendada para implementar PROVIWEB Login es:</p><pre><code class="language-text">1. Register OAuth Client
          │
          ▼
2. Configure Redirect URI
          │
          ▼
3. Generate code_verifier
          │
          ▼
4. Generate code_challenge
          │
          ▼
5. Generate state
          │
          ▼
6. Open PROVIWEB Authorization
          │
          ▼
7. Authenticate User
          │
          ▼
8. Receive Authorization Code
          │
          ▼
9. Validate state
          │
          ▼
10. Exchange Code + PKCE
          │
          ▼
11. Validate Response
          │
          ▼
12. Create Application Session
</code></pre><hr><h1>🔗 Current PROVIWEB Endpoints</h1>
Purpose | Endpoint
-- | --
Authorization | https://proviweb-d8764-c592e.web.app/oauth-authorize.html
Token Exchange | https://proviweb-d8764-c592e.web.app/oauth/token
OAuth Callable | oauthTokenExchange
Region | us-central1
Integration Docs | https://proviweb-d8764-c592e.web.app/docs-sso.html

<hr><h1>🎯 Summary</h1><p>PROVIWEB Connect utiliza OAuth 2.0 Authorization Code Flow con PKCE S256 para establecer una arquitectura de autenticación centralizada y segura.</p><p>El flujo puede resumirse como:</p><pre><code class="language-text">Application
     │
     │ Authorization Request
     ▼
PROVIWEB Connect
     │
     │ User Authentication
     ▼
Authorization
     │
     │ Authorization Code
     ▼
Application Callback
     │
     │ code + code_verifier
     ▼
PROVIWEB Backend
     │
     │ Validation
     ▼
Authenticated Application
</code></pre><p>El principio fundamental es:</p><blockquote><p><strong>La aplicación solicita identidad. PROVIWEB autentica al usuario. El usuario autoriza. El backend valida.</strong></p></blockquote><p>De esta manera, PROVIWEB puede funcionar como una identidad centralizada para múltiples aplicaciones sin compartir directamente las credenciales del usuario con cada aplicación.</p><hr><h2>🔗 Next</h2><p>Para integrar una aplicación con PROVIWEB, continúa con:</p><p><strong>Third-Party Integration</strong></p><p>Esta página explicará paso a paso cómo registrar una aplicación, configurar el <code inline="">client_id</code>, preparar PKCE, construir la URL de autorización, procesar el callback y realizar el intercambio del código.</p></body></html><!--EndFragment-->
</body>
</html>