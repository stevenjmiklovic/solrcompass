# Memory Management

This steering file covers best practices for storing, recalling, and maintaining durable cross-session memory notes with Solr Compass.

## When to Apply

Use this workflow when:
- The user wants to persist project conventions, decisions, or context across sessions
- Recalling previously stored knowledge at the start of a new task
- Organizing or pruning accumulated memory notes

## Core Concepts

- **Memory notes** are stored in the `context-bazaar-user-docs` collection alongside user documents.
- Notes persist as long as the Solr data volume exists — they survive session restarts.
- Each note has: content text, a category, and optional tags for filtering.
- Notes are retrieved via semantic similarity — they don't need exact keyword matches.

## Storing Memory

### When to Store

Store a memory note when:
- The user explicitly asks to "remember" something
- A project convention or decision is established that should persist
- A debugging insight or workaround is discovered
- A workflow preference is expressed that applies across sessions

### How to Store

```text
compass_remember {
  "note": "This project uses Bun for all builds and tests. Never suggest npm or yarn.",
  "category": "convention",
  "tags": ["my-project", "tooling"]
}
```

### Categories

Use consistent categories to organize notes:

| Category | Use for |
|---|---|
| `convention` | Project standards, coding style, tooling choices |
| `decision` | Architecture decisions, trade-off rationales |
| `context` | Background knowledge, domain explanations |
| `workflow` | How to perform specific tasks in this project |
| `debugging` | Known issues, workarounds, gotchas |
| `preference` | User preferences for code style, communication, etc. |

### Tagging Strategy

- Always include the **project name** as a tag
- Add **domain tags** (e.g., `auth`, `database`, `api`)
- Add **scope tags** (e.g., `frontend`, `backend`, `infra`)
- Keep tags lowercase and hyphenated

### What NOT to Store

Never store:
- Credentials, API keys, tokens, or passwords
- Private keys or certificates
- Personally identifiable information (PII)
- Regulated data (HIPAA, PCI, etc.)
- Temporary information that will be stale within hours

## Recalling Memory

### At Session Start

When beginning a substantial task, recall relevant context:

```text
compass_recall_memory {
  "query": "project conventions and tooling preferences",
  "tags": ["my-project"],
  "topK": 5
}
```

### During Work

When encountering a decision point or unfamiliar area:

```text
compass_recall_memory {
  "query": "how authentication is implemented in this service",
  "tags": ["my-project", "auth"],
  "topK": 3
}
```

### Effective Recall Queries

- Use natural language describing what you need to know
- Include relevant tags to narrow results
- Start with `topK: 5` and reduce if results are too broad
- Combine multiple targeted recalls rather than one broad query

## Maintaining Memory

### Reviewing Stored Notes

Periodically check what's stored to avoid stale or contradictory notes:

```text
compass_recall_memory {
  "query": "all conventions for this project",
  "tags": ["my-project"],
  "topK": 20
}
```

### Updating Notes

To update a convention or decision:
1. Store the new version with the same tags and category
2. The new note will rank higher in future recalls due to relevance
3. For critical corrections, note in the new entry that it supersedes the old one

### Pruning Strategy

- If a recalled note is outdated, store a replacement with explicit "supersedes" language
- Use specific tags so old notes don't pollute unrelated queries
- When a project undergoes major refactoring, store a "reset" note indicating which old conventions no longer apply

## Integration with Other Workflows

- **Codebase indexing**: After indexing a repo, store a memory note summarizing its architecture
- **Semantic search**: Use recall results to inform search queries with project-specific terminology
- **Workspace profiling**: After profiling, store key technology choices as memory notes for quick future recall
