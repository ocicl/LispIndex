# Languages: eBPF

1 libraries

---

## whistler

**System Name:** `whistler`

**Purpose:** A Lisp dialect that compiles to eBPF bytecode. Self-contained compiler with no C toolchain dependency.

**Why Use It:**
- **No C Toolchain**: Self-contained Common Lisp compiler (~7,000 lines). No LLVM, no clang, no kernel headers
- **Real Metaprogramming**: eBPF patterns become hygienic macros instead of C preprocessor tricks
- **Compiler-Aware Abstractions**: Struct accessors, protocol helpers, and map operations optimized intentionally
- **Automatic CO-RE**: Struct identity preserved; CO-RE relocations emitted automatically
- **Interactive Development**: Full REPL — compile, load, attach, inspect maps from one Lisp image
- **Pure Lisp Loader**: Load BPF programs, create maps, attach (kprobe, uprobe, tracepoint, XDP, TC, cgroup) without libbpf
- **Code Quality**: Matches or beats clang -O2 instruction counts

**Best For:** Writing eBPF programs (XDP, kprobe, tracepoint, TC, cgroup) with Lisp macros and REPL-driven development.

**Note:** MIT license. Requires SBCL and Linux kernel 5.3+. Emits valid ELF .bpf.o files.

**ocicl recipes:** [whistler](https://github.com/ocicl/whistler/blob/main/README.org)

**Additional ASDF systems:** `whistler/loader`

**ocicl registry names:** `whistler`, `whistler/loader`

---
