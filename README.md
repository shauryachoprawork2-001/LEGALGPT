# ⚖️ LegalGPT — Legal Document Intelligence System

> An AI-powered legal workspace that lets users upload legal documents and interact with them through natural language — powered by RAG, Groq LLMs, and a FastAPI + React architecture.

---

## 🚀 Features

* 📄 **Document Upload & Analysis** — Upload `.txt`, `.md`, PDF, or DOCX legal files for instant parsing
* 🔍 **Clause Extraction** — Automatically identifies and surfaces key legal clauses
* ⚠️ **Risk Flagging** — Highlights potentially risky or ambiguous contract language
* 💬 **Retrieval-Augmented Q&A** — Ask questions about your document and receive grounded, context-aware answers
* 📊 **Document Comparison** — Compare two legal documents to identify changed or missing clauses
* 📝 **Template Generation** — Generate standard legal document templates
* 📤 **Report Export** — Export document analysis as structured reports

---

## 🏗️ Tech Stack

| Layer    | Technology                            |
| -------- | ------------------------------------- |
| LLM      | Groq (`llama-3.1-70b-versatile`)      |
| Backend  | FastAPI + Python                      |
| Frontend | HTML / CSS / JavaScript (Static)      |
| RAG      | Retrieval-Augmented Generation        |
| Server   | Python Standard Library (`server.py`) |

---

## 📁 Project Structure

```text
LegalGPT/
├── server.py                  # Zero-dependency runnable server
├── main.py                    # FastAPI entry point
├── requirements.txt           # Optional dependencies
├── legalgpt_backend/          # Backend services
├── legalgpt_frontend/         # Frontend application
├── .env.example               # Environment variables template
└── .gitignore
```

---

## ⚡ Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/shauryachoprawork2-001/LEGALGPT.git
cd LEGALGPT
```

### 2. Configure Environment Variables

```bash
cp .env.example .env
```

Add your Groq API credentials:

```env
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=llama-3.1-70b-versatile
```

---

### 3. Run (Zero-Dependency Mode)

```bash
APP_PORT=8010 python3 server.py
```

Open:

```
http://127.0.0.1:8010
```

---

### 4. Run Full FastAPI Stack

```bash
pip install fastapi uvicorn python-multipart pydantic
uvicorn main:app --reload --port 8010
```

---

## 🤖 Groq Integration

Enable AI-powered legal analysis by setting your Groq API credentials:

```bash
export GROQ_API_KEY=your_groq_api_key_here
export GROQ_MODEL=llama-3.1-70b-versatile
APP_PORT=8010 python3 server.py
```

If no API key is provided, LegalGPT automatically runs in **offline mode**, using local heuristic analysis and retrieval without making external API calls.

---

## 🖥️ VS Code Setup

1. Open the project folder in VS Code.
2. Configure your Groq API credentials.
3. Press **Cmd + Shift + B** and select **Run LegalGPT**.
4. Visit:

```
http://127.0.0.1:8010
```

---

## 🔒 Environment & Security

* Never commit your `.env` file.
* Use `.env.example` as a template.
* Keep your API keys private.
* Store secrets using environment variables.

---

## 🗺️ Roadmap

* [ ] Complete PDF & DOCX parser integration
* [ ] FAISS-based semantic vector search
* [ ] Multi-document legal knowledge base
* [ ] Jurisdiction-aware risk scoring
* [ ] Improved clause classification

---

## 👤 Author

**Shaurya Chopra**

GitHub: https://github.com/shauryachoprawork2-001

Repository: https://github.com/shauryachoprawork2-001/LEGALGPT

---

## 📄 License

MIT License
