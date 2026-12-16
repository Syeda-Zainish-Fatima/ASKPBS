# AskPBS Architecture Overview

> [← Back to README](../README.md)

This document describes the high-level conceptual architecture of **AskPBS**, a retrieval-augmented generation (RAG) assistant designed to make Pakistan Bureau of Statistics (PBS) data accessible through plain-language questions.

> **Note:** Source code, datasets, model artifacts, and configuration files are intentionally omitted from this showcase repository.

---

## 1. End-to-End RAG Architecture

AskPBS separates **offline statistical indexing** from **online question answering**, ensuring fast semantic retrieval and answers grounded in official records.

```mermaid
flowchart TB
    subgraph offline["Offline Indexing Pipeline"]
        direction LR
        RAW["PBS CPI Statistical Data (38,000+ records)"] --> PREP["Record Formatting & Normalization"]
        PREP --> EMB_DOC["Document Embedding (SentenceTransformers)"]
        EMB_DOC --> IDX[("FAISS Vector Index")]
    end

    subgraph online["Online Query & Generation Pipeline"]
        direction LR
        USER["User Question"] --> API["Flask REST API"]
        API --> EMB_Q["Query Embedding (SentenceTransformers)"]
        EMB_Q --> SEARCH["Top-K Vector Similarity Search"]
        IDX -.-> SEARCH
        SEARCH --> REC["Retrieved Statistical Records"]
        REC --> PROMPT["Grounded Prompt Assembly"]
        PROMPT --> LLM["LLM Answer Generation (Gemini API)"]
        LLM --> RESP["Grounded Natural-Language Response"]
    end
```

---

## 2. Request & Response Lifecycle

The sequence below illustrates how an incoming natural-language question travels through the Flask REST API, embedding model, FAISS vector store, and Gemini LLM:

```mermaid
sequenceDiagram
    autonumber
    actor User as Client / User
    participant API as Flask REST API
    participant Embedder as SentenceTransformers
    participant Index as FAISS Vector Store
    participant LLM as Gemini API

    User->>API: POST natural-language question
    API->>Embedder: Encode question into dense vector
    Embedder-->>API: Query embedding vector
    API->>Index: Similarity search (query vector)
    Index-->>API: Top-K matching PBS CPI records
    API->>LLM: Send question + retrieved records as grounding context
    LLM-->>API: Generated answer grounded in retrieved data
    API-->>User: Return JSON response with answer
```

---

## 3. Core Architectural Layers

| Layer | Technology | Conceptual Responsibility |
| :--- | :--- | :--- |
| **API Interface** | Flask (REST API) | Receives natural-language queries over HTTP, orchestrates retrieval and generation, and returns structured responses. |
| **Semantic Encoding** | SentenceTransformers | Converts both statistical records and user queries into dense vector representations so meaning-based matching works even when phrasing differs from table labels. |
| **Vector Retrieval** | FAISS | Performs fast similarity search across embeddings of 38,000+ Consumer Price Index (CPI) records to locate the most relevant entries. |
| **Grounding & Generation** | Gemini API | Synthesizes a clear natural-language answer constrained by the retrieved statistical records rather than relying solely on parametric memory. |

---

## 4. Grounding & Reliability Design

Traditional keyword search struggles when users phrase questions differently from official statistical table headers, while standalone LLMs risk fabricating numbers. AskPBS combines both stages to mitigate these issues:

```mermaid
flowchart LR
    Q["Plain-Language Question"] --> S["Semantic Retrieval (FAISS + SentenceTransformers)"]
    S --> C["Relevant PBS Records Selected"]
    C --> G["Context-Constrained Prompt"]
    G --> A["Gemini Generates Answer Grounded in Records"]
```

1. **Semantic Understanding:** SentenceTransformer embeddings bridge everyday phrasing and formal PBS statistical terminology.
2. **Scoped Context:** Only the most relevant retrieved CPI records are passed to the language model.
3. **Grounded Output:** Gemini formulates an understandable answer directly anchored to the retrieved statistical facts.
