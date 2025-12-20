# wtc_rag_system
Meta RAG System – Advanced PDF Question Answering
Overview

This project implements an advanced Retrieval-Augmented Generation (RAG) system that allows users to ask natural language questions about the contents of a PDF document and receive accurate, AI-generated answers.

The system combines:

 1. Large Language Models (LLMs)

 2. Semantic document chunking

 3. Query Fusion–based search

 4. PDF ingestion from Google Drive

The result is a powerful AI document assistant capable of understanding long documents and answering complex questions with improved accuracy.

Key Features

📥 PDF loading from Google Drive

🧠 Semantic document parsing (meaning-aware chunking)

🔍 Advanced Query Fusion search

🤖 LLM-powered answer generation

📊 Handles large documents efficiently

🧩 Modular, step-by-step pipeline

How the System Works

The notebook is organized into clear stages:

1. Environment Setup

  -Installs and imports all required libraries for:

  -PDF processing

  -AI model interaction

  -Vector search and indexing

2. AI Model Configuration

 - Initializes the Large Language Model and configures system parameters for consistent, high-quality responses.

3. PDF Loading

 - Accepts a Google Drive share link

 - Extracts the file ID

 - Downloads the PDF locally for processing

4. Document Parsing

 - Converts the PDF into text

 - Breaks the document into semantic nodes

 - Ensures each chunk preserves meaning and context

5. Search Engine Construction

 - Builds an advanced Query Fusion RAG engine, which:

 - Generates multiple query variations

 - Searches across document chunks

 - Merges results for stronger retrieval performance

6. Question Answering

Users can:

 - Ask questions in natural language

 - Retrieve context-aware answers

 - View clean, formatted output

Requirements

 This notebook is designed to run in environments such as Google Colab or Jupyter Notebook.

 Typical dependencies include:

  - Python 3.9+

  - LLM-related libraries

  - PDF processing tools

  - Vector search utilities

(All required packages are installed automatically in the notebook.)

How to Use

  - Open the notebook in Google Colab or Jupyter.

  - Run the installation cell to set up dependencies.

  - Configure the AI model (API keys or model settings if required).

  - Paste your Google Drive PDF link.

  - Run the document processing steps.

  - Ask questions about the PDF and receive AI-generated answers.

Example Use Cases

📚 Research paper analysis

🧾 Policy and legal document Q&A

📊 Business reports summarization

🎓 Study notes and learning support

Project Status

This project demonstrates a working RAG pipeline with advanced retrieval techniques. It is suitable for:

  - Learning purposes

  - Prototyping AI document assistants

  - Expanding into production systems with authentication and UI layers

License

This project is intended for educational and experimental use.
Check individual library licenses for commercial deployment considerations. P.S: Document used are from online sources.Credit goes to WethinkCode for hosting a session on RAG and how to use it.
