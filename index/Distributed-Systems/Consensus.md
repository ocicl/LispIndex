# Distributed-Systems: Consensus

2 libraries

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


## cl-raft

**System Names:** `cl-raft`, `cl-raft/wal`

**Purpose:** A transport-independent Raft state machine with write-ahead logging support.

**Upstream:** [Project source](https://github.com/atgreen/cl-raft)

**ocicl recipes:** [cl-raft](https://github.com/ocicl/cl-raft/blob/main/README.org)

---
