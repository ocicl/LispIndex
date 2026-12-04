# Cryptography: Authentication

6 libraries

---

## cerberus

**System Name:** `cerberus`

**Purpose:** Kerberos (version 5) authentication implementation in Common Lisp.

**Why Use It:**
- **Kerberos V5**: Full Kerberos v5 protocol implementation
- **Active Directory**: Tested against Windows KDC/Active Directory
- **Portable**: Works across Lisp implementations and operating systems
- **Pure Lisp**: No external Kerberos library dependencies
- **Client and Server**: Both client authentication and server validation
- **GSS Support**: Wrap AP-REQ messages with KRB5 OID for GSS

**Best For:** Enterprise applications requiring Kerberos authentication, especially in Windows/AD environments.

**ocicl recipes:** [cerberus](https://github.com/ocicl/cerberus/blob/master/README.org)

**ocicl registry names:** `cerberus`

---


## glass

**System Name:** `glass`

**Purpose:** General Lisp Authentication Security Services - GSS-compatible API for Kerberos, NTLM, SPNEGO.

**Why Use It:**
- **GSS API**: Generalized security service API
- **Kerberos**: Full Kerberos support via cerberus library
- **NTLM**: Legacy Microsoft authentication
- **SPNEGO**: Negotiate protocol (wrapper for NTLM/Kerberos)
- **Generic Functions**: Portable authentication interface
- **Mutual Authentication**: Client/server authentication
- **Message Protection**: get-mic/verify-mic for integrity, wrap/unwrap for encryption
- **MIT Licensed**: Open source

**Best For:** Enterprise authentication, Kerberos integration, Windows interop.

**Note:** Created by Frank James. Works with cerberus, ntlm, and spnego libraries.

**ocicl recipes:** [glass](https://github.com/ocicl/glass/blob/master/README.org)

**ocicl registry names:** `glass`

---


## cl-sasl

**System Name:** `cl-sasl`

**Purpose:** SASL (Simple Authentication and Security Layer) client library per RFC 2222.

**Why Use It:**
- **Multiple Mechanisms**: PLAIN, DIGEST-MD5, ANONYMOUS support
- **Mechanism Selection**: Choose best mechanism from server list
- **Security Options**: Control cleartext and anonymous authentication
- **Ironclad Integration**: Uses Ironclad for cryptography
- **Standard API**: Common initargs for authentication

**Best For:** Email clients, XMPP clients, authentication protocols, network services.

**Note:** Depends on Ironclad. Supports standard SASL mechanisms for client authentication.

**ocicl recipes:** [cl-sasl](https://github.com/ocicl/cl-sasl/blob/master/README.org)

**ocicl registry names:** `cl-sasl`

---


## jose-20250217-345d8cf

**System Name:** `jose`

**Purpose:** JSON Object Signing and Encryption (JOSE) implementation.

**Why Use It:**
- **JWS Support**: JSON Web Signature implementation
- **JWT Support**: JSON Web Token handling
- **Security**: Cryptographic signing and encryption
- **Package Inferred**: Modern package-inferred-system design

**Best For:** Authentication, token-based security, API security, JSON Web Tokens.

**Note:** Licensed under BSD 2-Clause. Author: Eitaro Fukamachi. Version 0.1.0.

**ocicl recipes:** [jose](https://github.com/ocicl/jose/blob/master/README.org)

**ocicl registry names:** `jose`

---


## cl-scram

**System Name:** `cl-scram`

**Purpose:** Implements SCRAM-SHA-1 authentication in Common Lisp.

**Upstream:** [Project source](https://github.com/mprelude/cl-scram)

**ocicl recipes:** [cl-scram](https://github.com/ocicl/cl-scram/blob/master/README.org)

---


## cose-sign1

**System Name:** `cose`

**Purpose:** COSE_Sign1 implementation (Ed25519/ECDSA) for Common Lisp.

**Upstream:** [Project source](https://github.com/nathanvy/cose-sign1)

**ocicl recipes:** [cose-sign1](https://github.com/ocicl/cose-sign1/blob/main/README.org)

---
