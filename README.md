# AskPBS: Statistical Data Retrieval Assistant

A retrieval-augmented question-answering system for natural-language access to Pakistan Bureau of Statistics data.

## Overview

Official statistical publications and datasets from the Pakistan Bureau of Statistics (PBS) contain valuable economic and demographic figures, yet navigating large tables and multiple domain files to find specific numbers is often slow and difficult. Researchers, analysts, and everyday users need a straightforward way to ask questions in plain language without manually searching through complex records. AskPBS addresses this challenge by combining semantic vector retrieval across multi-dataset FAISS indexes with shape-aware dataset routing and Gemini-powered analysis. Every response is grounded directly in the retrieved statistical records and paired with automatic interactive chart generation when the data is visualizable.

## Key Features

- **Natural-Language Queries:** Ask plain-language questions about Pakistan Bureau of Statistics data through a conversational web interface or REST API.
- **Multi-Dataset Semantic Search:** Uses `SentenceTransformers` embeddings and per-dataset `FAISS` vector indexes to search statistical records (including CPI data covering 38,000+ records alongside labor, agriculture, literacy, and wage statistics).
- **Shape-Aware Dataset Routing:** Automatically detects whether a query asks for a time-series trend or a cross-sectional comparison, boosting matching datasets and filtering out unrelated ones with a strict relevance threshold.
- **Grounded Answers & Auto-Generated Charts:** Sends retrieved records to the Gemini API to produce concise, data-grounded answers and structured chart specifications (bar, line, pie, and scatter plots).
- **Full-Stack Interface:** Flask REST API backend paired with a React + Material UI chat frontend featuring quick-action prompts and interactive data visualizations.

## System Architecture

Requests flow from the React UI through a Flask REST API following a multi-dataset retrieval-augmented generation (RAG) pipeline. See [docs/architecture.md](docs/architecture.md) for a full component breakdown.

### High-Level Architecture

```mermaid
flowchart LR
    U["User Question (React + MUI UI)"] --> API
    subgraph server["Flask REST API"]
        direction LR
        QE["Query Embedding (SentenceTransformers)"] --> VS["Multi-Dataset Vector Search & Shape-Aware Routing (FAISS)"]
        VS --> RR["Retrieved Records"]
        RR --> LLM["LLM Answer & Chart Spec Generation (Gemini)"]
    end
    API["POST /ask Endpoint"] --> QE
    LLM --> R["Grounded Answer + Interactive Chart Response"]
```

### Offline Indexing & Online Retrieval Flow

```mermaid
flowchart TB
    subgraph offline["Offline Dataset Indexing & Caching"]
        direction LR
        DATA["PBS Statistical CSV Datasets (CPI 38,000+ records & domain tables)"] --> NORM["Row Serialization & Time-Series Detection"]
        NORM --> EMB_D["Record Embeddings (SentenceTransformers)"]
        EMB_D --> FAISS[("Per-Dataset FAISS Vector Indexes")]
    end

    subgraph online["Online Query & Visualization Pipeline (Flask REST API)"]
        direction LR
        Q["User Question"] --> EMB_Q["Query Embedding (SentenceTransformers)"]
        EMB_Q --> ROUTE["Shape-Aware Dataset Ranking & Threshold Filter"]
        FAISS -.-> ROUTE
        ROUTE --> REC["Top-K Retrieved Records"]
        REC --> GEN["Grounded Analysis & Plotly JSON Generation (Gemini)"]
        GEN --> ANS["Answer + Chart Rendered in React UI"]
    end
```

### Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User as Client / React UI
    participant API as Flask REST API
    participant Embedder as SentenceTransformers
    participant Index as FAISS Dataset Indexes
    participant LLM as Gemini API

    User->>API: POST /ask with natural-language question
    API->>Embedder: Encode question into dense vector
    Embedder-->>API: Query embedding vector
    API->>Index: Rank datasets (similarity + time-series shape check)
    Index-->>API: Relevant dataset candidates
    API->>Index: Retrieve top-K matching records per candidate
    Index-->>API: Deduplicated statistical records
    API->>LLM: Send question + retrieved records
    LLM-->>API: Grounded answer + chart JSON specification
    API-->>User: Return JSON response (rendered as text + chart)
```

## Tech Stack

- **Backend:** Python, Flask, Flask-CORS, Gunicorn
- **Vector Search & Retrieval:** FAISS (`faiss-cpu`), SentenceTransformers (`all-MiniLM-L6-v2`), RAG
- **Data Processing:** Pandas, NumPy
- **LLM & Analytics Agent:** Google Gemini API (`google-generativeai`)
- **Frontend:** React, Material UI (MUI), Plotly.js, Chart.js, Axios, Framer Motion, Tailwind CSS

## Project Status

Working prototype. Source code is currently private.

## Screenshots

### 1. Chat Interface, Quick Access Sidebar & Data Stories
![AskPBS Chat Interface and Quick Access Sidebar](assets/ui-sidebar-quick-access.jpg)

### 2. Time-Series Trend Analysis (Line Chart)
![Agriculture Sector Contribution to GDP Over Time Line Chart](assets/gdp-agriculture-line-chart.jpg)

### 3. Multi-Series Comparison (Grouped Bar Chart)
![School Attendance by Province and Gender Bar Chart](assets/literacy-attendance-bar-chart.jpg)

### 4. Grounded Non-Hallucination Refusal (Missing Indicator Handling)
![Grounded Refusal Response When Indicator Is Not Matched](assets/grounded-fallback-response.jpg)

> *All showcase images are stored in [`/assets`](assets/).*

## Contact / Code Access

Source code is not public at this time. For access or questions, contact: [syedazainishfatimaabbas0@gmail.com](mailto:syedazainishfatimaabbas0@gmail.com)

- **GitHub:** [Syeda-Zainish-Fatima](https://github.com/Syeda-Zainish-Fatima)
- **LinkedIn:** [Syeda Zainish Fatima Abbas](https://www.linkedin.com/in/syeda-zainish-fatima-abbas-3590b4262)

## Authors & Collaborators

- **Syeda Zainish Fatima Abbas** — [GitHub (@Syeda-Zainish-Fatima)](https://github.com/Syeda-Zainish-Fatima)
- **Syed Wajdan Zeerak** — [GitHub (@SyedZeerak)](https://github.com/SyedZeerak)
