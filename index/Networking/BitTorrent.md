# Networking: BitTorrent

3 libraries

---

## cl-transmission

**System Name:** `cl-transmission`

**Purpose:** Transmission BitTorrent RPC client for controlling Transmission daemon.

**Why Use It:**
- **Transmission Control**: Control Transmission daemon programmatically
- **RPC API**: Remote procedure call interface
- **Torrent Management**: Add, remove, pause, start torrents
- **Stats Access**: Query torrent status and statistics

**Best For:** Torrent automation, download management, seedbox control, media servers.

**Note:** Interface to Transmission BitTorrent client's RPC API.

**ocicl recipes:** [cl-transmission](https://github.com/ocicl/cl-transmission/blob/master/README.org)

**ocicl registry names:** `cl-transmission`

---


## cl-torrent

**System Names:** `cl-torrent`, `cl-torrent/tcp`, `cl-torrent/tls`, `cl-torrent/tracker-http`, `cl-torrent/ag-grpc`

**Purpose:** A transport-independent BitTorrent v2 library for Common Lisp.

**Upstream:** [Project source](https://github.com/atgreen/cl-torrent)

**ocicl recipes:** [cl-torrent](https://github.com/ocicl/cl-torrent/blob/main/README.org)

**ocicl registry names:** `cl-torrent`, `cl-torrent/ag-grpc`, `cl-torrent/tcp`, `cl-torrent/tls`, `cl-torrent/tracker-http`

---


## cl-torrents

**System Name:** `cl-torrents`

**Purpose:** Search for torrents from Common Lisp.

**Upstream:** [Project source](https://gitlab.com/vindarel/cl-torrents)

**ocicl recipes:** [cl-torrents](https://github.com/ocicl/cl-torrents/blob/master/README.org)

---
