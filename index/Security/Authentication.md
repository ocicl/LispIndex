# Security: Authentication

2 libraries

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

---


