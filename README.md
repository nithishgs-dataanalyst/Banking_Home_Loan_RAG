# 🏦 Home Loan Guidelines Q&A System using RAG

## Overview
An AI-based document question-answering system that uses RAG to extract information from home loan guidelines and provide relevant answers with source citations.

## Technologies
- Python
- LangChain
- Ollama
- Llama 3.2
- Nomic Embeddings
- ChromaDB
- Google Colab
- PyPDF

## Features
- Upload PDF documents manually.
- Extract and process PDF content.
- Convert text into vector embeddings.
- Store embeddings in ChromaDB.
- Retrieve relevant information using semantic search.
- Generate answers using grounded prompting.
- Provide document-based citations.
- Reduce AI hallucinations.

## Workflow
1. Upload the home loan guidelines PDF.
2. Extract text from the PDF.
3. Split text into smaller chunks.
4. Generate text embeddings.
5. Store vectors in ChromaDB.
6. Retrieve relevant document sections.
7. Generate answers using Llama 3.2.
8. Display answers with source citations.

## Sample Query
What documents are required for a home loan?

## Expected Output
The system identifies relevant information about:
- Identity Proof
- Address Proof
- Income Proof
- Bank Statements
- Property Documents

## Key Concepts
- Retrieval-Augmented Generation (RAG)
- Semantic Search
- Vector Database
- Text Embeddings
- Grounded Prompting
- Source Citation

## Future Scope
- Support multiple PDF uploads.
- Add a chatbot interface.
- Improve document retrieval.
- Extend support to other banking services.

---
**Note:** This project is developed for educational and demonstration purposes.
