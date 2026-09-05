<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🔐 Security — PROVIWEB Connect</h1><p>La seguridad es un componente fundamental de <strong>PROVIWEB Connect</strong>.</p><p>El sistema está diseñado para permitir que aplicaciones externas utilicen la identidad de PROVIWEB sin necesidad de recibir ni almacenar las credenciales principales del usuario.</p><p>PROVIWEB Connect utiliza una arquitectura basada en <strong>OAuth 2.0 Authorization Code + PKCE</strong>, validaciones estrictas de clientes y redirecciones, códigos de autorización temporales y controles del lado del servidor.</p><hr><h1>🛡️ Principios de seguridad</h1><p>La arquitectura de PROVIWEB Connect sigue varios principios fundamentales:</p><ul><li><p>🔑 Las aplicaciones no reciben las contraseñas de PROVIWEB.</p></li><li><p>🔐 PKCE S256 es obligatorio.</p></li><li><p>🎯 Las <code inline="">redirect_uri</code> son validadas estrictamente.</p></li><li><p>🆔 Cada aplicación utiliza un <code inline="">client_id</code> registrado.</p></li><li><p>🎟️ Los códigos de autorización son temporales y de un solo uso.</p></li><li><p>🔄 El intercambio del código se realiza mediante el backend.</p></li><li><p>📦 Los scopes limitan la información solicitada.</p></li><li><p>🧩 La autorización está vinculada al cliente que inició el proceso.</p></li><li><p>🌐 Las comunicaciones de producción utilizan HTTPS.</p></li><li><p>🚫 Las solicitudes OAuth inválidas deben ser rechazadas.</p></li></ul><hr><h1>🔑 OAuth 2.0 Authorization Code</h1><p>PROVIWEB Connect utiliza el flujo:</p><pre><code class="language-text">Authorization Code
</code></pre><p>El usuario se autentica directamente con PROVIWEB.</p><p>La aplicación cliente no necesita conocer la contraseña del usuario.</p><p>El flujo general es:</p><pre><code class="language-text">Aplicación
    │
    │ Solicitud OAuth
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
    │ Código temporal
    ▼
Aplicación
    │
    │ Intercambio + PKCE
    ▼
Backend PROVIWEB
</code></pre><p>Este diseño separa claramente:</p><p><strong>Autenticación → Autorización → Aplicación</strong></p><hr><h1>🔐 PKCE S256</h1><p>PKCE es obligatorio para las integraciones de PROVIWEB Connect.</p><p>El cliente genera un <code inline="">code_verifier</code> aleatorio.</p><p>Posteriormente genera:</p><pre><code class="language-text">code_challenge = BASE64URL(SHA256(code_verifier))
</code></pre><p>Durante la autorización se envía:</p><pre><code class="language-text">code_challenge
</code></pre><p>Durante el intercambio se envía:</p><pre><code class="language-text">code_verifier
</code></pre><p>PROVIWEB verifica que ambos correspondan.</p><hr><h2>¿Por qué PKCE?</h2><p>Un código de autorización por sí solo no debe ser suficiente para completar una autenticación.</p><p>Si un atacante consiguiera interceptar el código, todavía necesitaría el <code inline="">code_verifier</code> asociado a la solicitud original.</p><p>Por esta razón, PKCE proporciona una capa adicional de protección para aplicaciones móviles, de escritorio y otros clientes públicos.</p><hr><h1>🎯 Validación de <code inline="">client_id</code></h1><p>Cada aplicación integrada con PROVIWEB Connect debe disponer de un <code inline="">client_id</code>.</p><p>Ejemplo:</p><pre><code class="language-text">com.israviolink.app
</code></pre><p>El backend valida que el cliente exista y que esté autorizado para utilizar PROVIWEB Connect.</p><p>Una aplicación no puede simplemente inventar un <code inline="">client_id</code> y asumir que será aceptado.</p><hr><h1>🔗 Validación de <code inline="">redirect_uri</code></h1><p>La <code inline="">redirect_uri</code> es uno de los elementos más importantes del modelo de seguridad.</p><p>La URI utilizada por el cliente debe coincidir con una URI registrada para ese cliente.</p><p>Ejemplo registrado:</p><pre><code class="language-text">proviweb://oauth/callback/app
</code></pre><p>Una URI diferente debe ser rechazada.</p><p>Esto evita escenarios en los que una aplicación maliciosa intenta redirigir la respuesta OAuth hacia una ubicación controlada por un atacante.</p><hr><h1>🧩 Vinculación cliente + redirect</h1><p>PROVIWEB Connect no considera suficientes por separado:</p><pre><code class="language-text">client_id
</code></pre><p>y:</p><pre><code class="language-text">redirect_uri
</code></pre><p>La combinación debe ser válida.</p><p>Conceptualmente:</p><pre><code class="language-text">client_id
     +
