# Networking: SMTP

2 libraries

---

## cl-smtp

**System Name:** `cl-smtp`

**Purpose:** SMTP client for sending email from Common Lisp.

**Why Use It:**
- **RFC 5321**: Compliant SMTP implementation
- **Authentication**: Supports PLAIN and LOGIN mechanisms
- **SSL/TLS**: Can use cl+ssl for secure connections
- **Attachments**: Send emails with file attachments
- **Simple API**: `send-email` function with keyword arguments
- **Well-Tested**: Stable and widely used
- **Multiple Recipients**: Support for To, CC, BCC fields

**Best For:** Sending email notifications, alerts, and reports from applications.

**Note:** De facto standard SMTP client for Common Lisp.

**ocicl recipes:** [cl-smtp](https://github.com/ocicl/cl-smtp/blob/master/README.org)

**ocicl registry names:** `cl-smtp`

---


## smtp

**System Names:** `smtp`, `smtp/core`, `smtp/pure-tls`, `smtp/dkim`, `smtp/delivery`

**Purpose:** SMTP client and MIME message builder with TLS, authentication, connection pooling, and DKIM signing.

**Upstream:** [Project source](https://github.com/lispnik/smtp)

**ocicl recipes:** [smtp](https://github.com/ocicl/smtp/blob/main/README.org)

**ocicl registry names:** `smtp`, `smtp/core`, `smtp/delivery`, `smtp/dkim`, `smtp/pure-tls`

---
