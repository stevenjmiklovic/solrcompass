---
name: "content-resolver"
description: "Expand search results to full content, manage context window budgets, reconcile conflicting sources, track provenance, collect relevance feedback, and optionally export citations to Zotero. Use after search-strategist finds relevant results."
license: "Apache-2.0"
metadata:
  author: "JHU Sheridan Libraries"
  version: "0.1.0"
---

# Content Resolver

Specialized skill for the retrieval-to-application bridge: expanding search results into full content, managing what enters the context window, reconciling conflicts between sources, tracking provenance, and closing the relevance feedback loop.

## Overview

This skill completes the library-retrieval workflow after discovery:

```
search-strategist finds results → content-resolver loads, applies, and tracks them
```

Stages:
1. **Expand** — Turn search result metadata into full loadable content
2. **Budget** — Decide how much to load given context constraints
3. **Reconcile** — Handle conflicting guidance from multiple sources
4. **Apply** — Integrate retrieved content into the current task
5. **Track** — Record provenance (what was used, from where)
6. **Feedback** — Store whether the retrieved content was helpful
7. **Cite** — Optionally export references to Zotero for formal citation management

## When to Activate

Use this skill when:
- Search results have been obtained and need to be loaded in full
- The agent needs to decide how much content to bring into context
- Multiple sources provide conflicting or complementary guidance
- The user needs to know which artifacts informed a response
- A relevance feedback loop should improve future searches
- Citations need to be exported to a reference manager (Zotero)

## Phase 1: Expand Results to Full Content

### Expansion Decision Tree

```
Search result type?
├── Artifact (from compass_search, scope: artifacts)
│   ├── Has artifact_name? → Load via artifact_content tool
│   └── Has inline content (includeContent: true)? → Use directly
├── Codebase chunk (from compass_search_codebase)
│   ├── Chunk is self-contained? → Use directly
│   └── Need surrounding context? → Read full source file
├── User document (from compass_search, scope: documents)
│   └── Use inline content (always returned)
├── Memory note (from compass_recall_memory)
│   └── Use directly (notes are short)
└── Recall result (from compass_recall)
    └── Load full artifact via artifact_content
```

### Expanding Artifacts

When `compass_search` or `compass_recall` returns an `artifact_name`:

```text
artifact_content { "name": "<artifact_name>" }
```

This loads the full canonical content from the context-bazaar bridge. If the bridge is not available, fall back to re-searching with `includeContent: true`:

```text
compass_search {
  "query": "<original query>",
  "scope": "artifacts",
  "mode": "hybrid",
  "topK": 1,
  "includeContent": true
}
```

### Expanding Codebase Chunks

When `compass_search_codebase` returns a chunk with a file path:

1. **If the chunk answers the question** — Use the chunk directly
2. **If more context is needed** — Read the full file:
   ```
   read_file { "path": "<chunk.filePath>" }
   ```
3. **If the function/class spans multiple chunks** — Search for adjacent chunks:
   ```text
   compass_search_codebase {
     "query": "<function or class name from chunk>",
     "root": "<same root>",
     "mode": "keyword",
     "topK": 5,
     "path": "<same file path>"
   }
   ```

### Expansion Limits

| Content type | Default expansion | Override when |
|---|---|---|
| Artifact | Full content | Very large (> 5000 words) — summarize first |
| Code chunk | Use as-is | Need class/function boundary — read full file |
| Code file | First 200 lines | User asks for full file |
| Memory note | Always full | Never truncate |
| User document | Full content | Very large — use the chunk only |

## Phase 2: Context Window Budget

### Why Budget Matters

Loading too much content:
- Overwhelms the model with irrelevant detail
- Pushes important context out of the window
- Makes responses slower and more expensive

Loading too little:
- Misses critical information
- Forces follow-up searches
- May produce incorrect answers based on partial data

### Budget Strategy

