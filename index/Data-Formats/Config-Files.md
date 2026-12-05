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

**Why Use It:**
- **Configurable Keys**: Convert keys to keywords, strings, symbols or via a custom function
- **Arbitrary Names**: Supports arbitrary section and key names
- **Output Formats**: Returns an alist by default or a hash table with `:format :hash-table`
- **Safe Defaults**: Aims for defaults that do not break anything

**Best For:** Reading .ini and .conf files such as `.gitconfig` when you need control over key and output formats.

**Upstream:** [Project source](https://codeberg.org/aartaka/cl-inix)

**ocicl recipes:** [cl-inix](https://github.com/ocicl/cl-inix/blob/master/README.org)

**ocicl registry names:** `cl-inix`

---


## cl-rcfiles

**System Name:** `cl-rcfiles`

**Purpose:** Runtime configuration files support for Common Lisp.

**Why Use It:**
- **Per-System Init Files**: Loads `system.lisp` rc files automatically after ASDF loads a system
- **Pre and Post**: Separate directories for pre-loading and post-loading initialization
- **Configurable Location**: Change directories through `*directory*`, `*pre-directory*` and `*post-directory*`

**Best For:** Adding per-system customizations without cluttering a global init file.

**Upstream:** [Project source](https://github.com/didierverna/cl-rcfiles)

**ocicl recipes:** [cl-rcfiles](https://github.com/ocicl/cl-rcfiles/blob/master/README.org)

---


## clop

**System Name:** `clop`

**Purpose:** Common Lisp tOml Parser.

**Why Use It:**
- **TOML 1.0**: Strictly follows the TOML 1.0 specification and passes all 296 tests in BurntSushi/toml-test
- **Single Entry Point**: `clop:parse` decodes TOML text
- **Output Styles**: Optional `style` argument controls output, with alists as the default and a `:jsown` style also available
- **ESRAP Based**: Implemented using the ESRAP parsing library

**Best For:** Reading TOML configuration files into Lisp data.

**Note:** Parser (decoder) only.

**Upstream:** [Project source](https://github.com/sheepduke/clop)

**ocicl recipes:** [clop](https://github.com/ocicl/clop/blob/master/README.org)

**ocicl registry names:** `clop`

---


## parse-front-matter

**System Name:** `parse-front-matter`

**Purpose:** A Jekyll-style front matter parser.

**Why Use It:**
- **Front Matter Parser**: Parses front matter, as used by Jekyll, from the start of a text
- **Simple Result**: `parse` returns the front matter string and the remaining text as two values

**Best For:** Best for static site or document tools that need to split front matter from content.

**Upstream:** [Project source](https://github.com/eudoxia0/parse-front-matter)

**ocicl recipes:** [parse-front-matter](https://github.com/ocicl/parse-front-matter/blob/master/README.org)

**ocicl registry names:** `parse-front-matter`

---


## persistent-variables

**System Name:** `persistent-variables`

**Purpose:** A lisp library for easily persisting variables. Ideal for use in scripts where you don't want to hardcode the values, nor deal with configuration files.

**Why Use It:**
- **Serializable Variables**: Variables defined with `defpvar` can be saved and loaded from streams with `p-save` and `p-load`
- **Variable Sets**: Group variables into sets that are saved and loaded independently
- **Late Binding**: Loaded values are cached until the variable is defined, so values can be loaded before your code
- **Error Restarts**: Serialization and deserialization problems signal errors with restarts

**Best For:** Best for keeping values such as configuration or credentials out of source files and restoring them at startup.

**Upstream:** [Project source](https://github.com/WarrenWilkinson/persistent-variables)

**ocicl recipes:** [persistent-variables](https://github.com/ocicl/persistent-variables/blob/master/README.org)

**ocicl registry names:** `persistent-variables`

---


## pp-toml

**System Name:** `pp-toml`

**Purpose:** Paul's Parser for Tom's Own Minimal Language.

**Why Use It:**
- **TOML Parser**: Common Lisp parser for TOML, supporting the v0.1.0 spec
- **Lenient Arrays**: Does not enforce array homogeneity
- **Lisp Numbers**: Treats floats and integers uniformly as numbers and lets your Lisp handle them

**Best For:** Best for reading simple TOML v0.1.0 configuration files.

**Note:** Needs to be brought up to the 1.0.0 spec; quote and comment escaping issues and Unicode support are known caveats.

**Upstream:** [Project source](https://github.com/pnathan/pp-toml)

**ocicl recipes:** [pp-toml](https://github.com/ocicl/pp-toml/blob/master/README.org)

**ocicl registry names:** `pp-toml`

---


## py-configparser

**System Name:** `py-configparser`

**Purpose:** This package provides the same functionality as the Python configparser module, implemented in pure Common Lisp.

**Why Use It:**
- **Python Port**: Same functionality as the Python `configparser` module, in pure Common Lisp
- **Config Objects**: Separates the parser from in-memory storage, using `config` objects created with `make-config`
- **Read And Write**: `read-stream`, `read-files` and `write-stream` map to Python's `readfp`, `read` and `write`
- **API Mapping**: Provides functions like `get-option` with `:type`, `add-section` and `has-option-p`

**Best For:** Best for reading and writing INI-style configuration files in Common Lisp.

**Upstream:** [Project source](https://github.com/mtstickney/py-configparser)

**ocicl recipes:** [py-configparser](https://github.com/ocicl/py-configparser/blob/master/README.org)

**ocicl registry names:** `py-configparser`

---


## py-configvalidator

**System Name:** `py-configvalidator`

**Purpose:** Configuration validation utilities.

**Why Use It:**
- **Config Validation**: Adds validation for configs read with py-configparser
- **Declarative Templates**: Uses an INI-style template format to specify basic types and constraints
- **Rich Conditions**: Exposes Common Lisp conditions that describe validation failures

**Best For:** Best for applications that read INI-style config files and want validation separate from application code.

**Upstream:** [Project source](https://github.com/arbscht/py-configvalidator)

**ocicl recipes:** [py-configvalidator](https://github.com/ocicl/py-configvalidator/blob/master/README.org)

---


## tomlet

**System Name:** `tomlet`

**Purpose:** A TOML v1.0.0 parser for Common Lisp.

**Why Use It:**
- **TOML Parser**: TOML v1.0.0 parser for Common Lisp
- **Test Suite**: Passes all 734 official test suite tests
- **Minimal Dependencies**: Only depends on cl-ppcre for number validation
- **JSON-Compatible Output**: Parses into hash-tables and vectors
- **String Or File**: `parse` takes a string and `parse-file` a file

**Best For:** Reading TOML configuration files into Lisp data.

**Upstream:** [Project source](https://github.com/fukamachi/tomlet)

**ocicl recipes:** [tomlet](https://github.com/ocicl/tomlet/blob/main/README.org)

**ocicl registry names:** `tomlet`

---
