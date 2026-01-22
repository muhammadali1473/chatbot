# AI Customer Support Agent + Knowledge Base (RAG)

A retrieval-augmented generation (RAG) assistant for customer support. It pairs a knowledge base with an LLM so answers are grounded in your documents, FAQs, and policies.

---

## ✨ Features

- **RAG pipeline**: chunking, embedding, retrieval, and answer generation
- **Knowledge base management**: ingest Markdown, PDF, or TXT sources
- **Sources & citations**: responses include document references
- **Conversation memory**: keeps multi-turn context for support chats
- **Configurable stack**: swap models, vector DBs, and retrievers

---

## 🧱 Architecture (High-level)

1. **Ingestion** → load files, split into chunks, generate embeddings
2. **Vector store** → store embeddings for fast similarity search
3. **Retriever** → fetch relevant chunks per user query
4. **LLM** → generate grounded response using retrieved context

---

## 🛠️ Quickstart

### 1) Environment

Create a `.env` file with your preferred provider keys:

```
OPENAI_API_KEY=your_key_here
# or
GROQ_API_KEY=your_key_here
```

### 2) Install dependencies

```
pip install -r requirements.txt
```

### 3) Ingest documents

```
python scripts/ingest.py --source ./data
```

### 4) Run the app

```
streamlit run app.py
```

---

## 📁 Suggested Project Structure

```
.
├── app.py
├── data/               # Raw documents
├── scripts/
│   └── ingest.py
├── src/
│   ├── rag/
│   ├── retriever/
│   └── llm/
├── requirements.txt
└── .env
```

---

## 🔍 Prompting Tips

- Ask precise questions (“What is the refund policy for annual plans?”)
- Include product names, plan tiers, and dates for better retrieval
- Upload or ingest FAQs and internal docs for best results

---

## 📌 Roadmap

- Human escalation workflow
- Feedback-driven retrieval tuning
- Analytics dashboard for top issues
- Multilingual support

---

## ✅ License

MIT
