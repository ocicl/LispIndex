# Meta-Programming: Code-Walking

2 libraries

---

## agnostic-lizard

**System Name:** `agnostic-lizard`

**Purpose:** An almost correct portable code walker for Common Lisp.

**Upstream:** [Project source](https://gitlab.common-lisp.net/mraskin/agnostic-lizard)

**ocicl recipes:** [agnostic-lizard](https://github.com/ocicl/agnostic-lizard/blob/master/README.org)

**ocicl registry names:** `agnostic-lizard`

---


## hu.dwim.walker

**System Name:** `hu.dwim.walker`

**Purpose:** Common Lisp form walker and unwalker (to and from CLOS instances).

**Why Use It:**
- **Code Walking**: Walk Common Lisp forms for analysis or transformation
- **AST Representation**: Convert code to CLOS instance representations
- **Unwalking**: Convert AST back to code
- **Lexical Environment**: Track lexical environment during walking
- **Macro Expansion**: Handle macro expansion during walking
- **ContextL Integration**: Context-oriented code walking
- **Metaprogramming**: Foundation for code analysis and transformation tools

**Best For:** Building macros, code analyzers, compilers, source-to-source transformers, or any tool requiring code analysis.

**ocicl recipes:** [hu.dwim.walker](https://github.com/ocicl/hu.dwim.walker/blob/master/README.org)

**ocicl registry names:** `hu.dwim.walker`

---
