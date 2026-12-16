# AskPBS Architecture Overview

> [← Back to README](../README.md)

This document describes the high-level conceptual architecture of **AskPBS**, a full-stack retrieval-augmented generation (RAG) assistant designed to make Pakistan Bureau of Statistics (PBS) datasets accessible through plain-language questions and interactive visualizations.

> **Note:** Source code, datasets, model artifacts, and configuration files are intentionally omitted from this showcase repository.

---

## 1. End-to-End Multi-Dataset RAG Architecture

AskPBS separates **offline per-dataset vector indexing** from **online shape-aware retrieval and grounded generation**, enabling fast semantic search across multiple statistical domains without mixing unrelated tables.

```mermaid
flowchart TB
    subgraph offline["Offline Dataset Indexing & Caching"]
        direction LR
        RAW["PBS Statistical CSV Datasets (CPI 38,000+ records & domain tables)"] --> PREP["Row Text Serialization & Time-Series Detection"]
        PREP --> EMB_DOC["SentenceTransformers (all-MiniLM-L6-v2)"]
        EMB_DOC --> IDX[("Cached Per-Dataset FAISS Indexes")]
    end

    subgraph online["Online Query & Visualization Pipeline"]
        direction LR
        USER["User Question (React + MUI Chat UI)"] --> API["Flask REST API (/ask)"]
        API --> EMB_Q["Query Embedding (SentenceTransformers)"]
        EMB_Q --> ROUTE["Shape-Aware Dataset Routing & Threshold Filter"]
        IDX -.-> ROUTE
        ROUTE --> SEARCH["Top-K Record Retrieval per Selected Dataset"]
        SEARCH --> DEDUP["Deduplicated Statistical Context"]
        DEDUP --> LLM["Gemini Analysis & Plotly JSON Agent"]
        LLM --> RESP["Grounded Answer + Interactive Chart in UI"]
    end
```

---

## 2. Request & Response Lifecycle

The sequence below illustrates how a plain-language query travels from the React chat frontend through the Flask API, SentenceTransformers embedder, multi-dataset FAISS indexes, and Gemini analysis agent:

```mermaid
sequenceDiagram
    autonumber
    actor User as User (Browser)
    participant UI as React + MUI Frontend
    participant API as Flask REST API
    participant Embedder as SentenceTransformers
    participant Index as FAISS Dataset Indexes
    participant LLM as Gemini API

    User->>UI: Enter question or click Quick Action
    UI->>API: POST /ask (query payload)
    API->>Embedder: Encode query into embedding vector
    Embedder-->>API: Dense query vector
    API->>Index: Probe each dataset index (best match + time-series shape check)
    Index-->>API: Ranked candidate datasets within relevance threshold
    API->>Index: Retrieve top-K matching records from candidate datasets
    Index-->>API: Retrieved statistical rows
    API->>LLM: Prompt with user query + retrieved records
    LLM-->>API: JSON with grounded answer + Plotly chart specification
    API-->>UI: Return answer, dataset metadata & graph_json
    UI-->>User: Display grounded explanation & interactive chart
```

---

## 3. Shape-Aware Dataset Routing

A common failure mode in multi-dataset RAG systems is pulling rows from unrelated statistical tables or confusing cross-sectional snapshots with multi-year trends. AskPBS mitigates this before final retrieval:

```mermaid
flowchart LR
    Q["Incoming Query"] --> TS{"Time-Series Cue? (year, trend, over time)"}
    TS -- "Matches dataset structure" --> BOOST["Boost Dataset Relevance Score"]
    TS -- "Mismatches dataset structure" --> PEN["Penalize Dataset Relevance Score"]
    BOOST --> TH["Strict Relative Relevance Threshold Filter"]
    PEN --> TH
    TH --> SEL["Only Tightly Relevant Datasets Selected"]
```

---

## 4. Core Architectural Layers

| Layer | Technology | Conceptual Responsibility |
| :--- | :--- | :--- |
| **Frontend UI** | React, Material UI, Plotly.js, Chart.js, Framer Motion | Provides conversational chat, Quick Actions sidebar, topic chips, and renders interactive charts returned by the backend. |
| **API Interface** | Flask, Flask-CORS, Gunicorn | Exposes `POST /ask` and `GET /health` endpoints, orchestrates routing, retrieval, and agent calls, and returns structured JSON responses. |
| **Semantic Encoding** | SentenceTransformers (`all-MiniLM-L6-v2`) | Converts serialized statistical rows and incoming user questions into dense vector representations for meaning-based matching. |
| **Vector Indexing & Retrieval** | FAISS (`IndexFlatL2`) | Builds and caches per-dataset vector indexes for fast similarity search across 38,000+ CPI records and related PBS datasets. |
| **Analysis & Chart Generation** | Google Gemini API | Filters retrieved records to match user intent, writes a concise data-grounded explanation, and generates Plotly-compatible JSON when visualizable. |

---

## 5. Grounding & Reliability Design

```mermaid
flowchart LR
    Q["Plain-Language Question"] --> R["Shape-Aware Multi-Dataset Retrieval (FAISS)"]
    R --> D["Deduplicated PBS Statistical Records"]
    D --> G["Strict JSON Agent Prompt (Gemini)"]
    G --> O["Grounded Text Answer + Validated Chart Spec"]
```

1. **Semantic Understanding:** SentenceTransformer embeddings bridge natural phrasing and formal PBS statistical column/row labels.
2. **Scoped Context:** Per-dataset routing and strict thresholding prevent unrelated domain tables from polluting the prompt.
3. **Grounded Output & Visuals:** Gemini answers strictly from retrieved records and returns structured chart data only when the retrieved values support a valid visualization.
