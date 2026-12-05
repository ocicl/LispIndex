# Terminal: ANSI-Formatting

8 libraries

---

## cl-ansi-text

**System Name:** `cl-ansi-text`

**Purpose:** Colorize terminal output with ANSI escape codes.

**Why Use It:**
- **Simple Colors**: Basic 8-color support with keyword symbols
- **24-bit Color**: Full RGB color support via CL-COLORS2
- **HSV Support**: HSV color model support
- **Hex Colors**: CSS-style hex color strings
- **Color Operations**: Blending and color manipulation via CL-COLORS2
- **Easy API**: Simple `with-color` macro

**Best For:** Applications needing flexible terminal colorization with multiple color models.

**ocicl recipes:** [cl-ansi-text](https://github.com/ocicl/cl-ansi-text/blob/master/README.org)

**ocicl registry names:** `cl-ansi-text`

---


## cl-ascii-table

**System Name:** `cl-ascii-table`

**Purpose:** Present tabular data in ASCII art tables.

**Why Use It:**
- **ASCII Tables**: Create nice-looking ASCII art tables
- **Simple API**: Easy `make-table`, `add-row`, `display-table` functions
- **Headers**: Optional table headers
- **Separators**: Add separating lines between rows
- **Flexible Output**: Output to any stream

**Best For:** Command-line tools displaying tabular data.

**ocicl recipes:** [cl-ascii-table](https://github.com/ocicl/cl-ascii-table/blob/master/README.org)

**ocicl registry names:** `cl-ascii-table`

---


## cl-spark

**System Name:** `cl-spark`

**Purpose:** Generate sparkline strings for data visualization.

**Why Use It:**
- **Sparklines**: Quick inline data visualization
- **Text-Based**: UTF-8 sparkline characters
- **Quick Visualization**: Rapid data insight
- **Port**: Port of Zach Holman's spark
- **No Dependencies**: Standalone library

**Best For:** Quick command-line data visualization and monitoring.

**Note:** Requires UTF-8 encoding.

**ocicl recipes:** [cl-spark](https://github.com/ocicl/cl-spark/blob/master/README.org)

**ocicl registry names:** `cl-spark`

---


## cl-ascii-art

**System Name:** `cl-ascii-art`

**Purpose:** ASCII art and fancy text styling library.

**Why Use It:**
- **Text Styling**: Box drawing, full-width characters
- **ASCII Art**: Create text-based graphics
- **Unicode Support**: Full-width and special characters
- **Fun Output**: Decorative CLI output
- **Creative Text**: Stylized text generation

**Best For:** CLI applications, terminal games, creative text output.

**Note:** Fun library for making terminal output more interesting.

**ocicl recipes:** [cl-ascii-art](https://github.com/ocicl/cl-ascii-art/blob/master/README.org)

**ocicl registry names:** `cl-ascii-art`

---


## ansi-escape

**System Name:** `ansi-escape`

**Purpose:** Generate ANSI escape sequences for terminal text styling and control.

**Why Use It:**
- **Terminal Colors**: Easy generation of colored text for terminal output
- **Text Styling**: Bold, italic, underline, and other text attributes
- **Cursor Control**: Move cursor, clear screen, position text
- **Cross-Platform**: Works on terminals supporting ANSI escape codes

**Best For:** CLI applications, terminal UIs, colored logging, text-based interfaces.

**Note:** Provides ANSI escape sequences for terminal user interfaces.

---


## chlorophyll

**System Name:** `chlorophyll`

**Purpose:** ANSI escape code library for Common Lisp.

**Why Use It:**
- **RGB Color Support**: Create colors from RGB values
- **Text Styling**: Bold, underline, and other text styles
- **Terminal Formatting**: Format terminal output with colors and styles
- **Style Composition**: Combine foreground, background, and text attributes
- **Simple API**: Easy-to-use functions for common styling needs

**Best For:** CLI applications, terminal UIs, colorized logging, command-line tools.

**Note:** Minimal dependencies.

**ocicl recipes:** [chlorophyll](https://github.com/ocicl/chlorophyll/blob/main/README.org)

**ocicl registry names:** `chlorophyll`

---


## charmed

**System Name:** `charmed`

**Purpose:** Pure-Lisp ANSI terminal control library.

**Why Use It:**
- **No ncurses**: Pure Lisp terminal control with no FFI dependency on ncurses or other C libraries
- **ANSI Output**: 256 and 24-bit RGB colors, cursor control and screen management
- **Raw Input**: Character-by-character raw terminal mode with cleanup
- **Key Events**: Parses arrow keys, function keys, mouse events and UTF-8
- **Widgets**: Base panel class and scrollable list for building TUIs

**Best For:** Building terminal user interfaces in pure Lisp.

**Note:** Full support is stated for SBCL, CCL and ECL on Linux.

**Upstream:** [Project source](https://github.com/parenworks/charmed)

**ocicl recipes:** [charmed](https://github.com/ocicl/charmed/blob/main/README.org)

---


## format-ansi

**System Name:** `format-ansi`

**Purpose:** Basic functionality to format text with ANSI colors and styles for Common Lisp.

**Why Use It:**
- **ANSI Styling**: Formats text with ANSI colors and styles via `ansi:format-ansi`
- **Format-Like API**: The API resembles `CL:FORMAT`, and each string is a control string that can take arguments
- **Per-Segment Styles**: A list of arguments gives each segment its own style, with optional outer styles
- **Easy Disabling**: `format-ansi:*enable*` switches colors and styles off, e.g. in the REPL

**Best For:** Printing colored or bold terminal output with a FORMAT-like interface.

**Upstream:** [Project source](https://github.com/renatoathaydes/format-ansi)

**ocicl recipes:** [format-ansi](https://github.com/ocicl/format-ansi/blob/main/README.org)

**ocicl registry names:** `format-ansi`

---