redirect_uri
     +
solicitud OAuth
</code></pre><p>debe corresponder a una configuración registrada.</p><p>Esto evita que un cliente autorizado intente utilizar una redirección perteneciente a otra aplicación.</p><hr><h1>🎟️ Protección de los códigos de autorización</h1><p>Los códigos de autorización utilizados por PROVIWEB Connect tienen un ciclo de vida limitado.</p><p>El sistema contempla:</p><ul><li><p>Expiración.</p></li><li><p>Uso único.</p></li><li><p>Asociación con el cliente.</p></li><li><p>Asociación con la <code inline="">redirect_uri</code>.</p></li><li><p>Validación PKCE.</p></li><li><p>Validación en el backend.</p></li></ul><p>Una vez utilizado correctamente, un código no debe poder utilizarse nuevamente.</p><p>Conceptualmente:</p><pre><code class="language-text">Código generado
      │
      ▼
Código válido
      │
      ├── Intercambio correcto ──► Código consumido
      │
      ├── Expirado ──────────────► Rechazado
      │
      ├── Reutilizado ───────────► Rechazado
      │
      └── PKCE incorrecto ───────► Rechazado
</code></pre><hr><h1>🧠 <code inline="">state</code></h1><p>Las aplicaciones cliente deben generar un valor <code inline="">state</code> para cada proceso de autorización.</p><p>Ejemplo:</p><pre><code class="language-text">state=ABC123XYZ
</code></pre><p>La aplicación debe almacenar temporalmente el valor generado y compararlo con el recibido en el callback.</p><p>Conceptualmente:</p><pre><code class="language-text">state_generado
       │
       ▼
PROVIWEB
       │
       ▼
state_recibido
       │
       ▼
¿Coinciden?
   │       │
  Sí       No
   │       │
   ▼       ▼
Continuar  Rechazar
</code></pre><p>El <code inline="">state</code> ayuda a proteger al cliente contra respuestas OAuth no solicitadas y ataques CSRF.</p><hr><h1>📦 Scopes y mínimo privilegio</h1><p>PROVIWEB Connect utiliza scopes para limitar el acceso solicitado por cada aplicación.</p><p>Actualmente se contemplan:</p><pre><code class="language-text">profile
email
qav
</code></pre><p>Una aplicación debe solicitar únicamente los permisos que necesita.</p><p>Por ejemplo, si una aplicación solamente necesita información básica del perfil:</p><pre><code class="language-text">scope=profile
</code></pre><p>No debería solicitar:</p><pre><code class="language-text">scope=profile email qav
</code></pre><p>sin una razón funcional para hacerlo.</p><p>Este principio reduce la cantidad de información que una aplicación necesita manejar.</p><hr><h1>🚫 No almacenar contraseñas de PROVIWEB</h1><p>Las aplicaciones integradas no deben solicitar, almacenar ni procesar la contraseña principal del usuario de PROVIWEB.</p><p>El proceso correcto es:</p><pre><code class="language-text">Usuario
   │
   ▼
PROVIWEB
   │
   │ Autenticación
   ▼
PROVIWEB Connect
   │
   │ Autorización
   ▼
