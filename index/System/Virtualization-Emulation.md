# System: Virtualization-Emulation

4 libraries

---

## cl-6502

**System Name:** `cl-6502`

**Purpose:** Emulator, assembler, and disassembler for the MOS 6502 processor.

**Why Use It:**
- **CPU Emulation**: Accurate 6502 CPU emulation
- **Assembler**: Assemble 6502 assembly code
- **Disassembler**: Disassemble 6502 machine code
- **Interactive**: REPL-driven development
- **Readable**: Designed for code readability (has a PDF book of source)
- **Retro Computing**: Build NES/Apple II/C64-related projects

**Best For:** Retro computing, emulator development, 6502-based projects, and programmer archaeology.

**ocicl recipes:** [cl-6502](https://github.com/ocicl/cl-6502/blob/master/README.org)

**ocicl registry names:** `cl-6502`

---


## cl-virtualbox

**System Name:** `cl-virtualbox`

**Purpose:** Control VirtualBox virtual machines from Common Lisp.

**Why Use It:**
- **VM Management**: Start, stop, configure VirtualBox VMs
- **Programmatic Control**: Automate VM operations
- **Socket Communication**: Network-based VM control
- **Simple API**: Easy-to-use interface

**Best For:** VM automation, testing infrastructure, development environments.

**Note:** MIT license. Version 0.1. Requires VirtualBox installed.

**ocicl recipes:** [cl-virtualbox](https://github.com/ocicl/cl-virtualbox/blob/master/README.org)

**ocicl registry names:** `cl-virtualbox`

---


## potential-disco

**System Name:** `console` (NES emulator)

**Purpose:** A Nintendo Entertainment System (NES) emulator.

**Why Use It:**
- **NES Emulation**: Full 6502 CPU emulation
- **PPU Support**: Picture Processing Unit for graphics
- **Controller Input**: NES controller emulation
- **Cartridge Support**: ROM cartridge loading
- **SDL2 Graphics**: Uses SDL2 for display and input
- **Instruction Set**: Complete 6502 instruction implementation
- **Educational**: Great for learning emulator development

**Best For:** Retro gaming enthusiasts, emulator developers, or educational projects exploring computer architecture and emulation techniques.

**ocicl recipes:** [potential-disco](https://github.com/ocicl/potential-disco/blob/master/README.org)

**ocicl registry names:** `console`

---


## corona

**System Name:** `corona`

**Purpose:** Create and manage virtual machines from Common Lisp.

**Why Use It:**
- **VM Management**: Creates and manages virtual machines from Common Lisp using VirtualBox
- **Vagrant Cloud Bases**: Uses Vagrant Cloud as the source of base systems
- **Defmachine**: Machines are declared with `defmachine` and controlled with `start` and `stop`
- **Use Cases**: README lists development environments, testing across operating systems, and build servers

**Best For:** Setting up reproducible VMs for development, cross-OS testing or builds from Lisp.

**Upstream:** [Project source](https://github.com/eudoxia0/corona)

**ocicl recipes:** [corona](https://github.com/ocicl/corona/blob/master/README.org)

---
