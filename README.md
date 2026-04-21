# 📄 Research Paper Q&A Agent

An **Agentic AI system** that allows users to upload research papers and ask questions about them.
Built using **LangGraph, Retrieval-Augmented Generation (RAG), and Groq LLM**, the system provides accurate, context-based answers with memory and self-evaluation.

---

## 🚀 Features

* 📄 Upload and analyze research papers (PDF)
* 🔍 Semantic search using ChromaDB
* 🧠 Conversation memory using thread-based state
* 🛠 Tool support (date/time & calculations)
* 🔁 Self-evaluation with faithfulness scoring
* ❌ No hallucination (strict grounding rules)
* 💬 Interactive Streamlit UI

---

## 🧠 Architecture

The system is built using a **LangGraph workflow**:

User → Memory → Router → (Retrieve / Tool / Skip)
→ Answer → Eval → Save → Response

### Key Components:

* **Memory Node** → Maintains conversation context
* **Router Node** → Decides execution path
* **Retrieval Node** → Fetches relevant document chunks
* **Tool Node** → Handles external queries
* **Answer Node** → Generates grounded responses
* **Eval Node** → Ensures answer faithfulness
* **Save Node** → Stores conversation

---

## 🛠 Tech Stack

* **LLM:** Groq (LLaMA 3.3 70B)
* **Framework:** LangGraph
* **Vector DB:** ChromaDB
* **Embeddings:** Sentence Transformers
* **Frontend:** Streamlit
* **Backend:** Python

---

## 📦 Project Structure

```
capstoneproject/
│── agent.py
│── capstone_streamlit.py
│── README.md
│── requirements.txt
│── screenshots/
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/SinghKhushiii/capstoneproj.git
cd capstoneproj
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set environment variable

#### Windows (PowerShell):

```powershell
$env:GROQ_API_KEY="your_api_key_here"
```

#### Mac/Linux:

```bash
export GROQ_API_KEY="your_api_key_here"
```

---

## ▶️ Run the Application

```bash
streamlit run capstone_streamlit.py
```

Open in browser:

```
http://localhost:8501
```

---

## 🧪 Example Use Cases

* “What is Retrieval-Augmented Generation?”
* “Summarize the methodology section”
* “What is today’s date?” (tool usage)
* “My name is Khushi” → “What is my name?” (memory test)

---

## 📊 Evaluation

* Faithfulness scoring (0–1)
* Retry mechanism if score < 0.7
* Handles:

  * Out-of-scope queries
  * Adversarial prompts
  * Multi-turn conversations

---

## 📸 Screenshots

*Add screenshots here (UI, Q&A, sources, etc.)*

---

## 🌟 Unique Highlights

* Hybrid **RAG + Tools + Memory** architecture
* **Self-reflection evaluation node**
* Dynamic routing using LangGraph
* Real-time PDF ingestion and querying

---

## ⚠️ Limitations

* Single document at a time
* Depends on PDF text extraction quality
* No real-time web search

---

## 🔮 Future Improvements

* Multi-document support
* Web search integration
* Voice-based interaction
* Deployment on cloud

---

## 👩‍💻 Author

**Khushi Singh**
Capstone Project — Agentic AI Course 2026

---

## 📄 License

This project is licensed under the MIT License.

---
