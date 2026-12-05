# Utilities: General

57 libraries

---

## adjuvant

**System Name:** `adjuvant`

**Purpose:** Collection of utility functions for list manipulation and data structures.

**Why Use It:**
- **Hash/Assoc Conversion**: Convert between hash tables and association lists
- **List Utilities**: Enhanced list manipulation functions like `exists-tail`
- **Sort-Unique**: Efficient combined sorting and duplicate removal
- **Common Patterns**: Helper functions for frequently-needed operations

**Best For:** Projects needing utility functions not found in other libraries like Alexandria.

**ocicl recipes:** [adjuvant](https://github.com/ocicl/adjuvant/blob/master/README.org)

**ocicl registry names:** `adjuvant`

---


## ahungry-fleece

**System Name:** `ahungry-fleece`

**Purpose:** Minimalist utility library for rapid Common Lisp development.

**Why Use It:**
- **IO Utilities**: Simplified file and stream operations
- **JSON/YAML**: Easy JSON and YAML handling with reference paths
- **Logging**: Simple logging facilities
- **Testing**: Lightweight testing utilities
- **Colorizing**: Terminal output colorization
- **Clone Utilities**: Object cloning helpers

**Best For:** Rapid development and prototyping with a collection of convenient utilities.

**ocicl recipes:** [ahungry-fleece](https://github.com/ocicl/ahungry-fleece/blob/master/README.org)

**ocicl registry names:** `ahungry-fleece`

---


## alexandria

**System Name:** `alexandria`

**Purpose:** Collection of portable Common Lisp utilities (the most widely-used utility library).

**Why Use It:**
- **Industry Standard**: The de facto standard utility library for Common Lisp
- **Conservative**: Stable, well-tested, conservative API
- **Comprehensive**: Hash table, sequence, list, control flow, macro, and symbol utilities
- **Portable**: Works across all major Common Lisp implementations
- **Well Documented**: Extensive documentation and examples
- **Community Standard**: Used by countless projects; knowing Alexandria is essential

**Best For:** Every Common Lisp project. Alexandria should be your first dependency for general utilities.

**ocicl recipes:** [alexandria](https://github.com/ocicl/alexandria/blob/main/README.org)

**ocicl registry names:** `alexandria`

---


## alexandria-plus

**System Name:** `alexandria-plus`, nickname `alex+`

**Purpose:** Extended utilities in the spirit of Alexandria but slightly less conservative.

**Why Use It:**
- **Alexandria Extension**: Builds on Alexandria with additional utilities
- **Less Conservative**: Includes utilities that didn't make it into Alexandria
- **Modern Features**: More contemporary Common Lisp idioms
- **Well Maintained**: Active maintenance and development

**Best For:** Projects wanting more utilities beyond Alexandria's conservative set.

**ocicl recipes:** [alexandria-plus](https://github.com/ocicl/alexandria-plus/blob/master/README.org)

**Additional ASDF systems:** `alexandria+`

**ocicl registry names:** `alexandria_plus`

---


## arnesi

**System Name:** `arnesi`

**Purpose:** Utilities suite (historical/legacy library, mostly superseded).

**Why Use It:**
- **Legacy Support**: Required by UCW (UnCommon Web) and other older bese.it libraries
- **Historical**: Good building block 10+ years ago
- **Maintenance Mode**: In indefinite maintenance; use for existing projects only

**Best For:** Maintaining legacy applications that depend on it, particularly UCW-based web applications.

**Note:** For new projects, use more modern alternatives like Alexandria. Arnesi is primarily maintained for legacy support.

**ocicl recipes:** [arnesi](https://github.com/ocicl/arnesi/blob/master/README.org)

**ocicl registry names:** `arnesi`

---


## cl-utilities

**System Name:** `cl-utilities`

**Purpose:** Collection of Common Lisp utilities.

**Why Use It:**
- **Utility Functions**: Various helpful utilities
- **Common**: Widely available

**Best For:** General-purpose utility functions.

**Note:** Mirror of common-lisp.net project.

**ocicl recipes:** [cl-utilities](https://github.com/ocicl/cl-utilities/blob/master/README.org)

**ocicl registry names:** `cl-utilities`

---


## closure-common

**System Name:** `closure-common`

**Purpose:** Common utilities originally from the Closure web browser project.

**Why Use It:**
- **Utilities**: Collection of useful utilities
- **Closure Project**: Part of Gilbert Baumann's Closure project
- **Community Fork**: Maintained fork of the original

**Best For:** Projects needing utilities from the Closure ecosystem.

**ocicl recipes:** [closure-common](https://github.com/ocicl/closure-common/blob/master/README.org)

**ocicl registry names:** `closure-common`

---


## fare-utils

**System Name:** `fare-utils`

**Purpose:** Collection of miscellaneous utilities and data structures.

**Why Use It:**
- **Pure Data Structures**: AVL-trees, hash-tables, FMIM
- **Stateful Structures**: Binary-heaps, binomial-heaps
- **Utilities**: Variety of classic utilities
- **Package Management**: Package management utilities
- **Test Suite**: Includes tests for debugged parts

**Best For:** General-purpose utilities and data structures.

**Note:** Bugroff license. Mix of debugged and WIP code.

**ocicl recipes:** [fare-utils](https://github.com/ocicl/fare-utils/blob/main/README.org)

**ocicl registry names:** `fare-utils`

---


## serapeum

**System Name:** `serapeum`

**Purpose:** Conservative library of Common Lisp utilities (Alexandria supplement).

**Why Use It:**
- **Alexandria Supplement**: Designed to work alongside Alexandria
- **No Conflicts**: Safe to use both together
- **Wider Net**: Borrows from other Lisps and languages
- **Good Citizen**: Uses existing libraries when possible
- **Comprehensive**: Extensive utility collection
- **String Utilities**: Better string handling
- **Sequence Utilities**: Advanced sequence operations
- **Internal Definitions**: Local function definitions
- **Compile-Time Checking**: Exhaustiveness checking for enums/unions

**Best For:** General-purpose utilities beyond Alexandria.

**Note:** More extensive than Alexandria, very well-documented.

**ocicl recipes:** [serapeum](https://github.com/ocicl/serapeum/blob/master/README.org)

**ocicl registry names:** `serapeum`

---


## gadgets

**System Name:** `gadgets`

**Purpose:** Ben McGunigle's collection of utility functions and macros for general Common Lisp programming.

**Why Use It:**
- **Utilities**: Broad collection of general-purpose utilities
- **String Operations**: capitalize-first, string-join, truncate-string
- **Collection Functions**: assoc-all, invert-hash-table, rekey, do-alist
- **List/Sequence**: chunk, flatten-when, part-on-index, splitfilter
- **Execution Control**: tryit, three-way, do-window, map-by-2
- **Debug Helpers**: print-lambda, print-cond, dump/dive
- **File/OS**: do-file-by-line, with-file-lock, with-temporary-directory

**Best For:** General-purpose Lisp development, reducing boilerplate code.

**Note:** Eclectic collection covering many common patterns.

**ocicl recipes:** [gadgets](https://github.com/ocicl/gadgets/blob/master/README.org)

**ocicl registry names:** `gadgets`

---


## golden-utils

**System Name:** `golden-utils`

**Purpose:** Collection of personal auxiliary utilities by Michael Fiano.

**Why Use It:**
- **Utility Collection**: General-purpose helper functions
- **Personal Library**: Curated useful utilities
- **MIT Licensed**: Permissive licensing

**Best For:** General-purpose Lisp development.

**Note:** Created by Michael Fiano. Documentation minimal.

**ocicl recipes:** [golden-utils](https://github.com/ocicl/golden-utils/blob/master/README.org)

**ocicl registry names:** `golden-utils`

---


## alexandria+

**System Name:** `alexandria+`

**Purpose:** Extensions and additions to the popular Alexandria utility library.

**Why Use It:**
- **Additional Utilities**: More general-purpose utilities building on Alexandria's foundation
- **Complementary**: Designed to work alongside Alexandria, not replace it
- **Enhanced Functionality**: Adds utilities that complement Alexandria's existing collection
- **General Purpose**: Covers common patterns not in the base Alexandria library

**Best For:** General Common Lisp development, utility functions, extending Alexandria.

**Note:** Use alongside Alexandria for extended utility coverage.

---


## bodge-utilities

**System Name:** `bodge-utilities`

**Purpose:** Various utilities for the bodge library collection providing common helper functions.

**Why Use It:**
- **Bodge Ecosystem**: Supporting utilities for bodge libraries
- **Helper Functions**: Common utility functions for game development
- **Convenience Macros**: Shortcuts for frequently used patterns

**Best For:** Projects already using bodge libraries that need access to shared utility functions.

**Note:** WARNING: API is unstable and intended only for bodge libraries. Not recommended for external projects - copy relevant code instead. Subject to change without notice.

**ocicl recipes:** [bodge-utilities](https://github.com/ocicl/bodge-utilities/blob/master/README.org)

**ocicl registry names:** `bodge-utilities`

---


## ciel

**System Name:** `ciel`

**Purpose:** Common Lisp batteries-included distribution with curated libraries and enhanced REPL.

**Why Use It:**
- **Ready-to-Use Libraries**: Pre-configured collection including JSON, CSV, HTTP, regex, threading, database access, and web utilities
- **Scripting Support**: Fast-starting binary for writing executable Common Lisp scripts with shebang support
- **Enhanced REPL**: Terminal REPL with readline, multiline input, TAB completion, syntax highlighting, and shell pass-through
- **Better Hash Tables**: Simplified creation with `dict` function instead of verbose standard CL syntax
- **Arrow Macros and Extensions**: Threading macros, pattern matching, type declarations, and functional utilities
- **Three Deployment Forms**: Available as binary, REPL, or library/core image for different use cases

**Best For:** Newcomers to Common Lisp, scripting tasks, rapid prototyping, and developers wanting modern conveniences without manual library setup.

**Note:** MIT license. Active development (API may change). Includes 50+ libraries for web, data, strings, and more. Built on SBCL.

**ocicl recipes:** [ciel](https://github.com/ocicl/ciel/blob/master/README.org)

**ocicl registry names:** `ciel`

---


## clj

**System Name:** `clj`

**Purpose:** Port of convenient Clojure idioms and functions to Common Lisp.

**Why Use It:**
- **Clojure Style**: Bring Clojure conveniences to Common Lisp
- **Functional Tools**: Threading macros and functional utilities
- **MIT Licensed**: Unlike Clojure's EPL license
- **Idiomatic CL**: Adapted to Common Lisp conventions

**Best For:** Developers familiar with Clojure, functional programming patterns.

**Note:** MIT licensed. Implements Clojure conveniences in Common Lisp style.

**ocicl recipes:** [clj](https://github.com/ocicl/clj/blob/master/README.org)

**ocicl registry names:** `clj`

---


## cl-jpl-util

**System Name:** `jpl-util`

**Purpose:** Sundry utilities collection by J.P. Larocque.

**Why Use It:**
- **General Utilities**: Gensyms, types, iterators, accumulators
- **Data Structures**: Alists, plists helpers
- **Macros**: defclass-star, subtypecase, option-clause
- **Order Operations**: Comparison and ordering utilities

**Best For:** General utility needs, macro writing, data structure manipulation.

**Note:** ISC-style permissive license. Version 0.4.

**ocicl recipes:** [cl-jpl-util](https://github.com/ocicl/cl-jpl-util/blob/main/README.org)

**ocicl registry names:** `jpl-util`

---


## cl-lib-helper

**System Name:** `cl-lib-helper`

**Purpose:** Hierarchical organization of Common Lisp standard library and popular third-party libraries.

**Why Use It:**
- **Organized Packages**: Groups CL standard symbols into hierarchical packages (LIB.* and STD.*)
- **Easier Discovery**: Find functions via tab completion through categorized structure
- **Symbol Search**: Powerful find-syms function for searching symbols by name and description
- **Class-Based Organization**: Access methods specialised to classes via dedicated packages
- **Lazy Loading**: Third-party systems loaded on demand
- **IDE Integration**: Works with SLIME/SLY completion

**Best For:** Learning Common Lisp, discovering library functions, improving code navigation.

**ocicl recipes:** [cl-lib-helper](https://github.com/ocicl/cl-lib-helper/blob/master/README.org)

**Additional ASDF systems:** `lib-helper`

**ocicl registry names:** `lib-helper`

---


## cl-utils

**System Name:** `gt`

**Purpose:** GrammaTech Common Lisp utilities.

**Why Use It:**
- **CL Replacement**: Package meant to be `use`d in place of `CL`
- **Many Libraries**: Re-exports Alexandria, Serapeum, closer-mop, Trivia, Iterate, FSet, split-sequence and cl-ppcre
- **Reader Macros**: Includes named-readtables and curry-compose-reader-macros if the readtable is used

**Best For:** Projects that want a common set of utility libraries behind one package.

**Upstream:** [Project source](https://github.com/grammatech/cl-utils)

**ocicl recipes:** [cl-utils](https://github.com/ocicl/cl-utils/blob/master/README.org)

**Additional ASDF systems:** `gt`

**ocicl registry names:** `gt`

---


## cl-why

**System Name:** `cl-why`

**Purpose:** Non-standard library utilities by Edi Weitz.

**Why Use It:**
- **Utility Collection**: Various helper functions
- **Edi Weitz Quality**: From prolific CL library author
- **Tested**: Production-tested utilities
- **General Purpose**: Wide range of utilities

**Best For:** General utility functions, helper tools, common patterns.

**Note:** BSD license by Edi Weitz. Personal utility collection.

**ocicl recipes:** [cl-why](https://github.com/ocicl/cl-why/blob/master/README.org)

**ocicl registry names:** `cl-why`

---


## cl-stdutils

**System Name:** `stdutils`

**Purpose:** Standard utilities library with common helper functions.

**Why Use It:**
- **Utility Functions**: Collection of general-purpose utilities
- **Foundation Library**: Used by langutils and registry projects
- **Practical Helpers**: Day-to-day programming conveniences

**Best For:** General Common Lisp projects, reducing boilerplate, common patterns.

**Note:** Home-grown utilities library. Documentation is minimal but code is public.

**ocicl recipes:** [cl-stdutils](https://github.com/ocicl/cl-stdutils/blob/master/README.org)

**ocicl registry names:** `stdutils`

---


## deoxybyte-utilities

**System Name:** `deoxybyte-utilities`

**Purpose:** General utility functions and macros.

**Why Use It:**
- **Utility Collection**: General-purpose utilities
- **Helper Functions**: Common utility patterns
- **Deoxybyte Suite**: Part of deoxybyte library ecosystem
- **Productivity**: Time-saving utility functions

**Best For:** General programming, utility functions, helper libraries.

**Note:** GPL v3. By Keith James. Part of deoxybyte systems suite.

**ocicl recipes:** [deoxybyte-utilities](https://github.com/ocicl/deoxybyte-utilities/blob/master/README.org)

**ocicl registry names:** `deoxybyte-utilities`

---


## gute

**System Name:** `gute`

**Purpose:** Gene's Utilities - personal library for file I/O, string manipulation, and linguistic tree processing.

**Why Use It:**
- **File Operations**: Convenient file I/O utilities
- **String Manipulation**: Enhanced string processing functions
- **Linguistic Processing**: Tools for grammatical attributes of English
- **Tree Structures**: Utilities for manipulating tree data structures
- **Research-Oriented**: Designed for reasoning with natural language

**Best For:** Natural language processing, linguistic analysis, tree structure manipulation, text processing.

**Note:** Refactored from Lore project. MIT license.

**ocicl recipes:** [gute](https://github.com/ocicl/gute/blob/master/README.org)

**ocicl registry names:** `gute`

---


## metatilities

**System Name:** `metatilities`

**Purpose:** Collection of metabang.com's Common Lisp utilities.

**Why Use It:**
- **Comprehensive Utilities**: Date/time, file operations, sequences, strings
- **Macros**: Useful macro definitions
- **Search Functions**: Enhanced searching capabilities
- **Platform Abstraction**: Generic interface for implementation-specific features
- **Graham's Utilities**: Includes utilities from Paul Graham

**Best For:** General-purpose utility library, rapid development.

**Note:** Depends on metatilities-base, moptilities, cl-containers, metabang-bind. Unmaintained.

**ocicl recipes:** [metatilities](https://github.com/ocicl/metatilities/blob/master/README.org)

**ocicl registry names:** `metatilities`

---


## metatilities-base

**System Name:** `metatilities-base`

**Purpose:** Basic metabang.com Common Lisp utilities (foundation layer).

**Why Use It:**
- **Minimal Dependencies**: No dependencies, pure CL
- **Core Utilities**: String, array, file, time utilities
- **CLOS Utilities**: defclass-star, generic interfaces
- **Low-Level Macros**: Foundation for other metabang libraries
- **set-equal**: Set comparison functions

**Best For:** Foundation utilities, projects wanting minimal dependencies.

**Note:** Base layer for metatilities. Unmaintained.

**ocicl recipes:** [metatilities-base](https://github.com/ocicl/metatilities-base/blob/master/README.org)

**ocicl registry names:** `metatilities-base`

---


## millet

**System Name:** `millet`

**Purpose:** Wrapper for implementation-dependent tiny utilities.

**Why Use It:**
- **Function Introspection**: Get function names and lambda lists portably
- **Type Utilities**: Type-specifier-p, type-expand across implementations
- **Symbol Queries**: Check if symbols are global or special
- **Multi-Implementation**: SBCL, CCL, ECL, CLISP, Allegro, CMUCL, ABCL, LispWorks
- **Lightweight**: Small, focused utility library

**Best For:** Portable introspection, development tools, autodoc generation.

**ocicl recipes:** [millet](https://github.com/ocicl/millet/blob/master/README.org)

**ocicl registry names:** `millet`

---


## monkeylib-utilities

**System Name:** `com.gigamonkeys.utilities`

**Purpose:** Peter Seibel's collection of general-purpose utilities.

**Why Use It:**
- **Heap**: Heap data structure implementation
- **CLOS Utilities**: CLOS helper functions
- **Date Handling**: Date and time utilities
- **File Operations**: File manipulation utilities
- **List Processing**: List utilities
- **Symbol Utilities**: Symbol manipulation
- **Math Functions**: Mathematical utilities
- **Randomization**: Random number utilities

**Best For:** General-purpose programming, utility functions.

**Note:** Peter Seibel's utility collection. Depends on Alexandria and split-sequence.

**ocicl recipes:** [monkeylib-utilities](https://github.com/ocicl/monkeylib-utilities/blob/master/README.org)

**ocicl registry names:** `com.gigamonkeys.utilities`

---


## mutility

**System Name:** `mutility`

**Purpose:** Collection of miscellaneous utility functions and macros.

**Why Use It:**
- **Sugar Macros**: `a` macro for quick list generation, `fn` macro for concise lambdas
- **Data Structures**: Ring buffer and queue implementations
- **Loopy Extensions**: Additional looping constructs via mutility/loopy subsystem
- **File Utilities**: File system operations via mutility/files subsystem

**Best For:** General utility functions, syntactic sugar, data structure support.

**Note:** MIT licensed by modula t. Version 0.5. Multiple subsystems: mutility, mutility/loopy, mutility/files. Depends on Alexandria, local-time, closer-mop.

**ocicl recipes:** [mutility](https://github.com/ocicl/mutility/blob/master/README.org)

**ocicl registry names:** `mutility`

---


## DartsCLTools

**System Name:** `darts.lib.tools`

**Purpose:** Collection of useful utilities and tools.

**Why Use It:**
- **Property Management**: Tools for managing properties and attributes
- **Iteration Utilities**: Enhanced iteration facilities
- **Observable Pattern**: Support for observable objects and events
- **Atomic Operations**: Thread-safe atomic operations support

**Best For:** General-purpose utility functions and observable patterns.

**Note:** Licensed under MIT. Author: Dirk Esser.

**ocicl recipes:** [DartsCLTools](https://github.com/ocicl/DartsCLTools/blob/master/README.org)

**ocicl registry names:** `darts.lib.tools`

---


## Trinsic

**System Name:** `trinsic`

**Purpose:** Utility system for extrinsic and intrinsic system construction.

**Why Use It:**
- **System Building**: Tools for constructing intrinsic and extrinsic systems
- **Package Management**: Utilities for managing package locks
- **Clean Interfaces**: Organized interface definition support
- **Modern Design**: Contemporary approach to system organization

**Best For:** Building complex systems with clean architectural boundaries.

**Note:** Licensed under MIT. Author: Tarn W. Burton.

**ocicl recipes:** [Trinsic](https://github.com/ocicl/Trinsic/blob/master/README.org)

**ocicl registry names:** `trinsic`

---


## base

**System Name:** `com.google.base`

**Purpose:** Universally useful Lisp code from Google.

**Why Use It:**
- **Utility Functions**: Collection of broadly useful utilities
- **Optimized Code**: Support for high-performance compilation settings
- **Type Utilities**: Enhanced type handling and checking
- **Sequence Operations**: Extended sequence manipulation functions
- **Octet Handling**: Efficient byte array operations

**Best For:** General-purpose utilities and performance-critical code.

**Note:** Licensed under New BSD. Author: Robert Brown (Google).

**ocicl recipes:** [base](https://github.com/ocicl/base/blob/master/README.org)

**ocicl registry names:** `com.google.base`

---


## cl-oju

**System Name:** `cl-oju`

**Purpose:** Common Lisp equivalents of core Clojure functions.

**Why Use It:**
- **Clojure-Style**: Familiar API for Clojure developers
- **Sequence Operations**: Rich set of sequence manipulation functions
- **Functional Programming**: Clojure-inspired functional utilities
- **Easy Transition**: Help Clojure developers work in Common Lisp

**Best For:** Functional programming with Clojure-style sequence operations.

**Note:** Licensed under MIT. Author: John Jacobsen.

**ocicl recipes:** [cl-oju](https://github.com/ocicl/cl-oju/blob/master/README.org)

**ocicl registry names:** `cl-oju`

---


## hu.dwim.common

**System Name:** `hu.dwim.common`

**Purpose:** An extended Common Lisp package to the general needs of other hu.dwim systems.

**Why Use It:**
- **Extended Utilities**: Common utilities used across hu.dwim projects
- **MOP Integration**: Uses closer-mop for metaobject protocol features
- **Anaphoric Macros**: Includes anaphora for anaphoric constructs
- **Iteration**: Uses iterate for sophisticated looping
- **Binding**: Uses metabang-bind for destructuring
- **Foundation Layer**: Base layer for other hu.dwim libraries
- **Alexandria**: Includes alexandria utilities

**Best For:** Projects using the hu.dwim ecosystem or needing a comprehensive utility library with MOP and iteration support.

---


## hu.dwim.common-lisp

**System Name:** `hu.dwim.common-lisp`

**Purpose:** A redefinition of the standard Common Lisp package with renames and shadows.

**Why Use It:**
- **Modified CL**: Enhanced Common Lisp package definition
- **Symbol Renames**: Improved naming conventions
- **Shadow Exports**: Customized symbol exports
- **hu.dwim Foundation**: Base package for hu.dwim ecosystem

**Best For:** Projects using hu.dwim libraries, customized Common Lisp environments.

**Note:** Part of the hu.dwim library collection.

**ocicl recipes:** [hu.dwim.common-lisp](https://github.com/ocicl/hu.dwim.common-lisp/blob/master/README.org)

**ocicl registry names:** `hu.dwim.common-lisp`

---


## incf-cl

**System Name:** `incf-cl`

**Purpose:** Library of convenience functions for Common Lisp.

**Why Use It:**
- **Convenience Utilities**: Common patterns simplified
- **List Comprehension**: lc macro
- **Nest Macro**: Reduce nesting
- **Unfold**: Unfold sequences
- **Range**: Python-like range function
- **Hash Table Utils**: Hash table convenience functions
- **String Utilities**: String manipulation helpers
- **Fixed Point**: Fixed-point combinators

**Best For:** Reducing boilerplate, functional programming, utility functions.

**Note:** Licensed under X11/MIT. Author: Juan M. Bello Rivas. Depends on cl-ppcre.

**ocicl recipes:** [incf-cl](https://github.com/ocicl/incf-cl/blob/master/README.org)

**ocicl registry names:** `incf-cl`

---


## hu.dwim.util

**System Name:** `hu.dwim.util`

**Purpose:** Various utilities, this is the most basic system that only introduce a small number of external dependencies.

**Why Use It:**
- **Comprehensive Utilities**: Large collection of utility functions
- **Threading**: Thread utilities via bordeaux-threads
- **Error Handling**: Advanced error handling with backtraces
- **Hash Tables**: Enhanced hash table utilities
- **Sequences**: Extended sequence operations
- **Strings**: String manipulation utilities
- **Numbers**: Number processing utilities
- **Patterns**: Pattern matching support
- **Multiple Subsystems**: Specialized subsystems for authorization, FSM, XML, i18n, SOAP, command-line, etc.

**Best For:** Large projects needing a comprehensive utility library with many optional extension systems.

**ocicl recipes:** [hu.dwim.util](https://github.com/ocicl/hu.dwim.util/blob/master/README.org)

**Additional ASDF systems:** `hu.dwim.util+iolib`

**ocicl registry names:** `hu.dwim.util`, `hu.dwim.util_plus_iolib`

---


## mutils

**System Name:** `mutils`

**Purpose:** A collection of Common Lisp modules.

**Why Use It:**
- **Module Loading**: Directory-based module loading
- **Utilities Collection**: Various utility functions
- **Regular Expressions**: Uses cl-ppcre
- **Alexandria Integration**: Built on Alexandria utilities

**Best For:** Projects needing directory-based module organization and loading.

**ocicl recipes:** [mutils](https://github.com/ocicl/mutils/blob/master/README.org)

**ocicl registry names:** `mutils`

---


## metacopy

**System Name:** `metacopy`

**Purpose:** Flexible Common Lisp shallow/deep copy mechanism.

**Why Use It:**
- **Object Copying**: Flexible shallow and deep copying
- **MOP-Based**: Uses Moptilities for object introspection
- **Customizable**: Define custom copy behavior
- **ContextL Support**: Optional ContextL integration
- **Deep Copy**: Recursive deep copying
- **Shallow Copy**: Efficient shallow copying
- **Generic**: Works with CLOS objects

**Best For:** Applications requiring object cloning, undo/redo systems, snapshotting, or managing complex object graphs.

**ocicl recipes:** [metacopy](https://github.com/ocicl/metacopy/blob/master/README.org)

**Additional ASDF systems:** `metacopy-with-contextl`

**ocicl registry names:** `metacopy`, `metacopy-with-contextl`

---


## mfiano-utils

**System Name:** `mfiano-utils`

**Purpose:** A utility library.

**Why Use It:**
- **Comprehensive Utils**: Wide variety of utility functions
- **Serapeum**: Built on Serapeum utilities
- **Type Utilities**: Type checking and manipulation
- **Sequence Ops**: Enhanced sequence operations
- **Hash Tables**: Hash table utilities
- **String Processing**: String manipulation functions
- **Filesystem**: File and directory utilities
- **Math**: Mathematical utilities

**Best For:** Projects wanting a comprehensive utility library, or developers familiar with the mfiano ecosystem.

**ocicl recipes:** [mfiano-utils](https://github.com/ocicl/mfiano-utils/blob/master/README.org)

**ocicl registry names:** `mfiano-utils`

---


## nytpu.lisp-utils

**System Name:** `nytpu.lisp-utils`

**Purpose:** A collection of miscellaneous standalone utility packages.

**Why Use It:**
- **Binding Utilities**: Enhanced binding macros
- **Shorthand Lambdas**: Concise lambda notation
- **Standalone Packages**: Minimal dependencies, modular utilities
- **Indentation Support**: Defines indentation for macros with trivial-indent
- **Multiple Utilities**: Collection of independent useful tools
- **Modern License**: Mozilla Public License 2.0

**Best For:** Adding convenient utility macros and functions to Common Lisp projects without heavy dependencies.

**ocicl recipes:** [nytpu.lisp-utils](https://github.com/ocicl/nytpu.lisp-utils/blob/master/README.org)

**ocicl registry names:** `nytpu.lisp-utils`

---


## orm-utils

**System Name:** `orm-utils`

**Purpose:** Utilities for personal work by Orm Finnendahl.

**Why Use It:**
- **File Utilities**: cl-fad for file operations
- **Pattern Matching**: cl-ppcre for regex
- **MOP Utilities**: closer-mop for metaobject protocol
- **Universal Copy**: Universal copy functionality
- **Collection Utilities**: org.tfeb.hax.collecting for collections
- **Personal Tools**: Curated set of utilities

**Best For:** General Lisp development with file operations, pattern matching, and MOP-based programming.

**ocicl recipes:** [orm-utils](https://github.com/ocicl/orm-utils/blob/master/README.org)

**ocicl registry names:** `orm-utils`

---


## tfeb-lisp-hax

**System Name:** `org.tfeb.hax`

**Purpose:** TFEB hax - collection of Common Lisp utilities and hacks.

**Why Use It:**
- **Collecting**: Collection macros
- **Binding**: Advanced binding forms
- **Iterate**: Custom iteration constructs
- **Dynamic State**: Dynamic state management
- **Memoization**: Function memoization
- **Abstract Classes**: CLOS extensions
- **Simple Loops**: Loop utilities
- **String Tables**: String interning
- **Let Values**: Multiple value binding
- **Closer MOP**: CLOS MOP compatibility
- **MIT License**: Permissive license

**Best For:** Projects wanting a comprehensive collection of advanced Common Lisp utilities including iteration, binding, and CLOS extensions.

**ocicl recipes:** [tfeb-lisp-hax](https://github.com/ocicl/tfeb-lisp-hax/blob/master/README.org)

**Additional ASDF systems:** `org.tfeb.hax.wrapping-standard`, `org.tfeb.hax.utilities`, `org.tfeb.hax.types`, `org.tfeb.hax.trace-macroexpand`, `org.tfeb.hax.stringtable`, `org.tfeb.hax.spam`, `org.tfeb.hax.slog`, `org.tfeb.hax.singleton-classes`, `org.tfeb.hax.simple-loops`, `org.tfeb.hax.read-package`, `org.tfeb.hax.process-declarations`, `org.tfeb.hax.object-accessors`, `org.tfeb.hax.metatronic`, `org.tfeb.hax.memoize`, `org.tfeb.hax.let-values`, `org.tfeb.hax.iterate`, `org.tfeb.hax.dynamic-state`, `org.tfeb.hax.define-functions`, `org.tfeb.hax.cs-forms`, `org.tfeb.hax.comment-form`, `org.tfeb.hax.collecting`, `org.tfeb.hax.binding`, `org.tfeb.hax.abstract-classes`

**ocicl registry names:** `org.tfeb.hax`, `org.tfeb.hax.abstract-classes`, `org.tfeb.hax.binding`, `org.tfeb.hax.collecting`, `org.tfeb.hax.comment-form`, `org.tfeb.hax.cs-forms`, `org.tfeb.hax.define-functions`, `org.tfeb.hax.dynamic-state`, `org.tfeb.hax.iterate`, `org.tfeb.hax.let-values`, `org.tfeb.hax.memoize`, `org.tfeb.hax.metatronic`, `org.tfeb.hax.object-accessors`, `org.tfeb.hax.process-declarations`, `org.tfeb.hax.read-package`, `org.tfeb.hax.simple-loops`, `org.tfeb.hax.singleton-classes`, `org.tfeb.hax.slog`, `org.tfeb.hax.spam`, `org.tfeb.hax.stringtable`, `org.tfeb.hax.trace-macroexpand`, `org.tfeb.hax.types`, `org.tfeb.hax.utilities`, `org.tfeb.hax.wrapping-standard`

---


## tfeb-lisp-tools

**System Name:** `org.tfeb.tools`

**Purpose:** TFEB tools - module system and development tools.

**Why Use It:**
- **Module System**: Require-module functionality
- **Build Modules**: Module building tools
- **Feature Expressions**: Advanced feature expressions
- **Deprecations**: Deprecation warnings
- **ASDF Integration**: ASDF module declarations
- **MIT License**: Permissive license

**Best For:** Large Common Lisp projects requiring a module system, deprecation management, or advanced ASDF integration.

**ocicl recipes:** [tfeb-lisp-tools](https://github.com/ocicl/tfeb-lisp-tools/blob/master/README.org)

**Additional ASDF systems:** `org.tfeb.tools.require-module`, `org.tfeb.tools.install-providers`, `org.tfeb.tools.feature-expressions`, `org.tfeb.tools.deprecations`, `org.tfeb.tools.build-modules`, `org.tfeb.tools.asdf-module-sysdcls`

**ocicl registry names:** `org.tfeb.tools`, `org.tfeb.tools.asdf-module-sysdcls`, `org.tfeb.tools.build-modules`, `org.tfeb.tools.deprecations`, `org.tfeb.tools.feature-expressions`, `org.tfeb.tools.install-providers`, `org.tfeb.tools.require-module`

---


## rutils

**System Name:** `rutils`

**Purpose:** Radical utilities - a collection of basic utilities for syntactic extension and data structure handling.

**Why Use It:**
- **Comprehensive Utilities**: Collection of utilities developed over years of CL history
- **Modular Package System**: Hierarchy of packages that can be used on-demand
- **Syntactic Extensions**: Tools for extending Common Lisp syntax
- **Data Structure Handling**: Enhanced handling of lists, hash tables, arrays, sequences
- **Named Readtables**: Custom reader macros and syntax
- **Anaphoric Macros**: Convenient anaphoric macro constructs
- **Pair and KV Support**: Key-value and pair data structures
- **Generic Operations**: Unified generic operations across types

**Best For:** Projects requiring a rich set of utility functions and syntactic extensions beyond the Common Lisp standard.

**ocicl recipes:** [rutils](https://github.com/ocicl/rutils/blob/master/README.org)

**Additional ASDF systems:** `rutilsx`

**ocicl registry names:** `rutils`, `rutilsx`

---


## s-utils

**System Name:** `s-utils`

**Purpose:** Collection of Common Lisp utilities.

**Why Use It:**
- **General Utilities**: Various utility functions for Common Lisp
- **S-* Family**: Part of the consistent S-* library ecosystem
- **Simple Functions**: Common patterns and helper functions
- **LLGPL License**: Lisp Lesser General Public License

**Best For:** Projects that can benefit from additional utility functions and are using other S-* libraries.

**ocicl recipes:** [s-utils](https://github.com/ocicl/s-utils/blob/master/README.org)

**ocicl registry names:** `s-utils`

---


## trivial-utilities

**System Name:** `trivial-utilities`

**Purpose:** A collection of useful functions and macros.

**Why Use It:**
- **Utility Functions**: Common helper functions and macros
- **Alexandria Extension**: Builds on Alexandria foundations
- **Iterate Integration**: Works with the Iterate library
- **MOP Access**: Closer-MOP integration
- **General Purpose**: Wide range of utility operations
- **MIT License**: Permissive licensing

**Best For:** Projects needing a curated collection of utility functions beyond what Alexandria provides.

**ocicl recipes:** [trivial-utilities](https://github.com/ocicl/trivial-utilities/blob/master/README.org)

**ocicl registry names:** `trivial-utilities`

---


## utils-kt

**System Name:** `utils-kt`

**Purpose:** Kenny's Utilities - Low-level utilities used by Kenny Tilton's projects.

**Why Use It:**
- **String Utilities**: String manipulation functions
- **Date/Time**: Date and time handling
- **Flow Control**: Control flow macros and utilities
- **Debugging**: Debug utilities and helpers
- **Split Sequence**: Sequence splitting functions
- **MIT Style License**: Permissive licensing

**Best For:** Projects using Kenny Tilton's other libraries (Cells, etc.) or needing his collection of utility functions.

**ocicl recipes:** [utils-kt](https://github.com/ocicl/utils-kt/blob/master/README.org)

**ocicl registry names:** `utils-kt`

---


## wu-sugar

**System Name:** `wu-sugar`

**Purpose:** A minimal utility library of string, file, and date functions.

**Why Use It:**
- **String Utilities**: String concatenation and manipulation
- **File Operations**: File handling utilities
- **Date Functions**: Date and time utilities
- **Minimal**: Small, focused library
- **STR Function**: Convenient string concatenation
- **BSD License**: Permissive licensing

**Best For:** Projects wanting a lightweight utility library with essential string, file, and date functions.

**ocicl recipes:** [wu-sugar](https://github.com/ocicl/wu-sugar/blob/master/README.org)

**ocicl registry names:** `wu-sugar`

---


## ace.core

**System Name:** `ace.core`

**Purpose:** This is ITA/Google's library containing utilities for working with Common Lisp.

**Why Use It:**
- **Macro Utilities**: Includes a set of utilities for writing macros
- **Collectors**: `with-collectors` and `with-collected-values` for gathering results
- **Assertions**: `check`, `dcheck`, `expect` and `assert*`
- **defun***: A DEFUN-like macro with an easy interface and type declarations
- **Data Utilities**: Modules for types, symbols, numbers, strings, vectors and lists
- **Threads**: Utilities dealing with threads and concurrency

**Best For:** Projects wanting a general-purpose utility collection from ITA/Google.

**Upstream:** [Project source](https://github.com/qitab/ace.core)

**ocicl recipes:** [ace.core](https://github.com/ocicl/ace.core/blob/master/README.org)

---


## clam

**System Name:** `clam`

**Purpose:** A Common Lisp project named Clam.

**Upstream:** [Project source](https://codeberg.org/thegreatcatadorer/cluster)

**ocicl recipes:** [clam](https://github.com/ocicl/clam/blob/main/README.org)

**ocicl registry names:** `clam`

---


## clutter

**System Name:** `clutter`

**Purpose:** Common Lisp utilities collection.

**Why Use It:**
- **Class Attributes**: Attach attributes (annotations or decorators) to CLOS classes and slots via `:attributes`
- **Querying**: `attribute` looks up an attribute on a class or slot and is SETFable
- **Inheritance**: Attributes in subclasses can override those in superclasses
- **Alist Syntax**: Stored in hash tables internally but written as alists in `defclass` forms

**Best For:** CLOS code that needs per-class or per-slot metadata such as pretty names or validators.

**Note:** Attribute values in defclass are not evaluated; call `finalize-inheritance` before querying if in doubt.

**Upstream:** [Project source](https://github.com/alessiostalla/clutter)

**ocicl recipes:** [clutter](https://github.com/ocicl/clutter/blob/master/README.org)

---


## dendrite

**System Name:** `dendrite`

**Purpose:** Master package for all dendrite packages.

**Upstream:** [Project source](https://github.com/cbaggers/dendrite)

**ocicl recipes:** [dendrite](https://github.com/ocicl/dendrite/blob/master/README.org)

---


## ftw

**System Name:** `ftw`

**Purpose:** The For The Win (FTW) library is a collection of Common Lisp utilities and functions that I've found useful in my projects.

**Why Use It:**
- **Thin Win32 Layer**: A very thin interface to the APIs for writing native Windows GUIs
- **Lisp-Style Names**: Win32 functions have Lisp equivalents, mostly with CamelCase converted to kebab-case
- **Extra Utilities**: Provides extra functions, macros and Win32 constants in `ftw.lisp`

**Best For:** Developers familiar with Win32 C programming who want to write native Windows GUIs in Lisp.

**Note:** Windows only; resource IDs normally linked by the resource compiler are not supported.

**Upstream:** [Project source](https://github.com/fjames86/ftw)

**ocicl recipes:** [ftw](https://github.com/ocicl/ftw/blob/main/README.org)

**ocicl registry names:** `ftw`

---


## mtlisp

**System Name:** `mtlisp`

**Purpose:** An assorted collection of Common Lisp utilities.

**Upstream:** [Project source](https://github.com/mtravers/mtlisp)

**ocicl recipes:** [mtlisp](https://github.com/ocicl/mtlisp/blob/master/README.org)

---


## phoe-toolbox

**System Name:** `phoe-toolbox`

**Purpose:** Personal utility library.

**Why Use It:**
- **Personal Utilities**: Collection of Lisp utilities gathered over time, with all exported functions expected to be documented
- **Bag Data Structure**: `phoe-toolbox/bag` offers random-in, random-out storage with O(1) random retrieval and count
- **Bag Operations**: `make-bag`, `bag-insert`, `bag-remove`, `bag-count` and `bag-compress`

**Best For:** Best for projects that want phoe's utility collection or the bag structure, such as `petri`.

**Upstream:** [Project source](https://github.com/phoe/phoe-toolbox)

**ocicl recipes:** [phoe-toolbox](https://github.com/ocicl/phoe-toolbox/blob/master/README.org)

**ocicl registry names:** `phoe-toolbox`

---


## quickutil

**System Name:** `quickutil`

**Purpose:** The solution to the Utility Library problem.

**Upstream:** [Project source](https://github.com/stylewarning/quickutil)

**ocicl recipes:** [quickutil](https://github.com/ocicl/quickutil/blob/master/README.org)

**ocicl registry names:** `quickutil`

---


## tungsten

**System Names:** `tungsten-asdf-utils`, `tungsten-core`, `tungsten-email`, `tungsten-ffi`, `tungsten-fonts`, `tungsten-html`, `tungsten-http`, `tungsten-influxdb`, `tungsten-json`, `tungsten-libssh`, `tungsten-log`, `tungsten-netrc`, `tungsten-openapi`, `tungsten-openssl`, `tungsten-postgresql`, `tungsten-program`, `tungsten-sqlite`, `tungsten-streams`, `tungsten-system`, `tungsten-test`, `tungsten-text`, `tungsten-time`, `tungsten-uri`, `tungsten-uuid`

**Purpose:** A Common Lisp toolkit.

**Why Use It:**
- **Broad Toolkit**: Provides systems for HTTP, JSON, HTML, PostgreSQL, SQLite, OpenSSL, logging, URIs and more
- **No Dependencies**: Needs only ASDF
- **Server Foundation**: Developed as the base for server software and related tools
- **Implementations**: Runs on SBCL or CCL

**Best For:** Best for building server software on one self-contained toolkit.

**Note:** Under development with no stability guarantees, and the author says not to use it in production.

**Upstream:** [Project source](https://github.com/galdor/tungsten)

**ocicl recipes:** [tungsten](https://github.com/ocicl/tungsten/blob/master/README.org)

---


## utility

**System Name:** `utility`

**Purpose:** Yet another personal utility library.

**Why Use It:**
- **Hash Iteration**: `dohash` iterates over the contents of a hash table
- **Interval Iteration**: `dobox` iterates over all coordinates bounded by interval forms
- **Macro-Time Eval**: `etouq` expands into the macro-time evaluation of its body
- **Small Helpers**: Includes `keywordify` and `floatify`

**Best For:** Best for borrowing the author's personal collection of general-purpose macros and functions.

**Upstream:** [Project source](https://github.com/terminal625/utility)

**ocicl recipes:** [utility](https://github.com/ocicl/utility/blob/master/README.org)

**ocicl registry names:** `utility`

---
