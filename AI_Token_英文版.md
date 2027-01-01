# A Complete Guide to AI Token (Beginner's Detailed Version)

## General Catalogue

- [A Complete Guide to AI Token (Beginner's Detailed Version)](#a-complete-guide-to-ai-token-beginners-detailed-version)
  - [General Catalogue](#general-catalogue)
  - [Table directory](#table-directory)
  - [Guide](#guide)
  - [How to read this article](#how-to-read-this-article)
- [Part I: Token: The Unit of Measurement for Language Models](#part-i-token-the-unit-of-measurement-for-language-models)
  - [1.1 What is a Token](#11-what-is-a-token)
  - [1.2 Why is word Segmentation Necessary](#12-why-is-word-segmentation-necessary)
  - [1.3 Word Segmentation Algorithm: Complete Principle of BPE](#13-word-segmentation-algorithm-complete-principle-of-bpe)
    - [1.3.1 Algorithm Steps](#131-algorithm-steps)
    - [1.3.2 A verifiable example](#132-a-verifiable-example)
    - [1.3.3 Word segmentation during reasoning](#133-word-segmentation-during-reasoning)
  - [1.4 Word segmentation algorithm: WordPiece](#14-word-segmentation-algorithm-wordpiece)
  - [1.5 Word segmentation algorithm: Unigram LM](#15-word-segmentation-algorithm-unigram-lm)
    - [1.5.1 Algorithm Steps](#151-algorithm-steps)
    - [1.5.2 Comparison with BPE](#152-comparison-with-bpe)
  - [1.6 Word Segmentation tool: SentencePiece](#16-word-segmentation-tool-sentencepiece)
  - [1.7 byte-level BPE](#17-byte-level-bpe)
  - [1.8 Vocabulary Design and Special Tokens](#18-vocabulary-design-and-special-tokens)
  - [1.9 Detailed Explanation of Mainstream Word Segmentators](#19-detailed-explanation-of-mainstream-word-segmentators)
  - [1.10 Conversion between Text and Token](#110-conversion-between-text-and-token)
    - [1.10.1 Conversion Example](#1101-conversion-example)
    - [1.10.2 Estimation Method](#1102-estimation-method)
    - [1.10.3 Precise Counting Code Example](#1103-precise-counting-code-example)
  - [1.11 Which tokens will be consumed in one request](#111-which-tokens-will-be-consumed-in-one-request)
  - [1.12 Tokens and Costs](#112-tokens-and-costs)
    - [1.12.1 Basic Billing Model](#1121-basic-billing-model)
    - [1.12.2 The Impact of Caching on Costs](#1122-the-impact-of-caching-on-costs)
    - [1.12.3 Key Points of Cost Optimization](#1123-key-points-of-cost-optimization)
  - [1.13 Tokens and Performance](#113-tokens-and-performance)
    - [1.13.1 Two Stages of delay](#1131-two-stages-of-delay)
    - [1.13.2 Computational Load and Complexity](#1132-computational-load-and-complexity)
    - [1.13.3 Video Memory Usage](#1133-video-memory-usage)
  - [1.14 The Influence of word segmentation on Model Behavior](#114-the-influence-of-word-segmentation-on-model-behavior)
- [Part II: Deep Dive into Word Segmentation Engineering](#part-ii-deep-dive-into-word-segmentation-engineering)
  - [2.1 The complete training process of the tokenizer](#21-the-complete-training-process-of-the-tokenizer)
  - [2.2 The Role of Pre-segmentation Words](#22-the-role-of-pre-segmentation-words)
  - [2.3 Selection of Vocabulary Size](#23-selection-of-vocabulary-size)
  - [2.4 Challenges of Multilingual Word Segmentation](#24-challenges-of-multilingual-word-segmentation)
  - [2.5 Design of Special Tokens](#25-design-of-special-tokens)
  - [2.6 Consistency between the tokenizer and the model](#26-consistency-between-the-tokenizer-and-the-model)
  - [2.7 Boundary Issues of Word Segmentation](#27-boundary-issues-of-word-segmentation)
- [Part III: Implementing a Word Segmenter from Scratch](#part-iii-implementing-a-word-segmenter-from-scratch)
  - [3.1 Data Structure](#31-data-structure)
  - [3.2 Statistical symbols pair frequency](#32-statistical-symbols-pair-frequency)
  - [3.3 Execution of Merge](#33-execution-of-merge)
  - [3.4 Complete training cycle](#34-complete-training-cycle)
  - [3.5 Segmentation of new words](#35-segmentation-of-new-words)
  - [3.6 Running Examples](#36-running-examples)
  - [3.7 The gap from the real word segmenter](#37-the-gap-from-the-real-word-segmenter)
- [The fourth example of Token Counting and Cost Calculation](#the-fourth-example-of-token-counting-and-cost-calculation)
  - [4.1 Token Counting Example](#41-token-counting-example)
    - [4.1.1 Differences in counting among different languages](#411-differences-in-counting-among-different-languages)
    - [4.1.2 Token details of a single agent request](#412-token-details-of-a-single-agent-request)
  - [4.2 Cost Calculation Example](#42-cost-calculation-example)
    - [4.2.1 Scenarios without cache](#421-scenarios-without-cache)
    - [4.2.2 Scenarios with caching](#422-scenarios-with-caching)
    - [4.2.3 The Impact of Cache Write Costs](#423-the-impact-of-cache-write-costs)
- [Article Five: Common Methods for Reducing Token Overhead](#article-five-common-methods-for-reducing-token-overhead)
  - [5.1 Cost Equation and Optimized Leverage](#51-cost-equation-and-optimized-leverage)
  - [5.2 Input Simplification: Template, wording and instruction deduplication](#52-input-simplification-template-wording-and-instruction-deduplication)
  - [5.3 Compression and Dynamic Selection of Few-Shot Examples](#53-compression-and-dynamic-selection-of-few-shot-examples)
  - [5.4 Cache Hit Optimization: Stabilize duplicate content at the prefix](#54-cache-hit-optimization-stabilize-duplicate-content-at-the-prefix)
  - [5.5 Slimming down the search end: Scarce but accurate evidence](#55-slimming-down-the-search-end-scarce-but-accurate-evidence)
  - [5.6 Output Control: Press the generated Token to the necessary length](#56-output-control-press-the-generated-token-to-the-necessary-length)
  - [5.7 Budget Control of Tokens in the Reasoning Process](#57-budget-control-of-tokens-in-the-reasoning-process)
  - [5.8 Model Classification and Routing](#58-model-classification-and-routing)
  - [5.9 Incremental Update and Differential Injection](#59-incremental-update-and-differential-injection)
  - [5.10 Batch Processing and self-deployment prefix reuse](#510-batch-processing-and-self-deployment-prefix-reuse)
  - [5.11 Monitoring, Accounting and Budgeting Guardrails](#511-monitoring-accounting-and-budgeting-guardrails)
  - [5.12 Structural Clipping and Hard Prompt Compression](#512-structural-clipping-and-hard-prompt-compression)
  - [5.13 Soft Tips and Compression Embedding](#513-soft-tips-and-compression-embedding)
  - [5.14 Answer-level Caching: Exact Matching and Semantic Caching](#514-answer-level-caching-exact-matching-and-semantic-caching)
  - [5.15 Context Savings on the agent system side](#515-context-savings-on-the-agent-system-side)
  - [5.16 Token Efficiency of Model and Tokenizer selection](#516-token-efficiency-of-model-and-tokenizer-selection)
  - [5.17 Unified Comparison Table of All Token-saving Methods](#517-unified-comparison-table-of-all-token-saving-methods)
  - [5.18 Quantitative basis for representative methods](#518-quantitative-basis-for-representative-methods)
  - [5.19 Implement priorities and common anti-patterns](#519-implement-priorities-and-common-anti-patterns)
  - [5.20 Comprehensive Example: Cost Optimization Path of a RAG System](#520-comprehensive-example-cost-optimization-path-of-a-rag-system)
- [Article 6: Detailed Explanation and Analysis of Terminology](#article-6-detailed-explanation-and-analysis-of-terminology)
  - [6.1 Detailed Explanation of Word Segmentation and Measurement Nouns](#61-detailed-explanation-of-word-segmentation-and-measurement-nouns)
  - [6.2 Tokens and Bytes, Characters](#62-tokens-and-bytes-characters)
  - [6.3 Prompt Words and Token Costs](#63-prompt-words-and-token-costs)
  - [6.4 Evolution of Word Segmentation Methods](#64-evolution-of-word-segmentation-methods)
  - [6.5 Evolution of Vocabulary size](#65-evolution-of-vocabulary-size)
  - [6.6 Formulas related to word segmentation and measurement](#66-formulas-related-to-word-segmentation-and-measurement)
  - [6.7 Tokens and Word Segmentation Tools](#67-tokens-and-word-segmentation-tools)
  - [6.8 The position of word segmentation and measurement in the request process](#68-the-position-of-word-segmentation-and-measurement-in-the-request-process)
- [Appendix A: Misunderstandings Related to Tokens](#appendix-a-misunderstandings-related-to-tokens)
  - [A.1 Misunderstandings Related to Tokens](#a1-misunderstandings-related-to-tokens)
- [Appendix B: Token Estimation Card](#appendix-b-token-estimation-card)
  - [B.1 Token Estimation Card](#b1-token-estimation-card)
- [Appendix C: Declaration of Variable Numerical Caliber](#appendix-c-declaration-of-variable-numerical-caliber)
  - [C.1 Table of Variable Numerical Values](#c1-table-of-variable-numerical-values)
- [Appendix D: Study Checklist](#appendix-d-study-checklist)
  - [D.1 Study the checklist](#d1-study-the-checklist)
- [Appendix E: Quick Answers to 100 Questions](#appendix-e-quick-answers-to-100-questions)
  - [E.1 Token (1 to 15)](#e1-token-1-to-15)
- [Appendix F: Engineering Q&A and Self-Test Questions](#appendix-f-engineering-qa-and-self-test-questions)
  - [F.1 Engineering Q&A](#f1-engineering-qa)
  - [F.2 Self-test questions](#f2-self-test-questions)
- [Literature Section: Introduction to Literature on Token and Word Segmentation Research](#literature-section-introduction-to-literature-on-token-and-word-segmentation-research)
  - [L.1 Overview](#l1-overview)
  - [1.2 Foundational literature](#12-foundational-literature)
    - [[1] A New Algorithm for Data Compression (Gage, 1994)](#1-a-new-algorithm-for-data-compression-gage-1994)
    - [[2] Japanese and Korean Voice Search (Schuster & Nakajima, 2012)](#2-japanese-and-korean-voice-search-schuster--nakajima-2012)
    - [[3] Neural Machine Translation of Rare Words with Subword Units (Sennrich et al., 2016)](#3-neural-machine-translation-of-rare-words-with-subword-units-sennrich-et-al-2016)
    - [[4] Subword Regularization: Improving Neural Network Translation Models with Multiple Subword Candidates (Kudo, 2018)](#4-subword-regularization-improving-neural-network-translation-models-with-multiple-subword-candidates-kudo-2018)
    - [[5] SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer (Kudo & Richardson, 2018)](#5-sentencepiece-a-simple-and-language-independent-subword-tokenizer-and-detokenizer-kudo--richardson-2018)
    - [[6] Language Models are Unsupervised Multitask Learners (Radford et al., 2019)](#6-language-models-are-unsupervised-multitask-learners-radford-et-al-2019)
  - [1.3 Segmentation and Multilingual equity](#13-segmentation-and-multilingual-equity)
  - [L.4 Summary](#l4-summary)
  - [References](#references)
    - [L-1 A.1 Participle and representation](#l-1-a1-participle-and-representation)

## Table Directory

- Table 0-1 Overview of Token Themes
- Table 1-1 A verifiable example
- Table 1-2 Comparison with BPE
- Table 1-3 Vocabulary Design and Special Tokens
- Table 1-4 Detailed Explanation of Mainstream Word Segmentators
- Table 1-5 Conversion between Text and Token
- Table 1-6 Which Tokens are consumed in one request
- Table 2-1 Selection of Word List Size
- Table 2-2 Design of Special Tokens
- Table 3-1 Data Structures and Function Responsibilities for Teaching Implementation
- Table 4-1 Differences in Counting among Different Languages
- Table 5-1 Cost Equation and Optimized Leverage
- Table 5-2 Model Classification and Routing
- Table 5-3 Monitoring, Accounting and Budgeting Guardrails
- Table 5-4 Main routes of hard prompt compression
- Table 5-5 Number of Tokens for the Same Chinese Sentence under Different Tokenizers (Examples)
- Table 5-6 compares the characteristics, advantages, disadvantages and quantitative results of all token-saving methods
- Table 5-7 Quantitative Basis of Representative Token-saving methods
- Table 5-8 Implementation Priorities and Quality Risks
- Table 6-1 Segmentation and Measurement
- Table 6-2 Evolution of Vocabulary Size
- Table A-1 Misunderstandings Related to Tokens
- Table B-1 Token Estimation Card
- Table C-1 Table of Variable Numerical Values (with Dates and Sources Marked centrally)

## Guide

 A Token-themed guide for readers with no prior knowledge. Token (word element) is the basic unit for language models to read and write text, measure input and output, and calculate cost and capacity. This article focuses on the definition of Tokens, word segmentation algorithms, engineering implementation, precise counting, cost optimization, and related research literature, providing accurate definitions, verifiable mechanisms, and numerical examples.
 >
 The entire text does not use life-like metaphors but unfolds entirely through definitions, mechanisms, numerical examples, and engineering practices. Each professional term is briefly explained in parentheses when it first appears. The sixth article provides a complete analysis by category. Where specific figures and rates are involved, the standards should be indicated. Please refer to the latest official documents of the service provider.

 ---

## How to read this article

 This article is written for beginners and follows four conventions:

1. **Nouns are annotations.** When a professional term appears for the first time, a one-sentence explanation should be given immediately in parentheses. For example, "Token (word element, the smallest unit for the model to read and write text)".
2. **Definition first** For each concept, provide an accurate definition first, and then elaborate on the algorithm steps, numerical examples, and key points of the project.
3. **The principle can be verified.** Provide self-verifiable formulas and examples for key mechanisms (such as BPE merging, vocabulary design, Token counting, and request cost) to avoid merely giving conclusions.
4. **Separate detailed explanations from quick references** The sixth part provides detailed explanations and analyses of terms, while the appendix offers common misunderstandings, estimation cards, checklists, and quick answers to 100 questions, facilitating on-demand reference.

 Suggested reading sequence: First read the first article to establish the basic picture of Token and word segmentation, then read the second and third articles to delve into engineering implementation, followed by the fourth article to master counting and cost calculation, and the fifth article to learn methods to reduce Token overhead. The sixth article and the appendix are for reference only.

 ---

**Table 0-1 Overview of Token Themes**

| Theme | Definition | Key indicators | Corresponding chapter |
|------|------|----------|----------|
| Token (word element | The minimum unit for model reading and writing text, as well as the measurement standards for billing and capacity | Number of tokens, word segmentation efficiency | Part One, Part Six |
| Word segmentation algorithm | The rule for splitting text into tokens and mapping them to integer ids | Vocabulary size, compression ratio, multilingual efficiency | Part One, Part Two, Part Three |
| Precise counting | Count the number of tokens using the tokenizer that matches the target model | Input/output Token count | The First part, the Fourth Part |
| Cost and Delay | The number of tokens determines the input/output billing and the time consumption for pre-padding (processing input) and decoding (generating output) | Unit price, first Token delay, total cost | Part One, Part Four, Part Five |
| Token Overhead optimization | Reduce the billable tokens without sacrificing quality | Cache read ratio, cost per task | Article Five |
| Research context | The evolution from data compression algorithms to multilingual word segmentation fairness | Represent the paper and experimental conclusions | Literature Section |

 ---

# Part I: Token: The Unit of Measurement for Language Models

## 1.1 What is a Token

**Token (word element, the smallest unit for models to read and write text) ** It is the basic particle for large language models to process text. The original text has to go through **tokenizer (a tool that cuts text into tokens)** Divide and then map to ** Integer ID (the numeric number assigned to each Token)**Finally, convert it to ** Vector (a string of numbers, a data form used within a model to represent text)** Input into the model.

 The model does not directly process Chinese characters or letters; instead, it receives a string of Token numbers. The tokenizer is the necessary interface between the text and the model.

 The complete text input pipeline is as follows:

```text
Original textUnicode "String
   │
   ▼
Normalizationnormalization) : Uniform caseUnicode Standardize and remove redundant blanks
   │
   ▼
Pre-segmented wordpre-tokenizationCut out candidate segments by Spaces, punctuation marks, etc
   │
   ▼
Word segmentation algorithmBPE / WordPiece / Unigram LMCut the candidate fragments into the word list Token
   │
   ▼
Map to an integer IDEach Token Corresponding to a number in the word list
   │
   ▼
Add special features TokenSequence beginning, end, fill and other markers
   │
   ▼
Embedded layerembedding layer) : Integer ID Convert to a vector
   │
   ▼
"Sent in Transformer layer
```

 Two points that must be clarified:

1. **A Token is not equal to a word or phrase. ** It could be a complete word or an affix (a fragment added before or after a word to indicate grammatical meaning, such as in English)`un-`, `-ing` One Chinese character, one punctuation mark, or even just a few bytes (byte, the smallest unit of computer storage, one Chinese character usually occupies three bytes in UTF-8 encoding).
2. **Token is the de facto unit for billing and capacity counting. ** The input and output billing and context length limits of mainstream \*\* apis (Application Programming Interface, the channel through which programs invoke model services) are calculated based on tokens rather than characters.

## 1.2 Why is word Segmentation Necessary

 There are three reasons for the existence of word segmentation.

**First, reduce the size of the word list.** If the English vocabulary is based on complete words, it needs to include all word forms (such as.`run `, ` runs `, ` running `, ` ran `The scale will expand to hundreds of thousands or even more. Word segmentation breaks down words into reusable subwords (units between characters and words), for example` running `Disassemble` run `with` ing `, ` run `This part can be` runs `, ` runner` Equal reuse. The vocabulary list can thus be controlled at the level of tens of thousands.

**Second, handle unlogged words.** ** Unregistered words (OOV, Out-Of-Vocabulary, words not in the vocabulary list)** It cannot be represented under pure word-level word segmentation. Sub-word segmentation breaks down any word into combinations of known sub-words. Even when encountering words that have never been seen before, they can be split into legal sub-word sequences. Byte-level word segmentation further reduces the basic unit to 256 bytes, ensuring in principle that any Unicode character can be represented.

**Third, balance the sequence length and semantic density.** When the sequence is too long in units of characters, the amount of attention calculation increases by the square. The word list is too large in units of words, and rare words represent sparsity. Sub-word segmentation strikes a balance between the two: common words are grouped as a whole, while rare words are broken down into sub-words.

## 1.3 Word Segmentation Algorithm: Complete Principle of BPE

**BPE (Byte-pair Encoding, Byte Pair Encoding) ** It is currently the most mainstream word segmentation algorithm. Its core idea is: repeatedly merge the adjacent symbol pairs that occur most frequently in the corpus until the preset word list size is reached.

### 1.3.1 Algorithm Steps

 Given the size of the corpus and the target word list, the training process of BPE is as follows:

1. **Prepare the corpus** Divide the text into pre-segmented word units (such as by Spaces), and count the occurrence frequency of each word.
2. **Initialize the symbol set** Use a character (or byte) as the initial symbol. For example, words `low` Initialize to `l` ` o ` ` w`.
3. **Count the frequencies of adjacent symbol pairs** Traverse all the words in the corpus and count the occurrence times of each pair of adjacent symbols (weighted by the frequency of the words).
4. **Merge the highest frequency pair** Merge the adjacent symbol pairs that occur most frequently into a new symbol. For example `l` ` o `The most frequently occurring ones are merged into` lo `, ` low `"Change"` lo ` ` w`.
5. **Repeat steps 3 and 4** Until the word list size reaches the target or there are no pairs that can be merged.
6. **Record merging rules** Save the merging order of each step and apply the merging to the new text in the same order during reasoning.

### 1.3.2 A verifiable example

 Suppose there are two words and their frequencies in the corpus:

```text
low  : 5 time
lower: 3 time
newest: 2 time
wider : 2 time
```

 Initialization (split by character, with frequency attached):

```text
l o w        : 5
l o w e r    : 3
n e w e s t  : 2
w i d e r    : 2
```

 Statistical adjacent pair frequencies (weighted):

**Table 1-1 A verifiable example**

| Symbol pair | Location of appearance | Frequency |
| --- | -------------------- | --- |
| l o | low(5) + lower(3) | 8 |
| o w | low(5) + lower(3) | 8 |
| w e | lower(3) + newest(2) | 5 |
| e r | lower(3) + wider(2) | 5 |
| n e | newest(2) | 2 |
| e w | newest(2) | 2 |
| w i | wider(2) | 2 |
| i d | wider(2) | 2 |
| d e | wider(2) | 2 |
| e s | newest(2) | 2 |
| s t | newest(2) | 2 |

The highest frequency pair is `l o` with `o w`(Both are 8). **Draw rule** When the frequencies of multiple symbol pairs are the same, take the symbol pair that first appears when scanning from left to right in the word order of the corpus and from left to right within the word. Here ` l o`Prior to ` o w`It appears, so it is chosen ` l o`Merge into ` lo`. This rule is the same as the one in the training loop in Section 3.4 of Article 3 ` max` Achieve strict correspondence.

```text
lo w        : 5
lo w e r    : 3
n e w e s t  : 2
w i d e r    : 2
```

Re-count `lo w` The frequency is 8 (low 5 + lower 3), which becomes the highest frequency pair and is combined as `low` :

```text
low        : 5
low e r    : 3
n e w e s t  : 2
w i d e r    : 2
```

continue,`e r ` The frequency is 5 (lower 3 + wider 2), combined as`er` :

```text
low        : 5
low er     : 3
n e w e s t  : 2
w id er     : 2
```

Repeat this process until the word is expressed to the target size. It can be seen that `low`, ` er `Such high-frequency sub-words are retained, and` newest` It is still broken down into several sub-words.

### 1.3.3 Word segmentation during reasoning

One tree is obtained after the training is completed **Merge Rule table**. When segmenting new words, starting from the character sequence, apply each merge rule in the order trained: as long as the symbol pair to the left of a certain rule appears adjacent in the current sequence, the merge is executed. After processing all the rules, the remaining sequence of symbols is the Token of the word.

 This approach of "learning rules during training and applying them during reasoning" ensures that the word segmentation results of training and reasoning are consistent.

## 1.4 Word segmentation algorithm: WordPiece

**WordPiece (word piece, the internal algorithm name of Google) ** Used for BERT series models. It is similar to the overall framework of BPE (both are bottom-up merging), with the difference lying in the basis of the merging.

 BPE selects the symbol pair with the "highest occurrence frequency". WordPiece selects the symbol pair that "has the greatest likelihood improvement on the corpus after merging". Specifically, given the symbols A and B, the combined score is defined as:

```text
score = freq(A, B) / (freq(A) × freq(B))
```

Among them `freq(A, B)` It is the frequency at which A and B appear adjacent.`freq(A)` with `freq(B)` It is the frequency at which each appears separately. This ratio measures the "binding tightness" between A and B: if A and B almost always appear adjacent to each other and rarely appear alone, the ratio is large, indicating that they should be merged into one whole.

For WordPiece `##` Mark sub-words that are not at the beginning of a word. For example `tokenization` It may be cut into:

```text
token ##ization
```

Among them `##ization` This indicates that it is a suffix fragment following the previous sub-word, rather than an independent prefix. This marker enables the model to distinguish `tokenization`(One word) and ` token ization` (Two words).

## 1.5 Word segmentation algorithm: Unigram LM

**Unigram LM (Unigram Language Model) ** Opposite to the BPE direction: It is a top-down deletion algorithm. First, prepare a large set of candidate sub-words, and then gradually delete the sub-words with the smallest contribution until the size of the target word list is reached.

### 1.5.1 Algorithm Steps

1. **Initialize the candidate set** Generate a large number of candidate subwords from the corpus (such as all substrings whose length does not exceed a certain threshold) to form a large word list.
2. **Calculate the corpus likelihood under the current vocabulary list **: Use** EM algorithm (Expectation-Maximization, an expectation-maximization algorithm, a method for iteratively estimating probability parameters) ** Estimate the probability of each sub-word and calculate the likelihood (likelihood, the probability of the corpus appearing) of the entire corpus under this word list.
3. **Evaluate the impact of deletion** For each sub-word, calculate the decrease in the likelihood of the corpus after its deletion. The smaller the decline, the more "dispensable" this sub-word is.
4. **Delete the sub-words with the smallest contribution** Delete a certain proportion (such as 10% to 20%) of sub-words in ascending order of their influence.
5. **Repeat steps 2 to 4** Until the size of the word list reaches the target.

### 1.5.2 Comparison with BPE

**Table 1-2 Comparison with BPE**

| "Dimension" | BPE | Unigram LM |
| ---- | -------- | ----------------------------------- |
| Direction | Bottom-up merge | Delete from top to bottom |
| Objective | Greedy merge the highest frequency pair | Maximize corpus likelihood |
| Word segmentation result | Only certain | Multiple word segments and their probabilities can be provided |
| Probabilistic information | There is no explicit probability | Each sub-word carries a probability |
| Representative model | GPT Series | The unigram mode of T5, XLNet, and SentencePiece |

 Unigram LM can output multiple word segmentation schemes and their respective probabilities, which is useful in some scenarios (such as word segmentation uncertainty modeling); The result of BPE is unique and its implementation is simple, thus it is more widespread.

## 1.6 Word Segmentation tool: SentencePiece

**SentencePiece (Sentence block, Google's open-source word segmentation tool) ** It is an independent word segmentation library that supports two algorithms: BPE and Unigram LM. Its key feature is **Train directly from the original text without relying on pre-segmented words**.

Traditional word segmenters usually first use Spaces to segment words and then perform sub-word segmentation within the words. This brings about two problems: one is the reliance on the language's space rules (Chinese and Japanese do not have Spaces), and the other is the inability to handle Spaces themselves. SentencePiece treats the entire text (including Spaces) as a sequence of characters and replaces Spaces with a special symbol (such as.`▁` Make the process of scoring words language-independent.

For example, English sentences `I love NLP` It may be represented as: In SentencePiece

```text
▁I ▁love ▁N LP
```

`▁` Represent the Spaces between words and restore them to Spaces during decoding. This mechanism enables the same set of tools to handle multi-language corpora such as Chinese, English, Japanese and Korean simultaneously, and thus has been widely adopted by LLaMA, Qwen, T5 and others.

## 1.7 byte-level BPE

**Byte-level BPE (Byte-level BPE, a word segmentation scheme based on 256 bytes** It is a variant of BPE and is currently adopted by mainstream models (such as the GPT series, LLaMA, etc.).

 Its approach is to take the UTF-8 byte sequence of the text as the initial symbol instead of characters. There are a total of 256 possible byte values under UTF-8 encoding, so the base vocabulary is fixed at 256 symbols. Any Unicode character is composed of several bytes and can be represented.

**Advantages** :

- In principle, eliminate unregistered words. Any text can be split into bytes, and there are no characters that are not in the word list.
- The scale of the word list is controllable, and the basic symbols are fixed.

**Cost** :

- Non-ascii characters (Chinese characters, emojis) need to be split into multiple bytes first, and more tokens are consumed in the initial stage. A Chinese character occupies 3 bytes in UTF-8. If the merging is not sufficient, it may correspond to 3 tokens.
- After thorough training, common Chinese characters will be merged into a single Token, but rare characters and emojis may still occupy multiple tokens.

 This explains why Chinese usually consumes more tokens than English under byte-level BPE.

## 1.8 Vocabulary Design and Special Tokens

**vocabulary** It is the collection of all tokens recognized by the tokenizer. The vocabulary size of mainstream models ranges from tens of thousands to hundreds of thousands. For example, the GPT-2 vocabulary is 50,257, the LLaMA vocabulary is 32,000 (expandable), and some multilingual models have more than 100,000 word expressions.

 The size of the vocabulary list is a trade-off:

- **The larger the word list** A single word is more likely to form a block as a whole, with a shorter sequence, but the embedding layer has more parameters (word list size × hidden dimension), and the training of rare tokens is insufficient.
- **The smaller the word list** The sequence is longer, the computational load is greater, but the parameters are fewer, and each Token is trained more thoroughly.

In addition to ordinary tokens, the vocabulary list also includes several **special token (A reserved token with control significance)** :

**Table 1-3 Vocabulary Design and Special Tokens**

| Special Token | Full name | Function |
| -------- | --------------------- | ------------------------ |
| BOS | Beginning of Sequence | Mark sequence begins |
| EOS | End of Sequence | The marking sequence ends and the generation stops here |
| PAD | Padding | Complete sequences of different lengths to the same length to facilitate batch processing |
| UNK | Unknown | Represents unrecognizable symbols (rarely used in byte-level BPE) |
| MASK | Masking | The position where the marker is occluded in the mask language model |

 Special tokens are not included in the normal text content, but they may be counted as input tokens during the counting process, depending on the statistical criteria of the service provider.

## 1.9 Detailed Explanation of Mainstream Word Segmentators

 Different models use different tokenizers. Understanding the differences is helpful for estimating tokens and understanding behavioral differences.

**Table 1-4 Detailed Explanation of Mainstream Word Segmentators**

| Model series | Word segmenter | Algorithm | Characteristics of the scale of the vocabulary list |
| ------------- | --------------------- | ---------- | ----------- |
| GPT-2 / GPT-3 | Self-developed BPE | Byte-level BPE | 50,257 |
| GPT-4 and its successors | tiktoken (OpenAI's counting library) | Byte-level BPE variant | Subject to version changes, please refer to the official version |
| LLaMA | SentencePiece | BPE | 32,000 starts |
| BERT | WordPiece | WordPiece | Approximately 30,000 |
| T5 | SentencePiece | Unigram LM | About 32,000 |
| Qwen | Self-developed/SentencePiece | BPE | Multi-language optimization, with high efficiency in Chinese |
| DeepSeek | Self-developed | BPE | Optimized for both Chinese and English |

**Word segmentation efficiency for Chinese** The differences are obvious. Byte-level BPE is not friendly to Chinese. One Chinese character may account for 1 to 2 tokens. Word segmental devices optimized for Chinese (such as Qwen and DeepSeek) integrate common Chinese characters and phrases into blocks, making them more efficient. This means that the number of tokens for the same Chinese text on different models may vary by more than 50%, directly affecting the cost and the length of available context.

## 1.10 Conversion between Text and Token

 The converted values are for estimation only. The actual values shall be subject to the specific word segmenter.

**Table 1-5 Conversion between Text and Token**

| Text type | Approximate conversion | Explanation |
| ------- | -------------------------- | ----------------------------------------- |
| English | 1 Token ≈ 4 characters ≈ 0.75 words | Common words form blocks as a whole |
| Chinese | One Chinese character ≈ 1 to 2 tokens | The next Chinese character encoded in UTF-8 takes up 3 bytes |
| "Digital" | It is often segmented bit by bit or in groups | Such as `1234` It might be cut `1`/` 2 `/` 3 `/` 4 `or` 12 `/` 34` |
| Code/Punctuation | Faster consumption | Indentation, parentheses and symbols are often placed in separate blocks |
| Emoji | Usually 2 to 4 tokens | Multi-byte UTF-8 encoding |

### 1.10.1 Conversion Example

 Take a piece of Chinese as an example:

```text
Large language models process information in the context through attention mechanisms.
```

 This sentence contains 21 Chinese characters and 1 period, totaling 22 characters (including punctuation). Based on the estimation that 1 Chinese character ≈ 1.5 tokens, it is approximately 31 to 32 tokens. The actual count using a byte-level BPE tokenizer may reach over 40 tokens, while a tokenizer optimized for Chinese may approach 21 tokens.

 Take an English passage as an example:

```text
Large language models process information through attention mechanisms.
```

 This sentence consists of 71 characters (including 7 Spaces) and 8 words. Estimated by dividing the number of characters by 4, it is approximately 18 tokens; estimated by dividing the number of words by 0.75, it is about 11 tokens. In reality, it is usually between 10 and 15 tokens.

### 1.10.2 Estimation Method

- English is estimated by dividing the number of characters by 4.
- For Chinese, a conservative estimate is made at 1.5 times the number of characters (it can be raised to 2 times under byte-level BPE).
- For formal scenarios, use official word segmentators for precise counting, such as those of OpenAI `tiktoken` Ku, Hugging Face `transformers` The tokenizer corresponding to the model in the library.

### 1.10.3 Precise Counting Code Example

```python
import tiktoken

# Specify the encoding method corresponding to the model
enc = tiktoken.encoding_for_model("gpt-4")

text = "Large language models process information in the context through attention mechanisms."
tokens = enc.encode(text)
print("Token several:", len(tokens))
print("Token ID:", tokens)
print("Restore the text:", enc.decode(tokens))
```

 This code outputs the exact number of tokens of this text under the GPT-4 tokenizer, which is the most reliable counting method other than estimation.

## 1.11 Which tokens will be consumed in one request

 The tokens consumed in one question include:

- **system prompt (the first instruction for setting roles and rules for a model)**
- **user message (what you say)**
- **Dialogue history (all previous Q&A records)**
- **tool/Function definitions (tool schemas, descriptions that tell the model which external functions can be invoked)**
- **Model output (completion, the response generated by the model)**

 Among them, system prompts and tool definitions are hidden overhead - users do not input these words, but they are still included in the total number of tokens. In the scenario of an Agent (a program that can automatically invoke tools and complete tasks in multiple steps), the tool definition may amount to several thousand tokens, and the conversation history will also accumulate with each round.

 The Token composition of a typical agent request (example):

**Table 1-6 Which Tokens are consumed in one request**

| Components | Number of tokens | Explanation |
| ---- | ------- | -------------- |
| System prompt | 500 | Roles, rules, output formats |
| Tool Definition | 2,000 | The schema of 10 functions |
| Dialogue with History | 8,000 | The first 10 rounds of Q&A |
| Current problem | 100 | User input in this round |
| Input the total | 10,600 | Participate in pre-filling |
| Model output | 500 | This round of answers |
| In total | 11,100 | Billing basis |

 It can be seen that the 100 tokens actually input by the user account for less than 1% of the total, and the rest are hidden costs. This explains why the definition and historical length of control tools are crucial to cost.

## 1.12 Tokens and Costs

### 1.12.1 Basic Billing Model

 Mainstream apis price input tokens and output tokens separately, and output tokens are usually more expensive. Take a certain model as an example (sample price, actual price subject to the official):

```text
Input:¥0.003 / thousand TokenThat is 3 Yuan/million Token)
Output¥0.015 / thousand TokenThat is 15 Yuan/million Token)
```

 If a request takes in 10,600 tokens and outputs 500 tokens, the cost is:

```text
Input cost = 10,600 / 1000 × 0.003 = ¥0.0318
Output cost = 500 / 1000 × 0.015    = ¥0.0075
Total cost   = ¥0.0393
```

### 1.12.2 The Impact of Caching on Costs

 Input tokens that hit the cache are charged at a lower rate (cache hits refer to adjacent requests sharing the same prefix, and the service provider reads the cached intermediate result at a discounted price; reused tokens are called cache reads, and the uncovered part is called uncached input). If there is an 8,000 hit cache among the 10,600 input tokens in the above example (calculated at 0.1 times the normal input), then:

```text
Uncached input = 2,600 Token → 2.6 × 0.003  = ¥0.0078
Cache reading   = 8,000 Token → 8 × 0.0003   = ¥0.0024
Output       = 500 Token   → ¥0.0075
Total cost     = ¥0.0177
```

 Compared with the ¥0.0393 without cache, the cost is reduced by approximately 55%. This is precisely why long system prompts and stable tool definitions are suitable for caching.

### 1.12.3 Key Points of Cost Optimization

1. Streamline system prompts and tool definitions, and delete redundant descriptions.
2. Control the length of the conversation history and summarize or truncate it regularly.
3. Put stable content in the prefix to improve the cache hit rate.
4. Set an upper limit on the output length to avoid lengthy responses from the model.
5. When making Batch requests, consider the Batch API discount (usually there are additional discounts, subject to the official ones).

## 1.13 Tokens and Performance

### 1.13.1 Two Stages of delay

**prefill (The process by which the model reads and understands all the input)** The stage time consumption increases approximately linearly with the input length. The longer the input, the slower this stage will be.

**Decoding (the process by which a model generates responses Token by token)** Each stage outputs one Token at a time, and the total duration is directly proportional to the number of tokens output.

**The First Token Delay (TTFT, Time-to-First-Token, the Time from sending a request To receiving the first output Token)** It is mainly determined by pre-filling. Cache hits can skip the pre-padding of prefixes, significantly reducing TTFT.

### 1.13.2 Computational Load and Complexity

Standard **self-attention (the mechanism that enables each Token to interact with other tokens)** The complexity is **O(n²) ** (Read as "n squared", indicating that the computational load increases with the square of the length). When the context doubles, the amount of attention calculation increases approximately fourfold.

 More precisely, the main computational cost of a layer of self-attention is approximately:

```text
Attention score calculationn × n × d   (n Is the sequence lengthd For hidden dimensions
Weighted sum of values    n × n × d
Total:         about 2 × n² × d
```

 When n increases from 4,000 to 8,000 (doubling), the computational load increases from approximately 2 × 16M × d to 2 × 64M × d, quadrupling. This is the fundamental reason why long contexts are both expensive and slow.

### 1.13.3 Video Memory Usage

 The KV Cache (key-value cache, where the inference engine stores the attention key and value vector within a single request to avoid repeated computation) grows linearly with the sequence length and occupies video memory (graphics card memory). The larger the context window is, the higher the potential memory usage will be. This is also an important reason why the deployment cost of long context models is high.

## 1.14 The Influence of word segmentation on Model Behavior

 Word segmentation is not only an issue of efficiency but also affects the behavior of the model.

**Digital processing** Numbers are often partitioned bit by bit or in groups, making it difficult for the model to perform arithmetic operations precisely. For example `1234` If cut into `1`/` 2 `/` 3 `/` 4` The model cannot see the overall numerical value but only four independent numeric characters. This is one of the reasons why large models have weak arithmetic capabilities. Some improvement plans (such as grouping numbers into three digits) can improve this problem.

**Spelling and character tasks** If a word is cut into a single Token as a whole, the model has difficulty performing character-level operations (such as "How many letters does this word have?" or "Change the first letter to X"). Because the character information has been merged during word segmentation.

**Multilingual equity** Byte-level BPE is not friendly to non-Latin languages. The same piece of content may take up 100 tokens in English and 200 tokens in Chinese, which means that the effective context available to Chinese users is shorter and more costly. It is important to choose a tokenizer that is friendly to the target language.

**Boundary sensitivity** The information at the word segmentation boundaries may be weakened. For example, a word is cut `un` + ` happiness `Model pair` un` The handling of this negative prefix depends on whether it can be correctly identified.

 ---

 ---

# Part II: Deep Dive into Word Segmentation Engineering

 This article delves into the engineering implementation details of the word segmenter, supplementing the content not covered in the first article.

## 2.1 The complete training process of the tokenizer

 Training a BPE tokenizer typically involves the following steps:

1. **Corpus collection** Prepare representative texts covering the target language, field and format.
2. **normalization** Unify the Unicode format (such as NFC), upper and lower case, and whitespace characters. The normalization rules are written into the tokenizer configuration and must be consistent during inference.
3. **pre-tokenization** Use regular expressions to cut the text into candidate segments. GPT-2 regular expressions split by Spaces and punctuation, and retain Spaces attached to subsequent words.
4. **Build a word frequency table** Count the occurrence times of each candidate fragment.
5. **BPE merger ** Merge repeatedly according to the algorithm in the first article until the size of the target word list is reached.
6. **Add special tokens** Add reserved symbols such as BOS, EOS, and PAD.
7. **Export configuration** Save the word list and merge rules (e.g.)`vocab.json ` with`merges.txt`).

## 2.2 The Role of Pre-segmentation Words

 Pre-segmentation determines which characters can be merged across segments. The pre-segmentation regularization of GPT-2 is roughly as follows:

```text
's|'t|'re|'ve|'m|'ll|'d| ?\p{L}+| ?\p{N}+| ?[^\s\p{L}\p{N}]+|\s+(?!\S)|\s+
```

 The meaning of this regular expression:

- `'s `, `'t` Etc. : Separate common English abbreviations into separate blocks.
- `?\p{L}+` Optional space followed by a string of letters.
- `?\p{N}+` Optional space followed by a string of numbers.
- `?[^\s\p{L}\p{N}]+` Optional space followed by a string of non-alphanumeric symbols.
- `\s+` Blank character.

 Pre-segmentation ensures that the merge does not cross these boundaries. For example, Spaces are only attached to the following word and do not merge with the preceding word.

## 2.3 Selection of Vocabulary Size

 The size of the word list is the core decision in the design of the word segmenter. Take the GPT series as an example:

**Table 2-1 Selection of Word List Size**

| Version | Word list size | Explanation |
| ----- | --------- | ------------------------- |
| GPT-2 | 50,257 | 256 bytes + 50,000 merged + 1 special |
| GPT-3 | About 50,000 | Continue to use GPT-2 |
| GPT-4 | About 100,000 | Larger word list, multi-language optimization |

 The influence of word list size:

- **Sequence length** The larger the word list, the higher the probability of common words forming blocks as a whole, and the shorter the sequence.
- **Embedded parameters** The size of the word list × the hidden dimension. The larger the word list, the more parameters it has.
- **Training sufficiency** The larger the vocabulary, the fewer rare Token training samples there are, indicating that the quality may decline.
- **Multilingual coverage** Multilingual models require a larger vocabulary to accommodate characters and common words from different languages.

## 2.4 Challenges of Multilingual Word Segmentation

 Multilingual word segmentation faces several challenges:

**Character overwrite** Different languages use different writing systems (Latin, Kanji, kana, Cyrillic, Arabic). Byte-level BPE is based on bytes and can cover all characters, but the initial Token consumption for non-Latin characters is high.

**The corpus is unbalanced** The high proportion of English in the training corpus leads to English words being fully combined into blocks, while words of minority languages are split into multiple tokens. This leads to language inequality in Token efficiency.

**Word segmentation fairness** The number of tokens consumed by the same semantic content in different languages may vary by several times. This affects the cost and context utilization of multilingual applications.

 Improvement direction

- Increase the proportion of multilingual corpora.
- Use language-specific tokenizers.
- Adopt a byte-level scheme to ensure coverage while optimizing the merge rules.

## 2.5 Design of Special Tokens

 Special tokens occupy reserved positions in the word list and do not participate in the normal text word segmentation. Common designs

**Table 2-2 Design of Special Tokens**

| Token | Function | Timing of use |
| ------------ | ---- | ------------- |
| `<bos>` | Sequence begins | Input the beginning of the sequence |
| `<eos>` | Sequence ends | Generate a stop signal |
| `<pad>` | Fill | Batch process to complete the length |
| `<unk>` | Unknown | When it cannot be represented (byte level is rarely used) |
| `<mask>` | Mask | Mask language model pre-training |
| `<s>` `</s>` | Sentence boundary | Partial model |

Dialogue models also have role markers (such as.`<|user|>`, `<|assistant|>` It is used to separate conversation rounds. These markers will be learned by the model as structural signals.

## 2.6 Consistency between the tokenizer and the model

 A common mistake is to use different tokenizers for training and inference. This will lead to:

- Token ID misalignment: The same ID represents different tokens in different tokenizers.
- The meanings of special tokens are different: the BOS expected by the model does not match what is actually added.
- Inconsistent merging rules: The same text is split into different sequences.

 Therefore, when deploying a model, the tokenizer used during its training must be used in conjunction. Platforms such as Hugging Face will store the tokenizer along with the model and automatically match it when loading.

## 2.7 Boundary Issues of Word Segmentation

 Word segmentation boundaries can affect model behavior:

**Word form change**: `run `, ` runs `, ` running `If they are cut into different Token combinations, the model needs to learn their semantics separately. Shared subwords (e.g` run` It is helpful for generalization.

**Compound words** If Chinese compound words (such as "artificial intelligence") are broken down into single characters, the model needs to combine the semantics. If the whole is in blocks, the semantics can be directly used.

**Numbers and Units**: `100 yuan ` If cut into`100 `, ` yuan` The model can handle both numerical values and units separately. If the whole is in blocks, numerical information may be lost.

 ---

 ---

# Part III: Implementing a Word Segmenter from Scratch

 This article presents a complete implementation of the simplified BPE word segmenter, helping readers translate the algorithm principle from the first article into code. All the code is for teaching examples, demonstrating the core logic.

## 3.1 Data Structure

 The BPE tokenizer requires three core data structures:

1. **Word frequency table `vocab_freq`** Mapping from candidate fragments to occurrence frequency.
2. **Merge rules `merges`** An ordered list of symbol pairs, where the order is the priority of merging.
3. **Word list `vocab`** The final collection of all tokens.

**Table 3-1 Data Structures and Function Responsibilities for Teaching Implementation**

| Name | Type | Input or dependency | Output or function | Corresponding steps |
| ------------ | ---- | ------------------ | ---------------------------- | --------- |
| `vocab_freq` | Dictionary | Corpus word frequency table | Record the mapping from candidate fragments to frequencies | 21.1, 21.4 |
| `merges` | Ordered list | The highest frequency symbol pair selected in each round | Save the merge priority order | 21.1, 21.4 |
| `vocab` | "Collection" | All the merged fragments | Final Token collection | 21.1 |
| `get_stats` | Function | `vocab_freq` | Count the frequency of adjacent symbol pairs and maintain the insertion order | 21.2 |
| `merge_pair` | Function | Optimal symbol pair `vocab_freq` | Perform the merge and update the word frequency table | 21.3 |
| `train_bpe` | Function | Corpus word frequency table, number of merges | Iterative return `merges` with `vocab_freq` | 21.4 |
| `tokenize` | Function | New words `merges` | Apply the merging rules in the order of training to segment new words | 21.5 |

 The teaching implementation deliberately omits normalization, pre-segmentation, byte-level UTF-8 processing and priority queue optimization. The gap with the real word segmenter is shown at 3.7.

## 3.2 Statistical symbols pair frequency

```python
from collections import Counter

def get_stats(vocab_freq):
    """Count the frequencies of all adjacent symbol pairs (weighted by word frequency)"""
    pairs = Counter()
    for word, freq in vocab_freq.items():
        symbols = word.split()
        for i in range(len(symbols) - 1):
            pair = (symbols[i], symbols[i + 1])
            pairs[pair] += freq
    return pairs
```

Input `vocab_freq` The key is a sequence of symbols separated by Spaces, such as `"l o w"`. The function returns the total frequency of each adjacent symbol pair.

## 3.3 Execution of Merge

```python
def merge_pair(pair, vocab_freq):
    """Merge the specified symbol pairs in all words"""
    new_vocab = {}
    first, second = pair
    merged = first + second
    for word, freq in vocab_freq.items():
        symbols = word.split()
        result = []
        i = 0
        while i < len(symbols):
            if i < len(symbols) - 1 and symbols[i] == first and symbols[i + 1] == second:
                result.append(merged)
                i += 2
            else:
                result.append(symbols[i])
                i += 1
        new_vocab[" ".join(result)] = freq
    return new_vocab
```

 The function traverses all the words and replaces the specified symbol pairs that appear with the merged new symbols.

## 3.4 Complete training cycle

```python
def train_bpe(corpus, num_merges):
    # 1. Initialization: Split by character and count the word frequency
    vocab_freq = Counter()
    for word, freq in corpus.items():
        vocab_freq[" ".join(word)] = freq

    merges = []
    for _ in range(num_merges):
        pairs = get_stats(vocab_freq)
        if not pairs:
            break
        # 2. Take the symbol pair with the highest frequency; Take when the frequencies are the same pairs The key that appears first in the middle
        #    get_stats Insert keys from left to right in the word order of the corpus and within the word.Python The dictionary maintains the insertion order
        #    max Return the first maximum key when the values are the same, so it is the same as the first one 1.3.2 The draw rules for each section are strictly consistent
        best = max(pairs, key=pairs.get)
        # 3. Carry out the merger
        vocab_freq = merge_pair(best, vocab_freq)
        merges.append(best)
    return merges, vocab_freq
```

 This code fully implements the algorithm described in Section 1.3 of the first article: repeatedly merging the highest frequency symbol pairs.

## 3.5 Segmentation of new words

```python
def tokenize(word, merges):
    # Start from the characters
    symbols = list(word)
    # Apply each merge rule in the training sequence
    for pair in merges:
        first, second = pair
        result = []
        i = 0
        while i < len(symbols):
            if i < len(symbols) - 1 and symbols[i] == first and symbols[i + 1] == second:
                result.append(first + second)
                i += 2
            else:
                result.append(symbols[i])
                i += 1
        symbols = result
    return symbols
```

 When reasoning, the rules must be applied in the order of merging during training, which ensures the consistency between training and reasoning (the key point emphasized in 13.6).

## 3.6 Running Examples

```python
corpus = {"low": 5, "lower": 3, "newest": 2, "wider": 2}
merges, vocab = train_bpe(corpus, num_merges=4)
print("Merge rules:", merges)
print("Word segmentation 'lower':", tokenize("lower", merges))
```

 This example will output results consistent with the manual verification in Section 1.3.2 of the first article. Readers can run the verification themselves.

## 3.7 The gap from the real word segmenter

 The gap between teaching implementation and production of word segmenters:

- **The real word segmenter has normalization and pre-segmentation steps** (13.1, 13.2), the teaching implementation is omitted.
- **Byte-level implementation** Based on bytes, UTF-8 encoding needs to be processed.
- **Efficiency optimization** Truly implement the maintenance of symbol pair frequencies using priority queues to avoid re-counting each time.
- **Special Token processing** The actual implementation will insert tags such as BOS/EOS.
- **Parallelism and Caching** Production training processes terabyte-level corpora and needs to be implemented in a distributed manner.

 Understanding the teaching implementation is sufficient to master the core principles, and mature libraries should be directly used for production and application.

 ---

 ---

# The fourth example of Token Counting and Cost Calculation

 This article compiles the measurement methods covered in the previous six articles and provides a complete set of self-verification examples. All prices are for example only. The actual prices are subject to the latest official documents.

## 4.1 Token Counting Example

### 4.1.1 Differences in counting among different languages

 For the same semantic content, count the number of tokens under different tokenizers (example values, the actual number is subject to the specific tokenizer):

**Table 4-1 Differences in Counting among Different Languages**

| Text content | Number of characters | Byte-level BPE approximately represents tokens | Chinese optimized tokenizer approximately Token |
| ------------------ | --- | --------------- | -------------- |
| “Hello, world!” | 13 | 4 | 4 |
| "Artificial intelligence changes the world | 8 | 12 to 16 | 8 to 10 |
| Natural language processing is an important branch of artificial intelligence. | 16 | 24 to 32 | 16 to 20 |
| The price is ¥1,234.56. | 13 | 10 to 14 | 10 to 14 |

 It can be seen that the Token consumption of Chinese under byte-level BPE is approximately 1.5 to 2 times that of the Chinese optimized word segmenter.

### 4.1.2 Token details of a single agent request

 The configuration of a certain agent application is as follows:

- System prompt: 800 tokens
- Tool Definition: 12 tools, totaling 3,200 tokens
- Dialogue history: 15 rounds, cumulative 12,000 tokens
- Current issue: 120 tokens
- Reserved output: 2,000 tokens

 Input total (excluding output):

```text
800 + 3,200 + 12,000 + 120 = 16,120 Token
```

 With reserved output included, the required window capacity is:

```text
16,120 + 2,000 = 18,120 Token
```

 If the model is labeled with a window of 128K, it seems sufficient. However, if the dialogue history continues to grow to 100K, combined with the fixed overhead, it will approach the upper limit and a summary or truncation will need to be triggered.

## 4.2 Cost Calculation Example

### 4.2.1 Scenarios without cache

 Price: Input ¥0.003 per thousand tokens (3 yuan per million tokens), output ¥0.015 per thousand tokens (15 yuan per million tokens).

 A certain application processes 1,000 requests every day, with 16,120 tokens input and 500 tokens output each time.

```text
Single input cost = 16.12 × 0.003 = ¥0.04836
Single output cost = 0.5 × 0.015   = ¥0.0075
Single total     = ¥0.05586

Daily cost = 0.05586 × 1000 = ¥55.86
Monthly cost = 55.86 × 30     = ¥1,675.8
```

### 4.2.2 Scenarios with caching

 Suppose among the 16,120 input tokens, the system prompt and the tool definition (a total of 4,000 tokens) are fixed prefixes, hitting the cache. Cache reads are charged at 0.1 times.

```text
Uncached input = 12,120 Token → 12.12 × 0.003  = ¥0.03636
Cache reading   = 4,000 Token  → 4 × 0.0003     = ¥0.0012
Output       = 500 Token    → ¥0.0075
Single total   = ¥0.04506
```

 Monthly cost

```text
0.04506 × 1000 × 30 = ¥1,351.8
```

 Compared with the no-cache price of ¥1,675.8, it saves approximately ¥324 (about 19.3%) per month. The higher the proportion of fixed prefixes, the more savings there will be.

### 4.2.3 The Impact of Cache Write Costs

 The first request needs to be written to the cache, and the write is charged at 1.25 times. If there is one request at the beginning of each day to bear the write cost:

```text
First write 4,000 Token → 4 × 0.00375 = ¥0.015
```

 The additional daily write cost is only ¥0.015, which can be ignored compared to the total daily cost of ¥55.86. This verifies the judgment that the high rate of cache writes only occurs for the first time.

 ---

# Article Five: Common Methods for Reducing Token Overhead

 Starting from the cost equation, this article systematically summarizes the known token-saving methods at the input end, output end, inference chain, cache layer, agent system layer and model selection layer, totaling 35 types. A unified comparison table is provided on 5.17, and the quantitative basis of named studies is listed on 5.18. All calculation examples can be verified by yourself. All rate standards are marked as sample values and shall be subject to the latest official documents of the service provider.

## 5.1 Cost Equation and Optimized Leverage

 The billable Token of a single request consists of three segments:

`Total input = cached read + cached write + uncached input`

`The total cost = cache read × p_read + cache write × p_write + uncached input × p_in + output × p_out`

Among them `p_read` Read the unit price for the cache `p_write` Write the unit price for the cache `p_in` For the ordinary input unit price,`p_out` For the output unit price. Take the official pricing of the three companies in December 2026 as an example: Anthropic Claude cache reads are mainstream at 0.1 times the ordinary input, 0.05 times for Opus 5.5 and Sonnet 5.5, and 0.025 times for Fable 5.1/5.2 and Mythos 5.1/5.2. The write rate is 1.25 times for 5 minutes and 2 times for 1 hour. The reading of OpenAI GPT-5.6 and later models is 0.1 times (0.05 times for some GPT-6.x models), and the writing is 1.25 times after 30 minutes and 2.5 times after 12 hours. Google Gemini 4 offers an implicit cache read discount of 95% (0.05 times), Gemini 3 and 2.5 offer 90% (0.1 times), and Gemini 2 and earlier offer 75% (0.25 times). And it has been announced that starting from January 12, 2027, Gemini 4 cache writes will be charged at 1.25 times the base input price. The specific values, minimum prefix length and validity period shall be subject to the latest official documentation. From this, six types of non-overlapping levers can be derived:

**Table 5-1 Cost Equation and Optimized Leverage**

| "Leverage | Object of action | Typical effect |
|------|----------|----------|
| Reduce the input of tokens | Uncached input, cached write | Linearly reduce costs and pre-filling time |
| Improve cache hit rate | Cache reads replace uncached input | The hit portion is charged according to the read price |
| Shorten the output | Output Token | The output unit price is usually higher than the input and directly determines the generation duration |
| Reduce the number of calls | All four items | Reduce repetitive questioning and redundant steps |
| Model classification | `p_in ` with`p_out` | Use low-cost models for simple tasks |
| Reuse the calculation results | All four items | The same subproblem will no longer be requested repeatedly |

 The suggested optimization sequence is as follows: First, eliminate duplicate calls and invalid outputs (with no quality loss), then adjust the cache layout (with no semantic loss), and finally perform input compression and model degradation (with possible quality loss and need to be evaluated and verified).

## 5.2 Input Simplification: Template, wording and instruction deduplication

 The most common waste in prompt words comes from three categories:

1. **Repetitive constraint** The same format requirement or ban repeatedly appears in system prompts, developer prompts, and user prompts. The approach is to establish a single source of fact, concentrating the stability constraints on a fixed prefix and replacing the rest with short references.
2. **Lengthy character development and background build-up** Identity description unrelated to the task, company background, and long-form tone requirements. The approach is to rewrite according to the four elements of "clarity, specificity, given examples, and fixed patterns", and delete the modifiers that do not restrict the output.
3. **Fixed template text** Each request repeatedly outputs the format description and field explanation. The approach is to solidify the format into JSON Schema or structured output constraints, which are guaranteed by the interface layer, rather than describing each item in text.
4. **Prompt for anti-pattern cleaning** Anthropic pointed out in "Reducing Cost and Improving Performance with Claude Platform" (2026) that legacy instructions such as "be sure to check repeatedly" and "be as detailed as possible" can trigger redundant tool calls and repetitive reasoning; Removing such instructions reduces costs by approximately 9% and improves accuracy by about 2 percentage points on the customer service desk benchmark. After the model is upgraded, the prompt words should be re-audited and the patch-like constraints written for the capability deficiencies of the old model should be removed.

 A verifiable example: A customer service representative requested 1,800 tokens of the original prompt word, among which 640 tokens were repetitive format descriptions and role elaborations. After simplification, it is 1,160 tokens, saving 640 tokens per Token. Based on 10,000 calls per day and a regular input example price of 3 yuan per million tokens, approximately 19.2 yuan can be saved per day and about 576 yuan per month. If this prefix hits the cache simultaneously, the 640 tokens that were already charged at the read price will have their cost savings reduced accordingly, but the pre-fill time will still decrease.

## 5.3 Compression and Dynamic Selection of Few-Shot Examples

 few-shot examples (few-shot demonstrations, where several "input-output" pairs are given in the prompt to demonstrate the task format) often take up a lot of tokens. There are three optimization methods:

- **Example compression** Remove the redundant explanations in the example and only retain the necessary fields for the task; Huiqiang Jiang et al. in "LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models (arXiv:2310.05736) In EMNLP 2023, the budget controller and token-by-token compression were used in the example section, achieving approximately 20-fold compression on GSM8K with a performance loss of about 1.5 percentage points.
- **Dynamic example selection** Maintain a sample library and select only the 2 to 4 most relevant examples based on the similarity of the embedding (vector representation) of the current problem, rather than a fixed 20.
- **Example fixation** If the example set remains fixed, place it within a fixed prefix and repeatedly reuse it with cache hits, with the marginal cost approaching the cache read price.

## 5.4 Cache Hit Optimization: Stabilize duplicate content at the prefix

 The benefit of cache hits depends on the stability of the prefix. The executable rules are as follows:

1. **Fixed placement before, variable placement after** System instructions, role constraints, tool definitions, sample libraries, stable background prefixes; User input, timestamp, retrieval fragment, and session number with suffixes. Any dynamic field that appears in the prefix will render all subsequent fields invalid.
2. **Explicit breakpoint alignment** If the service provider supports cache breakpoints (a mechanism that marks the end position of the prefix), set the breakpoint at the end of stable content to reduce the coverage of "cache writes" to volatile content.
3. **The validity period matches the traffic** Anthropic offers two types of validity periods: 5 minutes and 1 hour. OpenAI has passed on GPT-5.6 and subsequent models `prompt_cache_options.ttl`"Provided `"30m"`(Default) and `"12h"` Two gears, passed on an earlier model `prompt_cache_retention`"Provided ` in_memory`(Idle for about 5 to 10 minutes to become invalid) and ` 24h` (Valid for up to 24 hours) Two gears. Short validity period writes have a low cost but are prone to expiration, while long validity period writes have a high cost but a longer reuse window. For high-frequency short-interval traffic, select a shorter validity period; for low-frequency prefixes that need to be reused across time periods, select a longer validity period. The specific tiers are subject to the latest official documentation.
4. **Routing affinity** Requests from the same session or the same tenant should be routed to the same region and the same backend instance as much as possible to avoid misses caused by inconsistent cache keys (cache keys, which are cache identifiers determined by elements such as the model, prefix content, and route).
5. **Preheating and Heartbeat** Before the peak period, initiate a request with the real prefix to complete the cache write, and refresh the long-validity cache at intervals to prevent the in-use prefix from expiring.

 A verifiable example: A certain application has a fixed prefix of 6,000 tokens, a variable suffix of 800 tokens, outputs 300 tokens, and is called 5,000 times a day. Let the ordinary input be 3 yuan per million tokens, the cache read be 0.3 yuan per million tokens (0.1 times, example value), the cache write be 3.75 yuan per million tokens (1.25 times, example value), and the output be 15 yuan per million tokens.

- No cache: Enter the fee =`(6,000 + 800) × 5,000 × 3 / 1,000,000 = 102` Yuan per day.
- Hit cache (write once per validity window, calculated as 20 Windows per day): Write fee =`6,000 × 20 × 3.75 / 1,000,000 = 0.45 ` Yuan per day Reading cost =`6,000 × 5,000 × 0.3 / 1,000,000 = 9 ` Yuan per day Uncached input =`800 × 5,000 × 3 / 1,000,000 = 12` Yuan per day The total is 21.45 yuan per day.
- Input side savings `102 − 21.45 = 80.55` Yuan per day, approximately 79.0%. The output cost is the same in both cases, so it is not included in the difference.

 Pay attention to two common mistakes: First, the same prompt word does not guarantee a hit and is affected by routing, validity period, cache key and capacity eviction. Secondly, if a dynamic Token is inserted into the prefix, all the subsequent content cannot be reused. Therefore, "only changing a small field" may also cause the hit rate to drop to zero.

## 5.5 Slimming down the search end: Scarce but accurate evidence

 The retrieval link is a major Token user for long document applications. Control measures ranked by returns:

1. **Limit top-k** Reduce the number of injected fragments from 20 to 5 to 8, and improve the accuracy of the first few bits in combination with the rearrangement model. Huiqiang Jiang et al. in "LongLLMLingua: "Changing and Enhancing LLMs in Long Context Scenarios via Prompt Compression" (arXiv:2310.06839 In ACL 2024, through problem-aware compression and document reordering, a performance improvement of up to 21.4% was achieved by applying approximately a quarter of the Token usage to NaturalQuestions, indicating that in most scenarios, "fewer but more accurate" is superior to "more and more diverse".
2. **Adjust the size of the blocks** If the block is too large, irrelevant content will be introduced; if it is too small, context and cross-sentence reference will be lost. The common starting point is 300 to 600 tokens, with adjacent blocks overlapping by 10% to 20%, and then adjusted according to the actual test of the task.
3. **Quote alternative full text** Only place the fragment number and key sentences in the window. Retrieve the complete original text as needed through the tool. It is applicable to scenarios such as contracts, legal provisions, and papers where the original text needs to be verified.
4. **Deduplication and merging** Multiple search results often highly overlap. Before injection, duplicate content can be directly eliminated by removing duplicates based on the similarity between the document ID and the text.
5. **Query rewriting is enabled as needed** HyDE (Luyu Gao et al., arXiv:2212.10496) and multiple queries add one model call, which is enabled only when the recall rate is insufficient; For high recall scenarios, it represents a net increase in cost.

## 5.6 Output Control: Press the generated Token to the necessary length

 The output unit price is usually higher than the input, and the output length directly determines the decoding duration. Control measures include:

- **"Settings `max_tokens` Upper limit** Provide clear upper bounds by task type (category 16 to 64, abstract 200 to 500, long article 1,000 to 2,000) to avoid unbounded generation.
- **Specify the structured short format** The requirement is to output JSON or a fixed template along with structured output constraints (constrained decoding, which restricts candidate tokens to only meet the preset syntax or Schema during generation), which is more quantifiable than "Please explain in concise language". At the same time, reduce retries caused by non-compliant formats.
- **stop sequences** Set a termination marker after the answer ends to prevent the model from continuing to add polite remarks or repetitive content.
- **Flow early stop** When the stream return detects that the answer is complete or the user has obtained the required information, it actively interrupts to save the remaining output Token.
- **Avoid repeated generation** Do not run multiple complete long outputs for the same request just to "select one from multiple". Low-cost screening needs to be conducted first, and then complete generation should be carried out for the few candidates.

## 5.7 Budget Control of Tokens in the Reasoning Process

 The Chain of Thought (where the model first outputs the intermediate reasoning steps and then provides the answer) will significantly increase the output of tokens. Jason Wei et al. in Chain-of-Thought Prompting Elicits Reasoning in Large Language Models (arXiv:2201.11903) The benefits of step-by-step reasoning for multi-step tasks were established in NeurIPS 2022, and it was also indicated that the cost is more intermediate tokens. There are three control methods:

1. **Switch on and off according to the task difficulty** Fact query, format conversion, and simple classification do not require long reasoning. Mathematics, code, and multi-hop analysis are only enabled.
2. **Limit the length of reasoning** Stipulate in the prompt words that "no more than 3 to 5 key steps should be listed", or set an upper limit on the thinking budget of the reasoning model.
3. **Control the number of samplings** self-consistency (taking the majority of answers through multiple samplings) press `k` Magnifying the output cost is only enabled when the accuracy rate of a single attempt is significantly insufficient and the task value is high enough, and a smaller one is preferred `k` (such as 3 or 5).
4. **Budget awareness and inference chain compression** : Tingxu Han et al. proposed TALE in "Token-Budget Aware LLM Reasoning" (ACL 2025 Findings, arXiv:2412.18547), which first estimates the Token Budget required for each question and then writes the budget into the prompt. The report saves an average of over 60% of inference tokens. This study also discovered the "Token elasticity" phenomenon, that is, when the budget is too tight, the model may not adhere to the constraints and instead output more tokens. Cong Jiang et al. in "Adaptive Entropy-sparing for Efficient Reasoning" (NeurIPS 2026, arXiv:2611.11901) used conditional Entropy to locate redundant verification segments and applied length penalties. The output was compressed by 52.9% and the accuracy was improved by 3.8 percentage points on DeepSeek-R1-Distill-Qwen-1.5B. Xia et al. 's TokenSkip (2025) and Kang et al.' s C3oT (2024) belong to the route of fine-tuning after compressing the inference chain. Implicit latent Thinking chains such as Coconut, CCoT, and Soft Thinking push reasoning into an implicit state, which can significantly reduce explicit tokens but lose the explainability of the process. Luyu Gao et al. In PAL: In "Program-aided Language Models" (ICML 2023, arXiv:2211.10435), the model generates Python programs and hands them over to the interpreter for calculation, replacing the lengthy natural language arithmetic steps with shorter text reasoning; The Program of Thoughts by Chen et al. (TMLR 2023, arXiv:2211.12588) employs the same division of labor. The applicable boundaries and quantification results of these methods are shown in 5.12, 5.17 and 5.18.

## 5.8 Model Classification and Routing

 Distributing traffic to models of different scales based on task complexity is one of the most effective ways to reduce unit costs:

**Table 5-2 Model Classification and Routing**

| Task type | Routing destination | Criterion |
|----------|----------|------|
| Classification, extraction, format verification, and simple rewriting | Small models or lightweight models | The output format can be verified and errors can be automatically detected |
| Regular Q&A, summaries, and general code completion | Mid-range model | There are clear reference answers or it can be evaluated automatically |
| Complex reasoning, cross-document synthesis, irreversible decision-making | High-end model | The cost of mistakes is high and requires in-depth reasoning |

 Routing implementation can adopt a two-level structure: first, use a small model for difficulty judgment or attempt to generate a small model first, and then use a validator (rule verification, answer consistency check, confidence threshold) to determine whether to upgrade to a higher-level model. The key constraint is to establish a traceable upgrade rate metric: if the upgrade rate is close to 100%, it indicates that the classification has failed, which instead increases the additional overhead of route calls.

## 5.9 Incremental Update and Differential Injection

 In multiple rounds of interaction, repeatedly injecting unchanged content is a common waste. Executable practices

- **Differential injection** Only add the newly added user input and the changed status field in this round to the request. The stable part remains in the fixed prefix and is overwritten by the cache.
- **Statification replaces the original historical text** For process-oriented tasks, structured state objects (which record task progress and key facts with fixed fields instead of stacking round-by-round texts) are used to replace round-by-round texts, reducing the historical length from O(rounds) to O(number of fields).
- **Conversation summaries and unstructured historical layering** After exceeding the threshold, compress the old rounds into summaries, and keep the original text for the new rounds.

## 5.10 Batch Processing and self-deployment prefix reuse

 Self-deployed inference services can further reduce the unit Token cost through system-level means:

- **Automatic prefix cache** Starting from v0.4.0 (March 2024), vLLM provides Automatic Prefix Caching, which is currently enabled by default for supported models and reuses the KV Cache by prefix hash.
- **Radix tree cache and cache-aware scheduling** : Lianmin Zheng et al. in "SGLang: RadixAttention was proposed in "Efficient Execution of Structured Language Model Programs" (arXiv:2312.07104, NeurIPS 2024). Maintaining the KV Cache with the shared prefix in the radix tree and combining it with LRU eviction and cache-aware scheduling reports a cache hit rate of 50% to 99% and a maximum throughput increase of 6.4 times. Its limitation is that greedy cache-aware scheduling may cause some requests to starve, and the benefits disappear when the prefix order is inconsistent.
- **Modular attention reuse** : Pratyush Gim et al. in "Prompt Cache In "Modular Attention Reuse for Low-Latency Inference" (arXiv:2311.04903, 2023), reusable prompt fragments are pre-cached to reduce the delay of the first Token with repeated prefixes.
- **continuous batching** Dynamically merge concurrent requests to enhance GPU utilization and spread out the computing cost per Token.
- **KV Cache eviction and merge ** Methods such as StreamingLLM, H2O, SnapKV, PyramidKV, and D2O retain key key-value states during inference based on attention scores or hierarchical density, and merge the information of some evicted tokens, reducing the memory usage of long context and increasing the concurrent scale. They act on the video memory and throughput levels without changing the number of billing tokens of the commercial API.
- **Batch API (cost lever, without reducing the number of tokens)** Mainstream service providers offer about 50% off the unit price for asynchronous batch processing that can tolerate delays of several hours. It reduces the cost of the same Token rather than the Token usage, making it suitable for offline evaluation, large-scale data annotation and periodic summarization.

 The above measures apply to the computing and video memory levels without changing the API billing standards. When building their own services, they directly reduce hardware costs, and when calling commercial apis, they indirectly benefit by reducing latency and increasing throughput.

## 5.11 Monitoring, Accounting and Budgeting Guardrails

 The following fields need to be recorded as requested to determine whether the optimization is truly effective:

**Table 5-3 Monitoring, Accounting and Budgeting Guardrails**

| Field | Purpose |
|------|------|
| Cache read/cache write/uncached input/output tokens | Split the expenses by official fields and check the bill |
| Hit rate = cache reads/total input | Monitor whether the prefix layout has been unintentionally damaged |
| Single request cost and single task cost | The true cost of multi-step tasks needs to be accumulated according to the complete process |
| The number of retries and the reasons for failure | Retrying for non-compliant formats will multiply the cost |
| Model gears and upgrade rates | Evaluate whether the model classification is effective |
| Compression ratio and downstream quality score | Prevent sacrificing accuracy for the sake of saving tokens |

 The guardrail Settings include: upper limit of Token per request, upper limit of daily budget per user, and abnormal growth alerts (such as continuous decline in hit rate, sudden increase in average input Token). All thresholds should be set based on the actual traffic baseline rather than directly applying empirical values.

## 5.12 Structural Clipping and Hard Prompt Compression

When the input contains a large number of search documents, tool outputs or historical messages, the benefits of manually simplifying the template are limited, and the content itself needs to be compressed. **prompt compression (shortening the input Token sequence while retaining the information required for the answer)** It is divided into two categories: hard prompts and soft prompts. The output of hard prompts is still natural language text and can be directly used in closed-source apis. The soft prompt output is a continuous vector and is only applicable to deployment forms where the internal representation of the model can be accessed. Li et al. presented this classification system in "Prompt Compression for Large Language Models: A Survey" (arXiv:2410.12388).

**Table 5-4 Main routes of hard prompt compression**

| Route | Mechanism | Representative method | Whether the text is retained word for word | Additional cost |
|------|------|----------|------------------|----------|
| Structural cutting | Use deterministic rules to remove empty fields, duplicate logs, blank Spaces and boilerplate text | Rule cleaning, tool result cleaning | is | Near zero |
| Filter-type compression | Delete low-information tokens based on self-information or confusion | SelectiveContext, LLMLingua series | No (It may produce telegraphic text) | A small model inference |
| Extractive compression | Select the original sentence or paragraph based on its relevance to the question | RECOMP extractive compressor | Yes (reserved part) | Sentence-level scoring or dual encoders |
| Generative compression | Rewrite the smaller model as a summary or concept set | RECOMP generative compressor, CompAct | No (Rewritten | A summary model call |
| Symbolization/minimization | Replace lengthy instructions with symbolic expressions or the smallest hints obtained through search | MetaGlyph, Prompt Minimization | no | Model adaptation verification or iterative search |

 Four types of practical approaches:

1. **Structural cutting** Priority execution. Logs, API responses, and tool outputs often contain a large number of empty fields, progress bars, and duplicate lines. These can be removed using rules, while retaining the code, numbers, digits, and references in the original text. After deletion, the category of the cropped content should be indicated in the prompt to prevent the model from misjudging the missing information.
2. **Filtering Token clipping ** Score according to information theory indicators. ** self-information (the negative logarithm of the probability of a certain Token appearing, the lower it is, the more predictable ** with ** perplexity (the average uncertainty of a language model regarding text)** Often used as an important agent: Yucheng Li et al. in "Compressing Context to Enhance Inference Efficiency of Large Language Models" (EMNLP 2023) In arXiv:2310.06201), SelectiveContext was proposed, which uses self-information to filter out redundant lexical units and aggregate them by noun phrases. Huiqiang Jiang et al. proposed LLMLingua (EMNLP 2023, arXiv:2310.05736), which uses a small model to calculate perplexity and combines it with a budget controller for hierarchical compression. LongLLMLingua (ACL 2024, arXiv:2310.06839) incorporates problem-aware scoring and document rearrangement to alleviate intermediate forgetting. LLMLingua-2 (Pan et al., ACL 2024 Findings) transformed compression into a binary classification task and trained the XLM-RoBERTa encoder with annotations distilled from GPT-4, achieving a speed improvement of 3 to 6 times compared to the previous generation. When using such methods, mandatory reserved vocabularies should be set for numbers, codes, legal provisions, and JSON key names to avoid disrupting precise semantics.
3. **Extractive and generative context compression** It is mainly used for retrieval enhancement generation. Fangyuan Xu et al. in "RECOMP: The extractive and generative compressors were implemented respectively in "Improving Retriretrieval -Augmented LMs with Compression and Selective Augmentation" (arXiv:2310.04408); Seoyoung Yoon et al. in "Compacting Long Context for Enhancing RAG with AMR-based Concept In Distillation (arXiv:2405.03085), concept nodes are extracted based on abstract semantic representations to compress supporting documents. Extractive retention of the original boundary is suitable for scenarios that require traceability. Generative compression has a higher compression ratio, but it may introduce the fabrication of a summary model.
4. **Symbolization and minimization hints** For the instruction section. For MetaGlyph (arXiv:2601.07354)`∈`, `⇒` Mathematical symbol encoding instructions report a Token reduction of 62% to 81% on eight models, but the fidelity of operators varies greatly among different models, with medium-sized open-source models approaching zero. Prompt Minimization (arXiv:2609.31505) uses three frameworks: zero-shot compression, context learning evolutionary search, and reinforcement learning fine-tuning to search for the minimum prompt. It points out that the compression benefits are mainly concentrated in the first few rounds of iterations, and the iterative search itself consumes tokens. Both routes need to undergo equivalence verification on the target model and should not be directly applied to high-risk clauses.

**The interaction between compression and prompt caching** It is the most easily overlooked constraint in engineering: prompt the cache to match byte by byte according to the prefix, and only by compressing the changed parts and caching the fixed parts can the benefits be accumulated. If the fixed prefixes that could have been cached are re-compressed every round, the cost of invoking the compression model and the cache write premium may exceed the savings. Conversely, the change in prefix bytes caused by compression will reset the cache hit rate to zero.

## 5.13 Soft Tips and Compression Embedding

**soft prompt compression (encoding long text into a small number of continuous vectors or special Token representations for direct reading by the model)** No readable text is generated. Usually, the document needs to be compressed into several compressed embeddings before being sent to the decoder. In "Learning to Compress Prompts with Gist Tokens" (NeurIPS 2023), Jesse Mu et al. proposed GIST, which compresses instructions into a small number of special tokens and reports a maximum compression of approximately 26 times. Alexandre Chevalier et al. proposed AutoCompressor in Adapting Language Models toCompress Contexts (arXiv:2305.14788) Recursively compress the long context into a summary vector; Tao Ge et al. proposed ICAE In "In-Context Autoencoder for Context Compression in a Large Language Model" (ICLR 2024) It is compressed by a LoRA encoder and then read by a frozen decoder. Hongzhang Cheng et al. In "xRAG: In "Extreme Context Compression for Retrieval-augmented Generation with One Token" (arXiv:2405.13792), the retrieval document embedding is mapped into the language model representation space by the projector. Compress the document to the level of a single Token.

The advantages of this type of method are high compression ratio, short sequence in the decoding stage, and low attention computational load `O(n²)` Reduced to approximately `O(nk + mk)` Among them `n` For the original length,`k ` To reduce the number of tokens,`m` (For generating length); The drawback is that it is necessary to access the model weights or train the compression encoder, which cannot be used in commercial apis that only provide text interfaces. Moreover, after the underlying model is upgraded, the encoder often needs to be retrained, posing risks of overfitting and task drift. Li et al. 's review (arXiv:2410.12388) lists catastrophic forgetting, model specificity, and compression overhead as the main limitations of soft cue methods. Therefore, soft prompt compression is suitable for self-deployment scenarios with highly repetitive inputs and affordable training costs.

## 5.14 Answer-level Caching: Exact Matching and Semantic Caching

The prompt for cache reuse is **The intermediate calculation state of the prefix ** Output still needs to be generated; The answer level cache is reused **Complete answer** When a hit occurs, the model call can be completely skipped, thus saving 100% of both input and output tokens.

- **Exact match cache** Using the standardized complete prompt (or question text) as the key, the hit condition is strict, and there is no risk of answering irrelevant questions. It is suitable for fixed FAQs, template-based queries, and offline batch processing deduplication.
- **semantic caching (converting queries into vectors and retrieving cached question-answer pairs based on semantic similarity)** It can cover issues with different wordings but the same intention. The GPTCache (NLP-OSS 2023 Workshop) open-sourced by the Zilliz team modularizes the embedded model, vector library, similarity evaluation, and LLM adapter. The project documentation sets the goal of reducing costs by approximately 10 times and accelerating response by about 100 times (project self-description, no unified benchmark attached). ContextCache (NeurIPS 2025) introduces two-stage retrieval of multi-round dialogue contexts on the basis of GPTCache. Compared with GPTCache, its accuracy is increased by 10.9% and its recall rate by 14.8%, and it avoids incorrect hits due to similar literal meanings but different contexts.

 The error of semantic caching comes from mishits: when the similarity threshold is too low, questions with different intentions will be mapped to the same answer, and the answer may be outdated or conflict with the user's context. Engineering constraints include: isolating cache keys by tenant and knowledge version, disabling timeliness and personalization issues, setting independent similarity thresholds for different businesses, and recording the source and version of hit answers. Compared with prompt caching, semantic caching does not rely on the prefix mechanism of service providers, but requires self-built vector indexes and invalidation strategies.

## 5.15 Context Savings on the agent system side

 The Token consumption of long-period agents not only comes from the length of a single prompt, but also from the accumulated tool output, failure records, and sub-task calls round by round. In "Effective Context Engineering for AI Agents" (2025), Anthropic defines the attention budget as a limited resource and presents four types of system-level approaches:

1. **Structured Notes and external overflow** The agent writes key progress, decisions, and status to a persistent file outside the context and reads them back when needed, avoiding leaving all history within the window. ContextPipe (arXiv:2609.00749) further persists large workpieces to the back end, retaining only light references (Spill) in prompts and triggering hierarchical compression by predicting context pressure.
2. **Toolset simplification and lazy loading** Tool definitions with overlapping functions or lengthy parameters will occupy a fixed prefix for a long time. Anthropic's official cost optimization guide suggests lazy loading `defer_loading` Low-frequency tools, keep them outside the cache prefix and append them only when the tool search hits; At the same time, regularly clean up the returned results of outdated tools.
3. **Sub-agent isolation and refined return** Assign sub-tasks with large retrieval volumes and numerous intermediate results to sub-agents with independent context Windows. The main agent only accepts refined summaries of approximately 1,000 to 2,000 tokens. This not only reduces the Token occupation of the main window but also avoids irrelevant intermediate results from interfering with the decision-making of the main task. The cost is that the sub-agent call itself still consumes tokens, and the summary may miss details.
4. **Cache-aware context assembly** Arrange the prompt components in ascending order of content volatility, concentrating stable content at the prefix and adding variable content at the end. Place cache breakpoints at the scope boundary. ContextPipe reports on the SWE-bench Pro Qutebrowser subset that the total Token volume is reduced by 31%, the number of model calls is reduced by 23%, and the response time is shortened by 9% compared with only append policies. The cost is a decrease in the hit rate of the KV cache. It indicates that there is a trade-off between dynamic compression and cache reuse.
5. **Self-compression timing** : Focus Agent (2026) enables the agent to invoke tools to save key discoveries as persistent knowledge blocks and trim the original history. It reported that the total usage on five context-intensive tasks in SWE-bench Lite decreased from 14.9 million to 11.5 million tokens (22.7%). The maximum savings for a single task can reach 57%, and the success rate remains the same within the sample. ACON (Microsoft, ICML 2026) reported a performance improvement of up to 46% for small models on long-cycle agent tasks by compressing and removing irrelevant information. Both belong to small samples or specific benchmark results, and re-evaluation is required when migrating to other tasks.

## 5.16 Token Efficiency of Model and Tokenizer selection

The number of tokens generated by the same text under different tokenizers varies significantly, so the selection itself is a kind of Token optimization. Aleksandar Petrov et al. based on FLORES-200 in "Language Model Tokenizers Introduce Unfairness Between Languages" (NeurIPS 2023) Measured by parallel corpora, GPT-4 `cl100k_base` The encoding length of the same content by the tokenizer varies by approximately 15 times among different languages, with Chinese being about 1.9 times that of English. The encoding length of some non-Latin characters in byte-level schemes also exceeds four times. Lee et al. in "Equity with Efficiency: An Empirical Study of Tokenizers for Multilingual Large Language Models (arXiv:2606.15044) compared Parity-aware BPE MYTE and Byte Latent Transformer indicate that compression efficiency and cross-language fairness can be taken into account.

**Table 5-5 Number of Tokens for the Same Chinese Sentence under Different Tokenizers (Examples)**

| Tokenizer/model | Vocabulary scale | Sample sentence: Number of tokens | Characteristics of Chinese encoding |
|--------------|----------|-----------------|--------------|
| GPT-2 (Byte-level BPE | 50,257 | 22 | Most Chinese characters are split into 2 to 3 bytes of tokens |
| GPT-4 `cl100k_base` | About 100,000 | 13 | Most commonly used Chinese characters are single-character tokens |
| GPT-4o `o200k` | About 200,000 | 6 | Merging of common phrases |
| Qwen2 | 151,643 | 5 | High-frequency Chinese phrases form blocks as a whole |
| DeepSeek-V2 | 100,000 | 5 | High-frequency Chinese phrases form blocks as a whole |

 The sample sentence is "Artificial intelligence is the future development direction" (12 Chinese characters); The values in the above table are from the comparison data of public tokenizers. The actual count varies with the version of the tokenizer. Engineering decisions should be based on the actual measurement of the official tokenizer. It should be noted that a finer division does not mean no returns at all: David Haslett in "Tokenization Changes Meaning in Large Language Models: Evidence from Chinese (*Computational Linguistics*, 2025) reports that when Chinese characters are split into multiple byte tokens, the model has a higher accuracy rate in recognizing shared semantic radicals; This conclusion is limited to the detailed tasks related to character shapes and cannot be used to infer that whole-word encoding is worse in overall Chinese language proficiency.

 From this, two selection rules can be derived: For scenarios where Chinese is the main language and cost is sensitive, the number of tokens per Chinese character of the Chinese optimization model or the word segmentation device should be measured first. However, switching models will simultaneously change capabilities, unit prices, and prompt cache keys. A comprehensive assessment must be made based on task quality and total cost, and decisions cannot be made solely based on the number of tokens. Model generational upgrades also carry the risk of Token inflation: The new tokenizer may increase the number of tokens for a specific language or code. A baseline comparison with the same task should be conducted before migration.

## 5.17 Unified Comparison Table of All Token-saving Methods

The following table summarizes 35 known methods by their functional layers. Two types of leverage need to be distinguished: **Directly reduce the number of tokens ** The method acts on the input, output or the number of calls; ** Reduce unit cost** The methods (such as model grading and batch API) do not change the number of tokens but reduce the cost for the same number of tokens, which have been separately marked in the table. The quantification result column only includes clear values given by named papers or official reports. Entries without public quantification are marked as "-". The baselines, indicators and scopes of different studies are inconsistent, and the values cannot be directly compared horizontally.

**Table 5-6 compares the characteristics, advantages, disadvantages and quantitative results of all token-saving methods**

| "Number" | Method | Function layer | Characteristics and Mechanisms | Advantages | Disadvantages and Risks | Applicable premises | Quantitative results (named report value/caliber) |
|------|------|--------|------------|------|------------|----------|----------------------------|
| 1 | Input end simplification and prompt auditing | Input | Remove repetitive constraints, lengthy elaboration and outdated instructions | Zero additional calls and reduced latency | Excessive compression will weaken the constraints | The prompt words can be audited manually or automatically | Anthropic Customer Service Work order Experiment (44 pieces, 6 prompt words): Switching to Opus 5.5 reduces costs by approximately 18% first $2.45→$ 2.02), indicating a further reduction of approximately 9% in audits $2.02→$ And the accuracy rate increased by 2.0 percentage points (90.0%→92.0%). The cost of editing system prompts in approximately 100k Token cache conversations is 25 to 50 times that of system messages in same-text conversations |
| 2 | Few-shot example compression and dynamic selection | Input | Take only the 2 to 4 most relevant examples based on similarity | Significantly reduce the overhead of fixed examples | Insufficient coverage of examples will reduce the accuracy rate | There are sample libraries and quality evaluations | LLMLingua (EMNLP 2023): GSM8K 5× / BBH 3× compression under 1-shot constraints, with EM slightly higher than full volume; At 20×, GSM8K EM −1.52 |
| 3 | Prompt for cache layout optimization | Input billing | Stable prefix, explicit breakpoint, TTL and route affinity matching | There is no semantic loss and the reading cost is low | The prefix of a dynamic field becomes invalid | The prefix is stable and has a high repetition rate | Anthropic's official pricing (2026-12): 0.1 times cache read is the mainstream, 0.05 times for Opus 5.5 / Sonnet 5.5, and 0.025 times for Fable 5.1/5.2 and Mythos 5.1/5.2. Write 1.25 times in 5 minutes and 2 times in 1 hour. OpenAI reads 0.1 times (0.05 times for some GPT-6.x), writes 1.25 times in 30 minutes and 2.5 times in 12 hours. Gemini 4 read 0.05 times, Gemini 3/2.5 0.1 times, Gemini 2 and earlier 0.25 times; Anthropic reports that Prompt Caching reduces costs by up to 90% and latency >2× |
| 4 | Search for top-k and block size tuning | Input | Limit the number of injected fragments and adjust the fragmentation and overlap | Simple to implement and stable returns | The recall rate may decline | There is still margin in the recall search | — |
| 5 | Retrieve the full text for deduplication and citation substitution | Input | Remove duplicates based on similarity, and only place the number and key sentence in the window | The original text can be retrieved as needed | A tool call is needed to retrieve the original text | The document needs to be traceable and retrievable from the outside | — |
| 6 | Output the upper limit and stop sequence | Output | `max_tokens` Termination marker, flow early stop | Directly lower the high unit price output | The upper limit being too low leads to the truncation of the answer | The output length distribution can be estimated | — |
| 7 | Structured output and constraint decoding | Output | JSON Schema and syntax constraints guarantee the format | Reduce retries for non-compliant formats | Complex constraints restrict expression | The output format can be predefined | SGLang (NeurIPS 2024, arXiv:2312.07104): Compressing finite state machines increases JSON constraint decoding throughput by approximately 1.5× to 1.6× |
| 8 | Avoid repeated generation and multiple-choice | Output/Call | First, conduct low-cost screening, and then fully generate a few candidates | Reduce the output by several times | The filter itself has errors | There is a demand for multi-candidate generation | — |
| 9 | The thinking chain switches by difficulty | Output | For simple tasks, answer directly; for multi-step tasks, enable reasoning | No additional training costs | Misjudging the difficulty affects the quality | Tasks can be classified according to rules | — |
| 10 | Token Budget Awareness Inference (TALE) | Output | Estimate the budget first and then prompt the model, or train and internalize the budget later | The report saves an average of over 60% of inference tokens | The tight budget has led to a "Token elasticity" rebound | The output of the reasoning model is lengthy | TALE-EP (Han et al., ACL 2025 Findings, arXiv:2412.18547): Output on GPT-4o-mini: 461.25→148.72 tokens (-67.7%), cost -59%, accuracy rate 83.75%→81.03%. GSM8K 84.46% vs CoT 81.35%; TALE-PT saves approximately 40% to 50% of tokens on GSM8K |
| 11 | CoT compression fine-tuning and length penalty | Output | TokenSkip, C3oT, AES, O1-Pruner, etc | The report output is halved and the accuracy rate can be improved | Training data and post-training resources are required | Self-deployed or fine-tunable models | AES (Jiang et al., NeurIPS 2026, arXiv:2611.11901): Highest inference length on 8 inference benchmarks - 52.9%, highest average accuracy +3.8% (relative base model) |
| 12 | Implicit latent thinking chain | Output | Coconut, CCoT, and Soft Thinking push reasoning into the hidden state | Significantly reduce explicit tokens | The reasoning process is unreadable and difficult to audit | Self-deployed and no process explainable | — |
| 13 | Programmatic execution replaces long inference (PAL/PoT) | Output | Generate the code and hand it over to the interpreter for calculation | Accurate calculation and shorter text reasoning | A code execution sandbox is required | Steps can be formalized as programs | PAL (Gao et al., ICML 2023, arXiv:2211.10435): 12 reasoning tasks were optimal at that time; GSM8K 72.0% vs the same model CoT 65.6% (+6.4 points), vs PaLM-540B CoT 56.9% (+15.1 points); GSM-HARD 61.5% - 61.7% vs CoT 20.1% (+41.5 points) |
| 14 | Self-consistent sampling number control | Output/Call | Restriction `k` Subsampling takes the majority of answers | Avoid `k` Multiple cost amplification | Less sampling reduces stability | Enable only when the single accuracy is insufficient | — |
| 15 | Model Classification and Routing (Cost Leverage) | Unit price | Use small models for simple tasks and upgrade complex ones | The unit cost has decreased significantly | The out-of-control upgrade rate actually increases the routing overhead | There are quality indicators that can be automatically verified | Anthropic's official "Optimizing for cost and intelligence" : The lower effort level reduces costs by approximately 40% compared to the full high level at the same pass rate (Internal evaluation, Directional results) |
| 16 | Differential injection and structured state objects | Input | Only send the changed fields and replace the original text of each round with fixed fields | The historical length has been reduced from O(rounds) to O(number of fields). | Improper design of the status field leads to information loss | Process-oriented or field-specific tasks | — |
| 17 | Session Summary and History compaction | Input | When the threshold is reached, summarize the old rounds and open a new window | The upper limit of the window can be exceeded | The abstract may lose details | Long-dialogue or long-cycle agents | Verma (arXiv:2601.07190): Focus Agent Token -22.7% (14.9M→11.5M) on N=5 instances of SWE-bench Lite, accuracy remains unchanged (3/5=60%) |
| 18 | Self-deploy automatic prefix caching | Computing/video memory | vLLM APC hashes the KV Cache by prefix | Reduce the latency and computing power of the first Token | It is only valid for self-deployment and does not modify the API bill | Self-built reasoning service | — |
| 19 | Radix tree caching and modular attention reuse | Computing/video memory | SGLang RadixAttention, Prompt Cache | Multi-branch shared prefixes improve throughput | Profits disappear when the prefix order is inconsistent | Structured multi-step or tree-like calls | RadixAttention (Zheng et al., NeurIPS 2024, arXiv:2312.07104): Cache hit rate 50% - 99% (average up to the theoretical optimal 96%), maximum system throughput 6.4×, maximum latency -3.7 ×; When there is a miss, the cache overhead only accounts for 0.5% of the total inference time |
| 20 | Continuous batch processing | "Calculation" | Dynamic merging of concurrent requests improves GPU utilization | Dilute the cost of computing power per Token | The number of API billing tokens remains unchanged | High and dispatched from deployment | — |
| 21 | KV Cache eviction and merge | Video memory | StreamingLLM, H2O, SnapKV, D2O, etc | Reduce long context memory and increase throughput | Excessive evictions without modifying the API bill will damage the quality | Self-deploy long context | H2O (NeurIPS 2023): Under 20% heavy hit Token, the throughput is up to 29× higher than that of DeepSpeed/HF Accelerate and 3× higher than that of FlexGen. PyramidKV: 12% KV Cache matches full performance; DiffKV: Compression 2.7× to 5.7×, throughput 1.9× to 5.4× |
| 22 | Batch API (Cost lever | Unit price | Asynchronous batch processing is charged at a discounted price | The cost is lower for the same Token | High latency makes it unsuitable for real-time interaction | A delay of several hours can be tolerated | Anthropic, OpenAI, and Google's official batch apis are all 50% of the standard price (with a tolerance of up to 24 hours of delay). |
| 23 | Structural cutting and deterministic cleaning | Input | Delete empty fields, duplicate logs, blanks and boilerplates | Retain the required text word for word at nearly zero cost | Only explicit redundancy can be removed | The proportion of tool output or logs is high | — |
| 24 | Filtering token-level hard prompt compression | Input | SelectiveContext, LLMLingua series | The report is compressed up to approximately 20 times | The text is in telegraphic form, with fragile numbers and codes | Long prose and not high-risk wording | LLMLingua (EMNLP 2023): Up to 20× compression, GSM8K EM −1.52; Selective Context (EMNLP 2023): 50% reduction in memory - 36%, time - 32%, BERTScore - 0.023; LLMLingua-2 (Findings ACL 2024): Compressor fast 3× to 6×, end-to-end acceleration 1.6× to 2.9× |
| 25 | Extractive and generative context compression | Input | RECOMP, CompAct select sentences or generate summaries | It can retain more relevant information than fixed-length truncation | Abstract: Models may fabricate facts | The redundancy of retrieved documents is high | LongLLMLingua (ACL 2024): Approximately 4× fewer tokens, NaturalQuestions up to +21.4%, LooGLE cost -94.0%, end-to-end 1.4× to 2.6×. RECOMP (ICLR 2024): Retain EM −2 points when the Token is as low as 6% and the NQ is 5%. CompAct (EMNLP 2024): 47.6× compression, HotpotQA F1 46.9 (compared to RECOMP +7.0), GPT-4o cost $0.28 vs $ 10.75 |
| 26 | Symbolization and minimization hints | Input | MetaGlyph, Prompt Minimization | Report 62% to 81% instruction compression | The fidelity varies greatly among models | Equivalence has been verified in the target model | — |
| 27 | Soft tips and compression embedding | Input representation | GIST, AutoCompressor, ICAE, xRAG | High compression ratio and short decoding sequence | Model weights and training are required. It cannot be used for closed-source apis | Self-deployed and highly repetitive input | GIST (Mu et al., NeurIPS 2023, arXiv:2304.08467): up to 26× prompt compression, FLOPs up to -40%, wall-clock up to +4.2% (maximum caliber) |
| 28 | Exact match answer cache | "Invocation | Return the historical answer directly for the same prompt | Zero model invocation, no semantic error | Only cover completely duplicate requests | High-frequency fixed Q&A | — |
| 29 | Semantic caching and context-aware caching | "Invocation | GPTCache and ContextCache reuse answers based on vector similarity | The coverage of wording variations significantly reduces latency | Improper thresholds can lead to incorrect hits and outdated answers | Non-time-sensitive and non-personalized issues | ContextCache (Yan et al., PVLDB 18(12): 5391-5394, 2025, arXiv:2506.22791): Compared with GPTCache's precision rate of +10.9% and recall rate of +14.8%, the cache response latency is approximately 10× lower, and the single response overhead is -302 tokens |
| 30 | Structured Notes and external overflow | Input/Status | Write the critical status to an external file, leaving only references within the window | Maintain the continuity of long tasks | The logic of reading, writing and synchronization is complex | Long-period agent | — |
| 31 | Tool lazy loading and toolset simplification | Input | defer_loading low-frequency tool, clean up the output of old tools | Protect cache prefixes and reduce resident overhead | The tool search itself requires additional steps | There are a large number of tools and their usage is uneven | — |
| 32 | Sub-agent context isolation and refined returns | Call/Input | The sub-task independent window only returns the refined summary | The main window is not stuffed with intermediate results | Sub-calls still consume tokens, and the digest is lossy | Search and explore intensive tasks | Internal research evaluation of Anthropic 2025: Multi-agent is 90.2% higher than single-agent Opus 4, parallelization makes complex query time up to -90%, Token consumption is about 15 times that of ordinary chat (about 4 times that of single-agent) |
| 33 | Cache-aware context assembly | Input/Cache | ContextPipe sorts by volatility, gates compression, and predicts pressure | The total reported tokens dropped by 31% | It may reduce the cache hit rate | Complex long-period agents | ContextPipe (Xu et al., arXiv:2609.00749): Total tokens on the SWE-bench Pro Qutebrowser subset - 31%, LLM calls - 23%, response time - 9% (at the cost of a decrease in KV cache hit rate) |
| 34 | Language adaptation word segmenter and model selection | Input | Select the model based on the actual number of tokens per character measured in the target language | Chinese scenarios can significantly reduce tokens | Both capacity and unit price need to be evaluated simultaneously | Multiple models are available and there are evaluation sets | Petrov et al. (NeurIPS 2023): The maximum difference in Token length of synonymous text across languages is 15× (Shan vs. English), 1.6× for Italian, 2.6× for Bulgarian, and 3× for Arabic;​ Anthropic official: Claude 4.7 and later versions of the new tokenizer have approximately 30% more tokens than text tokens |
| 35 | Monitoring, accounting and budgeting guardrails | Governance | Split the cost, hit rate and retry rate by field and set an upper limit | Prevent optimization failure and cost loss of control | Do not directly reduce the Token; it needs to be implemented in conjunction | All production environments | Anthropic Official cost-optimize Test (starting from Opus 5.5): tau2-bench retail reduced costs by approximately 73% (pass rate remained the same), LegalBench reduced costs by approximately -58% to 67%, OfficeQA Pro reduced costs by approximately -52% to 72%, and SWE-bench Verified reduced costs by approximately -55%. The agent cycle cost has been reduced to 1/2.5 to 1/3.7 of the original (hit rate 81% to 90%). |

## 5.18 Quantitative basis for representative methods

 The following table summarizes the verifiable quantitative results of named studies and official documents (verification time: December 2026). The tasks, models and baselines of different studies are inconsistent. The values are only used to determine the magnitude and cannot be directly compared horizontally.

**Table 5-7 Quantitative Basis of Representative Token-saving methods**

| Method | Represents research and source | Report results | Limitations |
|------|----------------|----------|------|
| LLMLingua | Huiqiang Jiang et al., EMNLP 2023, arXiv:2310.05736 | With a maximum compression of approximately 20 times, the accuracy of GSM8K is reduced by about 1.5 percentage points | The output is telegraphic text, not suitable for code and strict terms |
| LongLLMLingua | Huiqiang Jiang et al., ACL 2024, arXiv:2310.06839 | About a quarter of the Token usage, NaturalQuestions can increase by up to 21.4% | Problem-aware scoring and document rearrangement are required, and preprocessing should be added |
| LLMLingua-2 | Pan et al., ACL 2024 Findings | It is 3 to 6 times faster than autoregressive compressors and 2 to 5 times faster, with an end-to-end acceleration of 1.6 to 2.9 times | Classifiers that require distillation training need to verify their out-of-domain performance |
| GIST | Jesse Mu et al., NeurIPS 2023 | The maximum compression is approximately 26 times, and the FLOPs are reduced by up to 40% | The target model needs to be fine-tuned and the closed-source API is not available |
| TALE | Tingxu Han et al., ACL 2025 Findings, arXiv:2412.18547 | The average reduction of inference tokens in TALE-EP is approximately 60% to 67%. TALE-PT has decreased by more than 40% | A tight budget triggers Token elasticity, which instead increases usage |
| AES | Cong Jiang et al., NeurIPS 2026, arXiv:2611.11901 | On the 8 reasoning benchmarks, the reasoning length was reduced by up to 52.9%, and the average accuracy rate was increased by up to 3.8% (compared with the base model; summary caliber) | It needs to be trained after reinforcement learning and is limited to fine-tunable models. The detailed figures for the 1.5B single model are from second-hand interpretations and are not listed in the summary |
| PAL | Luyu Gao et al., ICML 2023, arXiv:2211.10435 | The 12 reasoning tasks were the best at that time; GSM8K 72.0% vs the same model CoT 65.6% (+6.4 points), vs PaLM-540B CoT 56.9% (+15.1 points); GSM-HARD 61.5% - 61.7% vs CoT 20.1% (+41.5 percentage points) | It is only applicable to tasks that can be formalized as programs and require sandbox execution |
| RadixAttention | Lianmin Zheng et al., NeurIPS 2024, arXiv:2312.07104 | The cache hit rate is 50% to 99%, and the throughput can be increased by up to 6.4 times | Profits disappear when the prefix order is inconsistent |
| GPTCache/ContextCache | GPTCache (NLP-OSS 2023); ContextCache (Yan et al., PVLDB 18(12): 5391-5394, 2025, arXiv:2506.22791) | ContextCache has an accuracy rate of 10.9% higher than GPTCache, a recall rate of 14.8% higher, a cache response latency of approximately 10× lower, and a single response overhead of -302 tokens | Semantic mishit risk requires context awareness and version isolation. NeurIPS 2025 includes SmartCache, not ContextCache |
| ContextPipe | arXiv:2609.00749 | The total number of tokens has decreased by 31%, the number of calls has dropped by 23%, and the response time has decreased by 9% | The hit rate of the KV cache has decreased, and the assessment is limited to a specific subset |
| Language differences in word segmentation | Aleksandar Petrov et al., NeurIPS 2023 | The maximum difference in Token length for the same text across languages is 15× (Shan language vs. English). Italian 1.6×, Bulgarian 2.6×, Arabic 3×;​ | Reflecting the structural deviation of the word segmental does not equal the difference in model capabilities. 1.9 times the Chinese standard is not included in the abstract of this paper |
| Prompt cache layout | Anthropic blog "Reducing cost and improving performance with Claude Platform" (2026-09-08) and official pricing page (2026-12) | Customer Service work order experiment (44 pieces, 6 prompt words): Switching to Opus 5.5 first reduces costs by approximately 18%, and prompt auditing further reduces costs by approximately 9%$2.02→$ And the accuracy rate increased by 2.0 percentage points (90.0%→92.0%). Cache read 0.1 times is the mainstream, 0.05 times for Opus 5.5/Sonnet 5.5, and 0.025 times for Fable/Mythos 5.1/5.2 (for complete coverage, see Appendix C) | The values are adjusted according to the model and pricing. Please refer to the latest official page. Unofficial figures of 14.6% / 5.3% are circulating online |

## 5.19 Implement priorities and common anti-patterns

**Table 5-8 Implementation Priorities and Quality Risks**

| Priority | Method | Quality risk | Applicable premises |
|--------|------|----------|----------|
| 1 | Eliminate duplicate calls and format retries | no | There are request logs available for analysis |
| 2 | Fixed prefix and cache layout optimization | no | There is a large amount of stable content in the prefix |
| 3 | Output length and structured constraints | low | The output format can be clearly defined |
| 4 | Search for slimming and weight reduction | Low to medium | There is a margin in the retrieval recall rate |
| 5 | Summarization and statification of history | In the | The task process or information structure is clear |
| 6 | Prompt compression | In the | The original text has a high degree of redundancy and is not high-risk wording |
| 7 | Model hierarchical routing | In the | It has quality indicators that can be automatically verified |

 There are six common anti-patterns: First, to save tokens, the system prompt is pushed to the point where the constraint becomes invalid, resulting in an increase in format error rates and a reduction in retry costs. The second is to place dynamic fields in the prefix, so that the cache hit rate remains close to zero for a long time but the cache write premium is continuously paid. The third is to aggressively compress high-risk clauses, losing negative words or exception conditions. Fourth, only the unit price of a single input is considered while ignoring the cumulative number of calls made by multi-step agents, resulting in an underestimation of the total cost of a single task. The fifth is to re-compress the cacheable fixed prefixes in each round, so that the cost of invoking the compressed model and the cache write premium exceed the savings from cache reads. The correct approach is to cache the fixed parts first and then compress the changed parts. The sixth is setting the budget threshold too low, triggering Token elastic rebound, or using an overly wide similarity threshold in the semantic cache, resulting in false hits and outdated answers.

 ---

 ---

## 5.20 Comprehensive Example: Cost Optimization Path of a RAG System

 Suppose a certain document question-answering system (using RAG, that is, retrieval enhancement generation: first retrieving relevant fragments from external documents and then injecting prompt words into these fragments for the model to generate answers) has 8,000 requests per day. Before optimization, each request was: The fixed system prompt is 1,200 tokens, the retrieval fragment is 6,000 tokens, the history is 1,500 tokens, the user inputs 100 tokens, and the output is 400 tokens. Let the ordinary input be 3 yuan per million tokens and the output be 15 yuan per million tokens (sample price).

- **Before optimization** Input =`(1,200 + 6,000 + 1,500 + 100) × 8,000 = 70,400,000 ` Token, fee`211.2 ` Yuan per day Output =`400 × 8,000 = 3,200,000 ` Token, fee`48 ` Yuan per day Total`259.2` Yuan per day.
- **The first step is to cache the fixed prefix** When the 1,200 Token prefix hits the cache, the read price is 0.1 times and the write amortization is ignored, reducing the input fee to approximately `(1,200 × 0.1 + 6,000 + 1,500 + 100) × 8,000 × 3 / 1,000,000 = 184.32` Yuan per day Total approximately `232.32` Yuan per day.
- **The second step is to search for slimming** top-k was reduced from 20 to 8 and reordered and de-duplicated. The retrieval fragment was lowered to 2,400 tokens, and the input cost was approximately `(120 + 2,400 + 1,500 + 100) × 8,000 × 3 / 1,000,000 = 98.88` Yuan per day Total approximately `146.88` Yuan per day.
- **The third step is to summarize history** The 1,500 Token history is compressed into a 300 Token state object, and the input cost is approximately `(120 + 2,400 + 300 + 100) × 8,000 × 3 / 1,000,000 = 67.68` Yuan per day Total approximately `115.68` Yuan per day.
- **Step 4: Output format constraints** The output has been reduced from 400 to 220 tokens, and the output fee has been lowered to `220 × 8,000 × 15 / 1,000,000 = 26.4` Yuan per day Total approximately `94.08` Yuan per day.

The daily charge for the four-step cumulative usage is as follows `259.2` Yuan Jiang Zhi Yue `94.08` The amount is approximately 63.7%, and the first three steps do not rewrite any generated content. If LongLLMLingua class 2x compression is applied to the retrieval fragment in the third step, the cost of small model calls for compression should be included additionally, and the accuracy of question answering should be used to verify that the compression has not caused any factual loss.

 ---
# Article 6: Detailed Explanation and Analysis of Terminology

## 6.1 Detailed Explanation of Word Segmentation and Measurement Nouns

**Table 6-1 Segmentation and Measurement**

| Noun | English | Explanation and Key Points |
| -------- | --------------------------------- | ------------------------------------- |
| Word element | Token | The smallest unit for reading and writing text in a model, and the measurement standard for billing and counting. |
| Word segmenter | Tokenizer | A tool for cutting text into tokens and converting tokens into numbers. |
| Word segmentation | Tokenization | The process of segmenting text with a word segmenter. |
| Integer ID | Integer ID | For each Token assigned a number, what the model actually receives is the number rather than the text. |
| Byte pair encoding | BPE (Byte-Pair Encoding) | An algorithm for repeatedly merging adjacent character pairs with the highest frequency to construct a vocabulary. |
| "Lyrics" | WordPiece | Google's word segmentation algorithm combines by likelihood gain and uses `##` Marking affixes. |
| Unary language model | Unigram LM | A word segmentation method that first prepares a large number of candidate blocks and then deletes them based on probability. |
| Sentence block | SentencePiece | A word segmentation tool that can be directly trained from the original text, supporting BPE and Unigram. |
| Byte-level BPE | Byte-level BPE | A word segmentation scheme based on 256 bytes eliminates unlogged words, but Chinese characters consume more tokens. |
| "Unlogged word | OOV (Out-Of-Vocabulary) | Words not in the word list. Byte-level BPE basically eliminates it. |
| Word list | Vocabulary | The set of all tokens recognized by the tokenizer, usually ranging from tens of thousands to hundreds of thousands. |
| Affix | Affix | Fragments added before or after a root to indicate grammatical meaning, such as `un-`, `-ing`. |
| UTF-8 | UTF-8 | A character encoding method, where a Chinese character usually occupies three bytes. |
| tiktoken | tiktoken | The Token counting tool library provided by OpenAI. |
| API | Application Programming Interface | Application programming interface, a channel that enables programs to invoke model services. |
| Normalization | Normalization | Unify the text form (Unicode, capitalization, and whitespace) before word segmentation. |
| Pre-segmented word | Pre-tokenization | The step of cutting text into candidate segments using regular expressions. |
| Merge rules | Merge Rules | The merge sequence obtained through BPE training should be applied during reasoning. |
| Special Token | Special Token | Reserved markers with control significance, such as BOS, EOS, and PAD. |
| BOS | Beginning of Sequence | A special Token marking the beginning of the sequence. |
| EOS | End of Sequence | The generation of the special Token marking the end of the sequence stops here. |
| PAD | Padding | Special tokens that complete the sequence to the same length. |
| UNK | Unknown | A special Token representing an unknown symbol. |
| MASK | Masking | A special Token in a mask language model that marks the occluded position. |
| "Zi Ci" | Subword | A word segmentation unit between characters and words, such as `##ization`. |
| Multilingual word segmentation | Multilingual Tokenization | Dealing with word segmentation in multiple languages, one faces challenges in character coverage and efficiency. |

## 6.2 Tokens and Bytes, Characters

- **byte** Computer storage unit: 1 byte = 8 bits. In UTF-8, one English character occupies one byte and one Chinese character occupies three bytes.
- **"character** The "one character" perceived by the user, such as a Chinese character or a letter.
- **Token ** The units processed by the model may be equal to characters, words, affixes or byte fragments.

 Relationship: Byte < character (usually) < Token (English) or Token ≈ character (Chinese optimized word segber). This relationship is not strictly fixed and depends on the tokenizer.

## 6.3 Prompt Words and Token Costs

 Each sentence of the prompt will be split into tokens for billing. Therefore:

- The longer the prompt word, the more tokens are input and the higher the cost.
- **Good long prompt words (including clear rules and examples) are often more cost-effective than vague short prompt words** Because making it clear once can save several rounds of back-and-forth.
- System prompts and examples belong to "immutable" content and are most suitable to be used as reusable prefixes in Prompt Caching (a mechanism where service providers save intermediate results of the same prefix across requests and charge at a discounted price).

 A practical trade-off: Adding three few-shot examples may increase the input cost by 300 tokens, but if the accuracy rate can be raised from 70% to 90% and manual rework can be reduced, it is generally cost-effective. When evaluating the cost of prompt words, the total cost should be considered rather than the cost per input.

## 6.4 Evolution of Word Segmentation Methods

1. **The 1990s ** Word-level word segmentation is the main approach, which is limited by the scale of the word list and the issue of unregistered words.
2. **"2015 ** BPE was introduced into neural machine translation (Sennrich et al.) to solve the problem of rare words.
3. **In 2016 ** WordPiece was used in Google Translate and later became the tokenizer of BERT.
4. **In 2018 ** SentencePiece has been released, providing language-independent word segmentation tools.
5. **In 2019 ** Byte-level BPE is used for GPT-2 to achieve full character coverage.
6. **The 2020s ** Multilingual and domain-optimized tokenizers have emerged, such as Qwen and DeepSeek, which are specifically optimized for Chinese.

## 6.5 Evolution of Vocabulary size

 The trade-offs in the scale of word lists among different models directly affect the efficiency of word segmentation and multilingual performance.

**Table 6-2 Evolution of Vocabulary Size**

| Model | Word list size | Features |
| ------- | --------- | ---------- |
| GPT-2 | 50,257 | Byte-level BPE starting point |
| LLaMA | 32,000 | Smaller word list |
| LLaMA 3 | 128,000 | Significant expansion and multi-language optimization |
| GPT-4 | About 100,000 | Multilingual optimization |

## 6.6 Formulas related to word segmentation and measurement

**Estimation of English characters** :

```text
Token several ≈ Number of characters / 4
```

**Chinese Character Estimation (Byte-level BPE)** :

```text
Token several ≈ Number of characters × 1.5 ~ 2
```

**A single request for Token composition** :

```text
The total Token = System prompt + Tool Definition + Dialogue with History + Current input + Output
```

## 6.7 Tokens and Word Segmentation Tools

- **Word segmentation library**: From OpenAI `tiktoken`, Hugging Face ` tokenizers `with` transformers` It is used for precise counting and word segmentation experiments.
- **Online counter** The official websites of service providers usually offer Token counting tools, which are suitable for quick estimation.
- **Vocabulary viewer** View the word list, merge rules, and special tokens of the tokenizer.

## 6.8 The position of word segmentation and measurement in the request process

 The tokenizer converts the message list into a Token sequence:

- **Token ** The text is sliced into tokens and mapped to integer ids.
- **Count** Accurately count the number of tokens and confirm that they are within the window capacity.
- **Special Token** Add BOS/EOS, character tags, etc.

 Output: Token ID sequence, and accurate Token count.

 ---

# Appendix A: Misunderstandings Related to Tokens

## A.1 Misunderstandings Related to Tokens

**Table A-1 Misunderstandings Related to Tokens**

| Misconception | FACTS |
| ----------------- | ------------------------------- |
| "1 Token = 1 Chinese character | In Chinese, typically 1 Chinese character ≈ 1 to 2 tokens, depending on the tokenizer |
| "Token is a word." | A Token may be a word, an affix, a Chinese character, a punctuation mark or a byte fragment |
| The number of characters can be accurately converted into tokens. | Character conversion is only an estimate; precise counting must be done using a tokenizer |
| All models have the same word segmentation method. | The number of tokens can vary by more than 50% depending on the different models' word segmentators and word lists |
| "Numbers are processed as a whole in the model. | Numbers are often split into multiple tokens, which is one of the reasons for weak arithmetic skills |
| "Special tokens do not count as money. | Special tokens are usually included in the input tokens, depending on the service provider's definition |

 ---

# Appendix B: Token Estimation Card

## B.1 Token Estimation Card

**Table B-1 Token Estimation Card**

| Scene | Formula | Example |
| ------------- | -------------- | -------------------- |
| English text | The number of characters ÷ 4 | 400 characters ≈ 100 tokens |
| Chinese text (byte-level BPE | The number of characters × 1.5 | 100 characters ≈ 150 tokens |
| Chinese text (Optimized word Segmenting device | The number of characters × 1.0 | 100 characters ≈ 100 tokens |
| Code | Multiply by the number of characters by 0.3 to 0.4 | Precise counting is required. |
| Precise counting | Official word segmenter | tiktoken / tokenizer |

 ---

# Appendix C: Declaration of Variable Numerical Caliber

## C.1 Table of Variable Numerical Values

 The examples in this article uniformly adopt the standards shown in the following table. The rate, minimum prefix length, validity period and the implementation method of the word segmenter change over time and with the model. The verification date and authoritative source are listed here. The main text only quotes the scope and does not repeatedly mark the source.

**Table C-1 Table of Variable Numerical Values (with Dates and Sources Marked centrally)**

| Parameter item | Typical values/sample values | Verification date | Authoritative source |
|--------|----------------|----------|----------|
| Input/output unit price | Input Token: 3 yuan per million (¥0.003 per thousand), output Token: 15 yuan per million (¥0.015 per thousand) | 2026-12-23 | Official pricing page of the service provider (sample value, not quotation commitment) |
| Cache read rate multiple | Anthropic takes 0.1 times as the mainstream, Opus 5.5 / Sonnet 5.5 is 0.05 times, Fable 5.1/5.2 and Mythos 5.1/5.2 are 0.025 times; OpenAI is 0.1 times (some GPT-6.x are 0.05 times); Google Gemini 4 is 0.05 times, Gemini 3/2.5 is 0.1 times, and Gemini 2 and earlier is 0.25 times. In the example, take 0.3 yuan per million cache reads (¥0.0003 per thousand, 0.1 times the example value) | 2026-12-23 | Anthropic/OpenAI/Google official pricing page |
| Cache write rate multiple | About 1.25 to 2.5 times the normal input unit price; In the example, write 3.75 yuan per million cache (¥0.00375 per thousand, 1.25 times) | 2026-12-23 | The official pricing page of Anthropic/OpenAI |
| Cache validity period TTL (Anthropic) | 5 minutes (default), 1 hour (extended) | 2026-12-23 | Official documentation of Anthropic Prompt Caching |
| Cache validity period TTL (OpenAI, GPT-5.6 and subsequent) | `prompt_cache_options.ttl `: `"30m"`(Default) or `"12h"` The write rates are 1.25 times and 2.5 times respectively | 2026-12-23 | Official documentation of OpenAI Prompt Caching |
| Cache validity period TTL (OpenAI, earlier model) | `prompt_cache_retention `: ` in_memory `It becomes invalid after being idle for about 5 to 10 minutes, with a maximum of about 1 hour.` 24h`It is usually available for about 30 minutes and can be retained for up to 24 hours | 2026-12-23 | Official documentation of OpenAI Prompt Caching |
| Minimum cacheable prefix length | Anthropic 512-4,096 tokens (512 according to the model, Opus 5.5 / Sonnet 5.5 / Fable 5.x/Mythos 5.x); OpenAI GPT-5.6 and later is 1,024; Google Gemini 4 and Gemini 3 (with some exceptions) are 4,096, 3.7/3.8 Flash is 6,144, and Gemini 2 is 2,048 | 2026-12-23 | Three official documents of Prompt Caching/Context Caching |
| Usage field | Anthropic: `cache_read_input_tokens `, ` cache_creation_input_tokens `, ` input_tokens `; OpenAI: ` cached_tokens` | 2026-12-23 | Two API usage and billing documents |
| Token count | Measured by the official word segmenter that is compatible with the target model | 2026-12-23 | `tiktoken `, Hugging Face ` tokenizers`Wait for the official document |

 The dates in the table are the verification dates of the caliber and do not represent the permanent validity of the values. engineering decisions involving billing should be rechecked against the corresponding official pages before implementation. In practical application: For prices and rates, refer to the latest pricing page of the service provider. For Token counting, use the official word segmenter for actual testing. For the features of the word segmenter, refer to the corresponding model card and tool documentation.

 The principles, mechanisms, formulas and methods explained in this article are stable and do not change with product iterations. After grasping the principle, the specific values of the new product can be quickly found in the document.

 ---

# Appendix D: Study Checklist

## D.1 Study the checklist

- [] can explain the differences between tokens and characters, bytes, and words.
- [] can explain the basic steps of the BPE algorithm.
- [] can explain the difference between WordPiece and BPE.
- [] can illustrate the advantages and disadvantages of byte-level BPE.
- [] It can be precisely counted by the official tokenizer.
- [] can estimate the number of tokens in both Chinese and English texts.
- [] can explain the relationship between Token and cost, latency, and video memory.
- [] can illustrate the influence of word segmentation on the model's behavior.

 ---

# Appendix E: Quick Answers to 100 Questions

## E.1 Token (1 to 15)

1. **What is a Token? ** The model processes the smallest unit of text.
2. **Is a Token equal to Chinese characters? ** Not necessarily. In Chinese, one Chinese character usually consists of 1 to 2 tokens.
3. **Why is billing based on tokens?** Because the computational load is calculated based on tokens.
4. **What is BPE? ** An algorithm for repeatedly merging the highest frequency symbol pairs.
5. **What is used to merge WordPiece? ** Likelihood gain.
6. **Why does byte-level BPE cover all characters?** Based on 256 bytes.
7. **Why does Chinese require tokens?** In byte encoding, Chinese characters occupy multiple bytes.
8. **How to count precisely?** Use the official tokenizer.
9. **Is a larger vocabulary always better?** Not necessarily. There are trade-offs.
10. **Do special tokens count as money?** Usually calculated.
11. **Why are numbers so hard to calculate?** It is often split into multiple tokens.
12. **Does the word segmenter need to be matched with the model?** It must be matched.
13. **What is a pre-segmented word?** Candidate segmentation before word segmentation.
14. **What is a sub-word?** A unit between characters and words.
15. **What is tiktoken? ** OpenAI's counting library.

 ---

# Appendix F: Engineering Q&A and Self-Test Questions

## F.1 Engineering Q&A

**Question: Why does the number of tokens for the same Chinese passage vary greatly on different models?**
 Answer: Word segmentation algorithms are different from word lists. Byte-level BPE splits Chinese characters into bytes and then combines them. The efficiency depends on the frequency of the word's occurrence in the training corpus. The Chinese-optimized tokenizer blocks common words as a whole. For the same piece of Chinese, byte-level BPE may consume 1.5 to 2 times as many tokens as the Chinese optimized word segmenter.

**Question: How to accurately count the number of tokens for a certain model?**
Answer: Use the official tokenizer corresponding to this model. For OpenAI models `tiktoken`; Open source models use Hugging Face ` transformers` The corresponding tokenizer. Empirical estimation only makes a preliminary judgment; for formal scenarios, precise counting is necessary.

**Question: Will the number of tokens change due to the format of the prompt word?**
 Answer: Yes. Punctuation marks, Spaces and line breaks are all tokens. Converting JSON to a compact format (without Spaces) can save tokens. However, excessive compression may reduce the model's understanding. A balance needs to be struck between cost and quality.

**Question: Do special tokens count as money?**
 Answer: It is usually included in the input Token, depending on the statistical criteria of the service provider. Special tokens added to systems such as BOS/EOS are generally included, but this part is very small and can be ignored.

**Question: Why are numerical operations difficult for large models?**
 Answer: Part of the reason is word segmentation. Numbers are often broken down bit by bit or into irregular blocks, making it difficult for models to establish an overall representation of numerical values. The improvement methods include grouping numbers by fixed digits and using tools (calculators) for assistance.

## F.2 Self-test questions

**Question 1** Why does a piece of Chinese text usually consume more tokens than English in a byte-level BPE?

 Key points: UTF-8 encoding the next Chinese character takes up 3 bytes. Byte-level BPE is based on bytes, and Chinese characters need to be split into multiple bytes and then combined. Common Chinese characters are well combined, but rare characters still account for the majority of tokens. Most English characters are single-byte and are more fully combined.

**Question 2** Why can't the Token be estimated only by the number of characters?

 Key points: Word segmentation follows algorithmic rules, and the Token density varies greatly among different languages and content types (numbers, codes, punctuation). Character conversion is only an empirical estimate. For precise counting, an official word segber must be used.

 ---

# Literature Section: Introduction to Literature on Token and Word Segmentation Research

## L.1 Overview

 The Tokenizer is at the very front of the language model and determines the basic unit that the model "sees". It may seem like a preprocessing detail, but in fact, it profoundly affects computing costs, multilingual fairness, arithmetic ability and contextual effective capacity. This article reviews the evolution from byte-pair encoding to byte-level BPE.

## 1.2 Foundational literature

### [1] A New Algorithm for Data Compression (Gage, 1994)

- **"Reference information** : Gage, P. (1994). A New Algorithm for Data Compression. *The C User Journal*, 12(2):22–28.
- **"Problem"** How to iteratively find the optimal symbol replacement rule in lossless compression.
- **Method** Starting from the character table, repeatedly count the occurrence frequency of adjacent symbol pairs, and merge the pair with the highest frequency into a new symbol until no further gains can be made. This greedy merge process is Byte-Pair Encoding (BPE).
- **"Influence"** Twenty years later, it became the cornerstone algorithm for neural network word segmentation. When Sennrich et al. introduced it into NLP, they essentially reused this set of merge rule learning mechanisms.
- **Limitations** Initially, it was oriented towards compression rather than language modeling and did not take into account the trade-off between the size of the vocabulary list and the length of the sequence.

### [2] Japanese and Korean Voice Search (Schuster & Nakajima, 2012)

- **"Reference information** : Schuster, M., & Nakajima, K. (2012). Japanese and Korean Voice Search. *ICASSP 2012*, pp. 5149–5152.
- **"Problem"** Speech recognition in languages such as Japanese and Korean is confronted with a large number of unseen words (OOVs) and morphological changes.
- **Method** Propose WordPiece, which divides words into sub-word units. Unlike BPE which merges by frequency, WordPiece selects the merge objects based on the likelihood gain of the training data, using `##` Mark non-initial sub-words.
- **"Influence"** It has become a word segmentation scheme for the BERT series of models and is one of the two mainstream sub-word segmentation methods.
- **Limitations** The original implementation was an internal system of Google and was not open-sourced. External reproduction depends on subsequent approximate implementations.

### [3] Neural Machine Translation of Rare Words with Subword Units (Sennrich et al., 2016)

- **"Reference information** : Sennrich, R., Haddow, B., & Birch, A. (2016). Neural Machine Translation of Rare Words with Subword Units. *ACL 2016*, pp. 1715–1725. arXiv:1508.07909. DOI:10.18653/v1/P16-1162.
- **"Problem"** The vocabulary list of neural machine translation is limited to the order of 10⁴ to 10⁵, while the types of words in a language (including compound words, proper names, numbers, and dates) are far more numerous than this, and rare words cannot be represented.
- **Method** Introduce BPE into NMT. Starting from the character-level word list, the highest-frequency adjacent symbol pairs are iteratively merged to generate a fixed-size word list composed of complete words, sub-words and characters. When reasoning, greedily split in sequence according to the merging rules obtained through training.
- **"Discovered** Achieved remarkable improvement in the English-German translation task of WMT 2015, significantly enhancing the translation of rare words.
- **"Influence"** This paper marks a turning point for sub-word segmentation to enter the mainstream of NLP. Since then, BPE has become the default solution for the vast majority of neural language models.
- **Limitations** The merging rules rely on the frequency distribution of the corpus and have different effects on morphologically rich languages and low-resource languages.

### [4] Subword Regularization: Improving Neural Network Translation Models with Multiple Subword Candidates (Kudo, 2018)

- **"Reference information** : Kudo, T. (2018). Subword Regularization: Improving Neural Network Translation Models with Multiple Subword Candidates. *ACL 2018*. arXiv:1804.10959.
- **"Problem"** The fixed segmentation method for the same text limits the diversity of training data, and the model is sensitive to segmentation noise.
- **Method** Propose the Unigram Language Model word segmentation and the mainstream subword sampling strategy. Based on the unary language model, candidates with low likelihood contribution are deleted, and multiple segmentation methods are sampled for the same word during training.
- **"Influence"** The idea of "subword regularization" was introduced and adopted by SentencePiece, enhancing the robustness of NMT.
- **Limitations** Sampling introduces randomness, and a single path needs to be determined during inference, which may lead to inconsistency between training and inference.

### [5] SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer (Kudo & Richardson, 2018)

- **"Reference information** : Kudo, T., & Richardson, J. (2018). SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing. *EMNLP 2018: System Demonstrations*, pp. 66–71. DOI:10.18653/v1/D18-2012.
- **"Problem"** Existing subword tools require language-related pre-segmentation (such as Moses, MeCab), which are not friendly to languages without Spaces like Chinese and Japanese, and the word segmentation - reverse segmentation is irreversible.
- **Method** Train directly from the original text, treating the text as a sequence of Unicode characters; Spaces are treated as ordinary symbols `▁` U+2581 escaped, thus achieving lossless round trips. It supports both BPE and Unigram LM algorithms simultaneously.
- **"Discovered** The word segmentation speed is approximately 50,000 sentences per second, with a memory usage of about 6 MB, and it is language-independent.
- **"Influence"** Become the word segmentation infrastructure for mainstream models such as LLaMA, T5, and XLNet.
- **Limitations** After the emergence of byte-level solutions, SentencePiece gave way to byte-level BPE in some new models.

### [6] Language Models are Unsupervised Multitask Learners (Radford et al., 2019)

- **"Reference information** : Radford, A., Wu, J., Child, R., Luan, D., Amodei, D., & Sutskever, I. (2019). *OpenAI Technical Report*.
- **"Problem"** How to build a universal language model representation without OOV at the byte level.
- **Method** GPT-2 adopts Byte-level BPE (Byte-level BPE), with 256 bytes as the basic character set. Any Unicode text can be encoded, fundamentally eliminating unregistered words.
- **"Influence"** Byte-level BPE has become the default solution for the GPT series and many open-source models. The cost is that Chinese characters, emojis and other characters are often split into multiple tokens.
- **Limitations** Byte-level partitioning reduces the token efficiency of non-Latin scripts, directly affecting multilingual costs and the effective capacity of context.

## 1.3 Segmentation and Multilingual equity

 The "language independence" of byte-level BPE is superficial. Since the training corpus is mainly in English, the number of tokens consumed by the same text in different languages varies significantly. Recent studies have referred to this phenomenon as the "language gap of word segmentation" or "tokenization unfairness" : non-English languages obtain less effective information under the same API billing. This phenomenon directly stems from the byte-level segmentation mechanism and the distribution of training corpora dominated by English, and it is a factor that must be quantified in the selection and cost accounting of word segmentators.

## L.4 Summary

 The logic of word segmentation evolution is "coverage → efficiency → fairness" : from solving OOV (BPE, WordPiece), to language-independent and lossless round-trip (SentencePiece), and then to byte-level full coverage (GPT-2), the current issue has shifted to the efficiency and cost fairness of multi-language tokens. For engineering practice, the selection of a tokenizer directly determines the token count, API cost, and the effective capacity of the context, and should not be regarded as a transparent preprocessing step.

 ---

 ---

## References

 Arrange them by number and correspond to the citation marks in the literature guide. The arXiv number is the preprint identifier; venue is the officially released version (if any).

### L-1 A.1 Participle and representation

 [1] Gage, P. (1994). A New Algorithm for Data Compression. *The C User Journal*, 12(2):22–28.

 [2] Schuster, M., & Nakajima, K. (2012). Japanese and Korean Voice Search. *ICASSP 2012*:5149–5152.

 [3] Sennrich, R., Haddow, B., & Birch, A. (2016). Neural Machine Translation of Rare Words with Subword Units. *ACL 2016*:1715–1725. arXiv:1508.07909. DOI:10.18653/v1/P16-1162.

 [4] Kudo, T. (2018). Subword Regularization: Improving Neural Network Translation Models with Multiple Subword Candidates. *ACL 2018*. arXiv:1804.10959.

 [5] Kudo, T., & Richardson, J. (2018). SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing. *EMNLP 2018: System Demonstrations*:66–71. DOI:10.18653/v1/D18-2012.

 [6] Radford, A., Wu, J., Child, R., Luan, D., Amodei, D., & Sutskever, I. (2019). Language Models are Unsupervised Multitask Learners. *OpenAI Technical Report*.
