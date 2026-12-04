# System: Binary-Analysis

7 libraries

---

## elf

**System Name:** `elf`

**Purpose:** Common Lisp library for manipulation of ELF files.

**Why Use It:**
- **Binary Parsing**: Read and manipulate ELF executable format files
- **ARM Support**: Includes ARM-specific ELF handling
- **Disassembly**: Integrated disassembly capabilities for binaries
- **Low-Level Access**: Direct access to ELF structures and sections

**Best For:** Binary analysis, reverse engineering, compiler tooling.

**Note:** Author: Eric Schulte. Version 0.1.

**ocicl recipes:** [elf](https://github.com/ocicl/elf/blob/master/README.org)

**ocicl registry names:** `elf`

---


## elf

**System Name:** `elf`

**Purpose:** Common Lisp library for manipulation of ELF files.

**Why Use It:**
- **Binary Analysis**: Parse and manipulate ELF (Executable and Linkable Format) binary files
- **Disassembly**: Includes disassembler support for analyzing machine code
- **ARM Support**: Special handling for ARM architecture binaries
- **Binary I/O**: Uses com.gigamonkeys.binary-data for structured binary reading/writing
- **External Tools**: Integrates with external disassemblers via trivial-shell
- **Pattern Matching**: Uses metabang-bind for elegant destructuring

**Best For:** Reverse engineering, binary analysis, program instrumentation, and security research involving ELF executables.

---


## cl-capstone

**System Name:** `capstone`

**Purpose:** Common Lisp bindings for the Capstone disassembler.

**Upstream:** [Project source](https://github.com/GrammaTech/cl-capstone)

**ocicl recipes:** [cl-capstone](https://github.com/ocicl/cl-capstone/blob/master/README.org)

---


## gtirb

**System Name:** `gtirb`

**Purpose:** GrammaTech Intermediate Representation for Binaries.

**Upstream:** [Project source](https://github.com/grammatech/gtirb)

**ocicl recipes:** [gtirb](https://github.com/ocicl/gtirb/blob/master/README.org)

---


## gtirb-capstone

**System Name:** `gtirb-capstone`

**Purpose:** Capstone disassembly integration for GTIRB.

**Upstream:** [Project source](https://github.com/grammatech/gtirb-capstone)

**ocicl recipes:** [gtirb-capstone](https://github.com/ocicl/gtirb-capstone/blob/master/README.org)

---


## gtirb-functions

**System Name:** `gtirb-functions`

**Purpose:** Function analysis for GTIRB programs.

**Upstream:** [Project source](https://github.com/grammatech/gtirb-functions)

**ocicl recipes:** [gtirb-functions](https://github.com/ocicl/gtirb-functions/blob/master/README.org)

---


## keystone

**System Name:** `keystone`

**Purpose:** Keystone assembler framework: Core (Arm, Arm64, Hexagon, Mips, PowerPC, Sparc, SystemZ & X86) + bindings.

**Upstream:** [Project source](https://github.com/GrammaTech/keystone)

**ocicl recipes:** [keystone](https://github.com/ocicl/keystone/blob/master/README.org)

---
