# GetReqPH RAG Assistant

GetReqPH is a retrieval-augmented generation project for helping users understand Philippine government service requirements. The project was prepared as the Sprint 4 presentation and focuses on using RAG, embeddings, vector databases, and LLMs to provide clearer guidance for applications, documents, and government-related processes.

## Project Objective

The goal is to build an assistant that can answer questions about Philippine government requirements and procedures. The presentation describes use cases such as jobseeker requirements, government IDs, SSS, TIN, PhilHealth, business ownership, document renewals, and other government services.

## Folder Contents

```text
Getreqph_rag_assistant/
├── Sprint 4 - GetReqPH.pdf
└── notebooks/
```

## Key Files

- `Sprint 4 - GetReqPH.pdf` - Final Sprint 4 presentation for the GetReqPH project.
- `notebooks/S4D1/` - Introductory RAG demo notebooks.
- `notebooks/S4D2/` - JSON knowledge base and RAG data preparation notebooks.
- `notebooks/S4D3/` - Embeddings notebooks and sample text/JSON data.
- `notebooks/S4D4/` - Vector database notebooks and Chroma DB examples.
- `notebooks/S4D5/` - Vector database with GenAI notebooks and sample game data.
- `notebooks/S4D8/` - Querying vector database notebook.
- `notebooks/S4D9/` - Sprint 4 course presentation material.
- `notebooks/Data Files and DBs/` - Supporting JSON files and Chroma vector database files.
- `notebooks/Versions.rar` - Archived project or notebook versions.

## Core Topics

- Retrieval-augmented generation
- Knowledge base preparation
- JSON and text document handling
- Text chunking
- Embeddings
- Vector databases
- Chroma DB
- Semantic search
- LLM-powered question answering
- RAG pipeline design

## RAG Pipeline Summary

The project materials cover a typical RAG workflow:

1. Prepare a knowledge base from trusted source documents.
2. Clean and structure the data.
3. Create embeddings from the documents.
4. Store embeddings in a vector database.
5. Retrieve relevant context based on user questions.
6. Generate grounded answers using an LLM.

## Project Scope

The presentation notes that the assistant is focused on Philippine government services and should handle one government service at a time. Its answers are limited by the available source data and covered agencies.

## How to Use

Open the notebooks in Jupyter Notebook or JupyterLab and follow the Sprint 4 sequence:

```text
notebooks/S4D1/
notebooks/S4D2/
notebooks/S4D3/
notebooks/S4D4/
notebooks/S4D5/
notebooks/S4D8/
```

If a notebook requires dependencies, check the local `requirements.txt` files under the relevant notebook folders.
