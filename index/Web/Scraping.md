# Web: Scraping

4 libraries

---

## chtml-matcher

**System Name:** `chtml-matcher`

**Purpose:** Lisp-based DSL for extracting information from web pages.

**Why Use It:**
- **Pattern-based Extraction**: Declarative templates for HTML data extraction
- **Loose Matching**: Flexible matching that skips non-matching elements
- **Depth-first Search**: Use < prefix for xpath-like // functionality
- **Regex Support**: Built-in regex matching for string patterns
- **Multiple Matches**: ALL operator collects multiple matching elements
- **Robust to Changes**: Templates survive minor HTML structure changes

**Best For:** Web scraping, data extraction, HTML parsing, automated data mining.

**Note:** Uses closure-html for parsing. Under 1k lines of code. Depends on cl-ppcre and f-underscore.

**ocicl recipes:** [chtml-matcher](https://github.com/ocicl/chtml-matcher/blob/master/README.org)

**ocicl registry names:** `chtml-matcher`

---


## roboter

**System Name:** `roboter`

**Purpose:** A small library for parsing RFC 9309 robots.txt files.

**Upstream:** [Project source](https://codeberg.org/Andrei/roboter)

**ocicl recipes:** [roboter](https://github.com/ocicl/roboter/blob/main/README.org)

**ocicl registry names:** `roboter`

---


## scrapycl

**System Name:** `scrapycl`

**Purpose:** The web scraping framework for writing crawlers in Common Lisp.

**Why Use It:**
- **Scraping Framework**: Web scraping framework for writing crawlers in Common Lisp
- **Fetch And Parse**: Builds on dexador, plump and lquery for fetching and parsing pages

**Best For:** Writing web crawlers in Common Lisp.

**Upstream:** [Project source](https://github.com/40ants/scrapycl)

**ocicl recipes:** [scrapycl](https://github.com/ocicl/scrapycl/blob/master/README.org)

**ocicl registry names:** `scrapycl`

---


## stepster

**System Name:** `stepster`

**Purpose:** Web scraping library.

**Why Use It:**
- **Page Parsing**: Parse a page from a URI and collect elements such as divs or links
- **Filtering**: Collect with `:test` filters, for example by attribute or same domain
- **Extractors**: Functions for URLs, input names, JS sources and forms
- **Downloads**: Download files, pages and all images from a page
- **JSON Lookup**: `ss:jfinder` finds values in JSON by full or partial path

**Best For:** Scraping links, forms and other data from web pages and JSON.

**Upstream:** [Project source](https://github.com/walpurgisnatch/stepster)

**ocicl recipes:** [stepster](https://github.com/ocicl/stepster/blob/master/README.org)

**ocicl registry names:** `stepster`

---