**Step 1: Estimate available budget**
- Reserve ~30% of context for the user's question + response
- Reserve ~20% for system instructions and tool definitions
- Available for retrieved content: ~50% of total context

**Step 2: Allocate across sources**

| Priority | Source type | Allocation |
|---|---|---|
| 1 (highest) | Most relevant search result | Up to 40% of budget |
| 2 | Supporting results (2-3) | 10-15% each |
| 3 | Background context (memory notes) | 5-10% total |
| 4 | Supplementary artifacts | Remainder |

**Step 3: Apply compression when over budget**

In priority order:
1. **Summarize** low-priority sources instead of loading full content
2. **Truncate** long code files to the relevant section only
3. **Exclude** results below a relevance threshold
4. **Defer** — tell the user additional content is available on request

### Budget Decision Matrix

| Scenario | Strategy |
|---|---|
| Single clear answer | Load one source fully |
| Multiple complementary sources | Load top 3, summarize the rest |
| Large codebase file | Load only the relevant function/class |
| Conflicting sources | Load all conflicting sources (need full context to reconcile) |
| Exploratory question | Summarize top 5, offer to expand any |

## Phase 3: Reconcile Conflicting Sources

### Conflict Types

| Conflict | Example | Resolution |
|---|---|---|
| **Code vs. artifact** | Code does X, artifact says do Y | Code reflects reality; artifact may be aspirational or outdated |
| **Artifact vs. artifact** | Two artifacts recommend different patterns | Check maturity/recency; prefer the more specific one |
| **Memory vs. code** | Stored convention differs from implementation | Ask user which is authoritative; update the stale one |
| **Old vs. new** | Earlier artifact superseded by a newer one | Prefer newer; note the discrepancy |

### Resolution Workflow

1. **Identify the conflict** — State explicitly what disagrees
2. **Classify** — Use the table above to determine the conflict type
3. **Present both** — Show the user what each source says
4. **Recommend** — Suggest which to follow and why
5. **Record** — If the user decides, store the resolution as a memory note:
   ```text
   compass_remember {
     "note": "[Resolution] For <topic>, follow <source A> over <source B>. Reason: <rationale>. Decided: <date>.",
     "category": "decision",
     "tags": ["<project>", "<topic>"]
   }
   ```

## Phase 4: Apply Content to Task

### Application Patterns

| Task type | How to apply retrieved content |
|---|---|
| **Writing code** | Use artifact patterns as templates; adapt to project conventions |
| **Reviewing code** | Compare implementation against artifact best practices |
| **Answering questions** | Synthesize from multiple sources; cite the origin |
| **Making decisions** | Present relevant artifacts + memory notes as context |
| **Debugging** | Match error patterns against codebase + memory debugging notes |
| **Learning** | Present artifact content with project-specific examples |

### Application Rules

- **Never copy artifacts verbatim** into project code without adaptation
- **Always note the source** when an artifact informs a recommendation
- **Prefer project conventions** (memory notes) over generic artifacts when they conflict
- **Adapt terminology** — use the project's naming conventions, not the artifact's
- **Validate applicability** — check that the artifact's assumptions match the current project

## Phase 5: Track Provenance

### What to Track

For every response informed by retrieved content, maintain a mental provenance record:

| Field | Example |
|---|---|
| Source type | artifact / codebase / memory / document |
| Source name | "typescript-error-handling" |
| Source location | artifact collection / file path / memory tag |
| Relevance | How closely it matched the question (high/medium/low) |
| Usage | How it informed the response (template / validation / context) |

### Presenting Provenance to the User

When content significantly informs a response, cite it:

> "Based on the *typescript-error-handling* artifact and your project's error-handling conventions stored in memory..."

Or in structured form:

```
Sources consulted:
- [Artifact] typescript-error-handling (score: 0.82)
- [Memory] Error handling uses Result<T> pattern in this project
- [Codebase] src/lib/errors.ts (lines 15-45)
```

### When to Present Citations

