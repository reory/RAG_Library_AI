# 🏡 Rag_Library_AI

![Last Commit](https://img.shields.io/github/last-commit/reory/rag_library_ai?cacheSeconds=60)
![Repo Size](https://img.shields.io/github/repo-size/reory/rag_library_ai?cacheSeconds=60)
![License](https://img.shields.io/badge/License-MIT-green)

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-3F4F75?style=for-the-badge)

This project is a Retrieval-Augmented Generation (RAG) application designed to act as an intelligent librarian. By indexing technical Python books, it allows users to ask complex questions and receive answers grounded in the specific text of those books, complete with context.

---

## 🌐 Live Demo

Try the live Hugging Face deployment:

👉 [Launch RAG Library AI](https://reory-rag-library-ai.hf.space/)

---

## 📑 Table of Contents

| Section | Link |
|----------|----------|
| Why This Project Exists | [The problem and solution.](#-why-this-project-exists) |
| Architectural Diagram | [Project overview.](#️-architectural-diagram) |
| Screenshots | [Application walkthrough.](#-screenshots) |
| Key Features | [Main functionality and architecture.](#-features) |
| Project Structure | [Repository organisation.](#-project-structure) |
| Getting Started | [Installation and configuration.](#-getting-started) |
| Usage | [Running the web and CLI interface.](#-usage) |
| Testing | [Pytest Suite.](#-pytest) |
| Hallucination Guardrail | [Semantic Verification.](#️-how-the-hallucination-guardrail-works) |
| Roadmap Features | [Future Improvements.](#️-roadmap-features) |

---

## 🎯 Why This Project Exists

Many RAG systems can retrieve relevant documents but still produce incorrect, misleading, or hallucinated responses.

This project explores how retrieval systems can be combined with lightweight semantic verification techniques to improve answer reliability.

The goal was not simply to build another RAG assistant, but to investigate methods for detecting and reducing hallucinations using local embeddings and mathematical similarity checks.

---

## 🏗️ Architectural Diagram

Documents are chunked, embedded, indexed in ChromaDB, retrieved on demand, and verified by a semantic guardrail before responses are returned to the user.

```plaintext
PDF Books
    ↓
fast_chunker (Rust)
    ↓
Embeddings
    ↓
ChromaDB
    ↓
Retriever
    ↓
Gemini
    ↓
Guardrail Audit
    ↓
User Response
```

---

## 📸 Screenshots

UI of the Rag Library Dashboard

### Screenshot 1

**Interactive RAG Search Experience**
A simple web interface that enables users to query a Python-focused knowledge base using natural language.
![Dashboard 1](screenshots/dashboard1.png)

### Screenshot 2

**Context-Grounded AI Responses**
Answers are generated from retrieved document chunks, helping reduce hallucinations and improve response accuracy.
![Dashboard 2](screenshots/dashboard2.png)

### Screenshot 3

**Context-Aware Guardrails**
When relevant source material is unavailable, the system responds with "The answer isn't in the context" instead of generating unsupported information.
![Dashboard 3](screenshots/dashboard3.png)

---

## 🚀 Key Features

- Dual Interfaces: Interaction via a clean Streamlit Web Dashboard `(app.py)` or a lightweight CLI Tool `(query.py)`.

- Rust-Powered Performance: Document ingestion uses a custom high-speed text splitting package `(fast_chunker)` built with `Rust` and exposed to `Python` using `PyO3`.

- Semantic Guardrails: Every response undergoes a real-time Groundedness Audit using local embeddings (all-MiniLM-L6-v2) and Cosine Similarity to evaluate if the AI's response is mathematically justified by the source texts.

- Deterministic Safety Fallbacks: Completely blocks hallucinated library syntax or jumbled text blocks, gracefully bypassing checks only when the AI correctly identifies a lack of context.

- Multiple Interfaces: Query the knowledge base through either the Streamlit web dashboard or the lightweight command-line interface.

---

## 📁 Project Structure

The project architecture is structured for scalability, featuring isolated scanning, processing, and documentation assembly engines.

```plaintext
rag-technical-app/
├── fast_chunker/          # Custom Rust text splitting module
│   ├── src/
│   │   └── lib.rs         # PyO3 Rust chunking implementation
│   ├── Cargo.toml         # Rust dependency definitions
│   └── pyproject.toml     # Rust build & metadata configuration
├── vectorstore/
│   └── db/                # Persistent ChromaDB vector storage files
├── screenshots/           # Screenshots of the Rag App
├── app.py                 # Core Streamlit Web Application interface
├── query.py               # Command-line (CLI) interaction utility
├── ingest.py              # PDF Parsing and Vector Store Ingestion engine
├── guardrail.py           # Semantic Guardrail verification system
├── pyproject.toml         # Python environment dependencies
├── tests/                 # Pytest suite
└── .gitignore             # Git exclusion parameters  
```

---

## 🚀 Getting Started
Prerequisites
Python 3.10 or higher

A Google Gemini API Key (obtained via Google AI Studio)

### Installation & Environment Setup
Clone the repository and move into your project root:

```Bash
git clone <https://github.com/reory/rag_library_ai>
cd rag_library_ai
```
### Create and activate a virtual environment:

```Bash
# Windows
uv venv .venv
.venv\Scripts\activate

# macOS / Linux
uv venv .venv
source .venv/bin/activate
```
### Install the project dependencies. 
This automatically installs the specialized, pre-compiled fast_chunker Linux/Windows target wheel along with core frameworks:

```Bash
uv sync
```
### Environment Variables Configuration
- Create a .env file in the root directory to store your API credentials locally:

### Code snippet
- GOOGLE_API_KEY=your_actual_gemini_api_key_here

### Ingesting Documents
Run the ingestion pipeline to compile the high-speed Rust chunks into your persistent vector store:

```Bash
uv run python ingest.py
```

---

## 💻 Usage
- Web Interface (Streamlit Dashboard)
Launch the responsive, styled dashboard interface locally:

```Bash
uv run streamlit run app.py
```
- Open http://localhost:8501 in your browser.

The UI features styled badge elements for core Python libraries, interactive querying, a quick history clear utility, and full audit logs mapping your Guardrail Verification parameters.

### Command-Line Interface (CLI) 
Run the lightweight terminal interface:

```bash 
uv run python query.py
```

---

## 🛡️ How the Hallucination Guardrail Works

- Every response undergoes a real-time verification pipeline before reaching the interface:

- Extraction & Generation: The system retrieves the top 3 document chunks and prompts Gemini 2.5 Flash to answer using only that context.

- Semantic Auditing: A local SentenceTransformer maps both the raw context and the AI's response into dense vector arrays.

- Similarity Check: A Cosine Similarity calculation evaluates factual alignment. If the score drops below 0.60, the response is immediately blocked.

- Safe Refusal Pass: Standard phrases admitting a lack of context (e.g., "The answer isn't in the context") bypass the math filter with a perfect 1.0 score.

### ⚙️ Parameter Tuning
Adjust the strictness of the filter inside guardrail.py:
```python
class RAGGuardrail:
    def __init__(self, threshold=0.60):
``` 
- Drop to 0.55 if blocking valid text; raise to 0.65+ if hallucinations slip through 😊

---

## 🧪 Pytest
- Run the test suite:

```bash
python -m pytest
```

---

## 🛣️ Roadmap Features

- [x] High-speed Rust text chunking integration (`fast_chunker`).
- [x] Core Streamlit Web UI and CLI query processing pipelines.
- [x] Semantic Guardrail Verification (Cosine Similarity Verification).
- [ ] Source Citation Display: Document names and source references alongside answers.
- [ ] Conversational Memory Support: Multi-turn discussions using Streamlit session state.
- [ ] Semantic Input Routing: Reject out-of-scope questions before retrieval.
- [ ] Self-Correction Loop: Retry responses when guardrail verification fails.
- [ ] Multi-Document Knowledge Graph: Link related concepts across documents to improve retrieval.

---

* **Built by Roy Peters** 😁
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Roy%20Peters-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roy-p-74980b382/)