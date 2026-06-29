 Maritime Knowledge Assistant

A document intelligence system that enables users to search and interact with maritime knowledge through natural language. The application indexes maritime documents into a vector database and retrieves the most relevant information before generating responses using a locally hosted language model.

The project was built to improve access to technical documentation and reduce the time required to locate information across large collections of maritime resources.

---

 Overview

The application follows a Retrieval-Augmented Generation (RAG) pipeline:

- Import maritime documents
- Process and split documents into searchable chunks
- Generate embeddings for each chunk
- Store embeddings in a vector database
- Retrieve relevant context for user queries
- Generate responses using a local language model

---

 Features

- Document ingestion from PDF files
- Semantic document search
- Context-aware question answering
- Local inference using Ollama
- Vector search with ChromaDB
- Interactive web interface
- Modular architecture for adding new document collections

---

 Technology Stack

| Component | Technology |
|-----------|------------|
| Programming Language | Python |
| Framework | LangChain |
| Language Model | Ollama |
| Vector Database | ChromaDB |
| Embeddings | Sentence Transformers |
| Frontend | HTML, CSS, JavaScript |
| Deployment | Docker |

---

 Architecture

```
PDF Documents
      │
      ▼
Document Processing
      │
      ▼
Text Chunking
      │
      ▼
Embedding Generation
      │
      ▼
ChromaDB
      │
      ▼
Retriever
      │
      ▼
Language Model (Ollama)
      │
      ▼
Generated Response
```

---

 Project Structure

```
project_k/
│
├── data/
├── chroma_db/
├── models/
├── uploads/
├── static/
├── templates/
├── app.py
├── requirements.txt
├── Dockerfile
└── README.md
```

---

 Installation

Clone the repository

```bash
git clone https://github.com/Knapsock/project_k.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Start Ollama

```bash
ollama serve
```

Download the required model

```bash
ollama pull llama3.2
```

Run the application

```bash
python app.py
```

---

 Workflow

1. Upload maritime documents.
2. Documents are processed and converted into embeddings.
3. Embeddings are stored in ChromaDB.
4. User submits a natural language query.
5. The retrieval module identifies the most relevant document sections.
6. The language model generates a response using the retrieved context.

---

 Applications

- Maritime education
- Technical documentation search
- Port and shipping operations
- Training and learning platforms
- Knowledge management systems

---

 Future Improvements

- Support additional document formats
- OCR for scanned PDFs
- Multi-language document retrieval
- User authentication
- Conversation history
- Cloud deployment

---

## Author

**Giriesh Krishna L**
