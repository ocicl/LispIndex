# Networking: Protocols

20 libraries

---

## cl-gopher

**System Name:** `cl-gopher`

**Purpose:** Library for the Gopher protocol (clients and servers).

**Why Use It:**
- **Gopher Protocol**: Full Gopher protocol implementation
- **Client and Server**: Build both clients and servers
- **Sample Client**: Includes example client
- **Multiple Implementations**: Works on SBCL, CCL, ECL

**Best For:** Gopher protocol applications (retro internet, simple content serving).

**ocicl recipes:** [cl-gopher](https://github.com/ocicl/cl-gopher/blob/master/README.org)

**ocicl registry names:** `cl-gopher`

---


## cl-flowd

**System Name:** `cl-flowd`

**Purpose:** NetFlow log reader for flowd log files.

**Why Use It:**
- **NetFlow**: Read NetFlow data from flowd logs
- **Network Analysis**: Analyze network flow data
- **Flow Records**: Parse and format flow records
- **Flowd Integration**: Works with flowd collector

**Best For:** Network monitoring, traffic analysis, security analysis.

**Note:** Supports modern flowd datastore format.

**ocicl recipes:** [cl-flowd](https://github.com/ocicl/cl-flowd/blob/master/README.org)

**ocicl registry names:** `cl-flowd`

---


## cl-netstring-plus

**System Name:** `cl-netstring+`

**Purpose:** Library for working with modified netstring format (Netstring+).

**Why Use It:**
- **Netstring Format**: Modified netstrings with hex headers and linefeed terminators
- **Binary Streams**: Work with byte streams efficiently
- **Readability**: Linefeed separators easier to read than commas
- **Portability**: Hexadecimal headers align well with fixed-size types
- **Static Compilation**: Macros precompute static netstrings at compile time
- **UTF-8 Support**: Built-in UTF-8 encoding for non-data portions

**Best For:** Network protocols, message framing, binary data interchange.

**Note:** MIT License.

**ocicl recipes:** [cl-netstring-plus](https://github.com/ocicl/cl-netstring-plus/blob/master/README.org)

**ocicl registry names:** `cl-netstring_plus`

---


## cl-netstrings

**System Name:** `cl-netstrings`

**Purpose:** Library for handling netstrings as described in DJB's specification.

**Why Use It:**
- **Netstring Protocol**: Implement DJB's netstring format
- **Length-Prefixed**: Self-describing message format with length prefix
- **Binary Safe**: Handle arbitrary binary data safely
- **Simple Format**: Minimal protocol overhead

**Best For:** Network protocols, message serialization, data framing.

**Note:** MIT License.

**ocicl recipes:** [cl-netstrings](https://github.com/ocicl/cl-netstrings/blob/master/README.org)

**ocicl registry names:** `cl-netstrings`

---


## nbd

**System Name:** `nbd`

**Purpose:** Network Block Device server library.

**Why Use It:**
- **NBD Server**: Implement NBD servers
- **Block Device Export**: Export block devices over network
- **Package Inference**: Uses wild-package-inferred-system
- **In-Memory Example**: Includes simple in-memory implementation
- **Network Storage**: Network-attached storage implementation

**Best For:** Creating network block device servers for distributed storage systems.

**ocicl recipes:** [nbd](https://github.com/ocicl/nbd/blob/master/README.org)

**ocicl registry names:** `nbd`

---


## trivial-ldap

**System Name:** `trivial-ldap`

**Purpose:** TRIVIAL-LDAP is a one file, all Common Lisp client implementation of parts of RFC 2261.

**Why Use It:**
- **LDAP Client**: LDAP directory access
- **RFC 2261**: LDAP protocol implementation
- **Pure Lisp**: All Common Lisp
- **SSL Support**: Secure LDAP
- **Usocket**: Network support
- **Yacc**: Protocol parsing
- **Clarified Artistic**: Open source license

**Best For:** Applications needing to query or update LDAP directories for authentication or data access.

**ocicl recipes:** [trivial-ldap](https://github.com/ocicl/trivial-ldap/blob/master/README.org)

**ocicl registry names:** `trivial-ldap`

---


## cl-libssh2

**System Name:** `libssh2`

**Purpose:** Common Lisp bindings to libssh2.

**Upstream:** [Project source](https://github.com/alxchk/cl-libssh2)

**ocicl recipes:** [cl-libssh2](https://github.com/ocicl/cl-libssh2/blob/master/README.org)

---


## cl-rtnetlink

**System Name:** `cl-rtnetlink`

**Purpose:** A direct Linux NETLINK_ROUTE client for Common Lisp.

**Upstream:** [Project source](https://github.com/atgreen/cl-rtnetlink)

**ocicl recipes:** [cl-rtnetlink](https://github.com/ocicl/cl-rtnetlink/blob/main/README.org)

**ocicl registry names:** `cl-rtnetlink`

---


## cl-wireguard-overlay

**System Name:** `cl-wireguard-overlay`

**Purpose:** Deterministic topology and adaptive path planning for WireGuard overlays in Common Lisp.

**Upstream:** [Project source](https://github.com/atgreen/cl-wireguard-overlay)

**ocicl recipes:** [cl-wireguard-overlay](https://github.com/ocicl/cl-wireguard-overlay/blob/main/README.org)

**ocicl registry names:** `cl-wireguard-overlay`

---


## org-davep-dict

**System Name:** `org-davep-dict`

**Purpose:** RFC2229 client for Common Lisp.

**Upstream:** [Project source](https://github.com/davep/org-davep-dict)

**ocicl recipes:** [org-davep-dict](https://github.com/ocicl/org-davep-dict/blob/master/README.org)

---


## org-davep-dictrepl

**System Name:** `org-davep-dictrepl`

**Purpose:** RFC2229 client REPL for Common Lisp.

**Upstream:** [Project source](https://github.com/davep/org-davep-dictrepl)

**ocicl recipes:** [org-davep-dictrepl](https://github.com/ocicl/org-davep-dictrepl/blob/master/README.org)

---


## packet-crafting

**System Name:** `packet-crafting`

**Purpose:** A project to allow the manipulation of network packets.

**Upstream:** [Project source](https://github.com/mets634/packet-crafting)

**ocicl recipes:** [packet-crafting](https://github.com/ocicl/packet-crafting/blob/master/README.org)

**ocicl registry names:** `packet-crafting`

---


## phos

**System Name:** `phos`

**Purpose:** Gemini client library and experimental GUI.

**Upstream:** [Project source](https://github.com/omar-polo/phos)

**ocicl recipes:** [phos](https://github.com/ocicl/phos/blob/master/README.org)

**ocicl registry names:** `phos`

---


## plokami

**System Name:** `plokami`

**Purpose:** Common Lisp PCAP Interface.

**Upstream:** [Project source](https://github.com/atomontage/plokami)

**ocicl recipes:** [plokami](https://github.com/ocicl/plokami/blob/master/README.org)

---


## purgatory

**System Name:** `purgatory`

**Purpose:** A client implementation of the 9P file protocol.

**Upstream:** [Project source](https://notabug.org/cage/purgatory)

**ocicl recipes:** [purgatory](https://github.com/ocicl/purgatory/blob/master/README.org)

**ocicl registry names:** `purgatory`

---


## smallnet

**System Name:** `smallnet`

**Purpose:** A Common Lisp client library for the Gemini and Gopher protocols.

**Upstream:** [Project source](https://git.sr.ht/~nytpu/smallnet)

**ocicl recipes:** [smallnet](https://github.com/ocicl/smallnet/blob/master/README.org)

**ocicl registry names:** `smallnet`

---


## telnetlib-for-common-lisp

**System Name:** `telnetlib`

**Purpose:** A Telnet client library for Common Lisp.

**Upstream:** [Project source](https://github.com/brianjcj/telnetlib-for-common-lisp)

**ocicl recipes:** [telnetlib-for-common-lisp](https://github.com/ocicl/telnetlib-for-common-lisp/blob/master/README.org)

**ocicl registry names:** `telnetlib`

---


## tftp

**System Name:** `tftp`

**Purpose:** An implementation of the TFTP protocol.

**Upstream:** [Project source](https://github.com/Shinmera/tftp)

**ocicl recipes:** [tftp](https://github.com/ocicl/tftp/blob/master/README.org)

**ocicl registry names:** `tftp`

---


## trivial-nntp

**System Name:** `trivial-nntp`

**Purpose:** Common lisp tools for connecting to and crawling around NNTP servers.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-nntp)

**ocicl recipes:** [trivial-nntp](https://github.com/ocicl/trivial-nntp/blob/master/README.org)

**ocicl registry names:** `trivial-nntp`

---


## trivial-ssh

**System Name:** `trivial-ssh`

**Purpose:** An SSH client library for Common Lisp (Built on libssh2).

**Upstream:** [Project source](https://github.com/eudoxia0/trivial-ssh)

**ocicl recipes:** [trivial-ssh](https://github.com/ocicl/trivial-ssh/blob/master/README.org)

**ocicl registry names:** `trivial-ssh`

---
