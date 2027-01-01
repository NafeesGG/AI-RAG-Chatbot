# AI Document Assistant (RAG) — Test Summary

**Date:** 2026-12-30  
**n8n Version:** 2.50.17 (`n8nio/n8n:2`, port `5678`)  
**Qdrant Version / Port:** `qdrant/qdrant`, port `6333` (connected via Docker network `rag-network`)  
**Status:** Both workflows tested successfully and kept **unpublished / inactive** (`active: false`).

---

## 1. Workflows & Node Architecture

### Workflow 1: `RAG Document Ingestion`
- **Workflow ID:** `V8sdThQN4nSi9rMo`
- **Exported File:** `workflows/rag_document_ingestion.json`
- **Node Architecture:**
  1. **Upload PDF Form** (`n8n-nodes-base.formTrigger` v2.8) — Accepts `.pdf` file uploads via browser form (`fieldName: "data"`).
  2. **Extract PDF Text** (`n8n-nodes-base.extractFromFile` v1.2, `operation: "pdf"`) — Extracts text from the uploaded binary PDF (`binaryPropertyName: "data"`).
  3. **Recursive Character Text Splitter** (`@n8n/n8n-nodes-langchain.textSplitterRecursiveCharacterTextSplitter` v1) — Splits text into chunks (`chunkSize: 1000`, `chunkOverlap: 200`).
  4. **Default Data Loader** (`@n8n/n8n-nodes-langchain.documentDefaultDataLoader` v1.1) — Loads `$json.text`, applies the text splitter, and attaches `source` filename metadata.
  5. **Embeddings Google Gemini** (`@n8n/n8n-nodes-langchain.embeddingsGoogleGemini` v1) — Generates 3072-dimensional embeddings using `models/gemini-embedding-001` (credential: `Google Gemini(PaLM) Api account`, ID `NZkRmbV5PDq4Bc4n`).
  6. **Store Chunks in Qdrant** (`@n8n/n8n-nodes-langchain.vectorStoreQdrant` v1.4, `mode: "insert"`) — Upserts chunks and vectors into Qdrant collection `rag_documents` (credential: `Qdrant account`, ID `ZfD4Cwp3Rl8V13dz`).

### Workflow 2: `RAG Question-Answering`
- **Workflow ID:** `7e9xDTaMEnOnKIHZ`
- **Exported File:** `workflows/rag_question_answering.json`
- **Node Architecture:**
  1. **When Chat Message Received** (`@n8n/n8n-nodes-langchain.chatTrigger` v1.5) — Provides the n8n chat interface (`responseMode: "lastNode"`).
  2. **RAG AI Assistant** (`@n8n/n8n-nodes-langchain.agent` v3.1) — Orchestrates retrieval and answering, instructed to answer only from retrieved PDF chunks and state `"This information is not found in the uploaded document."` when unavailable.
  3. **Google Gemini Chat Model** (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini` v1.2) — `models/gemini-3-flash-preview` (`temperature: 0.2`, credential: `Google Gemini(PaLM) Api account`, ID `NZkRmbV5PDq4Bc4n`).
  4. **Simple Memory** (`@n8n/n8n-nodes-langchain.memoryBufferWindow` v1.4) — Retains recent conversation turns (`sessionIdType: "fromInput"`, `contextWindowLength: 5`) for follow-up questions.
  5. **Search Knowledge Base** (`@n8n/n8n-nodes-langchain.vectorStoreQdrant` v1.4, `mode: "retrieve-as-tool"`) — Queries `rag_documents` (`topK: 4`, `includeDocumentMetadata: true`, credential: `Qdrant account`, ID `ZfD4Cwp3Rl8V13dz`).
  6. **Embeddings Google Gemini** (`@n8n/n8n-nodes-langchain.embeddingsGoogleGemini` v1) — Embeds search queries with `models/gemini-embedding-001` (matching Workflow 1).

---

## 2. Successful Test Executions

| Workflow | Execution ID | Mode | Status | Timestamp (UTC) |
|---|---|---|---|---|
| `RAG Document Ingestion` (`V8sdThQN4nSi9rMo`) | `14` | `manual` | `success` | `2026-12-30T14:17:51Z` |
| `RAG Question-Answering` (`7e9xDTaMEnOnKIHZ`) | `15` | `manual` | `success` | `2026-12-30T14:34:31Z` |
| `RAG Question-Answering` (`7e9xDTaMEnOnKIHZ`) | `16` | `manual` | `success` | `2026-12-30T14:36:29Z` |
| `RAG Question-Answering` (`7e9xDTaMEnOnKIHZ`) | `17` | `manual` | `success` | `2026-12-30T14:38:31Z` |

---

## 3. Qdrant Collection Details (`rag_documents`)

- **Status:** `green` (`optimizer_status: ok`)
- **Points Stored:** `5` (from `sample_business_knowledge_base.pdf`)
- **Vector Size:** `3072`
- **Distance Metric:** `Cosine` (`datatype: float32`)
- **Indexed Vectors Count:** `0` (expected when `points_count` is below `indexing_threshold: 10000`)

---

## 4. Known Limitations

1. **Unpublished / Inactive State:** Neither workflow is published (`active: false`). The Form Trigger test URL only works while the n8n editor test listener is active, and the Chat Trigger works via the editor's **Open chat** panel until published.
2. **In-Memory Conversation History:** `Simple Memory` stores chat history in n8n's memory per `sessionId` and is not persisted to an external database across container restarts.
3. **Host Folder Mounting:** Only `D:\n8n` is mounted into the `n8n` container (`/home/node/.n8n`). `C:\Users\Nafees Ahamed\Documents\AI-RAG-Chatbot\documents` is not mounted, which is why PDFs are uploaded through the Form Trigger.
4. **Qdrant Client/Server Version Notice:** n8n logs note a minor version difference between the Qdrant client (`1.19.0`) and Qdrant server (`1.21.0`), though vector insertion and retrieval succeeded without error.
5. **Security:** Exported workflow JSON files contain only n8n credential references (`id` and `name`), with no API keys or secrets.
