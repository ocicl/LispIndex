# Networking: HTTP-Protocol

8 libraries

---

## fast-http

**System Name:** `fast-http`

**Purpose:** Fast HTTP request/response protocol parser.

**Why Use It:**
- **Fast**: High-performance HTTP parsing
- **Both Directions**: Parses requests and responses
- **Keep-Alive**: Handles persistent streams
- **Chunked Encoding**: Decodes chunked transfer encoding
- **Low-Level APIs**: Zero-allocation parsing APIs
- **Streaming**: Always streaming, no buffering option
- **Structure Classes**: Fast structure-based design

**Best For:** High-performance HTTP parsing for servers and clients.

**Note:** Similar to http-parse but faster with some API differences.

**ocicl recipes:** [fast-http](https://github.com/ocicl/fast-http/blob/master/README.org)

**ocicl registry names:** `fast-http`

---


## http-body

**System Name:** `http-body`

**Purpose:** Parse HTTP POST data and return POST parameters.

**Why Use It:**
- **Multiple Formats**: application/x-www-form-urlencoded, application/json, multipart/form-data
- **Simple API**: Single `parse` function
- **Association List**: Returns alist of parameters
- **Streaming**: Works with streams
- **Standard**: Handles standard POST formats

**Best For:** Parsing HTTP POST request bodies.

**Note:** Essential for web servers and HTTP clients.

**ocicl recipes:** [http-body](https://github.com/ocicl/http-body/blob/master/README.org)

**ocicl registry names:** `http-body`

---


## chunga

**System Name:** `chunga`

**Purpose:** Portable chunked stream implementation for HTTP.

**Why Use It:**
- **Chunked Encoding**: HTTP/1.1 chunked transfer encoding
- **Portable**: Works across implementations
- **Trivial Gray Streams**: Built on trivial-gray-streams
- **Essential for HTTP**: Used by Hunchentoot and Drakma
- **By Edi Weitz**: Same author as Hunchentoot, CL-WHO

**Best For:** HTTP chunked encoding/decoding.

**Note:** Essential HTTP library component.

**ocicl recipes:** [chunga](https://github.com/ocicl/chunga/blob/main/README.org)

**ocicl registry names:** `chunga`

---


## cl-hpack

**System Name:** `cl-hpack`

**Purpose:** HPACK header compression for HTTP/2.

**Why Use It:**
- **HTTP/2 Support**: Implement HTTP/2 header compression
- **Bandwidth**: Reduce header overhead in HTTP/2
- **Standard Compliant**: RFC 7541 implementation

**Best For:** HTTP/2 servers/clients, web performance, protocol implementation.

**Note:** HPACK (RFC 7541) header compression algorithm.

---


## cl-http2-protocol

**System Name:** `http2`

**Purpose:** HTTP/2 protocol implementation for Common Lisp.

**Why Use It:**
- **HTTP/2**: Implement HTTP/2 protocol features
- **Multiplexing**: Multiple streams over single connection
- **Performance**: Binary protocol with header compression

**Best For:** Modern web servers/clients, high-performance HTTP, web APIs.

**Note:** HTTP/2 protocol (RFC 7540) implementation.

---


## http2

**System Name:** `http2`, `http2/client`, `http2/server`

**Purpose:** Complete HTTP/2 protocol implementation (RFC9113, RFC7541) with both client and server.

**Why Use It:**
- **Full HTTP/2 Support**: Implements RFC9113 (HTTP/2) and RFC7541 (HPACK header compression)
- **Client and Server**: Both high-level interfaces and low-level customization
- **Multiple Server Backends**: Thread-per-client and poll-based single-threaded servers
- **TLS Support**: HTTPS with automatic ALPN negotiation
- **Stream Multiplexing**: Multiple requests over single connection
- **Flow Control**: Proper HTTP/2 flow control and priority (RFC9218 settings)
- **Handler System**: Define exact and pattern-based request handlers

**Best For:** Modern HTTP clients/servers, high-performance web services, HTTP/2 APIs, multiplexed connections.

**Note:** Tested on SBCL, occasionally ECL. Comprehensive tutorials available. MIT license.

**ocicl recipes:** [http2](https://github.com/ocicl/http2/blob/master/README.org)

**ocicl registry names:** `http2`

---


## http-parse

**System Name:** `http-parse`

**Purpose:** Pure Lisp HTTP request/response parser for streaming/asynchronous parsing.

**Why Use It:**
- **Asynchronous Parsing**: Designed for streaming HTTP data without buffering entire messages
- **Synchronous Support**: Also works for traditional synchronous parsing
- **Header Parsing**: Extract HTTP version, headers, and body
- **Packet-by-Packet**: Process TCP packets as they arrive
- **Callback-Based**: Header and body callbacks for progressive processing

**Best For:** HTTP servers, streaming HTTP parsing, low-memory HTTP processing.

**Note:** DEPRECATED - use fast-http instead (superseded by better library). MIT license.

**ocicl recipes:** [http-parse](https://github.com/ocicl/http-parse/blob/master/README.org)

**ocicl registry names:** `http-parse`

---


## cl-sse

**System Names:** `sse-client`, `sse-server`

**Purpose:** Server Side Events (SSE) support/demo in Common Lisp.

**Why Use It:**
- **Server Push**: `server.lisp` sends events according to the SSE protocol
- **Client Receive**: `client.lisp` lets Lisp services receive SSE pushes
- **Browser Demo**: Small demo you can try with a browser

**Best For:** Sending or receiving Server-Sent Events from Common Lisp services.

**Note:** Partial implementation of the protocol; the server module requires an event name that the spec treats as optional.

**Upstream:** [Project source](https://github.com/dtenny/cl-sse)

**ocicl recipes:** [cl-sse](https://github.com/ocicl/cl-sse/blob/master/README.org)

**ocicl registry names:** `sse-client`, `sse-server`

---
