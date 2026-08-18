# 🛍️ LLM-Based E-Commerce Fashion Recommender

**AI-powered fashion recommendation system leveraging LLMs, embeddings, and retrieval techniques to deliver personalized shopping experiences.**

## 🚀 Project Overview

This project is a **Retrieval-Augmented Generation (RAG)** chatbot designed for **fashion e-commerce**. It provides **personalized recommendations, answers product queries**, and **enhances user engagement** using **state-of-the-art LLMs and vector-based retrieval**.

Built with **FastAPI, FAISS, ChromaDB, LangChain, LangGraph, Ollama, and Streamlit**, this system efficiently indexes a **30K-product fashion dataset** and serves real-time, context-aware recommendations.

---

## ✨ Features

- ✅ **AI-Powered Fashion Recommendations** — Smart, personalized product suggestions
- ✅ **Hybrid Retrieval (FAISS + BM25 + ChromaDB)** — Multi-modal search for better results
- ✅ **LLM-Driven Q&A** — Handles customer queries with real-time responses
- ✅ **Cross-Encoder Reranking** — Improves retrieval accuracy
- ✅ **Self-Querying Retriever** — Converts natural language queries into structured filters
- ✅ **LangGraph Workflow** — Orchestrates the recommendation pipeline as a stateful graph
- ✅ **Streamlit Chatbot UI** — A modern, user-friendly interface
- ✅ **FastAPI Backend** — A scalable, well-documented API serving the recommender
- ✅ **Dockerized Deployment** — Runs seamlessly in containers via Docker Compose

---

## 🏗️ Tech Stack

| Category                | Tools Used                              |
| ----------------------- | --------------------------------------- |
| **Programming**         | `Python 3.12`                           |
| **LLM Models**          | `GPT-4o-mini`, `Llama 3.2:3B`, `Ollama` |
| **Orchestration**       | `LangGraph`, `LangChain`                |
| **Vector Search**       | `FAISS`, `ChromaDB`                     |
| **Retrieval & Ranking** | `BM25`, Cross-Encoder Reranking         |
| **Backend**             | `FastAPI`, `Pydantic`, `Loguru`         |
| **Frontend**            | `Streamlit`                             |
| **Deployment**          | `Docker`, `Docker Compose`              |
| **Data Handling**       | `Pandas`, `Numpy`, `Kaggle API`         |

---

## 🔧 Setup & Installation

### 1️⃣ Prerequisites

- Python **3.12+**
- Docker & Docker Compose
- [Ollama](https://ollama.com/) installed on your machine

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/shaik-gafoor/llm-based-recommender.git
cd llm-based-recommender
```

### 3️⃣ Set Up Environment

Copy the example `.env` file and configure the necessary credentials:

```bash
cp .env.example .env
```

Modify the `.env` file to include your **Kaggle API key**, **OpenAI API key**, and any other required configuration values.

### 4️⃣ Run the Application

#### 🐳 With Docker Compose (Recommended)

```bash
docker-compose up --build
```

Or, using the Makefile:

```bash
make docker-start
```

#### 🏗️ Manual Setup (Local Environment) via Makefile

```bash
make install-python   # Install Python
make install           # Install dependencies
make indexing           # Index the dataset
make retriever           # Create the retriever
make app                 # Start the FastAPI app
make ui                  # Start the Streamlit UI
```

---

## 📡 API Endpoints

The FastAPI backend exposes multiple endpoints. After running the API, explore the interactive docs:

🔗 **Swagger UI**: [`http://localhost:8000/docs`](http://localhost:8000/docs)
🔗 **Redoc**: [`http://localhost:8000/redoc`](http://localhost:8000/redoc)

| Method | Endpoint      | Description                         |
| ------ | ------------- | ----------------------------------- |
| `POST` | `/recommend/` | Get fashion product recommendations |
| `GET`  | `/health`     | Check API health status             |

---

## 🖥️ Streamlit Chatbot UI

🔗 **Access the UI** at: [`http://localhost:8501`](http://localhost:8501)

The chatbot interface lets users **ask for product recommendations**, filter results, and get **AI-powered responses** in a conversational format.

---

## 📊 Data & Indexing

The recommender is built on a **30K-product e-commerce dataset**, indexed using **FAISS**, **BM25**, and **ChromaDB** for hybrid retrieval.

### Indexing Pipeline

1. **Download Dataset** — Uses the `Kaggle API`
2. **Preprocess Data** — Cleans and structures the raw dataset
3. **Generate Embeddings** — Vectorizes product descriptions
4. **Store in FAISS & BM25** — Enables fast, hybrid retrieval

---

## 🔄 Recommendation Flow

The chatbot's recommendation process follows a structured **LangGraph workflow**:

1. **Check Topic** — Determines if the query is relevant to fashion
2. **Self-Query Retrieve** — Extracts relevant product information from the query
3. **Ranker** — If retrieval returns empty, BM25 & FAISS rank the results
4. **RAG Recommender** — Uses the LLM to generate the final recommendation

---

## 🛠️ Project Structure

```
📦 llm-based-recommender
├── 📂 assets                  # Images, diagrams, and demo screenshots
├── 📂 src
│   ├── 📂 api                 # FastAPI Backend
│   ├── 📂 indexing            # FAISS, BM25, Chroma Indexing
│   ├── 📂 retriever           # Query Processing
│   ├── 📂 recommender         # Core LLM-based Recommender
│   ├── 📂 ui                  # Streamlit Chatbot
│   ├── config.py              # App Configuration
├── 📄 docker-compose.yml      # Docker Services
├── 📄 Dockerfile              # API Containerization
├── 📄 langgraph.json          # LangGraph Workflow Definition
├── 📄 pyproject.toml          # Project Dependencies
├── 📄 requirements.txt        # Python Packages
├── 📄 .env.example            # Environment Variables
```

---

## 🎯 Future Improvements

- 🔹 Fine-tune the LLM for better recommendations
- 🔹 Improve UI/UX with richer product images
- 🔹 Add multi-language support
- 🔹 Deploy to AWS/GCP for production use

---

## 🏆 Contributing

Contributions are welcome! If you'd like to contribute:

1️⃣ Fork the repo
2️⃣ Create a new branch
3️⃣ Commit your changes
4️⃣ Submit a pull request

For major changes, please open an issue first to discuss what you'd like to change.

---

## ⭐ Star This Repo!

If you find this project useful, don't forget to **⭐ star** the repository!

---

### 📩 Contact

👤 **Shaik Gafoor**
💻 [**GitHub**](https://github.com/shaik-gafoor)
🔗 [**Repository**](https://github.com/shaik-gafoor/llm-based-recommender)
