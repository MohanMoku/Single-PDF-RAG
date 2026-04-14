# 📄 Single PDF RAG System (LangChain + Ollama + FAISS)

## 🚀 Overview

Retrieval-Augmented Generation (RAG) combines information retrieval with large language models to generate accurate, context-aware answers.  

In this project, a RAG pipeline is built for a **single PDF document**, where the PDF is processed, split into chunks, converted into embeddings, and stored in a vector database. When a user asks a question, the system retrieves the most relevant chunks and uses a local LLM (via Ollama) to generate a grounded response.

---

## 🧠 Tech Stack

- LangChain
- Ollama (LLaMA 3.1)
- FAISS (Vector Database)
- Nomic Embeddings
- PyPDF

---

## 📦 Installation

Install required dependencies:

```bash
pip install langchain_community langchain_ollama langchain_text_splitters langchain pypdf langchain_classic langchain_core