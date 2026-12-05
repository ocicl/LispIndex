# Data-Formats: Spreadsheets

3 libraries

---

## clods-export

**System Name:** `clods-export`

**Purpose:** Common Lisp OpenDocument spreadsheet export library.

**Why Use It:**
- **ODS Export**: Create OpenDocument Spreadsheet files programmatically
- **Rich Formatting**: Support for fonts, styles, and text formatting
- **Number Handling**: Proper locale-aware number formatting
- **CXML Integration**: XML generation using CXML
- **ZIP Support**: Creates proper ODS archive files

**Best For:** Generating spreadsheet files without Excel dependencies.

**Note:** Licensed under MIT. Author: Jussi Lahdenniemi.

**ocicl recipes:** [clods-export](https://github.com/ocicl/clods-export/blob/master/README.org)

**ocicl registry names:** `clods-export`

---


## cl-excel

**System Name:** `cl-excel`

**Purpose:** A Common Lisp library for reading and writing Excel (.xlsx) and LibreOffice (.ods) spreadsheets.

**Why Use It:**
- **XLSX and ODS**: Reads and writes Excel `.xlsx` and LibreOffice `.ods` files
- **Unified API**: `read-file` and `write-file` handle both formats
- **Format Detection**: Inspects internal ZIP markers instead of file extensions
- **Rich Text**: Parses cells with mixed formatting such as bold, italic and colors
- **Large Files**: Supports eager (DOM) and lazy streaming reading
- **Successor**: Extends cl-xlsx, which was read-only, with writing support

**Best For:** Reading and writing spreadsheets in Common Lisp.

**Upstream:** [Project source](https://github.com/gwangjinkim/cl-excel)

**ocicl recipes:** [cl-excel](https://github.com/ocicl/cl-excel/blob/main/README.org)

**ocicl registry names:** `cl-excel`

---


## xlsx

**System Name:** `xlsx`

**Purpose:** Basic reader for Excel files.

**Upstream:** [Project source](https://gitlab.common-lisp.net/cungil/xlsx)

**ocicl recipes:** [xlsx](https://github.com/ocicl/xlsx/blob/master/README.org)

**ocicl registry names:** `xlsx`

---
