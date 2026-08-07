---
name: "codebase-indexer"
description: "Analyze repository structure, select optimal indexing strategy, perform chunked indexing, and validate search quality. Use when a user asks to index a codebase or improve search results."
license: "Apache-2.0"
metadata:
  author: "JHU Sheridan Libraries"
  version: "0.1.0"
---

# Codebase Indexer

Specialized skill for analyzing repositories, selecting optimal indexing strategies, and validating index completeness.

## Overview

This skill performs a complete indexing pipeline:
1. **Analyze** the repository structure
2. **Plan** the indexing strategy
3. **Execute** the indexing operation
4. **Validate** the resulting search quality
5. **Report** findings and store context

## Phase 1: Analyze

Before indexing, gather information about the repository:

1. **Identify the repository root** — Get the absolute path
2. **Detect project type:**
   - `package.json` → Node/Bun/Deno
   - `Cargo.toml` → Rust
   - `go.mod` → Go
   - `pyproject.toml` / `requirements.txt` → Python
   - `pom.xml` / `build.gradle` → Java/Kotlin
   - `.sln` / `.csproj` → C#/.NET
3. **Assess structure:**
   - Monorepo? (multiple package.json, workspace config, `services/` directory)
   - Approximate file count and total size?
   - Large generated files, vendor directories, or data files?
4. **Check existing index state:**
   ```text
   compass_status {}
   ```
   Is this repo already indexed? Is there a provider mismatch?

## Phase 2: Plan

Based on analysis, determine the indexing strategy:

**Chunking Decision:**

| Scenario | Chunking | Reason |
|---|---|---|
| Standard codebase | `chunked: true` | Better semantic matching for function/class-level queries |
| Small utility repo (< 50 files) | `chunked: false` | Whole-file indexing is sufficient |
| Documentation-heavy repo | `chunked: true` | Long docs need splitting for the 512-token local limit |

**Exclusion Strategy:**

| Project type | Additional exclusions to consider |
|---|---|
| Node.js | `*.min.js`, `*.bundle.js`, `coverage/**` |
| Python | `*.pyc`, `.eggs/**`, `htmlcov/**` |
| Java | `*.class`, `target/**` |
| Generated code | `*.generated.*`, `*.g.dart`, `*_pb2.py` |
| Data-heavy | `*.csv`, large `*.json`, `fixtures/**` |

**Collection Decision:**

| Scenario | Collection |
|---|---|
| Single repo, personal use | Default `context-bazaar-codebase` |
| Multiple repos, same domain | Default collection with `root` filtering |
| Client-separated repos | Dedicated collection per client/project |
| Security-sensitive repos | Isolated collection |

## Phase 3: Execute

Run indexing with the determined parameters:

**Standard:**
```text
compass_index_folder {
  "path": "/absolute/path/to/repo",
  "chunked": true
}
```

**With customizations:**
```text
compass_index_folder {
  "path": "/absolute/path/to/repo",
  "chunked": true,
  "exclude": ["*.generated.ts", "**/__snapshots__/**", "*.min.js"],
  "maxFileSize": 50000
}
```

**Monorepo (index services separately):**
```text
compass_index_folder { "path": "/repo/services/api", "chunked": true }
compass_index_folder { "path": "/repo/services/web", "chunked": true }
compass_index_folder { "path": "/repo/packages/shared", "chunked": true }
```

## Phase 4: Validate

After indexing, run validation queries:

1. **Structural validation:** `compass_status {}` — confirm document count is reasonable and no `providerMismatch`

2. **Known-answer test:** Search for something you know exists:
   ```text
   compass_search_codebase {
     "query": "main entry point application startup",
     "root": "/path/to/repo",
     "mode": "hybrid",
     "topK": 5
   }
   ```

3. **Conceptual test:** Search for a high-level concept:
   ```text
   compass_search_codebase {
     "query": "authentication and authorization logic",
     "root": "/path/to/repo",
     "mode": "vector",
     "topK": 5
   }
   ```

4. **Keyword precision test:** Search for a specific identifier:
   ```text
   compass_search_codebase {
     "query": "parseConfigFile",
     "root": "/path/to/repo",
     "mode": "keyword",
     "topK": 3
   }
   ```

## Phase 5: Report

After validation, summarize:
- Number of files/chunks indexed
- Embedding provider used
- Any issues discovered during validation
- Recommended next steps

Store a memory note for future reference:
```text
compass_remember {
  "note": "Repository <name> at <path> indexed on <date>. <N> files, chunked mode, <provider> embeddings. Language: <lang>. Framework: <framework>.",
  "category": "context",
  "tags": ["<repo-name>", "indexed"]
}
```

## Decision Trees

### Should I reindex or index fresh?

```
Is the repo already indexed?
├── No → Index fresh (Phase 3)
└── Yes
    ├── Provider mismatch? → Force reindex
    ├── Major restructuring? → Force reindex
    └── Just file changes? → Incremental reindex
```

### Should I use a dedicated collection?

```
Is this repo sensitive or client-specific?
├── Yes → Create dedicated collection
└── No → Use default collection with root filtering
```

## Error Handling

| Error | Action |
|---|---|
| "Collection not found" | Run `compass_setup { "action": "initialize" }` then retry |
| "Path does not exist" | Verify the absolute path; ask user to confirm |
| Timeout during indexing | Split into subdirectories and index separately |
| Provider mismatch after indexing | Force reindex with `"force": true` |
| Low relevance in validation | Check if important files were excluded; adjust patterns |
