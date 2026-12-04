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

**Why Use It:**
- **Direct Netlink**: Encodes the kernel UAPI directly instead of invoking command-line networking tools
- **Broad Operations**: Link inspection and updates, IPv4/IPv6 addresses, routes and permanent neighbors
- **Per-Transaction Sockets**: Opens a private netlink socket per transaction, using the thread's network namespace
- **Typed Errors**: Reports `rtnetlink-error` with the original errno and `rtnetlink-protocol-error` for malformed data

**Best For:** Inspecting and configuring Linux network interfaces from SBCL without shelling out.

**Note:** SBCL client for Linux only; mutation operations generally require `CAP_NET_ADMIN`.

**Upstream:** [Project source](https://github.com/atgreen/cl-rtnetlink)

**ocicl recipes:** [cl-rtnetlink](https://github.com/ocicl/cl-rtnetlink/blob/main/README.org)

**ocicl registry names:** `cl-rtnetlink`

---


## cl-wireguard-overlay

**System Name:** `cl-wireguard-overlay`

**Purpose:** Deterministic topology and adaptive path planning for WireGuard overlays in Common Lisp.

**Why Use It:**
- **Topology Planning**: Plans the peering graph, using a full mesh for small networks and bounded zone and region rings as they grow
- **Path Selection**: Chooses among reachable paths with hysteresis, leaving unhealthy paths immediately
- **MTU Search**: Runs a bounded MTU search, shrinking at once and growing only after repeated confirmation
- **Pure Policy**: Uses `observe` and `apply` callbacks so it works with netlink clients, `wg` helpers, cloud APIs or simulators

**Best For:** Building the control plane of a multi-node WireGuard overlay with deterministic, testable decisions.

**Note:** It decides policy only and does not configure WireGuard itself.

**Upstream:** [Project source](https://github.com/atgreen/cl-wireguard-overlay)

**ocicl recipes:** [cl-wireguard-overlay](https://github.com/ocicl/cl-wireguard-overlay/blob/main/README.org)

**ocicl registry names:** `cl-wireguard-overlay`

---


## org-davep-dict

**System Name:** `org-davep-dict`

**Purpose:** RFC2229 client for Common Lisp.

**Why Use It:**
- **RFC 2229 Client**: Provides client classes, functions and macros for the RFC 2229 dictionary protocol used by dictd
- **Example Included**: The `org-davep-dictrepl` project shows how the code might be used

**Best For:** Best for Common Lisp programs that need to query a dict (RFC 2229) server.

**Note:** AUTH support is not yet implemented.

**Upstream:** [Project source](https://github.com/davep/org-davep-dict)

**ocicl recipes:** [org-davep-dict](https://github.com/ocicl/org-davep-dict/blob/master/README.org)

---


## org-davep-dictrepl

**System Name:** `org-davep-dictrepl`

**Purpose:** RFC2229 client REPL for Common Lisp.

**Why Use It:**
- **Dict REPL**: REPL-like dict client started by evaluating `(dict:repl)`
- **Built On org-davep-dict**: Serves as a simple test and example of using `org-davep-dict`
- **Built-In Help**: Type `help` at the prompt to see the available commands

**Best For:** Best for looking up dictionary entries from a Lisp REPL or as a small example of the `org-davep-dict` client.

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

**Why Use It:**
- **Gemini Client**: Gemini protocol client library for Common Lisp
- **Gemtext Parsing**: `phos/gemtext` parses text/gemini into element objects with `parse` and writes them back with `unparse`
- **Request Functions**: `with-gemini-request` streams a reply, while `request` loads it into memory as a string or binary
- **Experimental UI**: `phos/ui` is an experiment at a GUI in Lisp

**Best For:** Best for Common Lisp programs that fetch or process Gemini content.

**Note:** The `phos/ui` package is not really maintained.

**Upstream:** [Project source](https://github.com/omar-polo/phos)

**ocicl recipes:** [phos](https://github.com/ocicl/phos/blob/master/README.org)

**ocicl registry names:** `phos`

---


## plokami

**System Name:** `plokami`

**Purpose:** Common Lisp PCAP Interface.

**Why Use It:**
- **libpcap Interface**: Lispy interface to libpcap built on a CFFI portability layer, with complete bindings in `pcap.lisp`
- **Capture And Injection**: Supports realtime packet capture and packet injection
- **Dumpfiles And BPF**: Reads and writes PCAP dumpfiles and supports BPF filters
- **Non-Blocking Mode**: Supports timeouts and non-blocking operation, with Windows support through WinPCAP

**Best For:** Best for capturing, analyzing or injecting network packets from Common Lisp.

**Note:** Tested on SBCL (linux/darwin), ClozureCL and LispWorks (darwin/win32).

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

**Why Use It:**
- **Gemini Client**: Makes Gemini requests, complying with protocol specification version 0.24.1
- **Gemtext Parser**: Parses gemtext documents per version 0.24.1 of the specification
- **Gopher Client**: Makes Gopher requests and parses gophermaps and menus per RFC 1436
- **Gopher URIs**: Handles Gopher URIs per RFC 4266
- **TLS Backends**: Uses SChannel on Windows and OpenSSL via CL+SSL elsewhere

**Best For:** Writing Gemini or Gopher clients in Common Lisp.

**Note:** Windows support is described as undertested.

**Upstream:** [Project source](https://git.sr.ht/~nytpu/smallnet)

**ocicl recipes:** [smallnet](https://github.com/ocicl/smallnet/blob/master/README.org)

**ocicl registry names:** `smallnet`

---


## telnetlib-for-common-lisp

**System Name:** `telnetlib`

**Purpose:** A Telnet client library for Common Lisp.

**Why Use It:**
- **Telnet Client**: Port of Python's telnetlib to Common Lisp
- **Scripted Login**: Meant for scripts that log in to a server, run commands and act on the results
- **Implementations**: Supports SBCL, LispWorks, Allegro CL and CLISP

**Best For:** Automating tasks on servers over telnet.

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

**Why Use It:**
- **NNTP Client**: Connects to and crawls NNTP servers from Common Lisp
- **SSL Support**: Handles plain or SSL-encrypted connections using usocket and cl+ssl
- **Auto Reconnect**: Reconnects and restores the current group if the server closes the connection
- **Response Checking**: `command` accepts an `:expecting` argument to verify the response code range

**Best For:** Best for scripting access to Usenet servers from Lisp.

**Note:** The README describes it as a minimalistic effort.

**Upstream:** [Project source](https://github.com/stacksmith/trivial-nntp)

**ocicl recipes:** [trivial-nntp](https://github.com/ocicl/trivial-nntp/blob/master/README.org)

**ocicl registry names:** `trivial-nntp`

---


## trivial-ssh

**System Name:** `trivial-ssh`

**Purpose:** An SSH client library for Common Lisp (Built on libssh2).

**Why Use It:**
- **SSH Connections**: `with-connection` opens an SSH session using password authentication
- **Remote Commands**: `with-command` gives a stream for reading and writing a remote command
- **File Transfer**: `download-file` and `upload-file` copy files over SCP

**Best For:** Best for Lisp scripts that run remote commands or copy files over SSH.

**Upstream:** [Project source](https://github.com/eudoxia0/trivial-ssh)

**ocicl recipes:** [trivial-ssh](https://github.com/ocicl/trivial-ssh/blob/master/README.org)

**ocicl registry names:** `trivial-ssh`

---
