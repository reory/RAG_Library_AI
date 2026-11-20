# 🤝 Contributing to RAG Library AI

Thank you for your interest in contributing.

RAG Library AI is an experimental Retrieval-Augmented Generation (RAG) application that combines vector search, LLM generation, and semantic guardrails to improve answer reliability and reduce hallucinations.

Contributions focused on reliability, performance, testing, documentation, and user experience are always welcome.

---

## 🌐 Live Demo

A live deployment is available on Hugging Face:

👉 https://reory-rag-library-ai.hf.space/

Testing changes against the live deployment before opening a pull request is encouraged where practical.

---

## ⚒️ Getting Started

### Clone the Repository

```bash
git clone https://github.com/reory/rag_library_ai.git
cd rag_library_ai
```

### Create a Virtual Environment

#### Windows

```bash
uv venv .venv
.venv\Scripts\activate
```

#### macOS / Linux

```bash
uv venv .venv
source .venv/bin/activate
```

### Install Dependencies

```bash
uv sync
```

### Configure Environment Variables

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_api_key_here
```

### Ingest Documents

Build the ChromaDB vector store from your source documents:

```bash
uv run python ingest.py
```

### Run the Application

Launch the Streamlit dashboard:

```bash
uv run streamlit run app.py
```

### Run the CLI Interface

Query the knowledge base directly from the terminal:

```bash
uv run python query.py
```

---

## 🧩 Contribution Guidelines

Please keep contributions:

- Small and focused
- Well documented
- Consistent with existing code style
- Backed by tests where practical
- Aligned with project goals

### ✅ Good Contributions

- Bug fixes
- New tests
- Documentation improvements
- Performance enhancements
- User interface improvements
- Retrieval quality improvements
- Guardrail enhancements
- Roadmap features

### ❌ Please Avoid

- Large unrelated changes in a single pull request
- Unnecessary dependencies
- Breaking existing functionality
- Major refactors without discussion

---

## 👨‍💻 Development Notes

### Core Technologies

This project uses:

- LangChain
- ChromaDB
- Google Gemini
- Sentence Transformers
- Streamlit
- Rust (PyO3)
- UV

### Project Goals

Core development principles include:

- Reliable document retrieval
- Grounded AI responses
- Semantic verification
- Hallucination reduction
- Lightweight deployment
- Clear developer experience

### Rust Components

The `fast_chunker` package accelerates document splitting during ingestion.

Contributors modifying the Rust implementation should ensure the package builds successfully before submitting a pull request.

---

## 🧪 Testing

Before submitting a pull request, ensure the test suite passes:

```bash
uv run pytest
```

Contributors are encouraged to add tests for:

- Retrieval pipelines
- Guardrail logic
- Document ingestion
- Semantic verification
- New roadmap features

---

## 📚 Test Data

When testing retrieval quality:

- Use relevant technical documentation
- Verify source retrieval remains accurate
- Check guardrail verification behaves as expected
- Confirm responses remain grounded in retrieved context

---

## 📸 UI Changes

If your contribution modifies the user interface, please include screenshots in the pull request.

---

## 🛣️ Roadmap Areas

Contributions are especially welcome in:

- Source Citation Display
- Conversational Memory
- Semantic Input Routing
- Self-Correction Loops
- Multi-Document Knowledge Graphs
- Retrieval Quality Improvements
- Guardrail Enhancements

---

## 📜 License

By contributing, you agree that your contributions will be licensed under the MIT License.