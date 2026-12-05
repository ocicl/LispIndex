# Testing: Reporting

2 libraries

---

## cl-junit-xml

**System Name:** `cl-junit-xml`

**Purpose:** Generate JUnit-compatible XML test reports.

**Why Use It:**
- **CI Integration**: Compatible with Jenkins and other CI systems
- **Test Framework Support**: Integrations for lisp-unit2 and lisp-unit
- **Flexible Output**: Write to files, streams, or strings
- **Pretty Printing**: Optional indented XML output

**Best For:** Continuous integration, test reporting, Jenkins integration.

**Note:** Integrates with popular Common Lisp test frameworks.

**ocicl recipes:** [cl-junit-xml](https://github.com/ocicl/cl-junit-xml/blob/master/README.org)

**ocicl registry names:** `cl-junit-xml`

---


## testbild

**System Name:** `testbild`

**Purpose:** Universal test output production and consumption facility.

**Why Use It:**
- **Test Output Interface**: Common interface for unit testing output
- **Formats**: Supports TAP versions 12 and 13 and xUnit style output
- **Framework Integration**: Test frameworks can integrate with it

**Best For:** Test framework authors who want to produce TAP or xUnit output.

**Note:** TAP consumption is only planned; licensed GPLv3+.

**Upstream:** [Project source](https://github.com/outergod/testbild)

**ocicl recipes:** [testbild](https://github.com/ocicl/testbild/blob/master/README.org)

**ocicl registry names:** `testbild`

---
