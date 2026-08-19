# 🤖 Agentic RAG System

An **Agentic Retrieval-Augmented Generation (RAG)** application built with **LangChain, LangGraph, OpenAI, FAISS, and Streamlit**.

The application processes configured web URLs, converts the content into document chunks, creates a FAISS vector store, and uses a LangGraph-based workflow with an OpenAI LLM to answer user questions.

## ✨ Features

- 🔎 Retrieval-Augmented Generation (RAG)
- 🤖 LangGraph-based agentic workflow
- 🌐 Web content ingestion
- 🧩 Document processing and chunking
- 🗂️ FAISS vector similarity search
- 🧠 OpenAI-powered answer generation
- 📄 Retrieved source document display
- 💬 Streamlit web interface
- 📜 Recent search history
- ⏱️ Response-time display
- ⚡ Cached RAG initialization in Streamlit

## 🏗️ Architecture

```text
Configured URLs
      ↓
Document Ingestion
      ↓
Document Processing
      ↓
Text Chunking
      ↓
FAISS Vector Store
      ↓
Retriever
      ↓
LangGraph Workflow
      ↓
OpenAI LLM
      ↓
Generated Answer
      ↓
Retrieved Source Documents
```

## 📁 Project Structure

```text
agentic-rag/
│
├── src/
│   ├── config/
│   │   └── config.py
│   ├── document_ingestion/
│   │   └── document_processor.py
│   ├── vectorstore/
│   │   └── vectorstore.py
│   └── graph_builder/
│       └── graph_builder.py
│
├── data/
│   └── urls.txt
│
├── main.py
├── streamlit_app.py
├── requirements.txt
├── pyproject.toml
├── uv.lock
├── .python-version
├── .env.example
├── .gitignore
└── README.md
```

> Make sure the `src/` directory and any required `data/urls.txt` file from the original project are included in the repository.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.13+ | Core programming language |
| LangChain | RAG and LLM components |
| LangGraph | Agentic workflow orchestration |
| OpenAI | LLM-based answer generation |
| FAISS | Vector similarity search |
| Streamlit | Web application interface |
| BeautifulSoup | Web content processing |
| Requests | HTTP requests |
| Pydantic | Configuration and validation |
| Wikipedia | Wikipedia content access |

The project's dependency configuration includes LangChain, LangGraph, OpenAI, FAISS, Pydantic, BeautifulSoup, Requests, Streamlit and Wikipedia. 

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/agentic-rag.git
cd agentic-rag
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

The project requires Python 3.13 or newer.

## 🔑 Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY="your_openai_api_key_here"
```

You can copy `.env.example` and replace the placeholder with your own API key.

### ⚠️ Security

**Never commit your real `.env` file or API key to GitHub.**

Keep:

```text
.env
```

local and commit only:

```text
.env.example
```

If an API key is accidentally exposed, revoke/rotate it immediately.

## ▶️ Run the Streamlit App

Start the web application with:

```bash
streamlit run streamlit_app.py
```

The application initializes the RAG system, loads the configured URLs, creates the vector store, and provides a search interface.

Users can:

1. Enter a question.
2. Submit the question.
3. Receive an AI-generated answer.
4. View retrieved source documents.
5. See response time.
6. Review recent searches.

## 💻 Run the Main Python Application

You can also run:

```bash
python main.py
```

The main application initializes the RAG pipeline and runs example questions.

It also supports an interactive terminal mode where users can enter their own questions.

## 🧠 How It Works

### Step 1 — Load URLs

The application reads URLs from `data/urls.txt` when the file exists. Otherwise, it uses the default URLs configured in the project.

### Step 2 — Process Documents

The `DocumentProcessor` loads the configured content and splits it into chunks.

### Step 3 — Create Vector Store

The document chunks are added to a FAISS vector store.

### Step 4 — Build the Graph

LangGraph connects the retriever and LLM into the RAG workflow.

### Step 5 — Ask a Question

A user question is sent through the graph:

```text
User Question
      ↓
Retriever
      ↓
Relevant Documents
      ↓
LangGraph RAG Workflow
      ↓
OpenAI LLM
      ↓
Answer
```

### Step 6 — Display Results

The Streamlit interface displays the generated answer and retrieved document content.

## 🖥️ Streamlit Interface

The application contains:

- **RAG Document Search** title
- Question input field
- Search button
- Generated answer section
- Source Documents expandable section
- Response time
- Recent Searches section

## 🧪 Example Questions

The current `main.py` includes example questions such as:

```text
What is the concept of agent loop in autonomous agents?

What are the key components of LLM-powered agents?

Explain the concept of diffusion models for video generation.
```

You can replace these with questions relevant to your own documents.

## 📦 Dependencies

Main dependencies include:

```text
langchain
langchain-community
langchain-openai
langgraph
openai
faiss-cpu
pydantic
python-dotenv
beautifulsoup4
requests
streamlit
wikipedia
```

## 🔐 GitHub Security Checklist

Before pushing:

- [ ] `.env` is not included
- [ ] `.env.example` is included
- [ ] No API key exists in Python files
- [ ] No API key exists in README.md
- [ ] `.gitignore` contains `.env`
- [ ] `src/` is included
- [ ] Required data files are included
- [ ] `git status` has been checked

## 🚀 Push to GitHub

From the project root:

```bash
git init
git add .
git commit -m "Initial commit - Agentic RAG System"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/agentic-rag.git
git push -u origin main
```

For future updates:

```bash
git add .
git commit -m "Update Agentic RAG system"
git push
```

## 🔮 Future Improvements

Potential improvements include:

- 📄 PDF and local document upload
- 💾 Persistent vector-store management
- 💬 Conversation memory
- ⚡ Streaming LLM responses
- 🔗 Better source citations
- 📊 RAG evaluation metrics
- 🐳 Docker deployment
- ☁️ Cloud deployment
- 🔐 User authentication
- 🧰 Additional agent tools
- 🎯 Improved retrieval and reranking

## 👨‍💻 Author

**Pranay Soni**

B.Tech — Artificial Intelligence & Data Science

Interested in:

- Artificial Intelligence
- Machine Learning
- Generative AI
- LLMs
- RAG
- Agentic AI
- Data Science

---

⭐ If you find this project useful, consider giving the repository a star!
