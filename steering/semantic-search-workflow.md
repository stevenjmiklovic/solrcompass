---
description: Guided workflow for semantic search across artifacts, documents, and codebases using Solr Compass
alwaysApply: false
---

# Semantic Search Workflow

Guided workflow for meaning-based search using Solr Compass.

## When to Apply

Use this workflow when the user wants to:
- Find code, documents, or artifacts by meaning rather than exact keyword match
- Discover related content across indexed collections
- Answer questions like "where does X happen?" or "find code that handles Y"

## Workflow Steps

### 1. Ensure Solr Is Ready

Before any search operation, verify the environment:

```text
compass_setup { "action": "check" }
```

If Solr is not reachable, follow the activation bootstrap in POWER.md. Do not proceed with search until `compass_setup` reports all collections exist.

### 2. Choose the Right Scope

| User intent | Scope | Tool |
|---|---|---|
| Search knowledge artifacts | `artifacts` | `compass_search` |
| Search user documents and memory | `documents` | `compass_search` |
| Search both artifacts and documents | `all` | `compass_search` |
| Search indexed source code | N/A | `compass_search_codebase` |

### 3. Choose the Search Mode

| Mode | When to use |
|---|---|
| `hybrid` | **Default.** Combines vector similarity with BM25 keyword relevance. Best for most queries. |
| `vector` | When exact keywords are unlikely to appear (conceptual queries, paraphrased questions). |
| `keyword` | When searching for specific identifiers, file names, or exact phrases. |

### 4. Construct the Query

- Keep queries **natural and specific** — hybrid mode handles both keyword and semantic matching.
- For codebase search, include the programming language or framework if relevant.
- Use `root` to scope codebase searches to a specific repository when multiple are indexed.
- Set `topK` between 5-10 for exploratory searches; reduce to 3-5 for focused lookups.
- Use `minScore` (0.0–1.0) to filter out low-confidence results. Start with 0.5 for broad searches, 0.7 for precise ones.

### 5. Example Patterns

**Conceptual codebase search:**
```text
compass_search_codebase {
  "query": "error handling middleware that catches unhandled promise rejections",
  "root": "/path/to/repo",
  "mode": "hybrid",
  "topK": 10
}
```

**Artifact discovery:**
```text
compass_search {
  "query": "TypeScript configuration validation patterns",
  "scope": "artifacts",
  "mode": "hybrid",
  "topK": 5,
  "minScore": 0.6
}
```

**Recall guidance for current task:**
```text
compass_recall {
  "context": "Implementing a REST API with input validation in Express",
  "topK": 3,
  "minScore": 0.6
}
```

### 6. Interpret Results

- Results are ranked by relevance score (0.0–1.0). Higher is better.
- For codebase results: use file paths and chunk content to locate the relevant source.
- For artifact results: use `artifact_name` with the context-bazaar bridge's `artifact_content` tool for full canonical content.
- If results are poor, try:
  - Rephrasing the query in different terms
  - Switching from `keyword` to `hybrid` or `vector` mode
  - Broadening scope (e.g., `all` instead of `artifacts`)
  - Lowering `minScore`

### 7. Iterate

Semantic search is iterative. Use initial results to refine subsequent queries:
- Pass already-seen artifact names through `exclude` in `compass_recall`
- Narrow `root` or add `include`/`exclude` path filters for codebase searches
- Combine multiple focused queries rather than one broad query
