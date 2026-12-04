# Meta-Programming: DSL

4 libraries

---

## cl-dsl

**System Name:** `cl-dsl`

**Purpose:** Easily define domain specific languages in Common Lisp.

**Why Use It:**
- **DSL Creation**: Framework for building custom domain-specific languages
- **Simple Interface**: Easy-to-use macros for language definition
- **Embedded**: Create embedded DSLs within Common Lisp

**Best For:** Creating custom syntaxes, building domain-specific languages, extending Lisp syntax.

**Note:** GPL license by Alexander Popolitov.

**ocicl recipes:** [cl-dsl](https://github.com/ocicl/cl-dsl/blob/master/README.org)

**ocicl registry names:** `cl-dsl`

---


## cl-rules

**System Name:** `cl-rules`

**Purpose:** DSL for configurable rules and conditions without code changes.

**Why Use It:**
- **Declarative Rules**: Define business logic as rules
- **YAML Storage**: Save and load rules from YAML
- **Custom Conditions**: Define custom predicates
- **Actions**: Bind actions to rule satisfaction
- **Parameters**: Define and modify system variables

**Best For:** Business rules engines, configuration-driven logic, expert systems, tariff systems.

**Note:** MIT License. Useful when logic changes frequently without code deployment.

**ocicl recipes:** [cl-rules](https://github.com/ocicl/cl-rules/blob/master/README.org)

**ocicl registry names:** `cl-rules`

---


## monkeylib-text-languages

**System Name:** `monkeylib-text-languages`

**Purpose:** Compiler for text-based domain-specific languages.

**Why Use It:**
- **DSL Compiler**: Compile text-based languages
- **File Compiler**: Process files in custom text languages
- **Language Definition**: Framework for defining text languages
- **Text Output**: Integration with text output system

**Best For:** DSL implementation, text processing languages, custom file formats.

**Note:** BSD License by Peter Seibel. Version 1.0.

**ocicl recipes:** [monkeylib-text-languages](https://github.com/ocicl/monkeylib-text-languages/blob/master/README.org)

**ocicl registry names:** `monkeylib-text-languages`

---


## dsl-quote

**System Name:** `dsl-quote`

**Purpose:** Quotation forms for controlling nested DSL expansion and resolving names across DSLs.

**Why Use It:**
- **Expansion Preservation**: Preserves expressions at the current DSL level so a later DSL layer can expand them
- **Quote Family**: `dq`, `dqq` and `dc` mirror `quote`, `quasiquote` and `comma` but accept multiple values
- **Scoped DSLs**: `with-dsl` and `with-local-dsl` define DSL code transformations

**Best For:** Authors of multi-layer DSLs where adjacent layers have conflicting expansion timing.

**Upstream:** [Project source](https://github.com/cppnb2023/dsl-quote)

**ocicl recipes:** [dsl-quote](https://github.com/ocicl/dsl-quote/blob/main/README.org)

**ocicl registry names:** `dsl-quote`

---
