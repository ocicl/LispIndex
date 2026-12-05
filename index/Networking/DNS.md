# Networking: DNS

5 libraries

---

## dns-client

**System Name:** `dns-client`

**Purpose:** DNS client library for Common Lisp.

**Why Use It:**
- **DNS Queries**: Perform DNS lookups
- **Portable**: Works across implementations

**Best For:** Applications needing DNS resolution.

**Note:** Repository moved to Codeberg.

**ocicl recipes:** [dns-client](https://github.com/ocicl/dns-client/blob/master/README.org)

**ocicl registry names:** `dns-client`

---


## idna

**System Name:** `idna`

**Purpose:** IDNA (International Domain Names) string encoding and decoding.

**Why Use It:**
- **Punycode**: Encode/decode punycode
- **IDN Support**: International domain names
- **Unicode Domains**: Convert Unicode to ASCII-safe domains
- **RFC 3492**: IDNA standard implementation
- **Web Standards**: Domain name internationalization

**Best For:** Web applications, DNS, domain name handling, internationalization.

**Note:** File name suggests cl-punycode but system name is idna. Depends on split-sequence.

**ocicl recipes:** [idna](https://github.com/ocicl/idna/blob/master/README.org)

**ocicl registry names:** `idna`

---


## punycode

**System Name:** `punycode`

**Purpose:** Punycode encoding/decoding.

**Why Use It:**
- **IDN Support**: Internationalized domain name encoding/decoding
- **RFC 3492**: Standards-compliant Punycode implementation
- **Unicode Handling**: Convert Unicode to ASCII-compatible encoding
- **Bidirectional**: Encode and decode operations
- **No Dependencies**: Zero external dependencies
- **DNS Tools**: Essential for working with international domain names
- **Zlib License**: Permissive licensing

**Best For:** DNS applications, internationalized domain name handling, or web applications supporting non-ASCII domain names.

**ocicl recipes:** [punycode](https://github.com/ocicl/punycode/blob/master/README.org)

**ocicl registry names:** `punycode`

---


## 0conf

**System Names:** `0conf`, `0conf/cli`

**Purpose:** Zero-configuration networking (mDNS / DNS-SD, RFC 6762 / RFC 6763) for Common Lisp.

**Why Use It:**
- **mDNS and DNS-SD**: Implements RFC 6762 and RFC 6763 service advertisement and discovery on the local link
- **Pure Lisp**: Written in Common Lisp, using `sb-bsd-sockets` and `sb-alien` for the multicast transport
- **Browse Services**: `browse-once` takes a snapshot and `browse-services` gives live async callbacks as services come and go
- **Responder**: Includes a responder that answers queries, probes with conflict-rename, announces and sends goodbyes
- **Dual Stack**: Per-interface IPv4 and IPv6 multicast transport

**Best For:** Programs that need to advertise or discover zeroconf services on a local network from SBCL.

**Note:** SBCL only.

**Upstream:** [Project source](https://github.com/lispnik/0conf)

**ocicl recipes:** [0conf](https://github.com/ocicl/0conf/blob/main/README.org)

**ocicl registry names:** `0conf`, `0conf/cli`

---


## cl-dns-proxy

**System Name:** `cl-dns-proxy`

**Purpose:** A bounded caching DNS proxy with UDP and TCP listeners.

**Why Use It:**
- **Caching Proxy**: Small caching DNS proxy for SBCL serving UDP and TCP on the same port
- **Local Answers**: Caller-provided authoritative answers, with everything else forwarded
- **Bounded Cache**: Thread-safe positive and negative response caches with transaction-ID replacement and TTL aging
- **Conditional Forwarding**: Longest-suffix forwarding rules
- **Failure Containment**: Bounded retry across upstreams and SERVFAIL conversion keep the listener available
- **Metrics**: Process-local Prometheus text metrics

**Best For:** Applications that embed a resolver for local names, split DNS or controlled forwarding.

**Note:** Targets SBCL.

**Upstream:** [Project source](https://github.com/atgreen/cl-dns-proxy)

**ocicl recipes:** [cl-dns-proxy](https://github.com/ocicl/cl-dns-proxy/blob/main/README.org)

**ocicl registry names:** `cl-dns-proxy`

---
