flowchart TD
    root["Repository Root (.)"]

    subgraph dirs["Directories"]
        assets["assets/<br/>Visual assets (e.g., technest-banner.png)"]
        data["data/<br/>Generated sample documents, tenders & answer keys"]
        tests["tests/<br/>Automated pytest unit & integration tests"]
    end

    subgraph infra["Infrastructure & Config"]
        compose["docker-compose.yml<br/>PostgreSQL, Qdrant & Mailpit services"]
        reqs["requirements.txt<br/>Python 3.12 dependencies"]
    end

    subgraph scripts["Core Scripts & Modules"]
        seed["seed_data.py<br/>Sample data & database seeder"]
        llm["first_llm_call.py<br/>Groq / Ollama connectivity smoke test"]
        rag["policy_rag.py<br/>Document indexing & RAG"]
        sql["product_queries.py<br/>Read-only parameterized SQL lookups"]
        mcp["mcp_server.py<br/>Read-only product/document MCP 2.x stdio server"]
        eval["rag_evaluation.py<br/>Named RAG evaluation suite"]
    end

    root --> dirs
    root --> infra
    root --> scripts

    seed --> data
    rag --> data
    mcp --> sql
    mcp --> rag
    eval --> rag
    tests --> mcp