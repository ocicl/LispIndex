# Concurrency: Events

7 libraries

---

## event-emitter

**System Name:** `event-emitter`

**Purpose:** Event mechanism like Node.js for Common Lisp objects.

**Why Use It:**
- **Node.js Style**: Familiar event emitter pattern from Node.js
- **on/once/emit**: Standard event API (on, once, emit)
- **One-time Listeners**: `once` for single-fire events
- **CLOS Integration**: Event emitter as a base class
- **Simple**: Easy to understand event-driven code

**Best For:** Applications needing event-driven architecture.

**Note:** Ported from Node.js 'events' module.

**ocicl recipes:** [event-emitter](https://github.com/ocicl/event-emitter/blob/master/README.org)

**ocicl registry names:** `event-emitter`

---


## event-glue

**System Name:** `event-glue`

**Purpose:** Simple eventing abstraction for event-driven programming.

**Why Use It:**
- **Event-based Architecture**: Decouple components via events
- **Simple API**: Easy event binding and triggering
- **No Dependencies**: Zero external dependencies
- **Performance**: Designed for efficiency
- **Extensible**: Can extend with custom event handling
- **Generic**: No assumptions about infrastructure
- **Clean Decoupling**: Separate interface from implementation

**Best For:** Event-driven architectures, decoupling components.

**Note:** Used in Turtl for app-wide event communication.

**ocicl recipes:** [event-glue](https://github.com/ocicl/event-glue/blob/master/README.org)

**ocicl registry names:** `event-glue`

---


## cl-events

**System Name:** `cl-events`

**Purpose:** Composable event system with multiple sink and executor types.

**Why Use It:**
- **Flexible Architecture**: Mix-and-match sinks (thread-safety) and executors (execution strategy)
- **Threading Options**: Serial, threaded, pooled, or chained (async) execution
- **Type Safety**: Predefined event types for common use cases

**Best For:** Event-driven architectures, pub-sub patterns, reactive programming.

**Note:** MIT License.

**ocicl recipes:** [cl-events](https://github.com/ocicl/cl-events/blob/master/README.org)

**ocicl registry names:** `cl-events`

---


## deeds

**System Name:** `deeds`

**Purpose:** Deeds Extensible Event Delivery System.

**Why Use It:**
- **Event System**: Comprehensive event-driven programming framework
- **Event Loops**: Multi-threaded event processing
- **Handler System**: Flexible event handler registration and dispatch
- **Standard Events**: Pre-defined common event types
- **Command Pattern**: Built-in command pattern implementation
- **Origin Tracking**: Track event sources and propagation

**Best For:** Building event-driven applications with complex event handling requirements.

**Note:** Licensed under zlib. Author: Yukari Hafner.

**ocicl recipes:** [deeds](https://github.com/ocicl/deeds/blob/master/README.org)

**ocicl registry names:** `deeds`

---


## eventbus

**System Name:** `eventbus`

**Purpose:** An event bus in Common Lisp.

**Why Use It:**
- **Event Bus**: An event bus created with `make-eventbus`
- **Once Listeners**: `once` adds a listener removed after its first emission
- **Repeating Listeners**: `on` adds a listener that can fire multiple times
- **Listener Arguments**: Arguments can be passed to listeners with both `once` and `on`

**Best For:** Decoupling parts of a program through named events.

**Upstream:** [Project source](https://github.com/noloop/eventbus)

**ocicl recipes:** [eventbus](https://github.com/ocicl/eventbus/blob/master/README.org)

---


## rt-events

**System Name:** `rt-events`

**Purpose:** A Common Lisp Real-Time (like) event library for multi-threaded applications.

**Why Use It:**
- **Event Notification**: Simple event notification utility for multi-threaded applications
- **RTOS-Style Interface**: Provides an event interface similar to VxWorks, RTEMS and other real-time operating systems
- **Minimal Dependency**: Depends only on Bordeaux Threads
- **Enumerated Events**: Generates the maximum number of events possible, enumerated by `+event-1+` onward

**Best For:** Multi-threaded programs that want RTOS-like event signalling between threads.

**Note:** Uses a mutex and condition variable, so it cannot be used in an interrupt context.

**Upstream:** [Project source](https://github.com/npatrick04/rt-events)

**ocicl recipes:** [rt-events](https://github.com/ocicl/rt-events/blob/master/README.org)

**ocicl registry names:** `rt-events`

---


## skitter

**System Name:** `skitter`

**Purpose:** An event system for games.

**Upstream:** [Project source](https://github.com/cbaggers/skitter)

**ocicl recipes:** [skitter](https://github.com/ocicl/skitter/blob/master/README.org)

---
