# A Complete Guide to AI Memory (Beginner's Detailed Version)

## General Catalogue

- [A Complete Guide to AI Memory (Beginner's Detailed Version)](#a-complete-guide-to-ai-memory-beginners-detailed-version)
  - [General Catalogue](#general-catalogue)
  - [Table directory](#table-directory)
  - [Guide](#guide)
  - [How to read this article](#how-to-read-this-article)
- [The first memory: Information Preservation Across Sessions](#the-first-memory-information-preservation-across-sessions)
  - [1.1 Why Do we need to remember](#11-why-do-we-need-to-remember)
  - [1.2 Classification of Memory](#12-classification-of-memory)
    - [1.2.1 Stratification by life cycle](#121-stratification-by-life-cycle)
    - [1.2.2 Classification by storage form](#122-classification-by-storage-form)
    - [1.2.3 Classification by content nature](#123-classification-by-content-nature)
    - [1.2.4 Correspondence with computer Storage Components](#124-correspondence-with-computer-storage-components)
  - [1.3 Typical Memory System Architecture](#13-typical-memory-system-architecture)
  - [1.4 Core Operations of Memory](#14-core-operations-of-memory)
    - [1.4.1 Write into the decision](#141-write-into-the-decision)
    - [1.4.2 Retrieval Strategy](#142-retrieval-strategy)
  - [1.5 RAG complete technology stack](#15-rag-complete-technology-stack)
    - [1.5.1 Document chunking](#151-document-chunking)
    - [1.5.2 Vectorization and Indexing](#152-vectorization-and-indexing)
    - [1.5.3 Retrieval and Rearrangement](#153-retrieval-and-rearrangement)
    - [1.5.4 Generation and Traceability](#154-generation-and-traceability)
    - [1.5.5 RAG Evaluation](#155-rag-evaluation)
  - [1.6 Memory and RAG](#16-memory-and-rag)
  - [1.7 Typical Memory System](#17-typical-memory-system)
  - [1.8 Memory Assessment](#18-memory-assessment)
  - [1.9 Selection of Embedded Models](#19-selection-of-embedded-models)
  - [1.10 Similarity Measurement](#110-similarity-measurement)
  - [1.11 Trade-offs in Retrieval Algorithms](#111-trade-offs-in-retrieval-algorithms)
  - [1.12 The Function of rearrangement](#112-the-function-of-rearrangement)
  - [1.13 Fusion of Hybrid Retrieval](#113-fusion-of-hybrid-retrieval)
  - [1.14 Search for evaluation indicators](#114-search-for-evaluation-indicators)
  - [1.15 The forgetting mechanism of memory](#115-the-forgetting-mechanism-of-memory)
- [The second part covers all known memory enhancement methods](#the-second-part-covers-all-known-memory-enhancement-methods)
  - [2.1 Problem Definition and Evaluation Dimensions of Memory Enhancement](#21-problem-definition-and-evaluation-dimensions-of-memory-enhancement)
  - [2.2 Enhanced intra-parameter memory](#22-enhanced-intra-parameter-memory)
  - [2.3 Enhancement of in-context memory](#23-enhancement-of-in-context-memory)
  - [2.4 External Retrieval Memory and RAG Full Chain](#24-external-retrieval-memory-and-rag-full-chain)
  - [2.5 Hierarchical Virtual Context Management](#25-hierarchical-virtual-context-management)
  - [2.6 Fact-level Memory and Write Decisions](#26-fact-level-memory-and-write-decisions)
  - [2.7 Temporal Knowledge Graph and Graph Memory](#27-temporal-knowledge-graph-and-graph-memory)
  - [2.8 Dynamic Linking and Self-evolving Memory](#28-dynamic-linking-and-self-evolving-memory)
  - [2.9 Reflection, Abstraction and Forgetting mechanisms](#29-reflection-abstraction-and-forgetting-mechanisms)
  - [2.10 Memory Operation Norms: Write, Retrieve, Update, Forget](#210-memory-operation-norms-write-retrieve-update-forget)
  - [2.11 Memory Assessment Criteria and Indicators](#211-memory-assessment-criteria-and-indicators)
  - [2.12 Method Selection and Typical Combinations](#212-method-selection-and-typical-combinations)
  - [2.13 Methods of Memory Enhancement: Map and Classification Principles](#213-methods-of-memory-enhancement-map-and-classification-principles)
  - [2.14 New Advances in In-Parameter Memory](#214-new-advances-in-in-parameter-memory)
  - [2.15 Procedural Memory and Verbal Feedback Memory](#215-procedural-memory-and-verbal-feedback-memory)
  - [2.16 Multi-module Memory and memory Operating System](#216-multi-module-memory-and-memory-operating-system)
  - [Version 2.17, relationship chain and time anchoring](#version-217-relationship-chain-and-time-anchoring)
  - [2.18 Memory Consolidation, Forgetting and refusal to Answer](#218-memory-consolidation-forgetting-and-refusal-to-answer)
  - [2.19 Memory Governance, Privacy and Evaluation Benchmarks](#219-memory-governance-privacy-and-evaluation-benchmarks)
  - [2.20 Complete Table of Memory Enhancement Methods](#220-complete-table-of-memory-enhancement-methods)
  - [2.21 Common Anti-Patterns](#221-common-anti-patterns)
  - [2.22 Self-organizing Memory Operating System and Learning Memory Control](#222-self-organizing-memory-operating-system-and-learning-memory-control)
  - [2.23 New Advances in Narrative, Skills and Procedural Memory](#223-new-advances-in-narrative-skills-and-procedural-memory)
  - [2.24 Fact - Map - Counterfactual Retrieval and Adaptive Memory](#224-fact---map---counterfactual-retrieval-and-adaptive-memory)
  - [2.25 Potential Token Memory, symbol memory and experience refinement](#225-potential-token-memory-symbol-memory-and-experience-refinement)
  - [2.26 Update of Governance and Evaluation Criteria for Multi-agent Shared Memory](#226-update-of-governance-and-evaluation-criteria-for-multi-agent-shared-memory)
- [Part III: Examples and Engineering Practices of Memory and Retrieval Computing](#part-iii-examples-and-engineering-practices-of-memory-and-retrieval-computing)
  - [3.1 RAG Parameters](#31-rag-parameters)
  - [3.2 Extended Reading: Memory Direction](#32-extended-reading-memory-direction)
  - [3.3 Memory and RAG Tools](#33-memory-and-rag-tools)
  - [3.4 Suggestions for Memory and Contextual Practice](#34-suggestions-for-memory-and-contextual-practice)
- [Part IV: Detailed Explanation and Analysis of Terminology](#part-iv-detailed-explanation-and-analysis-of-terminology)
  - [4.1 Detailed Explanation of Terms for Memory and Retrieval](#41-detailed-explanation-of-terms-for-memory-and-retrieval)
  - [4.2 One-sentence Comparison of Core Concepts](#42-one-sentence-comparison-of-core-concepts)
  - [4.3 Summary of Easily Confused Concepts Analysis](#43-summary-of-easily-confused-concepts-analysis)
  - [4.4 Deepening of Term Discrimination](#44-deepening-of-term-discrimination)
    - [4.4.1 Embedding and Vectorization](#441-embedding-and-vectorization)
    - [4.4.2 Memory and State](#442-memory-and-state)
    - [4.4.3 RAG and Retrieval](#443-rag-and-retrieval)
  - [4.5 Depth Comparison Table](#45-depth-comparison-table)
    - [4.5.1 Comparison of Four Memory Carriers](#451-comparison-of-four-memory-carriers)
    - [4.5.2 Comparison of Three Blocking Strategies](#452-comparison-of-three-blocking-strategies)
    - [4.5.3 Comparison of Retrieval Methods](#453-comparison-of-retrieval-methods)
- [Appendix A: Common Misconceptions about Memory](#appendix-a-common-misconceptions-about-memory)
  - [A.1 Misconceptions Related to memory](#a1-misconceptions-related-to-memory)
- [Appendix B: Memory Quality Screening Card](#appendix-b-memory-quality-screening-card)
  - [B.1 Quality Inspection Card](#b1-quality-inspection-card)
- [Appendix C: Study Checklist](#appendix-c-study-checklist)
  - [C.1 Memory](#c1-memory)
- [Appendix D: Declaration of Variable Numerical Caliber](#appendix-d-declaration-of-variable-numerical-caliber)
  - [D.1 Table of Variable Numerical Values](#d1-table-of-variable-numerical-values)
- [Appendix E: Quick Answers to 100 Questions](#appendix-e-quick-answers-to-100-questions)
  - [E.1 Memory and Synthesis (76-100)](#e1-memory-and-synthesis-76-100)
- [Appendix F: Engineering Q&A and Self-Test Questions](#appendix-f-engineering-qa-and-self-test-questions)
  - [F.1 Memory-related](#f1-memory-related)
  - [F.2 Memory Section](#f2-memory-section)
  - [F.3 Long Dialogue scenarios](#f3-long-dialogue-scenarios)
- [Introduction to Research Literature on Memory and Retrieval](#introduction-to-research-literature-on-memory-and-retrieval)
  - [Part VI Memory System: From Virtual Context to Agent Memory](#part-vi-memory-system-from-virtual-context-to-agent-memory)
    - [6.1 Overview](#61-overview)
    - [6.2 MemGPT: Operating System Memory for LLM (Packer et al., 2023)](#62-memgpt-operating-system-memory-for-llm-packer-et-al-2023)
    - [6.3 Generative Agents: Memory Flow, Reflection and Planning (Park et al., 2023)](#63-generative-agents-memory-flow-reflection-and-planning-park-et-al-2023)
    - [6.4 Production-grade Memory System (2025)](#64-production-grade-memory-system-2025)
    - [6.5 Review Literature: Moving towards a unified Classification Framework](#65-review-literature-moving-towards-a-unified-classification-framework)
    - [6.6 The Dispute between the Two Routes](#66-the-dispute-between-the-two-routes)
  - [Part Seven Retrieval Enhancement Generation: Externalizing Memory](#part-seven-retrieval-enhancement-generation-externalizing-memory)
    - [7.1 RAG: The Combination of Parametric and Non-Parametric Memory (Lewis et al., 2020)](#71-rag-the-combination-of-parametric-and-non-parametric-memory-lewis-et-al-2020)
    - [7.2 DPR: Dense Paragraph Retrieval (Karpukhin et al., 2020)](#72-dpr-dense-paragraph-retrieval-karpukhin-et-al-2020)
    - [7.3 Self-RAG: Internalizing Retrieval Decisions (Asai et al., 2024)](#73-self-rag-internalizing-retrieval-decisions-asai-et-al-2024)
    - [7.4 Subsequent extensions of RAG](#74-subsequent-extensions-of-rag)
    - [7.5 The Relationship between RAG and Memory](#75-the-relationship-between-rag-and-memory)
  - [Part Nine: Comprehensive and Open Research Topics](#part-nine-comprehensive-and-open-research-topics)
    - [9.1 Judgment on the Current Situation of the Field](#91-judgment-on-the-current-situation-of-the-field)
    - [9.2 Open Research Topics](#92-open-research-topics)
    - [9.3 Conclusions for Practitioners](#93-conclusions-for-practitioners)
  - [Summary table of references](#summary-table-of-references)
    - [L-A.5 Memory and Agents](#l-a5-memory-and-agents)
    - [L-A.6 retrieval enhancement generation](#l-a6-retrieval-enhancement-generation)

## Table Directory

- Table 1-1 Stratification by life cycle
- Table 1-2 Correspondence with Computer Storage Components
- Table 1-3 Core Operations of Memory
- Table 1-4 Similarity Measurement
- Table 1-5 Trade-offs of Retrieval Algorithms
- Table 1-6 Timeline of Concept Evolution
- Table 2-1 Definition and Evaluation Dimensions of Memory Enhancement Problems
- Table 2-2 External Retrieval Memory and RAG Full Chain
- Table 2-3 Factual Memory and Write Decisions
- Table 2-4 Memory Assessment Criteria and Indicators
- Table 2-5 Method Selection and Typical Combinations
- Table 2-6 Representative Quantitative Results of Memory Enhancement
- Table 2-7 Full Table of Memory Enhancement Methods (60 Types, Characteristics, Advantages and Disadvantages, Quantitative Results and Comparison with Representative Studies)
- Table 3-1 RAG Parameters
- Table 4-1 Memory and Retrieval
- Table 4-3 Comparison of Four Memory Carriers
- Table 4-4 Comparison of Three Blocking Strategies
- Table 4-5 Comparison of Retrieval Methods
- Table A-1 Misconceptions Related to Memory
- Table B-1 Quality Inspection Card
- Table D-1 Table of Variable Numerical Values (with Dates and Sources Marked centrally)

## Guide

 A memory-themed guide for readers with no prior knowledge. memory (information that is persistently saved across sessions and retrieved on demand) determines whether the system can continue previous knowledge, preferences, and conventions in subsequent interactions. Unlike the volatile context window in a single inference, memory constitutes a complete life cycle through writing, storage, retrieval, update and forgetting. This article focuses on memory classification, parametric and non-parametric routes, retrieval enhancement generation, agent memory systems, all known memory enhancement methods and research literature, providing accurate definitions, verifiable examples and implementable operation norms.
 The entire text does not use life-like metaphors but unfolds entirely through definitions, mechanisms, numerical examples, and engineering practices. Each professional term is briefly explained in parentheses when it first appears, and the fourth article provides a complete analysis by category. Where specific values and evaluation results are involved, the standards and sources should be marked. The original papers and official documents shall prevail.

 ---

## How to read this article

1. **Nouns are annotations.** When a professional term appears for the first time, a one-sentence explanation should be given immediately in parentheses. For example, "Memory (information that is persistently saved across sessions and retrieved on demand)".
2. **Definition first** For each concept, provide an accurate definition first, and then expand on the mechanism, numerical examples, and key points of the project.
3. **The principle can be verified.** Provide self-verifiable examples for key mechanisms (such as memory carrier comparison, retrieval fusion, versioning updates, and forgetting strategies) to avoid merely giving conclusions.
4. **Separate detailed explanations from quick references** The fourth part and the appendix provide detailed explanations of terms, common misunderstandings, screening cards, checklists, and quick answers to 100 questions, making it convenient for on-demand reference.

 Suggested reading sequence: First read the first article to establish the basic picture of the memory classification and retrieval system, then read the second article to master all known memory enhancement methods, and the third article to provide parameters and engineering practices. The fourth article and its appendices are for reference only.

 ---

 ---

# The first memory: Information Preservation Across Sessions

## 1.1 Why Do we need to remember

 The context window has three fundamental limitations:

1. **Limited** The capacity has an upper limit and cannot hold all the history and knowledge.
2. **Easily lost** The content is gone once the session ends and cannot be retained across sessions.
3. **Expensive** Long contexts are costly and have significant latency.

**Memory (The mechanism that enables agents to save and retrieve information across sessions)** It was born to break through these limitations. The memory system stores information outside the window and retrieves it as needed, enabling the agent to:

- Remember user preferences and provide personalized services across sessions.
- Accumulate task experience and avoid repetitive learning.
- Save the index of long documents and retrieve them as needed instead of stuffing them all into the window.

## 1.2 Classification of Memory

### 1.2.1 Stratification by life cycle

**Table 1-1 Stratification by life cycle**

| Hierarchy | Carrier | Lifespan | Typical content |
| ---- | ------------------ | ------- | -------------- |
| Working memory | Context window | Single reasoning | Information related to the current task |
| Short-term memory | Conversation summary, scrolling summary | Single session or multiple sessions | Key points of recent conversations |
| Long-term memory | Vector libraries, knowledge graphs, structured databases, files | Persistence | User profiles, domain knowledge, and historical experience |

### 1.2.2 Classification by storage form

- **Parametric Memory (the memory of knowledge encoded in the model weights)** Fast reading, no need for retrieval, but updates require retraining or **fine-tuning (small-scale retraining on a pre-trained model)** And it may be outdated or produced **hallucination (a model fabricates seemingly reasonable but incorrect content)**.
- **Non-parametric Memory (memory where knowledge is stored externally and retrieved on demand)** It can be updated in real time and traced, but it depends on the quality of retrieval.
- **In-context Memory (the information accumulated In this conversation)** It lies between the two and disappears at the end of the conversation.

> **Noun annotation **: ** Model weights (parameters learned internally by the model)**It is the numerical parameter learned by the model from the training data; ** vector database (a database specifically for storing vectors and supporting similarity search)**and ** A knowledge graph (a structure that organizes knowledge through an "entity-relationship" network)** They are two common external memory carriers.

### 1.2.3 Classification by content nature

- **episodic memory** Record specific events and experiences, such as "The user inquired about the refund process last Wednesday."
- **semantic memory** Record abstract knowledge and facts, such as "The user lives in Shanghai".
- **procedural memory** Record the skills and processes of how to do things, such as "Check the data source first and then write the summary when generating a report."

### 1.2.4 Correspondence with computer Storage Components

**Table 1-2 Correspondence with Computer Storage Components**

| Computer system | LLM/Agent correspondence | Corresponding basis |
| ------- | -------------- | ------------------ |
| CPU cache | KV Cache | Save the intermediate results of recent calculations to avoid duplicate calculations |
| Memory (RAM | Context window | Limited capacity, content loss after power failure or session end |
| Hard disk | External knowledge base/vector library | Persistent storage, readable repeatedly |
| Read-only firmware | Model parameters (parametric memory | After training is completed, it is fixed and cannot be rewritten at will during operation |

## 1.3 Typical Memory System Architecture

 A complete agent memory system usually has four layers:

1. **"Work level"** The current context window carries the information required for immediate reasoning.
2. **Buffer layer** Conversation summary or scrolling summary, compressing recent history.
3. **Persistent layer** External storage, organized by type - vector library (semantic similarity), knowledge graph (entity relationship), structured database (precise field), file (original document).
4. **Index/Retrieval layer** Responsible for retrieving relevant information. Commonly used methods include semantic search, keyword search, hybrid search and time decay sorting.

> **Noun annotation **: ** semantic search (searching for meanings that are similar rather than literal similarity)**Rely on ** Vectorization (embedding, the process of converting text into semantic vectors **"Calculation" ** Semantic similarity **; ** keyword search (search by literal matching)**Such as the traditional BM25; ** Hybrid retrieval **It is a combination of the two. ** time decay (the longer the information, the lower its weight)** Used for sorting.

## 1.4 Core Operations of Memory

**Table 1-3 Core Operations of Memory**

| Operation | Key issue | Common practices |
| --- | --------- | ------------------- |
| "Write | What's worth remembering? | Filter by importance, novelty, and explicit user instructions |
| Storage | How to organize? | Structured fields, vectorization, and index building |
| "Search | How to retrieve it? | Semantic similarity, keywords, timestamps, and importance weighting |
| Update | What should I do if there is an information conflict? | Version overwrite, timestamp priority, conflict marking |
| Forget | How to phase out those with limited capacity? | Time decay, access frequency, capacity pruning |

 Writing decisions is a challenge: writing too much leads to noise, while writing too little results in information loss. A hybrid strategy that combines explicit instruction priority with implicit importance assessment is usually adopted.

### 1.4.1 Write into the decision

 Common signals for determining whether a piece of information is worth writing:

- The user explicitly requests to remember (" Remember that I prefer concise answers ") - with the highest priority.
- The information has cross-session reuse value (user occupation, commonly used tools, project background).
- The information does not repeat the existing memory or update the old information.
- The information comes from reliable sources, not speculation.

### 1.4.2 Retrieval Strategy

 The quality of retrieval directly determines whether the memory is useful. Common practice

- **Semantic retrieval** Convert both the query and the memory into vectors and select the several with the highest similarity. Skilled at matching "similar meanings but different wordings".
- **Keyword search** Match literally (such as the BM25 algorithm). Skilled in precise terms and proper nouns.
- **Hybrid retrieval** Combine the two and use weighted or rearranged fusion results.
- **reranking** Re-rank the initial inspection results with a stronger model to enhance accuracy.

**Figure 1-2: The relationship between memory stratification and the flow of writing, retrieval, and forgetting**

```mermaid
flowchart TB
    subgraph Writing and organizing
        W1[Dialogue content and tool results] --> W2[Write to decisionADD / UPDATE / DELETE / NOOP]
        W2 --> W3[Fact extraction and summary compression]
    end
    subgraph Storage layering
        M1[Working memory: The current context window]
        M2[Episodic memory: Event records with timestamps]
        M3[Semantic memory: Facts, Entities and Knowledge Graphs]
        M4[Parametric memory: Knowledge in model weights]
    end
    W3 --> M2
    W3 --> M3
    M2 --> R[Retrieval and rearrangement]
    M3 --> R
    R --> M1
    M4 --> M1
    M1 --> O[Generate an answer]
    M2 --> F[Forgetting and archiving strategies]
    F --> M3
```

 Working memory is constrained by the capacity of the context window, while episodic memory and semantic memory break through this constraint through external storage. The forgetting strategy compresses low-value scenarios into high-level semantic facts, controlling storage growth and retrieval noise.

## 1.5 RAG complete technology stack

**RAG (Retrieval-Augmented Generation) ** It is a typical implementation of memory retrieval: before answering, relevant fragments are retrieved from an external knowledge base, and context is injected to enable the model to answer based on facts.

 A complete RAG system consists of the following steps

### 1.5.1 Document chunking

 Cut long documents into small pieces to facilitate retrieval and injection. The block strategy has a significant impact:

- **Fixed-length blocks** Splitting by the number of tokens is simple but may cut off semantics.
- **Overlapping blocks** Retain a certain degree of overlap between adjacent blocks to prevent the loss of boundary information.
- **Semantic blocking** Divide by semantic boundaries such as paragraphs and titles to maintain semantic integrity.
- **Structured partitioning** Split by document structure (such as Markdown title hierarchy).

 Block size is a trade-off: if the block is too large, it will occupy more Windows and generate more noise during injection. The block is too small, the semantics are incomplete, and the retrieval hit rate is low. The common values range from 200 to 1,000 tokens and need to be optimized according to the task.

### 1.5.2 Vectorization and Indexing

 Convert each block into a vector (embedding), store it in the vector library and establish an index. Common index structures

- **HNSW (Hierarchical Navigable Small World Diagram) ** Graph-based approximate nearest neighbor search is fast and has a high recall rate.
- **IVF (Inverted File Index, inverted file index) ** Cluster the vectors and search only within the relevant clusters.
- **FLAT (Brute Force Search) ** Precise but slow, suitable for small-scale data.

### 1.5.3 Retrieval and Rearrangement

 When a user asks a question, convert the question into a vector and retrieve similar blocks in the vector library. The initial inspection results are usually taken as top-k (such as the first 20 items), and then finely sorted using a rearrangement model. The most relevant several items (such as the first 5 items) are injected into the context.

### 1.5.4 Generation and Traceability

 Hand over the retrieved fragments along with the questions to the model, and require the model to answer based on the fragments and label the sources. This way, not only can external knowledge be utilized, but also factual basis can be traced, reducing the risk of hallucinations.

### 1.5.5 RAG Evaluation

 To evaluate the RAG system, one needs to look at retrieval and generation separately:

- **Retrieval index** Recall (the proportion of successfully found information in the search), Precision (the proportion of relevant information in the search results).
- **Generate indicators** Fidelity (faithfulness, answering whether the retrieved material is loyal), answer relevance (whether the question was answered).
- **End-to-end metrics** Such as multiple automated metrics provided by the RAGAS framework.

## 1.6 Memory and RAG

 The difference between RAG and memory:

- RAG tends to take external knowledge during queries, emphasizing the breadth of knowledge and the accuracy of retrieval.
- The memory system leans towards cross-session accumulation and personalization, emphasizing the writing of decisions, life cycles, and **User profile (a long-term description of user preferences)**.

 The architectures of the two are highly overlapping: RAG's knowledge base is the persistent layer of long-term memory. It can be said that RAG is an implementation of memory retrieval, and a complete memory system also includes writing, updating, forgetting and other links.

## 1.7 Typical Memory System

 The academic and industrial sectors have proposed various memory system architectures, among which the representative ones include:

- **MemGPT (Treating large models as operating systems, a hierarchical structure for managing context and external storage) ** Drawing on the idea of virtual memory in operating systems, let the model independently decide to switch information in and out between the main context and external storage.
- **Generative Agents (Stanford's Virtual Town research) ** Propose the mechanisms of memory stream, reflection and planning to enable agents to exhibit credible behaviors. Memory is recalled based on freshness, relevance and importance.
- **Mem0 ** The memory layer for production environments provides automatic writing, deduplication, update and retrieval.
- **Zep / Graphiti ** A time-aware memory system based on knowledge graphs can handle temporal relationships and information evolution.

 The common feature of these systems is that they upgrade memory from a "simple storage" to an "organized, life-cycle, and retriemable" subsystem.

## 1.8 Memory Assessment

 The key to evaluating the memory system lies in:

- **Recall accuracy** Whether the required information can be correctly retrieved.
- **"Write quality"** Whether the stored information is of high value and if there is any noise.
- **Conflict resolution** Whether the new and old information can be updated correctly when there is a contradiction.
- **Long-term consistency** Whether the memory remains coherent and timeless after multiple conversations.

 Commonly used evaluation sets include tasks for long conversation memory, which examine whether the agent can utilize the previously remembered information in subsequent conversations.

 ---

 ---

 This section elaborates on embedding models, similarity measures, retrieval algorithms, reordering, fusion, evaluation metrics, and forgetting mechanisms.

## 1.9 Selection of Embedded Models

 The embedding model converts text into vectors. Selection considerations

- **"Dimension"** Common dimensions include 768, 1024, and 1536. The higher the dimension, the stronger the expressiveness, but the higher the storage and computing costs.
- **Language support** Confirm that the model supports the target language. For Chinese scenes, select Chinese or multilingual embedding models.
- **Domain adaptation** General embedding models may perform poorly in professional fields (such as medicine and law), while domain-tuned models are better.
- **Performance** Rankings in standard evaluations (such as MTEB) can be used as a reference.

## 1.10 Similarity Measurement

**Table 1-4 Similarity Measurement**

| Measurement | Key points of the formula | Features |
| ----- | ------------ | ---------- |
| Cosine similarity | Dot product/(Length × length) | Eliminating the influence of length is the most commonly used |
| Dot product | Direct multiplication and summation | It retains length information and is fast |
| Euclidean distance | The modulus of the vector difference | The smaller the distance, the more similar they are |

 Most vector libraries default to using cosine similarity or normalized dot product.

## 1.11 Trade-offs in Retrieval Algorithms

**Table 1-5 Trade-offs of Retrieval Algorithms**

| Algorithm | "Speed" | Recall rate | Applicable scale |
| -------- | --- | ---- | --------- |
| "FLAT (Violent | slow | 100% | Small-scale (< 100,000) |
| HNSW | fast | high | Medium and large-scale |
| IVF | Faster | Medium to high | Large-scale |

HNSW achieves fast nearest neighbor search through a multi-layer graph structure and is the mainstream choice. Parameter `ef` The trade-off between (search width) control speed and recall: The larger the ef, the more accurate but slower it is.

## 1.12 The Function of rearrangement

 Initial inspection (vector retrieval) aims for recall, while reranking pursues accuracy. Reordering models are typically cross-encoders (where queries and documents are input into the model for scoring), which are more accurate but slower than bi-encoders (encoding separately).

 Typical process

1. Vector retrieval takes top-20 (fast, ensuring relevant documents are listed).
2. The reordering model scores and sorts 20 items.
3. Take top-5 and inject it into the context.

 This way, both recall and accuracy can be taken into account.

## 1.13 Fusion of Hybrid Retrieval

 Hybrid retrieval combining semantic retrieval and keyword retrieval, result fusion method:

- **Weighted summation** Weighting the scores of the two paths and then merging them.
- **Reverse Ranking Fusion (RRF** Sum up by the reciprocal of each ranking, without relying on the score scale.
- **Rearrangement and fusion** Merge the two candidate paths and rearrange them uniformly.

 The advantage of RRF is that it does not require normalized fractions and is easy to implement.

## 1.14 Search for evaluation indicators

- **Recall@k ** The proportion of relevant documents hit among the first k results.
- **Precision@k ** The proportion of relevant documents among the first k results.
- **MRR (Mean Reciprocal Rank) ** The average of the lowest ranking of the first related result.
- **NDCG ** Consider the ranking quality of the relevance level.

 Retrieval evaluation requires labeled data (which documents are related to which queries). Constructing the annotation set is an important investment in the RAG project.

## 1.15 The forgetting mechanism of memory

 Forgetting is a necessary function of the memory system to prevent the storage from growing infinitely:

- **Time decay** The longer a memory has not been accessed, the lower its weight.
- **Visit frequency** Memory retention for high-frequency visits and elimination for low-frequency ones.
- **Capacity trimming** When the capacity limit is exceeded, delete the one with the lowest weight.
- **Explicit deletion** The information requested by the user to be deleted will be removed immediately.

 Be cautious when forgetting: Mistakenly deleting valuable information can reduce the quality of the system. Soft deletion marks are usually retained and can be recovered.

 ---

 ---

1. **"2020 ** RAG proposed introducing retrieval into generation.
2. **"2023 ** MemGPT proposes virtual memory-based context management. Generative Agents demonstrate the memory flow architecture.
3. **From 2024 to 2025 ** Production-grade memory systems such as Mem0 and Zep have emerged; Memory has become a standard feature of intelligent agents.

**Table 1-6 Timeline of Concept Evolution**

| Period | Field | Key event | Representative work |
| ----------- | --------- | ----------------------------------------------------------------------- | -------------------------------------- |
| The 1990s | Word segmentation | Word-level word segmentation is the main method, which is limited by the scale of the word list and unregistered words | Word-level language model |
| In 2014 | Attention | Attention was first used in neural machine translation | Bahdanau et al |
| "2015 | Word segmentation | BPE introduces neural machine translation to address rare words | Sennrich et al |
| In 2016 | Word segmentation | WordPiece was used in Google Translate and later became the BERT tokenizer | Schuster & Nakajima |
| "2017 | "Architecture | Transformer proposes self-attention | Vaswani et al |
| In 2018 | Word segmentation and structure | SentencePiece released; GPT and BERT establish two pre-training paradigms | Kudo & Richardson;" Radford et al. Devlin et al |
| In 2019 | Word segmentation and context | Byte-level BPE is used for GPT-2; Transformer-XL introduces fragment recursion | Radford et al. Dai et al |
| "2020 | Location encoding and memory | RoPE and ALiBi proposed; RAG introduces retrieval into generation | Su et al. Press et al. Lewis et al |
| "2021 | Computational efficiency | FlashAttention optimizes the calculation of attention | Dao et al. |
| "2022 | Hints and Caching | The thinking chain reveals reasoning ability; Service providers have begun to offer prompt caching apis | Wei et al |
| "2023 | Context and Memory | 128K and 200K long context models have emerged. Lost in the Middle was reported; MemGPT and Generative Agents were proposed | Liu et al. Packer et al. Park et al |
| "2024 | Context, caching and memory | The million-level context model and evaluation system are well-developed. Automatic caching and multi-breakpoint maturation; Mem0 and Zep emerged | Hsieh et al. Chhikara et al |
| From 2024 to 2025 | Memory system | Production-level memory systems have become standard equipment for agents. Refinement of long-term memory benchmarks | Wu et al. LongMemEval; Maharana et al. LoCoMo |

 The years in the table correspond to the nodes of public publication or release. For specific information on the papers, please refer to Appendix L-A of the literature.

 ---

 ---

# The second part covers all known memory enhancement methods

 This special topic systematically organizes the specific methods used to enhance memory in Large Language Model (LLM, a neural network trained with massive text and capable of understanding and generating text) and Agent (Agent, a program that can automatically invoke tools and complete tasks in multiple steps) systems. Each type of method is developed in the order of "definition - mechanism - operational steps - cost and boundary - research source". Professional terms are annotated in parentheses when they first appear, and research conclusions are all indicated in specific papers.

## 2.1 Problem Definition and Evaluation Dimensions of Memory Enhancement

 The goal of enhancing memory is to enable the system to correctly use the information that has appeared before in subsequent interactions without infinitely expanding a single input. Here, it is necessary to distinguish four independent capability dimensions:

**Table 2-1 Definition and Evaluation Dimensions of Memory Enhancement Problems**

| "Dimension" | Definition | Typical failure |
| ---- | ------------------- | ----------------- |
| Storage capacity | The total amount of information that the system can store | When the number of sessions increases, early information is overwritten or discarded |
| Retrieve the recall | Whether a certain piece of information can be found when needed | Entries with similar semantics but different entities were mistakenly taken |
| The facts are accurate | Whether the content retrieved and written into the response is consistent with the original record | The summarization process generates assertions that are not present in the original text |
| Consistent time | Can information updates and invalidations be handled correctly | The user still answers the old address after changing it |

 Di Wu et al. in "LongMemEval: "Benchmarking Chat Assistants on Long-Term Interactive Memory" (arXiv:2410.10813 In ICLR 2025, long-term memory capabilities are decomposed into five items: information extraction, multi-session reasoning, temporal reasoning, knowledge update, and rejection of answers. It is reported that commercial chat assistants and long context models have experienced an accuracy decline of approximately 30% in memory tasks of continuous interaction. Adyasha Maharana et al. In Evaluating Very Long-Term Conversational Memory of LLM Agents (arXiv:2402.17753) The LoCoMo benchmark was constructed in ACL 2024, reporting that the F1 value of humans on the question-answering task (the harmonic average of precision and recall, measuring both accuracy and completeness) was 87.9, while the best model at that time was 32.4. It was also observed that long contexts would amplify the tendency to force answers to unanswerable questions (the adversarial class F1 was 2.1 in a 16K context). These two benchmarks provide comparable measurement metrics for memory enhancement methods.

## 2.2 Enhanced intra-parameter memory

**parametric memory (writing knowledge into the model weights themselves)** Change the model parameters by continuing training.

- **continued pretraining (continuing training with domain corpora after general training)** Incorporate a large number of domain documents into the training corpus. The advantage is that no additional calls are required during retrieval, while the disadvantages are high cost, long update cycle, and easy occurrence **catastrophic forgetting (catastrophic forgetting, where the performance of old tasks drops significantly when learning new tasks)**.
- **Instruction fine-tuning and Low-Rank Adaptation (LoRA, Low-rank Adaptation, freezing the original weights and only training the increment of the product of two small matrices)** Fixed role Settings, output formats, and domain terms can be solidified into a lightweight adapter to reduce the Token overhead of repeatedly injecting these contents in each request. The incremental parameter number of LoRA is much smaller than that of full fine-tuning, making it suitable for diversified deployment.
- **knowledge editing (fixed-point modification of a model's representation of a specific fact)** It is suitable for correcting a small amount of clear facts, but it is difficult to expand to massive and frequently changing user information.

 Boundary: Intra-parameter memory is suitable for stable, low-frequency changes, and knowledge shared across all users. It is not suitable for each user's unique and constantly updated personal facts. Lewis et al. In "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (arXiv:2005.11401) In NeurIPS 2020, a comparison between parametric memory and non-parametric memory was proposed, pointing out that externalizing knowledge as retriemable documents can update knowledge without changing the weights, which becomes the starting point of the subsequent external memory route.

## 2.3 Enhancement of in-context memory

**in-context memory (putting historical information directly into this input)** It is the most direct approach, including four granularities:

1. **Full historical injection** Spell all historical dialogues into the prompt words. The information remains intact, but the Token cost increases linearly with each round and triggers intermediate forgetting (see 1.15 3.4).
2. **sliding window (retaining only the most recent N rounds or the most recent N tokens)** The cost has an upper limit, but the early facts are permanently lost.
3. **recursive summarization (handing over the old dialogue to the model to generate a summary and then using the summary to replace the original text)** Charles Packer et al. explicitly pointed out in "MemGPT: Towards LLMs as Operating Systems" (arXiv:2310.08560) that recursive summaries are essentially lossy and can cause irrecoverable memory loopholes.
4. **structured state (maintaining current known facts, task progress, and user preferences with fixed-field JSON objects)** In each conversation, only the changed fields are updated. When injecting, only the status object is passed instead of the entire original text. It is suitable for scenarios with clear slots (such as work orders, ticket booking, and form filling), but the cost is the need to pre-design the schema (data structure definition).

## 2.4 External Retrieval Memory and RAG Full Chain

**Retrieval Augmented Generation (RAG, retrieval-augmented generation, first retrieving relevant fragments from external materials and then allowing the model to respond based on them)** Externalize the memory as a collection of queryable documents. Yunfan Gao et al. in "Retrieval-Augmented Generation for Large Language Models: In "A Survey" (arXiv:2312.10997, 2023), the process is divided into three stages: before search, during search, and after search. The engineering implementation can select the methods segment by segment according to the following table:

**Table 2-2 External Retrieval Memory and RAG Full Chain**

| "Stage | Method | Mechanism and Origin |
| --- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Index | semantic chunking (dividing into blocks based on title hierarchy and semantic boundaries rather than a fixed number of characters | Reduce the retrieval noise caused by multiple topics being mixed into one block |
| Index | parent-child chunking (small blocks for matching and large blocks for injection) | Take into account both matching accuracy and context completeness |
| Index | Suppose Document Embeddings (HyDE, Hypothetical Document Embeddings) | Luyu Gao et al. "Precise Zero-Shot Dense Retrieval without Relevance Labels" (arXiv:2212.10496, 2022): First, let the model generate a hypothetical answer, and use its vector to retrieve the real document to shorten the expression differences between short questions and long documents |
| "Search | hybrid search (parallel of dense vector and BM25 word frequency search) | Dense retrieval captures semantics. BM25 captures precise strings such as proper names, numbers, and error codes |
| "Search | Reciprocal Rank Fusion (RRF, Reciprocal Rank Fusion, by ranking and merging) | Gordon V. Cormack, Charles L. A. Clarke, Stefan Büttcher"Reciprocal Rank Fusion outranks Condorcet and individual Rank Learning Methods" (SIGIR 2009): `score(d) = Σ 1 / (k + rank_i(d))`, ` k`Always take 60 and do not rely on the dimensions of various scores |
| "Search | Query rewriting and multi-query (multi-Query, rewriting a question into multiple variants and taking the union) | Alleviate the inconsistency between user descriptions and document descriptions |
| After retrieval | reranking (re-scoring candidate segments using a cross-encoder) | The cross-encoder reads both the problem and the fragment simultaneously, and its accuracy is higher than that of the dual encoder that only reads the ratio vector |
| After retrieval | Self-reflective retrieval (Self-RAG | Akari Asai et al. "Self-RAG: "Learning to Retrieve, Generate, and Critique through Self-Reflection" (arXiv:2310.11511, ICLR 2024): The model decides on demand whether to retrieve and output reflection markers |
| After retrieval | Error Correction Retrieval (CRAG | Shi-Qi Yan et al. "Corrective Retrieval Augmented Generation" (arXiv:2401.15884, ICLR 2024): Score the retrieval quality, trigger supplementary retrieval or regression to parametric knowledge when the score is low |
| After retrieval | Graph Structure Retrieval (GraphRAG | Darren Edge et al. "From Local to Global: A Graph RAG Approach to Query-Focused Summarization" (arXiv:2404.16130, 2024) First, extract the entity relationship diagram and summarize the community, which is suitable for cross-document global questioning |

 The key constraint of RAG is that the retrieval quality determines the upper limit of the response. If the correct fragment does not enter the candidate set, no matter how strong the subsequent generation is, it cannot make up for it. Therefore, recall (the proportion of relevant fragments retrieved) usually takes precedence over sorting accuracy.

## 2.5 Hierarchical Virtual Context Management

Proposed by Charles Packer et al. in "MemGPT: Towards LLMs as Operating Systems" (arXiv:2310.08560) **virtual context management (treating the limited context window as the main memory and the external storage as the disk, with the model explicitly swapping in and out through function calls)**. Its structure includes:

- **main context** System instructions, current conversations, a small amount of core memory and tool definitions always occupy the window.
- **external context** Historical sessions, long documents, and archived memories can be retrieved and loaded as needed.
- **interrupts (control messages inserted at runtime)** When the context approaches the upper limit or the state needs to be saved, pause the generation and let the model perform the swap or retrieval function, then resume the generation.

 The value of this mechanism lies in leaving the part of "when to remember and what to remember" to the model for decision-making, rather than relying entirely on a fixed window. The limitation lies in the stability of function calls that rely on the model, and incorrect substitution decisions can directly lead to information loss.

## 2.6 Fact-level Memory and Write Decisions

 Prateek Chhikara et al. in "Mem0: In "Building Production-Ready AI Agents with Scalable Long-Term Memory" (arXiv:2504.19413, ECAI 2025), memory is advanced from "whole-text storage" to "atomic fact storage". The pipeline is divided into two steps: first, significant facts are extracted from the dialogue, and then four types of decisions are made one by one on the existing memory

**Table 2-3 Factual Memory and Write Decisions**

| Decision-making | Meaning | Trigger condition |
| ------ | ------ | ------------------ |
| ADD | A new fact has been added | New facts that had not been recorded before emerged |
| UPDATE | Modify the existing facts | The new information and the old facts point to the same entity and their attributes are updated |
| DELETE | Delete the existing facts | The user withdrew and the fact was explicitly denied |
| NOOP | Do not operate | Repetition, idle talk, and no long-term value |

This system also supports `user_id` / ` agent_id ` / ` session_id ` / ` app_id` Multi-level scope isolation is provided, and graph memory variants are offered to express the relationships between entities. The advantage of fact-level memory over full-segment storage lies in conflict resolution and targeted updates: when users change their preferences, they only need to update one record, without having to have two contradictory histories appear simultaneously in the search results.

## 2.7 Temporal Knowledge Graph and Graph Memory

**temporal knowledge graph (a graph structure with "entity-relation-entity" triples as nodes and each fact labeled with a valid time interval)** It is used to express "who published what fact about what at what time and whether it changed later".

- Bernal Jimenez Gutierrez et al. in "HippoRAG: Inspired Long-Term Memory for Large Language Models (arXiv:2405.14831) In NeurIPS 2024, the model is first used to extract named entities and triples from documents to form a knowledge graph. During retrieval, entities are extracted from questions as the starting points on the graph, and then **Personalized PageRank (a ranking algorithm that propagates weights ona graph starting from a specified point)** Expand along the graph and sort the paragraphs by summarizing the probability of the nodes. This paper reports a maximum improvement of approximately 20% in multi-hop question answering. A single-step search can achieve results comparable to or even better than iterative search IRCoT, with costs 10 to 30 times lower and speeds 6 to 13 times faster.
- The Zep/Graphiti route proposed by Rasmussen et al. combines temporality with graph structure, supports version evolution of facts and failure labeling, and is suitable for scenarios where time-condition questions such as "What position was he in last month?" need to be answered.

 The cost of graph memory is high extraction and maintenance overhead, and extraction errors can spread along the graph. It is suitable for scenarios with dense physical relationships and long time spans, but not for plain text chats.

## 2.8 Dynamic Linking and Self-evolving Memory

Proposed by Wujiang Xu et al. in "A-MEM: Agentic Memory for LLM Agents" (arXiv:2502.12110, NeurIPS 2025) **Intelligent type memory (agentic memory, where the model autonomously generates indexes, builds links and updates old memory instead of performing pre-written fixed operations)**. Each new memory is written as a structured note containing context descriptions, keywords, and tags. The system then retrives historical notes to establish semantic links and triggers an update of the context representation of existing notes when a new note is added. This paper reports superiority over the existing baselines on six fundamental models. Compared with the graph memory of fixed schema, dynamic linking does not require the pre-definition of relationship types and is more adaptable. The cost is that the number of model calls during writing is higher, and the quality of the link depends on the model's judgment.

## 2.9 Reflection, Abstraction and Forgetting mechanisms

- **Reflection and hierarchical abstraction** : Joon Sung Park et al. in "Generative Agents: The three-stage architecture of memory flow, reflection and planning was proposed in "Interactive Simulacra of Human Behavior" (arXiv:2304.03442, UIST 2023). Memory retrieval is weighted and scored based on relevance, novelty and importance. When sufficient experience has been accumulated, the model integrates scattered events into high-level inferences and writes them back into the memory stream. The ablation experiment reported by Park et al. in this paper indicates that the three components of memory, reflection, and planning are all indispensable for behavioral credibility.
- **Forgetting curve** : Wanjun Zhong et al. In "MemoryBank: In "Enhancing Large Language Models with Long-Term Memory" (arXiv:2305.10250, 2023), a mechanism was introduced where memory intensity decayed over time and enhanced when recalled, and memories with intensity lower than the threshold were regularly moved into the archiving area. Its engineering value lies in providing a deterministic capacity control strategy rather than an infinite accumulation.
- **Refusal to answer and uncertainty** Di Wu et al. listed rejection of answers as one of the core capabilities in LongMemEval because when no basis can be found in history, if the model forces the generation of answers, it will create false memories. In engineering, when the retrieval score is lower than the threshold, "Not found in the record" can be directly returned, and the original evidence fragments can be retained for verification.

## 2.10 Memory Operation Norms: Write, Retrieve, Update, Forget

 When the above-mentioned methods are implemented at the practical level, they can be summarized into five operations and their respective key control points:

1. **"Write** First, make a value judgment (whether it is useful across sessions), then extract atomic facts and attach timestamps, source sessions, and scope tags. Avoid indiscriminately writing the entire original dialogue.
2. **Storage** Stratified by "fact library + vector index + keyword index + optional graph", the original text and the extracted facts are bidirectionally linked to ensure that each conclusion can be traced back to the original text.
3. **"Search** Recall candidates through mixed retrieval, tighten them with reordering, and then weight them by novelty and importance. Set a lower score limit. If the score is below the lower limit, it will trigger a rejection of the answer or expand the search range.
4. **Update** Conflict resolution is performed on the same attribute of the same entity, retaining the time interval of the old value instead of directly erasing it, to support the time-based question of "previously A, now B".
5. **Forget** Clear or archive according to three types of conditions: TTL, access frequency, and capacity upper limit. Information involving user withdrawal must be simultaneously deleted from the vector index, graph and cache to avoid residue.

## 2.11 Memory Assessment Criteria and Indicators

**Table 2-4 Memory Assessment Criteria and Indicators**

| Benchmark | Source | Scale and Focus |
| ----------- | ---------------------------------------------- | ----------------------------------------------------------- |
| LoCoMo | Maharana et al. 2024, arXiv:2402.17753, ACL 2024 | The public version features 10 super-long multi-session dialogues, approximately 1,540 non-adversarial questions and answers, including single-hop, multi-hop, temporal, open domain, adversarial categories, and event summaries |
| LongMemEval | Wu et al. 2024, arXiv:2410.10813, ICLR 2025 | 500 manually compiled questions; The S file is approximately 115K tokens, and the M file is approximately 500 sessions and 1.5M tokens. The five abilities are scored separately |
| RAGAS | Es et al. 2024, arXiv:2309.15217, EACL 2024 | Metrics such as fidelity, answer relevance, context relevance, and context recall for retrieval enhancement systems |

 Common metrics include fact accuracy, retrieval recall rate, time consistency, write latency, and storage cost per session. It should be noted that different reports may use different versions of public data and evaluation categories on LoCoMo. When citing scores, the data version and evaluation criteria must be retained.

## 2.12 Method Selection and Typical Combinations

**Table 2-5 Method Selection and Typical Combinations**

| Scene features | Recommended method combination | Main reasons |
| -------------------- | ---------------------------------- | ----------------- |
| User preferences and personal facts continue across sessions | Fact extraction + scope isolation + conflict resolution (Mem0 class) | Update orientation, deletion, and auditability |
| Q&a on large-scale document libraries | Semantic segmentation + hybrid retrieval + RRF + reordering | Both recall and accuracy are taken into account, and knowledge can be added or deleted at any time |
| Multi-hop association and entity evolution questions | Knowledge graph index + Personalized PageRank (HippoRAG class) | Integrate scattered evidence along the relational path |
| Ultra-long document analysis and stable tool invocation | Hierarchical pagination of main context and external context (MemGPT type) | Break through the hard upper limit of the window and let the model decide to switch in and out |
| Simulation agents that require behavioral consistency | Memory stream + Reflection + planning (Generative Agents class) | Abstract a high-level self-consistent portrait from the event |
| Stable knowledge shared by all users, such as role Settings and output formats | In-parameter adaptation (LoRA) or fixed system prompt | No search required, no repeated injection needed |

 When combining, follow one constraint: the more proactive the writing end is, the more necessary the corresponding conflict resolution and deletion paths are. Otherwise, the more memories there are, the more contradictory records there will be, and the retrieval noise will increase with the scale.

 ---

 ---

## 2.13 Methods of Memory Enhancement: Map and Classification Principles

 The goal of memory enhancement is to enable the system to correctly use the information that has appeared before in subsequent interactions without infinitely expanding a single input. Sumers et al. classified agent memory into working memory in "Cognitive Architectures for Language Agents" (arXiv:2309.02427, 2023, CoALA framework). There are four types of memory: the information being used in the current context, episodic memory (specific experiences with timestamps), semantic memory (stable facts and preferences across contexts), and procedural memory (skills, rules and operation methods). Hu et al. further pointed out in "Memory in the Age of AI Agents: A Survey" (arXiv:2512.13564, 2025) that the consolidation of episodic memory to semantic memory, the transformation to weighted implicit knowledge, and the governance of multi-agent memory remain active topics.

According to the **Storage location and implementation route** All known memory enhancement methods can be divided into seven groups, which is also the basis for sorting the unified comparison table at the end of this section:

1. **In-parameter memory** Write knowledge into the model weights or trainable memory units.
2. **In-context memory** Put the history directly into this input and constrain the length with a window, summary, or state.
3. **Retrieval and RAG memory** Externalize the data or experiences as a searchable index and retrieve them as needed.
4. **Operating system-style hierarchical memory** Explicit paging and scheduling between the primary context and external storage.
5. **Facts and Structured Memory** Organize updatable records in the form of atomic facts, sequence diagrams, or dynamic links.
6. **Cognitive and behavioral level memory** Maintain long-term consistency through reflection, abstraction, forgetting, skill accumulation and refusal to answer.
7. **Governance and Evaluation** Scope isolation, conflict resolution, privacy compliance and benchmarking.

## 2.14 New Advances in In-Parameter Memory

 In addition to the three basic routes of continuous pre-training, instruction fine-tuning and LoRA adaptation, and knowledge editing, the model-driven school proposes introducing read-write memory units into the architecture:

- **Memorizing Transformers ** Wu et al. 's "Memorizing Transformers" (arXiv:2203.08913, 2022) introduced an external KV memory bank into the Transformer, retrieving historical key-value pairs using k-nearest neighbors during inference and fusing them into attention. The perplexity of the report on long text tasks has decreased by approximately 4%.
- **MemoryLLM ** : Wang et al. "MemoryLLM:" Towards Self-Updatable Large Language Models (arXiv:2402.04624, ICML 2024) inserts updatable memory tokens at each layer, freezes pre-training parameters and continuously integrates new knowledge through read-write gating Combat forgetting at a fixed capacity.
- **Memory³ and MemOS activate memory ** Unify the scheduling of explicit memory, activation status and parameter memory; MemOS (arXiv:2505.22101, 2025) encapsulates memory content and metadata such as source and version in MemCube, supporting migration and integration among plaintext, activation, and parameter forms.

 The advantages of this type of method are low read latency and deep integration with model representation. The cost is that the model needs to be modified or retrained, it cannot be directly applied to closed-source apis, and the update granularity is not as auditable as that of external records.

## 2.15 Procedural Memory and Verbal Feedback Memory

**skill library (which persists reusable operation codes or processes in the form of natural language descriptions and executable artifacts)** Keep "how to do it" as a memory. Voyager (Wang et al., arXiv:2305.16291, 2023) automatically refines, validates and indexes skills in an open-world environment, enabling subsequent tasks to combine and invoke existing skills, representing the engineering route of procedural memory.

**verbal reinforcement memory (Write the failure reasons and improvement suggestions as text and store them in the short-term buffer for reuse in the next round)** It was proposed by Shinn et al. in "Reflexion: Language Agents with Verbal Reinforcement Learning" (arXiv:2303.11366, 2023). After an action fails, the agent generates a self-reflection summary, which, along with the task trajectory, enters the next round of prompts, achieving trial-and-error accumulation in text form without the need for gradient updates. The limitations are that the reflection quality depends on the self-diagnostic ability of the model and the buffer length is limited.

## 2.16 Multi-module Memory and memory Operating System

**MemOS (MemOS: A Memory OS for AI System, arXiv:2505.22101, 2025) ** Treat memory as a system resource as important as computing power, provide unified representation, scheduling and evolution, and record the source and version with MemCube.**MemoryOS (arXiv:2506.06326, 2025) ** It adopts a three-level storage system of short-term, medium-term and long-term (real-time dialogue, topic integration, personalized knowledge accumulation) and a four-function closed loop of storage, update, retrieval and generation.**MIRIX (arXiv:2507.07957, 2025) ** Memory is divided into six types of components, with the meta-memory manager routing writes and the dialogue agent determining the components that need further retrieval. This belongs to a multi-agent collaborative memory architecture.

 Compared with the two-layer pagination of main context and external context of MemGPT, this type of system adds type routing and lifecycle governance, making it suitable for enterprise deployment with many components and detailed permissions. The cost is a significant increase in the complexity of architecture and operation and maintenance.

## Version 2.17, relationship chain and time anchoring

 Facts evolve over time. Simply overwriting old values would lose the time-based questioning basis of "it was A before and it is B now". Three types of supplementary mechanisms can be adopted in engineering:

1. **Relational versioning**: To `updates`(Contradiction or correction)` extends `(Supplementary details)` derives` (Infer from multiple memories) Mark the relationships between memories and retain the version chain instead of physically deleting.
2. **Dual timestamps**: `documentDate ` The source of the record is written as time.`eventDate` Record the occurrence time of the said event. The separation of the two can support temporal reasoning and knowledge update determination.
3. **Edge invalidation annotation** In the time series knowledge graph, Zep/Graphiti marks old edges that have been overturned by new facts as invalid and retains their validity period instead of erasing history.

 Di Wu et al. listed knowledge update and temporal reasoning as core capabilities in LongMemEval (arXiv:2410.10813, ICLR 2025); The accuracy rate of the commercial system on the full historical baseline of 115K Tokens is approximately 60.2%, while the structured memory system can significantly improve the scores of these two types of problems through versioning and mixed retrieval. It should be noted that the evaluation configurations (Recall@20, aggregation or not, answer models) of different systems are different, and the scores cannot be directly compared horizontally.

## 2.18 Memory Consolidation, Forgetting and refusal to Answer

**consolidation (abstracting multiple specific experiences into stable rules)** The reflection mechanism corresponding to Generative Agents and the "context → semantics" path of CoALA; It compresses storage and enhances generalization, but the abstraction process may erase precise wording. Therefore, records involving amounts, dates, and commitment terms should retain the original Pointers.

**"forgetting" (clearing or archiving memories by time, access frequency or capacity limit)** There are both the memory strength attenuation curves of MemoryBank and deterministic strategies based on TTL and quotas. Forgetting is not only a capacity control measure but also a privacy compliance requirement: the information withdrawn by users must be simultaneously deleted from vector indexes, graphs, structured fact libraries, and prompt caches.

**abstention (clearly stating "not found" when no evidence can be found in history)** It is listed as one of the five core capabilities by LongMemEval. In engineering, when the retrieval score is below the threshold, it directly returns "Not found in the record" and retains the original evidence fragments for verification, which can suppress the generation of false memories.

## 2.19 Memory Governance, Privacy and Evaluation Benchmarks

In a multi-user environment, memory must be pressed `user_id`, ` agent_id `, ` session_id `, ` app_id` For scope isolation, perform permission filtering first and then calculate similarity during retrieval. Semantic memory, with the design goal of persistent preservation, is the layer with the highest risk in retaining personally identifiable information (PII, information that can be independently identified as a natural person), and it must be accompanied by retention periods, deletion paths, and audit logs.

**Table 2-6 Representative Quantitative Results of Memory Enhancement**

| Method or system | Source | Report results | Caliber and Limitations |
|------------|------|----------|------------|
| LongMemEval | Wu et al., ICLR 2025, arXiv:2410.10813 | GPT-4o only looks at the session oracle with answers at 87.0%, and the full history of approximately 115K tokens at 60.6% (absolute drop of 26.4 points, relative drop of 30.3%). The summary report indicates that the relative accuracy of business assistants and long context models has decreased by approximately 30% during continuous interaction | 500 manually compiled questions, divided into five abilities; oracle and Full History are two different Settings, not a single capability score |
| LoCoMo | Maharana et al., ACL 2024, arXiv:2402.17753 | Table 2 of the paper shows that the human F1 is 87.9 and the overall highest gpt-4-turbo 128K is 51.6. The gpt-3.5-turbo-16k adversarial F1 is only 2.1 (the 4K gpt-4-turbo is 70.2). | The paper consists of 50 dialogues/approximately 7,512 questions, while the public version has 10 dialogues/approximately 1,540 questions and does not include adversarial types. The scores cannot be directly aligned |
| MemGPT | Packer et al., arXiv:2310.08560 | The DMR benchmark was 93.4% (judged by GPT-4-Turbo; the recursive summary baseline was 35.3%) | Recursive summaries are lossy and dependent on the stability of function calls |
| Mem0 | Chhikara et al., ECAI 2025, arXiv:2504.19413 | LoCoMo J=67.13 (single hop) /51.15 (multiple hop) /72.93 (open domain) /55.51 (timing), 26% higher than OpenAI's built-in memory; p95 latency 1.44s vs. historical 17s (-91%), Token cost over -90%, 1.7k vs. 26k tokens/conversations; In 2026, the official new algorithms self-report: LoCoMo 92.5, LongMemEval 94.4 | Self-evaluation of the paper, LoCoMo small sample size; The new algorithm in 2026 is self-tested by manufacturers and not subject to peer review |
| Zep / Graphiti | Rasmussen et al., arXiv:2501.13956 | DMR 94.8% vs MemGPT 93.4%; LongMemEval-S (GPT-4o) 71.2% vs 60.2% throughout history (with the highest aggregation boost of 18.5%), median latency 2.58s vs 28.9s (approximately -91%), context 1.6k vs 115k tokens | The baseline configuration of the project self-description needs to be retested independently. The EverMemOS paper measured Zep LoCoMo at 85.22% in accordance with the same protocol |
| HippoRAG | Gutiérrez et al., NeurIPS 2024, arXiv:2405.14831 | Multi-hop question answering can be improved by up to approximately 20%, single-step search can reach or surpass iterative search IRCoT, with costs 10 to 30 times lower and speeds 6 to 13 times faster | Rely on the quality of entity extraction |
| RAGAS | Es et al., EACL 2024, arXiv:2309.15217 | Provide metrics such as fidelity, answer relevance, context relevance, and context recall | The indicators rely on the evaluation model and reference set |
| ConvoMem | Salesforce Research, November 2025, arXiv:2511.10523 | 75,336 questions / 100 roles / 6 types of evidence; The first 30 sessions have the best full-history injection effect, with approximately 150 sessions still available. After that, it is recommended to search or mix the solution. Gemini 2.5 Pro 89.4% on 300 session user facts | The enterprise session benchmark and the length threshold vary according to the model |

 The data versions, evaluation categories and response models of different benchmarks are inconsistent. The referenced scores must retain the data version and evaluation criteria. Supplementary 2026 Unified Protocol Comparison (EverMemOS paper, GPT-4.1-mini answer, average of three judges): EverMemOS LoCoMo 93.05% / LongMemEval 83.00% / average 2.3k Token, Zep 85.22% / 63.80%† / 1.4k, MemOS 80.76% / 77.80%† / 2.5k MemU 66.67% / 38.40%† / 4.0k, MEMO 64.20% / 66.40%† / 1.0k, MemoryOS 60.11% / unreported / 5.5k; † Taken from the official MemOS list (2025-11-06), not a re-run.

## 2.20 Complete Table of Memory Enhancement Methods

 The following table lists 60 known methods by storage location and implementation route. "Information loss" refers to the recoverability of memory during writing, compression or forgetting. "Update cost" refers to the computational and invocation overhead required to add or modify a fact. The quantification result column only includes clear values given by named papers or official reports. Entries without public quantification are marked as "-". The base models, data versions, judges and indicators of different studies are inconsistent, and the values cannot be directly compared horizontally.

**Table 2-7 Full Table of Memory Enhancement Methods (60 Types, Characteristics, Advantages and Disadvantages, Quantitative Results and Comparison with Representative Studies)**

| "Number" | Method | Function layer | Characteristics and Mechanisms | Advantages | Disadvantages and Risks | Applicable scenarios and premises | Represents research/source | Quantitative results (named report value/caliber) |
| --- | ------------------------------------ | ------- | ------------------------------------------------ | -------------------------------------------------------- | --------------------- | --------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| M01 | Continuous pre-training | Within the parameters | Continue to train the model weights with the domain corpus | No need for retrieval during reasoning and wide coverage | High cost, long cycle, and catastrophic forgetting | Stable and fully user-shared domain knowledge | Continuous pre-training practice in the field | — |
| M02 | Instruction fine-tuning and LoRA | Within the parameters | Freeze the original weights and train low-rank increments to adapt to the fixed Settings | Small increment, flexible deployment, and no need for repeated injection | Updates require retraining or switching adapters | Fixed roles, formats and terms | Hu et al. 2022 (LoRA) | — |
| M03 | Knowledge editing | Within the parameters | Fixed-point modification of the model's representation of specific facts | Correct a few facts in a targeted manner | It is difficult to expand to a vast amount of high-frequency changing information | A small number of clear factual corrections | Meng et al. 2022 (ROME) et al. Research on Knowledge Editing | — |
| M04 | Memorizing Transformers | Within the parameters | External KV memory database + k-nearest neighbor retrieval fusion attention | The confusion level continued to decline when the memory scale increased to 262K tokens | The architecture needs to be modified and the memory index is complex | Self-deployment model development | Wu et al. 2022 (ICLR 2022 Spotlight, arXiv:2203.08913) | Wu et al. (ICLR 2022 Spotlight, arXiv:2203.08913): Confusion continues to decline when the external memory size of non-differentiable kNN increases to 262K tokens |
| M05 | MemoryLLM can update memory tokens | Within the parameters | Each layer is inserted with read-write memory units and gateways | Continuous learning and resistance to forgetting at a fixed capacity | Training is required and there is a capacity limit | Self-deployment model development | Wang et al. 2024 (MemoryLLM) | — |
| M06 | MemOS Unified Memory Scheduling | Within the parameters + system | The plaintext, activation, and parameter states are encapsulated and migrated in MemCube | The life cycle and version are controllable and support evolution | High system complexity | Enterprise-level memory infrastructure | MemOS Team 2025 | EverMemOS paper and Protocol Evaluation (answered by GPT-4.1-mini): MemOS LoCoMo 80.76%, LongMemEval 77.80%, average 2.5k Token |
| M07 | Full historical injection | Within the context | Spell all historical dialogues into the prompt | Lossless information and the simplest implementation | Costs increase linearly with rounds and trigger intermediate forgetting | Short history or evaluation baseline | General Baseline Practice | LongMemEval (ICLR 2025): GPT-4o full history 60.6% vs oracle with only answers 87.0% (absolute drop 26.4 points, relative drop 30.3%); Mem0 paper full context 26k tokens/dialogue, p95 delay 17s; ConvoMem: The first 30 sessions are the best in all history, and approximately 150 are still available |
| M08 | Sliding window memory | Within the context | Only retain the most recent N rounds or N tokens | The cost has an upper bound and a stable delay | Early facts are permanently lost | Short-term tasks or those already equipped with external memory | General Engineering Practice | — |
| M09 | Recursive summary memory | Within the context | Generate summaries of old dialogues to replace the original texts | Compress long-term costs | It is lossy and irrecoverable, and prone to summary drift | Long conversations and insensitivity to precise wording | General Engineering Practice | The baseline of the recursive summary of the MemGPT paper was 35.3% in DMR (this value was also cited in the Zep paper) |
| M10 | Structured state object | Within the context | Fixed field JSON only updates variable fields | The length is bounded, verifiable and persistent | The Schema needs to be designed in advance | Process-oriented tasks with clear slots | Structured state engineering practice | — |
| M11 | Trainable fixed-length memory panel (MemAgent | Within the context | Read in segments and rewrite fixed-length memory, and undergo multiple rounds of reinforcement learning training | Project report: 3.5M Token extrapolation loss <5%, complexity O(n) | Project self-description requires specialized training | Self-deploy ultra-long document processing | Yu et al. 2025 (MemAgent, arXiv:2507.02259) | Yu et al. (ICLR 2026 Oral, arXiv:2507.02259): 8K context, 32K text training extrapolation to 3.5M QA performance loss <5%; The 512K RULER reaches over 95% |
| M12 | Semantic segmentation and fixed/parent-child segmentation | Retrieval and RAG | Cut into blocks based on semantic boundaries or fixed lengths, and inject small blocks that match large ones | Reduce cross-topic noise while maintaining completeness | The block length and overlap need to be adjusted for parameters | Document library index | Lewis et al. 2020; Sennrich et al. 2016 Equal Segmentation and Segmentation Practice | — |
| M13 | Contextual Retrieval | Retrieval and RAG | Build a vector and BM25 double index after providing a source description of 50 to 100 tokens for each block in advance | The failure rate of Anthropic report retrieval decreased by 49%, and the joint rearrangement decreased by 67% | During the indexing period, the model needs to be called block by block | Corpora that are fragmented and prone to losing the subject and time | Anthropic 2024 (Contextual Retrieval) | Anthropic 204:1 −recall@20 decreased from 5.7% to 3.7% (Contextual Embeddings only), 2.9% (+Contextual BM25, -49%), 1.9% (+ rearrangement, -67%); Single index $1.02 per million document tokens |
| M14 | Dense Paragraph Retrieval (DPR | Retrieval and RAG | Dual encoders map questions and paragraphs to the same vector space | Semantic matching is stronger than pure terms | The matching between the proper name and the number is weak | Semantic question answering | Karpukhin et al. 2020 (DPR) | — |
| M15 | Hybrid retrieval (vector +BM25 | Retrieval and RAG | Two paths are used in parallel to select candidates and then fused | Take into account both semantics and precise strings | Two sets of indexes need to be maintained | It contains error codes, legal provisions, and product numbers | Robertson & Zaragoza 2009 (BM25); Cormack et al. 2009 (RRF) | Anthropic 2024: Contextual Embeddings+Contextual BM25 hybrid reduces 1−recall@20 from 5.7% to 2.9% (−49%) |
| M16 | Suppose Document Embedding (HyDE) | Retrieval and RAG | First, form the hypothetical answer and then retrieve it using its vector | Bridge the gap between short questions and long document expressions | Assuming errors can lead to biased retrieval | Zero-shot search | Gao et al. 2022 (HyDE) | — |
| M17 | Query rewriting and multiple queries | Retrieval and RAG | Generate multiple query variants and take the union | Enhance recall | Multiple retrieval costs | There is a significant difference between the user's description and the document | Query Rewriting and multi-query practice | — |
| M18 | Reverse ranking fusion (RRF) and reordering | Retrieval and RAG | According to the reciprocal ranking of each path and the fusion, the cross-encoder rearranges | It does not rely on fractional scales and has high accuracy | Reordering increases runtime latency | The top-K has been tightened after multiple recalls | Cormack et al. 2009; Practice of cross-encoder rearrangement | Anthropic 2024: Weighted rearrangement based on Contextual Embeddings+BM25, failure@20 decreased from 2.9% to 1.9% (relative baseline -67%) |
| M19 | Self-RAG | Retrieval and RAG | The model decides on demand whether to retrieve and output reflection markers | Reduce invalid searches and irrelevant citations | Specialized training and marking decoding are required | Search for tasks with uncertain timing | Asai et al. 2024 (Self-RAG) | — |
| M20 | CRAG | Retrieval and RAG | Score the retrieval quality. A low score triggers supplementary retrieval or degrades to parameter knowledge | It is more robust to search failures | Add scoring and fallback logic | Scenarios where the retrieval quality fluctuates greatly | Yan et al. 2024 (CRAG) | — |
| M21 | GraphRAG | Retrieval and RAG | Extract entity relationship diagrams and community summaries to support global questioning | Good at cross-document summarization and multi-hop association | The cost of extraction and mapping is high, and extraction errors spread along the graph | A collection of documents with dense entity relationships | Edge et al. 2024 (GraphRAG) | — |
| M22 | RAGAS evaluation-driven optimization | Retrieval and RAG | Identify bottlenecks using metrics such as fidelity, relevance, and context recall | Focus the improvement on the retrieval or generation stage | Rely on the evaluation model and reference set | Continuous optimization of existing evaluation sets | Es et al. 2023 (RAGAS) | — |
| M23 | Virtual Context Management (MemGPT | Hierarchical scheduling | The main context and external context pagination are swapped in and out by the model through functions | Break through the hard limit of the window and make independent decisions on access | Rely on the stability of function calls; if there is an error, the function will be missing | Extra-long documents and long-term conversations | Packer et al. 2023 (MemGPT) | Packer et al. (arXiv:2310.08560): DMR benchmark 93.4% (GPT-4-Turbo evaluation); The Zep papers were 94.8% the same as the benchmark report |
| M24 | MemoryOS is stratified at three levels | Hierarchical scheduling | Short-term, medium-term and long-term three-level storage and four-function closed loop | The layers are clear and in line with the evolution of conversations | Migration and merge rules need to be designed | Long-term personalized assistant | Kang et al. 2025 (MemoryOS) | Kang et al. (EMNLP 2025 Oral, arXiv:2506.06326): F1 relative +49.11%, BLEU-1 +46.18% on LoCoMo; EverMemOS shares the same protocol LoCoMo with 60.11% and an average of 5.5k tokens |
| M25 | MIRIX multi-module multi-agent memory | Hierarchical scheduling | Six types of memory components + meta-memory manager routing | The types are finely divided and the retrieval converges according to the route | The coordination cost of multiple agents is high | Multimodal and multi-role agents | Wang et al. 2025 (MIRIX) | Wang & Chen (arXiv:2507.07957): LoCoMo 85.4%; The accuracy of ScreenshotVQA is 35% higher than the RAG baseline, and the storage requirement is -99.9% |
| M26 | Atomic Fact Extraction and Addition-Deletion-Modification Decision (Mem0 | Facts and Structuring | After extracting significant facts, perform ADD/UPDATE/DELETE/NOOP one by one | Targeted updates, conflict resolution, deletionable and auditable | Writing requires model invocation, and extraction errors will be entered into the database | User preferences and personal facts | Mem0 Team 2025 (arXiv:2504.19413) | Chhikara et al. (ECAI 2025, arXiv:2504.19413): LoCoMo J=67.13 (single hop) /51.15 (multiple hop) /72.93 (open domain) /55.51 (timing), 26% higher than OpenAI's built-in memory; p95 latency 1.44s vs. historical 17s (-91%), Token cost over -90%, 1.7k vs. 26k tokens/conversations; The official new algorithm self-report for 2026: LoCoMo 92.5, LongMemEval 94.4, BEAM 1M/10M 64.1/48.6, average 6,956/6,787 tokens /query |
| M27 | Time Series Knowledge Graph and Edge Failure (Zep/Graphiti) | Facts and Structuring | The three-layer diagram of context, semantics, and community records the validity period and invalid edges of facts | Support time-conditional questioning and version evolution | The cost of mapping and maintenance is high | Event-driven and historical traceability | Rasmussen et al. 2025 (Zep/Graphiti, arXiv:2501.13956) | Rasmussen et al. (arXiv:2501.13956): DMR 94.8% vs MemGPT 93.4%; LongMemEval-S (GPT-4o) 71.2% vs 60.2% throughout history (with the highest aggregation boost of 18.5%), median latency 2.58s vs 28.9s (approximately -91%), context 1.6k vs 115k tokens |
| M28 | Graph Memory and Personalized PageRank (HippoRAG) | Facts and Structuring | Start from the problem entity and sort the paragraphs along the knowledge graph propagation weight | Multi-jump question answering can be increased by up to approximately 20%, and the single-step search cost is 10 to 30 times lower | Rely on the quality of named entity and triple extraction | Multi-hop association and relationship-intensive question answering | Gutierrez et al. 2024 (HippoRAG) | Gutierrez et al. (NeurIPS 2024, arXiv:2405.14831): Multi-hop QA up to +20%, single-step retrieval comparable to IRCoT with low cost 10× - 30× and fast speed 6× - 13× |
| M29 | Dynamic Linking and Self-Evolving Notes (A-MEM) | Facts and Structuring | Generate structured notes, establish semantic links and update the representation of old notes | No predefined relationship types are required, and it has strong adaptability | The number of write calls is high, and the quality of the link depends on the model for judgment | Open domain long-term agent | Wang et al. 2024 (A-MEM) | — |
| M30 | Versioning and relationship chains | Facts and Structuring | Log the evolution with updates/extends/derives and double timestamps | Retain the basis of "it was A before and is B now" | Metadata and storage expansion | A personal profile with frequently updated facts | Versioned fact management practices | — |
| M31 | Generative Agents | Cognition and Behavior | Search by relevance, novelty and importance, and generate high-level inferences after accumulating experiences | The long-term self-consistency of the behavior was confirmed by the ablation experiment, and all three components were necessary | Frequent reflection calls can cause abstraction to lose precise wording | Consistency between simulation agents and roles | Park et al. 2023 (Generative Agents) | — |
| M32 | Forgetting Curve and Archiving (MemoryBank | Cognition and Behavior | Memory strength decays over time and increases when recalled, and is archived below the threshold | Deterministic capacity control, suppressing infinite accumulation | Parameters need to be adjusted according to business requirements | Long-term companion assistant | Zhong et al. 2023 (MemoryBank) | — |
| M33 | Language feedback Reflective Memory (Reflexion | Cognition and Behavior | After failure, generate self-reflection text and save it in the sliding window | Trial and error accumulation can be achieved without gradient updates | Relying on the quality of self-diagnosis, the window is limited | Complex reasoning and tool error correction | Shinn et al. 2023 (Reflexion) | — |
| M34 | Skill Bank and Procedural Memory (Voyager | Cognition and Behavior | Extract, verify and index reusable operation codes and processes | Skills can be combined and reused, and transferred across tasks | The cost of skill verification and safety sandboxes is high | Tool-type and open-world agents | Wang et al. 2023 (Voyager) | — |
| M35 | CoALA's four types of memory classification | Cognition and Behavior | Four-level division of labor: work, context, semantics, and procedural | Unify terms to facilitate architectural design | It is a classification framework rather than a specific implementation | Architecture planning and scheme review | Sumers et al. 2023 (CoALA) | — |
| M36 | Refusal to answer and handling of uncertainties | Cognition and Behavior | When the search score is lower than the threshold, clearly reject the answer and preserve the evidence | Suppress false memories and hallucinations | A threshold that is too low will lead to excessive rejection of answers | Factual and compliance Q&A | Refusal to answer and uncertainty calibration practice | — |
| M37 | Multi-level scope isolation | Governance and Evaluation | Isolate by user/agent/session/app and filter first before retrieving | Prevent cross-user crosstalk and unauthorized access | Metadata management and permission verification are complex | Multi-tenant production system | Multi-tenant permission isolation practice | — |
| M38 | Conflict resolution and time interval retention | Governance and Evaluation | When there is a conflict with the same entity and attribute, the validity period of the old value is retained | Support time-based questioning to avoid the coexistence of conflicting records | Entity alignment and conflict detection are required | Preferences and statuses change frequently | Practice of Resolving temporal Factual conflicts | — |
| M39 | Privacy, PII and deletion compliance | Governance and Evaluation | Retention period, deletion of dissemination, audit logs and access traces | Meet the right of withdrawal and compliance requirements | The implementation of synchronous deletion across indexes, graphs and caches is complex | Systems involving personal information | Privacy Compliance and Data Deletion Engineering Practice | — |
| M40 | Memory evaluation benchmarks (LoCoMo, LongMemEval, DMR, RAGAS) | Governance and Evaluation | Sub-item measurement extraction, multi-session reasoning, timing sequence, update and rejection | Provide comparable calibers and return access control | The data version and the evaluation criteria are inconsistent, and the scores cannot be directly compared horizontally | The online acceptance of all memory systems | Maharana et al. 2024 (LoCoMo); Wu et al. 2024 (LongMemEval); Es et al. 2023 (RAGAS) | LoCoMo (ACL 2024): Human F1 87.9, Table 2 overall highest gpt-4-turbo 128K 51.6, gpt-3.5-turbo 16k adversarial only 2.1; LongMemEval (ICLR 2025): 500 questions, GPT-4o oracle 87.0% vs. Full History 60.6%; ConvoMem: 75,336 questions, 100 characters |
| M41 | EverMemOS self-organizing memory operating system | Hierarchical scheduling | MemCell (plot/Atomic fact/Validity period Preview/Metadata) +MemScene online incremental clustering + Reconstructed recall | The paper report shows that LoCoMo 93.05%, LongMemEval 83.00%, and the knowledge update items are leading | The self-assessment criteria of the manufacturer need to be reproduced independently. The clustering threshold needs to be optimized | Long-term personalized and multi-session agents | Hu et al., arXiv:2601.02163 | Hu et al. (arXiv:2601.02163): LoCoMo 93.05%, LongMemEval 83.00%, average 2.3k Token (answer GPT-4.1-mini); Compared to Zep, it is +7.0% (GPT-4o-mini) /+9.2% (GPT-4.1-mini) on LoCoMo, and +6.7% compared to MemOS on LongMemEval |
| M42 | Memory unifies long short-term memory and RL control | Control strategy | Use storage, retrieval, update, summary, and discard as callable tools to train the GRPO end-to-end in three steps | It can be found that strategies such as active pre-summarization exceed the memory enhancement baseline in five benchmarks | The training cost is high and it relies on a verifiable reward design | Self-deployable trainable agent | Yu et al., arXiv:2601.01885 | — |
| M43 | MAGMA Multi-graph agent memory architecture | Facts and Structuring | Structured memory with multi-graph topology organization, supporting concurrent reading and writing | Balance relationship expression and concurrent throughput | The design and synchronization of graph patterns are complex | Multi-agent shared memory | Jiang et al., arXiv:2601.03236 | Jiang et al. (ACL 2026 Main, arXiv:2601.03236): LoCoMo LLM-as-Judge 0.700 (A-MEM 0.580, Full Context 0.481), LongMemEval 61.2%, query delay 1.47s Each query contains 0.7k to 4.2k tokens (over 95% of the full context) |
| M44 | MemRL runtime reinforcement learning contextual memory | Control strategy | Episodic memory self-evolves driven by interactive feedback | Continuously improve writing and retrieval based on task experience | There is a cost of trial and error in online exploration | Continuously running agent | MemTensor, arXiv:2601.03192 | MemTensor (arXiv:2601.03192): HLE 61.3% CSR; The accuracy rate of the final round of ALFWorld was 0.507 vs MemP 0.324 (+56%) and CSR 0.697 (GPT-4o-mini backbone). BigCodeBench 0.508; Lifelong Agent Bench 0.746 |
| M45 | SimpleMem Lightweight Lifetime Memory | Hierarchical scheduling | Low-overhead compression and retrieval achieve lifelong memory without retraining the model | Deployment is lightweight and requires no training | The compression strategy is simple, but complex temporal reasoning is limited | A long-term assistant with limited resources | arXiv:2601.02553 | Liu et al. (arXiv:2601.02553): LoCoMo averages F1 +26.4%, and Token consumption is reduced by up to 30 times during inference |
| M46 | TraceMem narrative mode weaving | Facts and Structuring | Extract narrative patterns (schemas) from dialogue trajectories and organize recollections | Retain the sequence of events and the causal structure | The quality of pattern extraction depends on model judgment | Narrative long-term dialogue | Shu et al., arXiv:2602.09712 | Shu et al. (arXiv:2602.09712): The overall accuracy of LoCoMo is 0.9019 (GPT-4o-mini) /0.9227 (GPT-4.1-mini), approximately +16% compared to the strongest baseline Nemori and approximately 17% above the super FullText |
| M47 | PlugMem task-independent plugin memory | Architecture and Integration | Provide memory capabilities across task domains with plug-and-play modules | Decoupled from specific tasks, the migration cost is low | General modules are difficult to optimize for specific fields | Multi-task general agent | TIMAN Group, arXiv:2603.03296 | TIMAN Group (ICML 2026 Poster, arXiv:2603.03296): LongMemEval 75.1% (All Context 62.4%), average memory Token 362.58 vs 107K; HotpotQA F1 74.1; WebArena Shopping SR 58.4% (Vanilla 42.3%) |
| M48 | MemSkill: Learning and evolution of memory skills | Cognition and Behavior | Encapsulate memory operations as learnable and evolvable skills | Skills can be accumulated and reused | Skill verification and safety boundaries need to be managed | Self-evolving agent | arXiv:2602.02474 | Zhang et al. (NeurIPS 2026, arXiv:2602.02474): LoCoMoL-J 53.82 (LLaMA-3.3-70B, A-MEM 49.71); LoCoMo+LongMemEval average L-J 57.36; The average success rate of ALFWorld is 80.36 (LightMem 74.83, +5.53). Input 249K vs MemoryOS 1,013K Token |
| M49 | Skill-Pro (formerly ProcMEM) non-parametric PPO procedural memory | Cognition and Behavior | Learn reusable procedural memory from experience through non-parametric PPO | The operation process can be accumulated without changing the weight | Training and skill validation expenses | Tool-type and embodied intelligent agents | arXiv:2602.01869 (v3 renamed Skills-Pro, ICML 2026 Spotlight) | arXiv:2602.01869 (v3 renamed Skills-Pro, ICML 2026 Spotlight): Skill reuse rate 0.925 within domain / 0.825 across tasks / 0.850 across agents (0.349 within RAG domain); Total storage: 816 tokens (RAG 116,527, ExpeL 294,447) |
| M50 | ActMem Fact - Clustering - Graph - Counterfactual Retrieval | Facts and Structuring | Extract atomic facts, cluster and map them, and solve them through counterfactual retrieval and reasoning | ActMemEval 76.52%, which is 12.55 percentage points higher than LightMem | The multi-module call chain is long and has high latency | Action-aware Q&A | Zhang et al., arXiv:2603.00026 | Zhang et al. (arXiv:2603.00026): ActMemEval QA 76.52% (DeepSeek-V3; LightMem 63.97%, +12.55); LongMemEval 79.67%, LoCoMo 83.57% |
| M51 | AdaMem User-centered Adaptive four-layer memory | Hierarchical scheduling | The four layers of work/situation/personality/map are coordinated by three agents: memory, research and work | LoCoMo 44.65 F1, 2.89 higher than LangMem | The coordination cost of the three agents is high | Long-term personalized assistant | Yan et al., arXiv:2603.16496 | Yan et al. (arXiv:2603.16496): LoCoMo F1 44.65 (GPT-4.1-mini, LangMem +2.89), PERSONAMEM accuracy 63.25% (compared with A-Mem +3.50) |
| M52 | Adaptive memory during AdaMEM testing | Control strategy | Long-range trajectory memory and short-term strategy memory are adaptive at each step of decision-making without changing the parameters | The success rate of ALFWorld's unseen tasks was 58.2%, which was better than Synapse's 52.2% | Retrieval and filtering overhead during testing | Decision-making agent | Zhang et al., arXiv:2606.05684 | Zhang et al. (ICML 2026, arXiv:2606.05684): Compared with the static memory baseline, ALFWorld has a maximum relative improvement of 13% and WebShop has a maximum relative improvement of 11% |
| M53 | ActiveMem Distributed Active memory | Hierarchical scheduling | The planner query constructs persistent semantic summaries through Memorizer and memory shards | BrowseComp-Plus 0.79LasJ, which is 0.07 higher than Context-Folding and has lower computing power | Sharding and operator scheduling are complex | Long-range retrieval and research agents | Jiang et al., arXiv:2606.10532 | Jiang et al. (arXiv:2606.10532): LasJ 0.79 on BrowseComp-Plus, computational power 2,145 PFLOPs (Context-Folding 0.72/3,920 PFLOPs) |
| M54 | ActiveMem Latent Memory Tree | Within parameters + latent space | Hierarchical latent memory trees and dual-head controllers are used to construct dependent awareness paths | ALFWorld (Qwen3-8B) 95.57%, TriviaQA 80.65%→87.46% | Specialized training is required, and the model architecture is coupled | Self-deployed embodied and question-answering agents | Wu et al., arXiv:2609.33244 | Wu et al. (arXiv:2609.33244): On Qwen3-8B, BigCodeBench 84.39% (79.46% after removing Tree Action Head), GPQA 54.49%, MATH 92.76%; Peak Token: 11.5×10² vs 38.4×10², time consumption: 9.32s vs 29.7s |
| M55 | MemGen/TokMem potential Token memory | Within parameters + latent space | Trigger potential Token memory as needed, or replace long program prompts with trainable memory tokens | Constant size context, skill reuse is extensible | The trigger and weaving modules need to be trained | Self-deployment model development | Zhang et al. 2025; Wu et al. 2025 (see arXiv:2602.19320) | — |
| M56 | LongMem residual side network Long memory library | Internal + external parameters | Freeze the backbone and add the residual side network, and expand the memory to 65k tokens | Effective memory can be expanded without retraining the main trunk | The cost of side network training and index maintenance | Personalization of long conversations | Wang et al., arXiv:2306.07174 | — |
| M57 | ChatDB symbolic SQL memory | Facts and Structuring | Interact with SQL precise INSERT/SELECT records using relational tables | It has strong precise query and statistical capabilities, with no vector recall error | The table structure needs to be predefined and is not suitable for open domains | Structured Business Assistant | Hu et al. 2023 | — |
| M58 | ExpeL Experience Rule extraction | Cognition and Behavior | Compare the trajectories of success and failure, and distill the empirical rules | Cross-task migration, no gradient update required | Rule abstraction may be overfitting or distorted | Decision-making and tool tasks | Zhao et al. 2024 | — |
| M59 | AriGraph Knowledge Graph World Model and Episodic memory | Facts and Structuring | Construct a world model by integrating episodic memory and semantic knowledge graphs | Support multi-hop and environmental state inference | The cost of mapping and updating is high | Embodied and open-world agents | arXiv:2407.04363 | — |
| M60 | Multi-agent shared memory architecture and cognitive admission governance | Governance and Evaluation | Private/shared/mixed/orchestrated shared memory, with write isolation and access rules | Prevent cross-agent contamination and the spread of false memories; The CPB governance rule has reduced the false adoption rate to 0.06 to 0.09 | The mechanisms of permission, bloodline and consistency are complex | Multi-agent collaborative system | arXiv:2609.30813 (CPB benchmark); Jiang et al., arXiv:2602.19320 (Review of Agent Memory) | arXiv:2609.30813 (CPB Benchmark): Evaluation of 8 admission strategies and 4 agent families; Gating by declared source type reduced the false adoption rate to 0.06-0.09 (0.22-0.47 for other strategies); Once an uncontested false belief is memorized, the consumer asserts it in probes 0.97 to 0.99 |

The selection follows a core constraint: **The more proactive the writing end is, the more necessary it is to have corresponding conflict resolution, deletion of propagation and traceability of the original text path** ; Otherwise, the more memories there are, the more contradictory records there will be, and the retrieval noise will increase with the scale. If resources are limited, priority should be given to fixing the retrieval recall and then increasing the complexity at the write end. Controlled studies have shown that the accuracy fluctuation caused by the retrieval method is about 20 percentage points, while that of the write strategy is only 3 to 8 percentage points. Simple blocking combined with strong retrieval often matches or exceeds expensive fact extraction and summary pipelines.

## 2.21 Common Anti-Patterns

1. **Equate RAG with complete memory** RAG only provides read-only retrieval and lacks write decision-making, conflict resolution, time evolution, and deletion paths.
2. **Write the entire conversation without discrimination** Noise and temporary chitchat continue to contaminate the retrieval results after entering the long-term database.
3. **Facts and scenarios coexist** If the shape and path of "User Preference for Postgres" and "User mentioned Postgres on March 4th" are the same, the stable preference will be reduced to timestamp noise.
4. **Overwrite the old value without retaining the validity period** After users change their preferences, historical time-based questions cannot be answered and are difficult to audit.
5. **Only write and do not delete or propagate** The information withdrawn by users remains in vector indexes, graphs or caches, posing compliance risks.
6. **Replace memory governance with a larger window** The accuracy rate of the full historical baseline in LongMemEval is significantly lower than that of only injecting sessions with answers, indicating that the expanded window cannot replace the retrieval and update mechanism.

 ---

 ---


## 2.22 Self-organizing Memory Operating System and Learning Memory Control

 EverMemOS (Hu et al., arXiv:2601.02163) organized memory into a three-stage life cycle: Plot trajectory formation (MemCell, including plot narration E, atomic facts F, forward-looking inference with validity period P, timestamp and source pointer M), semantic consolidation (MemScene online incremental clustering and user profile evolution) and reconstruction recall (selecting necessary and sufficient context based on sufficiency test and query rewriting). The paper report shows that LoCoMo 93.05%, LongMemEval 83.00%, and the knowledge update item leads MemOS by 15.48 percentage points. This data was released by the institution where the author of the paper is located and is based on the self-assessment of the manufacturer. It should be used as a reference rather than a final conclusion before independent reproduction.

 Memory (Yu et al., arXiv:2601.01885) unified storage, retrieval, update, summarization, and discard as a retrievable tool, and trained control policies end-to-end with three-step GRPO to learn non-trivial policies such as active pre-summarization; The cost is the training expense and the complexity of the reward design. MemRL (MemTensor, arXiv:2601.03192) drives the self-evolution of situational memory through runtime reinforcement learning, while SimpleMem (arXiv:2601.02553) takes a lightweight path, supporting lifelong memory with low-overhead compression without retraining the model.

## 2.23 New Advances in Narrative, Skills and Procedural Memory

 TraceMem (Shu et al., arXiv:2602.09712) weaves narrative schemas from the dialogue trajectory, preserving the sequence of events and causal structure; PlugMem (TIMAN Group, arXiv:2603.03296) provides task-independent plug-in memory modules to reduce the cost of cross-task migration. MemSkill (arXiv:2602.02474) encapsulates memory operations as learnable and evolvable skills, while ProcMEM (arXiv:2602.01869) learns reusable procedural memory from experience through non-parametric PPO. Compared with Voyager's skill bank, this type of work incorporates "how skills themselves are learned and eliminated" into the scope of memory management. This is followed by the issue of skill validation and security boundaries - automatically generated skills are still less stable than manually refined versions at present, and community-shared skills also require sandboxes and vulnerability reviews.

## 2.24 Fact - Map - Counterfactual Retrieval and Adaptive Memory

 ActMem (Zhang et al., arXiv:2603.00026) transformed dialogue history into atomic facts, clustered and constructed memory maps, and then generated action-aware responses through counterfactual retrieval and reasoning; The accuracy rate of DeepSeek V3 on ActMemEval reached 76.52%, which was 12.55 percentage points higher than that of LightMem. AdaMem (Yan et al., arXiv:2603.16496) achieved 44.65F1 on LoCoMo by combining four layers of work, situation, personality, and graph with three agents of memory, research, and work.

 AdaMEM (Zhang et al., arXiv:2606.05684) adaptively selected long-range trajectory memory and short-term strategy memory based on the current decision step during the test without changing the parameters: The success rate of the ALFWorld task was 58.2%, which was higher than 52.2% of Synapse. ActiveMem has two works with the same name: Jiang et al. (arXiv:2606.10532) constructed persistent semantic summaries using planner queries through Memorizer and memory sharding, and BrowseComp-Plus reached 0.79 LasJ; Wu et al. (arXiv:2609.33244) constructed a hierarchical latent memory tree and a dual-head controller, achieving 95.57% in ALFWorld (Qwen3-8B) and increasing TriviaQA from 80.65% to 87.46%. When citing, please distinguish by the author and the arXiv number.

## 2.25 Potential Token Memory, symbol memory and experience refinement

 MemGen (Zhang et al. 2025) injects latent space Token memory into the frozen model on demand using triggers trained by reinforcement learning, while TokMem (Wu et al. 2025) replaces lengthy program prompts with trainable memory tokens to achieve context management of constant size. LongMem (Wang et al., arXiv:2306.07174) is connected to the residual side network beside the frozen backbone, and the memory can be expanded to 65k tokens.

 The symbolization route is represented by ChatDB (Hu et al. 2023), which uses relational tables and SQL to precisely insert and query interaction records. It is suitable for business scenarios with clear fields, but a predefined pattern is required. ExpeL (Zhao et al. 2024) compared successful and failed trajectories and extracted transferable empirical rules; AriGraph (arXiv:2407.04363) combines contextual memory with semantic knowledge graphs into a world model, supporting multi-hop and environmental state inference.

## 2.26 Update of Governance and Evaluation Criteria for Multi-agent Shared Memory

 The three-dimensional classification (medium × cognitive mechanism × service object) by Huang et al. (arXiv:2602.06052) and the structured empirical review by Jiang et al. (arXiv:2602.19320) indicate that there are four types of architectures for multi-agent shared memory: private, shared workspace, hybrid, and orchestration. Isolation and consistency feedback loops must be written in conjunction. The cognitive admission baseline CPB (Li et al., arXiv:2609.30813) shows that memory admission with governance rules can control the error adoption rate within 0.06-0.09, while simple majority voting and LLM review approach the error level of full adoption under some Settings.

 The evaluation criteria have been expanded simultaneously MemBench (Tan et al., ACL 2025 Findings) distinguishes factual memory from reflective memory, and MemoryAgentBench (Hu et al. 2025) measures four types of cognitive abilities. MemoryArena (He et al. 2026) reduces the nearly saturated LoCoMo model to a task completion rate of approximately 40% to 60% with multi-session interdependent tasks, while BEAM is oriented towards 10-meter-level long-range memory. The rankings released by manufacturers themselves often use different response models, evaluation models and context budgets, and the scores cannot be directly compared horizontally. The selection should be based on the reproduction of the same agreement.

 ---

# Part III: Examples and Engineering Practices of Memory and Retrieval Computing

## 3.1 RAG Parameters

**Table 3-1 RAG Parameters**

| Parameter | Function | Typical values | Optimization direction |
| ------ | ----- | -------------- | --------- |
| Block size | Block length | 200 to 1000 Token | Optimize by task |
| Block overlap | Boundary overlap | 10% to 20% of the block size | It increases when boundary information is lost |
| Retrieval quantity k | The number of initial inspection items | 10 to 20 | Increase when the recall is insufficient |
| The quantity after reordering | Number of injected items | 3 to 5 | Reduced noise when there is a lot of noise |
| Similarity threshold | Filter low correlation | According to the task | When there is a lot of noise, it increases |

 ---

 ---

## 3.2 Extended Reading: Memory Direction

 ---

## 3.3 Memory and RAG Tools

 ---

## 3.4 Suggestions for Memory and Contextual Practice

 ---

# Part IV: Detailed Explanation and Analysis of Terminology

 ---

## 4.1 Detailed Explanation of Terms for Memory and Retrieval

**Table 4-1 Memory and Retrieval**

| Noun | English | Explanation and Key Points |
| ------ | ------------------------------------ | ----------------------- |
| Memory | Memory | A mechanism that enables agents to save and invoke information across sessions. |
| Working memory | Working Memory | Instant information in the current context window. |
| Short-term memory | Short-term Memory | Short-term retained information such as conversation summaries. |
| Long-term memory | Long-term Memory | Persistently saved information. |
| RAM | Random Access Memory | The computer's running memory has a limited capacity and its content is lost after power failure. |
| Parametric memory | Parametric Memory | The knowledge encoded in the model weights. |
| Non-parametric memory | Non-parametric Memory | Knowledge that has external storage and can be retrieved on demand. |
| Contextual memory | In-context Memory | The information accumulated in this conversation. |
| Episodic memory | Episodic Memory | Memories that record specific events and experiences. |
| Semantic memory | Semantic Memory | The memory of recording abstract knowledge and facts. |
| Program memory | Procedural Memory | Record the memory of skills and processes. |
| Vector library | Vector Database | A database that stores vectors and supports similarity retrieval. |
| Knowledge graph | Knowledge Graph | Organize the structure of knowledge using the "entity-relationship" network. |
| Vectorization | Embedding | The process of converting text into semantic vectors. |
| Semantic retrieval | Semantic Search | Search by meaning similarity rather than literal similarity. |
| Keyword search | Keyword Search | Search by literal matching, such as BM25. |
| Hybrid retrieval | Hybrid Search | The combination of semantic retrieval and keyword retrieval. |
| Time decay | Time Decay | The older the information, the lower the sorting weight. |
| User profile | User Profile | A long-term description of user preferences. |
| Retrieval enhancement generation | RAG (Retrieval-Augmented Generation) | The method of searching for external materials before answering and then answering based on them. |
| "Block" | Chunking | Cut long documents into small pieces for easier retrieval and injection. |
| Overlap | Overlap | The duplicate content retained between adjacent blocks avoids the loss of boundary information. |
| Rearrangement | Reranking | Re-rank the initial inspection results with a stronger model. |
| Cross encoder | Cross-Encoder | Input the query along with the document into the reordering method of the scoring model. |
| Dual encoders | Bi-Encoder | The method of separately encoding queries and re-comparing documents. |
| HNSW | Hierarchical Navigable Small World | Graph-based approximate nearest neighbor search index. |
| IVF | Inverted File Index | The index for searching in the relevant clusters after clustering the vectors. |
| Cosine similarity | Cosine Similarity | The similarity obtained by dividing the dot product by the length of the vector. |
| Countdown ranking integration | RRF (Reciprocal Rank Fusion) | The search results are fused by summing the reciprocal of each ranking. |
| Loyalty | Faithfulness | The assessment indicators for whether the answer is loyal to the retrieved materials. |
| Memory stream | Memory Stream | The memory sequence organized by time in a generative agent. |
| Reflection | Reflection | The process by which an agent conducts high-level generalization of memory. |

 ---

 ---

## 4.2 One-sentence Comparison of Core Concepts

**Table 4-2: One-Sentence Comparison of Five Core Concepts**

| Concept | Defined in one sentence | Key words |
| ----- | ---------------- | ----------------- |
| Token | The minimum unit for the model to read and write text | Word segmentation, measurement, and billing |
| prompt | The instruction text input to the model | Character, design, injection |
| Context window | The upper limit of Token capacity for a single inference | Attention, KV Cache, intermediate forgetting |
| Cache hit | Reuse the same prefix across requests | Prefix, breakpoint, TTL, and usage fields |
| Memory | The mechanism for saving information across sessions | RAG, retrieve, write, forget |

 ---

 ---

## 4.3 Summary of Easily Confused Concepts Analysis

 The unified analysis of easily confused concepts and terms can be found in 4.3 and 4.4, and will not be repeated in this section.

 ---

 ---

 ---

## 4.4 Deepening of Term Discrimination

### 4.4.1 Embedding and Vectorization

 These two words are often used interchangeably in many contexts. Strictly speaking:

- **embedding** The technique of mapping discrete symbols into vectors, also referring to the vectors obtained through mapping.
- **vectorization/embedding** The process of converting text into vectors.

 In the RAG context, "vectorization" usually refers to converting text blocks into vectors using an embedding model. The two are essentially the same, but their word usage habits are different.

### 4.4.2 Memory and State

- **"state** A snapshot of the system's data at a certain moment, such as the status of a conversation.
- **"memory** Information that is persistently saved across sessions.

 The dialogue state may be maintained within the conversation and disappear upon the end of the conversation. Memory is persistent. All memories are in some state, but not all states are memories.

### 4.4.3 RAG and Retrieval

- **retrieval** The process of finding relevant information from the data warehouse.
- **RAG ** The complete process of retrieval + enhancement (injecting the retrieval results into prompt words) + generation (the model answers based on the materials).

 Retrieval is a part of RAG. RAG = A combination of search + prompt word engineering + generation.

 ---

 ---

## 4.5 Depth Comparison Table

### 4.5.1 Comparison of Four Memory Carriers

**Table 4-3 Comparison of Four Memory Carriers**

| Carrier | Update speed | Capacity | "Precision" | Applicable |
| --------- | ------ | --- | -------- | ---- |
| Model weights (parameterized | Slow (requires training) | big | "Middle (possibly hallucination) | General knowledge |
| Context window | Real-time | small | High (currently visible | Immediate task |
| Vector library | fast | big | Medium to high (dependent on retrieval) | Semantic retrieval |
| Structured database | fast | In the | "High (Precise field | Precise query |

### 4.5.2 Comparison of Three Blocking Strategies

**Table 4-4 Comparison of Three Blocking Strategies**

| Strategy | "Realize" | Advantages | Disadvantage |
| ---- | ---------- | ------ | ---------- |
| Fixed length | Cut by the number of tokens | Simple and uniform | It may cut off semantics |
| Overlap | Fixed length + overlapping | Reduce boundary loss | There is redundancy and the cost is slightly higher |
| Semantic blocking | Cut by title/paragraph | Semantic completeness | The implementation is complex and the block sizes are uneven |

### 4.5.3 Comparison of Retrieval Methods

**Table 4-5 Comparison of Retrieval Methods**

| Method | Matching method | "Good at | Not good at |
| ----- | ----- | --------- | --------- |
| Keyword search | Literal matching | Proper nouns, precise terms | Similar in meaning but different in wording |
| Semantic retrieval | Vector similarity | Semantic matching, fuzzy query | Precise terms and numbers |
| Hybrid retrieval | Combination of the two | Comprehensive scene | The implementation is complex |

 ---

# Appendix A: Common Misconceptions about Memory

## A.1 Misconceptions Related to memory

**Table A-1 Misconceptions Related to Memory**

| Misconception | FACTS |
| --------------- | ------------------------------ |
| "When a model remembers the training data, it is memory." | That is parametric memory, which cannot be updated dynamically and may cause hallucinations |
| "RAG equals memory." | RAG is an implementation of memory retrieval. Memory also includes writing, updating and forgetting |
| "The context window is memory. | Windows are one-time volatile, while memories are persistent across sessions |
| The more memories you write, the better. | Writing too much can cause noise. Only high-value and reusable information should be written |
| The smaller the blocks, the more accurate the retrieval. | The block is too small and the semantics are incomplete. It needs to be optimized within the range of 200 to 1000 tokens |
| Semantic retrieval is sure to find relevant information. | For proper nouns and exact matching scenarios, keyword search or mixed search is required |

 ---

# Appendix B: Memory Quality Screening Card

## B.1 Quality Inspection Card

**Table B-1 Quality Inspection Card**

| Phenomenon | Priority inspection |
| ------ | ------------- |
| The answer is irrelevant. | Clarity of prompt words and context injection |
| The facts are incorrect. | Whether to use RAG and material correlation |
| Format error | Constraint decoding and output verification |
| Loss of intermediate information | Key information location and structuring |
| Cache miss | Prefix consistency, TTL, routing |
| Too high cost | Input scale, cache, and model selection |
| Too high a delay | TTFT (cache), output length |
| Cross-session forgetting | Memory writing and retrieval |

 ---

 ---

# Appendix C: Study Checklist

## C.1 Memory

- [] can illustrate the classification of memory.
- It can describe the four-layer architecture of the memory system.
- Be able to name the five core operations of memory.
- [] can explain the complete technology stack of RAG.
- [] Can distinguish RAG from memory.
- [] can illustrate the role of retrieval and rearrangement.
- [] can explain the writing decision and forgetting mechanism of memory.

 ---

# Appendix D: Declaration of Variable Numerical Caliber

## D.1 Table of Variable Numerical Values

 The memory evaluation criteria, system capabilities and product forms involved in this article change over time. The verification dates and authoritative sources are listed here. The main text only quotes the principles and standards without repeatedly marking the dates.

**Table D-1 Table of Variable Numerical Values (with Dates and Sources Marked centrally)**

| Parameter item | Typical values/sample values | Verification date | Authoritative source |
|--------|----------------|----------|----------|
| Memory evaluation benchmark | LoCoMo, LongMemEval, DMR, RAGAS, ConvoMem | 2026-12-23 | Benchmark papers and technical reports from various institutions |
| Product form of memory system | Mem0, Zep/Graphiti, MemoryOS, MIRIX, etc | 2026-12-23 | Papers and official documents of each project |
| Block and retrieve common parameters | The block size is 200 to 1000 tokens, with an overlap of 10% to 20%, and 3 to 5 items after rearrangement | 2026-12-23 | See the comparison and discussion between 3.1 and 2.9 |

 The dates in the table are the verification dates of the caliber and do not represent the permanent validity of the values. For the capacity and performance judgment of specific products, the corresponding official page and the latest evaluation should be rechecked before implementation. The principles, mechanisms, formulas and methods explained in this article are stable and do not change with product iterations.

 ---

# Appendix E: Quick Answers to 100 Questions

## E.1 Memory and Synthesis (76-100)

1. **What is memory?** Save information across sessions.
2. **Why do we need to remember?** Limited Windows, easy to lose and expensive.
3. **How are memories classified?** By life cycle, form, and content.
4. **What is working memory?** The current context.
5. **What is parametric memory?** The encoding is in the weight.
6. **What is non-parametric memory?** External storage is retrieved on demand.
7. **How many layers does the memory system have?** Work, buffering, persistence, retrieval.
8. **Remember five operations?** Write, store, retrieve, update, forget.
9. **Where is the difficulty in writing decisions?** Balance noise and deficiency.
10. **What is RAG? ** Retrieval enhancement generation.
11. **RAG steps? ** Block division, vectorization, retrieval, reordering, generation.
12. **How large are the blocks?** 200 to 1000 Token.
13. **What is the purpose of rearranging?** Carefully arrange the initial examination results.
14. **What is hybrid retrieval?** Semantics + keywords.
15. **What's the difference between RAG and memory? ** Retrieve the complete lifecycle of vs.
16. **What is MemGPT? ** Virtual memory-based context management.
17. **How to evaluate memory?** Recall, write quality, consistency.
18. **How to optimize costs?** Caching + streamlining + routing.
19. **How to optimize latency?** Reduce the cache TTFT and limit the output.
20. **How to ensure quality?** Prompt word +RAG+ check.
21. **How to ensure safety?** Anti-injection + minimum permission + desensitization.
22. **Will the value change?** Yes, please refer to the official information.
23. **Will the principle change?** Stable and worth grasping.

 ---

 ---

# Appendix F: Engineering Q&A and Self-Test Questions

## F.1 Memory-related

**Question: What's the difference between memory and long context?**
 Answer: Long context is information visible within a single inference and disappears at the end of the session. Memory is information that is persistently preserved across conversations. Memory can only be used by the model through the retrieval injection window.

**Question: Does RAG equal memory?**
 Answer: Not equal. RAG is an implementation of memory retrieval, focusing on querying external knowledge. A complete memory system also includes writing decisions, updates, forgetting, user profiling, etc.

**Question: What information is worth writing into memory?**
 Answer: Information that the user explicitly requests to remember, has cross-session reuse value, is trustworthy, and does not duplicate the existing memory. Avoid writing in casual chitchat and speculation.

**Question: How to deal with memory conflicts?**
 Answer: Timestamp priority (new overrides old), version management, conflict marking. Multiple versions of key facts can be retained and the sources and times can be recorded.

**Question: How large should the document be divided into blocks?**
 Answer: Commonly, 200 to 1,000 tokens. It's too noisy and occupies the window. The meaning is too small and incomplete. It needs to be optimized according to the task and is usually combined with overlap to avoid boundary cutting.

 ---

## F.2 Memory Section

**Question 10** What's the difference between RAG and memory?

 Key points: RAG focuses on retrieving external knowledge during queries and emphasizes retrieval accuracy. The memory system also includes writing decisions, updates, forgetting, user profiling, etc., emphasizing cross-session accumulation. RAG is an implementation of memory retrieval.

**Question 11** What information is worth writing into long-term memory?

 Key points: Information that the user explicitly requests to remember, has cross-session reuse value, is trustworthy, and does not duplicate existing memory. Avoid writing in casual chitchat and speculation.

 ---

## F.3 Long Dialogue scenarios

**Scene** After more than a hundred rounds of dialogue, the model begins to "forget" the earlier content.

**Solution** :

1. Implement rolling summaries: Compress early dialogues into summaries every N rounds.
2. Important facts are written into memory (structured storage) and retrieved and injected as needed.
3. Keep the system prompt always at the forefront of the context (and cache it).
4. The original texts of the recent several rounds of conversations will be retained.
5. Use memory retrieval to supplement relevant historical fragments.

 ---

# Introduction to Research Literature on Memory and Retrieval

## Part VI Memory System: From Virtual Context to Agent Memory

### 6.1 Overview

 The memory system is the most direct system-level response to the constraint of "limited context". This section unfolds along three routes: virtual context management (MemGPT) metaphorically in the operating system, Generative Agents metaphorically in the cognitive architecture, and engineered productized memory systems (Mem0, Zep/Graphiti, etc.).

### 6.2 MemGPT: Operating System Memory for LLM (Packer et al., 2023)

- **"Reference information** : Packer, C., Wooders, S., Lin, K., Fang, V., Patil, S. G., Stoica, I., & Gonzalez, J. E. (2023). MemGPT: Towards LLMs as Operating Systems. arXiv:2310.08560. (The order of authors may vary slightly in different versions.)
- **"Problem"** The limited context window severely restricts the analysis of long conversations and long documents. Recursive summaries are essentially lossy and can cause memory loopholes.
- **Method** Proposed virtual context management, inspired by the hierarchical memory and virtual memory paging of the operating system. Treat the context window as the "main memory" and the external storage as the "disk", and explicitly swap in and out data between the two levels through function calls. Introduce the control flow between the interrupt management model and the user. Memory is divided into the main context and the external context.
- **"Discovered** It has been proven effective in two fields: document analysis (processing documents far beyond the context window) and multi-session chat (remembering, reflecting, and dynamic evolution).
- **"Influence"** It pioneered the paradigm of "letting models manage memories on their own", and in 2024, it evolved into the Letta framework and company. The hierarchical memory design of systems like WorkBuddy can be traced back to this idea.
- **Limitations** The function calling capability that relies on the model; The quality of pagination decisions directly affects the outcome. The naming of memory levels was adjusted multiple times in the later productized version.

### 6.3 Generative Agents: Memory Flow, Reflection and Planning (Park et al., 2023)

- **"Reference information** : Park, J. S., O'Brien, J., Cai, C. J., Morris, M. R., Liang, P., & Bernstein, M. S. (2023). Generative Agents: Interactive Simulacra of Human Behavior. *UIST 2023*, 22 pages. arXiv:2304.03442. DOI:10.1145/3586183.3606763.
- **"Problem"** How to construct a trusted agent that can maintain behavioral consistency over the long term.
- **Method** Propose a three-stage architecture. First, memory stream: Completely record the agent's experiences in natural language, and score them weighted based on relevance, relevance, and importance during retrieval. Secondly, reflection: After accumulating sufficient memory, integrate it into high-level inferences (such as "someone is passionate about community building") and write it back into the memory stream. Thirdly, planning: Transform reflection and the environment into a recursive decomposition from high-level planning to specific actions.
- **"Discovered** Deploy 25 agents in the virtual town. With just one seed command of "want to hold a Valentine's Day party", the agents will spontaneously spread invitations, make new friends and coordinate attendance. The ablation experiment reported by Park et al. in this paper indicates that the three components of memory, reflection, and planning are all indispensable for credibility.
- **"Influence"** It has become a classic paradigm for the memory architecture of agents and has been widely cited and reproduced in numerous subsequent works.
- **Limitations** Reflection is a summary rather than a structured causal link. The experiment was a small-scale simulation of deux days, and long-term consistency has not been verified.

### 6.4 Production-grade Memory System (2025)

 Around 2025, memory will rapidly transform from a research concept into a product, forming several representative systems.

#### [25] Mem0 (Chhikara et al., 2025)

- **"Reference information** : Chhikara, P., et al. (2025). Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory. arXiv:2504.19413; *ECAI 2025*.
- **Method** Two-stage pipeline - First extract significant facts from the conversation, and then perform ADD/UPDATE/DELETE/NOOP decisions on the existing memory. Provide graph memory variants and support multi-level scope isolation of user_id/agent_id/session_id/app_id.
- **"Influence"** The concept of "three-line code integrated memory" has been widely adopted and is one of the most mainstream memory products.

#### [26] Zep / Graphiti (Rasmussen et al., 2025)

- **"Reference information** : Rasmussen, P., et al. (2025). Zep: A Temporal Knowledge Graph Architecture for Agent Memory. arXiv:2501.13956.
- **Method** Three-layer temporal knowledge graph - plot layer (original message), semantic entity layer, and community summary layer. The core innovation is the bi-temporal model: each relationship carries both the event time (the time when the event occurs) and the transaction time (the time known by the system) simultaneously.
- **"Discovered** It can distinguish between "where the user currently lives" and "when the system knows", solving the problem of facts evolving over time.
- **"Influence"** It provides an accurate engineering solution for temporal memory and is a representative of the graph memory route.

#### Other systems

- **Letta ** (Formerly MemGPT): Expanded from a memory management tool to a stateful agent development platform, it adopts an implementation-oriented classification of message buffers, core memory blocks, and archived memories.
- **EverMemOS ** (arXiv:2601.02163): A memory operating system inspired by neuroscience, with "engram" as the unit, achieving a complete life cycle of formation - consolidation - activation - inactivation - extinction.
- **MemOS ** Organize memory based on the concept of an operating system, compare different storage devices to different hardware devices, and provide a unified scheduling abstraction.

### 6.5 Review Literature: Moving towards a unified Classification Framework

#### [27] Memory in the Age of AI Agents: A Survey (Hu et al., 2025)

- **"Reference information** : Hu, Y., Liu, S., et al. (2025). Memory in the Age of AI Agents: A Survey. arXiv:2512.13564. (Author team: approximately 45 people)
- **"Problem"** The research on agent memory has expanded rapidly but is highly fragmented, with significant differences in motivation, implementation and evaluation protocols. The traditional classification of long/short-term memory is no longer sufficient.
- **Method** Propose a three-dimensional unified classification framework - Forms (token-level, parameter-level, potential-level), Functions (facts, experiences, work), and Dynamics (updates, merges, forgets). Systematically sort out architectural categories such as context residency, retrieval enhancement, parametric memory, reflection mechanism, and hierarchical memory, and propose four types of evaluation methods: task-oriented, memory quality, efficiency, and governance.
- **"Influence"** The most systematic review of agent memory to date, providing a common language for the field.
- **Limitations** The framework has a wide coverage but limited depth. Follow-up work in 2026 (such as arXiv:2603.04740) indicates that it still remains at the stage of "what does memory do?" and does not answer the ontological question of "what is memory?"

#### Cognitive science Route: CoALA Framework

- **"Reference information** : Sumers, T. R., Yao, S., Narasimhan, K., & Griffiths, T. L. (2023). Cognitive Architectures for Language Agents. *TMLR 2024*. arXiv:2310.11544.
- **Method** Drawing on cognitive architectures such as SOAR, agent memory is classified into episodic memory, semantic memory, procedural memory and working memory.
- **"Influence"** This classification has been adopted by frameworks such as LangGraph and multiple reviews, and it represents the cognitive metaphor approach.
- **Limitations** Cognitive analogy is intuitive but may mislead engineering implementation - LLM is a token input/output function, not the brain.

### 6.6 The Dispute between the Two Routes

 There are two distinct lines in the field of memory:

- **Cognitive analogy route** (CoALA, Generative Agent): Based on the framework of human memory classification, it emphasizes explainability and intuitive clarity.
- **Engineering implementation route** (MemGPT/Letta, Mem0): Centered on how information enters and exits the context window, it emphasizes practicality.

 The three-dimensional unified framework ([27]) attempts to bridge the two, while more recent work has begun to question the ontological level - when agents have cross-instance continuity, the question of "who the memory belongs to" becomes unavoidable. This debate foreshadows the direction of the next stage of memory research.

 ---

 ---

## Part Seven Retrieval Enhancement Generation: Externalizing Memory

### 7.1 RAG: The Combination of Parametric and Non-Parametric Memory (Lewis et al., 2020)

- **"Reference information** : Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., Küttler, H., Lewis, M., Yih, W.-t., Rocktäschel, T., Riedel, S., & Kiela, D. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. *NeurIPS 2020*. arXiv:2005.11401.
- **"Problem"** Pre-trained language models compress knowledge into weights (parametric memory), but they are difficult to expand or revise knowledge, cannot provide traceability, and may generate illusions.
- **Method** Proposed the RAG paradigm - combining parametric memory (pre-trained seq2seq model, BART) with non-parametric memory (Wikipedia Dense vector index). Two forms are proposed: RAG-Sequence (generating the entire output for the same retrieval paragraph) and RAG-Token (each token can be based on different retrieval paragraphs). The search engine adopts DPR.
- **"Discovered** Achieved the best results at that time on three open-domain QA tasks, and the generated language was more specific, diverse, and faithful to the facts.
- **"Influence"** The term "RAG" was thus born and became the de facto standard architecture for the implementation of large models. Its dichotomy of "parametric/non-parametric memory" has profoundly influenced subsequent memory research.
- **Limitations** Retrieval errors will be directly transmitted to the generation (garbage in, garbage out); The ability to handle problems that require the synthesis of multiple articles is relatively weak.

### 7.2 DPR: Dense Paragraph Retrieval (Karpukhin et al., 2020)

- **"Reference information** : Karpukhin, V., Oğuz, B., Lewis, P., Wu, L., Edunov, S., Chen, D., & Yih, W.-t. (2020). Dense Passage Retrieval for Open-Domain Question Answering. *EMNLP 2020*. arXiv:2004.04906.
- **"Problem"** Sparse retrieval (such as BM25) is difficult to capture the semantic match between queries and documents.
- **Method** Dual-tower architecture - The query encoder and paragraph encoder are respectively mapped to the vector space for inner product similarity retrieval. Through contrastive learning training, positive examples are paragraphs containing answers, and negative examples contain difficult negative samples.
- **"Influence"** It became the direct predecessor of modern RAG vector retrieval and established the "dense retrieval" paradigm.
- **Limitations** Pairs of training samples are required; For the task of precise word face matching, it may not be superior to BM25, so hybrid search is mostly adopted in the subsequent process.

### 7.3 Self-RAG: Internalizing Retrieval Decisions (Asai et al., 2024)

- **"Reference information** : Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2024). Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection. *ICLR 2024*. arXiv:2310.11511.
- **"Problem"** Traditional RAG blindly searches for fixed top-k paragraphs for each question, which may not only introduce noise but also lead to insufficient evidence, and does not guarantee that the output is consistent with the references.
- **Method** Train a single language model to generate reflection tokens (reflection tokens), which are divided into four categories: Retrieve (whether retrieval is needed), IsRel (whether the retrieved content is relevant), IsSup (whether the generation is supported by evidence), and IsUse (whether the output is useful). During reasoning, the model retrieves on demand (multiple times or completely skips) and decodes through tree search by reflecting on tokens.
- **"Discovered** The 7B and 13B models outperformed ChatGPT and the retrieval enhanced Llama2-chat in six tasks including open-domain QA, reasoning, and fact-checking, significantly improving the fact-checking and citation accuracy of long text generation.
- **"Influence"** Internalize the control logic of RAG from external orchestration into model capabilities and embark on the "self-reflective RAG" route.
- **Limitations** Requires specialized training; Reflecting on the reliability of a token depends on the quality of the training data (constructed by GPT-4).

### 7.4 Subsequent extensions of RAG

- **Corrective RAG / CRAG ** (Yan et al., 2024, arXiv:2401.15884): Introduce retrieval quality assessment and web search back-off to trigger correction when the retrieval results are poor.
- **GraphRAG ** (Edge et al., 2024, arXiv:2404.16130): Shifting from vector retrieval to knowledge graphs, supporting global question answering through community summaries.
- **RAGAS ** (Es et al., 2024, arXiv:2309.15217): Evaluation Framework for RAG systems, covering dimensions such as fidelity, answer relevance, and context relevance.
- **The Dispute between Long-Context and RAG ** : Studies in 2025 (such as Laitenberger et al., EMNLP 2025) compared multi-stage RAG with long context baselines under matching token budgets and found that simple "retrieval as read with preserving the original text structure" (DOS RAG) was actually more stable than complex pipelines. The complexity of the prompt pipeline needs to be justified by clear benefits.

### 7.5 The Relationship between RAG and Memory

 RAG and the memory system have a high degree of overlap in architecture: the knowledge base of RAG is the persistence layer of long-term memory, and the retrieval device is the recall layer. The difference lies in the focus:

- RAG emphasizes "retrieving external knowledge during queries", focusing on the breadth of knowledge and the accuracy of retrieval.
- The memory system emphasizes "cross-session accumulation and personalization", focusing on writing decisions, life cycles, and user profiling.

 Treating the two as different sections on the same continuum helps to avoid redundant construction.

 ---

 ---

## Part Nine: Comprehensive and Open Research Topics

### 9.1 Judgment on the Current Situation of the Field

 Based on the above-mentioned literature, four judgments can be formed.

**First, capacity expansion is approaching diminishing marginal returns.** RULER and NoLiMa have repeatedly demonstrated that doubling the nominal context length does not lead to a proportional improvement in effective utilization capabilities. The leap from 128K to 1M is more reflected in the leap of engineering ability rather than comprehension ability.

**Second, efficiency optimization has entered the collaborative design stage.** The dividends of a single technology (such as sparse attention) have been largely exhausted, and current progress relies on the collaborative design of algorithms, kernels, and hardware. The ping-pong scheduling made by FlashAttention-4 for the asymmetric extension of the Blackwell architecture is a typical manifestation of this trend.

**Thirdly, memory is evolving from a component to a system.** Since 2025, memory research has no longer been content with merely "adding a vector library", but has instead focused on the form, function, dynamics and governance of memory. The ontological issues of memory (to whom memory belongs and how it continues across instances) have been placed on the research agenda.

**Fourth, evaluation has always been the speed limiter of the field.** Every update of the evaluation paradigm (Lost in the Middle → RULER → NoLiMa) reveals previously overestimated capabilities and redefines the research direction. Evaluating design itself has become a discipline that requires rigorous treatment.

### 9.2 Open Research Topics

 The following topics have not yet reached a consensus in the existing literature and are suitable as research directions.

1. **Theoretical characterization of effective context** Can a predictive model be established to utilize theoretical indicators of information at a certain length to replace empirical benchmarks?
2. **The unified theory of position coding** Schemes such as RoPE, ALiBi, and NoPE lack a unified extrapolation theory, and the non-uniform discovery of LongRoPE suggests that there is still much room for improvement.
3. **The Ontology and Governance of Memory** When an agent has cross-instance continuity, how are the ownership, rights and forgetting ethics of memory defined?
4. **The optimal division of labor between retrieval and long contexts** Under the given token budget, when to use RAG, when to use long context, and when to mix? The existing conclusions (such as DOS RAG) are still preliminary.
5. **Fairness measurement of word segmentation** How to establish a standard metric for the efficiency of multilingual tokens and incorporate it into model evaluation?
6. **Intelligent management of KV Cache ** Can the learned strategies be used to replace heuristic elimination and outperform H2O class methods in long-range retrieval tasks?
7. **Reflect on the reliability of the token** In the Self-RAG class method, how can the credibility of the reflection judgment itself be verified and improved?
8. **The reasoning ability in long contexts** The current benchmark multi-test retrieval and aggregation, as well as the attenuation law of multi-hop reasoning in long contexts, remain unclear.

### 9.3 Conclusions for Practitioners

- **The context is not necessarily the longer the better** Prioritize optimizing information organization (beginning and end placement, structuring, and retrieval injection) rather than blindly pursuing window length.
- **The tokenizer needs to be explicitly evaluated** Measure the token efficiency for the target language and incorporate it into the cost model.
- **The evaluation needs to be built by yourself** The public benchmark has distribution bias. An evaluation set that is close to the real task should be constructed, and the correlation between the evaluation indicators and human judgment should be verified.
- **Memory should be stratified and managed according to its life cycle** Distinguish between working memory, episodic memory and semantic memory, and clearly define the rules for writing, updating and forgetting.
- **Efficiency optimization requires a combination of measures** FlashAttention, GQA, PagedAttention, and cache eviction can usually be stacked, and the benefits need to be measured according to the scenario.

 ---

 ---

## Summary table of references

### L-A.5 Memory and Agents

 [22] Packer, C., Wooders, S., Lin, K., Fang, V., Patil, S. G., Stoica, I., & Gonzalez, J. E. (2023). MemGPT: Towards LLMs as Operating Systems. arXiv:2310.08560.

 [23] Park, J. S., O'Brien, J., Cai, C. J., Morris, M. R., Liang, P., & Bernstein, M. S. (2023). Generative Agents: Interactive Simulacra of Human Behavior. *UIST 2023*. arXiv:2304.03442. DOI:10.1145/3586183.3606763.

 [24] Sumers, T. R., Yao, S., Narasimhan, K., & Griffiths, T. L. (2023). Cognitive Architectures for Language Agents. *TMLR 2024*. arXiv:2310.11544.

 [25] Chhikara, P., et al. (2025). Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory. *ECAI 2025*. arXiv:2504.19413.

 [26] Rasmussen, P., et al. (2025). Zep: A Temporal Knowledge Graph Architecture for Agent Memory. arXiv:2501.13956.

 [27] Hu, Y., Liu, S., et al. (2025). Memory in the Age of AI Agents: A Survey. arXiv:2512.13564.

 [28] Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). ReAct: Synergizing Reasoning and Acting in Language Models. *ICLR 2023*. arXiv:2210.03629.

 [29] Shinn, N., Cassano, F., Gopinath, A., Narasimhan, K., & Yao, S. (2023). Reflexion: Language Agents with Verbal Reinforcement Learning. *NeurIPS 2023*. arXiv:2303.11366.

### L-A.6 retrieval enhancement generation

 [30] Lewis, P., Perez, E., Piktus, A., Petroni, F., Karpukhin, V., Goyal, N., et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. *NeurIPS 2020*. arXiv:2005.11401.

 [31] Karpukhin, V., Oğuz, B., Lewis, P., Wu, L., Edunov, S., Chen, D., & Yih, W.-t. (2020). Dense Passage Retrieval for Open-Domain Question Answering. *EMNLP 2020*. arXiv:2004.04906.

 [32] Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2024). Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection. *ICLR 2024*. arXiv:2310.11511.

 [33] Yan, S.-Q., Gu, J.-C., Zhu, Y., & Han, Z. (2024). Corrective Retrieval Augmented Generation. arXiv:2401.15884.

 [34] Edge, D., Trinh, H., Cheng, N., Bradley, J., Chao, A., Mody, J., et al. (2024). From Local to Global: A Graph RAG Approach to Query-Focused Summarization. arXiv:2404.16130.

[35] Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024). RAGAS: Automated Evaluation of Retrieval Augmented Generation. arXiv:2309.15217.