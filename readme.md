# 🧠 RAG AI Agent (n8n + Milvus + Ollama)

A fully local **Retrieval-Augmented Generation (RAG) AI Agent** built using:

* 🔄 **n8n** – Workflow orchestration
* 🗄 **Milvus** – Vector database
* 🤖 **Ollama** – Local LLM & Embeddings
* 🧰 **Attu** – Milvus UI dashboard
* 🐳 **Docker Compose** – Infrastructure management

This system enables:

* 📂 Automated document ingestion
* 🧠 Local embedding generation
* 🔎 Vector-based semantic retrieval
* 💬 Context-aware AI responses
* 🔐 Fully local execution (no cloud dependency)

---

# 🔄 Automatic Document Ingestion (Google Drive → Milvus)

This RAG system includes an **event-driven ingestion pipeline** built using n8n.

## 📂 How It Works

1. **Google Drive Trigger**

   * Monitors a specific folder
   * Triggers when a file is created or updated

2. **Download File**

   * Automatically downloads the updated document

3. **Document Loader**

   * Extracts raw text from file

4. **Recursive Text Splitter**

   * Splits document into manageable chunks

5. **Ollama Embeddings**

   * Generates embeddings locally

6. **Milvus Vector Store**

   * Stores embeddings for semantic retrieval

---

## 🔁 Ingestion Flow

```
Google Drive Folder
        ↓
Google Drive Trigger (n8n)
        ↓
Download File
        ↓
Text Splitter
        ↓
Ollama Embeddings
        ↓
Milvus Vector Store
```

---

## 🚀 What This Enables

* Add a file → Automatically indexed
* Update a file → Automatically re-embedded
* No manual ingestion required
* Real-time knowledge base updates

This mimics production-grade document ingestion pipelines.

---

# 🏗 System Architecture

```
User
   ↓
n8n (AI Agent Workflow)
   ↓
Milvus (Vector DB)
   ↓
Ollama (LLM + Embeddings)
   ↓
Response
```

All services run locally via Docker.

---

# 🚀 Installation Guide

## 1️⃣ Prerequisites

Install:

* Docker Desktop
* Docker Compose
* Ollama → [https://ollama.com](https://ollama.com)

Verify:

```bash
docker --version
docker compose version
ollama --version
```

---

## 2️⃣ Clone Repository

```bash
git clone https://github.com/yourusername/rag-ai-agent.git
cd rag-ai-agent
```

---

## 3️⃣ (Optional) Create Environment File

```bash
cp .env.example .env
```

> Note: Environment variables are optional in this local setup.

---

## 4️⃣ Start Services

```bash
docker compose up -d
```

Services started:

* n8n → [http://localhost:5678](http://localhost:5678)
* Milvus → localhost:19530
* Attu → [http://localhost:3000](http://localhost:3000)

---

## 5️⃣ Install Ollama Models

```bash
ollama pull mistral
ollama pull nomic-embed-text
```

You may replace these with any preferred models.

---

## 6️⃣ Connect n8n to Ollama

Inside n8n, configure Ollama base URL as:

```
http://host.docker.internal:11434
```

(Required when Ollama runs on host machine.)

---

## 7️⃣ Import n8n Workflow

1. Open [http://localhost:5678](http://localhost:5678)
2. Go to Workflows
3. Import `n8n/workflows/rag_workflow.json`
4. Activate the workflow

---

# 🗄 Services Overview

## 🔄 n8n

Workflow automation & AI orchestration.

Port: `5678`

Persistent storage:

```
n8n_data (Docker volume)
```

---

## 🗄 Milvus

Vector database for embedding storage.

Ports:

* 19530 (gRPC)
* 9091 (Health endpoint)

Data directories:

```
./milvus/db
./milvus/minio
```

---

## 🧰 Attu

Milvus dashboard UI.

Access:

```
http://localhost:3000
```

---

# 📂 Project Structure

```
.
├── docker-compose.yml
├── README.md
├── .env.example
├── n8n/
│   └── workflows/
└── milvus/          # Runtime data (ignored in git)
```

---

# ⚠️ Important Notes

Do NOT commit:

* `.env`
* `milvus/`
* Docker volumes
* Runtime data

Add to `.gitignore`:

```gitignore
.env
milvus/
```

---

# 🛑 Stop Services

```bash
docker compose down
```

Remove containers + volumes:

```bash
docker compose down -v
```

⚠ This deletes all stored vectors.

---

# 🔄 Reset Milvus Data

```bash
docker compose down -v
rm -rf milvus/
docker compose up -d
```

---

# 🧩 Future Improvements

* Kubernetes deployment
* CI/CD integration
* Authentication & role-based access
* API wrapper service
* Monitoring (Prometheus + Grafana)
* Cloud-hosted Milvus

---

# 👨‍💻 Author

**Jatin Sharma**
Data Science / AI Engineer

---

# 🏁 Project Status

✅ Fully Local
✅ Dockerized
✅ Automated Ingestion
✅ Persistent Vector Storage
✅ RAG-Enabled AI Agent
🚀 Production-ready foundation

---

"# RAG-AI-Agent-n8n-Milvus-Ollama-" 
