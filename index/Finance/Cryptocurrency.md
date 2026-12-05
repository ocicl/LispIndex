# Finance: Cryptocurrency

5 libraries

---

## cl-bip39

**System Name:** `cl-bip39`

**Purpose:** BIP-0039 mnemonic sentence implementation for cryptocurrency wallets.

**Why Use It:**
- **Mnemonic Generation**: Generate BIP-39 mnemonic sentences
- **Seed Generation**: Convert mnemonics to binary seeds
- **Validation**: Verify mnemonic validity
- **Passphrase Support**: Optional passphrase for seed generation
- **Cryptocurrency**: Essential for cryptocurrency wallet development
- **Variable Length**: Support for different entropy sizes

**Best For:** Cryptocurrency and blockchain applications requiring BIP-39 mnemonics.

**ocicl recipes:** [cl-bip39](https://github.com/ocicl/cl-bip39/blob/master/README.org)

**ocicl registry names:** `cl-bip39`

---


## bitcoin-rpc

**System Name:** `bitcoin-rpc`

**Purpose:** Complete Bitcoin Core RPC client implementation with type checking and native data structures.

**Why Use It:**
- **Full RPC Coverage**: Supports all Bitcoin Core RPC methods up to version 0.26
- **Type Safety**: Automatic argument type checking and validation
- **Lispified Names**: Method names converted to idiomatic Lisp (e.g., get-raw-memory-pool)
- **CLOS Integration**: Objects and arrays converted to native CLOS instances
- **Persistent Authentication**: Save authentication settings to avoid re-initialization
- **Flexible Connection**: Supports rpcuser/password, bitcoin.conf, or .cookie file authentication

**Best For:** Building Bitcoin applications, blockchain explorers, payment processors, or automated trading systems that need reliable RPC communication with Bitcoin Core.

**Note:** AGPLv3+ license. Still in ALPHA quality with APIs likely to change. Bitcoin Core must be running with RPC activated.

**ocicl recipes:** [bitcoin-rpc](https://github.com/ocicl/bitcoin-rpc/blob/master/README.org)

**ocicl registry names:** `bitcoin-rpc`

---


## cl-coinpayments

**System Name:** `cl-coinpayments`

**Purpose:** Helper library for the coinpayments.net cryptocurrency payment API.

**Why Use It:**
- **IPN verification**: Validate and parse Instant Payment Notifications with HMAC
- **Type-safe dispatching**: CLOS-based status hierarchy for payment states
- **Complete API**: Object-oriented wrappers for all API endpoints

**Best For:** E-commerce applications accepting cryptocurrency payments, payment processing, and webhook handling.

**Note:** MIT license. Version 1.0.1. By K1D77A. Handles old coinpayments API version.

**ocicl recipes:** [cl-coinpayments](https://github.com/ocicl/cl-coinpayments/blob/master/README.org)

**ocicl registry names:** `cl-coinpayments`

---


## bitcoin-core-rpc

**System Name:** `bitcoin-core-rpc`

**Purpose:** Bitcoin Core RPC client for Common Lisp.

**Why Use It:**
- **Bitcoin Integration**: Direct RPC communication with Bitcoin Core
- **Full RPC API**: Access to Bitcoin Core RPC methods
- **Cryptocurrency**: Build Bitcoin-related applications
- **Blockchain Access**: Query blockchain data and node status
- **Transaction Management**: Create and broadcast transactions
- **Wallet Operations**: Manage wallets via RPC

**Best For:** Bitcoin applications, cryptocurrency trading bots, blockchain analysis tools.

**ocicl recipes:** [bitcoin-core-rpc](https://github.com/ocicl/bitcoin-core-rpc/blob/master/README.org)

**ocicl registry names:** `bitcoin-core-rpc`

---


## bp

**System Name:** `bp`

**Purpose:** Bitcoin protocol library for Common Lisp.

**Why Use It:**
- **Bitcoin Protocol**: Implements components of the Bitcoin protocol in Common Lisp
- **Serialization**: Serialization utilities can read block data from peers and from the local database on disk
- **Crypto**: EC operations use FFI bindings to secp256k1 and hashes come from `ironclad`
- **Subsystems**: `bp.net` covers peer-to-peer networking and `bp.rpc` connects to an RPC node

**Best For:** Reading and experimenting with Bitcoin data and protocol messages from Lisp.

**Note:** Its consensus rules are not fully compliant with Bitcoin Core, so do not rely on it to validate mainnet transactions.

**Upstream:** [Project source](https://github.com/rodentrabies/bp)

**ocicl recipes:** [bp](https://github.com/ocicl/bp/blob/master/README.org)

---
