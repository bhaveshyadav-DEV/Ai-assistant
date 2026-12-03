# Enterprise AI Knowledge Assistant

An end-to-end Retrieval-Augmented Generation (RAG) application built on **Databricks** that enables users to ask questions about enterprise documents and receive context-aware answers with source citations.

The project combines Vector Search, Large Language Models, Short-Term Memory (STM), Long-Term Memory (LTM), MLflow tracing, and Model Serving to create an intelligent knowledge assistant.

## Project Overview

The Enterprise AI Knowledge Assistant allows users to interact with internal enterprise documents using natural language.

Instead of manually searching through multiple PDF documents, users can ask questions and receive relevant answers grounded in the uploaded documents.

The assistant also maintains conversational context and stores long-term user preferences to improve future interactions.

## Architecture

```text
                 Enterprise Documents
                         |
                         v
                  PDF Document Loading
                         |
                         v
                    Text Chunking
                         |
                         v
                  Embedding Generation
                         |
                         v
                   Delta Lake Table
                         |
                         v
                  Databricks Vector Search
                         |
                         v
User Question ---> Query Embedding
                         |
                         v
                   Similarity Search
                         |
                         v
                  Retrieved Context
                         |
              +----------+----------+
              |                     |
              v                     v
       Short-Term Memory     Long-Term Memory
              |                     |
              +----------+----------+
                         |
                         v
                   Prompt Template
                         |
                         v
                    Databricks LLM
                         |
                         v
                 Generated Answer
                         |
                         v
                 Source Citations
                         |
                         v
                  Final Response
```

## Key Features

### 1. Document Processing
- Load enterprise PDF documents.
- Extract text and metadata.
- Split documents into smaller chunks.
- Maintain source file and page number information.

### 2. Embedding Generation
- Generate vector embeddings using Databricks Foundation Models.
- Use `databricks-gte-large-en`.
- Store embeddings with document chunks.

### 3. Vector Search
- Store document chunks in Delta Lake.
- Create a Databricks AI Search / Vector Search index.
- Retrieve relevant chunks using semantic similarity search.

### 4. Retrieval-Augmented Generation (RAG)
- Retrieve relevant document context.
- Build prompts using retrieved information.
- Generate grounded responses using a Databricks-hosted LLM.
- Avoid answering questions when information is unavailable in the documents.

### 5. Source Citations
- Return source document names.
- Include relevant page numbers.
- Maintain citation metadata separately from LLM-generated answers.

### 6. Short-Term Memory (STM)
- Maintain conversation history using LangChain message history.
- Support contextual follow-up questions.
- Separate conversations using session IDs.

### 7. Long-Term Memory (LTM)
- Store persistent user memories in Delta Lake.
- Retrieve relevant user information during conversations.
- Support memory inspection, updating, and deactivation.

### 8. Guardrails
- Validate user inputs.
- Reject empty or excessively long questions.
- Add prompt instructions against prompt injection.
- Restrict responses to relevant enterprise information.

### 9. MLflow Tracing
- Track RAG execution.
- Monitor retrieval and LLM operations.
- Capture execution traces, inputs, outputs, and latency.
- Organize traces using user and session metadata.

### 10. Model Deployment
- Log the custom Python model using MLflow.
- Register the model in Unity Catalog.
- Deploy the registered model using Databricks Model Serving.
- Test predictions through the serving endpoint.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | Databricks |
| Programming Language | Python |
| Data Storage | Delta Lake |
| Document Processing | LangChain, PyPDF |
| Text Chunking | RecursiveCharacterTextSplitter |
| Embeddings | Databricks GTE Large |
| Vector Database | Databricks AI Search / Vector Search |
| LLM | Meta Llama 3.1 8B Instruct |
| RAG Framework | LangChain |
| Memory | STM and LTM |
| Experiment Tracking | MLflow |
| Model Registry | Unity Catalog |
| Model Deployment | Databricks Model Serving |

## Project Structure

```text
Enterprise-AI-Knowledge-Assistant/
│
├── 01_document_loading
│   ├── PDF Loading
│   ├── Text Extraction
│   ├── Chunking
│   ├── Embedding Generation
│   ├── Delta Table Creation
│   └── Vector Search Index
│
├── 02_rag_chain
│   ├── LLM Configuration
│   ├── Prompt Templates
│   ├── RAG Pipeline
│   ├── Source Citations
│   ├── Short-Term Memory
│   ├── Long-Term Memory
│   └── Guardrails
│
└── Enterprise RAG Serving Model
    ├── Model Logging
    ├── Unity Catalog Registration
    └── Model Serving Endpoint
```

## Setup and Execution

### Prerequisites

- Databricks Workspace with Free Edition or supported Databricks environment.
- Python.
- Access to Databricks Foundation Model APIs.
- Access to Databricks Vector Search.
- Unity Catalog permissions.

### Step 1: Prepare Documents

Upload enterprise PDF documents into the Databricks Volume:

```text
/Volumes/genai_catalog/knowledge_assistant/documents/
```

### Step 2: Document Processing

Run the `01_document_loading` notebook to:

1. Load PDF documents.
2. Extract text.
3. Generate chunks.
4. Create embeddings.
5. Store chunks and embeddings in Delta Lake.
6. Create and query the Vector Search index.

### Step 3: Build the RAG Pipeline

Run the `02_rag_chain` notebook to:

1. Configure the Databricks LLM.
2. Create prompt templates.
3. Build the retrieval chain.
4. Add source citations.
5. Implement STM and LTM.
6. Add basic guardrails.

### Step 4: Enable MLflow Tracing

Enable MLflow tracing to monitor the assistant's execution and inspect RAG operations.

### Step 5: Register and Deploy the Model

1. Log the custom model using MLflow.
2. Register it in Unity Catalog.
3. Create a Databricks Model Serving endpoint.
4. Send test questions to validate predictions.

## Example Questions

Users can ask questions such as:

- How many annual leaves do employees get?
- What is the company's work-from-home policy?
- How can I reset my company password?
- What should I do if my laptop stops working?
- Can you explain the leave policy mentioned earlier?

## Learning Outcomes

This project demonstrates practical implementation of:

- Retrieval-Augmented Generation (RAG).
- Semantic search and vector embeddings.
- Databricks Foundation Model APIs.
- LangChain chains and prompt templates.
- Short-Term and Long-Term Memory.
- Enterprise document retrieval.
- MLflow tracing and model lifecycle management.
- Unity Catalog model registration.
- Databricks Model Serving.

## Future Enhancements

- Build an interactive chatbot UI using Databricks Apps.
- Add document upload functionality.
- Implement user authentication and access control.
- Add automated RAG evaluation.
- Support additional document formats.
- Improve retrieval using hybrid search and reranking.

## Conclusion

The Enterprise AI Knowledge Assistant demonstrates how Databricks can be used to build and deploy an end-to-end enterprise GenAI application.

By combining RAG, Vector Search, conversational memory, MLflow, Unity Catalog, and Model Serving, this project provides a foundation for building intelligent enterprise knowledge management solutions.