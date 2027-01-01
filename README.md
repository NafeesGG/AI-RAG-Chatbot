# AI Document Assistant (RAG Chatbot)

A beginner-friendly **Retrieval-Augmented Generation (RAG)** AI Document Assistant built with **n8n**, **Docker**, **Google Gemini**, and **Qdrant**. Upload any PDF knowledge base through a web form, store its semantic embeddings in Qdrant, and ask questions in a chat interface with grounded answers.

---

## Problem Statement

Large Language Models (LLMs) do not have access to private business documents, product catalogs, or internal policies, and pasting entire PDFs into every prompt is slow and limited by context windows.

This project solves that by:
1. **Indexing** PDF documents into searchable vector chunks stored locally in Qdrant.
2. **Retrieving** only the most relevant chunks for each user question.
3. **Generating** accurate, grounded answers with Google Gemini—and explicitly stating when information is not found in the uploaded document.

---

## Project Architecture

The system runs locally in Docker (`n8n` + `qdrant` connected on `rag-network`) and is split into two workflows:

```text
Workflow 1: RAG Document Ingestion
[Upload PDF Form (Form Trigger)]
   │
   ▼
[Extract PDF Text (Extract from File)]
   │
   ▼
[Store Chunks in Qdrant (insert)] ◀── [Default Data Loader] ◀── [Recursive Character Text Splitter]
   ▲                                         (metadata: source)      (chunkSize: 1000, overlap: 200)
   │
[Embeddings Google Gemini (gemini-embedding-001, 3072-dim)]


Workflow 2: RAG Question-Answering
[When Chat Message Received (Chat Trigger)]
   │
   ▼
[RAG AI Assistant (AI Agent)]
   ├── Model:  [Google Gemini Chat Model (gemini-3-flash-preview)]
   ├── Memory: [Simple Memory (last 5 interactions)]
   └── Tool:   [Search Knowledge Base (Qdrant retrieve-as-tool, topK: 4)]
                  └── Embedding: [Embeddings Google Gemini (gemini-embedding-001)]
```

---

## Workflow 1: RAG Document Ingestion

File: `workflows/rag_document_ingestion.json`

1. **Upload PDF Form (`n8n-nodes-base.formTrigger`)** — Renders a browser upload form accepting `.pdf` files under binary field `data`.
2. **Extract PDF Text (`n8n-nodes-base.extractFromFile`)** — Extracts text from the uploaded PDF binary (`operation: "pdf"`, `joinPages: true`).
3. **Recursive Character Text Splitter** — Splits extracted text into overlapping chunks (`chunkSize: 1000`, `chunkOverlap: 200`) to preserve context across boundaries.
4. **Default Data Loader** — Wraps the extracted text (`$json.text`) and attaches `source` filename metadata.
5. **Embeddings Google Gemini (`models/gemini-embedding-001`)** — Converts each chunk into a `3072`-dimensional vector.
6. **Store Chunks in Qdrant (`mode: "insert"`)** — Stores text payloads, metadata, and vectors in the Qdrant collection `rag_documents`.

---

## Workflow 2: RAG Question-Answering

File: `workflows/rag_question_answering.json`

1. **When Chat Message Received (`Chat Trigger`)** — Provides a built-in chat interface (`responseMode: "lastNode"`).
2. **RAG AI Assistant (`AI Agent`)** — Instructed via system prompt to always search the knowledge base before answering, rely only on retrieved PDF chunks, and reply `"This information is not found in the uploaded document."` if unavailable.
3. **Google Gemini Chat Model (`models/gemini-3-flash-preview`)** — Generates concise, factual answers (`temperature: 0.2`).
4. **Simple Memory (`Simple Memory`)** — Keeps the last 5 interactions per `sessionId` for follow-up questions.
5. **Search Knowledge Base (`Qdrant Vector Store`, `retrieve-as-tool`)** — Searches `rag_documents` (`topK: 4`) and returns matching chunks with metadata.
6. **Embeddings Google Gemini (`models/gemini-embedding-001`)** — Embeds the search query using the exact same model as Workflow 1.

---

## Technologies Used

* **Workflow Automation:** n8n (`2.50.17`, `n8nio/n8n:2`)
* **Vector Database:** Qdrant (`qdrant/qdrant`, collection `rag_documents`, `3072` dimensions, `Cosine` distance)
* **LLM & Embeddings:** Google Gemini (`models/gemini-embedding-001` & `models/gemini-3-flash-preview`)
* **Containerization:** Docker Desktop (custom bridge network `rag-network`)
* **Sample Data:** `documents/sample_business_knowledge_base.pdf`

---

## Installation and Setup

### 1. Start Docker Network, Qdrant, and n8n
```bash
docker network create rag-network

docker run -d --name qdrant --network rag-network -p 6333:6333 -p 6334:6334 qdrant/qdrant

docker run -d --name n8n --network rag-network -p 5678:5678 -v D:\n8n:/home/node/.n8n n8nio/n8n:2
```

### 2. Create the Qdrant Collection (`rag_documents`)
```bash
curl -X PUT "http://localhost:6333/collections/rag_documents" \
  -H "Content-Type: application/json" \
  -d '{
    "vectors": {
      "size": 3072,
      "distance": "Cosine"
    }
  }'
```

### 3. Configure Credentials in n8n (`http://localhost:5678`)
1. **Google Gemini (PaLM) API:** Add your Gemini API key under **Credentials → Add Credential → Google Gemini(PaLM) Api**.
2. **Qdrant API:** Add a **Qdrant API** credential with **Qdrant URL** set to `http://qdrant:6333` (Docker service name on `rag-network`, not `localhost`) and leave the API Key blank for local Qdrant.

### 4. Import Workflows
1. In n8n, open **Workflows → Import from File** and import:
   * `workflows/rag_document_ingestion.json`
   * `workflows/rag_question_answering.json`
2. Open each imported workflow and verify that the Gemini and Qdrant nodes point to your newly created credentials.

---

## How to Test the Chatbot

1. **Ingest the Sample PDF:**
   * Open **RAG Document Ingestion** in n8n and click **Execute workflow** (or publish the workflow to use the production form URL).
   * Upload `documents/sample_business_knowledge_base.pdf` and submit.
   * Verify points in Qdrant at `http://localhost:6333/collections/rag_documents` (`points_count` should be `5`).
2. **Ask Questions:**
   * Open **RAG Question-Answering** in n8n and click **Open chat**.
   * Try in-scope questions (e.g., *"What is the return policy?"*, *"How much does the Wireless Mouse cost?"*), follow-up questions, and an out-of-scope question (e.g., *"What is the weather in Tokyo?"*) to verify grounded responses.

---

## Project Limitations

* **In-Memory Chat History:** `Simple Memory` stores conversation history in n8n's memory per session and does not persist across n8n container restarts.
* **Inactive by Default:** Exported workflows are inactive (`active: false`). Form Trigger test URLs only listen while the editor is actively waiting for a test event unless you publish the workflow.
* **Unmounted Local Documents Folder:** Only `D:\n8n` is mounted into the n8n container (`/home/node/.n8n`), so PDFs are ingested via browser Form Trigger upload rather than reading directly from the host's `documents/` folder.
* **Qdrant HNSW Indexing Threshold:** Small collections (`< 10,000` points) show `indexed_vectors_count: 0` in Qdrant, which is normal behavior as Qdrant searches small collections directly.
