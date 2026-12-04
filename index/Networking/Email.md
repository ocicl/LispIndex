# Networking: Email

9 libraries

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


## mailgun

**System Name:** `mailgun`

**Purpose:** Send transactional emails via Mailgun HTTP API from Common Lisp.

**Why Use It:**
- **No SMTP Setup**: HTTP API, no SMTP servers needed
- **HTML Templates**: Embed HTML using markup syntax
- **Free Tier**: 10,000 emails/month free
- **send**: Main function with HTML template support
- **Transactional**: Designed for application emails

**Best For:** Transactional emails, web applications, notification systems.

**Note:** By Alexander Artemenko. Easier than SMTP for modern web apps.

**ocicl recipes:** [mailgun](https://github.com/ocicl/mailgun/blob/master/README.org)

**ocicl registry names:** `mailgun`

---


## clonsigna

**System Name:** `clonsigna`

**Purpose:** Library for handling character encodings and conversions in SBCL.

**Why Use It:**
- **SBCL-Specific**: Optimized for SBCL implementation
- **Encoding Support**: Handle various character encodings
- **External Formats**: Work with flexi-streams external formats

**Best For:** SBCL applications requiring encoding conversions, text processing.

**Note:** SBCL only. Limited documentation, consult source code.

**ocicl recipes:** [clonsigna](https://github.com/ocicl/clonsigna/blob/master/README.org)

**ocicl registry names:** `clonsigna`

---


## mel-base

**System Name:** `mel-base`

**Purpose:** Email and mail folder protocols for Common Lisp.

**Why Use It:**
- **Email**: Comprehensive email handling
- **IMAP**: IMAP folder support
- **POP3**: POP3 mail retrieval
- **SMTP**: SMTP mail sending
- **Maildir**: Maildir folder format
- **MIME**: MIME message parsing and generation
- **RFC2822**: RFC2822 message format support
- **Base64/QP**: Base64 and Quoted-Printable encoding
- **SSL Support**: Optional SSL/TLS via CL+SSL

**Best For:** Email clients, mail processing systems, automated email handling, or applications requiring comprehensive email protocol support.

**ocicl recipes:** [mel-base](https://github.com/ocicl/mel-base/blob/master/README.org)

**ocicl registry names:** `mel-base`

---


## cl-sendgrid

**System Name:** `sendgrid`

**Purpose:** Send emails with SendGrid's API.

**Upstream:** [Project source](https://github.com/vindarel/cl-sendgrid)

**ocicl recipes:** [cl-sendgrid](https://github.com/ocicl/cl-sendgrid/blob/master/README.org)

**ocicl registry names:** `sendgrid`

---


## copimap

**System Name:** `copimap`

**Purpose:** IMAP client library for Common Lisp.

**Upstream:** [Project source](https://github.com/mishoo/copimap.lisp)

**ocicl recipes:** [copimap](https://github.com/ocicl/copimap/blob/master/README.org)

**ocicl registry names:** `copimap`

---


## dartsclemailaddress

**System Name:** `dartsclemailaddress`

**Purpose:** Email address parsing and validation for Common Lisp.

**Upstream:** [Project source](https://github.com/deterministic-arts/DartsCLEmailAddress)

**ocicl recipes:** [dartsclemailaddress](https://github.com/ocicl/dartsclemailaddress/blob/master/README.org)

---


## imap

**System Name:** `imap`

**Purpose:** POP, IMAP and SMTP client support for Common Lisp.

**Upstream:** [Project source](https://github.com/franzinc/imap)

**ocicl recipes:** [imap](https://github.com/ocicl/imap/blob/master/README.org)

---


## smtp

**System Names:** `smtp`, `smtp/core`, `smtp/pure-tls`, `smtp/dkim`, `smtp/delivery`

**Purpose:** SMTP client and MIME message builder with TLS, authentication, connection pooling, and DKIM signing.

**Upstream:** [Project source](https://github.com/lispnik/smtp)

**ocicl recipes:** [smtp](https://github.com/ocicl/smtp/blob/main/README.org)

**ocicl registry names:** `smtp`, `smtp/core`, `smtp/delivery`, `smtp/dkim`, `smtp/pure-tls`

---
