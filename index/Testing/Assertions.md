# Testing: Assertions

4 libraries

---

## assertion-error

**System Name:** `assertion-error`

**Purpose:** Error pattern library for assertion-based testing libraries.

**Why Use It:**
- **Testing Infrastructure**: Foundation for building assertion libraries
- **Stack Traces**: Integration with dissect for stack trace capture
- **Error Patterns**: Standardized error patterns for assertions
- **Library Building**: For authors creating testing frameworks

**Best For:** Building custom testing and assertion libraries with proper error reporting.

**ocicl recipes:** [assertion-error](https://github.com/ocicl/assertion-error/blob/main/README.org)

**ocicl registry names:** `assertion-error`

---


## fiveam-matchers

**System Name:** `fiveam-matchers`

**Purpose:** Extensible, composable matchers library for FiveAM.

**Why Use It:**
- **Composable**: Combine matchers for complex assertions
- **Readable**: Natural assertion syntax
- **Great Errors**: Descriptive failure messages
- **Custom Matchers**: Easy to extend
- **FiveAM Integration**: Seamless integration with FiveAM
- **Examples**: `has-item`, `starts-with`, `equal-to`

**Best For:** FiveAM tests requiring complex, readable assertions.

**Note:** Makes test assertions more expressive.

**ocicl recipes:** [fiveam-matchers](https://github.com/ocicl/fiveam-matchers/blob/master/README.org)

**ocicl registry names:** `fiveam-matchers`

---


## assert-p

**System Name:** `assert-p`

**Purpose:** Assertion library with predicates for runtime validation.

**Why Use It:**
- **Rich Assertions**: Many predicate-based assertions beyond simple equality
- **Better Errors**: Informative error messages on assertion failure
- **Type Checking**: Assert type constraints at runtime
- **Contract Enforcement**: Pre/post-condition checking

**Best For:** Runtime validation, defensive programming, contract enforcement, debugging.

**Note:** Enhances standard `assert` with predicate-based checking.

**ocicl recipes:** [assert-p](https://github.com/ocicl/assert-p/blob/master/README.org)

---


## cl-hamcrest

**System Name:** `cl-hamcrest`

**Purpose:** Hamcrest-style matchers for testing and assertions.

**Why Use It:**
- **Expressive Tests**: Readable assertion syntax
- **Composable Matchers**: Build complex assertions from simple ones
- **Better Errors**: Clear failure messages

**Best For:** Unit testing, test-driven development, assertion libraries.

**Note:** Port of Hamcrest matcher framework to Common Lisp.

**ocicl recipes:** [cl-hamcrest](https://github.com/ocicl/cl-hamcrest/blob/master/README.org)

**Additional ASDF systems:** `hamcrest`, `hamcrest-docs`, `hamcrest-ci`

---
