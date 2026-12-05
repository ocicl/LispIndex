# Distributed-Systems: Coordination

3 libraries

---

## cl-etcd

**System Name:** `cl-etcd`

**Purpose:** Run etcd as embedded child process for distributed Common Lisp applications.

**Why Use It:**
- **Distributed Consensus**: Built on raft algorithm for strongly consistent key-value store
- **Leader Notifications**: Callbacks for leader/follower state changes
- **Auto-TLS**: Encrypted inter-node communication with self-signed certificates

**Best For:** Distributed systems, consensus requirements, configuration management, clustering.

**Note:** No explicit license mentioned.

**ocicl recipes:** [cl-etcd](https://github.com/ocicl/cl-etcd/blob/master/README.org)

**ocicl registry names:** `cl-etcd`

---


## cl-replica

**System Name:** `cl-replica`

**Purpose:** Hash-table replication via epidemic algorithms for distributed systems.

**Why Use It:**
- **Epidemic Protocol**: Scalable push-update distribution
- **Partial Views**: Works in large unreliable networks
- **Vector Clocks**: Partial ordering for conflict resolution
- **UDP/TCP**: Network communication for updates
- **Standard API**: Similar to standard hash-table functions

**Best For:** Distributed applications, peer-to-peer systems, eventual consistency, large networks.

**Note:** Implements epidemic algorithms for hash-table replication across thousands of nodes.

**ocicl recipes:** [cl-replica](https://github.com/ocicl/cl-replica/blob/master/README.org)

**ocicl registry names:** `cl-replica`

---


## cl-raft

**System Names:** `cl-raft`, `cl-raft/wal`

**Purpose:** A transport-independent Raft state machine with write-ahead logging support.

**Why Use It:**
- **Raft Consensus**: Transport-independent implementation of the Raft algorithm
- **Callbacks**: Applications supply callbacks for message delivery, state-machine application, snapshots, restoration, timeouts and durable state
- **No Threads**: Creates no threads and chooses no transport; drive it with `raft-tick` and `raft-handle-message`
- **Write-Ahead Log**: Optional `cl-raft/wal` provides a crash-safe log with checkpoints and corruption detection

**Best For:** Building replicated state machines with your own networking and storage.

**Note:** The `cl-raft/wal` system is for SBCL on Linux.

**Upstream:** [Project source](https://github.com/atgreen/cl-raft)

**ocicl recipes:** [cl-raft](https://github.com/ocicl/cl-raft/blob/main/README.org)

---
