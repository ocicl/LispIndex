# Algorithms: String-Similarity

4 libraries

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

**Upstream:** [Project source](https://github.com/vsedach/vas-string-metrics)

**ocicl recipes:** [vas-string-metrics](https://github.com/ocicl/vas-string-metrics/blob/master/README.org)

**ocicl registry names:** `vas-string-metrics`

---