| Situation | Cite? |
|---|---|
| Response directly follows an artifact's recommendation | Yes — always |
| Multiple sources informed a synthesis | Yes — list all |
| Memory note determined a project-specific choice | Yes — note the convention |
| Content was only tangentially related | No — don't over-cite |
| User asked "where did you get this?" | Yes — provide full provenance |

## Phase 6: Relevance Feedback

### Collecting Feedback

After applying retrieved content, assess and store whether it was useful:

**Positive signal** (content was helpful):
```text
compass_remember {
  "note": "[Feedback] Artifact '<name>' was highly relevant for <task type>. Use it for similar questions about <topic>.",
  "category": "context",
  "tags": ["<project>", "feedback", "<topic>"]
}
```

**Negative signal** (content was misleading or irrelevant):
```text
compass_remember {
  "note": "[Feedback] Artifact '<name>' was NOT useful for <task type> despite high search score. It covers <X> but the question was about <Y>. Exclude from future <topic> searches.",
  "category": "debugging",
  "tags": ["<project>", "feedback", "<topic>"]
}
```

### Using Past Feedback

Before applying search results, check for existing feedback:

```text
compass_recall_memory {
  "query": "feedback relevance for <topic>",
  "tags": ["<project>", "feedback"],
  "topK": 3
}
```

If past feedback says an artifact is unhelpful for this type of question, skip it and look at lower-ranked results instead.

### Feedback Loop Integration

```
Search → Retrieve → Apply → User uses result
                                    ↓
                         Was it helpful?
                        ↙              ↘
                    Yes                   No
                    ↓                      ↓
        Store positive feedback    Store negative feedback
                    ↓                      ↓
        Future searches boost     Future searches skip
        this source               this source
```

## Phase 7: Zotero Citation Export (Optional)

### Overview

When a user needs formal citation management — for research papers, documentation with references, or audit trails — Solr Compass search results can be exported to Zotero for proper bibliographic tracking.

This integration is **optional** and requires either:
- A **Zotero MCP server** (e.g., `zotero-mcp`, `zoteus`) running alongside Solr Compass
- Direct access to the **Zotero Web API** (api.zotero.org) or **Local API** (localhost:23119)

### When to Export to Zotero

- The user is writing a document that requires formal references
- An audit trail of consulted sources is needed
- Research artifacts should be tracked in a reference library
- Team-shared Zotero collections are used for collaborative knowledge management

### Citation Metadata Mapping

Map Solr Compass search results to Zotero item fields:

| Compass field | Zotero item field | Notes |
|---|---|---|
| `artifact_name` | `title` | Human-readable artifact title |
| Source collection | `archive` | "context-bazaar" / "codebase" / "user-docs" |
| Indexed date | `accessDate` | When the content was indexed |
| Content root / path | `url` | File path or repository URL |
| Search query | `extra` | Store the query that found this item |
| Relevance score | `extra` | Append score for future reference |
| Tags | `tags` | Map compass tags directly |
| Author (if available) | `creators` | From artifact metadata |

### Export via Zotero MCP Server

If a Zotero MCP server is configured alongside Solr Compass:

```text
# Search for items in Compass
compass_search { "query": "...", "scope": "artifacts", "topK": 5 }

# For each relevant result, create a Zotero item:
zotero_create_item {
  "itemType": "document",
  "title": "<artifact display name>",
  "abstractNote": "<first 300 chars of content or artifact description>",
  "archive": "Solr Compass - context-bazaar",
  "url": "<source path or repository URL>",
  "accessDate": "<current date>",
  "tags": ["solr-compass", "<project>", "<topic>"],
  "collections": ["<target collection key>"],
  "extra": "Compass score: <score> | Query: <original query>"
}
```

### Export via Zotero Web API (Direct)

For direct API integration without an MCP server:

