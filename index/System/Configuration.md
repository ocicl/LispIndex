# System: Configuration

15 libraries

---

## envy

**System Name:** `envy`

**Purpose:** Configuration switcher by environment variable.

**Why Use It:**
- **Environment-Based**: Choose config based on environment variable
- **Multiple Environments**: Development, production, staging, etc.
- **Config Inheritance**: Merge configurations (staging extends production)
- **defconfig Macro**: Simple configuration definition
- **Separation**: Separates configuration from implementation
- **Perl Inspired**: Based on Perl's Config::ENV

**Best For:** Applications needing environment-based configuration management.

**Note:** Set config with environment variable (e.g., APP_ENV=development).

**ocicl recipes:** [envy](https://github.com/ocicl/envy/blob/master/README.org)

**ocicl registry names:** `envy`

---


## file-local-variable

**System Name:** `file-local-variable`

**Purpose:** File-local variable support independent from ASDF.

**Why Use It:**
- **File Variables**: Support for file-local variables (like Emacs)
- **ASDF Independent**: Works without ASDF
- **Dependencies**: Uses iterate, alexandria, trivia
- **LLGPL License**: Liberal licensing
- **Testing**: Includes fiveam test suite

**Best For:** Editor support, file metadata, configuration in source files.

**Note:** Enables Emacs-style file-local variables in Common Lisp.

**ocicl recipes:** [file-local-variable](https://github.com/ocicl/file-local-variable/blob/master/README.org)

**ocicl registry names:** `file-local-variable`

---


## cl-dotenv

**System Name:** `cl-dotenv`

**Purpose:** Load environment variables from .env files into Common Lisp environment.

**Why Use It:**
- **12-Factor Apps**: Implements configuration-in-environment pattern for modern applications
- **Simple API**: Single function call to load .env files with automatic parsing
- **Error Handling**: Restarts for malformed or duplicated entries during parsing

**Best For:** Application configuration management, separating config from code, development environments.

**Note:** MIT License. Tested with SBCL, Allegro, and ECL.

**ocicl recipes:** [cl-dotenv](https://github.com/ocicl/cl-dotenv/blob/master/README.org)

**ocicl registry names:** `cl-dotenv`

---


## cl-env

**System Name:** `cl-env`

**Purpose:** Load environment variables from .env files following 12-factor methodology.

**Why Use It:**
- **Configuration Pattern**: Separate configuration from code per 12-factor app principles
- **Auto-Discovery**: Attempts to load .env from current directory by default
- **Path Flexibility**: Specify custom .env file paths as needed

**Best For:** Application configuration, environment management, deployment flexibility.

**Note:** MIT License.

**ocicl recipes:** [cl-env](https://github.com/ocicl/cl-env/blob/master/README.org)

**ocicl registry names:** `cl-env`

---


## configuration.options

**System Name:** `configuration.options`

**Purpose:** Hierarchical configuration schemata with multiple sources and change handling.

**Why Use It:**
- **Schema-Based Configuration**: Define hierarchical configuration structures
- **Multiple Sources**: Integrate config files, environment variables, and commandline options
- **Extensible Protocol**: Customize option sources and value handling
- **Change Notifications**: Handle configuration value changes dynamically
- **Type Safety**: Schema validation for configuration values

**Best For:** Complex application configuration, multi-source config management, enterprise applications.

**Note:** Comprehensive tutorial and documentation included. Extensible via protocols.

**ocicl recipes:** [configuration.options](https://github.com/ocicl/configuration.options/blob/master/README.org)

**ocicl registry names:** `configuration.options`

---


## dotenv

**System Name:** `dotenv`

**Purpose:** Parse and load dotenv (.env) files.

**Why Use It:**
- **Environment Variables**: Load variables from .env files
- **Multiple Files**: Load multiple dotenv files
- **Variable Access**: Query dotenv and process environment
- **Default Values**: Support for default values
- **Simple API**: Easy-to-use functions

**Best For:** Configuration management, environment variables, 12-factor apps.

**Note:** Standard dotenv file support for Common Lisp applications.

**ocicl recipes:** [dotenv](https://github.com/ocicl/dotenv/blob/master/README.org)

**ocicl registry names:** `dotenv`

---


## chameleon

**System Name:** `chameleon`

**Purpose:** Configuration management with multiple profile support.

**Why Use It:**
- **Profile Management**: Handle multiple configuration profiles
- **Environment Switching**: Easy switching between dev, test, and production configs
- **Simple API**: Straightforward configuration access and modification
- **Minimal Dependencies**: Only requires Alexandria

**Best For:** Managing application configurations across different environments.

**Note:** Licensed under MIT. Author: YUE Daian.

**ocicl recipes:** [chameleon](https://github.com/ocicl/chameleon/blob/master/README.org)

**ocicl registry names:** `chameleon`

---


## defconfig

**System Name:** `defconfig`

**Purpose:** A configuration system for user exposed variables.

**Why Use It:**
- **Configuration Management**: Define and manage user-configurable variables
- **Type Checking**: Validate configuration values
- **Database**: Centralized configuration variable registry
- **Condition System**: Comprehensive error handling for configuration
- **Setv Macro**: Convenient setting syntax with validation

**Best For:** Applications with user-configurable settings and preferences.

**Note:** Licensed under GPLv3. Author: szos.

**ocicl recipes:** [defconfig](https://github.com/ocicl/defconfig/blob/master/README.org)

**ocicl registry names:** `defconfig`

---


## modest-config

**System Name:** `modest-config`

**Purpose:** A modest config file loader library.

**Why Use It:**
- **Configuration Files**: Simple config file loading
- **Minimal Dependencies**: Lightweight implementation
- **Easy to Use**: Straightforward API

**Best For:** Applications needing simple configuration file loading without heavy dependencies.

**ocicl recipes:** [modest-config](https://github.com/ocicl/modest-config/blob/master/README.org)

**ocicl registry names:** `modest-config`

---


## simple-config

**System Name:** `simple-config`

**Purpose:** Loads and parses KEY=VALUE style configuration files.

**Why Use It:**
- **Config Files**: Parse simple configuration files
- **KEY=VALUE Format**: Standard configuration format
- **Easy Integration**: Simple API for loading configs
- **STR Library**: Uses STR for string operations
- **UIOP**: Standard file operations
- **BSD License**: 3-clause BSD

**Best For:** Applications that need simple configuration file parsing without complex formats like YAML or JSON.

**ocicl recipes:** [simple-config](https://github.com/ocicl/simple-config/blob/master/README.org)

**ocicl registry names:** `simple-config`

---


## ubiquitous

**System Name:** `ubiquitous`

**Purpose:** A library providing a universal application configuration mechanism.

**Why Use It:**
- **Configuration Management**: Unified config system
- **Multiple Formats**: Support for various config file formats
- **Persistent Storage**: Save and load configurations
- **Accessor Interface**: Clean API for config access
- **Metadata Support**: Store metadata alongside configuration
- **No Dependencies**: Pure Common Lisp implementation

**Best For:** Applications needing a flexible, format-agnostic configuration system with persistence.

**ocicl recipes:** [ubiquitous](https://github.com/ocicl/ubiquitous/blob/master/README.org)

**Additional ASDF systems:** `ubiquitous-concurrent`

**ocicl registry names:** `ubiquitous`, `ubiquitous-concurrent`

---


## consfigurator

**System Name:** `consfigurator`

**Purpose:** Lisp declarative configuration management system.

**Why Use It:**
- **Declarative Config**: Declarative configuration management in Common Lisp for hosts, services, containers, OS installs and disc images
- **Lisp Image Deployment**: Applies configuration by transparently starting another Lisp image on the target machine
- **POSIX Properties**: A restricted `:POSIX` property language works over just SSH or serial where Lisp cannot be installed
- **Chained Connections**: Connection methods can be chained, e.g. SSH, sudo, start Lisp, then enter a Linux container

**Best For:** Administrators who want declarative host and service configuration with the full power of Common Lisp.

**Upstream:** [Project source](https://github.com/spwhitton/consfigurator)

**ocicl recipes:** [consfigurator](https://github.com/ocicl/consfigurator/blob/master/README.org)

**ocicl registry names:** `consfigurator`

---


## piggyback-parameters

**System Name:** `piggyback-parameters`

**Purpose:** This is a Common Lisp configuration system that supports local file and database based parameter storage.

**Why Use It:**
- **Layered Storage**: Parameter system supporting local file and database parameter storage
- **Read Strategies**: `get-value` accepts a strategy such as `:local-only`, `:file-only` or `:file-first` to choose the source
- **Database Table**: Parameters are stored in a `_OPTIONS_` table with parameter and value columns

**Best For:** Best for applications that keep configuration parameters in a config file backed by a database table.

**Note:** Requires `trivial-pooled-database` to be initialized before reading parameters from the database.

**Upstream:** [Project source](https://gitlab.com/ediethelm/piggyback-parameters)

**ocicl recipes:** [piggyback-parameters](https://github.com/ocicl/piggyback-parameters/blob/master/README.org)

**ocicl registry names:** `piggyback-parameters`

---


## srfi-98

**System Name:** `srfi-98`

**Purpose:** Implements the SRFI 98 interface to environment variables.

**Upstream:** [Project source](https://github.com/g000001/srfi-98)

**ocicl recipes:** [srfi-98](https://github.com/ocicl/srfi-98/blob/master/README.org)

**ocicl registry names:** `srfi-98`

---


## universal-config

**System Name:** `universal-config`

**Purpose:** Common Lisp library to provide a universal configuration layer.

**Upstream:** [Project source](https://github.com/Shinmera/universal-config)

**ocicl recipes:** [universal-config](https://github.com/ocicl/universal-config/blob/master/README.org)

**ocicl registry names:** `universal-config`

---
