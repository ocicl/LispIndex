# Text: Spell-Checking

3 libraries

---

## cl-enchant

**System Name:** `enchant`

**Purpose:** Common Lisp interface for Enchant spell-checker library.

**Why Use It:**
- **Multi-Backend**: Supports Hunspell, Aspell, Hspell, Voikko, Apple Spell, Zemberek
- **Dictionary Management**: Personal word lists, session-based additions, exclusions
- **Spell Suggestions**: Get corrections for misspelled words with provider flexibility

**Best For:** Text editors, spell checking, writing tools, language processing.

**Note:** Creative Commons CC0 (public domain).

**ocicl recipes:** [cl-enchant](https://github.com/ocicl/cl-enchant/blob/master/README.org)

**ocicl registry names:** `enchant`

---


## Spell

**System Name:** `spell`

**Purpose:** A Common Lisp spelling checker.

**Why Use It:**
- **Word Lookup**: `english-lookup` returns dictionary entries for a word
- **Paragraph Checking**: `english-check-paragraph` returns offsets of words that fail dictionary lookup
- **Corrections**: `english-corrections` suggests replacements for a misspelled word
- **Bundled Dictionary**: An English dictionary is compiled into a FASL file on first load

**Best For:** Adding English spell checking and correction suggestions to a Lisp program.

**Note:** The first load can take between 3 and 60 seconds while the dictionary is compiled.

**Upstream:** [Project source](https://github.com/robert-strandh/Spell)

**ocicl recipes:** [Spell](https://github.com/ocicl/Spell/blob/master/README.org)

**ocicl registry names:** `spell`

---


## spellcheck

**System Name:** `spellcheck`

**Purpose:** Peter Norvig's spell corrector for Common Lisp.

**Why Use It:**
- **Norvig Corrector**: Packages Peter Norvig's spelling corrector for Common Lisp
- **Simple API**: Call `spellcheck:initialize` then `spellcheck:correct` on a word
- **ASDF Installable**: Packaged as an ASDF installable library

**Best For:** Adding simple word-correction to a Lisp program.

**Upstream:** [Project source](https://github.com/RobBlackwell/spellcheck)

**ocicl recipes:** [spellcheck](https://github.com/ocicl/spellcheck/blob/master/README.org)

**ocicl registry names:** `spellcheck`

---
