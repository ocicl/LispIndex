# Testing: Frameworks

42 libraries

---

## 1am

**System Name:** `1am`

**Purpose:** A minimal testing framework for Common Lisp.

**Why Use It:**
- **Simplicity**: Extremely lightweight (~60 lines of code) with no dependencies and a simple API consisting of just `test`, `is`, `signals`, `run`, and `*tests*`
- **Multi-threaded Testing**: Designed specifically for large multi-threaded test suites where complex frameworks cause problems
- **Debugging Support**: Test failures always result in a breakpoint with backtrace, making it easy to debug rare or hard-to-reproduce bugs
- **Randomized Testing**: Tests are shuffled on each run to expose bugs hidden by unintentional dependencies between tests
- **Performance**: Negligible overhead that won't hide timing bugs or race conditions; compiles ~8x faster than some alternatives
- **Thread-Safe**: Checks can occur inside threads
- **Reproducibility**: Failed runs store their random state and reuse it on subsequent runs until a successful run occurs

**Best For:** Projects requiring simple, fast, reliable testing especially when dealing with concurrency or hard-to-reproduce bugs.

**ocicl recipes:** [1am](https://github.com/ocicl/1am/blob/master/README.org)

**ocicl registry names:** `1am`

---


## ansi-test-harness

**System Name:** `ansi-test-harness`

**Purpose:** Harness for running Paul Dietz's GCL ANSI test suite.

**Why Use It:**
- **ANSI Compliance**: Test implementation compliance with ANSI Common Lisp specification
- **Implementation Testing**: Test intrinsic and extrinsic implementations of ANSI CL
- **Expected Failures**: Track known failures and regressions
- **Extrinsic Testing**: Test libraries that implement parts of ANSI CL
- **Comprehensive**: Uses the extensive GCL ANSI test suite

**Best For:** Common Lisp implementation testing and libraries implementing ANSI CL features.

**ocicl recipes:** [ansi-test-harness](https://github.com/ocicl/ansi-test-harness/blob/master/README.org)

**ocicl registry names:** `ansi-test-harness`

---


## fiasco

**System Name:** `fiasco`

**Purpose:** Simple and powerful test framework with focus on interactive debugging.

**Why Use It:**
- **Interactive Debugging**: Focus on REPL-driven testing
- **Simple API**: `deftest`, `is` macros
- **Stefil Fork**: Maintained fork of abandoned Stefil
- **Package Definition**: `define-test-package` for easy setup
- **Good Errors**: Clear failure messages
- **Active**: Well-maintained and updated

**Best For:** Test-driven development with interactive debugging.

**Note:** Good alternative to FiveAM for interactive testing.

**ocicl recipes:** [fiasco](https://github.com/ocicl/fiasco/blob/master/README.org)

**ocicl registry names:** `fiasco`

---


## fiveam

**System Name:** `fiveam` (nickname `5am`)

**Purpose:** Common Lisp testing framework.

**Why Use It:**
- **Well-Established**: One of the most popular CL test frameworks
- **Simple**: Easy to learn and use
- **Test Suites**: Organize tests in suites
- **Fixtures**: Test fixture support
- **Comprehensive**: Full-featured testing
- **Widely Used**: Many libraries use it

**Best For:** General-purpose unit testing in Common Lisp.

**Note:** Very popular, standard choice for CL testing.

**ocicl recipes:** [fiveam](https://github.com/ocicl/fiveam/blob/master/README.org)

**ocicl registry names:** `fiveam`

---


## prove

**System Name:** `prove`

**Purpose:** Unit testing framework (originally CL-TEST-MORE).

**Why Use It:**
- **Simple Functions**: Various testing functions
- **ASDF Integration**: Works with ASDF test-op
- **Extensible Reporters**: Multiple output formats
- **Colorized Output**: Color support when available
- **Test Durations**: Reports how long tests take
- **Informative Errors**: Detailed failure messages
- **TAP Output**: Test Anything Protocol support

**Best For:** Unit testing with TAP-style output.

**Note:** Predecessor to Rove.

**ocicl recipes:** [prove](https://github.com/ocicl/prove/blob/master/README.org)

**Additional ASDF systems:** `prove-asdf`

**ocicl registry names:** `prove`, `prove-asdf`

---


## rove

**System Name:** `rove`

**Purpose:** Unit testing framework, successor to Prove.

**Why Use It:**
- **Prove Successor**: Modern replacement for Prove
- **Package-Inferred System**: Supports ASDF package-inferred-system
- **Fewer Dependencies**: Only Trivial-Gray-Streams and UIOP
- **Detailed Failures**: Better failure reporting than Prove
- **Thread-Safe**: Supports concurrent tests
- **Hooks**: Setup/teardown and before/after hooks
- **Binary Available**: Install via Roswell

**Best For:** Modern unit testing with hooks and thread support.

**Note:** BETA quality. Actively maintained successor to Prove.

**ocicl recipes:** [rove](https://github.com/ocicl/rove/blob/master/README.org)

**ocicl registry names:** `rove`

---


## lisp-unit2

**System Name:** `lisp-unit2`

**Purpose:** Modern unit testing framework, major refactor of lisp-unit.

**Why Use It:**
- **Modern Testing**: Improved workflow over lisp-unit 1
- **Recompilation**: Tests recompiled before each run
- **Source Location**: Go-to-definition on test names
- **Contexts/Fixtures**: Powerful context system for setup/teardown
- **Signals**: Comprehensive signaling for test lifecycle
- **TAP Output**: Jenkins-compatible TAP format
- **ASDF Integration**: Works well with asdf:test-system
- **Debugging**: with-failure-debugging for interactive debugging
- **Multiple Assertions**: eql, equal, true, false, error, no-error, etc.

**Best For:** Test-driven development, regression testing, CI/CD pipelines.

**Note:** Tests are functions with source locations. Supports contexts for complex setups.

**ocicl recipes:** [lisp-unit2](https://github.com/ocicl/lisp-unit2/blob/master/README.org)

**ocicl registry names:** `lisp-unit2`

---


## cardiogram

**System Name:** `cardiogram`

**Purpose:** Framework for impromptu testing with test chaining, dependencies, automatic fixes, and custom reporters.

**Why Use It:**
- **Smart Caching**: Tests run once and cache results; re-run with :run keyword
- **Test Chaining**: :before, :after, :around combinations for complex workflows
- **Dependencies**: Specify test dependencies with AND/OR logic
- **Automatic Fixes**: with-fixes macro and f!let for environment restoration
- **Custom Valuations**: Define your own test assertions with custom formatting
- **Flexible Output**: Multiple reporter formats (simple, binary, custom like YAML)

**Best For:** Exploratory testing, TDD workflows, integration tests with complex setup/teardown, or when you need fine-grained control over test execution order.

**Note:** Work in progress. Tests return t/nil for pass/fail enabling programmatic use. *ignore-errors* controls debugger invocation. Supports custom defix macros for cleanup.

**ocicl recipes:** [cardiogram](https://github.com/ocicl/cardiogram/blob/master/README.org)

**ocicl registry names:** `cardiogram`

---


## cl-annot-prove

**System Name:** `cl-annot-prove`

**Purpose:** Annotation syntax test library combining cl-syntax-annot with prove testing framework.

**Why Use It:**
- **Declarative Tests**: Use annotation syntax to mark test functions
- **Prove Integration**: Integrates annotation system with prove test framework
- **File Operations**: Built-in cl-fad support for filesystem testing
- **Type Checking**: Includes trivial-types for type validation in tests

**Best For:** Projects using annotation-based programming style and prove test framework, especially for organizing and marking test functions declaratively.

**Note:** MIT license. Depends on cl-syntax, cl-syntax-annot, prove, and cl-fad. Minimal documentation - see API docs online.

**ocicl recipes:** [cl-annot-prove](https://github.com/ocicl/cl-annot-prove/blob/master/README.org)

**ocicl registry names:** `cl-annot-prove`

---


## cl-confidence

**System Name:** `cl-confidence`

**Purpose:** Simple interactive test framework for Common Lisp.

**Why Use It:**
- **Simplicity**: Minimal bureaucracy and setup
- **Interactive**: Designed for REPL-driven testing
- **Explicit**: Clear functions and explicit decisions
- **No Complications**: Straightforward test definition

**Best For:** Unit testing, interactive development, TDD.

**Note:** MIT license by Melusina.org.

**ocicl recipes:** [cl-confidence](https://github.com/ocicl/cl-confidence/blob/master/README.org)

**Additional ASDF systems:** `org.melusina.confidence`

**ocicl registry names:** `org.melusina.confidence`

---


## clite

**System Name:** `clite`

**Purpose:** Lightweight testing framework for Common Lisp.

**Why Use It:**
- **Minimal**: Simple and lightweight design
- **Fast Setup**: Quick to get started with testing
- **No Dependencies**: Minimal external requirements
- **ISC Licensed**: Permissive open source license

**Best For:** Small projects, quick testing needs, lightweight test suites.

**Note:** ISC licensed. Version 1.0.0.

**ocicl recipes:** [clite](https://github.com/ocicl/clite/blob/master/README.org)

**ocicl registry names:** `clite`

---


## cl-kaputt

**System Name:** `kaputt`

**Purpose:** Simple interactive test framework focused on extensibility and clarity.

**Why Use It:**
- **Simple**: Only three abstractions - testcase, assertion, protocol
- **Clean Backtraces**: No framework artifacts in error backtraces
- **Extensible**: Add problem-specific assertions easily
- **Interactive**: Fits well with REPL-driven development

**Best For:** Interactive testing, extensible test frameworks, clean error reporting.

**Note:** Modern test framework emphasizing simplicity and extensibility.

**ocicl recipes:** [cl-kaputt](https://github.com/ocicl/cl-kaputt/blob/master/README.org)

**ocicl registry names:** `kaputt`

---


## cl-naive-tests

**System Name:** `cl-naive-tests`

**Purpose:** Simple test framework with minimal learning curve.

**Why Use It:**
- **Simple API**: Not based on mainstream frameworks, easier to learn
- **GitLab CI Integration**: Designed to work well with CI/CD pipelines
- **Minimal Dependencies**: Only depends on cl-who
- **Lightweight**: Straightforward testing without complexity
- **HTML Reports**: Generate HTML test reports

**Best For:** Testing applications, CI/CD pipelines, projects needing simple testing.

**Note:** MIT License.

**ocicl recipes:** [cl-naive-tests](https://github.com/ocicl/cl-naive-tests/blob/master/README.org)

**ocicl registry names:** `cl-naive-tests`

---


## clunit

**System Name:** `clunit`

**Purpose:** Feature-rich unit testing framework with hierarchical test suites.

**Why Use It:**
- **Multiple Inheritance**: Organize tests into hierarchies
- **Composable Fixtures**: Suite-level setup and teardown
- **Interactive Testing**: Access test environment during failures
- **Visual Feedback**: Progress indicators during test runs

**Best For:** Unit testing, test-driven development, regression testing.

**Note:** BSD license. Version 0.2.3. Supports TAP output format.

**ocicl recipes:** [clunit](https://github.com/ocicl/clunit/blob/master/README.org)

**ocicl registry names:** `clunit`

---


## clunit2

**System Name:** `clunit2`

**Purpose:** Maintained fork of CLUnit with improvements and bug fixes.

**Why Use It:**
- **Active Maintenance**: Updated version of CLUnit
- **Rich Features**: Multiple inheritance for test suites
- **Flexible Reporting**: Default and TAP output formats
- **Interactive**: Debug failed tests interactively

**Best For:** Modern unit testing, CI/CD integration, test organization.

**Note:** MIT license. Version 0.5.2. Preferred over original CLUnit.

**ocicl recipes:** [clunit2](https://github.com/ocicl/clunit2/blob/master/README.org)

**ocicl registry names:** `clunit2`

---


## gooptest

**System Name:** `gooptest`

**Purpose:** Testing framework for Arduino/AVR embedded systems using simulated hardware.

**Why Use It:**
- **Hardware Simulation**: Test Arduino sketches without physical hardware using simavr emulator
- **Cycle-Accurate Testing**: Control execution at CPU cycle level for precise timing tests
- **Pin State Verification**: Assert and verify pin states (high/low) at specific times
- **Temporal Assertions**: Test timing-dependent behavior with cycle-between for events within time windows
- **Automated Compilation**: Integrates with arduino-cli for automatic sketch compilation
- **Reproducible Tests**: Eliminate hardware flakiness and timing variations in CI/CD

**Best For:** Arduino/AVR firmware testing, embedded systems TDD, hardware-in-the-loop simulation alternatives.

**ocicl recipes:** [gooptest](https://github.com/ocicl/gooptest/blob/master/README.org)

**ocicl registry names:** `gooptest`

---


## lisp-unit

**System Name:** `lisp-unit`

**Purpose:** Common Lisp library that supports unit testing.

**Why Use It:**
- **Unit Testing**: Simple and effective unit testing framework
- **TAP Support**: Test Anything Protocol support for CI integration
- **Floating-point**: Special support for floating-point comparisons
- **Lightweight**: Minimal dependencies, easy to use

**Best For:** Unit testing, test-driven development, quality assurance, regression testing.

**Note:** MIT license.

**ocicl recipes:** [lisp-unit](https://github.com/ocicl/lisp-unit/blob/master/README.org)

**ocicl registry names:** `lisp-unit`

---


## parachute

**System Name:** `parachute`

**Purpose:** An extensible and cross-compatible testing framework.

**Why Use It:**
- **Test Forms**: Provides `true`, `false`, `fail`, `is`, `isnt`, `is-values`, `isnt-values`, `of-type` and `finish` by default
- **Test Dependencies**: `:depends-on` skips a test automatically if its dependency fails, avoiding cascade failures, and supports logical combinations
- **Test Hierarchy**: Tests can be organised with `:parent` into hierarchies and simple suites
- **Extensible**: Described as a simple-to-use and extensible testing framework

**Best For:** Best for Common Lisp projects that want a testing framework with dependency-aware, hierarchical tests.

**Upstream:** [Project source](https://codeberg.org/shinmera/parachute)

**ocicl recipes:** [parachute](https://github.com/ocicl/parachute/blob/master/README.org)

**Additional ASDF systems:** `parachute`

**ocicl registry names:** `parachute`

---


## CheckL

**System Name:** `checkl`

**Purpose:** Dynamic testing framework for Common Lisp.

**Why Use It:**
- **Dynamic Testing**: Provides flexible testing capabilities for Common Lisp code
- **Marshal Integration**: Includes serialization support for test data
- **FiveAM Compatibility**: Optional integration with FiveAM test framework
- **Test Execution**: Built-in test operation support

**Best For:** Creating and running dynamic tests with serialization capabilities.

**Note:** Licensed under LLGPL, BSD.

**ocicl recipes:** [CheckL](https://github.com/ocicl/CheckL/blob/main/README.org)

**ocicl registry names:** `checkl`

---


## Eos

**System Name:** `Eos`

**Purpose:** UNMAINTAINED fork of FiveAM test framework.

**Why Use It:**
- **Test Framework**: Unit testing capabilities for Common Lisp
- **Test Suites**: Organize tests into hierarchical suites
- **Assertion Macros**: Various check macros for testing
- **Note**: This library is deprecated and unmaintained

**Best For:** Legacy projects already using Eos; new projects should use FiveAM.

**Note:** Licensed under MIT. UNMAINTAINED - see README for migration advice.

**ocicl recipes:** [Eos](https://github.com/ocicl/Eos/blob/master/README.org)

**ocicl registry names:** `eos`

---


## hu.dwim.stefil

**System Name:** `hu.dwim.stefil`

**Purpose:** A Simple Test Framework In Lisp.

**Why Use It:**
- **Simple Testing**: Lightweight test framework
- **Fixtures**: Built-in fixture support
- **Assertions**: Rich set of assertion macros
- **Suite Organization**: Hierarchical test organization

**Best For:** Unit testing, test-driven development, test suite organization.

**Note:** Licensed under BSD / Public domain. Part of the hu.dwim library collection.

**ocicl recipes:** [hu.dwim.stefil](https://github.com/ocicl/hu.dwim.stefil/blob/master/README.org)

**ocicl registry names:** `hu.dwim.stefil`

---


## lift

**System Name:** `lift`

**Purpose:** LIsp Framework for Testing.

**Why Use It:**
- **Testing Framework**: SUnit-style testing
- **Test Suites**: Organize tests in suites
- **Reports**: Multiple report formats
- **Random Testing**: Property-based testing support
- **Introspection**: Test introspection capabilities

**Best For:** Unit testing, test-driven development, software quality assurance.

**Note:** Licensed under MIT Style License. Author: Gary Warren King. Version 1.7.1.

**ocicl recipes:** [lift](https://github.com/ocicl/lift/blob/master/README.org)

**ocicl registry names:** `lift`

---


## jingoh

**System Name:** `jingoh`

**Purpose:** DSL to notate specification, rather than test framework.

**Why Use It:**
- **Specification**: Write executable specifications
- **DSL Syntax**: Special syntax for specs
- **Documentation**: Specs serve as documentation
- **Testing**: Run specs as tests
- **Reader Integration**: Named-readtables integration
- **Modular**: Multiple sub-systems (org, tester, examiner, reader)

**Best For:** BDD, specification-driven development, executable documentation.

**Note:** Licensed under MIT. Author: Shinichi Sato. Version 3.0.1. Specification-focused, not just testing.

**ocicl recipes:** [jingoh](https://github.com/ocicl/jingoh/blob/master/README.org)

**ocicl registry names:** `jingoh`

---


## monkeylib-test-framework

**System Name:** `com.gigamonkeys.test-framework`

**Purpose:** Simple unit test framework for Common Lisp.

**Why Use It:**
- **Unit Testing**: Simple test definition and execution
- **Macro Utilities**: Uses com.gigamonkeys.macro-utilities
- **Lightweight**: Minimal dependencies
- **Self-Testing**: Includes its own test suite

**Best For:** Projects preferring Peter Seibel's straightforward testing approach over more complex test frameworks.

**ocicl recipes:** [monkeylib-test-framework](https://github.com/ocicl/monkeylib-test-framework/blob/master/README.org)

**ocicl registry names:** `com.gigamonkeys.test-framework`

---


## test-utils

**System Name:** `test-utils`

**Purpose:** Convenience functions and macros for testing Common Lisp applications via Prove and Quickcheck.

**Why Use It:**
- **Prove Integration**: Works with Prove test framework
- **Quickcheck**: Property-based testing support
- **Convenience Macros**: Simplified test writing
- **Alexandria**: Common utilities
- **Agnostic Lizard**: Additional test utilities
- **MIT License**: Permissive license

**Best For:** Projects using Prove test framework that want convenient macros and property-based testing capabilities.

**ocicl recipes:** [test-utils](https://github.com/ocicl/test-utils/blob/master/README.org)

**ocicl registry names:** `test-utils`

---


## rt

**System Name:** `rt`

**Purpose:** MIT Regression Tester - a framework for writing regression test suites.

**Why Use It:**
- **Classic Testing Framework**: One of the original Common Lisp testing frameworks from MIT
- **Regression Testing**: Specifically designed for regression test suites
- **Simple Framework**: Straightforward approach to test definition and execution
- **Stable API**: Mature, well-tested codebase from 1990
- **MIT License**: Permissive licensing

**Best For:** Projects that need a traditional, simple regression testing framework with a stable, proven API.

**ocicl recipes:** [rt](https://github.com/ocicl/rt/blob/master/README.org)

**ocicl registry names:** `rt`

---


## unit-test

**System Name:** `unit-test`

**Purpose:** Unit-testing framework for Common Lisp.

**Why Use It:**
- **Testing Framework**: Simple unit testing system
- **Lightweight**: Minimal implementation
- **Test Definition**: Easy test definition and execution
- **Portable**: Works across implementations

**Best For:** Projects wanting a minimal, straightforward testing framework without extensive features.

**ocicl recipes:** [unit-test](https://github.com/ocicl/unit-test/blob/master/README.org)

**ocicl registry names:** `unit-test`

---


## cacau

**System Name:** `cacau`

**Purpose:** Test Runner in Common Lisp.

**Why Use It:**
- **Test Runner**: Defines tests with `deftest` and runs them with `run`
- **Return Value**: `run` returns `T` if no tests failed and `NIL` on failures or errors
- **Reporters**: Several reporters, with `:min` as default
- **Hooks**: Supports hooks, including in the root suite, with timeouts
- **Async Tests**: Has support for testing asynchronous code

**Best For:** Writing and running Common Lisp tests with a lightweight runner.

**Upstream:** [Project source](https://github.com/noloop/cacau)

**ocicl recipes:** [cacau](https://github.com/ocicl/cacau/blob/master/README.org)

---


## cl-lustre-tests

**System Name:** `cl-lustre-tests`

**Purpose:** A simple Common Lisp testing framework that focuses on usability and great reporting.

**Why Use It:**
- **CLOS Protocol**: Based on a simple CLOS protocol that is easy to extend
- **Reporting**: Focuses on usability and great reporting, including an HTML report
- **Multiple Implementations**: CI-tested on SBCL, ABCL and ECL

**Best For:** Testing Common Lisp code when you want readable reports.

**Note:** CLISP is unsupported; the HTML report needs Java.

**Upstream:** [Project source](https://github.com/renatoathaydes/cl-lustre-tests)

**ocicl recipes:** [cl-lustre-tests](https://github.com/ocicl/cl-lustre-tests/blob/main/README.org)

**ocicl registry names:** `cl-lustre-tests`

---


## cl-nst

**System Names:** `nst-mop-utils`, `mnst-relay`, `comp-set`, `masdfnst`, `nst`, `asdf-nst`

**Purpose:** Unit testing for Common Lisp.

**Why Use It:**
- **Fixtures**: Supports test fixture data with stateful setup and cleanup
- **Test Groups**: Groups tests together
- **Runtime Interface**: Includes a runtime system for running and inspecting tests
- **ASDF Integration**: Has a manual section on integration with ASDF
- **Sampled Invariants**: Can test invariants against sampled data

**Best For:** Unit testing Common Lisp code with fixtures and grouped tests.

**Upstream:** [Project source](https://github.com/jphmrst/cl-nst)

**ocicl recipes:** [cl-nst](https://github.com/ocicl/cl-nst/blob/master/README.org)

---


## paren-test

**System Name:** `paren-test`

**Purpose:** Parenscript testing framework. Works, but it needs love to be more lovable.

**Upstream:** [Project source](https://github.com/gonzojive/paren-test)

**ocicl recipes:** [paren-test](https://github.com/ocicl/paren-test/blob/master/README.org)

**ocicl registry names:** `paren-test`

---


## protest

**System Name:** `protest`

**Purpose:** PROtocol and TESTcase manager.

**Why Use It:**
- **Protocol Definitions**: `PROTEST/BASE` and `PROTEST/PROTOCOL` define and execute protocols, with protocol classes and condition types
- **Test Cases**: `PROTEST/TEST-CASE` defines test cases
- **Test Library Integration**: Integrates with Parachute through `PROTEST/PARACHUTE` and with 1AM through `PROTEST/1AM`
- **FTYPE Forms**: `PROTEST/FTYPE` produces FTYPE forms from typed lambda lists

**Best For:** Best for defining protocols and protocol-driven test cases in Common Lisp.

**Note:** Web output modules are only planned, not yet implemented.

**Upstream:** [Project source](https://github.com/phoe/protest)

**ocicl recipes:** [protest](https://github.com/ocicl/protest/blob/master/README.org)

**ocicl registry names:** `protest`

---


## scrutiny

**System Name:** `scrutiny`

**Purpose:** Common Lisp Unit Testing.

**Why Use It:**
- **Slime-Friendly Testing**: Unit testing package designed to be Slime-friendly
- **Lisp-Unit Heritage**: Based loosely on lisp-unit
- **Assertions**: Provides `assert-true`, `assert-false` and `assert-error` for checking expressions and signalled conditions
- **Test Definition**: `define-test` defines a test and a 0-ary function of the same name, run with `(run-tests)`

**Best For:** Unit testing Lisp code from a Slime workflow.

**Upstream:** [Project source](https://github.com/jimka2001/scrutiny)

**ocicl recipes:** [scrutiny](https://github.com/ocicl/scrutiny/blob/master/README.org)

**ocicl registry names:** `scrutiny`

---


## should-test

**System Name:** `should-test`

**Purpose:** A minimal yet feature-rich Common Lisp test framework.

**Why Use It:**
- **Minimal Framework**: Minimal yet feature-rich test framework, methodology-agnostic and non-opinionated
- **Test Definition**: Define tests with `deftest` and assertions like `(should be = 1 (some-fn 2))`
- **CI Output**: Pipe test output to upstream systems like CI, with xUnit available and TAP coming soon

**Best For:** Projects wanting a flexible test framework that doesn't impose a testing methodology.

**Note:** At early stages of development per the README.

**Upstream:** [Project source](https://github.com/vseloved/should-test)

**ocicl recipes:** [should-test](https://github.com/ocicl/should-test/blob/master/README.org)

**ocicl registry names:** `should-test`

---


## simplet

**System Name:** `simplet`

**Purpose:** Simple test runner in Common Lisp.

**Why Use It:**
- **Test Runner**: Simple test runner defining suites and tests with `suite` and `test`
- **No Dependencies**: Has no dependencies
- **Portability**: Author believes it works in all implementations but only tested SBCL

**Best For:** Lightweight test suites without external dependencies.

**Upstream:** [Project source](https://github.com/noloop/simplet/archive/refs/tags/v1.2.0.tar.gz)

**ocicl recipes:** [simplet](https://github.com/ocicl/simplet/blob/master/README.org)

**ocicl registry names:** `simplet`

---


## slite

**System Name:** `slite`

**Purpose:** A SLIme-based TEst runner for FiveAM and Parachute Tests.

**Why Use It:**
- **Interactive Runner**: Runs Common Lisp tests from inside Emacs, supporting FiveAM and Parachute
- **Failure Summary**: Shows a table of test results with failed tests listed first
- **Jump To Tests**: Jump to test definitions and view failure details from the results table
- **Rerun With Debugger**: Press `r` to re-run a test with the debugger
- **SLIME and SLY**: Works with both SLIME and SLY

**Best For:** Emacs users doing test-driven development with FiveAM or Parachute.

**Note:** The README describes it as alpha quality, with APIs subject to change.

**Upstream:** [Project source](https://github.com/tdrhq/slite)

**ocicl recipes:** [slite](https://github.com/ocicl/slite/blob/master/README.org)

**ocicl registry names:** `slite`

---


## stefil

**System Name:** `stefil`

**Purpose:** An earlier Common Lisp testing framework in the Stefil family.

**Upstream:** [Project source](https://gitlab.common-lisp.net/stefil/stefil)

**ocicl recipes:** [stefil](https://github.com/ocicl/stefil/blob/master/README.org)

**ocicl registry names:** `stefil`

---


## stefil-

**System Name:** `stefil+`

**Purpose:** A Common Lisp test framework in the Stefil family.

**Why Use It:**
- **Test Timing**: Times tests and warns when they exceed a set elapsed-time threshold
- **Long-Running Tests**: Mark tests `long-running` and include or exclude them via `stefil+:*long-tests*`
- **Suite Pre-Check**: `defsuite` accepts an optional `test-pre-check` function that decides whether to run the suite
- **Retries**: `with-retries` macro retries tests with stochastic failures
- **Batch Mode**: `run-batch` runs a suite non-interactively and returns true only if all tests pass

**Best For:** Stefil users who need timing, long-test filtering and non-interactive batch runs.

**Upstream:** [Project source](https://github.com/GrammaTech/stefil-)

**ocicl recipes:** [stefil-](https://github.com/ocicl/stefil-/blob/master/README.org)

**ocicl registry names:** `stefil_plus`

---


## sunny-side

**System Names:** `sunny-side`, `sunny-side/docs`

**Purpose:** A minimal pure-Lisp Gherkin engine -- parses gherkin .feature files and runs each Scenario as an ordinary FiveAM test.

**Why Use It:**
- **Gherkin Engine**: Minimal pure-Lisp Gherkin engine parsing `.feature` files
- **FiveAM Tests**: Turns each `Scenario` into an ordinary FiveAM test
- **No External Tools**: No Ruby, wire protocol or subprocess involved
- **Executable Spec**: The `.feature` file is both the readable spec and what actually runs
- **Few Dependencies**: Depends only on fiveam and cl-ppcre

**Best For:** Projects that want Gherkin feature files to run directly as FiveAM tests.

**Note:** Not yet published to Quicklisp or Ultralisp.

**Upstream:** [Project source](https://github.com/denzuko/sunny-side)

**ocicl recipes:** [sunny-side](https://github.com/ocicl/sunny-side/blob/main/README.org)

**ocicl registry names:** `sunny-side`, `sunny-side/docs`

---


## tap-unit-test

**System Name:** `tap-unit-test`

**Purpose:** Test Anything Protocol reporting for Chris Riesbeck's excellent and very simple lisp-unit package.

**Why Use It:**
- **Simple Unit Tests**: Simple unit testing in Common Lisp
- **TAP Output**: Reformats lisp-unit reporting for the Test Anything Protocol
- **Based On lisp-unit**: Built on Chris Riesbeck's MIT-licensed lisp-unit package

**Best For:** Lisp projects that want lisp-unit style tests reporting in TAP format.

**Upstream:** [Project source](https://github.com/jhanley634/tap-unit-test)

**ocicl recipes:** [tap-unit-test](https://github.com/ocicl/tap-unit-test/blob/master/README.org)

**ocicl registry names:** `tap-unit-test`

---


## testiere

**System Name:** `testiere`

**Purpose:** TDD-like dev for Common Lisp.

**Upstream:** [Project source](https://cicadas.surf/cgit/colin/testiere)

**ocicl recipes:** [testiere](https://github.com/ocicl/testiere/blob/master/README.org)

**ocicl registry names:** `testiere`

---


## try

**System Name:** `try`

**Purpose:** Try is an extensible test framework with equal support for interactive and non-interactive workflows.

**Why Use It:**
- **Tests As Functions**: Tests are functions that record their checks as events
- **Single Check**: The extensible `is` macro is the one fundamental check
- **Interactive and Batch**: Equal support for interactive and non-interactive workflows
- **Rerun and Replay**: Events customize what to debug, print or rerun
- **Emacs Integration**: Manual covers Emacs setup for working with tests

**Best For:** Best for Common Lisp unit testing that stays close to normal evaluation and works well at the REPL.

**Upstream:** [Project source](https://github.com/melisgl/try)

**ocicl recipes:** [try](https://github.com/ocicl/try/blob/master/README.org)

**ocicl registry names:** `try`

---
