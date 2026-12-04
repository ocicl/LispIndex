# Text: NLP

15 libraries

---

## cl-inflector

**System Name:** `cl-inflector`

**Purpose:** Easily pluralize and singularize English and Portuguese words.

**Why Use It:**
- **Pluralization**: Convert words to plural form
- **Singularization**: Convert words to singular form
- **ActiveSupport Port**: Port of Ruby ActiveSupport Inflector
- **Multiple Languages**: English and Portuguese support
- **User Messages**: Great for generating grammatically correct user messages

**Best For:** Applications displaying user-facing messages with correct pluralization.

**ocicl recipes:** [cl-inflector](https://github.com/ocicl/cl-inflector/blob/master/README.org)

**ocicl registry names:** `cl-inflector`

---


## cl-langutils

**System Name:** `langutils`

**Purpose:** Natural language processing toolkit for structured text analysis.

**Why Use It:**
- **NLP Toolkit**: String tokenization, POS tagging, phrase chunking
- **Tokenization**: Separate punctuation from word tokens
- **POS Tagging**: Part-of-speech tagging
- **Phrase Chunking**: Extract phrases from text
- **Lemmatization**: Find root forms of words
- **Stopword Detection**: Identify syntactic combinator words
- **Porter Stemmer**: Includes Porter stemming algorithm

**Best For:** Natural language processing and text analysis applications.

**ocicl recipes:** [cl-langutils](https://github.com/ocicl/cl-langutils/blob/master/README.org)

**ocicl registry names:** `langutils`

---


## cl-apertium-stream-parser

**System Name:** `cl-apertium-stream`

**Purpose:** Parser and generator for Apertium linguistic stream format.

**Why Use It:**
- **Apertium Integration**: Parse Apertium machine translation stream format
- **Bidirectional**: Both parse-stream and to-stream functions for round-tripping
- **Lexical Unit Parsing**: Extracts linguistic forms, tags, and invariable parts
- **PEG Parser**: Uses esrap for robust parsing
- **Structured Output**: Returns structured data with flags, forms, tags, and unparsed sections

**Best For:** Natural language processing applications, machine translation pipelines, and linguistic analysis tools using Apertium.

**Note:** Apache-2.0 license. Depends on esrap and cl-ppcre. Designed for Apertium linguistic data format.

**ocicl recipes:** [cl-apertium-stream-parser](https://github.com/ocicl/cl-apertium-stream-parser/blob/master/README.org)

**ocicl registry names:** `cl-apertium-stream`

---


## cl-mecab

**System Name:** `cl-mecab`

**Purpose:** Common Lisp binding for MeCab Japanese morphological analyzer.

**Why Use It:**
- **Japanese NLP**: Morphological analysis of Japanese text
- **Part-of-Speech Tagging**: Detailed grammatical information
- **Reading Information**: Hiragana and katakana readings
- **Flexible API**: with-mecab macro for scoped usage or global load-tagger
- **MeCab Integration**: Uses industry-standard MeCab analyzer

**Best For:** Japanese language processing, text analysis, NLP applications, kanji reading extraction.

**Note:** Requires MeCab to be installed. Licensed under LLGPL.

**ocicl recipes:** [cl-mecab](https://github.com/ocicl/cl-mecab/blob/master/README.org)

**ocicl registry names:** `cl-mecab`

---


## cl-sentiment

**System Name:** `cl-sentiment`

**Purpose:** Sentiment analysis using the AFINN-111 word list.

**Why Use It:**
- **Sentiment Analysis**: Analyze emotional tone of text
- **AFINN-111 Dataset**: Based on validated sentiment word scores
- **Twitter-Optimized**: Particularly suited for social media text
- **Comparative Scores**: Returns both absolute and comparative sentiment
- **Simple API**: Easy initialization and analysis functions

**Best For:** Social media analysis, text mining, opinion detection, tweet sentiment.

**Note:** AFINN data under ODbL v1.0. Library itself is public domain.

**ocicl recipes:** [cl-sentiment](https://github.com/ocicl/cl-sentiment/blob/master/README.org)

**ocicl registry names:** `cl-sentiment`

---


## cl-wordcut

**System Name:** `cl-wordcut`

**Purpose:** Word segmentation for ASEAN languages (Thai, Lao, Khmer).

**Why Use It:**
- **Southeast Asian Support**: Specialized for languages without word boundaries
- **Multiple Languages**: Thai, Lao, and Khmer (Cambodian) support
- **Dictionary-Based**: Uses language-specific word dictionaries
- **Bundle Dictionaries**: Includes tdict-std.txt, laowords.txt, khmerwords.txt
- **Simple API**: Load dictionary, create wordcut instance, segment text

**Best For:** Natural language processing, text analysis, ASEAN language applications, content processing.

**Note:** Essential for processing Thai, Lao, and Khmer text which lack explicit word separators.

**ocicl recipes:** [cl-wordcut](https://github.com/ocicl/cl-wordcut/blob/master/README.org)

**ocicl registry names:** `cl-wordcut`

---


## oneliner

**System Name:** `cl-oneliner`

**Purpose:** Summarize text with a one-liner.

**Why Use It:**
- **Text Summarization**: Generate one-line summaries from text
- **Sentence Extraction**: Extract key sentences
- **Text Processing**: Uses split-sequence and cl-ppcre
- **Simple API**: Straightforward text summarization
- **Testing**: Includes lisp-unit tests
- **Lightweight**: Minimal dependencies

**Best For:** Generating quick summaries or headlines from longer text blocks in text processing applications.

**ocicl recipes:** [oneliner](https://github.com/ocicl/oneliner/blob/master/README.org)

**ocicl registry names:** `cl-oneliner`

---


## cl-conllu

**System Name:** `cl-conllu`

**Purpose:** Tool for working with conllu files in CL.

**Upstream:** [Project source](https://github.com/own-pt/cl-conllu)

**ocicl recipes:** [cl-conllu](https://github.com/ocicl/cl-conllu/blob/master/README.org)

---


## cl-double-metaphone

**System Name:** `cl-double-metaphone`

**Purpose:** A pure Common Lisp implementation of Lawrence Philips’ Double Metaphone phonetic encoding algorithm.

**Why Use It:**
- **Phonetic Keys**: Encodes words by how they sound and returns primary and secondary keys
- **Reference Compatible**: Aims for complete compatibility with the reference C version, tested with over a hundred English homophone pairs
- **No Dependencies**: Needs only ANSI Common Lisp
- **Use Cases**: README lists fuzzy matching, deduplication, record linkage and genealogy research

**Best For:** Fuzzy matching of English names and words by pronunciation.

**Upstream:** [Project source](https://github.com/dancamper/cl-double-metaphone)

**ocicl recipes:** [cl-double-metaphone](https://github.com/ocicl/cl-double-metaphone/blob/master/README.org)

**ocicl registry names:** `cl-double-metaphone`

---


## cl-nlp

**System Names:** `cl-nlp`, `cl-nltk`, `cl-nlp-contrib`, `cl-nlp-api`, `coursera-nlang`

**Purpose:** Common Lisp NLP toolset.

**Why Use It:**
- **NLP Pipelines**: Aims to support constructing arbitrary NLP pipelines
- **Utility Layer**: Tools for preparing text and corpora, basic language modelling and machine learning training algorithms
- **Treebank Access**: Provides easy access to treebanks
- **Teaching Goal**: Intended as a framework for teaching NLP concepts

**Best For:** Contributors and researchers experimenting with NLP in Common Lisp.

**Note:** Not production-ready; the README warns to expect bleeding-edge instability.

**Upstream:** [Project source](https://github.com/vseloved/cl-nlp)

**ocicl recipes:** [cl-nlp](https://github.com/ocicl/cl-nlp/blob/master/README.org)

---


## sparser

**System Name:** `sparser`

**Purpose:** A natural language understanding system for English.

**Why Use It:**
- **Information Extraction**: Rule-based language text analysis system for high-precision information extraction
- **Chart Parser**: Bottom-up, phrase-structure-based chart parser optimized for semantic grammars and partial parsing
- **Configurable Toolkit**: Parameters select configurations such as TF/IDF tabulator or ontology induction engine
- **Continuous Operation**: Designed for operation over document sets of arbitrary number and length

**Best For:** Extracting structured information from large volumes of natural-language text.

**Upstream:** [Project source](https://github.com/ddmcdonald/sparser)

**ocicl recipes:** [sparser](https://github.com/ocicl/sparser/blob/master/README.org)

**ocicl registry names:** `sparser`

---


## stem

**System Name:** `stem`

**Purpose:** Word stemming for Common Lisp.

**Upstream:** [Project source](https://github.com/hanshuebner/stem)

**ocicl recipes:** [stem](https://github.com/ocicl/stem/blob/master/README.org)

**ocicl registry names:** `stem`

---


## tagger

**System Name:** `tagger`

**Purpose:** The Xerox part-of-speech tagger for Common Lisp.

**Why Use It:**
- **POS Tagger**: Release 1.2 of the Xerox Part-of-Speech tagger
- **String Tagging**: `tag-analysis:tag-string` tags the words of a sentence
- **Ambiguity Classes**: Output tags carry the arity of the ambiguity class from the lexicon

**Best For:** Part-of-speech tagging of English text from Lisp.

**Upstream:** [Project source](https://github.com/g000001/tagger)

**ocicl recipes:** [tagger](https://github.com/ocicl/tagger/blob/master/README.org)

**ocicl registry names:** `tagger`

---


## ttt

**System Name:** `ttt`

**Purpose:** A tree transduction language for transforming s-expression trees.

**Why Use It:**
- **Tree Transduction**: Maps between tree structures expressed as s-expressions
- **Regex For Trees**: Fills the same role for trees that regex does for strings
- **Pattern Matching**: Matches single pattern expressions against trees and rewrites them
- **Maintained Fork**: Maintained primarily for SBCL, with a few added keyword arguments and utilities

**Best For:** Best for pattern-based rewriting of s-expression trees, such as syntactic and semantic processing of language data.

**Upstream:** [Project source](https://github.com/genelkim/ttt)

**ocicl recipes:** [ttt](https://github.com/ocicl/ttt/blob/master/README.org)

**ocicl registry names:** `ttt`

---


## wordnet

**System Name:** `wordnet`

**Purpose:** Common Lisp interface to WordNet - modernized.

**Why Use It:**
- **WordNet Interface**: Common Lisp interface to the WordNet lexicographic database
- **Local Data**: Works with the WordNet database files downloaded from Princeton

**Best For:** Best for querying WordNet lexical data from Common Lisp.

**Note:** The WordNet database must be downloaded separately.

**Upstream:** [Project source](https://github.com/phoe/wordnet)

**ocicl recipes:** [wordnet](https://github.com/ocicl/wordnet/blob/master/README.org)

**ocicl registry names:** `wordnet`

---