Aplicación
</code></pre><p>La aplicación confía en el resultado de autenticación proporcionado por PROVIWEB Connect.</p><hr><h1>🌐 HTTPS</h1><p>Las comunicaciones de producción deben utilizar HTTPS.</p><p>Esto protege los datos transmitidos entre:</p><ul><li><p>Aplicaciones.</p></li><li><p>Navegadores.</p></li><li><p>PROVIWEB Connect.</p></li><li><p>Backend.</p></li><li><p>Endpoints OAuth.</p></li></ul><p>No se deben implementar integraciones de producción utilizando conexiones HTTP sin cifrado.</p><hr><h1>🏗️ Seguridad del backend</h1><p>Las validaciones críticas deben realizarse en el servidor.</p><p>El cliente no debe considerarse una fuente confiable para determinar:</p><ul><li><p>Si un cliente existe.</p></li><li><p>Si una <code inline="">redirect_uri</code> es válida.</p></li><li><p>Si un código es válido.</p></li><li><p>Si un código ya fue utilizado.</p></li><li><p>Si PKCE es correcto.</p></li><li><p>Si una autorización puede completarse.</p></li></ul><p>La decisión final debe pertenecer al backend de PROVIWEB.</p><hr><h1>🔒 Trust Boundaries</h1><p>PROVIWEB Connect establece diferentes niveles de confianza.</p><pre><code class="language-text">┌───────────────────────────────┐
│           Usuario             │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│       PROVIWEB Connect        │
│       Zona de confianza       │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│       Backend PROVIWEB        │
│     Validación y emisión      │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│       Aplicación cliente      │
│       Zona no confiable       │
└───────────────────────────────┘
</code></pre><p>La aplicación cliente debe tratarse como un entorno potencialmente manipulable.</p><p>Por esta razón, las decisiones de seguridad importantes no deben depender exclusivamente del código del cliente.</p><hr><h1>🧪 Validación de solicitudes</h1><p>Las solicitudes OAuth deben validarse antes de continuar.</p><p>Entre los elementos que pueden ser comprobados se encuentran:</p><pre><code class="language-text">client_id
redirect_uri
response_type
scope
state
code_challenge
code_challenge_method
</code></pre><p>Una solicitud incompleta, inválida o incompatible con la configuración del cliente debe ser rechazada.</p><hr><h1>⚠️ Protección contra reutilización</h1><p>Un código de autorización no debe poder utilizarse repetidamente.</p><p>Ejemplo:</p><pre><code class="language-text">Primer intercambio
      │
      ▼
   Válido
      │
      ▼
Código consumido
</code></pre><p>Intento posterior:</p><pre><code class="language-text">Mismo código
     │
     ▼
  Rechazado
