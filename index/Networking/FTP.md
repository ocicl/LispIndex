# Networking: FTP

2 libraries

---

## cl-ftp

**System Name:** `cl-ftp`

**Purpose:** FTP client functionality for Common Lisp programs.

**Why Use It:**
- **File Transfer**: Retrieve and store files via FTP protocol
- **Passive Mode**: Support for NAT/firewall-friendly passive FTP connections
- **Simple API**: Macro-based connection management with automatic cleanup

**Best For:** File transfers, automation, backups, legacy system integration.

**Note:** MIT License.

**ocicl recipes:** [cl-ftp](https://github.com/ocicl/cl-ftp/blob/master/README.org)

**Additional ASDF systems:** `ftp`

**ocicl registry names:** `cl-ftp`, `ftp`

---


## lftp-wrapper-20241129-f35ef8e

**System Name:** `lftp-wrapper`

**Purpose:** Wrapper around the lftp program, used for a SFTP client.

**Why Use It:**
- **SFTP Client**: Secure FTP operations via lftp
- **Command Wrapper**: Programmatic lftp control
- **Secret Management**: Integration with secret-values
- **Logging**: Log4cl integration

**Best For:** SFTP file transfers, secure file operations, automation scripts.

**Note:** Licensed under WTFPL. Author: vindarel. Version 0.1.

**ocicl recipes:** [lftp-wrapper](https://github.com/ocicl/lftp-wrapper/blob/master/README.org)

**ocicl registry names:** `lftp-wrapper`

---
