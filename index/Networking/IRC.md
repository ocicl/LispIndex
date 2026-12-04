# Networking: IRC

5 libraries

---

## birch

**System Name:** `birch`

**Purpose:** Simple Common Lisp IRC client library using CLOS for event handling.

**Why Use It:**
- **CLOS Event System**: Object-oriented event handling via generic methods
- **User and Channel Tracking**: Automatically tracks users and channels
- **SSL Support**: Optional CL+SSL support for secure connections
- **Extensible Classes**: User and channel classes can be customized
- **CTCP Utilities**: Built-in functions for CTCP message handling
- **Auto-reconnect**: Automatically reconnects on connection loss

**Best For:** Building IRC bots, IRC clients, chat automation, network monitoring tools.

**Note:** MIT License. The CL+SSL requirement can be relaxed by adding :birch-no-ssl to features.

**ocicl recipes:** [birch](https://github.com/ocicl/birch/blob/master/README.org)

**ocicl registry names:** `birch`

---


## beirc

**System Name:** `beirc`

**Purpose:** A graphical IRC client built with McCLIM.

**Upstream:** [Project source](https://gitlab.common-lisp.net/beirc/beirc)

**ocicl recipes:** [beirc](https://github.com/ocicl/beirc/blob/master/README.org)

---


## clatter-irc

**System Name:** `clatter-irc`

**Purpose:** Modern Common Lisp IRC library with IRCv3, SASL, TLS, DCC support.

**Why Use It:**
- **IRCv3 Support**: Modern IRC protocol features including capability negotiation
- **SASL Authentication**: Secure authentication mechanisms
- **TLS/SSL**: Encrypted connections via cl+ssl
- **DCC Support**: Direct Client-to-Client protocol for file transfers
- **Full-featured**: Comprehensive IRC client implementation
- **Modern Design**: Clean API for contemporary IRC usage

**Best For:** Building modern IRC bots, clients, or chat systems requiring IRCv3 features and secure connections.

**Note:** Actively maintained with support for latest IRC standards.

**ocicl recipes:** [clatter-irc](https://github.com/ocicl/clatter-irc/blob/master/README.org)

**ocicl registry names:** `clatter-irc`

---


## colleen

**System Name:** `colleen`

**Purpose:** Common Lisp IRC bot with a modular framework.

**Upstream:** [Project source](https://codeberg.org/Shinmera/colleen)

**ocicl recipes:** [colleen](https://github.com/ocicl/colleen/blob/master/README.org)

---


## trivial-irc

**System Name:** `trivial-irc`

**Purpose:** Trivial IRC client library for Common Lisp.

**Upstream:** [Project source](https://github.com/karvus/trivial-irc)

**ocicl recipes:** [trivial-irc](https://github.com/ocicl/trivial-irc/blob/master/README.org)

**ocicl registry names:** `trivial-irc`

---
