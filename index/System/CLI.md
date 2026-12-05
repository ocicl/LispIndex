# System: CLI

25 libraries

---

## adopt

**System Name:** `adopt`

**Purpose:** Command-line argument parsing library with automatic help generation.

**Why Use It:**
- **Simple API**: Easy to use command-line option definition
- **Automatic Help**: Generates help text automatically from option definitions
- **Validation**: Built-in validation and error handling
- **POSIX-style**: Standard POSIX-style short and long options
- **Subcommands**: Support for git-style subcommands

**Best For:** Command-line tools requiring argument parsing with professional help output.

**ocicl recipes:** [adopt](https://github.com/ocicl/adopt/blob/master/README.org)

**ocicl registry names:** `adopt`

---


## apply-argv

**System Name:** `apply-argv`

**Purpose:** Simple command-line argument parsing.

**Why Use It:**
- **Minimal**: Very simple command-line argument handling
- **Quick Start**: Get command-line arguments into your program quickly
- **Lightweight**: No heavy dependencies

**Best For:** Simple scripts and tools with basic argument parsing needs.

**ocicl recipes:** [apply-argv](https://github.com/ocicl/apply-argv/blob/master/README.org)

**ocicl registry names:** `apply-argv`

---


## cl-argparse

**System Name:** `cl-argparse`

**Purpose:** Command-line argument parser inspired by Python's argparse.

**Why Use It:**
- **Python-style API**: Familiar API for Python users
- **No Dependencies**: Pure Common Lisp
- **Flags and Options**: Support for both flags and options with values
- **Sub-parsers**: Create command-line tools with subcommands
- **Help Generation**: Automatic help message generation
- **Short and Long Forms**: Both `-f` and `--flag` style options

**Best For:** Command-line tools requiring Python argparse-style argument parsing.

**ocicl recipes:** [cl-argparse](https://github.com/ocicl/cl-argparse/blob/master/README.org)

**ocicl registry names:** `cl-argparse`

---


## command-line-arguments

**System Name:** `command-line-arguments`

**Purpose:** Library for parsing command-line arguments.

**Why Use It:**
- **CLI Parsing**: Parse command-line arguments
- **Spec-Based**: Define argument specification
- **Multiple Formats**: Boolean flags, string arguments, etc.
- **Help Generation**: Auto-generate help messages
- **ASDF Integration**: Works with asdf:program-op
- **cl-launch Compatible**: Integrates with cl-launch

**Best For:** Building command-line applications with argument parsing.

**ocicl recipes:** [command-line-arguments](https://github.com/ocicl/command-line-arguments/blob/master/README.org)

**ocicl registry names:** `command-line-arguments`

---


## getopt

**System Name:** `getopt`

**Purpose:** Command-line argument parsing with GNU getopt_long compatible syntax.

**Why Use It:**
- **GNU Compatible**: Similar to GNU getopt_long
- **Long Options**: Support for --option style arguments
- **Testing**: Includes automated test suite (ptester)
- **Portable**: Standard Common Lisp
- **Simple**: Easy argument parsing

**Best For:** CLI applications, command-line tools, scripts.

**Note:** Created by Kevin Rosenberg. Available at kpe.io/files/getopt/.

**ocicl recipes:** [getopt](https://github.com/ocicl/getopt/blob/master/README.org)

**ocicl registry names:** `getopt`

---


## cl-cli

**System Name:** `cl-cli`

**Purpose:** Simple, modern command-line argument parser supporting sub-commands and options.

**Why Use It:**
- **Modern CLI Design**: Full support for program options, sub-commands, sub-command options, and remaining arguments
- **Declarative Options**: Define options similar to defparameter/defvar with automatic binding
- **Sub-Command System**: defcommand macro for defining hierarchical command structures
- **Flexible Arguments**: Switches (no arguments) and parameterized options with multiple arguments
- **Environment Binding**: with-environment macro for clean variable scope management
- **Help Generation**: Built-in help function with prog-name, version, prolog, and epilog support

**Best For:** CLI tools with sub-commands (like git/docker), system administration utilities, build tools, command-line applications requiring structured argument parsing, and projects needing git-style interfaces.

**Note:** WTFPL licensed by Sébastien Gross. Simple API with parse-cli, with-environment, run-command, and help functions. Supports type conversion for options. Returns multiple values suitable for progv binding.

**ocicl recipes:** [cl-cli](https://github.com/ocicl/cl-cli/blob/master/README.org)

**ocicl registry names:** `cl-cli`

---


## cl-cli-parser

**System Name:** `cli-parser`

**Purpose:** Command-line argument parser supporting getopt-style options.

**Why Use It:**
- **Familiar**: Parses options in the same form as getopt
- **Lightweight**: Simple focused functionality
- **Standard**: Follows common CLI argument conventions

**Best For:** Command-line tools requiring argument parsing, flag handling, and option validation.

**Note:** Copyright 2005 Denis Bueno. Version 0.1.

**ocicl recipes:** [cl-cli-parser](https://github.com/ocicl/cl-cli-parser/blob/master/README.org)

**ocicl registry names:** `cli-parser`

---


## cl-getopt

**System Name:** `cl-getopt`

**Purpose:** CFFI wrapper to libc getopt_long function.

**Why Use It:**
- **Command Line**: Parse command-line options like C programs
- **Standard Interface**: Compatible with GNU getopt_long
- **POSIX Compliant**: Standard option parsing semantics

**Best For:** Command-line tools, script argument parsing, POSIX-style interfaces.

**Note:** Public Domain by Gary Hollis.

**ocicl recipes:** [cl-getopt](https://github.com/ocicl/cl-getopt/blob/master/README.org)

**ocicl registry names:** `cl-getopt`

---


## CLIFF

**System Name:** `CLIFF`

**Purpose:** Command Line Interface Framework for Functions with open-world configuration.

**Why Use It:**
- **Config Tower**: Merges config files, env vars, and CLI args
- **12-Factor**: Built-in support for config best practices
- **Subcommands**: Native subcommand and alias support
- **Minimal Code**: Hook functions to I/O, CLIFF handles rest

**Best For:** CLI applications, command-line tools, 12-factor apps.

**Note:** Uses NRDL (JSON superset) for config. Supports Roswell integration.

**ocicl recipes:** [CLIFF](https://github.com/ocicl/CLIFF/blob/master/README.org)

**Additional ASDF systems:** `com.djhaskin.cliff`

**ocicl registry names:** `com.djhaskin.cliff`

---


## clingon

**System Name:** `clingon`

**Purpose:** Feature-rich command-line options parser with subcommands and completions.

**Why Use It:**
- **Subcommands**: Native hierarchical command support
- **Shell Completions**: Bash and Zsh completion generation
- **Rich Options**: String, integer, boolean, enum, list, counter types
- **Environment Init**: Initialize options from env variables
- **Auto Help**: Automatic help and version flags

**Best For:** CLI applications, command-line tools, complex CLI interfaces.

**Note:** BSD 2-Clause license. Extensible with custom option types.

**ocicl recipes:** [clingon](https://github.com/ocicl/clingon/blob/master/README.org)

**ocicl registry names:** `clingon`

---


## cl-just-getopt-parser

**System Name:** `just-getopt-parser`

**Purpose:** Unix getopt-style command-line argument parser for Common Lisp.

**Why Use It:**
- **Getopt Compatible**: Standard Unix option parsing
- **Short and Long Options**: Support for -o and --option formats
- **Optional Arguments**: Handle required and optional option arguments
- **Error Handling**: Conditions for ambiguous, unknown, missing arguments

**Best For:** Command-line applications, option parsing, Unix-style CLIs.

**Note:** CC0 public domain. Pure parser with no additional framework.

**ocicl recipes:** [cl-just-getopt-parser](https://github.com/ocicl/cl-just-getopt-parser/blob/master/README.org)

**ocicl registry names:** `just-getopt-parser`

---


## clon

**System Name:** `clon`

**Purpose:** Library for command-line options management in Common Lisp applications.

**Why Use It:**
- **Centralized Options**: Single point for command-line option specification
- **Automatic Help**: Generate help strings automatically with theming support
- **Flexible Retrieval**: Global or on-demand option value access
- **Extensible**: Define custom option types
- **User-Friendly**: Uniform syntax, abbreviation completion, short/long forms
- **Environment Integration**: Support for defaults, fallbacks, environment variables

**Best For:** Standalone applications, command-line tools, system utilities.

**Note:** LRDE License. Feature-complete command-line parsing solution.

**ocicl recipes:** [clon](https://github.com/ocicl/clon/blob/master/README.org)

**Additional ASDF systems:** `net.didierverna.clon`, `net.didierverna.clon.core`

**ocicl registry names:** `net.didierverna.clon.core`

---


## lisp-gflags

**System Name:** `com.google.flag`

**Purpose:** Unix command line flag parsing.

**Why Use It:**
- **Google-style Flags**: Implementation of Google's gflags library for Lisp
- **Command-line Parsing**: Clean API for defining and parsing command-line arguments
- **Type-safe**: Strong typing for flag values
- **Well-tested**: Battle-tested design from Google's C++ library

**Best For:** Command-line applications, CLI tools, flag-based configuration.

**Note:** New BSD license.

**ocicl recipes:** [lisp-gflags](https://github.com/ocicl/lisp-gflags/blob/master/README.org)

**ocicl registry names:** `com.google.flag`

---


## net.didierverna.clon

**System Name:** `net.didierverna.clon`

**Purpose:** Command-Line Options Nuker - comprehensive command-line options management library.

**Why Use It:**
- **Powerful Option System**: Support for flags, switches, valued options, environment variables
- **Automatic Help**: Generate formatted help strings with ISO6429 terminal coloring
- **Option Completion**: Automatic completion of abbreviated option names
- **Extensible**: Define custom option types

**Best For:** Standalone applications, command-line tools, CLI utilities.

**Note:** BSD licensed by Didier Verna. CLON = "The Command-Line Options Nuker". Full name highlights its comprehensive approach.

**ocicl recipes:** [cl-clon](https://github.com/ocicl/cl-clon/blob/master/README.org)

**ocicl registry names:** `net.didierverna.clon`

---


## net.didierverna.clon.setup

**System Name:** `net.didierverna.clon.setup`

**Purpose:** Preload setup library for Clon configuration parameters.

**Why Use It:**
- **Configuration Support**: Preload configuration and meta-utilities
- **Build Configuration**: Setup parameters before loading main Clon system
- **Version Management**: Centralized version information

**Best For:** Clon library setup, build configuration, preload customization.

**Note:** BSD licensed by Didier Verna. Required by the main net.didierverna.clon system.

---


## unix-options

**System Name:** `unix-options`

**Purpose:** Easy to use command line option parser.

**Why Use It:**
- **Option Parsing**: Unix-style command line parsing
- **Short and Long Options**: Support for -x and --option formats
- **Simple API**: Easy to use interface
- **Argument Handling**: Handle option arguments naturally
- **Portable**: Works across implementations
- **LLGPL License**: Free software licensing

**Best For:** Command-line applications needing standard Unix-style option parsing.

**ocicl recipes:** [unix-options](https://github.com/ocicl/unix-options/blob/master/README.org)

**ocicl registry names:** `unix-options`

---


## whereiseveryone.command-line-args

**System Name:** `whereiseveryone.command-line-args`

**Purpose:** Automatically create a command-line-argument parser for a given Common Lisp function definition.

**Why Use It:**
- **Automatic Parser**: Generate parser from function definition
- **Defun Wrapper**: command macro wraps defun
- **Options Support**: Command-line options, positional, variadic args
- **Help Generation**: Automatic help message creation
- **Non-Intrusive**: Minimal boilerplate
- **Trivia Integration**: Pattern matching support
- **AGPL v3 License**: Strong copyleft licensing

**Best For:** Command-line applications wanting automatic argument parsing derived from function signatures.

**ocicl recipes:** [whereiseveryone.command-line-args](https://github.com/ocicl/whereiseveryone.command-line-args/blob/master/README.org)

**ocicl registry names:** `whereiseveryone.command-line-args`

---


## adopt-subcommands

**System Name:** `adopt-subcommands`

**Purpose:** An extension of the Adopt CLI options parser library that adds support for nested subcommands.

**Why Use It:**
- **Nested Subcommands**: Extends Adopt to support arbitrarily nested subcommands
- **Folders and Terminals**: Folders contain other folders and terminals; terminals have a function called on dispatch
- **Per-level Options**: Both folders and terminals can have options of their own
- **Folder Hooks**: A folder may have a function run before further argument processing, e.g. to bind dynamic variables

**Best For:** Command line programs built with Adopt that need git-style subcommands.

**Note:** Not all Adopt features are supported yet, such as man pages for subcommands.

**Upstream:** [Project source](https://gitlab.com/daewok/adopt-subcommands)

**ocicl recipes:** [adopt-subcommands](https://github.com/ocicl/adopt-subcommands/blob/master/README.org)

**ocicl registry names:** `adopt-subcommands`

---


## asdf-cli

**System Name:** `asdf-cli`

**Purpose:** Command Line Interface for ASDF Common Lisp build system.

**Upstream:** [Project source](https://git.sr.ht/~charje/asdf-cli)

**ocicl recipes:** [asdf-cli](https://github.com/ocicl/asdf-cli/blob/master/README.org)

---


## cl-launch

**System Name:** `cl-launch`

**Purpose:** A portable command-line launcher for Common Lisp programs.

**Upstream:** [Project source](https://common-lisp.net/project/xcvb/cl-launch/cl-launch.tar.gz)

**ocicl recipes:** [cl-launch](https://github.com/ocicl/cl-launch/blob/master/README.org)

---


## cleopter

**System Name:** `cleopter`

**Purpose:** A minimalist command-line parser for Common Lisp.

**Why Use It:**
- **Declarative Options**: Command-line options are defined with a simple declarative syntax
- **Generated Help**: The same specification is used to parse arguments and generate `--help`
- **Zero Dependencies**: No dependencies, even for the test suite
- **Wide Testing**: Tested on SBCL, CCL, ECL, ABCL, CLISP and Clasp

**Best For:** Programs that want a minimalist, portable command-line parser built from a declarative option spec.

**Upstream:** [Project source](https://github.com/aadcg/cleopter)

**ocicl recipes:** [cleopter](https://github.com/ocicl/cleopter/blob/master/README.org)

**ocicl registry names:** `cleopter`

---


## defmain

**System Name:** `defmain`

**Purpose:** A helper to simplify command line arguments usage in Common Lisp.

**Why Use It:**
- **Clon Wrapper**: A wrapper around net.didierverna.clon that makes command line parsing easier
- **Simple Cases**: Aims to cover about 80% of cases where Clon is too complicated
- **defmain Macro**: Command line programs are declared with the `defmain` macro

**Best For:** Writing small command-line programs without learning all of Clon.

**Upstream:** [Project source](https://github.com/40ants/defmain)

**ocicl recipes:** [defmain](https://github.com/ocicl/defmain/blob/master/README.org)

---


## deploy-command-line

**System Name:** `deploy-command-line`

**Purpose:** Command line option interface for Deploy deployment system.

**Upstream:** [Project source](https://codeberg.org/shinmera/deploy-command-line)

**ocicl recipes:** [deploy-command-line](https://github.com/ocicl/deploy-command-line/blob/master/README.org)

---


## unix-opts

**System Name:** `unix-opts`

**Purpose:** Unix-style command line options parser.

**Why Use It:**
- **Define Once**: Command line options are defined once and used for parsing and help text
- **Free Help**: `--help` output is generated from the definitions
- **No Dependencies**: Depends on nothing else
- **Restart Control**: Parser behavior is controlled through Common Lisp restarts
- **Portable**: Works across implementations

**Best For:** Best for command-line programs that want a minimal argparse-style option parser.

**Upstream:** [Project source](https://github.com/libre-man/unix-opts)

**ocicl recipes:** [unix-opts](https://github.com/ocicl/unix-opts/blob/main/README.org)

**ocicl registry names:** `unix-opts`

---


## utility-arguments

**System Name:** `utility-arguments`

**Purpose:** Common Lisp utility to handle command-line arguments.

**Why Use It:**
- **POSIX and GNU Syntax**: Follows POSIX and GNU argument conventions
- **Usage Selection**: Automatically selects a suitable usage for operands and options
- **Flexible Parsing**: Tolerates spaces in option specifications and options after operands
- **Lambda Lists**: Operands and options bound by a usage are described with lambda lists

**Best For:** Best for command-line programs with several distinct usages that follow POSIX or GNU conventions.

**Note:** It does not auto-generate documentation for operands, options or usages.

**Upstream:** [Project source](https://gitlab.com/fau/utility-arguments)

**ocicl recipes:** [utility-arguments](https://github.com/ocicl/utility-arguments/blob/master/README.org)

**ocicl registry names:** `utility-arguments`

---
