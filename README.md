# ResearchAssistant

ResearchAssistant is a multi-agent AI assistant for research workflows.
It supports three modes:

1. PDF Q&A over uploaded documents (RAG using FAISS)
2. Research Discovery (topic expansion + paper suggestions)
3. General LLM mode for open-ended questions

The goal is to provide a single interface for document-grounded answers and exploratory research assistance.

## Why This Project

Researchers usually switch between tools for:

1. Reading PDFs
2. Exploring related topics
3. Asking general follow-up questions

This project combines those into one Streamlit app with modular ingestion, retrieval, and agent layers.

## Architecture

### 1) Ingestion Layer

- `ingestion/pdf_loader.py`: extracts text from PDF files using PyPDF2
- `ingestion/chunker.py`: splits text into overlapping chunks for retrieval quality

### 2) Embedding + Vector Store

- `embeddings/embedder.py`: sentence-transformer embeddings (`all-MiniLM-L6-v2`)
- `vectordb/store.py`: FAISS-backed local vector index for add/load/search/delete

### 3) Agent Layer

- `llm/base_llm.py`: shared base agent (Ollama model wrapper)
- `llm/pdf_agent.py`: answers strictly from retrieved document context
- `llm/research_agent.py`: proposes emerging topics, subfields, and paper lists
- `llm/general_llm.py`: general-purpose question answering

### 4) App Layer

- `app.py`: Streamlit UI, mode switching, upload flow, retrieval, and chat history
- `main.py`: local script entry for quick direct agent testing

## Current Flow

1. User selects mode in the Streamlit app.
2. In PDF Q&A mode, user uploads PDFs.
3. PDFs are parsed, chunked, embedded, and stored in FAISS.
4. User asks a question.
5. Top relevant chunks are retrieved and sent to the selected agent.
6. Response is shown with session chat history.

## Setup

### Prerequisites

1. Python 3.13+
2. Ollama running locally
3. Model pulled locally (current code uses `deepseek-coder-v2:16b`)

### Install

```bash
pip install -e .
```

Note: the current `pyproject.toml` is missing some runtime packages used by the app (for example Streamlit, FAISS, and LangChain community integrations). Install missing dependencies if import errors appear.

## Run

### Streamlit app

```bash
streamlit run app.py
```

### Script mode

```bash
python main.py
```

## Engineering Decisions

1. Modular folder split (ingestion, embeddings, vectordb, llm) to keep components replaceable.
2. Retrieval-augmented answering for PDFs to reduce hallucinations.
3. Separate agents per use-case instead of a single overloaded prompt.
4. Local-first stack (FAISS + Ollama) for lower operational dependency.

## Known Limitations

1. FAISS loading currently uses dangerous deserialization mode.
2. Dependency list in `pyproject.toml` is incomplete for full app execution.
3. Document deletion relies on internal vector store assumptions and should be hardened.
4. No automated tests yet.

## What To Improve Next

1. Remove dangerous deserialization in production path and secure index metadata handling.
2. Finalize dependency management and lock versions.
3. Add tests for ingestion, retrieval, and agent outputs.
4. Add structured logging and evaluation for answer quality.

## Interviewer Summary

This project demonstrates practical LLM application engineering:

1. End-to-end RAG pipeline
2. Agent-oriented architecture
3. Full-stack integration with a usable UI
4. Clear separation of concerns for maintainability and scaling
