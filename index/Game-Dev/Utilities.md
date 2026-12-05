# Game-Dev: Utilities

9 libraries

---

## action-list

**System Name:** `action-list`

**Purpose:** Ordered action execution system (part of Shinmera ecosystem).

**Why Use It:**
- **Action Sequencing**: Define and execute ordered lists of actions
- **Priority-Based Execution**: Control execution order with priorities
- **Game Loop Integration**: Manage update and render passes in game engines
- **Flexible Scheduling**: Add, remove, and reorder actions dynamically

**Best For:** Game development and applications requiring ordered execution of actions or callbacks.

**ocicl recipes:** [action-list](https://github.com/ocicl/action-list/blob/master/README.org)

**ocicl registry names:** `action-list`

---


## dungen

**System Name:** `dungen`

**Purpose:** Procedural dungeon generator.

**Why Use It:**
- **Dungeon Generation**: Generate dungeons procedurally
- **Game Development**: For roguelikes and dungeon crawlers

**Best For:** Game development requiring procedural dungeons.

**ocicl recipes:** [dungen](https://github.com/ocicl/dungen/blob/master/README.org)

**ocicl registry names:** `dungen`

---


## cl-aseprite

**System Name:** `cl-aseprite`

**Purpose:** High-performance parser for Aseprite sprite files.

**Why Use It:**
- **Pixel Art**: Parse .aseprite files from Aseprite/LibreSprite
- **Complete Information**: Access layers, frames, cels, tags, and metadata
- **Game Development**: Load sprite animations for games
- **Fast**: Optimized for performance

**Best For:** Game development, pixel art tools, sprite animation systems.

**Note:** Parses files from Aseprite pixel art editor. GPLv3 license.

**ocicl recipes:** [cl-aseprite](https://github.com/ocicl/cl-aseprite/blob/master/README.org)

**ocicl registry names:** `cl-aseprite`

---


## cl-poker-eval

**System Name:** `cl-poker-eval`

**Purpose:** Pure Common Lisp 7-card poker hand evaluation.

**Why Use It:**
- **Hand Evaluation**: Evaluates poker hand strength
- **5-7 Cards**: Handle various hand sizes
- **Pure Lisp**: No external dependencies
- **Pokersource Based**: Evaluation based on pokersource
- **Simple API**: Easy-to-use evaluation functions
- **Integer Results**: Comparable hand strength values

**Best For:** Poker games, card game engines, hand analysis, poker AI.

**Note:** Standard license. Enumeration: 2c-Ac=0-12, 2d-Ad=13-25, etc.

**ocicl recipes:** [cl-poker-eval](https://github.com/ocicl/cl-poker-eval/blob/master/README.org)

**ocicl registry names:** `cl-poker-eval`

---


## cl-tiled

**System Name:** `cl-tiled`

**Purpose:** Tiled map editor TMX/TSX and JSON tilemap/tileset loader.

**Why Use It:**
- **Tiled Maps**: Load maps from Tiled map editor
- **TMX/TSX**: Full XML format support
- **JSON**: JSON map format support
- **Feature Complete**: All layer, tile, object, terrain types
- **Properties**: Typed properties (string, number, bool, color, pathname)
- **Compression**: Handles compressed and embedded data

**Best For:** 2D games, tilemap rendering, level editors, game engines.

**Note:** Engine-agnostic loader. Imports data, does not render. Orthogonal maps supported.

**ocicl recipes:** [cl-tiled](https://github.com/ocicl/cl-tiled/blob/master/README.org)

**ocicl registry names:** `cl-tiled`

---


## tile-grid

**System Name:** `tile-grid`

**Purpose:** A simple tile grid implementation.

**Why Use It:**
- **Tile Grids**: 2D tile-based grids
- **Game Development**: Tile-based game support
- **Simple API**: Straightforward tile management
- **Mfiano Utils**: Utility library support
- **MIT License**: Permissive license

**Best For:** 2D games or applications using tile-based grids for roguelikes, strategy games, or level editors.

**ocicl recipes:** [tile-grid](https://github.com/ocicl/tile-grid/blob/master/README.org)

**ocicl registry names:** `tile-grid`

---


## cl-tcod

**System Names:** `tcod`, `parse-rgb`

**Purpose:** Common Lisp CFFI interface for libtcod, the roguelike library (fork for latest libtcod).

**Why Use It:**
- **libtcod Wrapper**: Interface between Common Lisp and libtcod, a roguelike development library
- **Console and Input**: libtcod provides a true color console, input and other roguelike utilities
- **Tutorial Port**: Works with the author's cl-tcod-tutorial port of the roguelike tutorial

**Best For:** Writing roguelike games in Lisp on libtcod.

**Note:** Fork tracking libtcod 1.6.2, expected to be merged upstream.

**Upstream:** [Project source](https://github.com/podiki/cl-tcod)

**ocicl recipes:** [cl-tcod](https://github.com/ocicl/cl-tcod/blob/master/README.org)

---


## queen.lisp

**System Name:** `queen`

**Purpose:** Chess utilities for Common Lisp.

**Why Use It:**
- **Board Representation**: Represents the board using the 0x88 method
- **Move Generation**: Generates moves and passes perft tests
- **Notation Support**: Parses and generates FEN, SAN and PGN
- **Basic Engine**: Includes a basic, weak evaluation engine

**Best For:** Building chess tools in Common Lisp, such as move generation and game notation handling.

**Note:** Only tested on SBCL, though it contains no SBCL-specific code.

**Upstream:** [Project source](https://github.com/mishoo/queen.lisp)

**ocicl recipes:** [queen.lisp](https://github.com/ocicl/queen.lisp/blob/master/README.org)

**ocicl registry names:** `queen`

---


## solid-engine

**System Name:** `solid-engine`

**Purpose:** The Common Lisp stack-based application controller.

**Upstream:** [Project source](https://bitbucket.org/reginleif/solid-engine)

**ocicl recipes:** [solid-engine](https://github.com/ocicl/solid-engine/blob/master/README.org)

**ocicl registry names:** `solid-engine`

---
