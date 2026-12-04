# Networking: RPC

11 libraries

---

## cl-messagepack-rpc

**System Name:** `cl-messagepack-rpc`

**Purpose:** MessagePack-RPC implementation for efficient remote procedure calls.

**Why Use It:**
- **MessagePack-RPC**: Efficient RPC using MessagePack
- **Async Support**: Both sync and async calls via cl-async
- **TCP and Pipes**: Connect via TCP sockets or named pipes
- **Custom Streams**: Support for user-specified streams
- **Futures**: Async operations via futures

**Best For:** High-performance RPC applications using MessagePack serialization.

**Note:** Requires libuv1-dev for cl-async.

**ocicl recipes:** [cl-messagepack-rpc](https://github.com/ocicl/cl-messagepack-rpc/blob/master/README.org)

**ocicl registry names:** `cl-messagepack-rpc`

---


## frpc

**System Name:** `frpc`

**Purpose:** Full implementation of ONC-RPC (SunRPC) protocol with XDR serialization and GSS authentication.

**Why Use It:**
- **Complete RPC**: Full ONC-RPC implementation (client & server)
- **XDR Serializer**: Generalized binary serialization system
- **Authentication**: AUTH-NULL, AUTH-UNIX, AUTH-DES, RPCSEC_GSS (Kerberos)
- **Transports**: TCP, UDP, UDP broadcast support
- **Portmap/rpcbind**: Service discovery implementation
- **XDR Compiler**: Similar to rpcgen for C interoperability
- **NFSv3**: Used by nefarious project for NFS implementation

**Best For:** Building RPC services, NFS clients/servers, legacy RPC integration.

**Note:** MIT licensed. Created by Frank James. Production-ready with comprehensive features.

**ocicl recipes:** [frpc](https://github.com/ocicl/frpc/blob/master/README.org)

**ocicl registry names:** `frpc`

---


## cl-mtgnet

**System Name:** `cl-mtgnet-sync`, `cl-mtgnet-async`

**Purpose:** Client library for the MTGNet RPC protocol.

**Why Use It:**
- **RPC Protocol**: Implement MTGNet remote procedure calls
- **Marshalling**: Automatic request/response marshalling and unmarshalling
- **Out-of-Order Responses**: Matches responses to requests even when out of order
- **FFI-Style**: Define remote methods like FFI calls
- **Batch Calls**: Send multiple calls in a batch with guaranteed response ordering
- **Future Objects**: Asynchronous result handling with futures

**Best For:** Distributed systems, RPC clients, networked game backends.

**Note:** MIT License.

**ocicl recipes:** [cl-mtgnet](https://github.com/ocicl/cl-mtgnet/blob/master/README.org)

**Additional ASDF systems:** `cl-mtgnet`

**ocicl registry names:** `cl-mtgnet`

---


## jsonrpc

**System Name:** `jsonrpc`

**Purpose:** JSON-RPC 2.0 server/client implementation.

**Why Use It:**
- **JSON-RPC 2.0**: Full implementation of JSON-RPC 2.0 specification
- **Server and Client**: Complete client and server implementations
- **Multiple Transports**: TCP, stdio, HTTP, and WebSocket support
- **Timeout Support**: Call methods with configurable timeouts
- **Debugging**: Interactive debugger on errors via *debug-on-error*

**Best For:** RPC services, distributed systems, LSP implementations, remote procedure calls.

**Note:** BSD 2-Clause license.

**ocicl recipes:** [jsonrpc](https://github.com/ocicl/jsonrpc/blob/master/README.org)

**ocicl registry names:** `jsonrpc`

---


## cxml-rpc

**System Name:** `cxml-rpc`

**Purpose:** An XML-RPC interface for Common Lisp.

**Why Use It:**
- **XML-RPC Client**: Make remote procedure calls to XML-RPC servers
- **XML-RPC Server**: Create XML-RPC service endpoints with Hunchentoot
- **CXML-Based**: Uses CXML for robust XML processing
- **Type Handling**: Proper XML-RPC type encoding and decoding
- **HTTP Integration**: Drakma client and Hunchentoot server support

**Best For:** Implementing XML-RPC clients and servers.

**Note:** No explicit license in .asd file.

**ocicl recipes:** [cxml-rpc](https://github.com/ocicl/cxml-rpc/blob/master/README.org)

**ocicl registry names:** `cxml-rpc`

---


## openrpc

**System Name:** `openrpc-server`

**Purpose:** OpenRPC server implementation for Common Lisp.

**Why Use It:**
- **OpenRPC Protocol**: Implement OpenRPC servers
- **JSON-RPC**: Based on JSON-RPC 2.0
- **Service Discovery**: Automatic OpenRPC discovery document
- **API Documentation**: Self-documenting RPC APIs
- **Logging**: Uses log4cl-extras for logging
- **Class-Based**: CLOS-based API definition
- **Testing Support**: Comprehensive test suite

**Best For:** Building JSON-RPC APIs with OpenRPC discovery and documentation capabilities.

**ocicl recipes:** [openrpc](https://github.com/ocicl/openrpc/blob/master/README.org)

**Additional ASDF systems:** `openrpc-client`

**ocicl registry names:** `openrpc-client`, `openrpc-server`

---


## s-xml-rpc

**System Name:** `s-xml-rpc`

**Purpose:** Common Lisp XML-RPC implementation for both client and server.

**Why Use It:**
- **XML-RPC Protocol**: Full XML-RPC client and server implementation
- **Client and Server**: Both sides of the protocol supported
- **S-XML Integration**: Uses S-XML for XML parsing
- **Base64 Support**: Built-in Base64 encoding for binary data
- **LLGPL License**: Permissive Lisp licensing
- **Mature Implementation**: Well-tested XML-RPC library

**Best For:** Applications that need to communicate using the XML-RPC protocol, either as client or server.

**ocicl recipes:** [s-xml-rpc](https://github.com/ocicl/s-xml-rpc/blob/master/README.org)

**ocicl registry names:** `s-xml-rpc`

---


## ag-gRPC

**System Names:** `ag-http2`, `ag-grpc`, `ag-proto`, `ag-proto-cli`, `ag-grpc-all`

**Purpose:** Pure Common Lisp gRPC with Protocol Buffers serialization and HTTP/2 transport.

**Upstream:** [Project source](https://github.com/atgreen/ag-gRPC)

**ocicl recipes:** [ag-gRPC](https://github.com/ocicl/ag-gRPC/blob/master/README.org)

**ocicl registry names:** `ag-grpc`, `ag-grpc-all`, `ag-http2`, `ag-proto`, `ag-proto-cli`

---


## bitcoin-core-rpc

**System Name:** `bitcoin-core-rpc`

**Purpose:** Bitcoin Core RPC client for Common Lisp.

**Why Use It:**
- **Bitcoin Integration**: Direct RPC communication with Bitcoin Core
- **Full RPC API**: Access to Bitcoin Core RPC methods
- **Cryptocurrency**: Build Bitcoin-related applications
- **Blockchain Access**: Query blockchain data and node status
- **Transaction Management**: Create and broadcast transactions
- **Wallet Operations**: Manage wallets via RPC

**Best For:** Bitcoin applications, cryptocurrency trading bots, blockchain analysis tools.

**ocicl recipes:** [bitcoin-core-rpc](https://github.com/ocicl/bitcoin-core-rpc/blob/master/README.org)

**ocicl registry names:** `bitcoin-core-rpc`

---


## cl-mcp-server

**System Name:** `cl-mcp-server`

**Purpose:** MCP server providing REPL access with 23 tools for coding agents.

**Why Use It:**
- **Model Context Protocol**: Implement MCP server for AI agents
- **REPL Access**: Expose Common Lisp REPL to AI coding assistants
- **23 Tools**: Comprehensive toolset for code manipulation and execution
- **Agent Integration**: Enable AI agents to interact with Lisp environments
- **Development Tools**: Support for modern AI-assisted development workflows

**Best For:** AI-assisted development, integrating Common Lisp with AI coding agents, IDE extensions.

**ocicl recipes:** [cl-mcp-server](https://github.com/ocicl/cl-mcp-server/blob/master/README.org)

**ocicl registry names:** `cl-mcp-server`

---


## rpcq

**System Names:** `rpcq-tests`, `rpcq`

**Purpose:** RPC framework and message specification for Rigetti Quantum Cloud Services.

**Upstream:** [Project source](https://github.com/rigetti/rpcq)

**ocicl recipes:** [rpcq](https://github.com/ocicl/rpcq/blob/master/README.org)

**ocicl registry names:** `rpcq`, `rpcq-tests`

---
