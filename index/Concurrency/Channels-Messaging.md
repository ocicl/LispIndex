# Concurrency: Channels-Messaging

5 libraries

---

## chanl

**System Name:** `chanl`

**Purpose:** Portable channel-based concurrency for Common Lisp (CSP-style).

**Why Use It:**
- **CSP Model**: Communicating Sequential Processes paradigm
- **Channels**: Thread-safe communication channels
- **Go-like**: Similar to Go's goroutines and channels
- **Select**: Multi-way concurrent control (select statement)
- **Buffered/Unbuffered**: Both channel types supported
- **Thread Pools**: Efficient thread management
- **Portable**: Works across CL implementations
- **Structured Concurrency**: Clear communication patterns

**Best For:** Concurrent programming with message passing instead of shared state.

**Note:** Alternative to lparallel for CSP-style concurrency.

**ocicl recipes:** [chanl](https://github.com/ocicl/chanl/blob/master/README.org)

**ocicl registry names:** `chanl`

---


## calispel

**System Name:** `calispel`

**Purpose:** Thread-safe message-passing channels (occam-style CSP).

**Why Use It:**
- **Message Passing**: CSP-style communication
- **Thread-safe Channels**: Safe concurrent communication
- **occam-inspired**: Based on occam programming language
- **Blocking Operations**: Synchronous channel operations
- **Well-documented**: HTML and text documentation
- **Proven Design**: Based on work by Roger Peppe and Russ Cox

**Best For:** CSP concurrency, thread communication, message passing patterns.

**Note:** Similar to chanl; alternative CSP library for Common Lisp.

**ocicl recipes:** [calispel](https://github.com/ocicl/calispel/blob/master/README.org)

**ocicl registry names:** `calispel`

---


## mailbox

**System Name:** `mailbox`

**Purpose:** Message passing queue for concurrent programming.

**Why Use It:**
- **Message Passing**: Thread-safe message queues
- **send-message**: Post messages to mailbox
- **receive-message**: Blocking receive with timeout
- **mailbox-empty-p**: Check for messages
- **Concurrency**: Safe for multi-threaded code

**Best For:** Actor model, thread communication, concurrent patterns.

**Note:** Simple, focused message passing primitive.

**ocicl recipes:** [mailbox](https://github.com/ocicl/mailbox/blob/master/README.org)

**ocicl registry names:** `mailbox`

---


## lem-mailbox

**System Name:** `lem-mailbox`

**Purpose:** Mailbox implementation for Lem editor.

**Why Use It:**
- **Message Passing**: Thread-safe message queues
- **Concurrency**: Bordeaux-threads integration
- **Queues**: Uses queues library
- **ABCL Support**: Atomic operations for ABCL

**Best For:** Inter-thread communication in Lem, message passing, concurrency.

**Note:** Part of Lem editor infrastructure. Thread-safe mailbox implementation.

**ocicl recipes:** [lem-mailbox](https://github.com/ocicl/lem-mailbox/blob/master/README.org)

**ocicl registry names:** `lem-mailbox`

---


## trivial-channels

**System Name:** `trivial-channels`

**Purpose:** Really simple channels and queue.

**Why Use It:**
- **Channels**: CSP-style channels
- **Queue**: Thread-safe queues
- **Bordeaux Threads**: Portable threading
- **Timeouts**: Timeout support
- **Simple API**: Easy concurrent communication
- **BSD License**: Permissive license

**Best For:** Concurrent applications needing thread-safe communication channels and queues.

**ocicl recipes:** [trivial-channels](https://github.com/ocicl/trivial-channels/blob/master/README.org)

**ocicl registry names:** `trivial-channels`

---
