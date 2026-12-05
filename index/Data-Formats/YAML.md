# Data-Formats: YAML

5 libraries

---

## cl-yaml

**System Name:** `yaml`

**Purpose:** YAML parser and emitter built on libyaml.

**Why Use It:**
- **YAML Support**: Parse and emit YAML data
- **Libyaml Backend**: Fast C library backend
- **Simple API**: `parse`, `emit`, `emit-to-string` functions
- **Multi-Document**: Support for multi-document YAML files

**Best For:** Applications using YAML for configuration or data exchange.

**ocicl recipes:** [cl-yaml](https://github.com/ocicl/cl-yaml/blob/master/README.org)

**Additional ASDF systems:** `cl-yaml`

**ocicl registry names:** `cl-yaml`

---


## cl-safe-yaml

**System Name:** `cl-safe-yaml`

**Purpose:** A restricted, data-only YAML parser for untrusted configuration in Common Lisp.

**Why Use It:**
- **Restricted Parser**: Parses data-only YAML into hash tables, vectors, strings, numbers, booleans and `null`
- **Rejects Risky Syntax**: Rejects anchors, aliases, tags, merge keys, directives and executable object construction
- **Error Reporting**: Reports duplicate keys with source line numbers
- **Nesting Limit**: Fixed nesting limit for hostile input

**Best For:** Reading untrusted configuration that needs only JSON-shaped YAML with comments and block scalars.

**Note:** Deliberately not a complete YAML implementation.

**Upstream:** [Project source](https://github.com/atgreen/cl-safe-yaml)

**ocicl recipes:** [cl-safe-yaml](https://github.com/ocicl/cl-safe-yaml/blob/main/README.org)

**ocicl registry names:** `cl-safe-yaml`

---


## cl-yaclyaml

**System Name:** `cl-yaclyaml`

**Purpose:** Yet Another Common Lisp YaML processor.

**Why Use It:**
- **YAML 1.2 Loader**: Loads YAML and tries to adhere to the YAML 1.2 specification
- **Schema Choice**: Optional `SCHEMA` parameter accepts `:FAILSAFE`, `:JSON` or `:CORE` (default) to control tag resolution
- **Config Loading**: `YAML-LOAD-FILE` takes a size limit and can error, warn or return NIL when exceeded
- **Single Document**: `yaml-simple-load` returns the data directly when the stream holds one document

**Best For:** Reading YAML documents and config files into Lisp data; it is a loader only, with no dumper.

**Note:** Loader only; there is no YAML dumper.

**Upstream:** [Project source](https://github.com/mabragor/cl-yaclyaml)

**ocicl recipes:** [cl-yaclyaml](https://github.com/ocicl/cl-yaclyaml/blob/master/README.org)

---


## nyaml

**System Name:** `nyaml`

**Purpose:** A lisp native YAML parser.

**Upstream:** [Project source](https://github.com/jasom/nyaml)

**ocicl recipes:** [nyaml](https://github.com/ocicl/nyaml/blob/master/README.org)

**ocicl registry names:** `nyaml`

---


## yamson

**System Names:** `yamson`, `yamson.base`, `yamson.json`, `yamson.yaml`

**Purpose:** A fast and complete YAML 1.2 parser for Common Lisp.

**Why Use It:**
- **YAML Parsing**: Aims to comply with YAML 1.2 for parsing only, with a few incompatibilities
- **JSON Mode**: Supports fast JSON parsing in a subset mode
- **Speed**: README reports about 50MB/s for YAML and over 100MB/s for JSON on SBCL
- **Low Memory**: Optimized to reduce byte consing and GC pressure
- **Implementations**: Tested on SBCL, CCL, ECL, Clasp and CLISP

**Best For:** Best for fast YAML or JSON parsing, including in real-time applications.

**Note:** Parsing only; there is no serialization.

**Upstream:** [Project source](https://github.com/bohonghuang/yamson)

**ocicl recipes:** [yamson](https://github.com/ocicl/yamson/blob/main/README.org)

**ocicl registry names:** `yamson`, `yamson.base`, `yamson.json`, `yamson.yaml`

---
