```mermaid
flowchart TD
    root["Repository Root"]

    subgraph directories["Directories"]
        d1["assets: visual assets such as banner image"]
        d2["data: generated sample docs, tenders, and answer keys"]
        d3["tests: automated pytest unit and integration tests"]
    end

    subgraph config["Infrastructure and Config"]
        i1["docker-compose.yml: PostgreSQL, Qdrant, and Mailpit"]
        i2["requirements.txt: Python 3.12 dependencies"]
    end

    subgraph code["Modules and Scripts"]
        s1["seed_data.py: sample data and database seeder"]
        s2["first_llm_call.py: Groq and Ollama smoke test"]
        s3["policy_rag.py: document indexing and RAG"]
        s4["product_queries.py: read-only SQL lookups"]
        s5["mcp_server.py: read-only MCP 2.x stdio server"]
        s6["rag_evaluation.py: named RAG evaluation suite"]
    end

    root --> directories
    root --> config
    root --> code

    s1 --> d2
    s3 --> d2
    s5 --> s4
    s5 --> s3
    s6 --> s3
    d3 --> s5
```