**Create an item:**
```bash
curl -X POST "https://api.zotero.org/users/<userID>/items" \
  -H "Zotero-API-Key: <api-key>" \
  -H "Content-Type: application/json" \
  -d '[{
    "itemType": "document",
    "title": "<artifact name>",
    "abstractNote": "<description>",
    "url": "<source>",
    "accessDate": "<date>",
    "tags": [{"tag": "solr-compass"}, {"tag": "<project>"}]
  }]'
```

**Retrieve as CSL-JSON (for formatted citations):**
```bash
curl "https://api.zotero.org/users/<userID>/items/<itemKey>?format=csljson" \
  -H "Zotero-API-Key: <api-key>"
```

### Export via Zotero Local API

When Zotero desktop is running (port 23119):

```bash
# Create item in local library
curl -X POST "http://localhost:23119/api/users/0/items" \
  -H "Content-Type: application/json" \
  -d '[{
    "itemType": "document",
    "title": "<artifact name>",
    "abstractNote": "<description>",
    "tags": [{"tag": "solr-compass"}]
  }]'
```

The local API uses `users/0` to reference the local library without authentication.

### Citation Tracking Workflow

```
1. User requests content for a research task
2. search-strategist finds relevant artifacts/documents
3. content-resolver loads and applies them
4. content-resolver presents provenance
5. User confirms which sources to cite
6. Export selected sources to Zotero collection
7. Store citation record as memory note:

compass_remember {
  "note": "[Citation] Exported '<artifact>' to Zotero collection '<collection>'. Item key: <key>. Used in: <document/chapter>.",
  "category": "context",
  "tags": ["<project>", "citation", "zotero"]
}
```

### Batch Export

For multiple search results:

```text
# After a search session, export all consulted sources:
For each source used:
  1. Map to Zotero item format
  2. Create item in target collection
  3. Tag with "solr-compass" + project name + session date

# Generate a bibliography for the session:
# Request items with format=bib for formatted output:
curl "https://api.zotero.org/users/<userID>/collections/<key>/items?format=bib&style=apa" \
  -H "Zotero-API-Key: <api-key>"
```

### Configuration

Zotero integration is configured via environment variables or user memory notes:

| Setting | Source | Example |
|---|---|---|
| API key | Environment: `ZOTERO_API_KEY` | `abc123...` |
| User ID | Environment: `ZOTERO_USER_ID` | `12345678` |
| Default collection | Memory note | "Export compass citations to collection 'AI-Research'" |
| Citation style | Memory note | "Use APA 7th for citations" |
| Export triggers | Memory note | "Auto-export when score > 0.8 for research tasks" |

### Privacy and Security

- Never store Zotero API keys in project files or memory notes
- Zotero items created via API are private by default
- The local API (port 23119) requires no authentication but is only accessible locally
- Do not export content that contains proprietary or sensitive information to shared Zotero groups without user confirmation

## Integration with Other Skills

| Skill | Handoff |
|---|---|
| **search-strategist** → content-resolver | Receives ranked results; expands and applies them |
| content-resolver → **memory-curator** | Stores feedback, resolutions, and citation records |
| **workspace-profiler** → content-resolver | Profiles inform which artifacts to prioritize |
| **codebase-indexer** → content-resolver | Provides indexed file paths for chunk expansion |
| **collection-admin** → content-resolver | Confirms content availability and freshness |

## Complete Workflow Example

```
User: "How should I handle errors in this Express API?"

1. search-strategist:
   - Searches codebase for existing error handling
   - Searches artifacts for Express error handling patterns
   - Searches memory for project conventions

2. content-resolver:
   - Expands top artifact to full content
   - Reads the error handler file from codebase
   - Recalls project convention from memory
   - Budgets: artifact (40%), code (35%), memory (10%), response (15%)
   - Reconciles: code uses try/catch, artifact recommends middleware
   - Applies: recommends migrating to middleware pattern
   - Tracks: cites artifact + current code + convention
   - Feedback: stores that the artifact was helpful
   - (Optional) Exports artifact to Zotero research collection
```
