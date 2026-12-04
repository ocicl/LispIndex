# Foreign-Interface: Erlang

4 libraries

---

## cl-erlang-term

**System Name:** `erlang-term`

**Purpose:** Encode and decode Erlang External Term Format.

**Why Use It:**
- **Erlang Interop**: Communicate with Erlang systems
- **External Term Format**: Full support for Erlang's binary format
- **Compression**: zlib compression support
- **Bidirectional**: Both encoding and decoding

**Best For:** Applications interfacing with Erlang/OTP systems.

**ocicl recipes:** [cl-erlang-term](https://github.com/ocicl/cl-erlang-term/blob/master/README.org)

**Additional ASDF systems:** `erlang-term-trivia`

**ocicl registry names:** `erlang-term`, `erlang-term-trivia`

---


## cl-bert

**System Name:** `cl-bert`

**Purpose:** BERT (Binary ERlang Term) serializer for Erlang-compatible data encoding.

**Why Use It:**
- **BERT Protocol**: Serialize/deserialize data in BERT-RPC format
- **Erlang Interop**: Exchange data with Erlang/Elixir systems
- **Complete API**: encode, decode, binary, tuple, and bool operations
- **BERP Header Support**: Optional BERP header for protocol compatibility
- **Type Conversions**: Convert between Common Lisp and Erlang data types

**Best For:** RPC communication with Erlang systems, microservices using BERT-RPC, and applications needing Erlang-compatible serialization.

**Note:** License unspecified. Minimal documentation. Implements BERT specification. Generic functions for extensibility.

**ocicl recipes:** [cl-bert](https://github.com/ocicl/cl-bert/blob/master/README.org)

**Additional ASDF systems:** `bert`

**ocicl registry names:** `bert`

---


## cl-epmd

**System Name:** `cl-epmd`

**Purpose:** Erlang Port Mapper Daemon (EPMD) client and server.

**Why Use It:**
- **Erlang Integration**: Communicate with Erlang's EPMD
- **Node Discovery**: Register and discover Erlang nodes
- **Client and Server**: Both client and server implementations
- **Distributed Erlang**: Support for Erlang distribution protocol

**Best For:** Erlang integration, distributed systems, node discovery.

**Note:** Connect Common Lisp with Erlang ecosystem.

**ocicl recipes:** [cl-epmd](https://github.com/ocicl/cl-epmd/blob/master/README.org)

**Additional ASDF systems:** `epmd`

**ocicl registry names:** `epmd`

---


## CLERIC

**System Name:** `cleric`

**Purpose:** Common Lisp Erlang Interface - implementation of the Erlang distribution protocol.

**Why Use It:**
- **Erlang Distribution**: Implements the Erlang distribution protocol so Lisp can talk to Erlang nodes
- **Comparable Tools**: Described as comparable to `erl_interface` and `jinterface`
- **Quicklisp Install**: Loads with `(ql:quickload :cleric)`, pulling in its dependencies automatically

**Best For:** Lisp programs that need to interoperate with Erlang nodes.

**Upstream:** [Project source](https://github.com/flambard/CLERIC)

**ocicl recipes:** [CLERIC](https://github.com/ocicl/CLERIC/blob/main/README.org)

---
