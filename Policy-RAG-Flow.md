# Policy RAG Engine (`policy_rag.py`)

The policy RAG flow embeds the Word files in `data/policies/` locally with `BAAI/bge-small-en-v1.5` and stores source-aware chunks in the `technest_policies` Qdrant collection. If you also want generated product specs and datasheets in `data/pdfs/` included, use the optional `--include-pdfs` flag. The first run downloads the embedding model if it is not already cached. Re-running the index command updates changed documents without accumulating duplicate or stale chunks.

Factual questions use relevance-filtered retrieval; explicit policy summaries select policy chunks directly. Product PDFs can answer factual product questions when indexed, but are left out of broad policy summaries.

## How Policy RAG Works

```mermaid
flowchart TD
    subgraph indexing["Index documents - run when sources change"]
        docs["Policy DOCX files and optional product PDFs"] --> extract["Extract text and split into small source-aware chunks"]
        extract --> embed["Create local embeddings with BAAI/bge-small-en-v1.5"]
        embed --> store["Qdrant: technest_policies"]
    end

    subgraph answering["Answer a customer question"]
        question["Customer question"] --> route{"Explicit policy summary?"}
        route -- Yes --> summary["Select all policy DOCX chunks or named policy chunks"]
        route -- No --> queryembed["Embed search query"]
        queryembed --> search["Retrieve top 3 chunks from Qdrant"]
        store -. indexed chunks .-> search
        search --> threshold{"Any result at or above 0.70 relevance threshold?"}
        threshold -- No --> abstain["Abstain: evidence not found"]
        threshold -- Yes --> context["Build prompt from question and source-labeled excerpts"]
        summary --> context
        context --> model["Generate grounded answer with Groq or Ollama fallback"]
        model --> answer["Answer with exact source-filename citations"]
    end
```

## Indexing and Querying

```powershell
docker compose up -d qdrant
.\.venv\Scripts\python.exe .\policy_rag.py index
.\.venv\Scripts\python.exe .\policy_rag.py index --include-pdfs
```

```powershell
ollama pull llama3.2:1b
.\.venv\Scripts\python.exe .\policy_rag.py ask "What is the hardware warranty?"
.\.venv\Scripts\python.exe .\policy_rag.py ask "Summarize the main policies in the documents."
```

* Factual questions use the top three policy matches that meet the relevance threshold and abstain if none do.
* Explicit policy summary requests instead use all indexed policy chunks, or only the chunks for a named policy, and ask for a source-cited overview.
* A summary request for a policy that is not indexed abstains.
* For policy summaries, tone requests can change the presentation while factual claims should remain supported by the indexed excerpts and cite their sources.

## Configuration Overrides

* `POLICY_EMBEDDING_MODEL`
* `QDRANT_URL`
* `POLICY_COLLECTION`