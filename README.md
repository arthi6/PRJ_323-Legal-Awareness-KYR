# ⚖️ LEXORA.ai – Legal Intelligence for Everyone

![Project Status](https://img.shields.io/badge/Status-Active-success)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688)
![AI](https://img.shields.io/badge/AI-RAG%20Based-orange)
![Domain](https://img.shields.io/badge/Domain-Legal%20Technology-purple)

**LEXORA.ai** is an AI-powered legal awareness and assistance platform designed to make Indian legal information more accessible, understandable, and easier to navigate.

The platform uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant legal information and generate context-based responses. It helps users understand the Indian Constitution, legal provisions, the Bharatiya Nyaya Sanhita (BNS), and other legal concepts through a conversational interface.

The primary objective of LEXORA.ai is to bridge the gap between complex legal language and everyday citizens by providing simplified legal explanations and intelligent legal information retrieval.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Environment Configuration](#-environment-configuration)
- [Running the Application](#-running-the-application)
- [Evaluation and Testing](#-evaluation-and-testing)
- [Future Enhancements](#-future-enhancements)
- [Contributing](#-contributing)
- [Disclaimer](#-disclaimer)
- [License](#-license)

---

## 🎯 Project Overview

Understanding Indian laws and legal procedures can be challenging because of complex terminology, lengthy legal documents, and limited access to simplified legal resources.

LEXORA.ai addresses these challenges through an AI-driven platform that combines semantic search, document analysis, and natural language processing.

Users can interact with the platform using natural language queries and receive relevant legal information supported by retrieved context.

### Project Objectives

- Improve public awareness of Indian laws and constitutional rights.
- Simplify complex legal terminology into understandable explanations.
- Enable semantic retrieval of relevant legal provisions.
- Provide AI-assisted legal document analysis.
- Support legal information discovery through conversational AI.
- Improve accessibility to legal knowledge through an intuitive interface.

---

## 🚀 Key Features

### 1. ⚖️ AI Legal Assistant

- Conversational interface for legal queries.
- Provides simplified explanations of legal concepts.
- Retrieves relevant legal information based on user queries.
- Supports context-based responses using RAG.

### 2. 🔍 Semantic Legal Search

- Search legal information using natural language.
- Retrieve relevant constitutional articles and legal provisions.
- Reduce dependency on exact legal keywords or section numbers.
- Provide contextually relevant search results.

### 3. 📚 Indian Constitution and BNS Support

- Explore constitutional articles and fundamental rights.
- Understand important legal provisions.
- Access information related to the Bharatiya Nyaya Sanhita (BNS).
- Support legal awareness through simplified explanations.

### 4. 📝 Legal Document Drafting

- AI-assisted generation of legal document templates.
- Support for commonly used legal formats.
- Simplified drafting assistance for agreements, affidavits, and petitions.

### 5. 📄 PDF Document Analysis

- Upload legal PDF documents for analysis.
- Extract relevant text from uploaded documents.
- Identify important clauses and legal information.
- Generate simplified document summaries.

### 6. 🌐 User-Friendly Interface

- Interactive web-based dashboard.
- Quick-access legal topic suggestions.
- Conversational interface for easy navigation.
- Designed to make legal information accessible to non-technical users.

---

## 🏗️ System Architecture

LEXORA.ai follows a Retrieval-Augmented Generation architecture to improve the relevance and grounding of AI-generated legal responses.

### RAG Pipeline

1. **Legal Data Collection:** Relevant legal documents, constitutional provisions, and legal resources are collected.
2. **Text Processing:** Documents are processed and divided into smaller text chunks.
3. **Embedding Generation:** Sentence Transformer models convert text chunks into numerical vector representations.
4. **Vector Storage:** Generated embeddings are stored and indexed using Pinecone.
5. **Semantic Retrieval:** User queries are converted into embeddings to retrieve relevant legal context.
6. **Response Generation:** The retrieved context is passed to the language model to generate a relevant response.
7. **Response Validation:** Retrieved information and citations are used to support the generated answer.

### Architecture Flow

```text
        User Query
             |
             v
      Frontend Interface
             |
             v
       FastAPI Backend
             |
             v
       Query Processing
             |
             v
      Embedding Generation
             |
             v
       Pinecone Vector DB
             |
             v
      Relevant Context
             |
             v
       LLM Processing
             |
             v
      Response Validation
             |
             v
       Final AI Response
```

---

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, FastAPI |
| API Server | Uvicorn |
| Language Model | Groq-hosted LLM / Local Ollama model |
| Vector Database | Pinecone |
| Embedding Model | Sentence Transformers |
| Embedding Architecture | all-mpnet-base-v2 |
| NLP Processing | Natural Language Processing |
| Document Processing | PDF Text Extraction |
| Version Control | Git and GitHub |

*The actual model provider and configuration depend on the selected backend environment.*

---

## 📂 Project Structure

```text
LEXORA.ai/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── .env                  # Local environment variables
│   └── ...
│
├── frontend/
│   ├── index.html
│   ├── Images/
│   ├── style.css
│   ├── script.js
│   └── ...
│
├── .gitignore
└── README.md
```

*The structure above represents the main application directories. Additional modules and resources may be present in the repository.*

---

## ⚙️ Installation and Setup

### Prerequisites

Ensure that the following tools are installed:

- Python 3.11 or later (compatible with project dependencies).
- Git.
- Visual Studio Code or another Python IDE.
- Required API credentials for configured external services.

### Step 1: Clone the Repository

```bash
git clone https://github.com/arthi6/PRJ_323-Legal-Awareness-KYR.git
```

Navigate into the project directory:

```bash
cd PRJ_323-Legal-Awareness-KYR
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

### Step 3: Install Dependencies

```bash
pip install -r backend/requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file inside the backend directory.

Add the API credentials required by your configuration:

```env
GROQ_API_KEY=your_groq_api_key
PINECONE_API_KEY=your_pinecone_api_key
```

Do not upload API keys, passwords, or private credentials to GitHub.

### Step 5: Run the Backend

Navigate to the backend directory:

```bash
cd backend
```

Start the FastAPI application:

```bash
python -m uvicorn main:app --reload
```

The backend will generally be available at:

```text
http://127.0.0.1:8000
```

FastAPI documentation, when enabled:

```text
http://127.0.0.1:8000/docs
```

### Step 6: Launch the Frontend

Open `frontend/index.html` in your browser or use the VS Code Live Server extension if the frontend configuration supports it.

Ensure that the frontend API configuration points to the running backend.

---

## 🧪 Evaluation and Testing

The project can be evaluated using retrieval quality, response relevance, citation correctness, execution time, and functional testing.

The following metrics are used in the project evaluation:

| Evaluation Metric | Result |
|---|---:|
| Recall@1 | 0.86 |
| Recall@3 | 0.93 |
| Mean Reciprocal Rank (MRR) | 0.90 |
| Text Query Response Latency | 2.6–3.4 seconds |
| PDF Analysis Latency | Approximately 6.2 seconds |
| Functional Test Cases Passed | 20 |

*These are project evaluation results from the tested configuration and are not a guarantee of performance in every environment.*

---

## 🔮 Future Enhancements

The following improvements are planned for future development:

- **Regional Language Support:** Extend support to multiple Indian regional languages.
- **Voice-Based Interaction:** Improve voice-enabled legal queries.
- **Expanded Legal Dataset:** Integrate additional verified legal documents and judgments.
- **Improved Retrieval:** Enhance semantic search and contextual retrieval accuracy.
- **Mobile Application:** Develop Android and iOS applications.
- **Advanced Document Analysis:** Improve extraction, summarization, and identification of important legal clauses.
- **Enhanced Citation Validation:** Strengthen source verification and response reliability.

---

## 🤝 Contributing

Contributions and suggestions are welcome.

To contribute:

1. Fork this repository.
2. Create a new feature branch.

```bash
git checkout -b feature/your-feature-name
```

3. Commit your changes.

```bash
git commit -m "Add: your feature description"
```

4. Push your branch.

```bash
git push origin feature/your-feature-name
```

5. Open a Pull Request.

---

## ⚠️ Disclaimer

LEXORA.ai is an educational and legal awareness project developed to improve access to legal information.

The platform is not a substitute for professional legal advice, legal representation, or consultation with a qualified advocate.

AI-generated responses may contain inaccuracies or incomplete information. Users should independently verify important legal information using official legal sources and consult qualified legal professionals before making legal decisions.

---

## 📜 License

This project is intended for academic and educational purposes.

Refer to the repository's LICENSE file for applicable licensing terms.

---

**Developed as a Legal Awareness and Knowledge (KYR) initiative.**

### ⚖️ LEXORA.ai – Making Legal Knowledge Accessible to Everyone.