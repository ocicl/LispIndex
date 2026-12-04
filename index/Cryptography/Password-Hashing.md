# Cryptography: Password-Hashing

3 libraries

---

## cl-bcrypt

**System Name:** `cl-bcrypt`

**Purpose:** Generate, parse, and verify bcrypt password hashes.

**Why Use It:**
- **Password Hashing**: Secure password hashing with bcrypt
- **Standards Compliant**: Supports algorithm identifiers 2a and 2b
- **Pure Lisp**: No external dependencies
- **Security**: Industry-standard password hashing
- **Simple API**: Easy password creation and verification

**Best For:** Applications requiring secure password storage.

**ocicl recipes:** [cl-bcrypt](https://github.com/ocicl/cl-bcrypt/blob/master/README.org)

**ocicl registry names:** `cl-bcrypt`

---


## cl-pass

**System Name:** `cl-pass`

**Purpose:** Password hashing and verification library.

**Why Use It:**
- **Secure Hashing**: PBKDF2-based password hashing
- **Simple API**: Easy `hash` and `check-password` functions
- **Secure**: Uses strong cryptographic hashing

**Best For:** Applications requiring secure password storage.

**Note:** Originally part of hermetic, factored out for reuse.

**ocicl recipes:** [cl-pass](https://github.com/ocicl/cl-pass/blob/master/README.org)

**ocicl registry names:** `cl-pass`

---


## cl-crypt

**System Name:** `crypt`

**Purpose:** Common Lisp implementation of the Unix crypt password hashing function.

**Why Use It:**
- **Unix compatibility**: Generate and verify Unix-style password hashes
- **Legacy support**: Work with traditional crypt passwords
- **Simple interface**: Direct crypt function implementation

**Best For:** Systems requiring Unix password compatibility, legacy authentication, and password migration.

**Note:** GPL license. By John A.R. Williams. Simple password hashing utility.

**ocicl recipes:** [cl-crypt](https://github.com/ocicl/cl-crypt/blob/master/README.org)

**ocicl registry names:** `crypt`

---
