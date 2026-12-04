# Networking: Message-Queue

11 libraries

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

**Upstream:** [Project source](https://github.com/cl-rabbit/cl-amqp)

**ocicl recipes:** [cl-amqp](https://github.com/ocicl/cl-amqp/blob/master/README.org)

**ocicl registry names:** `cl-amqp`

---


## cl-bunny

**System Name:** `cl-bunny`

**Purpose:** AMQP client library for Common Lisp, compatible with RabbitMQ.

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

**Upstream:** [Project source](https://github.com/jesseoff/cl-zyre)

**ocicl recipes:** [cl-zyre](https://github.com/ocicl/cl-zyre/blob/master/README.org)

---
