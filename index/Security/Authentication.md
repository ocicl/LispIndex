# Security: Authentication

8 libraries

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

**Upstream:** [Project source](https://github.com/fukamachi/can)

**ocicl recipes:** [can](https://github.com/ocicl/can/blob/master/README.org)

**ocicl registry names:** `can`

---


## cl-pam

**System Name:** `cl-pam`

**Purpose:** Common Lisp bindings for libpam (Pluggable Authentication Modules).

**Upstream:** [Project source](https://github.com/calsys456/cl-pam)

**ocicl recipes:** [cl-pam](https://github.com/ocicl/cl-pam/blob/main/README.org)

---


## cl-password-store

**System Name:** `cl-password-store`

**Purpose:** Password management for Common Lisp (web) applications.

**Upstream:** [Project source](https://github.com/u-u-h/cl-password-store)

**ocicl recipes:** [cl-password-store](https://github.com/ocicl/cl-password-store/blob/master/README.org)

---


## reblocks-auth

**System Name:** `reblocks-auth`

**Purpose:** An authentication framework for the Reblocks web framework.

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


## zacl

**System Names:** `zacl`, `zacl-aserve`

**Purpose:** ACL-like layer for AllegroServe porting.

**Upstream:** [Project source](https://gitlab.common-lisp.net/dcooper/zacl)

**ocicl recipes:** [zacl](https://github.com/ocicl/zacl/blob/master/README.org)

---
