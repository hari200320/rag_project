# RAG App

A local Retrieval-Augmented Generation (RAG) application that lets you chat with your PDF documents using Ollama for both embeddings and LLM inference.

## Architecture

```
PDF Documents → Load & Chunk → Embed (Ollama) → ChromaDB → Retrieve → LLM (Ollama) → Answer + Sources
```

## Prerequisites

- [Ollama](https://ollama.ai/) installed and running
- Python 3.10+

## Setup

1. **Clone the repo**

2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   source .venv/bin/activate  # Linux/Mac
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` if needed (defaults work with a local Ollama instance).

5. **Pull Ollama models**
   ```bash
   ollama pull llama3.2:3b
   ollama pull nomic-embed-text
   ```

6. **Add PDFs**
   Place your PDF files in the `data/` directory.

7. **Run the app**
   ```bash
   streamlit run src/app.py
   ```

## Usage

1. Open the app in your browser (default: `http://localhost:8501`)
2. Click **"(Re)index documents"** in the sidebar to load and index PDFs
3. Ask questions about your documents in the chat input

## Project Structure

```
rag-app/
├── data/               # Place PDFs here
├── chroma_db/          # Vector store (auto-generated, gitignored)
├── src/
│   ├── app.py          # Streamlit UI
│   ├── ingest.py       # PDF loading & chunking
│   ├── rag.py          # RAG chain & LLM interaction
│   ├── vector_store.py # ChromaDB operations
│   └── logger.py       # Colored logging setup
├── evaluation/         # Evaluation scripts
├── .env.example        # Environment template
├── .gitignore
└── requirements.txt
```

## Configuration

| Variable           | Default                   | Description            |
|--------------------|---------------------------|------------------------|
| `OLLAMA_BASE_URL`  | `http://localhost:11434`  | Ollama server URL      |
| `LLM_MODEL`        | `llama3.2:3b`             | LLM model name         |
| `EMBEDDING_MODEL`  | `nomic-embed-text`        | Embedding model name   |

## Tech Stack

- **Streamlit** – Web UI
- **LangChain** – RAG orchestration
- **ChromaDB** – Vector database
- **Ollama** – Local LLM & embeddings
- **PyPDF** – PDF parsing