</code></pre><p>Esto reduce el riesgo asociado con la exposición accidental o interceptación de códigos.</p><hr><h1>🔐 Protección de secretos</h1><p>Los secretos, claves privadas, credenciales y configuraciones sensibles no deben almacenarse dentro del repositorio público.</p><p>Nunca se deben publicar:</p><pre><code class="language-text">passwords
private keys
service account credentials
API secrets
tokens
Firebase Admin credentials
</code></pre><p>Tampoco deben incluirse accidentalmente en:</p><ul><li><p>Commits.</p></li><li><p>Issues.</p></li><li><p>Pull Requests.</p></li><li><p>Logs.</p></li><li><p>Capturas de pantalla.</p></li><li><p>Documentación pública.</p></li></ul><hr><h1>🧹 Logs y datos sensibles</h1><p>Los logs deben evitar almacenar información sensible innecesaria.</p><p>Especialmente:</p><ul><li><p>Contraseñas.</p></li><li><p>Tokens.</p></li><li><p><code inline="">code_verifier</code>.</p></li><li><p>Credenciales privadas.</p></li><li><p>Datos personales que no sean necesarios para diagnosticar un problema.</p></li></ul><p>Cuando sea necesario registrar información relacionada con una solicitud OAuth, se recomienda minimizar los datos almacenados.</p><hr><h1>🧪 Pruebas de seguridad</h1><p>Las integraciones deben probar, como mínimo:</p><ul><li><p><code inline="">client_id</code> válido.</p></li><li><p><code inline="">client_id</code> inválido.</p></li><li><p><code inline="">redirect_uri</code> válida.</p></li><li><p><code inline="">redirect_uri</code> inválida.</p></li><li><p>Scope permitido.</p></li><li><p>Scope no permitido.</p></li><li><p>PKCE válido.</p></li><li><p>PKCE inválido.</p></li><li><p><code inline="">state</code> válido.</p></li><li><p><code inline="">state</code> incorrecto.</p></li><li><p>Código válido.</p></li><li><p>Código expirado.</p></li><li><p>Código reutilizado.</p></li><li><p>Usuario que cancela la autorización.</p></li><li><p>Solicitudes incompletas.</p></li></ul><p>Las pruebas deben realizarse sin intentar acceder a cuentas o datos de terceros.</p><hr><h1>🚨 Reporte de vulnerabilidades</h1><p>Si se encuentra una vulnerabilidad de seguridad en PROVIWEB o PROVIWEB Connect, debe reportarse de forma responsable.</p><p>No se recomienda publicar públicamente los detalles técnicos de una vulnerabilidad antes de que pueda ser investigada y corregida.</p><p>Un reporte útil debería incluir:</p><ul><li><p>Descripción del problema.</p></li><li><p>Componente afectado.</p></li><li><p>Pasos para reproducirlo.</p></li><li><p>Impacto potencial.</p></li><li><p>Evidencia técnica mínima necesaria.</p></li><li><p>Información adicional que pueda ayudar a reproducir el problema.</p></li></ul><p>No deben incluirse contraseñas, tokens, credenciales privadas ni información personal innecesaria.</p><p>Para conocer el procedimiento oficial de reporte, consulte:</p><pre><code class="language-text">SECURITY.md
</code></pre><p>del repositorio.</p><hr><h1>🛡️ Safe Harbor</h1><p>Las pruebas de seguridad deben realizarse de forma responsable.</p><p>No están permitidas actividades que impliquen:</p><ul><li><p>Acceso no autorizado a cuentas.</p></li><li><p>Robo de credenciales.</p></li><li><p>Exfiltración de información.</p></li><li><p>Interrupción deliberada del servicio.</p></li><li><p>Destrucción o modificación de datos.</p></li><li><p>Ataques contra usuarios reales.</p></li><li><p>Ingeniería social contra usuarios o colaboradores.</p></li><li><p>Denegación de servicio.</p></li></ul><p>Las investigaciones deben limitarse a demostrar el problema con el menor impacto posible.</p><hr><h1>🔄 Rotación de credenciales</h1><p>Si una credencial o secreto se expone accidentalmente:</p><ol><li><p>Debe considerarse comprometido.</p></li><li><p>Debe revocarse o rotarse.</p></li><li><p>Deben revisarse los sistemas afectados.</p></li><li><p>Deben eliminarse las credenciales expuestas del código.</p></li><li><p>Debe evitarse reutilizar el secreto comprometido.</p></li></ol><p>Eliminar un secreto de un commit posterior <strong>no significa necesariamente que nunca haya estado expuesto</strong>.</p><p>Por esta razón, una credencial publicada debe considerarse comprometida hasta que sea rotada.</p><hr><h1>🧱 Seguridad en Firebase y Cloud Functions</h1><p>La infraestructura backend de PROVIWEB utiliza servicios de Firebase y Cloud Functions.</p><p>Las operaciones sensibles deben mantenerse del lado del servidor.</p><p>La aplicación cliente no debe asumir que ocultar una funcionalidad en la interfaz constituye una medida de seguridad.</p><p>La seguridad debe aplicarse mediante:</p><pre><code class="language-text">Autenticación
     +
Autorización
     +
Validación backend
     +
