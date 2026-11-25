Welcome to the technest-assist wiki!
# Welcome to the TechNest Assist Wiki

**TechNest Assist** is a prototype AI support and procurement assistant built for a fictional technology retailer. It demonstrates how to ground LLM responses in real enterprise data using read-only PostgreSQL product lookups, vector-indexed policy retrieval (RAG), and standardized Model Context Protocol (MCP) tools.

## Project Status

| Component | Status | Implementation |
| :--- | :--- | :--- |
| **Local Infrastructure** | Done | `docker-compose.yml` (PostgreSQL, Qdrant, Mailpit) |
| **Sample Data Seeding** | Done | `seed_data.py` (200 products, PDFs, DOCX policies, XLSX certs & tenders) |
| **LLM Connectivity** | Done | `first_llm_call.py` (Groq primary with Ollama local fallback) |
| **Policy & Datasheet RAG** | Done | `policy_rag.py` (`BAAI/bge-small-en-v1.5` + Qdrant `technest_policies`) |
| **Read-Only SQL Lookups** | Done | `product_queries.py` (Parameterized PostgreSQL queries) |
| **MCP Tool Server** | Done | `mcp_server.py` (MCP 2.x stdio server exposing 3 read-only tools) |
| **Evaluation & Tests** | Done | `rag_evaluation.py` & `tests/` (Pytest suite + grounding traps) |
| **Multi-Agent Workflows** | Planned | Supervisor, Intake, SQL, RAG, Tender, and Reply agents |
| **Review UI & Email** | Planned | Human-in-the-loop review workspace & live email integration |

## Wiki Navigation

* **[[Architecture and Roadmap]]** — System overview, current vs. planned milestones, and data flow diagrams.
* **[[Setup and Configuration]]** — Step-by-step installation, Docker services, environment variables, and data seeding.
* **[[Policy RAG Engine]]** — How document chunking, `0.70` relevance filtering, summary routing, and abstention work.
* **[[Product Data and MCP Server]]** — Database schema, read-only query contracts, and configuring stdio MCP clients.
* **[[Testing and Evaluation]]** — Running unit tests and the RAG evaluation suite (recall, citations, and grounding traps).