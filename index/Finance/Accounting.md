# Finance: Accounting

4 libraries

---

## cambl

**System Name:** `cambl`

**Purpose:** Commoditized Amounts and Balances for financial calculations with rational precision and display formatting.

**Why Use It:**
- **Financial Precision**: Perfect rational arithmetic with display rounding
- **Commoditized Values**: Track amounts with units (dollars, euros, etc.)
- **Balance Objects**: Handle multi-commodity aggregations automatically
- **Flexible Precision**: Internal precision separate from display precision
- **Currency Formatting**: Automatic formatting with learned commodity styles
- **Comparison Operators**: Rich set of value= value< etc. with exact and display variants

**Best For:** Accounting software, financial applications, ledger implementations, or any system requiring precise monetary calculations with proper commodity tracking.

**Note:** Part of the ledger ecosystem. Rationals ensure no rounding errors. Not suitable for scientific units (no compound units). Extensive documentation with examples.

**ocicl recipes:** [cambl](https://github.com/ocicl/cambl/blob/main/README.org)

**Additional ASDF systems:** `fprog`

**ocicl registry names:** `cambl`, `fprog`

---


## cl-ledger

**System Name:** `cl-ledger`

**Purpose:** Double-entry accounting system port of Ledger.

**Why Use It:**
- **Accounting**: Full double-entry accounting in Lisp
- **Plain Text**: Store accounts in readable text files
- **Reporting**: Generate financial reports and analysis

**Best For:** Personal finance, accounting systems, financial tracking.

**Note:** Common Lisp port of Ledger accounting tool.

**ocicl recipes:** [cl-ledger](https://github.com/ocicl/cl-ledger/blob/master/README.org)

**ocicl registry names:** `cl-ledger`

---


## cl-peppol

**System Name:** `peppol`

**Purpose:** PEPPOL invoicing code lists for Common Lisp.

**Upstream:** [Project source](https://github.com/mmontone/cl-peppol)

**ocicl recipes:** [cl-peppol](https://github.com/ocicl/cl-peppol/blob/master/README.org)

**ocicl registry names:** `peppol`

---


## simple-currency

**System Name:** `simple-currency`

**Purpose:** Simple-currency is a Common Lisp library which converts between currencies using foreign exchange information published daily by the ECB.

**Upstream:** [Project source](https://github.com/a0-prw/simple-currency)

**ocicl recipes:** [simple-currency](https://github.com/ocicl/simple-currency/blob/master/README.org)

**ocicl registry names:** `simple-currency`

---
