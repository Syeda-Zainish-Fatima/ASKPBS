# AskPBS: Statistical Data Retrieval Assistant

A retrieval-augmented question-answering system for natural-language access to Pakistan Bureau of Statistics data.

## Overview

Official statistical publications and datasets from the Pakistan Bureau of Statistics contain valuable economic and demographic figures, yet navigating large tables and reports to find specific numbers is often slow and difficult. Researchers, analysts, and everyday users need a straightforward way to ask questions in plain language without manually searching through complex records. AskPBS addresses this problem by combining semantic vector retrieval over statistical records with large language model answer generation. Responses are grounded directly in the retrieved records to provide clear, relevant, and data-backed answers.

## Key Features

- Natural-language queries for statistical information
- Semantic search over structured statistical records
- Grounded answers generated from retrieved data
- REST API interface for programmatic access
- Works with Consumer Price Index (CPI) data covering 38,000+ records

## System Architecture

Requests are served through a Flask REST API following a retrieval-augmented generation (RAG) pipeline. See [docs/architecture.md](docs/architecture.md) for a full component breakdown.

### High-Level Architecture

```mermaid
flowchart LR
    U["User Question"] --> QE
    subgraph server["Flask REST API"]
        direction LR
        QE["Query Embedding (SentenceTransformers)"] --> VS["Vector Search (FAISS)"]
        VS --> RR["Retrieved Records"]
        RR --> LLM["LLM Answer Generation (Gemini)"]
    end
    LLM --> R["Response"]
```

### Offline Indexing & Online Retrieval Flow

```mermaid
flowchart TB
    subgraph offline["Offline Knowledge Indexing"]
        direction LR
        DATA["PBS CPI Dataset (38,000+ records)"] --> EMB_D["Record Embeddings (SentenceTransformers)"]
        EMB_D --> FAISS[("FAISS Vector Index")]
    end

    subgraph online["Online Query Pipeline (Flask REST API)"]
        direction LR
        Q["User Question"] --> EMB_Q["Query Embedding (SentenceTransformers)"]
        EMB_Q --> SEARCH["Vector Similarity Search"]
        FAISS -.-> SEARCH
        SEARCH --> REC["Top-K Retrieved Records"]
        REC --> GEN["Grounded Answer Generation (Gemini)"]
        GEN --> ANS["API Response"]
    end
```

### Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User as Client / User
    participant API as Flask REST API
    participant Embedder as SentenceTransformers
    participant Index as FAISS Vector Index
    participant LLM as Gemini API

    User->>API: Submit natural-language question
    API->>Embedder: Generate query embedding
    Embedder-->>API: Dense query vector
    API->>Index: Run semantic similarity search
    Index-->>API: Return top-K matching CPI records
    API->>LLM: Send question + retrieved records
    LLM-->>API: Generate data-grounded answer
    API-->>User: Return response
```

## Tech Stack

- **Language:** Python
- **API Framework:** Flask
- **Vector Search:** FAISS
- **Embeddings:** SentenceTransformers
- **LLM:** Gemini API
- **Architecture:** RAG (Retrieval-Augmented Generation)

## Project Status

Working prototype. Source code is currently private.

## Screenshots

Screenshots coming soon.

> *Note: Project images and visual previews will be stored in `/assets`.*

## Contact / Code Access

Source code is not public at this time. For access or questions, contact: [syedazainishfatimaabbas0@gmail.com](mailto:syedazainishfatimaabbas0@gmail.com)

- **GitHub:** [Syeda-Zainish-Fatima](https://github.com/Syeda-Zainish-Fatima)
- **LinkedIn:** [www.linkedin.com/in/syeda-zainish-fatima-abbas-3590b4262]

## Authors & Collaborators

- **Syeda Zainish Fatima Abbas** — [GitHub (@Syeda-Zainish-Fatima)](https://github.com/Syeda-Zainish-Fatima)
- **Syed Wajdan Zeerak** — [GitHub (@SyedZeerak)](https://github.com/SyedZeerak)
