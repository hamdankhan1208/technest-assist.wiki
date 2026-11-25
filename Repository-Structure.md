`.`
`├── assets/               # Visual assets (e.g., technest-banner.png)`
`├── data/                 # Generated sample documents, tenders, and answer keys`
`├── tests/                # Automated pytest unit and integration tests`
`├── docker-compose.yml    # Local PostgreSQL, Qdrant, and Mailpit services`
`├── first_llm_call.py     # Groq/Ollama connectivity smoke test`
`├── mcp_server.py         # Read-only product/document MCP 2.x stdio server`
`├── policy_rag.py         # Document indexing and retrieval-augmented generation`
`├── product_queries.py    # Read-only parameterized PostgreSQL lookups`
`├── rag_evaluation.py     # Named RAG evaluation suite`
`├── requirements.txt      # Python 3.12 dependencies`
`└── seed_data.py          # Repeatable sample data and database seeder`