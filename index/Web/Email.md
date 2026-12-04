# Web: Email

3 libraries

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


## cl-sendgrid

**System Name:** `sendgrid`

**Purpose:** Send emails with SendGrid's API.

**Upstream:** [Project source](https://github.com/vindarel/cl-sendgrid)

**ocicl recipes:** [cl-sendgrid](https://github.com/ocicl/cl-sendgrid/blob/master/README.org)

**ocicl registry names:** `sendgrid`

---


## dartsclemailaddress

**System Name:** `dartsclemailaddress`

**Purpose:** Email address parsing and validation for Common Lisp.

**Upstream:** [Project source](https://github.com/deterministic-arts/DartsCLEmailAddress)

**ocicl recipes:** [dartsclemailaddress](https://github.com/ocicl/dartsclemailaddress/blob/master/README.org)

---
