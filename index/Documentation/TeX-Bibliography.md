# Documentation: TeX-Bibliography

3 libraries

---

## cl-bibtex

**System Name:** `cl-bibtex`

**Purpose:** Compatible reimplementation of BibTeX for formatting bibliographies using Common Lisp instead of stack language.

**Why Use It:**
- **BibTeX Replacement**: Full reimplementation allowing use of existing .bst style files
- **Lisp-Based Styling**: Write bibliography styles in Common Lisp instead of BibTeX's stack language (BAFLL)
- **BST Compiler**: Transforms BibTeX style files into readable Common Lisp programs for customization
- **Format Flexibility**: Read .bib databases, parse .aux files, and write formatted .bbl output
- **Built-in Functions**: Complete implementation of BibTeX's name parsing, formatting, and other built-ins
- **Type Analysis**: Compiler uses type analysis to generate efficient, comprehensible Lisp code

**Best For:** Academic publishing systems, citation management tools, automated bibliography generation, customizing bibliography formats beyond BibTeX limitations, and integrating bibliography processing into Lisp-based document systems.

**Note:** Licensed under LGPL 2.1+. Development on GitHub. Requires kpathsea for file location. Some CLISP compatibility issues with pprint-dispatch and logical blocks. Compatible with SBCL 0.7.9+.

**ocicl recipes:** [cl-bibtex](https://github.com/ocicl/cl-bibtex/blob/master/README.org)

**Additional ASDF systems:** `bibtex`

**ocicl registry names:** `bibtex`

---


## latex-table

**System Name:** `latex-table`

**Purpose:** Write vectors and matrices as LaTeX tables.

**Why Use It:**
- **Vector Tables**: Output vectors as horizontal or vertical LaTeX tables
- **Matrix Tables**: Generate LaTeX tables from matrices
- **Alignment**: Uses dcolumn package for decimal alignment
- **Formatting**: Control significant digits and table lines
- **Positioning**: Specify horizontal/vertical lines with position-type pairs

**Best For:** Scientific writing, LaTeX document generation, data presentation.

**Note:** ABANDONED - no longer maintained. Uses dcolumn LaTeX package.

**ocicl recipes:** [latex-table](https://github.com/ocicl/latex-table/blob/master/README.org)

**ocicl registry names:** `latex-table`

---


## texp

**System Name:** `texp`

**Purpose:** TEXP is a domain specific language for producing TeX documents with Common Lisp.

**Why Use It:**
- **TeX DSL**: Domain specific language for producing TeX documents from Common Lisp
- **Documentation**: Manual and API documentation are available

**Best For:** Generating TeX documents from Lisp code.

**Upstream:** [Project source](https://github.com/eugeneia/texp)

**ocicl recipes:** [texp](https://github.com/ocicl/texp/blob/master/README.org)

**ocicl registry names:** `texp`

---
