# Data-Formats: Config-Files

16 libraries

---

## cl-ini

**System Name:** `cl-ini`

**Purpose:** Parse INI files into alists.

**Why Use It:**
- **INI Parsing**: Simple INI file parser
- **Nested Alists**: Returns alists matching INI structure
- **Section Support**: Handles INI sections
- **Simple API**: Easy `parse-ini` and `ini-value` functions

**Best For:** Applications needing to read configuration from INI files.

**ocicl recipes:** [cl-ini](https://github.com/ocicl/cl-ini/blob/master/README.org)

**ocicl registry names:** `cl-ini`

---


## cl-toml

**System Name:** `cl-toml`

**Purpose:** TOML 0.4.0 parser and encoder.

**Why Use It:**
- **TOML Support**: Parse and encode TOML configuration files
- **Flexible Output**: Return as hash tables or alists
- **Simple API**: Easy `parse` and `encode` functions
- **Standards**: TOML 0.4.0 specification

**Best For:** Applications using TOML for configuration files.

**ocicl recipes:** [cl-toml](https://github.com/ocicl/cl-toml/blob/master/README.org)

**ocicl registry names:** `cl-toml`

---


## cmake-parser

**System Name:** `cmake-parser`

**Purpose:** Parse CMake script files into command invocations.

**Why Use It:**
- **CMake Analysis**: Parse CMake scripts for analysis or transformation
- **Variable Expansion**: Expand CMake variable references
- **Command List**: Returns list of command invocations with arguments
- **File or String**: Parse from files or strings
- **Build Integration**: Integrate CMake projects with Lisp build systems

**Best For:** Build system integration, CMake analysis, code generation, project introspection.

**Note:** MIT License. Follows CMake 3.12 language grammar. Useful for build automation and tooling.

**ocicl recipes:** [cmake-parser](https://github.com/ocicl/cmake-parser/blob/master/README.org)

**ocicl registry names:** `cmake-parser`

---


## conf

**System Name:** `conf`

**Purpose:** Simple configuration file manipulator for projects.

**Why Use It:**
- **Configuration Management**: Read and write project configuration files
- **Simple API**: Easy-to-use interface for config file manipulation
- **Project Integration**: Designed for project-level configuration needs

**Best For:** Application configuration, project settings management, simple config file handling.

**Note:** GPLv3 licensed. Depends on cl-fad.

**ocicl recipes:** [conf](https://github.com/ocicl/conf/blob/master/README.org)

**ocicl registry names:** `conf`

---


## kdlcl

**System Name:** `kdl`

**Purpose:** Reader and printer for KDL (KDL Document Language) documents.

**Why Use It:**
- **KDL Support**: Parse and generate KDL configuration files
- **Esrap Parser**: Uses Esrap for robust parsing
- **Bidirectional**: Both reading and writing KDL documents
- **Modern Format**: Alternative to JSON/YAML for configuration

**Best For:** Configuration files, KDL document processing, modern config formats.

**Note:** MIT-0 license.

**ocicl recipes:** [kdlcl](https://github.com/ocicl/kdlcl/blob/master/README.org)

**ocicl registry names:** `kdl`

---


## nrdl

**System Name:** `com.djhaskin.nrdl`

**Purpose:** Nestable Readable Document Language.

**Why Use It:**
- **Document Format**: Nestable document structure
- **Readable Syntax**: Human-readable format
- **Minimal Dependencies**: Uses only Alexandria
- **Parsing**: Parse NRDL documents
- **Generation**: Generate NRDL documents

**Best For:** Applications needing a simple, nestable document format as an alternative to JSON, XML, or S-expressions.

**ocicl recipes:** [nrdl](https://github.com/ocicl/nrdl/blob/master/README.org)

**ocicl registry names:** `com.djhaskin.nrdl`

---


## parser.ini

**System Name:** `parser.ini`

**Purpose:** Parser for INI configuration files.

**Why Use It:**
- **INI Parsing**: Parse INI/config files
- **Esrap**: PEG-based parsing with Esrap
- **Builder Protocol**: Uses architecture.builder-protocol
- **Error Handling**: more-conditions for informative errors
- **Common Rules**: parser.common-rules integration
- **Flexible**: Handle various INI dialects
- **Let-Plus**: Destructuring with let-plus

**Best For:** Reading and parsing INI configuration files in Common Lisp applications.

**ocicl recipes:** [parser.ini](https://github.com/ocicl/parser.ini/blob/master/README.org)

**ocicl registry names:** `parser.ini`

---


## cl-inix

**System Name:** `cl-inix`

**Purpose:** A flexible library for .INI/.conf file parsing.

**Upstream:** [Project source](https://codeberg.org/aartaka/cl-inix)

**ocicl recipes:** [cl-inix](https://github.com/ocicl/cl-inix/blob/master/README.org)

**ocicl registry names:** `cl-inix`

---


## cl-rcfiles

**System Name:** `cl-rcfiles`

**Purpose:** Runtime configuration files support for Common Lisp.

**Upstream:** [Project source](https://github.com/didierverna/cl-rcfiles)

**ocicl recipes:** [cl-rcfiles](https://github.com/ocicl/cl-rcfiles/blob/master/README.org)

---


## clop

**System Name:** `clop`

**Purpose:** Common Lisp tOml Parser.

**Upstream:** [Project source](https://github.com/sheepduke/clop)

**ocicl recipes:** [clop](https://github.com/ocicl/clop/blob/master/README.org)

**ocicl registry names:** `clop`

---


## parse-front-matter

**System Name:** `parse-front-matter`

**Purpose:** A Jekyll-style front matter parser.

**Upstream:** [Project source](https://github.com/eudoxia0/parse-front-matter)

**ocicl recipes:** [parse-front-matter](https://github.com/ocicl/parse-front-matter/blob/master/README.org)

**ocicl registry names:** `parse-front-matter`

---


## persistent-variables

**System Name:** `persistent-variables`

**Purpose:** A lisp library for easily persisting variables. Ideal for use in scripts where you don't want to hardcode the values, nor deal with configuration files.

**Upstream:** [Project source](https://github.com/WarrenWilkinson/persistent-variables)

**ocicl recipes:** [persistent-variables](https://github.com/ocicl/persistent-variables/blob/master/README.org)

**ocicl registry names:** `persistent-variables`

---


## pp-toml

**System Name:** `pp-toml`

**Purpose:** Paul's Parser for Tom's Own Minimal Language.

**Upstream:** [Project source](https://github.com/pnathan/pp-toml)

**ocicl recipes:** [pp-toml](https://github.com/ocicl/pp-toml/blob/master/README.org)

**ocicl registry names:** `pp-toml`

---


## py-configparser

**System Name:** `py-configparser`

**Purpose:** This package provides the same functionality as the Python configparser module, implemented in pure Common Lisp.

**Upstream:** [Project source](https://github.com/mtstickney/py-configparser)

**ocicl recipes:** [py-configparser](https://github.com/ocicl/py-configparser/blob/master/README.org)

**ocicl registry names:** `py-configparser`

---


## py-configvalidator

**System Name:** `py-configvalidator`

**Purpose:** Configuration validation utilities.

**Upstream:** [Project source](https://github.com/arbscht/py-configvalidator)

**ocicl recipes:** [py-configvalidator](https://github.com/ocicl/py-configvalidator/blob/master/README.org)

---


## tomlet

**System Name:** `tomlet`

**Purpose:** A TOML v1.0.0 parser for Common Lisp.

**Upstream:** [Project source](https://github.com/fukamachi/tomlet)

**ocicl recipes:** [tomlet](https://github.com/ocicl/tomlet/blob/main/README.org)

**ocicl registry names:** `tomlet`

---
