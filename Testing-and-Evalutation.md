# Testing & RAG Evaluation

## Automated Tests

```powershell
.\.venv\Scripts\python.exe -m pytest
```

## RAG Evaluation Suite (`rag_evaluation.py`)

```powershell
# Policy-only live evaluation against local Qdrant and Ollama/Groq
.\.venv\Scripts\python.exe rag_evaluation.py

# Include all generated PDF datasheets
.\.venv\Scripts\python.exe rag_evaluation.py --include-pdfs
```

The evaluation reports retrieval recall, citation recall, abstention accuracy, and answer grounding. Passing retrieval and citation checks does not by itself prove every sentence is supported; the case suite includes forbidden-answer terms for known grounding traps such as mixing unopened and defective return periods.