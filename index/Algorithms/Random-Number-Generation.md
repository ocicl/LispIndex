# Algorithms: Random-Number-Generation

10 libraries

---

## cl-isaac

**System Name:** `cl-isaac`

**Purpose:** Fast cryptographic random number generator (ISAAC-32 and ISAAC-64).

**Why Use It:**
- **Fast CRNG**: Cryptographically strong, very fast RNG
- **ISAAC Algorithm**: Bob Jenkins' ISAAC algorithm implementation
- **32-bit and 64-bit**: Both ISAAC-32 and ISAAC-64 variants
- **Optimized**: Roughly as fast as Jenkins' optimized C code on SBCL
- **Multiple Seeds**: Kernel, CL random, or self-seeding

**Best For:** Applications requiring fast, cryptographically strong random numbers.

**ocicl recipes:** [cl-isaac](https://github.com/ocicl/cl-isaac/blob/master/README.org)

**ocicl registry names:** `cl-isaac`

---


## cl-pcg

**System Name:** `cl-pcg`

**Purpose:** Permuted congruential generator (PCG) random number generator implementation.

**Why Use It:**
- **Fast**: High-performance random generation
- **Seedable**: Reproducible sequences
- **Small State**: Minimal memory footprint
- **Advance/Rewind**: Efficient sequence manipulation
- **Pure Lisp**: No external dependencies
- **Tested**: Passes Dieharder test suite

**Best For:** Games, simulations, procedural generation, non-cryptographic randomness.

**Note:** MIT License. NOT cryptographically secure.

**ocicl recipes:** [cl-pcg](https://github.com/ocicl/cl-pcg/blob/master/README.org)

**ocicl registry names:** `cl-pcg`

---


## MT19937

**System Name:** `mt19937`

**Purpose:** Portable MT19937 Mersenne Twister random number generator.

**Why Use It:**
- **Quality RNG**: Industry-standard Mersenne Twister algorithm
- **Reproducible**: Deterministic results with seed values
- **Portable**: Works across Common Lisp implementations
- **Fast**: Efficient implementation for high-performance needs

**Best For:** Simulations, testing, and applications requiring quality random numbers.

**Note:** Licensed under Public Domain. Authors: Douglas T. Crosher, Raymond Toy.

**ocicl recipes:** [MT19937](https://github.com/ocicl/MT19937/blob/master/README.org)

**ocicl registry names:** `mt19937`

---


## random-state

**System Name:** `random-state`

**Purpose:** Portable random number generation.

**Why Use It:**
- **Multiple Generators**: Mersenne Twister, PCG, Xorshift, and many more
- **Reproducible**: Portable RNG with consistent results across implementations
- **Cryptographic**: Includes RC4 and other crypto-suitable generators
- **Quasi-Random**: Sobol, Hammersley sequences for Monte Carlo
- **Hashing**: Murmur hash, CityHash implementations
- **Game Development**: XKCD random, Squirrel noise for procedural generation
- **Statistics**: Histogram utilities included
- **Zlib License**: Permissive licensing

**Best For:** Games requiring reproducible randomness, Monte Carlo simulations, procedural generation, or applications needing specific RNG algorithms.

**ocicl recipes:** [random-state](https://github.com/ocicl/random-state/blob/master/README.org)

**ocicl registry names:** `random-state`

---


## secure-random

**System Name:** `secure-random`

**Purpose:** Cryptographically secure pseudo-random number generator for Common Lisp.

**Why Use It:**
- **Cryptographic PRNG**: Secure random number generation
- **CL+SSL**: Uses OpenSSL for cryptographic operations
- **Security**: Suitable for cryptographic applications
- **Simple API**: Easy-to-use random generation functions
- **MIT License**: Permissive licensing

**Best For:** Security-sensitive applications requiring cryptographically secure random numbers for keys, tokens, or other security purposes.

**ocicl recipes:** [secure-random](https://github.com/ocicl/secure-random/blob/master/README.org)

**ocicl registry names:** `secure-random`

---


## seedable-rng

**System Name:** `seedable-rng`

**Purpose:** A seedable random number generator for reproducible randomness.

**Why Use It:**
- **Reproducible**: Seed-based RNG for deterministic random sequences
- **PCG Algorithm**: Uses CL-PCG for high-quality randomness
- **Ironclad Integration**: Cryptographic hash support
- **Multiple Generators**: Dictionary of named generators
- **Conditions**: Error handling for RNG operations
- **MIT License**: Permissive licensing

**Best For:** Simulations, testing, procedural generation, or any application requiring reproducible pseudo-random sequences.

**ocicl recipes:** [seedable-rng](https://github.com/ocicl/seedable-rng/blob/master/README.org)

**ocicl registry names:** `seedable-rng`

---


## acm-random

**System Name:** `acm-random`

**Purpose:** ACM random number generator for Common Lisp.

**Upstream:** [Project source](https://github.com/brown/random)

**ocicl recipes:** [acm-random](https://github.com/ocicl/acm-random/blob/master/README.org)

**ocicl registry names:** `acm-random`

---


## prbs

**System Name:** `prbs`

**Purpose:** Pseudo-random binary sequence generators (LFSR-2 and LFSR-4) in Common Lisp.

**Why Use It:**
- **PRBS Generators**: Higher-order functions generating pseudo-random binary sequences (LFSR-2 and LFSR-4) of degree 3 through 786, 1024, 2048 and 4096
- **Output Formats**: Generator closures produce bitvectors, byte arrays, lists of bit-vectors or lists of unsigned integers
- **Seedable**: Generators can be seeded with an integer; the default seed is 2
- **Error Analysis**: Includes functions for detecting and tracking errors in PRBS data and finding the degree of unknown PRBS data

**Best For:** Best for generating and checking PRBS test sequences.

**Upstream:** [Project source](https://github.com/jlowder/prbs)

**ocicl recipes:** [prbs](https://github.com/ocicl/prbs/blob/master/README.org)

**ocicl registry names:** `prbs`

---


## random

**System Name:** `random`

**Purpose:** ACM random number generator.

**Upstream:** [Project source](https://github.com/brown/random)

**ocicl recipes:** [random](https://github.com/ocicl/random/blob/master/README.org)

**ocicl registry names:** `random`

---


## random-sample

**System Name:** `random-sample`

**Purpose:** Take a random sample from a sequence.

**Why Use It:**
- **Sequence Sampling**: `random-sample` takes a random sample of a sequence, e.g. `(random-sample (iota 100) 5)`
- **Without Replacement**: Sampling without replacement uses basically Vitter's Algorithm D
- **Index Access**: `map-random-below` calls a function on each sampled index when you only need indices

**Best For:** Reliably drawing random samples from sequences.

**Upstream:** [Project source](https://github.com/ruricolist/random-sample)

**ocicl recipes:** [random-sample](https://github.com/ocicl/random-sample/blob/master/README.org)

**ocicl registry names:** `random-sample`

---
