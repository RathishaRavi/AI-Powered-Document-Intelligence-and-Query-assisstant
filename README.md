# DocuMind – Document Intelligence Assistant

An AI-powered document intelligence application that allows users to upload PDF documents and ask questions using natural language. DocuMind uses Retrieval-Augmented Generation (RAG) to retrieve relevant information and generate context-aware answers with document references.

## Features

- **PDF Upload:** Upload PDF documents through a simple web interface.
- **Document Processing:** Extract and split PDF content into manageable chunks.
- **Semantic Search:** Retrieve relevant document content using vector embeddings.
- **AI-Powered Question Answering:** Ask questions about uploaded documents using Google Gemini.
- **Source Citations:** View document references and page numbers supporting generated answers.
- **Document Search Scope:** Search across all uploaded documents or select a specific document.
- **Vector Storage:** Use FAISS for efficient similarity search.
- **Database Integration:** Connect to MongoDB for application data.

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Language Model | Google Gemini |
| Embeddings | Gemini Embedding |
| Vector Search | FAISS |
| Database | MongoDB |
| API Server | Uvicorn |
| Document Format | PDF |

## Project Structure

```text
document-intelligence/
│
├── backend/
│   └── app/
│
├── frontend/
│   ├── app.js
│   ├── index.html
│   └── style.css
│
├── uploads/
├── faiss_index/
│
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

*Note: Generated folders such as `uploads/` and `faiss_index/` may be created automatically when the application runs.*

## Prerequisites

Before running the application, install:

- Python 3.11 or later
- MongoDB (local installation or MongoDB Atlas account)
- Git
- Google Gemini API key

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/document-intelligence.git
cd document-intelligence
```

### 2. Create a virtual environment

**Windows:**

```powershell
python -m venv venv
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file using the example configuration:

```powershell
Copy-Item .env.example .env
```

Open `.env` and configure your credentials:

```env
GOOGLE_API_KEY=your-gemini-api-key
GEMINI_CHAT_MODEL=gemini-3.5-flash-lite
GEMINI_EMBEDDING_MODEL=models/gemini-embedding-001

MONGODB_URI=mongodb://localhost:27017
MONGODB_DB=document_intelligence

UPLOAD_DIR=uploads
FAISS_DIR=faiss_index
FRONTEND_DIR=frontend

CHUNK_SIZE=800
CHUNK_OVERLAP=120
TOP_K=4
MAX_UPLOAD_MB=25

CORS_ORIGINS=*
```

Get your Gemini API key from [Google AI Studio](https://aistudio.google.com/app
