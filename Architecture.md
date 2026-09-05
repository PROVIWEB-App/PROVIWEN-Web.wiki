<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🏗️ PROVIWEB Web &amp; Connect — Architecture</h1><blockquote><p><strong>Arquitectura técnica del ecosistema web de PROVIWEB, su sistema de identidad y la infraestructura de autenticación SSO/OAuth 2.0.</strong></p></blockquote><hr><h2>📌 Overview</h2><p><strong>PROVIWEB Web &amp; Connect</strong> está diseñado como una arquitectura modular que separa claramente:</p><ul><li><p>La experiencia pública de PROVIWEB.</p></li><li><p>La autenticación e identidad de usuarios.</p></li><li><p>El servidor de autorización OAuth.</p></li><li><p>La emisión e intercambio de códigos de autorización.</p></li><li><p>La integración con aplicaciones externas.</p></li><li><p>La validación de clientes y URLs de redirección.</p></li><li><p>La infraestructura backend ejecutada mediante Firebase Cloud Functions.</p></li></ul><p>El objetivo principal es permitir que PROVIWEB funcione no solamente como una plataforma independiente, sino también como un <strong>proveedor centralizado de identidad para su ecosistema de aplicaciones</strong>.</p><hr><h1>🧩 High-Level Architecture</h1><pre><code class="language-text">                         ┌─────────────────────────┐
                         │        PROVIWEB         │
                         │     Web Experience      │
                         │                         │
                         │  public/index.html      │
                         │  public/*.html          │
                         └────────────┬────────────┘
                                      │
                                      │ HTTPS
                                      ▼
                         ┌─────────────────────────┐
                         │    Firebase Hosting     │
                         │                         │
                         │  Static Web Experience  │
                         │  OAuth Authorization    │
                         │  Documentation         │
                         └────────────┬────────────┘
                                      │
                                      │
                     ┌────────────────┴────────────────┐
                     │                                 │
                     ▼                                 ▼
          ┌─────────────────────┐          ┌─────────────────────┐
          │ Firebase Auth       │          │ Cloud Functions     │
          │                     │          │                     │
          │ User Identity       │          │ OAuth Backend       │
          │ Authentication      │          │ Token Exchange      │
          │                     │          │ Validation           │
          └──────────┬──────────┘          └──────────┬──────────┘
                     │                                │
                     └────────────────┬───────────────┘
                                      │
                                      ▼
                         ┌─────────────────────────┐
                         │    OAuth Authorization  │
                         │                         │
                         │ authorization_code      │
                         │ PKCE S256               │
                         │ client_id               │
                         │ redirect_uri            │
                         │ scopes                  │
                         │ state                   │
                         └────────────┬────────────┘
                                      │
                         ┌────────────┴────────────┐
                         │                         │
                         ▼                         ▼
                ┌─────────────────┐       ┌─────────────────┐
                │ Official Apps   │       │ Third-Party     │
                │                 │       │ Applications    │
                │ ISRAVIO LINK    │       │                 │
                │ ADMIN           │       │ External Apps   │
                │ NUNTI           │       │ using PROVIWEB  │
                │ PULSO           │       │ SSO             │
                └─────────────────┘       └─────────────────┘
</code></pre><hr><h1>🏛️ Main Components</h1>
Component | Responsibility
-- | --
PROVIWEB Web | Public website and user-facing web experience
Firebase Hosting | Serves the public web application and OAuth pages
Firebase Authentication | Manages PROVIWEB user identity and authentication
Cloud Functions | Executes trusted backend OAuth operations
OAuth Authorization | Controls authorization requests from applications
OAuth Client Registry | Stores and validates registered applications
Authorization Code | Temporary credential used during the OAuth flow
PKCE S256 | Protects the authorization-code exchange
Official Applications | First-party applications integrated with PROVIWEB
Third-Party Applications | External applications authorized to use PROVIWEB identity

<p>These applications use PROVIWEB as their centralized identity provider.</p><p>The architecture therefore allows:</p><pre><code class="language-text">                PROVIWEB
                    │
          ┌─────────┼─────────┐
          │         │         │
          ▼         ▼         ▼
       NUNTI      PULSO     ADMIN
          │         │         │
          └─────────┼─────────┘
                    │
              Shared Identity
</code></pre><hr><h1>🌍 12. Third-Party Applications</h1><p>The architecture is not limited to official PROVIWEB applications.</p><p>External applications can integrate with PROVIWEB provided that they satisfy the OAuth requirements and are properly registered.</p><p>The intended model is:</p><pre><code class="language-text">Third-Party Application
          │
          │ OAuth
          ▼
      PROVIWEB
          │
          │ Authentication
          ▼
   PROVIWEB Identity
          │
          ▼
   Authorized Application
</code></pre><p>This establishes the foundation for a broader <strong>“Login with PROVIWEB”</strong> ecosystem.</p><hr><h1>🧱 13. Trust Boundaries</h1><p>One of the most important architectural principles is separating trusted backend operations from untrusted client environments.</p><pre><code class="language-text">┌─────────────────────────────────────────┐
│             UNTRUSTED AREA              │
│                                         │
│ Browser                                │
│ External Application                   │
│ Mobile Application                     │
│ Public JavaScript                      │
│                                         │
└──────────────────┬──────────────────────┘
                   │
                   │ HTTPS
                   ▼
┌─────────────────────────────────────────┐
│             TRUSTED AREA                │
│                                         │
│ Cloud Functions                        │
│ OAuth Validation                       │
│ Token Exchange                         │
│ Code Verification                      │
│ Firebase Integration                   │
│                                         │
└─────────────────────────────────────────┘
</code></pre><p>Sensitive authorization decisions should always be enforced by the trusted backend.</p><p>Client-side validation improves the user experience, but <strong>must never be considered the final security boundary</strong>.</p><hr><h1>🔄 14. Complete Authentication Sequence</h1><p>A complete login using PROVIWEB can be represented as:</p><pre><code class="language-text">1. Application
      │
      │ Authorization request
      ▼
2. PROVIWEB OAuth
      │
      │ Validate client
      │ Validate redirect URI
      │ Validate PKCE
      ▼
3. User Authentication
      │
      ▼
4. Firebase Authentication
      │
      ▼
5. User Authorization
      │
      ▼
6. Authorization Code
      │
      ▼
7. Application Callback
      │
      │ code + state
      ▼
8. Token Endpoint
      │
      │ code + code_verifier
      ▼
9. Cloud Function
      │
      │ Validate everything
      ▼
10. Token / Firebase Custom Token
      │
      ▼
11. Application
      │
      ▼
12. Authenticated PROVIWEB Session
</code></pre><hr><h1>🧪 15. Validation and Error Handling</h1><p>The architecture is designed around <strong>fail-closed validation</strong>.</p><p>If a security-critical parameter is invalid, the request should not continue.</p><p>Examples include:</p><pre><code class="language-text">Invalid client_id
        ↓
Reject

Invalid redirect_uri
        ↓
Reject

Unsupported response_type
        ↓
Reject

Unsupported scope
        ↓
Reject

Missing PKCE
        ↓
Reject

Invalid PKCE verifier
        ↓
Reject

Expired authorization code
        ↓
Reject

Already-used authorization code
        ↓
Reject
</code></pre><p>The principle is:</p><blockquote><p><strong>If the authorization request cannot be validated completely, authorization must not proceed.</strong></p></blockquote><hr><h1>🚀 16. Deployment Architecture</h1><p>The production architecture can be summarized as:</p><pre><code class="language-text">Git Repository
      │
      ▼
PROVIWEB Web Project
      │
      ├───────────────┐
      │               │
      ▼               ▼
Firebase Hosting   Cloud Functions
      │               │
      ▼               ▼
Public Web        OAuth Backend
      │               │
      └───────┬───────┘
              │
              ▼
       Firebase Services
</code></pre><p>This separation allows frontend changes and backend changes to evolve independently while maintaining clear security boundaries.</p><hr><h1>💻 17. Local Development</h1><p>During development, the project can be worked on locally before deployment to the production Firebase environment.</p><p>The conceptual model is:</p><pre><code class="language-text">Developer Machine
       │
       ▼
Local Project
       │
       ├── public/
       ├── functions/
       ├── Firebase configuration
       └── Documentation
       │
       ▼
Testing
       │
       ▼
Production Deployment
</code></pre><p>Production credentials, secrets and sensitive configuration should never be committed to the public repository.</p><hr><h1>🔒 18. Security Architecture Principles</h1><p>The architecture follows several fundamental principles:</p><h3>Least privilege</h3><p>Applications should request only the scopes they require.</p><h3>Strict validation</h3><p>OAuth parameters are validated before authorization proceeds.</p><h3>PKCE mandatory</h3><p>Authorization-code exchanges require PKCE S256.</p><h3>Exact redirect control</h3><p>Redirect URIs must correspond to registered application configuration.</p><h3>Short-lived credentials</h3><p>Authorization codes are temporary.</p><h3>One-time authorization codes</h3><p>A consumed authorization code cannot be reused.</p><h3>Backend enforcement</h3><p>Security-critical operations are performed by trusted backend infrastructure.</p><h3>Separation of concerns</h3><p>The public interface, identity system and OAuth backend have distinct responsibilities.</p><h3>Secure transport</h3><p>Production communication is performed through HTTPS.</p><hr><h1>📈 19. Scalability</h1><p>The architecture establishes a foundation that can evolve as the PROVIWEB ecosystem grows.</p><p>Future extensions can be incorporated without fundamentally changing the identity model.</p><p>Potential evolution includes:</p><pre><code class="language-text">                    PROVIWEB IDENTITY
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
       Android           Web             Other
          │                │                │
          ▼                ▼                ▼
      Official        Third-Party       External
       Apps              Apps          Services
</code></pre><p>The centralized identity model allows additional applications to be incorporated while maintaining a common authentication experience.</p><hr><h1>🧭 20. Architectural Philosophy</h1><p>PROVIWEB Web &amp; Connect is designed around a simple principle:</p><blockquote><p><strong>One identity, multiple applications, controlled access.</strong></p></blockquote><p>Instead of requiring every application to implement its own independent authentication system, PROVIWEB provides a centralized identity and authorization layer.</p><pre><code class="language-text">                  ┌─────────────────┐
                  │    PROVIWEB     │
                  │     IDENTITY    │
                  └────────┬────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
           App 1         App 2        App 3
              │            │            │
              └────────────┼────────────┘
                           │
                     Shared Identity
</code></pre><p>This architecture reduces duplicated authentication logic and creates a consistent foundation for the PROVIWEB ecosystem.</p><hr><h1>🔗 Related Wiki Pages</h1><ul><li><p><strong>Home</strong> — General overview of PROVIWEB Web &amp; Connect.</p></li><li><p><strong>PROVIWEB Connect</strong> — Identity and SSO ecosystem.</p></li><li><p><strong>OAuth 2.0 + PKCE</strong> — Detailed OAuth implementation.</p></li><li><p><strong>Third-Party Integration</strong> — How external applications integrate.</p></li><li><p><strong>API Reference</strong> — Backend endpoints and callable functions.</p></li><li><p><strong>Security</strong> — Security model and responsible disclosure.</p></li><li><p><strong>Local Development</strong> — Development and deployment environment.</p></li><li><p><strong>Official Apps</strong> — Applications integrated with PROVIWEB.</p></li><li><p><strong>FAQ</strong> — Frequently asked questions.</p></li><li><p><strong>Changelog</strong> — Evolution of the architecture.</p></li></ul><hr><h2>🎯 Final Objective</h2><p>The architecture of PROVIWEB Web &amp; Connect is intended to provide a <strong>secure, centralized and extensible identity layer</strong> capable of connecting the PROVIWEB platform with its own applications and with external software.</p><p>The long-term objective is to transform PROVIWEB into more than an application:</p><blockquote><p><strong>A complete digital ecosystem where a single PROVIWEB identity can securely connect users, applications and services.</strong></p></blockquote><hr><p><strong>PROVIWEB Web &amp; Connect</strong><br><em>One identity. Multiple experiences. One connected ecosystem.</em></p></body></html><!--EndFragment-->
</body>
</html>