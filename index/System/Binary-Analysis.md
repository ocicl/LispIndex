# System: Binary-Analysis

6 libraries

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

**Why Use It:**
- **Capstone Bindings**: Bindings to the Capstone disassembler, version 4
- **Raw API**: The `CAPSTONE` package gives raw access to the C API
- **CLOS Interface**: `CAPSTONE/CLOS` offers a Lispier interface with `capstone-engine` and `disasm`
- **Iteration**: `disasm-iter` iterates over disassembled instructions

**Best For:** Disassembling machine code from Lisp.

**Upstream:** [Project source](https://github.com/GrammaTech/cl-capstone)

**ocicl recipes:** [cl-capstone](https://github.com/ocicl/cl-capstone/blob/master/README.org)

---


## gtirb

**System Name:** `gtirb`

**Purpose:** GrammaTech Intermediate Representation for Binaries.

**Why Use It:**
- **Binary IR**: GTIRB is a data structure for machine code analysis and rewriting
- **Tool Interchange**: Intended for communicating binary IR between disassembly, analysis, transformation and pretty printing tools
- **Rich Structure**: Holds modules, an inter-procedural CFG, symbols, sections, byte intervals and `AuxData` tables
- **LLVM-IR Inspired**: Modeled on LLVM-IR to encourage interoperability between tools

**Best For:** Reading, analyzing and rewriting binary programs represented as GTIRB.

**Upstream:** [Project source](https://github.com/grammatech/gtirb)

**ocicl recipes:** [gtirb](https://github.com/ocicl/gtirb/blob/master/README.org)

---


## gtirb-capstone

**System Name:** `gtirb-capstone`

**Purpose:** Capstone disassembly integration for GTIRB.

**Why Use It:**
- **Instruction Access**: Integrates GTIRB with Capstone and Keystone for transparent access to instructions
- **Fills A Gap**: GTIRB itself has no notion of instructions or their semantics
- **Multi-ISA**: Capstone and Keystone are described as covering multiple ISAs

**Best For:** Disassembling and assembling instructions inside GTIRB instances.

**Note:** Requires the Keystone library installed.

**Upstream:** [Project source](https://github.com/grammatech/gtirb-capstone)

**ocicl recipes:** [gtirb-capstone](https://github.com/ocicl/gtirb-capstone/blob/master/README.org)

---


## gtirb-functions

**System Name:** `gtirb-functions`

**Purpose:** Function analysis for GTIRB programs.

**Why Use It:**
- **Function Objects**: Provides first-class function objects over GTIRB instances
- **AuxData Backed**: Persists function information in three sanctioned AuxData tables

**Best For:** Working with functions in GTIRB, which does not support them in its own API.

**Upstream:** [Project source](https://github.com/grammatech/gtirb-functions)

**ocicl recipes:** [gtirb-functions](https://github.com/ocicl/gtirb-functions/blob/master/README.org)

---


## keystone

**System Name:** `keystone`

**Purpose:** Keystone assembler framework: Core (Arm, Arm64, Hexagon, Mips, PowerPC, Sparc, SystemZ & X86) + bindings.

**Why Use It:**
- **Multi-Architecture**: Assembler framework supporting Arm, Arm64, Ethereum Virtual Machine, Hexagon, Mips, PowerPC, Sparc, SystemZ and X86
- **Neutral API**: Clean, simple, architecture-neutral API
- **Many Bindings**: Implemented in C/C++ with bindings for many languages

**Best For:** Assembling instructions for many CPU architectures through one API.

**Note:** The README is the upstream Keystone engine's own.

**Upstream:** [Project source](https://github.com/GrammaTech/keystone)

**ocicl recipes:** [keystone](https://github.com/ocicl/keystone/blob/master/README.org)

---
