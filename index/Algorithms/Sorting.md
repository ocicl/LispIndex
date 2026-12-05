# Algorithms: Sorting

2 libraries

---

## nsort

**System Name:** `nsort`

**Purpose:** Natural or numeric string sorting (alphanumeric sort).

**Why Use It:**
- **Natural Sorting**: Sort strings with embedded numbers naturally (file1, file2, file10)
- **Numeric Awareness**: Treats numeric portions as numbers, not text
- **Human-Friendly**: Sorts in the order humans expect

**Best For:** File listings, version sorting, UI displays, filename sorting.

**Note:** BSD Simplified license. Version 0.1 alpha. Code based on 'Svante' implementation. Depends on prove.

**ocicl recipes:** [nsort](https://github.com/ocicl/nsort/blob/master/README.org)

**ocicl registry names:** `nsort`

---


## zsort

**System Name:** `zsort`

**Purpose:** Zsort is a collection of portable sorting algorithms in Common Lisp.

**Why Use It:**
- **Sorting Options**: Portable alternatives to `sort` and `stable-sort`, whose algorithms vary by implementation
- **Comparison Sorts**: Insertion sort, quicksort, randomized quicksort, merge sort and heapsort
- **Counting Sort**: One non-comparison algorithm, `counting-sort`

**Best For:** Best for when you want a specific sorting algorithm with identical behavior across implementations.

**Upstream:** [Project source](https://github.com/jorgetavares/zsort)

**ocicl recipes:** [zsort](https://github.com/ocicl/zsort/blob/master/README.org)

**ocicl registry names:** `zsort`

---
