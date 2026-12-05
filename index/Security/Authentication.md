# Security: Authentication

12 libraries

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


## cl-gss

**System Name:** `cl-gss`

**Purpose:** Common Lisp bindings for GSS-API (Generic Security Services).

**Why Use It:**
- **Kerberos Support**: GSS-API authentication
- **Security Services**: Encryption, signing, verification
- **Standard Protocol**: Industry-standard security API
- **Memory Management**: Automatic cleanup via finalization

**Best For:** Kerberos authentication, enterprise security, secure communications.

**Note:** Wraps native GSS-API libraries for security operations.

**ocicl recipes:** [cl-gss](https://github.com/ocicl/cl-gss/blob/master/README.org)

**ocicl registry names:** `cl-gss`

---


## cl-one-time-passwords

**System Name:** `cl-one-time-passwords`

**Purpose:** Implementation of HOTP and TOTP one-time password algorithms (RFC 4226, RFC 6238).

**Why Use It:**
- **HOTP Support**: HMAC-based one-time passwords
- **TOTP Support**: Time-based one-time passwords
- **Two-Factor Auth**: Compatible with Google Authenticator and similar apps
- **QR Code Integration**: Easy secret sharing via QR codes
- **RFC Compliant**: Full implementation of RFC 4226 and RFC 6238
- **Configurable**: Adjustable digits, time steps, HMAC modes

**Best For:** Two-factor authentication, secure login systems, API authentication.

**Note:** Standard open source license. Production use requires thorough testing.

**ocicl recipes:** [cl-one-time-passwords](https://github.com/ocicl/cl-one-time-passwords/blob/master/README.org)

**ocicl registry names:** `cl-one-time-passwords`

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


## anansi

**System Name:** `anansi`

**Purpose:** Rate-limiting for concurrent function calls and login verification.

**Why Use It:**
- **Rate Limiting**: Prevent abuse through call rate limiting
- **Login Protection**: Verify login attempts with rate limits
- **Concurrent Safety**: Thread-safe rate limiting for concurrent calls
- **Security**: Protection against brute-force attacks
- **Flexible**: Configurable rate limits

**Best For:** Web applications, authentication systems, API endpoints requiring rate limiting and brute-force protection.

**Note:** Helps prevent denial-of-service and brute-force attacks.

**ocicl recipes:** [anansi](https://github.com/ocicl/anansi/blob/master/README.org)

**ocicl registry names:** `anansi`

---


## can

**System Name:** `can`

**Purpose:** A role-based access control library for Common Lisp.

**Why Use It:**
- **Role-based Access**: Role-based access right control library
- **Mito Roles**: Example stores user roles in a Mito DAO table
- **Resource Rules**: Methods like `user-roles-for-resource` grant roles such as `:owner` for a specific resource

**Best For:** Applications using Mito that need role-based permission checks.

**Upstream:** [Project source](https://github.com/fukamachi/can)

**ocicl recipes:** [can](https://github.com/ocicl/can/blob/master/README.org)

**ocicl registry names:** `can`

---


## cl-pam

**System Name:** `cl-pam`

**Purpose:** Common Lisp bindings for libpam (Pluggable Authentication Modules).

**Why Use It:**
- **Two Packages**: `PAM/RAW` gives thin CFFI wrappers and `PAM` a high-level interface
- **MOP Handle Class**: PAM items such as user and service are CLOS slots on `pam:handle`
- **Condition Errors**: Failures signal `pam:pam-error` with handle, function name, arguments and errno
- **Cross-Platform**: Supports Linux-PAM and OpenPAM on macOS and BSD from one system

**Best For:** Authenticating users against PAM from Lisp.

**Note:** Depends on CFFI, closer-mop and split-sequence.

**Upstream:** [Project source](https://github.com/calsys456/cl-pam)

**ocicl recipes:** [cl-pam](https://github.com/ocicl/cl-pam/blob/main/README.org)

---


## cl-password-store

**System Name:** `cl-password-store`

**Purpose:** Password management for Common Lisp (web) applications.

**Why Use It:**
- **Hashed Storage**: Stores no cleartext, using a hash algorithm of your choice through ironclad
- **SQL Backend**: Stores users in any database supported by clsql
- **Reset Tokens**: One-time tokens for password reset, suitable for mailing
- **Confirmed Signup**: User creation can use confirmation tokens
- **Extensible Users**: Users can be strings or subclasses of `user-token-mixin`

**Best For:** Web applications that need user and password management on an SQL database.

**Note:** Tested on Allegro Common Lisp and SBCL; licensed under LLGPL.

**Upstream:** [Project source](https://github.com/u-u-h/cl-password-store)

**ocicl recipes:** [cl-password-store](https://github.com/ocicl/cl-password-store/blob/master/README.org)

---


## cl-scram

**System Name:** `cl-scram`

**Purpose:** Implements SCRAM-SHA-1 authentication in Common Lisp.

**Why Use It:**
- **SCRAM-SHA-1**: Supports everything a client needs to do SCRAM login with SHA1
- **Ironclad Crypto**: Uses ironclad for all cryptographic functions, with no DIY crypto
- **MongoDB Motivation**: Written because cl-mongo lacked SCRAM-SHA1 authentication

**Best For:** Clients needing SCRAM-SHA-1 authentication, such as MongoDB logins.

**Upstream:** [Project source](https://github.com/mprelude/cl-scram)

**ocicl recipes:** [cl-scram](https://github.com/ocicl/cl-scram/blob/master/README.org)

---


## reblocks-auth

**System Name:** `reblocks-auth`

**Purpose:** An authentication framework for the Reblocks web framework.

**Why Use It:**
- **Authentication**: Adds authentication to a Reblocks application
- **Identity Providers**: Users can log in through identity providers; right now only GitHub is supported
- **Mito Storage**: Uses Mito to store users and their provider data
- **User Records**: Each user has a unique nickname and an optional email

**Best For:** Reblocks sites that want GitHub login with users stored in a database.

**Upstream:** [Project source](https://github.com/40ants/reblocks-auth)

**ocicl recipes:** [reblocks-auth](https://github.com/ocicl/reblocks-auth/blob/master/README.org)

**ocicl registry names:** `reblocks-auth`

---


## system-auth

**System Name:** `system-auth`

**Purpose:** Authenticate against accounts on the local system (Linux PAM, Windows NT Accounts).

**Upstream:** [Project source](https://codeberg.org/shinmera/system-auth)

**ocicl recipes:** [system-auth](https://github.com/ocicl/system-auth/blob/main/README.org)

---
