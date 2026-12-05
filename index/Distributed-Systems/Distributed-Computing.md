# Distributed-Systems: Distributed-Computing

7 libraries

---

## lfarm-client

**System Name:** `lfarm-client`

**Purpose:** Client component of lfarm distributed computing library.

**Why Use It:**
- **Distributed Computing**: Distribute work across multiple machines
- **Client Side**: Submit tasks to remote workers
- **Load Distribution**: Spread computation across worker nodes
- **Network Transparency**: Remote execution appears local

**Best For:** Distributed computing, parallel processing, compute clusters.

**Note:** Part of lfarm system. BSD license.

---


## lfarm-server

**System Name:** `lfarm-server`

**Purpose:** Server component of lfarm distributed computing library.

**Why Use It:**
- **Worker Nodes**: Run as worker to execute distributed tasks
- **Task Execution**: Execute tasks submitted by lfarm clients
- **Network Server**: Accept connections from clients
- **Resource Sharing**: Share computation resources across network

**Best For:** Distributed computing workers, compute cluster nodes.

**Note:** Part of lfarm system. BSD license.

---


## lfarm-ssl

**System Name:** `lfarm-ssl`

**Purpose:** SSL/TLS support for lfarm distributed computing.

**Why Use It:**
- **Secure Communication**: Encrypt lfarm network traffic with SSL/TLS
- **Authentication**: Verify client and server identities
- **Data Protection**: Protect sensitive computation data in transit

**Best For:** Secure distributed computing, production lfarm deployments.

**Note:** Part of lfarm system. BSD license.

**ocicl recipes:** [lfarm](https://github.com/ocicl/lfarm/blob/master/README.org)

**Additional ASDF systems:** `lfarm-server`, `lfarm-launcher`, `lfarm-gss`, `lfarm-common`, `lfarm-client`, `lfarm-admin`

**ocicl registry names:** `lfarm-admin`, `lfarm-client`, `lfarm-common`, `lfarm-gss`, `lfarm-launcher`, `lfarm-server`, `lfarm-ssl`

---


## lfarm

**System Name:** `lfarm-client`

**Purpose:** Client component of lfarm, a library for distributing work across machines.

**Why Use It:**
- **Distributed Computing**: Distribute work across multiple machines
- **Remote Execution**: Execute code on remote workers
- **Parallel Processing**: Integrates with lparallel
- **Closure Support**: Serialize and send closures (on supported implementations)

**Best For:** Distributed computing, parallel processing, cluster computing.

**Note:** Licensed under BSD. Author: James M. Lawrence. Version 0.1.0.

---


## cl-mw

**System Name:** `cl-mw`

**Purpose:** A Common Lisp Master-Worker Library for Distributed Computation.

**Upstream:** [Project source](https://github.com/psilord/cl-mw)

**ocicl recipes:** [cl-mw](https://github.com/ocicl/cl-mw/blob/master/README.org)

---


## monomyth

**System Name:** `monomyth`

**Purpose:** Monomyth is a distributed data processing system built using Common Lisp and based heavily on Broadway.

**Why Use It:**
- **Distributed Processing**: Distributed data processing system based heavily on Broadway, with workers controlled by a single master server
- **Orchestration Protocol**: Handles system orchestration itself through the Monomyth Orchestration Protocol (MMOP)
- **User-Defined Nodes**: Workers run concurrent, user-defined nodes that process data moving between persisted data streams
- **Map/Reduce Example**: Includes basic and map/reduce examples runnable with qlot and roswell

**Best For:** Best for experimenting with distributed, queue-based data processing pipelines in Common Lisp.

**Note:** Basic architecture only; lacks most of the functionality planned for a 1.0 release.

**Upstream:** [Project source](https://gitlab.com/smaller-infinity/monomyth)

**ocicl recipes:** [monomyth](https://github.com/ocicl/monomyth/blob/master/README.org)

---


## swank-crew

**System Name:** `swank-crew`

**Purpose:** Common Lisp distributed computation framework implemented using Swank Client.

**Why Use It:**
- **Distributed Computation**: Framework that evaluates Lisp expressions on remote hosts through Swank Client
- **Worker Pools**: Farm work from a master machine out to a gang of workers via `connect-workers`
- **Interactive Debugging**: Worker exceptions pop up a Slime stack trace window on the master
- **Tested Implementations**: Tested with CLISP, CCL, ECL and SBCL

**Best For:** Developing distributed applications interactively with Emacs and Slime.

**Upstream:** [Project source](https://github.com/brown/swank-crew)

**ocicl recipes:** [swank-crew](https://github.com/ocicl/swank-crew/blob/master/README.org)

**ocicl registry names:** `swank-crew`

---
