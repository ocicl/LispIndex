# Networking: Message-Queue

14 libraries

---

## cl-beanstalk

**System Name:** `cl-beanstalk`

**Purpose:** Client library implementing the Beanstalk queuing service protocol for asynchronous job processing.

**Why Use It:**
- **Asynchronous Job Queue**: Enables splitting programs into worker parts that fetch and execute units of work asynchronously
- **Protocol Complete**: Full implementation of Beanstalk v1.4.2 protocol with all commands and error conditions
- **Tube-Based Organization**: Supports organizing jobs into named tubes for flexible routing and prioritization
- **Priority and Timing Control**: Configure job priority, delay before availability, and time-to-run limits
- **Worker-Friendly API**: Simple reserve/delete workflow with timeout support and deadline management
- **Production Ready**: Properly handles error conditions as Lisp conditions, enables parallel worker processes

**Best For:** Building distributed task queues, background job processing systems, web application job queuing, worker pool implementations, and asynchronous message passing between components.

**Note:** BSD-licensed. Requires usocket, flexi-streams, and split-sequence dependencies. All protocol functions reside in the BEANSTALK package.

**ocicl recipes:** [cl-beanstalk](https://github.com/ocicl/cl-beanstalk/blob/master/README.org)

**ocicl registry names:** `cl-beanstalk`

---


## cl-disque

**System Name:** `cl-disque`

**Purpose:** Client library for the Disque distributed job queue and message broker.

**Why Use It:**
- **Job Queue**: Distributed in-memory job queue with fault tolerance for process communication
- **Redis Protocol**: Uses Redis-compatible protocol for familiar and simple interaction
- **Connection Management**: Supports persistent connections with automatic reconnection restarts

**Best For:** Building distributed job processing systems, message queuing, asynchronous task execution.

**Note:** MIT License. Based on cl-redis client architecture.

**ocicl recipes:** [cl-disque](https://github.com/ocicl/cl-disque/blob/master/README.org)

**ocicl registry names:** `cl-disque`

---


## cl-gearman

**System Name:** `cl-gearman`

**Purpose:** Common Lisp library for Gearman distributed job system.

**Why Use It:**
- **Job Distribution**: Client/worker pattern for distributed task processing
- **Simple API**: Submit jobs as client or register worker abilities
- **Docker Ready**: Easy testing with containerized Gearman server

**Best For:** Distributed job processing, background tasks, work queues, microservices.

**Note:** MIT or similar permissive license.

**ocicl recipes:** [cl-gearman](https://github.com/ocicl/cl-gearman/blob/master/README.org)

**ocicl registry names:** `cl-gearman`

---


## cl-httpsqs

**System Name:** `cl-httpsqs`

**Purpose:** HTTP-based message queue client for HTTPSQS.

**Why Use It:**
- **HTTP Queue**: Simple HTTP-based message queuing
- **Easy API**: Make-queue, enqueue, dequeue operations
- **Status Monitoring**: Check queue status
- **Lightweight**: Minimal dependencies

**Best For:** Message queuing, job queues, async task processing.

**Note:** Client for HTTPSQS message queue system.

**ocicl recipes:** [cl-httpsqs](https://github.com/ocicl/cl-httpsqs/blob/master/README.org)

**ocicl registry names:** `cl-httpsqs`

---


## cl-rdkafka

**System Name:** `cl-rdkafka` and `kf`

**Purpose:** Common Lisp client library for Apache Kafka messaging.

**Why Use It:**
- **Two-Level API**: Low-level CFFI bindings and high-level interface
- **Producer/Consumer**: Full Kafka producer and consumer support
- **Garbage Collection**: Automatic resource management
- **Error Handling**: Out-of-band error processing
- **Modern Features**: Supports idempotent producers and consumer groups

**Best For:** Event streaming, message queues, distributed systems, real-time data pipelines.

**Note:** GPL v3. Wraps librdkafka. Provides both cl-rdkafka/ll and kf packages.

**ocicl recipes:** [cl-rdkafka](https://github.com/ocicl/cl-rdkafka/blob/master/README.org)

**ocicl registry names:** `cl-rdkafka`

---


## cl-stomp

**System Name:** `cl-stomp`

**Purpose:** STOMP protocol client for ActiveMQ and other message brokers.

**Why Use It:**
- **Message Queues**: Connect to ActiveMQ, RabbitMQ, and STOMP brokers
- **STOMP Protocol**: Simple text-based messaging protocol
- **Pub/Sub**: Publish and subscribe to message queues
- **Reliable Messaging**: Queue-based asynchronous communication

**Best For:** Message queue integration, microservices, async processing, enterprise messaging.

**Note:** MIT License. Based on original code by Keith Irwin, maintained by ITA Software.

**ocicl recipes:** [cl-stomp](https://github.com/ocicl/cl-stomp/blob/master/README.org)

**ocicl registry names:** `cl-stomp`

---


## lisp-zmq

**System Name:** `pzmq`

**Purpose:** ZeroMQ 3.2+ bindings.

**Why Use It:**
- **ZeroMQ Integration**: CFFI bindings to ZeroMQ messaging library
- **Messaging Patterns**: Support for pub/sub, req/rep, push/pull patterns
- **High Performance**: Leverage ZeroMQ's efficient messaging
- **Multiple APIs**: Both C-style and Lisp-friendly APIs provided

**Best For:** Distributed systems, message queues, inter-process communication, microservices.

**Note:** Unlicense (public domain).

**ocicl recipes:** [lisp-zmq](https://github.com/ocicl/lisp-zmq/blob/master/README.org)

**Additional ASDF systems:** `zmq`, `zmq-examples`

**ocicl registry names:** `zmq`, `zmq-examples`

---


## pzmq

**System Name:** `pzmq`

**Purpose:** ZeroMQ 3.2+ bindings.

**Why Use It:**
- **ZeroMQ**: High-performance asynchronous messaging library bindings
- **Multiple Patterns**: Support for pub-sub, req-rep, push-pull, and more
- **CFFI-based**: Direct bindings to ZeroMQ C library
- **Thread-Safe**: Works with bordeaux-threads
- **Examples**: Includes usage examples
- **Compatible**: ZeroMQ 3.2 and later versions
- **Unlicense**: Public domain dedication

**Best For:** Distributed systems, microservices, message queues, or any application requiring high-performance asynchronous messaging.

**ocicl recipes:** [pzmq](https://github.com/ocicl/pzmq/blob/master/README.org)

**ocicl registry names:** `pzmq`

---


## cl-amqp

**System Name:** `cl-amqp`

**Purpose:** AMQP 0.9.1 with RabbitMQ extensions in Common Lisp.

**Why Use It:**
- **AMQP 0.9.1**: Implements AMQP 0.9.1 with RabbitMQ extensions
- **Frame Encoding**: Encodes method frames to bytes with `frame-encode`
- **Frame Decoding**: Parses bytes with a callback-driven frame parser from `make-frame-parser`

**Best For:** Talking to RabbitMQ or other AMQP 0.9.1 brokers from Common Lisp.

**Upstream:** [Project source](https://github.com/cl-rabbit/cl-amqp)

**ocicl recipes:** [cl-amqp](https://github.com/ocicl/cl-amqp/blob/master/README.org)

**ocicl registry names:** `cl-amqp`

---


## cl-bunny

**System Name:** `cl-bunny`

**Purpose:** AMQP client library for Common Lisp, compatible with RabbitMQ.

**Why Use It:**
- **RabbitMQ Client**: AMQP client for RabbitMQ
- **Inspired By**: Based on IOLib and inspired by Ruby's bunny and Python's pika
- **Macro API**: `with-connection` and `with-channel` wrap connections and channels, with `queue.declare` and `subscribe`

**Best For:** Talking to RabbitMQ from Common Lisp.

**Note:** Examples assume RabbitMQ on localhost with the `guest` user.

**Upstream:** [Project source](https://github.com/cl-rabbit/cl-bunny)

**ocicl recipes:** [cl-bunny](https://github.com/ocicl/cl-bunny/blob/master/README.org)

---


## cl-nats

**System Name:** `cl-nats`

**Purpose:** Full-featured NATS messaging client for Common Lisp.

**Why Use It:**
- **Pub/Sub**: Publish messages and subscribe with callbacks
- **Request-Reply**: Synchronous request with timeout
- **Headers**: NATS headers support (HPUB/HMSG)
- **TLS 1.3**: Via pure-tls — no OpenSSL required
- **Auto-Reconnect**: Exponential backoff, server rotation, subscription replay
- **Cluster Discovery**: Automatic discovery of cluster nodes via `connect_urls`
- **Cancellation**: Integrated with cl-cancel for timeouts and clean shutdown

**Best For:** Microservices, event-driven architectures, pub/sub messaging, distributed systems using NATS.

**Note:** MIT license. Dependencies: usocket, flexi-streams, bordeaux-threads, pure-tls, cl-cancel, jzon, cl-ppcre.

---


## cl-rabbit

**System Name:** `cl-rabbit`

**Purpose:** RabbitMQ interface to Common Lisp.

**Why Use It:**
- **RabbitMQ Interface**: CFFI-based interface to the RabbitMQ client libraries
- **Close to C API**: Interface designed to be fairly close to the native C API
- **Examples**: `examples.lisp` shows simple usage

**Best For:** Using RabbitMQ from Lisp with an API that mirrors the C client.

**Note:** The underlying C API is in beta, so breaking changes may occur.

**Upstream:** [Project source](https://github.com/lokedhs/cl-rabbit)

**ocicl recipes:** [cl-rabbit](https://github.com/ocicl/cl-rabbit/blob/master/README.org)

---


## cl-zmq

**System Name:** `zeromq`

**Purpose:** Common Lisp bindings to 0mq. Port to 0mq 3.

**Upstream:** [Project source](https://github.com/freiksenet/cl-zmq)

**ocicl recipes:** [cl-zmq](https://github.com/ocicl/cl-zmq/blob/master/README.org)

**ocicl registry names:** `zeromq`

---


## cl-zyre

**System Name:** `zyre`

**Purpose:** Zyre and ZeroMQ for Common Lisp. Zyre is for cluster messaging and LAN service discovery. Available in quicklisp (ql:quickload :zyre).

**Why Use It:**
- **Zyre Bindings**: Exposes a mostly complete interface to the Zyre clustering and service discovery library
- **CZMQ Subset**: Also provides a partial interface to the CZMQ functions that Zyre depends on
- **Fast Peer Detection**: Per the README, nodes join in under a second and crashed or rebooted nodes are detected within about 30 seconds
- **Sample Application**: Includes a zpinger port in `zyre.lisp` that discovers peers, whispers, and shouts to a group

**Best For:** Applications that need peer discovery plus reliable message passing and broadcasting between nodes on a network.

**Upstream:** [Project source](https://github.com/jesseoff/cl-zyre)

**ocicl recipes:** [cl-zyre](https://github.com/ocicl/cl-zyre/blob/master/README.org)

---
