# IoT: Automation

4 libraries

---

## chipi

**System Name:** `chipi`

**Purpose:** Home automation framework for Common Lisp with items, bindings, persistences, and rule engine.

**Why Use It:**
- **Actor-Based**: Built on Sento actor framework for thread-safety and events
- **DSL Configuration**: Define automation with Lisp macros and functions
- **Multiple Persistences**: Simple file and InfluxDB support for state and history
- **Rule Engine**: Trigger rules on item changes or cron schedules
- **KNX Support**: KNXNet/IP binding available for building automation
- **REST API**: Web interface for remote control and monitoring
- **Hot Reload**: Redefine items, rules, and persistences at runtime

**Best For:** Home automation, building management, IoT projects, or sensor data aggregation requiring flexible rule-based automation.

**Note:** Beta quality but running in production. Requires understanding of actors and DSL. KNX binding and basic UI available. Can integrate Python libraries via py4cl.

**ocicl recipes:** [chipi](https://github.com/ocicl/chipi/blob/master/README.org)

**ocicl registry names:** `chipi`

---


## knx-conn

**System Name:** `knx-conn`

**Purpose:** KNXnet/IP implementation in Common Lisp.

**Why Use It:**
- **KNX Protocol**: Full KNXnet/IP protocol implementation
- **Home Automation**: Control KNX building automation systems
- **Data Point Types**: Support for KNX data point types (DPT)
- **Connection Management**: Handle KNX connections, addressing, and messaging
- **Actor-Based**: Uses Sento actor system for concurrency

**Best For:** Building automation, KNX integration, smart home systems, industrial control.

**Note:** GNU GPL version 3 license.

**ocicl recipes:** [knx-conn](https://github.com/ocicl/knx-conn/blob/master/README.org)

**ocicl registry names:** `knx-conn`

---


## dweet

**System Name:** `dweet`

**Purpose:** A dweet.io client for Common Lisp.

**Why Use It:**
- **IoT Communication**: Simple messaging for IoT devices via dweet.io
- **HTTP API**: RESTful interface to dweet.io service
- **JSON Handling**: Parse dweet messages automatically
- **Lightweight**: Minimal dependencies for embedded systems
- **Real-Time**: Share data between devices and applications

**Best For:** IoT applications requiring simple device-to-device messaging.

**Note:** Licensed under MIT. Author: death.

**ocicl recipes:** [dweet](https://github.com/ocicl/dweet/blob/master/README.org)

**ocicl registry names:** `dweet`

---


## pjlink

**System Name:** `pjlink`

**Purpose:** A Common Lisp library for interfacing with PJLink enabled devices.

**Upstream:** [Project source](https://github.com/Zulu-Inuoe/pjlink)

**ocicl recipes:** [pjlink](https://github.com/ocicl/pjlink/blob/master/README.org)

---
