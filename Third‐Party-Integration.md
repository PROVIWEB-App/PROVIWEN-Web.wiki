<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌍 PROVIWEB Connect — Third-Party Integration</h1><blockquote><p><strong>Guía para desarrolladores que desean integrar una aplicación externa con la identidad PROVIWEB.</strong></p></blockquote><hr><h2>📌 Overview</h2><p>PROVIWEB Connect permite que aplicaciones externas integren <strong>“Iniciar sesión con PROVIWEB”</strong> utilizando OAuth 2.0 Authorization Code Flow con <strong>PKCE S256</strong>.</p><p>Una integración típica sigue este proceso:</p><pre><code class="language-text">1. Register Application
        ↓
2. Configure Redirect URI
        ↓
3. Generate PKCE
        ↓
4. Generate State
        ↓
5. Open PROVIWEB Authorization
        ↓
6. User Authentication
        ↓
7. Receive Authorization Code
        ↓
8. Validate State
        ↓
9. Exchange Code
        ↓
10. Create Application Session
</code></pre><hr><h1>🚀 Before You Start</h1><p>Antes de integrar PROVIWEB Connect, la aplicación debe contar con:</p><ul><li><p>Un <code inline="">client_id</code> registrado.</p></li><li><p>Un <code inline="">redirect_uri</code> registrado.</p></li><li><p>Soporte para OAuth 2.0 Authorization Code Flow.</p></li><li><p>Soporte para PKCE S256.</p></li><li><p>Generación segura de <code inline="">state</code>.</p></li><li><p>Capacidad para almacenar temporalmente <code inline="">code_verifier</code>.</p></li><li><p>Capacidad para procesar el callback OAuth.</p></li><li><p>Conexión HTTPS en producción.</p></li></ul><hr><h1>🆔 1. Register Your Application</h1><p>El primer paso consiste en registrar la aplicación como cliente OAuth de PROVIWEB.</p><p>La aplicación recibirá un:</p><pre><code class="language-text">client_id
</code></pre><p>Ejemplo:</p><pre><code class="language-text">my-application
</code></pre><p>El <code inline="">client_id</code> identifica a la aplicación ante PROVIWEB.</p><h3>Importante</h3><p>El <code inline="">client_id</code> no debe considerarse un secreto.</p><p>No contiene las credenciales del usuario ni sustituye al <code inline="">code_verifier</code>.</p><hr><h1>🔗 2. Configure the Redirect URI</h1><p>La aplicación debe proporcionar el URI donde recibirá el callback.</p><p>Ejemplo para una aplicación móvil:</p><pre><code class="language-text">proviweb://oauth/callback/myapp
</code></pre><p>Ejemplo para una aplicación web:</p><pre><code class="language-text">https://example.com/oauth/callback
</code></pre><p>El URI utilizado durante la autorización debe coincidir con el registrado.</p><pre><code class="language-text">Registered URI
      │
      ▼
Requested URI
      │
   ┌──┴──┐
   │     │
 Match  No Match
   │     │
   ▼     ▼
Accept  Reject
</code></pre><hr><h1>🔐 3. Generate PKCE</h1><p>Antes de iniciar la autorización, la aplicación debe generar un <code inline="">code_verifier</code>.</p><p>Ejemplo conceptual:</p><pre><code class="language-text">code_verifier = RANDOM_VALUE
</code></pre><p>Este valor debe mantenerse privado dentro de la aplicación durante el flujo.</p><p>Después se genera:</p><pre><code class="language-text">code_challenge =
    BASE64URL(
        SHA256(code_verifier)
    )
</code></pre><p>Y se utilizará:</p><pre><code class="language-text">code_challenge_method=S256
</code></pre><h3>Nunca</h3><p>No envíes el <code inline="">code_verifier</code> en la URL inicial de autorización.</p><hr><h1>🎲 4. Generate State</h1><p>La aplicación también debe generar un valor aleatorio para <code inline="">state</code>.</p><p>Ejemplo:</p><pre><code class="language-text">state = RANDOM_STATE_VALUE
</code></pre><p>La aplicación debe conservar este valor y compararlo con el <code inline="">state</code> recibido en el callback.</p><pre><code class="language-text">Generated state
      │
      ▼
Authorization
      │
      ▼
Callback state
      │
      ▼
Compare
      │
   ┌──┴──┐
   │     │
 Match  Different
   │     │
   ▼     ▼
Continue Reject
</code></pre><hr><h1>🌐 5. Build the Authorization URL</h1><p>La URL de autorización de PROVIWEB es:</p><pre><code class="language-text">https://proviweb-d8764-c592e.web.app/oauth-authorize.html
</code></pre><p>La aplicación debe construir una solicitud incluyendo los parámetros necesarios.</p><p>Ejemplo:</p><pre><code class="language-text">https://proviweb-d8764-c592e.web.app/oauth-authorize.html
?client_id=YOUR_CLIENT_ID
&amp;redirect_uri=YOUR_REDIRECT_URI
&amp;response_type=code
&amp;scope=profile%20email
&amp;state=YOUR_STATE
&amp;code_challenge=YOUR_CODE_CHALLENGE
&amp;code_challenge_method=S256
</code></pre><h3>Parámetros</h3>
Parameter | Required | Description
-- | -- | --
client_id | Yes | Identifies the application
redirect_uri | Yes | Registered callback URI
response_type | Yes | Must be code
scope | Yes | Requested access
state | Yes | Client-generated state
code_challenge | Yes | PKCE challenge
code_challenge_method | Yes | Must be S256

<hr><h1>🧭 Recommended Implementation Order</h1><p>Si estás desarrollando una nueva integración, sigue este orden:</p><pre><code class="language-text">1. Register OAuth Client
        ↓
2. Configure Redirect URI
        ↓
3. Implement PKCE
        ↓
4. Implement State
        ↓
5. Build Authorization URL
        ↓
6. Open PROVIWEB
        ↓
7. Handle Callback
        ↓
8. Validate State
        ↓
9. Exchange Authorization Code
        ↓
10. Create Application Session
        ↓
11. Test Error Cases
        ↓
12. Deploy
</code></pre><hr><h1>🎯 Integration Philosophy</h1><p>PROVIWEB Connect está diseñado para que una aplicación pueda integrar identidad PROVIWEB sin apropiarse del proceso de autenticación.</p><p>La responsabilidad queda distribuida de forma clara:</p><pre><code class="language-text">Application
    │
    ├── Initiates OAuth
    ├── Generates PKCE
    ├── Generates State
    ├── Handles Callback
    └── Creates Application Session
             │
             ▼
       PROVIWEB Connect
             │
             ├── Authenticates User
             ├── Requests Authorization
             ├── Validates Client
             ├── Validates Redirect
             ├── Validates PKCE
             └── Exchanges Authorization Code
</code></pre><p>El resultado es una integración basada en estándares, con una separación clara entre <strong>identidad, autorización y funcionalidad de la aplicación</strong>.</p><hr><h1>🔗 Next</h1><p>Continúa con:</p><p><strong>API Reference</strong></p><p>En esa página se documentarán formalmente los endpoints, funciones, parámetros, respuestas, errores y contratos de comunicación disponibles en PROVIWEB Connect.</p><hr><h2>🌐 PROVIWEB Connect</h2><blockquote><p><strong>Integrate once. Connect to the PROVIWEB ecosystem.</strong></p></blockquote></body></html><!--EndFragment-->
</body>
</html>