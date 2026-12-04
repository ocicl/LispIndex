# Algorithms: String-Matching

7 libraries

---

## fuzzy-match

**System Name:** `fuzzy-match`

**Purpose:** Fuzzy string matching for candidate selection with Damerau-Levenshtein distance.

**Why Use It:**
- **Fuzzy Search**: Match candidates from input string
- **Natural Results**: Hand-picked algorithm for natural ordering
- **Damerau-Levenshtein**: Uses mk-string-metrics library
- **Key Function**: Work with compound objects via :key parameter
- **Score Threshold**: Configurable matching threshold
- **Nyxt Origin**: Extracted from Nyxt browser

**Best For:** Autocomplete, command palettes, fuzzy finders, search UIs.

**Note:** MIT licensed. Authors: Ambrevar, Vindarel. Used in cl-autocorrect and Lem editor.

**ocicl recipes:** [fuzzy-match](https://github.com/ocicl/fuzzy-match/blob/master/README.org)

**ocicl registry names:** `fuzzy-match`

---


## cl-editdistance

**System Name:** `edit-distance`

**Purpose:** Compute Levenshtein edit distance between sequences.

**Why Use It:**
- **Algorithm Implementation**: Standard edit distance metric for sequence comparison
- **Operations Tracking**: Get detailed diff with insertion/deletion/match operations
- **Flexible**: Works with any sequence type, custom equality functions supported

**Best For:** String similarity, spell checking, diff generation, fuzzy matching.

**Note:** Creative Commons Attribution 4.0 License.

**ocicl recipes:** [cl-editdistance](https://github.com/ocicl/cl-editdistance/blob/master/README.org)

**ocicl registry names:** `edit-distance`

---


## cl-flx

**System Name:** `flx`

**Purpose:** Fuzzy matching algorithm ported from Emacs flx to Common Lisp.

**Why Use It:**
- **Fuzzy Matching**: Find matches even with typos or incomplete input
- **Scoring**: Score matches by relevance and quality
- **Emacs Compatible**: Port of proven Emacs fuzzy matching library

**Best For:** Autocomplete systems, search functionality, IDE features.

**Note:** MIT License by Jen-Chieh Shen.

**ocicl recipes:** [cl-flx](https://github.com/ocicl/cl-flx/blob/master/README.org)

**ocicl registry names:** `flx`

---


## cl-string-match

**System Name:** `cl-string-match`

**Purpose:** Robust implementations of string matching algorithms.

**Why Use It:**
- **Multiple Algorithms**: Boyer-Moore, Knuth-Morris-Pratt, Rabin-Karp, Aho-Corasick
- **Performance**: Can outperform standard search by up to 18x
- **Suffix Trees**: Ukkonen's and naive suffix tree construction
- **Pattern Matching**: Single and multiple pattern search
- **Prefix/Suffix**: Trie data structures for efficient lookups
- **Benchmarked**: Proven performance improvements

**Best For:** Text search, pattern matching, substring search, text analysis, bioinformatics.

**Note:** Well-tested across multiple CL implementations.

**ocicl recipes:** [cl-string-match](https://github.com/ocicl/cl-string-match/blob/master/README.org)

**ocicl registry names:** `cl-string-match`

---


## mk-string-metrics

**System Name:** `mk-string-metrics`

**Purpose:** Efficient implementations of string metric algorithms.

**Why Use It:**
- **Multiple Metrics**: Levenshtein, Damerau-Levenshtein, Hamming, Jaro, etc.
- **Optimized**: Efficient implementations
- **String Similarity**: Measure similarity between strings
- **Fuzzy Matching**: Find similar strings

**Best For:** Spell checking, fuzzy search, string matching, autocomplete.

**ocicl recipes:** [mk-string-metrics](https://github.com/ocicl/mk-string-metrics/blob/master/README.org)

**ocicl registry names:** `mk-string-metrics`

---


## DartsCLSequenceMetrics

**System Name:** `darts.lib.sequence-metrics`

**Purpose:** Various distance metrics for sequences.

**Why Use It:**
- **Multiple Metrics**: Includes Levenshtein, Hamming, LCS, Jaro-Winkler distances
- **N-gram Support**: Generate and compare n-grams from sequences
- **String Similarity**: Measure similarity between strings for fuzzy matching
- **Pure Implementation**: No external dependencies required

**Best For:** String similarity analysis, fuzzy matching, and sequence comparison.

**Note:** Licensed under MIT. Author: Dirk Esser.

**ocicl recipes:** [DartsCLSequenceMetrics](https://github.com/ocicl/DartsCLSequenceMetrics/blob/master/README.org)

**ocicl registry names:** `darts.lib.sequence-metrics`

---


## vas-string-metrics

**System Name:** `vas-string-metrics`

**Purpose:** Jaro-Winkler and Levenshtein string distance algorithms for Common Lisp.

**Why Use It:**
- **Similarity Metrics**: Provides Jaro, Jaro-Winkler, Soerensen-Dice and normalized Levenshtein, scored from 0 to 1
- **Edit Distance**: `levenshtein-distance` returns the minimum insertions, deletions or substitutions
- **Short Strings**: Jaro-Winkler is a heuristic suited to shorter strings such as names

**Best For:** Best for fuzzy matching and comparing strings by similarity.

**Upstream:** [Project source](https://github.com/vsedach/vas-string-metrics)

**ocicl recipes:** [vas-string-metrics](https://github.com/ocicl/vas-string-metrics/blob/master/README.org)

**ocicl registry names:** `vas-string-metrics`

---
