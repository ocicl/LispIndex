# Testing: Browser-Automation

2 libraries

---

## cl-webdriver-client

**System Name:** `webdriver-client`

**Purpose:** Client library for W3C WebDriver (browser automation).

**Why Use It:**
- **Browser Automation**: Control web browsers programmatically
- **W3C Spec**: Follows W3C WebDriver specification
- **DOM Manipulation**: Find and interact with page elements
- **Testing**: Write automated browser tests
- **Multiple Browsers**: Works with any WebDriver-compatible browser

**Best For:** Automated web testing and browser automation.

**Note:** Fork of CL Selenium WebDriver.

**ocicl recipes:** [cl-webdriver-client](https://github.com/ocicl/cl-webdriver-client/blob/master/README.org)

**Additional ASDF systems:** `cl-webdriver-client`

**ocicl registry names:** `cl-webdriver-client`

---


## cl-selenium-webdriver

**System Name:** `cl-selenium`

**Purpose:** Common Lisp binding to Selenium 2.0 WebDriver.

**Why Use It:**
- **Browser Automation**: Control web browsers programmatically
- **WebDriver Protocol**: Full Selenium 2.0 WebDriver support
- **Interactive Sessions**: REPL-driven browser control
- **Utility Helpers**: Simplified API with send-keys, click, wait-for functions
- **Testing Support**: Web application testing and scraping
- **Multiple Browsers**: Support for Chrome, Firefox, and other browsers

**Best For:** Web scraping, browser automation, web application testing, QA workflows.

**Note:** MIT License. Requires selenium-server-standalone to be running.

**ocicl recipes:** [cl-selenium-webdriver](https://github.com/ocicl/cl-selenium-webdriver/blob/master/README.org), [cl-selenium](https://github.com/ocicl/cl-selenium/blob/master/README.org)

**Additional ASDF systems:** `selenium`

**ocicl registry names:** `cl-selenium`, `selenium`

---
