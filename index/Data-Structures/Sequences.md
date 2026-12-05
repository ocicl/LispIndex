# Data-Structures: Sequences

10 libraries

---

## split-sequence

**System Name:** `split-sequence`

**Purpose:** Split sequences on delimiters (community utility).

**Why Use It:**
- **Standard Utility**: Community consensus design
- **Multiple Functions**: `split-sequence`, `split-sequence-if`, `split-sequence-if-not`
- **Flexible**: Many keyword arguments (count, from-end, test, etc.)
- **Remove Empty**: Option to remove empty subsequences
- **Widely Used**: Essential utility in many projects

**Best For:** Splitting strings and sequences on delimiters.

**Note:** Member of Common Lisp Utilities family.

**ocicl recipes:** [split-sequence](https://github.com/ocicl/split-sequence/blob/main/README.org)

**ocicl registry names:** `split-sequence`

---


## Flexichain

**System Name:** `flexichain`

**Purpose:** Flexible chain data structure with efficient insert/delete.

**Why Use It:**
- **Efficient Edits**: Fast insert/delete operations
- **Gap Buffer**: Similar to Emacs gap buffer
- **LGPL License**: Open source
- **Documented**: Documentation system included
- **Editor Support**: Used in text editors (e.g., Climacs)
- **Stable API**: Long-standing library

**Best For:** Text editors, sequence editing, undo/redo systems.

**Note:** Classic CL data structure for editor implementations.

**ocicl recipes:** [Flexichain](https://github.com/ocicl/Flexichain/blob/master/README.org)

**ocicl registry names:** `flexichain`

---


## generic-sequences

**System Name:** `generic-sequences`

**Purpose:** Generic sequences combining lists, lazy streams, and iterators with lazy evaluation.

**Why Use It:**
- **Hybrid Design**: Mix of lists, streams, and iterators
- **Lazy Evaluation**: Compute elements on demand
- **Enumerators**: Cons-cell based iteration
- **No Memoization**: More efficient than lazy streams
- **Sequence Comprehension**: F#/C#-style syntax
- **Iterate Support**: Integration with iterate library
- **Declarative**: Define sequences like lists

**Best For:** Lazy sequences, infinite sequences, functional programming.

**Note:** Allocates many short-lived objects but modern GCs handle it well.

**ocicl recipes:** [generic-sequences](https://github.com/ocicl/generic-sequences/blob/master/README.org)

**ocicl registry names:** `generic-sequences`

---


## native-lazy-seq

**System Name:** `native-lazy-seq`

**Purpose:** Lazy sequence using user-extensible sequence protocol.

**Why Use It:**
- **Lazy Sequences**: Delay sequence computation
- **Extensible Sequences**: Uses trivial-extensible-sequences
- **Standard Protocol**: Native sequence operations
- **Iteration**: Uses iterate for internal operations
- **Serapeum Integration**: Uses serapeum utilities

**Best For:** Applications needing lazy evaluation of sequences with standard Common Lisp sequence operations.

**ocicl recipes:** [native-lazy-seq](https://github.com/ocicl/native-lazy-seq/blob/master/README.org)

**ocicl registry names:** `native-lazy-seq`

---


## trivial-extensible-sequences

**System Name:** `trivial-extensible-sequences`

**Purpose:** Portability library for the extensible sequences protocol.

**Why Use It:**
- **Custom Sequences**: Implement custom sequence types
- **Protocol**: Extensible sequences protocol
- **SBCL Support**: Native SBCL support
- **ABCL Support**: Native ABCL support
- **Fallback**: Portable fallback implementation
- **Zlib License**: Very permissive

**Best For:** Libraries implementing custom sequence types that work like built-in sequences.

**ocicl recipes:** [trivial-extensible-sequences](https://github.com/ocicl/trivial-extensible-sequences/blob/master/README.org)

**ocicl registry names:** `trivial-extensible-sequences`

---


## xsubseq

**System Name:** `xsubseq`

**Purpose:** Efficient way to manage "subseq"s in Common Lisp.

**Why Use It:**
- **Efficient Subseqs**: Avoid copying with lazy subsequences
- **Memory Optimization**: Reduce allocation overhead
- **Sequence Operations**: Work with subseqs efficiently
- **SBCL Optimization**: Special SBCL support
- **Transparent**: Drop-in replacement for subseq
- **BSD 2-Clause License**: Permissive licensing

**Best For:** Performance-critical code working with large sequences where subseq copying is a bottleneck.

**ocicl recipes:** [xsubseq](https://github.com/ocicl/xsubseq/blob/master/README.org)

**ocicl registry names:** `xsubseq`

---


## cl-enumeration

**System Name:** `enumerations`

**Purpose:** An enumeration protocol and implementations for traversing Common Lisp collections.

**Upstream:** [Project source](https://gitlab.common-lisp.net/cl-enumeration/enumerations)

**ocicl recipes:** [cl-enumeration](https://github.com/ocicl/cl-enumeration/blob/master/README.org)

**ocicl registry names:** `enumerations`

---


## fold

**System Name:** `fold`

**Purpose:** FOLD-LEFT and FOLD-RIGHT for Common Lisp.

**Why Use It:**
- **Left And Right Folds**: Provides `fold-left` and `fold-right`
- **Multiple Sequences**: `fold-left` accepts several sequences, which may be lists, strings or vectors of differing types
- **Dotted Lists**: Dotted lists signal a continuable error unless `*truncate-fold*` is true

**Best For:** Folding functions over one or more sequences in the style of Scheme-like fold.

**Upstream:** [Project source](https://github.com/jrm-code-project/fold)

**ocicl recipes:** [fold](https://github.com/ocicl/fold/blob/master/README.org)

**ocicl registry names:** `fold`

---


## picl

**System Name:** `picl`

**Purpose:** A port of Python's itertools with lazy sequence operations where applicable.

**Why Use It:**
- **Itertools Port**: Very nearly complete port of Python's `itertools` to Common Lisp
- **Lazy Where Applicable**: Provides laziness where Python's itertools do
- **No cl-cont**: Does not rely on `cl-cont`, which the README says can interfere with the condition system in cl-itertools and snakes

**Best For:** Best for Lisp programmers who want Python itertools-style iteration helpers.

**Note:** Do not `:use` the package, as it may export new symbols in the future.

**Upstream:** [Project source](https://github.com/anlsh/picl)

**ocicl recipes:** [picl](https://github.com/ocicl/picl/blob/master/README.org)

**ocicl registry names:** `picl`

---


## sequence-iterators

**System Name:** `sequence-iterators`

**Purpose:** Provides DOSEQUENCE and related sequence iteration utilities.

**Upstream:** [Project source](https://gitlab.common-lisp.net/sequence-iterators/sequence-iterators)

**ocicl recipes:** [sequence-iterators](https://github.com/ocicl/sequence-iterators/blob/master/README.org)

**ocicl registry names:** `sequence-iterators`

---
