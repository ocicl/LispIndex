# System: Compiler

2 libraries

---

## compiler-macro-notes

**System Name:** `compiler-macro-notes`

**Purpose:** Compiler macro notes system (non-warning compilation notes).

**Why Use It:**
- **Compiler Notes**: Treat compiler notes separately from warnings
- **Optimization Notes**: Track optimization failures
- **Muffleable**: Selectively muffle note types
- **Swank/SLIME**: Integration with SLIME
- **No Nonlocal Exits**: Designed for proper expansion tracking

**Best For:** Libraries wanting to report compiler optimization notes.

**ocicl recipes:** [compiler-macro-notes](https://github.com/ocicl/compiler-macro-notes/blob/master/README.org)

**ocicl registry names:** `compiler-macro-notes`

---


## trivial-compile-file

**System Name:** `trivial-compile-file`

**Purpose:** Standardises the behaviour of compile-file around source locations and compiler messages.

**Upstream:** [Project source](https://shinmera.com/projects/trivial-compile-file)

**ocicl recipes:** [trivial-compile-file](https://github.com/ocicl/trivial-compile-file/blob/main/README.org)

**ocicl registry names:** `trivial-compile-file`

---
