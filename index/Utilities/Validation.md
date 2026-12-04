# Utilities: Validation

7 libraries

---

## clavier

**System Name:** `clavier`

**Purpose:** General-purpose validation library.

**Why Use It:**
- **Validation**: Validate data with validator classes
- **Funcallable**: Validators are funcallable classes
- **Error Control**: Choose between errors or return values
- **Composable**: Build complex validators

**Best For:** Input validation and data verification.

**ocicl recipes:** [clavier](https://github.com/ocicl/clavier/blob/master/README.org)

**ocicl registry names:** `clavier`

---


## cl-data-format-validation

**System Name:** `data-format-validation`

**Purpose:** Validation and conversion between user and internal data formats.

**Why Use It:**
- **Format validation**: Verify data conforms to expected formats
- **Type conversion**: Convert between string and internal representations
- **Parse utilities**: Number and time parsing with validation

**Best For:** Form validation, API input sanitization, and data interchange layers.

**Note:** GPL v3 license. Version 0.2.0. By Dr. John A.R. Williams. Uses cl-ppcre for pattern matching.

**ocicl recipes:** [cl-data-format-validation](https://github.com/ocicl/cl-data-format-validation/blob/master/README.org)

**ocicl registry names:** `data-format-validation`

---


## data-sift

**System Name:** `data-sift`

**Purpose:** Data filtering and transformation library.

**Why Use It:**
- **Query Language**: DSL for filtering and extracting data
- **Pattern Matching**: Regular expression support via CL-PPCRE
- **Number Parsing**: Parse numbers from strings
- **URI Support**: Handle URI data via PURI
- **Flexible Extraction**: Extract structured data from various sources

**Best For:** Data extraction and transformation tasks.

**Note:** Licensed under Lisp-LGPL. Author: Moskvitin Andrey.

**ocicl recipes:** [data-sift](https://github.com/ocicl/data-sift/blob/master/README.org)

**ocicl registry names:** `data-sift`

---


## quid-pro-quo

**System Name:** `quid-pro-quo`

**Purpose:** A contract programming library for Common Lisp in the style of Eiffel's Design by Contract.

**Why Use It:**
- **Design By Contract**: Contract programming for Common Lisp in the style of Eiffel
- **CLOS Contracts**: Pre- and postconditions and invariants are specified by qualified methods of type `contract`
- **Standard Combinations**: The usual before, after and around method combinations are available for contract methods

**Best For:** CLOS-based code that wants Eiffel-style preconditions, postconditions and invariants.

**Note:** Does not work on ECL or Corman per its implementation support list; LispWorks currently fails tests.

**Upstream:** [Project source](https://github.com/sellout/quid-pro-quo)

**ocicl recipes:** [quid-pro-quo](https://github.com/ocicl/quid-pro-quo/blob/main/README.org)

**ocicl registry names:** `quid-pro-quo`

---


## Ratify

**System Name:** `ratify`

**Purpose:** A collection of Common Lisp utilities to ratify, validate and parse inputs.

**Upstream:** [Project source](https://codeberg.org/shinmera/ratify)

**ocicl recipes:** [Ratify](https://github.com/ocicl/Ratify/blob/master/README.org)

**ocicl registry names:** `ratify`

---


## safety-params

**System Name:** `safety-params`

**Purpose:** Validates parameter values.

**Why Use It:**
- **Value Checking**: Library for checking values
- **Two Macros**: Provides `sanitize` and `validate` macros
- **Conversions**: Since v0.3.0, value conversions are supported after validation, such as string input to an integer

**Best For:** Validating and converting request-style parameters.

**Note:** Formerly called Sanitized-Params; its APIs were revised in v0.3.0.

**Upstream:** [Project source](https://github.com/fukamachi/safety-params)

**ocicl recipes:** [safety-params](https://github.com/ocicl/safety-params/blob/master/README.org)

**ocicl registry names:** `safety-params`

---


## validate-list

**System Name:** `validate-list`

**Purpose:** Check if a list fulfills a specified template.

**Why Use It:**
- **Template Validation**: Validates the contents of a list against a template of keyword descriptions
- **Untrusted Data**: Aimed at checking parsed JSON from untrusted sources
- **Compile Templates**: `compile-template` turns constant templates into compiled functions
- **Failure Details**: `failed-to-validate` condition reports where validation failed
- **Test Integration**: `(asdf:test-system :validate-list)` runs the tests

**Best For:** Best for checking the shape of lists parsed from external input.

**Note:** The README says template structure is not checked before validation, for speed.

**Upstream:** [Project source](https://github.com/K1D77A/validate-list)

**ocicl recipes:** [validate-list](https://github.com/ocicl/validate-list/blob/master/README.org)

**ocicl registry names:** `validate-list`

---
