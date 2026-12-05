# Numeric: Number-Theory

6 libraries

---

## cl-primality

**System Name:** `cl-primality`

**Purpose:** Tools for testing primality and generating prime numbers.

**Why Use It:**
- **Primality Testing**: Determine if numbers are prime or composite
- **Prime Generation**: Generate prime numbers
- **Primality Tests**: Primality testing algorithms
- **Multiple Methods**: Various testing approaches

**Best For:** Number theory, cryptography, mathematics, prime generation.

**Note:** Standard license. Minimal documentation.

**ocicl recipes:** [cl-primality](https://github.com/ocicl/cl-primality/blob/master/README.org)

**ocicl registry names:** `cl-primality`

---


## cl-prime-maker

**System Name:** `cl-prime-maker`

**Purpose:** Generate large prime numbers quickly using probabilistic methods.

**Why Use It:**
- **Fast Generation**: Efficient big prime creation
- **Arbitrary Size**: Generate primes with specified digit count
- **Primality Testing**: Check if numbers are prime
- **Nth Prime**: Get the Nth prime number with caching
- **Pseudo-Primes**: ~2^-100 error probability
- **Fermat's Theorem**: Based on Fermat's little theorem for large numbers

**Best For:** Cryptography, RSA key generation, number theory, mathematics.

**Note:** Standard license. Translated from Erlang. May produce pseudo-primes for n>65535.

**ocicl recipes:** [cl-prime-maker](https://github.com/ocicl/cl-prime-maker/blob/master/README.org)

**ocicl registry names:** `cl-prime-maker`

---


## cf

**System Name:** `cf`

**Purpose:** Computations using continued fractions.

**Why Use It:**
- **Continued Fractions**: Mathematical computations with continued fraction representation
- **Arbitrary Precision**: Handle high-precision numerical calculations
- **Pure Lisp**: No external dependencies required
- **Mathematical Tool**: Useful for number theory and analysis

**Best For:** Mathematical computations requiring continued fraction arithmetic.

**Note:** Licensed under GPL-3. Author: Guillaume LE VAILLANT.

**ocicl recipes:** [cf](https://github.com/ocicl/cf/blob/master/README.org), [cl-cf](https://github.com/ocicl/cl-cf/blob/master/README.org)

**ocicl registry names:** `cf`

---


## cl-factoring

**System Name:** `cl-factoring`

**Purpose:** Factoring numbers in Common Lisp.

**Why Use It:**
- **Factor Function**: `factor` returns a list of primes whose product is the input
- **Algorithms**: Trial division, Pollard's Rho, Brent's cycle and a hypercubic polynomial quadratic sieve
- **Direct Access**: Specific methods are in the `cl-factoring-algorithms` package

**Best For:** Experimenting with integer factorization algorithms.

**Note:** The README says time complexities are exponential.

**Upstream:** [Project source](https://github.com/smithzvk/cl-factoring)

**ocicl recipes:** [cl-factoring](https://github.com/ocicl/cl-factoring/blob/master/README.org)

---


## cl-permutation

**System Name:** `cl-permutation`

**Purpose:** Permutations and permutation groups in Common Lisp.

**Why Use It:**
- **Immutable Permutations**: The `perm` structure is read-only at the API boundary
- **One-Based**: Permutations use numbers 1 to N, the mathematical convention
- **Validated Creation**: `make-perm` checks the permutation is valid
- **Conversions**: Convert with `list-to-perm`, `vector-to-perm` and their inverses
- **Permutation Groups**: Operates on permutation groups as well as single permutations

**Best For:** Computing with permutations and permutation groups.

**Upstream:** [Project source](https://github.com/stylewarning/cl-permutation)

**ocicl recipes:** [cl-permutation](https://github.com/ocicl/cl-permutation/blob/master/README.org)

---


## primecount

**System Name:** `primecount`

**Purpose:** Prime counting of sublinear complexity in Common Lisp.

**Why Use It:**
- **Prime Counting**: `prime-count` counts primes up to a bound with O(x^(3/4)) time and O(x^(1/2)) space
- **Extra Sums**: `prime-sum` sums primes, and it can count primes of the forms 4m+1 and 4m+3
- **Benchmarks Provided**: README benchmarks show primes up to 10^12 counted in 7.61s on SBCL on the author's laptop

**Best For:** Best for counting or summing primes up to very large bounds.

**Upstream:** [Project source](https://github.com/AaronChen0/primecount)

**ocicl recipes:** [primecount](https://github.com/ocicl/primecount/blob/master/README.org)

**ocicl registry names:** `primecount`

---
