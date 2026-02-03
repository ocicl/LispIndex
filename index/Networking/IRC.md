# Networking: IRC

2 libraries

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

---


