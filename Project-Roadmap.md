# Architecture & Milestone Roadmap

## System Design Principles

1. **Strict Grounding & Abstention:** Answers must cite exact source filenames. If vector similarity falls below `0.70` on factual queries, the system abstains rather than guessing.
2. **Read-Only Data Boundaries:** Both PostgreSQL queries and MCP tools enforce read-only access and parameterized inputs to prevent unintended state mutations.
3. **Unified Product Identifiers:** Every generated record across PostgreSQL, PDF datasheets, Excel certificates, and sample tenders links via standardized codes (`TN-LAP-*`, `TN-MON-*`, `TN-OFF-*`).
4. **Resilient Inference:** Cloud inference via Groq is paired with automatic fallback to local Ollama models (`llama3.2:1b` by default) when API keys are absent or rate limits occur.

## Development Roadmap

```mermaid
flowchart TD
    foundation["1. Project foundation<br/>Docker services and sample data"]
    llm["2. LLM connectivity<br/>Groq with Ollama fallback"]
    rag["3. Policy RAG<br/>Qdrant retrieval, citations, and abstention"]
    product["4. Product data<br/>Read-only SQL and MCP done"]
    agents["5. Support agents and workflows<br/>(Planned)"]
    ui["6. Human-review support workspace<br/>(Planned)"]
    email["7. Email integration<br/>(Planned)"]

    foundation --> llm --> rag --> product --> agents --> ui --> email

    classDef done fill:#d9f2e6,stroke:#27824b,color:#123b25
    classDef planned fill:#e9e7ff,stroke:#6554a4,color:#292047
    class foundation,llm,rag,product done
    class agents,ui,email planned