# Concurrency: Actors

5 libraries

---

## cl-gserver

**System Name:** `cl-gserver` (also known as **Sento**)

**Purpose:** Actor framework with message passing (similar to Erlang/Akka).

**Why Use It:**
- **Actor Model**: Erlang/Akka-style actors for reactive systems
- **Ask and Tell**: Both synchronous and asynchronous messaging
- **Agents**: Specialized actors for state management
- **FSM**: Finite State Machine framework
- **Router**: Load-balancing across multiple actors
- **EventStream**: Event bus for publish/subscribe
- **Tasks and Futures**: Simple concurrency API
- **Production Ready**: Used in real projects

**Best For:** Building reactive, parallel, event-driven systems with actor-based concurrency.

---


## cl-myriam

**System Name:** `cl-myriam`

**Purpose:** Actor model implementation for secure, distributed programming.

**Why Use It:**
- **Actor Model**: Implement concurrent systems using actors
- **Encryption**: Built-in CurveZMQ encryption via ZeroMQ and libsodium
- **Authentication**: Spawn authenticators to filter connections by host/identity
- **Distributed**: Send messages between actors across network
- **Identity Management**: Separate encryption keys for actors
- **Contexts**: Isolate actor groups with different authentication rules

**Best For:** Distributed systems, concurrent applications, secure messaging systems.

**Note:** MIT License. Port of Chicken Scheme myriam egg.

**ocicl recipes:** [cl-myriam](https://github.com/ocicl/cl-myriam/blob/master/README.org)

**ocicl registry names:** `cl-myriam`

---


## Common-Lisp-Actors

**System Name:** `cl-actors`

**Purpose:** Simple actor-based concurrency system for message passing.

**Why Use It:**
- **Actor Model**: Concurrency via isolated actors with message passing
- **Easy API**: defactor macro for actor templates, send for messaging
- **Dynamic Behavior**: Actors can change behavior at runtime
- **Simple Syntax**: Clean DSL for defining actor classes
- **Bordeaux Threads**: Cross-implementation threading

**Best For:** Concurrent systems, message-passing architectures, parallel processing, reactive systems.

**Note:** Based on actor model. Manual at cs.rpi.edu/~govinn/actors.pdf. Examples include ticker, factorial, print actors.

**ocicl recipes:** [Common-Lisp-Actors](https://github.com/ocicl/Common-Lisp-Actors/blob/master/README.org)

**ocicl registry names:** `cl-actors`

---


## simple-actors

**System Name:** `simple-actors`

**Purpose:** Actor model implemented with closures.

**Why Use It:**
- **Actor Model**: Concurrent programming with actors
- **Closure-Based**: Lightweight implementation using closures
- **Message Passing**: Actors communicate via messages
- **Bordeaux Threads**: Portable threading
- **Concurrency**: Handle concurrent operations safely
- **BSD License**: Permissive licensing

**Best For:** Concurrent applications that benefit from the actor model's message-passing approach to concurrency.

**ocicl recipes:** [simple-actors](https://github.com/ocicl/simple-actors/blob/master/README.org)

**ocicl registry names:** `simple-actors`

---


## aether

**System Name:** `aether`

**Purpose:** A framework for emulating an actor-based distributed system on a family of emulated devices.

**Why Use It:**
- **Emulation Testbed**: Designs and emulates distributed electronics and instruments the emulation to infer performance
- **Layered**: Layers cover time-triggered simulation, physical and logical networks, an actor DSL and standard distributed patterns
- **Subclassable**: Default instances give detail-free emulation and can be subclassed for domain-specific behavior

**Best For:** Prototyping and measuring actor-based distributed algorithms on emulated devices.

**Upstream:** [Project source](https://github.com/dtqec/aether)

**ocicl recipes:** [aether](https://github.com/ocicl/aether/blob/master/README.org)

---