Reglas de acceso
</code></pre><hr><h1>👨‍💻 Responsabilidades del desarrollador</h1><p>Los desarrolladores que integren PROVIWEB Connect son responsables de:</p><ul><li><p>Proteger <code inline="">state</code>.</p></li><li><p>Proteger <code inline="">code_verifier</code>.</p></li><li><p>Utilizar HTTPS.</p></li><li><p>Validar callbacks.</p></li><li><p>Validar errores.</p></li><li><p>No almacenar contraseñas de PROVIWEB.</p></li><li><p>Solicitar scopes mínimos.</p></li><li><p>No modificar las <code inline="">redirect_uri</code> registradas.</p></li><li><p>Proteger los datos recibidos.</p></li><li><p>No publicar secretos.</p></li><li><p>Mantener actualizadas sus dependencias.</p></li><li><p>Implementar correctamente el flujo OAuth.</p></li></ul><hr><h1>📋 Checklist de seguridad</h1><p>Antes de poner una integración en producción:</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> OAuth Authorization Code implementado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> PKCE S256 implementado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">code_verifier</code> generado de forma segura.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">state</code> generado para cada flujo.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">state</code> validado en el callback.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">client_id</code> registrado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">redirect_uri</code> registrada.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> <code inline="">redirect_uri</code> validada.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Scopes mínimos.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> HTTPS habilitado.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> No se almacenan contraseñas de PROVIWEB.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los códigos no se reutilizan.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los errores OAuth se manejan correctamente.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los secretos están fuera del repositorio.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Los logs no exponen información sensible.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se probaron escenarios de fallo.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se revisaron las dependencias.</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Se verificó la configuración de producción.</p></li></ul><hr><h1>🧭 Modelo de seguridad resumido</h1><p>El modelo de seguridad de PROVIWEB Connect puede resumirse así:</p><pre><code class="language-text">             PROVIWEB
                 │
                 │ Autenticación
                 ▼
        ┌──────────────────┐
        │ PROVIWEB Connect │
        └────────┬─────────┘
                 │
        Authorization Code
                 │
                 ▼
              PKCE
                 │
                 ▼
        Validación Backend
                 │
                 ▼
        Aplicación Cliente
</code></pre><p>Cada capa cumple una función diferente:</p>
Capa | Función
-- | --
Autenticación | Verificar la identidad del usuario
OAuth | Delegar autorización
PKCE | Proteger el código de autorización
state | Proteger el flujo iniciado por el cliente
client_id | Identificar la aplicación
redirect_uri | Controlar dónde puede regresar la respuesta
Scopes | Limitar los permisos
Backend | Ejecutar validaciones confiables
HTTPS | Proteger las comunicaciones
Código temporal | Evitar reutilización de credenciales

<hr><h1>🚀 Seguridad como parte del ecosistema</h1><p>PROVIWEB Connect no considera la seguridad como una característica independiente.</p><p>Forma parte de toda la arquitectura:</p><pre><code class="language-text">                    PROVIWEB
                       │
          ┌────────────┼────────────┐
          │            │            │
      Identidad      OAuth        Backend
          │            │            │
          └────────────┼────────────┘
                       │
                      PKCE
                       │
                       ▼
                Aplicaciones
</code></pre><p>El objetivo es proporcionar una infraestructura donde una misma identidad PROVIWEB pueda utilizarse de manera controlada en diferentes aplicaciones, manteniendo separados los límites de confianza y reduciendo la exposición de credenciales.</p><blockquote><p><strong>La identidad se centraliza.</strong></p><p><strong>La autorización se controla.</strong></p><p><strong>Las credenciales permanecen protegidas.</strong></p><p><strong>Cada aplicación conserva su propio dominio funcional.</strong></p></blockquote><hr><h1>📚 Documentación relacionada</h1><ul><li><p><strong>Architecture</strong> — Arquitectura general del sistema.</p></li><li><p><strong>PROVIWEB Connect</strong> — Funcionamiento del sistema SSO.</p></li><li><p><strong>OAuth 2.0 + PKCE</strong> — Flujo de autenticación y autorización.</p></li><li><p><strong>Third-Party Integration</strong> — Integración de aplicaciones externas.</p></li><li><p><strong>API Reference</strong> — Referencia de endpoints.</p></li><li><p><strong>Local Development</strong> — Configuración del entorno local.</p></li><li><p><strong>SECURITY.md</strong> — Política oficial de seguridad del repositorio.</p></li></ul></body></html><!--EndFragment-->
</body>
</html>