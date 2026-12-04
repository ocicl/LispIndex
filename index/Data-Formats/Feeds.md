# Data-Formats: Feeds

3 libraries

---

## feeder

**System Name:** `feeder`

**Purpose:** RSS/Atom feed parser and generator.

**Why Use It:**
- **Feed Support**: Parse and generate RSS/Atom feeds
- **Repository Moved**: Now on Codeberg (shinmera.com/projects/feeder)
- **Shinmera Project**: Part of Shinmera's ecosystem

**Best For:** RSS/Atom feed processing, content aggregation.

**Note:** Repository moved from GitHub to Codeberg in August 2025.

**ocicl recipes:** [feeder](https://github.com/ocicl/feeder/blob/master/README.org)

**ocicl registry names:** `feeder`

---


## cl-feedparser

**System Name:** `cl-feedparser`

**Purpose:** Parse RSS and Atom feeds with API similar to Python's feedparser.

**Why Use It:**
- **Sanitization**: Guaranteed safe HTML output with configurable sanitizing options
- **Efficient Filtering**: Skip entries by count or GUID mask to handle huge feeds
- **Error Recovery**: FXML/Plump-based parsing recovers from common XML errors

**Best For:** RSS readers, feed aggregation, content syndication, news applications.

**Note:** No explicit license mentioned.

**ocicl recipes:** [cl-feedparser](https://github.com/ocicl/cl-feedparser/blob/master/README.org)

**ocicl registry names:** `cl-feedparser`

---


## westbrook

**System Name:** `westbrook`

**Purpose:** Generates RSS feeds.

**Why Use It:**
- **RSS Generation**: Generates RSS feeds
- **Feed Objects**: Create a `feed`, add items with `add-feed-item`
- **Output Options**: `generate` returns a string and `generate-to` writes a file

**Best For:** Best for producing RSS feeds from Lisp code.

**Upstream:** [Project source](https://github.com/xach/westbrook)

**ocicl recipes:** [westbrook](https://github.com/ocicl/westbrook/blob/master/README.org)

**ocicl registry names:** `westbrook`

---
