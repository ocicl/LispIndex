# Finance: Trading

2 libraries

---

## cl-fix

**System Name:** `cl-fix`

**Purpose:** FIX (Financial Information eXchange) protocol library for Common Lisp.

**Why Use It:**
- **Trading Protocol**: Implement FIX protocol for financial trading systems
- **Session Management**: Complete FIX session state machine implementation
- **Dictionary Support**: FIX 4.4 dictionary included with extensibility

**Best For:** Financial trading applications, market data systems, order management systems.

**Note:** Apache 2.0 License by Sandipan Razzaque.

**ocicl recipes:** [cl-fix](https://github.com/ocicl/cl-fix/blob/master/README.org)

**ocicl registry names:** `cl-fix`

---


## wallstreetflets

**System Name:** `wallstreetflets`

**Purpose:** Computes options Greeks using the Black–Scholes model.

**Why Use It:**
- **Option Greeks**: Computes Greeks of options using the Black-Scholes model
- **Compute Function**: `compute-greeks` returns delta, gamma, vega, theta and rho as a plist
- **Readable Output**: `print-greeks` prints the plist to stdout

**Best For:** Best for calculating option Greeks from quoted market data.

**Upstream:** [Project source](https://github.com/nathanvy/wallstreetflets)

**ocicl recipes:** [wallstreetflets](https://github.com/ocicl/wallstreetflets/blob/master/README.org)

**ocicl registry names:** `wallstreetflets`

---
