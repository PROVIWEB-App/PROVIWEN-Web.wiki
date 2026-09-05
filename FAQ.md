<html>
<body>
<!--StartFragment--><html><head></head><body><h1>❓ FAQ — PROVIWEB Web &amp; Connect</h1><p>Preguntas frecuentes sobre <strong>PROVIWEB Web</strong>, <strong>PROVIWEB Connect</strong> y el sistema de autenticación SSO.</p><hr><h1>🌐 ¿Qué es PROVIWEB Connect?</h1><p><strong>PROVIWEB Connect</strong> es la infraestructura de identidad y autenticación que permite a diferentes aplicaciones utilizar la identidad centralizada de PROVIWEB.</p><p>Su objetivo es permitir:</p><pre><code class="language-text">Una identidad
      ↓
Múltiples aplicaciones
      ↓
Un ecosistema conectado
</code></pre><p>Las aplicaciones pueden utilizar <strong>Iniciar sesión con PROVIWEB</strong> sin tener que implementar su propio sistema principal de autenticación.</p><hr><h1>🔐 ¿Qué protocolo utiliza PROVIWEB Connect?</h1><p>PROVIWEB Connect utiliza un flujo basado en:</p><ul><li><p>OAuth 2.0 Authorization Code.</p></li><li><p>PKCE.</p></li><li><p>PKCE S256.</p></li><li><p><code inline="">client_id</code>.</p></li><li><p><code inline="">redirect_uri</code>.</p></li><li><p><code inline="">state</code>.</p></li><li><p>Scopes.</p></li><li><p>Códigos de autorización temporales.</p></li></ul><hr><h1>🛡️ ¿PKCE es obligatorio?</h1><p>Sí.</p><p>Las integraciones con PROVIWEB Connect deben utilizar:</p><pre><code class="language-text">code_challenge_method=S256
</code></pre><p>El cliente debe generar un <code inline="">code_verifier</code> y utilizarlo posteriormente durante el intercambio del código de autorización.</p><hr><h1>🔑 ¿Qué es un <code inline="">client_id</code>?</h1><p>El <code inline="">client_id</code> identifica a una aplicación dentro de PROVIWEB Connect.</p><p>Ejemplo:</p><pre><code class="language-text">com.israviolink.app
</code></pre><p>Cada aplicación debe utilizar su propio identificador registrado.</p><hr><h1>🧩 ¿Puedo inventar mi propio <code inline="">client_id</code>?</h1><p>No.</p><p>El cliente debe estar registrado en PROVIWEB Connect.</p><p>El backend utiliza esta información para determinar si la aplicación está autorizada a iniciar un flujo OAuth.</p><hr><h1>🔗 ¿Qué es una <code inline="">redirect_uri</code>?</h1><p>Es la dirección a la que PROVIWEB Connect devuelve al usuario después del proceso de autorización.</p><p>Por ejemplo:</p><pre><code class="language-text">proviweb://oauth/callback/app
</code></pre><p>En aplicaciones web también puede utilizarse una URL HTTPS registrada.</p><hr><h1>🚫 ¿Puedo utilizar cualquier <code inline="">redirect_uri</code>?</h1><p>No.</p><p>La <code inline="">redirect_uri</code> debe estar registrada para el <code inline="">client_id</code> correspondiente.</p><p>La validación es estricta.</p><p>Por ejemplo:</p><pre><code class="language-text">proviweb://oauth/callback/app
</code></pre><p>no debe considerarse automáticamente igual a:</p><pre><code class="language-text">proviweb://oauth/callback/app/
</code></pre><hr><h1>📱 ¿PROVIWEB Connect funciona con aplicaciones Android?</h1><p>Sí.</p><p>El sistema está diseñado para integrarse con aplicaciones que puedan implementar OAuth 2.0 + PKCE.</p><p>En Android, el callback puede utilizar un esquema personalizado registrado por la aplicación.</p><p>Ejemplo:</p><pre><code class="language-text">proviweb://oauth/callback/app
</code></pre><hr><h1>🌐 ¿También puedo integrar una página web?</h1><p>Sí.</p><p>Las aplicaciones web pueden utilizar PROVIWEB Connect siempre que implementen correctamente el flujo OAuth y utilicen una <code inline="">redirect_uri</code> registrada.</p><p>La integración debe mantener las mismas reglas de seguridad:</p><ul><li><p>HTTPS.</p></li><li><p>PKCE.</p></li><li><p><code inline="">state</code>.</p></li><li><p>Validación de <code inline="">redirect_uri</code>.</p></li><li><p>Validación del cliente.</p></li></ul><hr><h1>👤 ¿La aplicación recibe la contraseña del usuario?</h1><p>No.</p><p>La contraseña principal del usuario debe permanecer dentro del sistema de autenticación de PROVIWEB.</p><p>El flujo está diseñado para que la aplicación reciba el resultado de la autorización, no la contraseña del usuario.</p><hr><h1>🎟️ ¿Qué es el código de autorización?</h1><p>Es un código temporal generado después de que el usuario se autentica y autoriza la aplicación.</p><p>Conceptualmente:</p><pre><code class="language-text">Usuario
   ↓
Autenticación
   ↓
Autorización
   ↓
Authorization Code
   ↓
