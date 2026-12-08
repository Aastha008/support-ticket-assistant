# Support Ticket Assistant

[![Python Version](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![LangChain](https://img.shields.io/badge/LangChain-0.1.0%2B-1C3C3C.svg)](https://www.langchain.com/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-0.4.22%2B-red.svg)](https://www.trychroma.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

A high-performance, RAG-powered microservice designed to streamline customer support operations. The Support Ticket Assistant automatically ingests support tickets, extracts structured metadata (priority, category, sentiment), queries internal documentation stored in a vector database, and generates accurate, citation-backed draft responses for support engineers.

---

## Problem Statement & Target Audience

### The Problem
Customer support teams spend up to 40% of their day searching through fragmented knowledge bases, API documentation, and past incident logs to resolve repetitive technical inquiries. This leads to:
* **High First Response Time (FRT)** and extended Time to Resolution (TTR).
* **Inconsistent Answer Quality** across support tier levels.
* **Engineer Fatigue** from manual triage, tagging, and context switching.

### Target Audience
* **Enterprise Support Teams**: Looking to accelerate ticket resolution while keeping a human in the loop.
* **SaaS Operations**: Seeking automated incoming ticket triage, sentiment monitoring, and priority classification.
* **DevOps & Technical Support Lead**: Requiring strict schema validation and deterministic metadata extraction for internal ticket routing systems (e.g., Jira, Zendesk, ServiceNow).

---

## Key Features

* **Knowledge Ingestion & Vector Pipeline**: Indexes product documentation, API references, and knowledge base articles into ChromaDB using optimized text chunking strategies.
* **Context-Aware RAG Response Generator**: Combines user ticket text with semantically relevant doc snippets to produce accurate, context-rich response drafts complete with inline source citations.
* **Structured Metadata Extraction**: Leverages Pydantic and OpenAI structured outputs to extract critical metadata (Priority Level, Issue Category, and Sentiment Score) on every incoming ticket.
* **FastAPI REST Interfaces & Workflows**: Provides production-ready endpoints for document ingestion, real-time ticket analysis, human-in-the-loop draft approvals, and vector store re-indexing.

---

## Architecture & System Design

```text
               +-------------------------------------------------------+
               |                 Incoming Support Ticket               |
               +---------------------------+---------------------------+
                                           |
                                           v
               +-------------------------------------------------------+
               |                  FastAPI REST Layer                   |
               |                     (src/api.py)                      |
               +---------------------------+---------------------------+
                                           |
                                           v
               +-------------------------------------------------------+
               |                   Core Orchestration                  |
               |                     (src/core.py)                     |
               +-------------+---------------------------+-------------+
                             |                           |
                             v                           v
              +------------------------------+ +-------------------+
              |      ChromaDB Vector Store   | |  OpenAI LLM Engine|
              |  (Retrieval & Semantic Search) | |(Structured Schema|
              +--------------+---------------+ |    & Drafting)    |
                             |                 +---------+---------+
                             +-------------+-------------+
                                           |
                                           v
               +-------------------------------------------------------+
               |             Pydantic Schema Validation                |
               |                    (src/models.py)                    |
               |  - Ticket Metadata (Priority, Category, Sentiment)    |
               |  - Generated Draft Response with Citations            |
               +---------------------------+---------------------------+
                                           |
                                           v
               +-------------------------------------------------------+
               |              Structured JSON API Response              |
               +-------------------------------------------------------+
```

### Module Breakdown

| Module | Purpose |
| :--- | :--- |
| **`src/models.py`** | Defines domain entities using Pydantic models: `TicketInput`, `TicketAnalysisResult`, `DocumentChunk`, `DraftApprovalRequest`, and Enums for `Priority`, `Category`, and `Sentiment`. |
| **`src/core.py`** | Implements vector database interactions via ChromaDB, document chunking algorithms, and LangChain RAG pipelines for retrieval and structured generation. |
| **`src/api.py`** | Exposes REST endpoints for document ingestion, ticket processing, draft approval workflows, index refreshes, and system readiness. |
| **`src/main.py`** | Entrypoint initializing the FastAPI app, registering CORS middleware, managing lifecycle hooks, and running Uvicorn. |

---

## Technology Stack

* **Language**: Python 3.10+
* **Framework**: FastAPI, Uvicorn
* **Orchestration**: LangChain, LangGraph
* **Vector Database**: ChromaDB
* **Data Validation**: Pydantic v2
* **AI Engine**: OpenAI API (GPT-4o / Text-Embedding-3)
* **Testing**: Pytest, HTTPX

---

## Installation & Setup

### Prerequisites
* Python 3.10 or higher
* Git

### Step-by-Step Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-org/support-ticket-assistant.git
   cd support-ticket-assistant
   ```

2. **Create and Activate a Virtual Environment**:
   ```bash
   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate

   # On Windows
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. **Install Dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## Environment Variables Configuration

Create a `.env` file in the root directory by copying `.env.example`:

```bash
cp .env.example .env
```

Set the following parameters in your `.env` file:

```ini
# OpenAI Credentials
OPENAI_API_KEY=sk-proj-your-openai-api-key-here

# Vector Store Configuration
CHROMA_PERSIST_DIR=./data/chroma_db
COLLECTION_NAME=support_docs

# Model Settings
LLM_MODEL=gpt-4o
EMBEDDING_MODEL=text-embedding-3-small

# Microservice Settings
HOST=0.0.0.0
PORT=8000
LOG_LEVEL=info
```

---

## Usage

### 1. Running the Server

Start the microservice using Uvicorn:

```bash
python -m src.main
```

Or via direct Uvicorn command:
```bash
uvicorn src.main:app --host 0.0.0.0 --port 8000 --reload
```

The interactive OpenAPI documentation will be available at:
* Swagger UI: `http://localhost:8000/docs`
* ReDoc: `http://localhost:8000/redoc`

---

### 2. API Endpoints Overview

#### Health Check
`GET /api/v1/health`
Returns system status and vector database stats.

```bash
curl -X GET "http://localhost:8000/api/v1/health"
```

#### Document Ingestion
`POST /api/v1/ingest`
Ingests documentation chunks into ChromaDB for semantic retrieval.

```bash
curl -X POST "http://localhost:8000/api/v1/ingest" \
  -H "Content-Type: application/json" \
  -d '{
    "documents": [
      {
        "content": "To reset your API key, navigate to Settings > Security > API Keys and click Generate New Key.",
        "source": "kb_article_402.md",
        "category": "Authentication"
      }
    ]
  }'
```

#### Ticket Analysis & Draft Generation
`POST /api/v1/tickets/analyze`
Analyzes ticket content, assigns priority/category/sentiment, and builds a response draft with source citations.

```bash
curl -X POST "http://localhost:8000/api/v1/tickets/analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "ticket_id": "TCK-8921",
    "customer_id": "CUST-104",
    "subject": "Lost access to API after key rotation",
    "body": "Hi team, I generated a new API key following your guide but my production requests are returning 401 Unauthorized errors. Please help immediately!"
  }'
```

**Example Response**:
```json
{
  "ticket_id": "TCK-8921",
  "metadata": {
    "priority": "HIGH",
    "category": "Authentication",
    "sentiment": "NEGATIVE",
    "confidence_score": 0.94
  },
  "draft_response": "Hello,\n\nIt appears your application might still be sending the old key headers. Please ensure that environment variables are refreshed across your services after generating a new key in Settings > Security > API Keys.\n\nBest regards,\nSupport Team",
  "citations": [
    {
      "source": "kb_article_402.md",
      "snippet": "To reset your API key, navigate to Settings > Security > API Keys..."
    }
  ]
}
```

#### Ticket Approval Workflow
`POST /api/v1/tickets/approve`
Records human engineer approval or edits for a draft response.

```bash
curl -X POST "http://localhost:8000/api/v1/tickets/approve" \
  -H "Content-Type: application/json" \
  -d '{
    "ticket_id": "TCK-8921",
    "approved": true,
    "final_response": "Hello, It appears your application might still be sending the old key headers...",
    "engineer_id": "ENG-42"
  }'
```

#### Vector Index Re-index
`POST /api/v1/reindex`
Forces a complete reload and re-indexing of persistent vector storage.

```bash
curl -X POST "http://localhost:8000/api/v1/reindex"
```

---

## Automated Testing

The suite uses `pytest` and `httpx` to run asynchronous unit and integration tests against core components and API routes.

Execute all tests:
```bash
pytest
```

Run tests with verbose output:
```bash
pytest -v
```

Run specific test files:
```bash
pytest tests/test_core.py
pytest tests/test_api.py
```

Run test coverage report:
```bash
pytest --cov=src tests/
```

---

## Project Structure

```text
support-ticket-assistant/
│
├── .env.example          # Sample environment variable template
├── .gitignore             # Standard Python ignore rules
├── requirements.txt       # Production dependencies
│
├── src/                   # Application source package
│   ├── __init__.py        # Package initialization
│   ├── models.py          # Pydantic schemas and Enum definitions
│   ├── core.py            # ChromaDB, LangChain, and RAG logic
│   ├── api.py             # FastAPI routing and endpoint definitions
│   └── main.py            # App creation, CORS, and launch entrypoint
│
└── tests/                 # Automated test suite
    ├── __init__.py        # Test package marker
    ├── test_core.py       # Core RAG and embedding tests
    └── test_api.py        # REST API endpoint integration tests
```

---

## Roadmap / Future Enhancements

* [ ] **Multi-Language Support**: Automatic translation of ticket responses for international support teams.
* [ ] **Zendesk & Jira Integration**: Native webhooks for real-time synchronization with external ticketing software.
* [ ] **Agentic Feedback Loops (LangGraph)**: Dynamic agent routing that queries live external endpoints (e.g., system status pages) when standard knowledge base articles lack context.
* [ ] **Fine-Tuned Classifier**: Fine-tuning lightweight local models (e.g., Llama 3) for offline sentiment and priority tagging to lower API latency.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.