flowchart TD
    root["."]

    subgraph directories["Directories"]
        d1["assets/<br/>Visual assets (e.g., technest-banner.png)"]
        d2["data/<br/>Generated sample documents, tenders, and answer keys"]
        d3["tests/<br/>Automated pytest unit and integration tests"]
    end

    subgraph config["Infrastructure and Config"]
        i1["docker-compose.yml<br/>Local PostgreSQL, Qdrant, and Mailpit services"]
        i2["requirements.txt<br/>Python 3.12 dependencies"]
    end

    subgraph code["Modules and Scripts"]
        s1["seed_data.py<br/>Sample data and database seeder"]
        s2["first_llm_call.py<br/>Groq/Ollama connectivity smoke test"]
        s3["policy_rag.py<br/>Document indexing and RAG"]
        s4["product_queries.py<br/>Read-only parameterized SQL lookups"]
        s5["mcp_server.py<br/>Read-only product/document MCP 2.x stdio server"]
        s6["rag_evaluation.py<br/>Named RAG evaluation suite"]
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