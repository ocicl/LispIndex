# Numeric: Exact-Decimal

5 libraries

---

## cl-decimals

**System Name:** `decimals`

**Purpose:** Decimal number parsing and formatting package.

**Why Use It:**
- **Decimal Parsing**: Parse decimal number strings to rationals
- **Formatting**: Pretty-print numbers as decimal strings
- **Customizable**: Custom decimal separators, negative signs
- **Rounding**: Configurable rounding magnitude
- **Exact Arithmetic**: Uses rationals for exact decimal representation

**Best For:** Financial applications and any domain requiring exact decimal arithmetic.

**ocicl recipes:** [cl-decimals](https://github.com/ocicl/cl-decimals/blob/master/README.org)

**ocicl registry names:** `decimals`

---


## computable-reals

**System Name:** `computable-reals` (nickname `cr`)

**Purpose:** Computable real number arithmetic with arbitrary precision.

**Why Use It:**
- **Infinite Precision**: Real numbers as infinite base-2 fractions
- **Lazy Evaluation**: Compute precision on demand
- **Arbitrary Precision**: Get rational approximations to any precision
- **Type Extension**: Extends RATIONAL type
- **Mathematical**: For exact real arithmetic

**Best For:** Applications requiring arbitrary-precision real arithmetic.

**Note:** Comparison not always decidable in finite time.

**ocicl recipes:** [computable-reals](https://github.com/ocicl/computable-reals/blob/master/README.org)

**ocicl registry names:** `computable-reals`

---


## fixed

**System Name:** `fixed`

**Purpose:** Fixed-point numeric type similar to Ada's fixed-point types.

**Why Use It:**
- **Precise Range**: Known reliable precision in specific range
- **CLOS-based**: Encapsulates underlying type
- **Reader Macro**: Read fixed-point without float precision issues
- **Decimal Types**: Easy base-10 decimal creation
- **Range Checking**: Low/high bounds support
- **Real-time Support**: Fixed-point type for internal-real-time
- **Safe Arithmetic**: Overflow detection

**Best For:** Financial calculations, embedded systems, precise arithmetic.

**Note:** Avoids floating-point precision issues for known-range values.

**ocicl recipes:** [fixed](https://github.com/ocicl/fixed/blob/master/README.org)

**ocicl registry names:** `fixed`

---


## extended-reals

**System Name:** `extended-reals`

**Purpose:** Extended real numbers for Common Lisp.

**Why Use It:**
- **Infinity Support**: Handle positive and negative infinity values
- **Mathematical Completeness**: Complete real number line representation
- **Interval Arithmetic**: Support for interval computations
- **Minimal Dependencies**: Only depends on Alexandria

**Best For:** Mathematical computations, interval arithmetic, numerical analysis.

**Note:** Licensed under Boost Software License - Version 1.0. Author: Tamas K Papp.

**ocicl recipes:** [extended-reals](https://github.com/ocicl/extended-reals/blob/master/README.org)

**ocicl registry names:** `extended-reals`

---


## wu-decimal

**System Name:** `wu-decimal`

**Purpose:** Arbitrary-precision decimal arithmetic.

**Why Use It:**
- **Decimal Arithmetic**: Precise decimal calculations
- **Reader Macro**: #$ reader macro for decimal literals
- **Arbitrary Precision**: No precision limits
- **Ratio-Based**: Uses CL ratio type internally
- **Pretty Printing**: Automatic decimal printing
- **Natural Operations**: Works with +, -, *, / etc.
- **FreeBSD License**: Permissive licensing

**Best For:** Financial applications, scientific computing, or any domain requiring exact decimal arithmetic.

**ocicl recipes:** [wu-decimal](https://github.com/ocicl/wu-decimal/blob/master/README.org)

**ocicl registry names:** `wu-decimal`

---
