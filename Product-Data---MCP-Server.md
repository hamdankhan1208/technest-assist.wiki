# Product Data & MCP Server

## Product Data Lookup (`product_queries.py`)

`product_queries.py` provides read-only lookup functions for the seeded PostgreSQL `products` table: `get_product_by_code()` for exact catalog codes and `search_products()` for name-substring and/or category filters. Results have a stable `ProductRecord` shape containing product code, name, category, price, and stock quantity. No match returns `None` for a code lookup or an empty tuple for a search; invalid input raises `ValueError`, while database errors surface to the caller. The functions use parameterized SQL, read-only transactions, and the same `PG*` connection settings used by the seed script.

## MCP Server (`mcp_server.py`)

Run `mcp_server.py` through a stdio MCP client. The server exposes only read-only tools:

* `get_product_by_code`: exact catalog-code lookup
* `search_products`: bounded name/category search
* `search_documents`: existing policy/PDF retrieval with source metadata

The product tools delegate to `product_queries.py`; document retrieval delegates to `PolicyRAG.search()` and does not run a chat model or expose mutations. Invalid input and database/vector-store failures are reported as MCP tool errors. The implementation uses the installed MCP 2.x `MCPServer` API.

## Client Configuration and Testing

For a stdio MCP client, configure the server command as:

```text
.\.venv\Scripts\python.exe mcp_server.py
```

Run from the repository root. The working directory is needed so the server can resolve project modules and the indexed document paths. Run focused in-process tests with:

```powershell
.\.venv\Scripts\python.exe -m pytest tests/test_mcp_server.py -q
```

To test the MCP surfaces with live Compose services, use Docker Compose for PostgreSQL and Qdrant first, ensure the policy collection is indexed, then call `get_product_by_code`, `search_products`, or `search_documents` through an MCP client.