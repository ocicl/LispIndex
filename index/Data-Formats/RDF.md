# Data-Formats: RDF

2 libraries

---

## cl-rdfxml

**System Name:** `cl-rdfxml`

**Purpose:** RDF/XML parser for Common Lisp extracting triples from RDF documents.

**Why Use It:**
- **RDF/XML Parsing**: Parse RDF/XML documents to triples
- **Closure XML Based**: Built on robust Closure XML parser
- **URI Support**: Uses Puri for URI manipulation
- **Triple Extraction**: Simple interface for RDF data extraction
- **Clean Codebase**: Minimal, focused implementation

**Best For:** Semantic web applications, RDF data processing, knowledge graphs, linked data.

**Note:** Builds on Closure XML and Puri. Documentation available at project website.

**ocicl recipes:** [cl-rdfxml](https://github.com/ocicl/cl-rdfxml/blob/master/README.org)

**ocicl registry names:** `cl-rdfxml`

---


## de.setf.wilbur

**System Name:** `wilbur`

**Purpose:** A fork of the Wilbur RDF toolkit with MCL and SBCL support.

**Why Use It:**
- **Wilbur Fork**: A maintenance fork of the Wilbur Semantic Web Toolkit for CLOS
- **Runtime Compatibility**: Updates the February 2010 version to stay compatible with Lisp runtimes, listing MCL 5.2 and SBCL 1.0.36
- **Quicklisp Install**: Loads with `(ql:quickload "wilbur")`

**Best For:** Semantic web and RDF work in CLOS using the Wilbur toolkit.

**Upstream:** [Project source](https://github.com/lisp/de.setf.wilbur)

**ocicl recipes:** [de.setf.wilbur](https://github.com/ocicl/de.setf.wilbur/blob/master/README.org)

**ocicl registry names:** `wilbur`

---
