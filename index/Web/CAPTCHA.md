# Web: CAPTCHA

3 libraries

---

## ayah-captcha

**System Name:** `ayah-captcha`

**Purpose:** Interface to the areYouAHuman.com play-through captcha API.

**Why Use It:**
- **Simple API Integration**: Provides straightforward functions to integrate play-through captcha functionality
- **Web Form Protection**: Enables interactive captcha verification for web applications
- **JSON-based Communication**: Uses JSON for API communication via cl-json and drakma
- **Easy Integration**: Minimal dependencies make it simple to add to existing web projects

**Best For:** Web applications needing human verification without traditional text-based CAPTCHAs, creating more user-friendly verification flows.

**Note:** MIT License. Requires areYouAHuman.com API credentials.

**ocicl recipes:** [ayah-captcha](https://github.com/ocicl/ayah-captcha/blob/master/README.org)

**ocicl registry names:** `ayah-captcha`

---


## kl-verify

**System Name:** `kl-verify`

**Purpose:** Library to generate simple verification code pictures (CAPTCHAs).

**Why Use It:**
- **CAPTCHA Generation**: Create verification code images
- **Simple API**: Easy-to-use interface for generating verification pictures
- **Image Library**: Uses the image library for rendering

**Best For:** Web forms, bot prevention, simple CAPTCHA needs.

**Note:** MIT license.

**ocicl recipes:** [kl-verify](https://github.com/ocicl/kl-verify/blob/master/README.org)

**ocicl registry names:** `kl-verify`

---


## cl-recaptcha

**System Name:** `cl-recaptcha`

**Purpose:** Google reCAPTCHA integration for Common Lisp.

**Why Use It:**
- **reCAPTCHA Integration**: Connects Lisp web code to the reCAPTCHA service
- **Page Challenges**: `challenge-js` and `challenge-ns` insert the challenge into a page
- **Verification**: `verify-captcha` checks the user's response
- **Dependencies**: Requires cl-ppcre, flexi-streams, jsown and drakma

**Best For:** Adding reCAPTCHA verification to a Lisp web site.

**Upstream:** [Project source](https://github.com/madnificent/cl-recaptcha)

**ocicl recipes:** [cl-recaptcha](https://github.com/ocicl/cl-recaptcha/blob/master/README.org)

**ocicl registry names:** `cl-recaptcha`

---
