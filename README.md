# 🩺 HIA — Health Insights Agent

AI-powered Health Report Analysis System built using LLMs, RAG Pipelines, Vector Databases, and Agentic AI.

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge\&logo=python\&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-000000?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq-111111?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge\&logo=streamlit\&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge\&logo=supabase\&logoColor=white)

</p>

<p align="center">
AI Agent that analyzes blood reports, generates medical insights, and enables follow-up conversations through Retrieval-Augmented Generation (RAG).
</p>

---

## 🚀 Overview

HIA (Health Insights Agent) is an AI-powered healthcare assistant designed to simplify medical report interpretation.

The platform enables users to:

* Upload blood test reports
* Receive AI-generated health insights
* Understand abnormal biomarkers
* Ask follow-up questions using a contextual RAG chatbot
* Store and manage multiple health analysis sessions

Built using modern AI engineering practices including:

* Agentic AI
* Retrieval-Augmented Generation (RAG)
* Vector Databases
* Multi-Model LLM Fallback Systems
* Production-Ready Session Management

---

## ✨ Key Features

### 🧠 AI Health Analysis Agent

* Comprehensive blood report interpretation
* Knowledge-base enhanced reasoning
* Context-aware medical insights
* Personalized recommendations

### 💬 Conversational Medical Assistant

* Follow-up health Q&A
* RAG-powered retrieval system
* FAISS vector search
* Context retention across sessions

### 🔄 Multi-Model AI Pipeline

Automatic fallback architecture:

1. Llama 4 Maverick
2. Llama 3.3 70B
3. Llama 3.1 8B
4. Backup fallback model

Ensures high availability and reliability.

### 📂 Session Management

* Multiple analysis sessions
* Persistent chat history
* Stored report insights
* Session switching

### 🔒 Secure Authentication

* Supabase Authentication
* Protected user sessions
* Secure data management

### 📊 Modern Dashboard

* Responsive Streamlit UI
* Real-time report analysis
* Interactive health insights

---

## 🏗️ System Architecture

```text
User Uploads Blood Report
            │
            ▼
     PDF Extraction
            │
            ▼
     Analysis Agent
            │
            ▼
   Multi-Model LLM Layer
            │
            ▼
   Health Insight Report
            │
            ▼
      RAG Chat Agent
            │
            ▼
   Follow-up Questions
```

---

## 🛠️ Tech Stack

### AI & LLM

* Groq API
* LangChain
* HuggingFace Embeddings
* FAISS
* Agent-Based Architecture

### Backend

* Python
* Streamlit
* Supabase

### Database

* PostgreSQL
* Supabase Storage

### Authentication

* Supabase Auth

### Document Processing

* PDFPlumber
* FileType Validation

---

## 📦 Installation

### Clone Repository

```bash
git clone https://github.com/Sujald06/hia.git
cd hia
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment

Create:

```toml
.streamlit/secrets.toml
```

```toml
SUPABASE_URL="your_url"
SUPABASE_KEY="your_key"
GROQ_API_KEY="your_api_key"
```

### Run Application

```bash
streamlit run src/main.py
```

---

## 📁 Project Structure

```text
hia/
│
├── src/
│   ├── agents/
│   ├── services/
│   ├── auth/
│   ├── components/
│   ├── config/
│   └── utils/
│
├── public/
│   └── db/
│
├── requirements.txt
└── README.md
```

---

## 🎯 Future Improvements

* OCR support for scanned reports
* Medical image analysis
* Doctor recommendation system
* Voice-enabled health assistant
* Mobile application
* Health trend tracking

---

## 👨‍💻 Developer

### Sujal Deshmukh

AI/ML Engineer | LLM Evaluation | RAG Systems | Agentic AI

📧 [sujaldeshmukhwork@gmail.com](mailto:sujaldeshmukhwork@gmail.com)

🔗 GitHub: https://github.com/Sujald06

🔗 LinkedIn: https://www.linkedin.com/in/sujal-deshmukh-a93060349/

🔗 Portfolio: https://sujaldeshmukh.vercel.app

---

## ⭐ Support

If you found this project useful:

* Star the repository
* Fork the project
* Share feedback
* Contribute improvements

---

<p align="center">

Building AI systems that retrieve, reason, evaluate, and scale.

</p>
