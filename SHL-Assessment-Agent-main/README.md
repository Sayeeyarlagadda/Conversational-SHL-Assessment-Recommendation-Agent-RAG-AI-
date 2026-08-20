# 🚀 SHL Assessment Recommendation Agent

An AI-powered conversational assistant that helps recruiters and hiring managers identify the most suitable SHL assessments based on hiring requirements. The application uses semantic search and Generative AI to recommend relevant assessments, compare assessment options, and clarify ambiguous hiring needs through an interactive conversational interface.

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)
![FAISS](https://img.shields.io/badge/FAISS-Vector_Search-orange)
![Sentence Transformers](https://img.shields.io/badge/Sentence_Transformers-Embeddings-green)
![Groq](https://img.shields.io/badge/Groq-LLM-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📌 Project Overview

Recruiters often spend valuable time selecting the right assessment for a specific job role. This project simplifies that process by allowing users to describe hiring requirements in natural language. The system understands the request, searches through the SHL assessment catalog using semantic search, and returns the most relevant assessment recommendations through a FastAPI-based REST API.

---

## ✨ Features

- 🤖 Conversational AI assistant for SHL assessment recommendations
- 🎯 Detects user intent (recommend, compare, clarify, refine, and refuse)
- 🔍 Performs semantic search using Sentence Transformers and FAISS
- 📋 Recommends the most relevant SHL assessments based on hiring requirements
- ⚖️ Compares multiple SHL assessments to support recruitment decisions
- ❓ Requests clarification when hiring requirements are incomplete or ambiguous
- 🛡️ Safely handles off-topic and unsupported queries
- ⚡ Provides REST APIs built with FastAPI
- 📖 Includes interactive API documentation using Swagger UI

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| Programming Language | Python |
| Backend Framework | FastAPI |
| Large Language Model | Llama 3.3 70B Versatile (via Groq API) |
| Semantic Search | Sentence Transformers |
| Vector Database | FAISS |
| Machine Learning | PyTorch, Transformers |
| API Documentation | Swagger UI |
| Environment Management | Python-dotenv |

---

## 🔄 Project Workflow

1. The user submits a hiring requirement in natural language.
2. The application converts the query into semantic embeddings using Sentence Transformers.
3. FAISS performs a similarity search against the SHL assessment catalog.
4. The most relevant assessments are retrieved based on semantic similarity.
5. The retrieved assessment details are provided to the Llama 3.3 70B model via the Groq API.
6. The AI generates clear, context-aware recommendations or comparisons for the user.

---

## 🏗️ System Architecture

> ![System Architecture](docs/images/architecture.png)

--

## 📸 Application Screenshots

### Swagger UI

![Swagger UI](docs/images/swagger-ui.png)

### Health API

![Health API](docs/images/health-api.png)

### Recommendation Response

![Recommendation Response](docs/images/recommendation.png)

### Assessment Comparison

![Assessment Comparison](docs/images/comparison.png)

---

## 📂 Project Structure

```text
SHL-Assessment-Agent
│
├── app/                # FastAPI application and API endpoints
├── data/               # SHL assessment catalog
├── indexes/            # FAISS index and cached embeddings
├── models/             # Request and response models
├── scripts/            # Utility scripts for preprocessing
├── services/           # Core business logic (retrieval, AI, comparison)
├── utils/              # Helper functions
├── requirements.txt    # Project dependencies
├── Dockerfile          # Docker configuration
└── README.md           # Project documentation
```

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/VARSHKOLLA22/SHL-Assessment-Agent.git
cd SHL-Assessment-Agent
```

### 2. Create a Virtual Environment

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
GROQ_API_KEY=your_groq_api_key
```

### 5. Start the Application

```bash
uvicorn app.main:app --reload
```

The API will be available at:

```
http://127.0.0.1:8000
```

Swagger Documentation:

```
http://127.0.0.1:8000/docs
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/health` | Check whether the API is running |
| POST | `/chat` | Submit hiring requirements and receive SHL assessment recommendations |

---

## 💬 Example Request

**POST** `/chat`

```json
{
  "messages": [
    {
      "role": "user",
      "content": "I am hiring a Python Backend Developer with 3 years of experience."
    }
  ]
}
```

### Example Response

```json
{
  "reply": "Based on your hiring requirements, the following SHL assessments are recommended...",
  "recommendations": [
    {
      "name": "Python Assessment",
      "url": "https://www.shl.com/"
    }
  ],
  "end_of_conversation": true
}
```

---

## 🚀 Future Enhancements

- Add authentication and user management
- Deploy the application on AWS or Azure
- Support multiple Large Language Models (LLMs)
- Build a web-based user interface
- Improve recommendation accuracy with hybrid retrieval
- Add conversation history and session management
- Integrate with external recruitment platforms

---

## 👨‍💻 Author

**Varsh Kolla**

- GitHub: https://github.com/VARSHKOLLA22
- LinkedIn: https://www.linkedin.com/in/kollavarsh/

If you found this project useful, consider giving it a ⭐ on GitHub.
