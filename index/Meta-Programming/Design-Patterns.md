# Meta-Programming: Design-Patterns

8 libraries

---

## architecture.builder-protocol

**System Name:** `architecture.builder-protocol`

**Purpose:** Protocol for flexible construction of diverse result representations.

**Why Use It:**
- **Builder Pattern**: Implement the builder design pattern systematically
- **Flexible Results**: Produce different result representations (lists, objects, etc.) from same code
- **Parser Decoupling**: Decouple parsers from result representation
- **AST Construction**: Particularly useful for building abstract syntax trees
- **Unbuilder Protocol**: Also supports destructuring and traversing built structures

**Best For:** Parsers and code generators that need to produce multiple result formats, or libraries wanting flexible result construction.

**ocicl recipes:** [architecture.builder-protocol](https://github.com/ocicl/architecture.builder-protocol/blob/master/README.org)

**Additional ASDF systems:** `architecture.builder-protocol.json`, `architecture.builder-protocol.print-tree`, `architecture.builder-protocol.universal-builder`, `architecture.builder-protocol.xpath`

**ocicl registry names:** `architecture.builder-protocol`, `architecture.builder-protocol.json`, `architecture.builder-protocol.print-tree`, `architecture.builder-protocol.universal-builder`, `architecture.builder-protocol.xpath`

---


## architecture.hooks

**System Name:** `architecture.hooks`, also known as `cl-hooks`

**Purpose:** Extension point mechanism using hooks (similar to Emacs hooks).

**Why Use It:**
- **Extension Points**: Add extension points to applications without coupling
- **Multiple Handlers**: Unlike CLOS methods, multiple independent extensions can attach to same point
- **Easy Removal**: Attach and detach code dynamically
- **Object Hooks**: Attach hooks to individual objects
- **Introspection**: Easy introspection of attached handlers
- **Complements CLOS**: Provides capabilities CLOS multi-methods don't

**Best For:** Extensible applications and frameworks where multiple independent extensions need to hook into execution flow.

**ocicl recipes:** [architecture.hooks](https://github.com/ocicl/architecture.hooks/blob/main/README.org)

**ocicl registry names:** `cl-hooks`

---


## architecture.service-provider

**System Name:** `architecture.service-provider`

**Purpose:** Service provider protocol for flexible service location and dependency injection.

**Why Use It:**
- **Dependency Injection**: Implement dependency injection patterns
- **Service Location**: Locate services by interface/protocol
- **Decoupling**: Decouple service consumers from implementations
- **Testing**: Easy mocking and stubbing of services
- **Architecture Pattern**: Implements service locator and provider patterns

**Best For:** Large applications requiring dependency injection or service-oriented architecture.

**ocicl recipes:** [architecture.service-provider](https://github.com/ocicl/architecture.service-provider/blob/master/README.org)

**ocicl registry names:** `architecture.service-provider`

---


## cl-singleton-mixin

**System Name:** `cl-singleton-mixin`

**Purpose:** Singleton pattern mixin class using metap.

**Why Use It:**
- **Singleton Pattern**: Easy singleton implementation via mixin
- **CLOS Integration**: Works naturally with Common Lisp object system
- **Inheritable**: Subclasses automatically get singleton behavior
- **Metap-Based**: Uses metap for metaclass magic
- **Simple API**: Just inherit from singleton-mixin

**Best For:** Configuration objects, global state, resource managers, factories.

**Note:** MIT License. Minimal and clean singleton implementation.

**ocicl recipes:** [cl-singleton-mixin](https://github.com/ocicl/cl-singleton-mixin/blob/master/README.org)

**ocicl registry names:** `cl-singleton-mixin`

---


## com.clearly-useful.protocols

**System Name:** `com.clearly-useful.protocols`

**Purpose:** Simple Clojure-style protocols for Common Lisp.

**Why Use It:**
- **Protocol System**: Define and implement protocols like Clojure
- **Extend-Type**: Implement multiple protocols for a type at once
- **Compile-Time Checks**: Protocol requirement validation
- **Minimal API**: Four symbols: defprotocol, extend-type, and two test functions
- **Eponymous Methods**: Optional identity methods for protocol types

**Best For:** Generic interfaces, type-based dispatch, extensible systems, protocol-oriented programming.

**Note:** Inspired by Clojure. Single specialization on first parameter. Used by generic-collection-interface system.

**ocicl recipes:** [com.clearly-useful.protocols](https://github.com/ocicl/com.clearly-useful.protocols/blob/master/README.org)

**ocicl registry names:** `com.clearly-useful.protocols`

---


## injection

**System Name:** `injection`

**Purpose:** YAML-based dependency injection for Common Lisp.

**Why Use It:**
- **Dependency Injection**: DI container pattern
- **YAML Configuration**: Configure dependencies in YAML
- **Container**: Manage object lifecycle
- **File Loader**: Load configuration from files
- **Decoupling**: Separate configuration from code

**Best For:** Large applications, configuration management, dependency management.

**Note:** Licensed under GPLv3. Author: Matthew Carter. Depends on cl-yaml.

**ocicl recipes:** [injection](https://github.com/ocicl/injection/blob/master/README.org)

**ocicl registry names:** `injection`

---


## nhooks

**System Name:** `nhooks`

**Purpose:** Improved hooks facility inspired by Serapeum.

**Why Use It:**
- **Hook System**: Extensible hook mechanism
- **Thread-Safe**: Uses bordeaux-threads
- **Handler Management**: Add/remove hook handlers
- **MOP Integration**: Uses closer-mop for extensibility
- **Serapeum-Inspired**: Enhanced beyond Serapeum's hooks
- **Atlas Engineer**: Part of Atlas Engineer ecosystem

**Best For:** Applications needing sophisticated, thread-safe hook systems for extensibility points.

**ocicl recipes:** [nhooks](https://github.com/ocicl/nhooks/blob/master/README.org)

**ocicl registry names:** `nhooks`

---


## message-oo

**System Name:** `message-oo`

**Purpose:** Message-passing Smalltalk-style object system.

**Why Use It:**
- **Message Passing**: Smalltalk-style message-passing OOP
- **Alternative OOP**: Different from CLOS approach
- **Encapsulation**: Strong encapsulation model
- **Dynamic Dispatch**: Message-based method dispatch
- **Smalltalk Idioms**: Familiar to Smalltalk programmers

**Best For:** Smalltalk programmers, learning different OOP paradigms, or projects preferring message-passing over CLOS.

**ocicl recipes:** [message-oo](https://github.com/ocicl/message-oo/blob/master/README.org)

**ocicl registry names:** `message-oo`

---
