# Setup & Configuration

## Prerequisites

* Python 3.12
* Docker Desktop with Docker Compose
* Ollama, if you want to use the local model or Groq fallback
* A Groq API key, if you want to use Groq (optional)

The full `requirements.txt` includes machine-learning packages such as PyTorch and sentence-transformers, so the initial installation may take some time and disk space.

## 1. Environment Installation

In PowerShell, from the repository root:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 2. Start Local Services

Start the local services:

```powershell
docker compose up -d
```

The services are available at:

| Service | Address |
| --- | --- |
| PostgreSQL | `localhost:5432` |
| Qdrant HTTP API | `http://localhost:6333` |
| Qdrant gRPC | `localhost:6334` |
| Mailpit web UI | `http://localhost:8025` |
| Mailpit SMTP | `localhost:1025` |

## 3. Seed Sample Data

```powershell
.\.venv\Scripts\python.exe .\seed_data.py
```

The script generates 200 sample products, product datasheets, three policy documents, certificates, and three tender documents with 15–20 requirements each. It also writes expected tender answers to `data/tender_answer_key.xlsx` and upserts product records in PostgreSQL.

The seed script uses the PostgreSQL settings below by default. Override them with environment variables if your local database uses different values:

| Variable | Default |
| --- | --- |
| `PGHOST` | `localhost` |
| `PGPORT` | `5432` |
| `PGDATABASE` | `technest_db` |
| `PGUSER` | `technest_user` |
| `PGPASSWORD` | `technest_password` |

> **Important notes:**
> * The credentials in `docker-compose.yml` are for local development only. Do not use them in a production deployment.
> * The seed script updates generated products in the `TN-LAP-*`, `TN-MON-*`, and `TN-OFF-*` sample-code namespaces. It does not drop the products table.
> * Generated data and local database contents are for development and testing; they are not production catalog or policy data.

## 4. Verify LLM Connectivity

### Groq

Set your GROQ API key in the current PowerShell session, then run the example:

```powershell
$env:GROQ_API_KEY = "your-groq-api-key"
.\.venv\Scripts\python.exe .\first_llm_call.py
```

The default Groq model is `openai/gpt-oss-120b`. To select another model, set `GROQ_MODEL` before running the script.

### Ollama

Install Ollama, download the default model, and run the example:

```powershell
ollama pull llama3.2:1b
.\.venv\Scripts\python.exe .\first_llm_call.py
```

When `GROQ_API_KEY` is not set, the script uses Ollama directly. If a Groq request fails, it reports the error and tries Ollama. The default local model is `llama3.2:1b`; set `OLLAMA_MODEL` to use another model already installed in Ollama.