Aplicación
</code></pre><p>Posteriormente, el cliente utiliza ese código en el proceso de intercambio.</p><hr><h1>⏱️ ¿Puedo reutilizar un código?</h1><p>No.</p><p>Los códigos de autorización están diseñados para utilizarse una sola vez.</p><p>Después de un intercambio exitoso, el código debe considerarse consumido.</p><hr><h1>🔐 ¿Qué ocurre si alguien obtiene mi código?</h1><p>El código por sí solo no debería ser suficiente para completar correctamente el flujo cuando PKCE está implementado.</p><p>El cliente debe disponer también del <code inline="">code_verifier</code> correspondiente.</p><p>Además, PROVIWEB valida elementos como:</p><pre><code class="language-text">client_id
redirect_uri
code
code_verifier
</code></pre><hr><h1>🧠 ¿Qué es <code inline="">state</code>?</h1><p><code inline="">state</code> es un valor generado por la aplicación antes de iniciar la autorización.</p><p>Ejemplo:</p><pre><code class="language-text">state=ABC123XYZ
</code></pre><p>Cuando PROVIWEB devuelve al usuario a la aplicación, esta debe comprobar que el <code inline="">state</code> recibido coincide con el que generó originalmente.</p><p>Esto ayuda a proteger el flujo contra solicitudes OAuth no solicitadas y ataques CSRF.</p><hr><h1>📦 ¿Qué scopes existen?</h1><p>Actualmente se contemplan:</p><pre><code class="language-text">profile
email
qav
</code></pre><p>Cada scope representa un nivel de acceso diferente.</p><p>Las aplicaciones deben solicitar solamente los scopes necesarios.</p><hr><h1>👤 ¿Puedo solicitar todos los scopes?</h1><p>Técnicamente una aplicación puede solicitar varios scopes disponibles cuando sean necesarios para su funcionamiento.</p><p>Sin embargo, se recomienda aplicar el principio de mínimo privilegio.</p><p>Si solamente necesitas:</p><pre><code class="language-text">profile
</code></pre><p>no solicites:</p><pre><code class="language-text">profile email qav
</code></pre><p>sin una razón funcional.</p><hr><h1>🏗️ ¿Puedo crear una aplicación de terceros?</h1><p>Sí, siempre que la aplicación pueda registrarse e integrarse correctamente con PROVIWEB Connect.</p><p>El proceso general es:</p><pre><code class="language-text">Registrar aplicación
        ↓
Obtener client_id
        ↓
Registrar redirect_uri
        ↓
Implementar OAuth
        ↓
Implementar PKCE
        ↓
Implementar state
        ↓
Probar
        ↓
Integrar
</code></pre><hr><h1>🆔 ¿Una aplicación de terceros tiene los mismos permisos que una aplicación oficial?</h1><p>No necesariamente.</p><p>Los permisos dependen de la configuración del cliente y de los scopes solicitados y autorizados.</p><p>Cada aplicación debe considerarse un cliente independiente.</p><hr><h1>🔄 ¿Qué sucede si el usuario cancela?</h1><p>La aplicación debe manejar correctamente la cancelación.</p><p>No debe asumir que el usuario está autenticado simplemente porque el navegador regresó al <code inline="">redirect_uri</code>.</p><p>El cliente debe comprobar el resultado recibido y manejar el error o cancelación correspondiente.</p><hr><h1>⚠️ ¿Qué pasa si el <code inline="">state</code> no coincide?</h1><p>La aplicación debe rechazar el resultado.</p><p>Conceptualmente:</p><pre><code class="language-text">state generado
      ≠
state recibido
      ↓
   RECHAZAR
</code></pre><p>Nunca se debe continuar automáticamente con un callback cuyo <code inline="">state</code> no coincida.</p><hr><h1>⚠️ ¿Qué ocurre si el PKCE es incorrecto?</h1><p>El intercambio debe fallar.</p><p>Un <code inline="">code_verifier</code> que no corresponda al <code inline="">code_challenge</code> utilizado durante la autorización no debe permitir completar el proceso.</p><hr><h1>🔄 ¿Puedo modificar el <code inline="">redirect_uri</code> después de iniciar la autorización?</h1><p>No se debe modificar.</p><p>El <code inline="">redirect_uri</code> utilizado durante el intercambio debe corresponder con el utilizado durante la autorización y con la configuración registrada para el cliente.</p><hr><h1>🌎 ¿PROVIWEB Connect funciona solamente con las aplicaciones de PROVIWEB?</h1><p>No.</p><p>La infraestructura está diseñada para soportar tanto:</p><ul><li><p>Aplicaciones oficiales.</p></li><li><p>Aplicaciones externas autorizadas.</p></li></ul><p>Esto permite que PROVIWEB Connect pueda evolucionar hacia un ecosistema más amplio.</p><hr><h1>📱 ¿Cuáles son las aplicaciones oficiales actuales?</h1><p>Actualmente se contemplan:</p>
Aplicación | client_id
-- | --
ISRAVIO LINK | com.israviolink.app
ISRAVIO Admin | com.israviolink.admin
Nunti | com.israviolink.nunti
Pulso | com.israviolink.pulso

<hr><h1>🎵 PROVIWEB Connect en una frase</h1><blockquote><p><strong>Una identidad PROVIWEB que permite conectar múltiples aplicaciones de forma segura mediante OAuth 2.0 + PKCE.</strong></p></blockquote><hr><h1>📚 Documentación relacionada</h1><ul><li><p><strong>Home</strong> — Introducción al proyecto.</p></li><li><p><strong>Architecture</strong> — Arquitectura.</p></li><li><p><strong>PROVIWEB Connect</strong> — Sistema de identidad.</p></li><li><p><strong>OAuth 2.0 + PKCE</strong> — Flujo OAuth.</p></li><li><p><strong>Third-Party Integration</strong> — Integración.</p></li><li><p><strong>API Reference</strong> — API.</p></li><li><p><strong>Security</strong> — Seguridad.</p></li><li><p><strong>Local Development</strong> — Desarrollo local.</p></li><li><p><strong>Official Apps</strong> — Aplicaciones oficiales.</p></li><li><p><strong>Changelog</strong> — Historial de cambios.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>