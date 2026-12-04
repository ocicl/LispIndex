# Web: Authentication

8 libraries

---

## hermetic

**System Name:** `hermetic`

**Purpose:** Simple authentication for Clack-based Common Lisp web applications.

**Why Use It:**
- **Clack Integration**: Built for Clack framework
- **PBKDF2**: Secure password hashing (SHA1/256/512)
- **Role-Based**: User role management
- **Session Management**: Login/logout handling
- **Authorization**: auth macro for protecting routes
- **Flexible**: Non-opinionated, no database coupling
- **MIT Licensed**: Permissive licensing

**Best For:** Web app authentication, Clack applications, role-based access control.

**Note:** Created by Fernando Borretti. Avoids weak hashing like SHA-256 alone.

**ocicl recipes:** [hermetic](https://github.com/ocicl/hermetic/blob/master/README.org)

**ocicl registry names:** `hermetic`

---


## cl-jwt

**System Name:** `cl-jwt`

**Purpose:** JSON Web Token (JWT) encoding and decoding.

**Why Use It:**
- **JWT Support**: Create and validate JWTs for authentication
- **Standard Algorithms**: HMAC, RSA, and ECDSA signing
- **Claims**: Handle standard and custom JWT claims

**Best For:** API authentication, OAuth, microservices, secure token exchange.

**Note:** JWT (RFC 7519) implementation.

---


## clath

**System Name:** `clath`

**Purpose:** Single sign-on middleware for Clack web applications.

**Why Use It:**
- **OAuth Support**: OAuth1.0a, OAuth2, and OpenID Connect
- **Multiple Providers**: Google, Twitter, LinkedIn, StackExchange, Reddit, GitHub
- **Clack Integration**: Drop-in middleware for Clack apps
- **Session Management**: Automatic user session handling

**Best For:** Web authentication, single sign-on, Clack web apps.

**Note:** Apache License 2.0.

**ocicl recipes:** [clath](https://github.com/ocicl/clath/blob/master/README.org)

**ocicl registry names:** `clath`

---


## cl-keycloak

**System Name:** `cl-keycloak`

**Purpose:** Connect with Keycloak OIDC (OpenID Connect) and request user information.

**Why Use It:**
- **Keycloak Integration**: Connect to Keycloak identity provider
- **OIDC Support**: OpenID Connect authentication
- **User Info**: Retrieve authenticated user information
- **Identity Management**: Integrate with Keycloak IAM

**Best For:** Web authentication, SSO integration, identity management with Keycloak.

**Note:** GPLv3 licensed. Basic Keycloak OIDC client.

**ocicl recipes:** [cl-keycloak](https://github.com/ocicl/cl-keycloak/blob/master/README.org)

**ocicl registry names:** `cl-keycloak`

---


## cl-oauth

**System Name:** `cl-oauth`

**Purpose:** Implementation of OAuth 1.0a standard in Common Lisp.

**Why Use It:**
- **OAuth Protocol**: Implement OAuth 1.0a authentication
- **Service Provider**: Server-side OAuth implementation
- **Consumer Support**: Client-side OAuth for accessing protected resources
- **Signature Methods**: HMAC-SHA1 signature support
- **Token Management**: Request and access token handling

**Best For:** OAuth-enabled web services, API authentication, third-party integrations.

**Note:** LGPL License.

**ocicl recipes:** [cl-oauth](https://github.com/ocicl/cl-oauth/blob/master/README.org)

**ocicl registry names:** `cl-oauth`

---


## hunchentoot-single-signon

**System Name:** `hunchentoot-single-signon`

**Purpose:** SPNEGO authentication implementation for Hunchentoot.

**Why Use It:**
- **SSO Support**: Single sign-on via SPNEGO
- **Kerberos**: Kerberos authentication integration
- **Windows Auth**: Windows domain authentication
- **Enterprise Integration**: Corporate network SSO
- **GSS-API**: Generic Security Service API support

**Best For:** Enterprise web apps, corporate intranets, Kerberos environments.

**Note:** Licensed under BSD. Author: Elias Martenson. Depends on cl-gss.

**ocicl recipes:** [hunchentoot-single-signon](https://github.com/ocicl/hunchentoot-single-signon/blob/master/README.org)

**ocicl registry names:** `hunchentoot-single-signon`

---


## hunchentoot-auth

**System Name:** `hunchentoot-auth`

**Purpose:** Authentication support for Hunchentoot.

**Why Use It:**
- **Authentication**: User authentication framework for Hunchentoot
- **Realm Management**: Support for authentication realms
- **Session Integration**: Integrate authentication with Hunchentoot sessions
- **User Management**: User account management
- **Persistence**: Uses cl-store for user data persistence
- **Thread-Safe**: Uses bordeaux-threads for concurrent access
- **HTML Generation**: Uses cl-who for authentication forms

**Best For:** Hunchentoot web applications requiring user authentication, login systems, and access control.

**ocicl recipes:** [hunchentoot-auth](https://github.com/ocicl/hunchentoot-auth/blob/master/README.org)

**ocicl registry names:** `hunchentoot-auth`

---


## session-token

**System Name:** `session-token`

**Purpose:** Simple session token generation library.

**Why Use It:**
- **Token Generation**: Create secure session tokens
- **CL-ISAAC**: Uses ISAAC PRNG for randomness
- **Simple API**: Straightforward token creation
- **Session Management**: Support for web session handling
- **BSD License**: Permissive licensing

**Best For:** Web applications requiring secure session token generation for user authentication and session management.

**ocicl recipes:** [session-token](https://github.com/ocicl/session-token/blob/master/README.org)

**ocicl registry names:** `session-token`

---
