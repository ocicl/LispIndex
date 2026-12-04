# Testing: Mocking

5 libraries

---

## cl-mock

**System Name:** `cl-mock`

**Purpose:** Mocking functions for testing.

**Why Use It:**
- **Function Mocking**: Replace regular or generic function implementations
- **Testing**: Integrate with testing frameworks
- **Portable**: Works on ABCL, Allegro CL, SBCL, CCL, CLISP, CMUCL, ECL
- **Flexible**: Mock both regular and generic functions

**Best For:** Unit testing requiring function mocking.

**Note:** AGPL licensed.

**ocicl recipes:** [cl-mock](https://github.com/ocicl/cl-mock/blob/master/README.org)

**ocicl registry names:** `cl-mock`

---


## mockingbird

**System Name:** `mockingbird`

**Purpose:** Stubbing and mocking macros for unit testing.

**Why Use It:**
- **with-stubs**: Lexically stub functions to return constant values
- **with-dynamic-stubs**: Dynamically stub functions for full call chain
- **with-mocks**: Mock functions with nil returns
- **Call Verification**: verify-call-times-for, nth-mock-args-for
- **Method Support**: with-method-stubs for individual methods
- **Tracking**: Saves arguments passed to mocked/stubbed functions

**Best For:** Unit testing, test isolation, behavior verification.

**Note:** Formerly cl-mock. Useful for isolating units under test.

**ocicl recipes:** [mockingbird](https://github.com/ocicl/mockingbird/blob/master/README.org)

**ocicl registry names:** `mockingbird`

---


## bytecurry.mocks

**System Name:** `bytecurry.mocks`

**Purpose:** Small library for using mock functions and methods in unit tests.

**Why Use It:**
- **Framework Agnostic**: Works with any testing framework
- **No Dependencies**: Completely standalone implementation
- **Dynamic Scope Mocking**: WITH-MOCKED-FUNCTIONS provides dynamic function replacement
- **Method Mocking**: WITH-ADDED-METHODS for temporary generic method definitions
- **Scoped Cleanup**: Automatic restoration of original definitions

**Best For:** Unit testing, test isolation, mocking dependencies, behavioral testing.

**Note:** Cannot mock functions in locked packages. Compiler may inline function calls, bypassing mocks.

**ocicl recipes:** [bytecurry.mocks](https://github.com/ocicl/bytecurry.mocks/blob/master/README.org)

**ocicl registry names:** `bytecurry.mocks`

---


## delorean

**System Name:** `delorean`

**Purpose:** Macros for mocking time in tests.

**Why Use It:**
- **Frozen Time**: with-frozen-clock stops time for testing
- **Shifted Time**: with-shifted-clock moves to future/past
- **Scaled Time**: with-scaled-clock speeds up or slows down time
- **Nestable Clocks**: Clock macros can be nested arbitrarily
- **Local-Time Integration**: Works with local-time library

**Best For:** Testing time-dependent code, temporal mocking, unit tests.

**Note:** By cddr. Simple solution for time-based testing scenarios.

**ocicl recipes:** [delorean](https://github.com/ocicl/delorean/blob/master/README.org)

**ocicl registry names:** `delorean`

---


## de-mock-racy

**System Name:** `de-mock-racy`

**Purpose:** Mocking library for unit tests.

**Why Use It:**
- **Mockable Blocks**: Replace code blocks for testing
- **Filter Support**: Control when mocks are applied
- **Generic Dispatch**: Uses generic functions for extensibility
- **Easy Mocking**: Simple API for test doubles

**Best For:** Unit testing, mocking, test doubles, test isolation.

**Note:** Performance overhead via generic functions. See example.lisp for usage.

**ocicl recipes:** [de-mock-racy](https://github.com/ocicl/de-mock-racy/blob/master/README.org)

**ocicl registry names:** `de-mock-racy`

---
